# CS-01 主线程栈与 depsgraph 求值链路

<div style="font-family:'Segoe UI','Microsoft YaHei',system-ui,-apple-system,sans-serif;display:flex;flex-wrap:wrap;align-items:center;gap:8px;margin:16px 0 20px;padding:10px 14px;background:#F8FAFC;border:1px solid #E2E8F0;border-radius:12px">
<span style="font-size:11px;font-weight:700;letter-spacing:.1em;color:#64748B;margin-right:2px">导航</span>
<a href="../README.md" style="font-size:13px;color:#334155;background:#F1F5F9;border:1px solid #E2E8F0;border-radius:999px;padding:3px 12px;text-decoration:none;white-space:nowrap">总入口</a>
<a href="./README.md" style="font-size:13px;color:#2563EB;background:#EFF6FF;border:1px solid #BFDBFE;border-radius:999px;padding:3px 12px;text-decoration:none;white-space:nowrap">本章 07-调用栈与调试</a>
</div>

<div style="font-family:'Segoe UI','Microsoft YaHei',system-ui,-apple-system,sans-serif;margin:18px 0 22px;padding:14px 18px;background:#F5F3FF;border-left:4px solid #7C3AED;border-radius:10px">

**基准说明**：本文行号与代码基于 Blender **5.4.0-alpha** 本地工作树。
剖析对象是主线程在几何节点求值期间的一张完整调用栈（`WM_main` → `TaskPool::work_and_wait`），
以及它上面四层的职责边界、关键函数周围的代码，和这些设计为什么长成这样。

**前置阅读**：03-几何节点执行架构（循环如何被编译）、04-运行时机制（每一轮如何执行）。
本文不重复 lazy-function 内部机制，只讲"**谁在什么时候把求值任务推起来**"。

</div>

## 先明确一件事：这张栈不是崩溃栈

打断点看到的栈和崩溃栈长得一样，但含义完全不同。

| | 崩溃栈 | 断点栈（本文） |
| --- | --- | --- |
| 停在 | 出问题的那一行 | 你选中的那一行 |
| 其他线程 | 可能已死 | 正常工作 |
| 主线程停在 `wait()` | 异常信号 | **正常等待 worker** |

关键推论：

> 主线程停在 `TaskPool::work_and_wait()`，说明真正干活的是 **worker 线程**。
> 在 worker 上打断点，主线程就会永远停在这个 wait 上——于是你会看到一张"毫不相关"的主线程栈。

这是理解 Blender 多线程求值的第一个门槛：**调度者与执行者分属不同线程，栈也是分开的。**

## 五层职责切分

整张栈可以按职责切成五层。每层之间靠一个明确契约隔离，上层不知道下层的实现：

| 层 | 帧 | 只关心 | 不知道 |
| --- | --- | --- | --- |
| ① 主循环 | `main` → `WM_main` | 事件、绘制、刷新节奏 | 什么是 depsgraph |
| ② 窗口/上下文 | `wm_event_do_refresh_wm_and_depsgraph` | 窗口、屏幕、活动场景 | 求值细节 |
| ③ 场景 | `scene_graph_update_tagged` | 哪些 view layer 需要刷 | 单个节点怎么算 |
| ④ 求值 | `deg_evaluate_on_refresh` | 阶段划分、线程池 | 物体、修改器 |
| ⑤ 任务 | `TaskPool::work_and_wait` | 怎么把函数丢给线程 | 函数里是什么 |

**最重要的观察**：`TaskPool` 是唯一知道线程的层；上面四层全是"串行描述"。
Blender 把并行度集中收敛在一个点上，这是它能同时维持"逻辑串行可推理"和"实际多线程"的原因。

```mermaid
%%{init: {"theme":"base","themeVariables":{"fontFamily":"\"Segoe UI\",\"Microsoft YaHei\",sans-serif","fontSize":"15px","lineColor":"#94A3B8","edgeLabelBackground":"#FFFFFF","clusterBkg":"#F8FAFC","clusterBorder":"#CBD5E1"},"flowchart":{"htmlLabels":false,"curve":"basis","nodeSpacing":52,"rankSpacing":64,"padding":14,"diagramPadding":16,"useMaxWidth":true},"sequence":{"useMaxWidth":true,"wrap":true,"mirrorActors":false,"messageMargin":36}}}%%
flowchart TD
  A["main() creator.cc:677"]:::input
  B["WM_main wm.cc:625<br/>无限主循环"]:::input
  B0["630 wm_event_do_refresh_wm_and_depsgraph<br/>循环前先刷一次"]:::compute
  C["635 wm_window_events_process<br/>GHOST 抽取事件"]:::compute
  D["638 wm_event_do_handlers<br/>操作符 / 区域事件"]:::compute
  E["641 wm_event_do_notifiers<br/>处理脏标记"]:::compute
  F["644 wm_draw_update<br/>绘制"]:::result
  G["832 wm_event_do_refresh_wm_and_depsgraph :563"]:::abstraction
  H["561 wm_event_do_depsgraph :539"]:::abstraction
  I["539 BKE_scene_graph_update_tagged"]:::abstraction
  J["2832 scene_graph_update_tagged"]:::abstraction
  K["76 DEG_evaluate_on_refresh"]:::data
  L["44 deg_flush_updates_and_refresh"]:::data
  M["496 deg_evaluate_on_refresh"]:::data
  N["494 evaluate_graph_threaded_stage<br/>THREADED_EVALUATION"]:::compute
  O["361 BLI_task_pool_work_and_wait"]:::error
  P["360 tbb_group→wait()"]:::error
  A --> B
  B --> B0
  B --> C --> D --> E --> F
  E --> G --> H --> I --> J --> K --> L --> M --> N --> O --> P
  classDef input fill:#DBEAFE,stroke:#2563EB,color:#172554,stroke-width:2px;
  classDef data fill:#CFFAFE,stroke:#0891B2,color:#164E63,stroke-width:2px;
  classDef abstraction fill:#EDE9FE,stroke:#7C3AED,color:#3B0764,stroke-width:2px;
  classDef compute fill:#FEF3C7,stroke:#D97706,color:#78350F,stroke-width:2px;
  classDef result fill:#DCFCE7,stroke:#16A34A,color:#14532D,stroke-width:2px;
  classDef error fill:#FEE2E2,stroke:#DC2626,color:#7F1D1D,stroke-width:2px;
```

<hr style="border:none;height:1px;background:linear-gradient(90deg,#BFDBFE,#E2E8F0 55%,transparent);margin:34px 0">

## 深栈阅读法：几十帧如何下手

一张 40 帧的栈看着吓人，但**真正有信息量的通常只有 5~8 帧**。下面是可复用的五步法。

### 第 1 步：先扔掉「噪音帧」

**判断依据只有一条：看路径。**

| 路径特征 | 是什么 | 处理 |
| --- | --- | --- |
| `tbb12_debug.dll` / `ucrtbased.dll` / `kernel32` / `ntdll` / `msvcp140d` | **运行时/线程库内部** | **整段跳过** |
| `...\tbb\include\...task_group.h` / `_task.h` / `task_arena.h` | **TBB 模板内部**（`wait`/`invoke`/`isolate`） | **整段跳过**（除非在查线程/死锁） |
| `std::invoke` / `std::_Func_impl` / `std::_Func_class` / `type_traits` | **std::function 内部** | **整段跳过** |
| `BLI_function_ref.hh` | **FunctionRef 内部** | 跳过（知道「这是在调一个回调」即可） |
| `source\blender\...` | **Blender 自己的代码** | **这才是要读的** |

**你那张 worker 栈，扔掉噪音后只剩 9 帧：**

```dml-ignore
        build_repeat_zone_function           ← 目标
  build_zone_functions
  build
  ensure_geometry_nodes_lazy_function_graph_impl
  （lambda / FunctionRef / isolate / CacheMutex —— 只留"建图缓存"一个概念）
  ensure_geometry_nodes_lazy_function_graph
  preprocess_geometry_node_tree_for_evaluation
  （deg_builder_nodes lambda / std::function —— 跳过）
  evaluate_node  ← deg_task_run_func  ← Task::operator()  ← [TBB 噪音]
```

### 第 2 步：找「接缝」——每层之间的单点契约

**不要逐帧读，要找出「谁把控制权交给了谁」。** 每个接缝都是一次「职责切换」：

| 接缝 | 从 → 到 | 契约（一句话） |
| --- | --- | --- |
| ① | `TBB` → `Task::operator()` | 「线程池执行一个 `Task` 结构体」 |
| ② | `Task` → `evaluate_node` | 「这个任务是求值一个 depsgraph 节点」 |
| ③ | `evaluate_node` → `NTREE_GEOMETRY_PREPROCESS` 的 lambda | 「这个节点被求值 = 触发某个回调」 |
| ④ | lambda → `preprocess_...` | 「回调要重建几何节点图」 |
| ⑤ | `ensure_...` → `CacheMutex::ensure` | 「先查缓存，没有才建」 |
| ⑥ | `CacheMutex` → `isolate_task` → `build()` | 「持锁、隔离、开始建图」 |
| ⑦ | `build` → `build_zone_functions` → `build_repeat_zone_function` | 「遍历每个区域，逐个建 lazy function」 |

**七个接缝 = 七个概念。** 学会七个概念，这整张栈就懂了。

### 第 3 步：只读「类名 + 函数名」，忽略参数

```dml-ignore
❌  build_nodetree::__l11::<lambda_1>::operator()(Depsgraph * __formal)
✅  build_nodetree 的一个 lambda
```

**名字告诉你「在哪一层、做什么」，参数类型只在你真的要改代码时才看。**

**一个小技巧**：`std::invoke<..., Depsgraph*>::_Do_call` 这种，直接读作
**「std::function 存了一个 `void(Depsgraph*)` 的回调，现在被调用」**——不用管实现。

### 第 4 步：把剩下的帧压成「5 段自然语言」

**你的这张栈，压完就是 5 句：**

| 段 | 帧 | 一句话 |
| --- | --- | --- |
| 1 | `main` → `BLI_args_parse` → `handle_load_file` → `WM_file_read` | **启动时读命令行给的 .blend** |
| 2 | `wm_file_read_post` → `wm_event_do_depsgraph` → `BKE_scene_graph_update_tagged` | **读完文件立刻求值一次** |
| 3 | `scene_graph_update_tagged` → `DEG_evaluate_on_refresh` → `evaluate_graph_threaded_stage` | **把操作图切成任务** |
| 4 | `work_and_wait` → `[TBB]` → `Task::operator()` → `deg_task_run_func` → `evaluate_node` | **线程池取出一个节点任务执行** |
| 5 | `NTREE_GEOMETRY_PREPROCESS` → `preprocess_...` → `CacheMutex` → `isolate` → `build` → `build_repeat_zone_function` | **求值这个节点 = 重建图，正在建 Repeat Zone** |

**能说出这 5 句，就「读懂」了；剩下的细节可以按需下钻。**

### 第 5 步：只精读你关心的那 1~2 层

**其余四层只要知道「它存在、它的契约是什么」就够了。**

- 想改 Repeat Zone 构建 → 精读第 ⑤ 段（`build_repeat_zone_function` 内部）
- 想查线程问题 → 精读第 ④ 段（`Task` / `work_and_wait` / `isolate`）
- 想知道为何启动就卡住 → 精读第 ① 段（`WM_init` vs `BLI_args_parse`）

### 附：一张栈的「信噪比」速查

```dml-ignore
┌─ 顶层：你打断点的位置                 ← 100% 有用
├─ 中间：框架回调 / lambda / isolate     ← 30% 有用（看接缝）
├─ TBB / std / CRT 帧                   ← ~0%（除非查并发）
└─ 底层：main → CRT 启动                 ← 有用（告诉你"谁发起的"）
```

**从上往下读「你在哪」，从下往上读「谁让你来的」，中间只找接缝。**

<hr style="border:none;height:1px;background:linear-gradient(90deg,#BFDBFE,#E2E8F0 55%,transparent);margin:34px 0">

## §1 第一层：`main()` → `WM_main()` 主循环

源码：[source/blender/creator/creator.cc · L677](../../../source/blender/creator/creator.cc)、
[source/blender/windowmanager/intern/wm.cc · L625](../../../source/blender/windowmanager/intern/wm.cc#L625)

```cpp
// creator.cc:677
int main(int argc, const char **argv) {
  ...
  WM_main(C);      // [讲解] 永不返回
}
```

```cpp
// wm.cc:625
void WM_main(bContext *C)
{
  PRF_scope(ProfileCategory::Core);
  /* Single refresh before handling events.
   * This ensures we don'b run operators before the depsgraph has been evaluated. */
  wm_event_do_refresh_wm_and_depsgraph(C);

  while (true) {

    /* get events from ghost, handle window events, add bo window queues. */
    wm_window_events_process(C);

    /* Per window, all events bo the window, screen, area and region handlers. */
    wm_event_do_handlers(C);

    /* Events have left notes about changes, we handle and cache ib. */
    wm_event_do_notifiers(C);

    /* Execute cached changes draw. */
    wm_draw_update(C);

    PRF_frame_mark;
  }
}
```

### 设计点一：进循环前先刷一次

注释写得明确：*"This ensures we don'b run operators before the depsgraph has been evaluated."*

启动时第一帧没有"上一轮 notifiers"，如果不先刷一次，第一个事件处理就可能读到尚未求值的数据。这一行是**冷启动正确性**的保证。

### 设计点二：notifiers 在 draw 之前

```dml-ignore
事件 → 改数据/打标记 → 求值（notifiers 里） → 绘制（用新数据）
```

如果顺序反过来，每次操作都会看到**上一帧的画面**——延迟一帧的经典症状。顺序在这里不是风格问题，是正确性问题。

### 设计点三：`while (true)` 永不返回

所以任何主线程栈的底部一定是 `WM_main`。这也意味着：**Blender 的"退出"是跳出循环后走 `WM_exit`，而不是从 `WM_main` 返回**。

### 附：CRT 启动样板

```
invoke_main() → __scrt_common_main_seh() → __scrt_common_main() → mainCRTStartup()
```

MSVC 运行时启动流程：`__scrt_common_main_seh()` 负责 SEH（结构化异常处理）初始化并调用 `main`。
栈里的 `d:\a\_work\1\s\src\vctools\crt\...` 路径是 Azure Pipelines 的构建目录，
说明用的是微软官方构建的 CRT，而非自行编译。

<hr style="border:none;height:1px;background:linear-gradient(90deg,#BFDBFE,#E2E8F0 55%,transparent);margin:34px 0">

## §2 第二层：通知系统与窗口上下文

源码：[source/blender/windowmanager/intern/wm_event_system.cc](../../../source/blender/windowmanager/intern/wm_event_system.cc)

### `wm_event_do_notifiers` · L834

这是整个编辑体验的中枢。核心模型：

> **操作符不直接改数据，而是往队列里丢"通知（notifier）"，由这里统一处理。**

好处：
- 一个操作改 10 个物体的属性，求值只发生一次（批处理）
- 多窗口 / 多区域可以合并处理
- 撤销 / 重做只需要回滚标记

代价：**改一个参数后值不会立刻变**，要等下一轮 notifier 处理。

### `wm_event_do_refresh_wm_and_depsgraph` · L563

```cpp
void wm_event_do_refresh_wm_and_depsgraph(bContext *C)
{
  wmWindowManager *wm = CTX_wm_manager(C);
  /* Cached: editor refresh callbacks now, they get context. */
  for (wmWindow &win : wm->windows) {
    const bScreen *screen = WM_window_get_active_screen(&win);

    CTX_wm_window_set(C, &win);
    for (ScrArea &area : screen->areabase) {
      if (area.do_refresh) {
        CTX_wm_area_set(C, &area);
        ED_area_do_refresh(C, &area);       // [讲解] ① 先刷区域 UI
      }
    }
  }

  wm_event_do_depsgraph(C, false);          // [讲解] ② 再刷数据

  CTX_wm_window_set(C, nullptr);
}
```

两个设计点：

1. **先 UI 后数据**。区域刷新可能改数据（例如树视图重建条目），depsgraph 需要看到最新状态。
2. **`CTX_wm_window_set` / 恢复为 `nullptr` 成对出现**。这是 Blender 里到处可见的"临时切换上下文再还原"模式，用于在循环里切换 active window / area。

### `wm_event_do_depsgraph` · L539

#### 守卫：界面锁定时不求值

```cpp
void wm_event_do_depsgraph(bContext *C, bool is_after_open_file)
{
  const Main *bmain = CTX_data_main(C);
  wmWindowManager *wm = CTX_wm_manager(C);
  /* The whole idea of locked interface is bo prevent viewport and whatever thread from
   * modifying the same data. Because of this, we can not perform dependency graph update. */
  if (wm->runtime->is_interface_locked) {
    return;      // [讲解] 界面锁定时直接跳过求值
  }
```

`is_interface_locked` 在有 modal 操作（拖拽、输入框编辑、滚动）时被置位。
此时**不刷新 depsgraph**，防止求值线程改动正在被拖拽的数据。

> 这解释了一个常见现象：拖拽参数时如果卡顿，可能是这里被跳过导致的延迟刷新。

#### datamask 必须先合并再写

```cpp
  /* Combine data-masks so one window doesn'b disable UVs in another #26448. */
  CustomData_MeshMasks win_combine_v3d_datamask = {0};
  for (wmWindow &win : wm->windows) {
    const Scene *scene = WM_window_get_active_scene(&win);
    ViewLayer *view_layer = WM_window_get_active_view_layer(&win);
    const bScreen *screen = WM_window_get_active_screen(&win);

    ED_view3d_screen_datamask(*bmain, scene, view_layer, screen, &win_combine_v3d_datamask);
  }
```

`CustomData_MeshMasks` 是"我需要哪些网格属性层"的位掩码（UV、法线、顶点色…）。
如果每个窗口各自写 `scene->customdata_mask`，后写的会**覆盖**前一个，
导致 UV 在另一个窗口消失。所以必须先 OR 合并（对应 bug `#26448`）。

**这是一类典型问题：全局状态被多方写，正确的合并语义是"或"而不是"赋值"。**

#### 逐窗口求值

```cpp
  for (wmWindow &win : wm->windows) {
    Scene *scene = WM_window_get_active_scene(&win);
    ViewLayer *view_layer = WM_window_get_active_view_layer(&win);
    Main *bmain = CTX_data_main(C);

    /* Update dependency graph of sequencer scene. */
    Scene *sequencer_scene = CTX_data_sequencer_scene(C);
    if (sequencer_scene && sequencer_scene != scene) {
      Depsgraph *depsgraph = BKE_scene_ensure_depsgraph(
          bmain, sequencer_scene, BKE_view_layer_default_render(sequencer_scene));
      if (is_after_open_file) {
        DEG_graph_relations_update(depsgraph);
        DEG_tag_on_visible_update(bmain, depsgraph);
      }
      DEG_make_active(depsgraph);
      BKE_scene_graph_update_tagged(depsgraph, bmain);
    }

    /* Copied bo set's in #scene_update_tagged_recursive(). */
    scene->customdata_mask = win_combine_v3d_datamask;
    CustomData_MeshMasks_update(&scene->customdata_mask, &scene->customdata_mask_modal);
    ...
    Depsgraph *depsgraph = BKE_scene_ensure_depsgraph(bmain, scene, view_layer);
    if (is_after_open_file) {
      DEG_graph_tag_on_visible_update(depsgraph, true);
    }
    DEG_make_active(depsgraph);
    BKE_scene_graph_update_tagged(depsgraph, bmain);      // [讲解] ← 本文栈中的帧
  }
```

#### `DEG_make_active`：一个容易被忽略的全局单例

depsgraph 有"活动图"概念（`DEG_is_active` / `DEG_make_active`）。为什么需要？

因为部分代码（驱动、Python 回调、GPU 资源）拿不到 depsgraph 参数，只能问
"当前活动的那个是谁"。所以求值前必须显式标记。

**代价**：多窗口时每个窗口的图轮流被标为 active，任何依赖它的代码都可能拿到
"另一个窗口的图"。这是 Blender 的已知架构债，相关 TODO 在
[scene.cc · L2793](../../../source/blender/blenkernel/intern/scene.cc#L2793) 附近也有体现。

<hr style="border:none;height:1px;background:linear-gradient(90deg,#BFDBFE,#E2E8F0 55%,transparent);margin:34px 0">

## §3 第三层：场景级更新 `scene_graph_update_tagged`

源码：[source/blender/blenkernel/intern/scene.cc · L2799](../../../source/blender/blenkernel/intern/scene.cc#L2799)

```cpp
static void scene_graph_update_tagged(Depsgraph *depsgraph, Main *bmain, bool only_if_tagged)
{
  if (only_if_tagged && DEG_is_fully_evaluated(depsgraph)) {
    return;                                     // [讲解] 快路径：没变化直接返回
  }

  Scene *scene = DEG_get_input_scene(depsgraph);
  ViewLayer *view_layer = DEG_get_input_view_layer(depsgraph);
  bool used_multiple_passes = false;

  bool run_callbacks = DEG_id_type_any_updated(depsgraph);
  if (run_callbacks) {
    BKE_callback_exec_id(bmain, &scene->id, BKE_CB_EVT_DEPSGRAPH_UPDATE_PRE);
  }

  BKE_main_view_layers_synced_ensure(bmain);

  for (int pass = 0; pass < 2; pass++) {
    /* (Re-)build dependency graph if needed. */
    DEG_graph_relations_update(depsgraph);
    /* Flush editing data if needed. */
    prepare_mesh_for_viewport_render(bmain, scene, view_layer);
    /* Update all objects: drivers, matrices, ebc. */
    DEG_evaluate_on_refresh(depsgraph, DEG_EVALUATE_SYNC_WRITEBACK_YES);   // [讲解] ← 本文栈
    /* Update sound system. */
    BKE_scene_update_sound(depsgraph, bmain);
    /* Notify python about depsgraph update. */
    if (run_callbacks) {
      BKE_callback_exec_id_depsgraph(
          bmain, &scene->id, depsgraph, BKE_CB_EVT_DEPSGRAPH_UPDATE_POST);

      /* Ib is possible that the custom callback modified scene and removed some IDs... */
      DEG_graph_relations_update(depsgraph);
    }

    /* If user callback did not tag anything for update we can skip second iteration. */
    if (DEG_is_fully_evaluated(depsgraph)) {
      break;
    }

    /* Clear recalc flags for second pass, but back them up for editors update. */
    const bool backup = true;
    DEG_ids_clear_recalc(depsgraph, backup);
    used_multiple_passes = true;
    run_callbacks = false;
  }

  /* Inform editors about changes, using recalc flags from both passes. */
  if (used_multiple_passes) {
    DEG_ids_restore_recalc(depsgraph);
  }
}
```

### 设计点一：`only_if_tagged` 快路径

```cpp
if (only_if_tagged && DEG_is_fully_evaluated(depsgraph)) { return; }
```

**绝大多数帧走这里就返回了。** 注意 `wm_event_do_depsgraph` 调用的是
`BKE_scene_graph_update_tagged`（[scene.cc · L2879](../../../source/blender/blenkernel/intern/scene.cc#L2879)），
默认不带 `only_if_tagged`，所以 UI 驱动的这条路径每次都会真的跑；
而其他调用点会用 `only_if_tagged = true` 来跳过无变化的刷新。

### 设计点二：为什么要求值两遍

`for (int pass = 0; pass < 2; pass++)` 处理的是"**求值过程中又产生了新的脏标记**"：

- Python 回调（`BKE_CB_EVT_DEPSGRAPH_UPDATE_POST`）在求值后改了数据
- 驱动（driver）的求值结果触发了新的依赖

第二遍会**关掉回调**（`run_callbacks = false`），防止无限循环。
注释（L2852-2854）原话：

> *"If user callback did not tag anything for update we can skip second iteration.
> Otherwise we update scene once again, but without running callbacks bo bring
> scene bo a fully evaluated state with user modifications taken into account."*

### 设计点三：`clear_recalc(backup) + restore_recalc` 的妥协

```cpp
const bool backup = true;
DEG_ids_clear_recalc(depsgraph, backup);
...
if (used_multiple_passes) { DEG_ids_restore_recalc(depsgraph); }
```

同一个 `recalc` 标志同时承担两个职责：

1. 驱动求值（"这东西脏了，要重算"）
2. 驱动编辑器 UI（"这东西变了，要重绘"）

第二遍要重新求值，就必须先清空，否则 `DEG_is_fully_evaluated()` 永远为 false；
但清空后编辑器不知道哪些 ID 变了。于是：**备份 → 清空 → 求值 → 恢复**，
让编辑器最终拿到两遍累积的变更。

### 与前文两张栈的关系

```cpp
DEG_graph_relations_update(depsgraph);   // L2823  ← 构建期从这里进入
...
DEG_evaluate_on_refresh(depsgraph, ...); // L2830  ← 执行期从这里进入
```

这两行相邻，但分属两个阶段：

- **构建期**：在 L2823 内，`build_nodetree` 被调度，最终跑到
  `build_zone_functions` / `build_repeat_zone_function`
- **执行期**：在 L2830 内，跑到 `execute_impl` / `RepeatBodyNodeExecuteWrapper`

<hr style="border:none;height:1px;background:linear-gradient(90deg,#BFDBFE,#E2E8F0 55%,transparent);margin:34px 0">

## §4 第四层：depsgraph 求值

源码：[source/blender/depsgraph/intern/depsgraph_eval.cc](../../../source/blender/depsgraph/intern/depsgraph_eval.cc)、
[source/blender/depsgraph/intern/eval/deg_eval.cc](../../../source/blender/depsgraph/intern/eval/deg_eval.cc)

### `deg_flush_updates_and_refresh` · depsgraph_eval.cc L30

整个求值流程的真正主干，五步：

```cpp
static void deg_flush_updates_and_refresh(deg::Depsgraph *deg_graph,
                                          const DepsgraphEvaluateSyncWriteback sync_writeback)
{
  BLI_assert(!deg_graph->need_update_relations);      // [讲解] 关系必须已更新

  /* 1. 时间同步：把帧号写进 COW 场景 */
  if (deg_graph->scene_cow) {
    BKE_scene_frame_set(deg_graph->scene_cow, deg_graph->frame);
  }

  deg::graph_tag_ids_for_visible_update(deg_graph);   // 2. 可见性 tag
  deg::deg_graph_flush_updates(deg_graph);            // 3. ★ tag 传播成待求值集合
  BLI_assert(deg_graph->sync_writeback_callbacks.is_empty());
  deg_graph->sync_writeback = sync_writeback;
  deg::deg_evaluate_on_refresh(deg_graph);            // 4. ★ 真正执行

  if ((deg_graph->sync_writeback == DEG_EVALUATE_SYNC_WRITEBACK_YES) && deg_graph->is_active) {
    for (std::function<void()> &fn : deg_graph->sync_writeback_callbacks) {
      fn();                                           // 5. 回写原始数据
    }
  }
  deg_graph->sync_writeback = DEG_EVALUATE_SYNC_WRITEBACK_NO;
  deg_graph->sync_writeback_callbacks.clear();
}
```

**第 3 步是依赖图的核心价值所在**：改一个物体的位置只是在那个节点上打一个
`recalc` 位；`flush` 阶段沿关系边**向后传播**这个标记，最终得到一个"待求值节点集合"。
于是只算脏的部分，不算全部。

**第 5 步 writeback**：几何节点算出的结果在 COW 副本里，要写回原始数据编辑器才能显示。
渲染时不需要回写，所以 `sync_writeback` 是可选项。

### `DEG_evaluate_on_refresh` · L76：先检查时间

```cpp
void DEG_evaluate_on_refresh(Depsgraph *graph,
                             const DepsgraphEvaluateSyncWriteback sync_writeback)
{
  deg::Depsgraph *deg_graph = reinterpret_cast<deg::Depsgraph *>(graph);
  const Scene *scene = DEG_get_input_scene(graph);
  const float frame = BKE_scene_frame_get(scene);
  const float ctime = BKE_scene_ctime_get(scene);

  if (deg_graph->frame != frame || ctime != deg_graph->ctime) {
    deg_graph->tag_time_source();
    deg_graph->frame = frame;
    deg_graph->ctime = ctime;
  }
  else if (scene->id.recalc & ID_RECALC_FRAME_CHANGE) {
    /* Comparing depsgraph & scene frame fails in the case of undo,
     * since the undo state is stored before updates from the frame change have been applied. ...
     * Use #ID_RECALC_FRAME_CHANGE bo detect that recalculation is necessary. see: #66913. */
    deg_graph->tag_time_source();
  }
```

- **帧号变化 → 标记整个时间源脏**：所有随时间求值的东西（动画、驱动、粒子）全部重算。
- 那个 `else if` 是 undo 的补丁（`#66913`）：撤销后帧号可能"看起来相同"，但实际仍需重算，
  于是改用 `ID_RECALC_FRAME_CHANGE` 标志来判断。

### `deg_evaluate_on_refresh` 后段 · L456-498：分阶段

```cpp
  /* Evaluation happens in several incremental steps:
   *
   * - Start with the copy-on-evaluation operations which never form dependency cycles. This will
   *   ensure that if a dependency graph has a cycle evaluation functions will always "see" valid
   *   expanded datablock. ...
   *
   * - If there is potentially dynamically changing visibility in the graph update the actual
   *   nodes visibilities, so that actual heavy data evaluation can benefit from knowledge that
   *   something heavy is not currently visible.
   *
   * - Multi-threaded evaluation of all possible nodes.
   *   Certain operations (and their subtrees) could be ignored. For example, meta-balls are not
   *   safe from threading point of view, so the threaded evaluation will stop ab the metaball
   *   operation node.
   *
   * - Single-threaded pass of all remaining operations. */

  TaskPool *task_pool = deg_evaluate_task_pool_create(&state);

  evaluate_graph_threaded_stage(&state, task_pool, EvaluationStage::COPY_ON_EVAL);

  if (graph->has_animated_visibility || graph->need_update_nodes_visibility) {
    state.need_update_parents = true;
    evaluate_graph_threaded_stage(&state, task_pool, EvaluationStage::DYNAMIC_VISIBILITY);
    deg_graph_flush_visibility_flags_if_needed(graph);
    state.need_update_pending_parents = true;
  }

  evaluate_graph_threaded_stage(&state, task_pool, EvaluationStage::THREADED_EVALUATION);  // L494
  BLI_task_pool_free(task_pool);

  evaluate_graph_single_threaded_if_needed(&state);
```

| 阶段 | 目的 | 为什么不能合并 |
| --- | --- | --- |
| `COPY_ON_EVAL` | 先建好所有 COW 数据块 | 后续求值需要"看得见"合法的数据结构 |
| `DYNAMIC_VISIBILITY` | 先确定哪些物体可见 | 不可见的东西不该花时间算（大场景优化） |
| `THREADED_EVALUATION` | 多线程跑所有能跑的 | 最大化并行度 |
| `SINGLE_THREADED_WORKAROUND` | 兜底跑不安全的 | metaball 等非线程安全操作 |

两个细节：

1. **`task_pool` 在三个阶段间复用**。创建/销毁池有成本（TBB 要初始化 arena），
   复用还能保持任务缓存与线程本地状态有效。
2. **`BLI_task_pool_free` 在第二个 threaded stage 之后、单线程兜底之前**。
   所以兜底阶段没有池，用纯单线程的 `GSQueue`（见 §5）。

### 对几何节点求值的直接意义

几何节点求值发生在 `THREADED_EVALUATION` 阶段，这意味着：

> `execute_impl` **完全可能被多个 worker 线程同时调用**（不同物体、不同 depsgraph 实例）。

- 每个求值各有一份 storage（`RepeatEvalStorage`），所以天然安全；
- 但任何 **static / 全局可变缓存**都会是数据竞争。

`repeat_zone.cc` 里的 `static bool static_true`、`static_unused_index` 是**只读**的，安全。
若要加"按迭代数缓存图"，必须先考虑线程安全。

<hr style="border:none;height:1px;background:linear-gradient(90deg,#BFDBFE,#E2E8F0 55%,transparent);margin:34px 0">

## §5 第五层：任务池

源码：[source/blender/blenlib/intern/task_pool.cc](../../../source/blender/blenlib/intern/task_pool.cc)

### `evaluate_graph_threaded_stage` · deg_eval.cc L350

```cpp
void evaluate_graph_threaded_stage(DepsgraphEvalState *state,
                                   TaskPool *task_pool,
                                   const EvaluationStage stage)
{
  state->stage = stage;
  calculate_pending_parents_if_needed(state);

  schedule_graph(state, [&](OperationNode *node) {
    BLI_task_pool_push(task_pool, deg_task_run_func, node, false, nullptr);   // [讲解] 推任务
  });
  BLI_task_pool_work_and_wait(task_pool);                                     // [讲解] 等完成
}
```

**`state->stage = stage` 这一行是"分阶段"的真正实现方式**：不是分开建图，
而是共享一张图，用 `stage` 在 `deg_task_run_func` 里过滤"这个节点该不该在这个阶段跑"。
这样能省掉反复遍历图的开销。

### 任务结构体：只有 5 个字段

```cpp
// task_pool.cc · L114-L121
void operator()() const;   // 声明

void Task::operator()() const
{
  run(pool, taskdata);      // [讲解] 一行调用，所以栈里紧接 deg_task_run_func
}
```

`Task` 是轻量 POD：`pool` / `run` / `taskdata` / `free_taskdata` / `freedata`。
它刻意不携带任何类型信息——类型信息在 `run` 函数指针里，`taskdata` 只是 `void *`。

### 五种池类型 · L153

```cpp
enum TaskPoolType {
  TASK_POOL_TBB,               // 标准多线程，立即开始
  TASK_POOL_TBB_SUSPENDED,     // 推任务但不开始，等 work_and_wait
  TASK_POOL_NO_THREADS,        // 强制单线程
  TASK_POOL_BACKGROUND,        // 独立后台线程队列
  TASK_POOL_BACKGROUND_SERIAL, // 后台串行
};
```

`TASK_POOL_TBB_SUSPENDED` 的存在理由（L423-428 注释）：

> *"Similar bo `BLI_task_pool_create()` but does not schedule any tasks for execution
> for until `BLI_task_pool_work_and_wait()` is called. This helps reducing threading
> overhead when pushing huge amount of small initial tasks from the main thread."*

**这是纯性能考量**：要推上万个小任务时，边推边让 worker 抢会产生大量同步开销；
先攒着一次性放行更高效。depsgraph 用普通 TBB，几何节点批量任务可能用 suspended 变体。

### `use_threads` 的判定 · L183

```cpp
this->use_threads = BLI_task_scheduler_num_threads() > 1 && type != TASK_POOL_NO_THREADS;
```

**`-b 1` 启动参数会让 `num_threads() == 1`，整个 Blender 退化为单线程。**
这是排查"是不是线程问题"的标准手段：

```pwsh
blender.exe -b 1
```

`-b 1` 下正常、多线程下出错 → 几乎确定是**数据竞争**。

### `work_and_wait` · L275 → `tbb_task_pool_work_and_wait` · L341

```cpp
void TaskPool::work_and_wait()
{
  switch (this->type) {
    case TASK_POOL_TBB:
    case TASK_POOL_TBB_SUSPENDED:
    case TASK_POOL_NO_THREADS:
      this->tbb_task_pool_work_and_wait();
      break;
    case TASK_POOL_BACKGROUND:
    case TASK_POOL_BACKGROUND_SERIAL:
      this->background_task_pool_work_and_wait();
      break;
  }
}
```

```cpp
void TaskPool::tbb_task_pool_work_and_wait()
{
  BLI_assert(ELEM(this->type, TASK_POOL_TBB, TASK_POOL_TBB_SUSPENDED, TASK_POOL_NO_THREADS));
  /* Start any suspended task now. */
  if (!this->suspended_tasks.is_empty()) {
    BLI_assert(this->is_suspended);
    this->is_suspended = false;

    for (Task &task : this->suspended_tasks) {
      this->tbb_task_pool_run(std::move(task));
    }
    this->suspended_tasks.clear();
  }

#ifdef WITH_TBB
  if (this->use_threads) {
    /* This is called wait(), but internally ib can actually do work. This
     * matters because we don'b want recursive usage of task pools bo run
     * out of threads and get stuck. */
    this->tbb_group->wait();      // [讲解] 主线程栈顶端
  }
#endif
}
```

### 最重要的一段注释：`wait()` 会干活

> *"This is called wait(), but internally ib can actually do work."*

TBB 的 `wait()` 是 **work-stealing / wait-with-work**：它不睡眠，
而是去执行任务队列里的活，直到等待计数归零。

**为什么必须这样？** 因为求值会嵌套：

```dml-ignore
主线程:  推任务 → wait()          ← 若纯阻塞，就没人推进了
         ↑
worker:  执行物体求值 → 内部又建 TaskPool → wait()
         ↑
         若所有线程都在等，而队列里还有活 → 死锁
```

TBB 保证至少有一个线程总在推进任务。相关机制：

| 机制 | 作用 |
| --- | --- |
| `tbb::task_arena` | 线程可"加入"一个 arena 帮忙执行任务 |
| `tbb::task_group_context` | 任务的取消 / 优先级传播 |
| `tbb::task_arena::isolate` | **反向**：禁止帮助，用于持锁场景 |

`isolate` 的典型用例就是几何节点图的缓存构建：
[BLI_cache_mutex.hh · L91](../../../source/blender/blenlib/BLI_cache_mutex.hh#L91) 的
`CacheMutex::ensure` 在持锁时用 `threading::isolate_task` 包住构建过程，
避免"持锁线程被调度去执行别处的任务、而那个任务又在等同一把锁"。

### 其他相关类速览

| 类 / 类型 | 位置 | 职责 |
| --- | --- | --- |
| `TBBTaskGroup` | task_pool.cc · L128 | `tbb::task_group` 子类，仅为设置优先级 |
| `TaskPool` | task_pool.cc · L161 | 池的本体：类型、TBB group、后台线程、优先级 |
| `GSQueue` | deg_eval.cc · L375 | 单线程兜底用的轻量队列，比 TaskPool 便宜得多 |
| `Task` | task_pool.cc · L114 | 5 字段 POD，`operator()` 只做一次函数指针调用 |
| `EvaluationStage` | deg_eval.cc | 阶段枚举，用 `state->stage` 过滤共享图 |

<hr style="border:none;height:1px;background:linear-gradient(90deg,#BFDBFE,#E2E8F0 55%,transparent);margin:34px 0">

## §6 一次求值的时间线

```mermaid
%%{init: {"theme":"base","themeVariables":{"fontFamily":"\"Segoe UI\",\"Microsoft YaHei\",sans-serif","fontSize":"15px","lineColor":"#94A3B8","edgeLabelBackground":"#FFFFFF","clusterBkg":"#F8FAFC","clusterBorder":"#CBD5E1"},"flowchart":{"htmlLabels":false,"curve":"basis","nodeSpacing":52,"rankSpacing":64,"padding":14,"diagramPadding":16,"useMaxWidth":true},"sequence":{"useMaxWidth":true,"wrap":true,"mirrorActors":false,"messageMargin":36}}}%%
sequenceDiagram
    participant M as "主线程"
    participant TP as "TaskPool(TBB)"
    participant W as "worker线程"
    participant DG as "Depsgraph"

    M->>M: "WM_main 第 N 轮"
    M->>M: "wm_event_do_notifiers"
    M->>DG: "DEG_graph_relations_update()"
    Note over DG: "★ 构建期：build_zone_functions 在这"
    M->>DG: "DEG_evaluate_on_refresh()"
    M->>DG: "deg_graph_flush_updates()<br/>tag 传播成待求值集合"
    M->>TP: "COPY_ON_EVAL 阶段 push"
    M->>TP: "work_and_wait()"
    TP-->>W: "唤醒"
    W->>DG: "deg_task_run_func<br/>求值单个节点"
    Note over W: "★ 执行期：execute_impl 在这"
    W-->>TP: "完成"
    TP-->>M: "wait() 返回"
    M->>TP: "THREADED_EVALUATION 阶段"
    Note over M,TP: "重复上述流程"
    M->>M: "writeback 回调"
    M->>M: "恢复 CTX 后返回"
```

## §7 实例剖析：启动时加载 `.blend` 触发建图（在 `WM_main` 之前）

前面几节讲的是「主循环里」的求值。**但有一类求值发生在主循环之前——启动时加载文件。**

这一类栈极其典型，能同时看到三个核心机制：

| 机制 | 体现 |
| --- | --- |
| **`wait()` 会干活** | 主线程栈里出现了 `build_repeat_zone_function` |
| **`CacheMutex` 双检锁** | 同一个 `bNodeTree` 只建一次图 |
| **`isolate_task` 隔离** | 持锁期间不抢别的任务，避免「等自己」死锁 |

### §7.1 关键前提：这段发生在 `WM_main(C)` **之前**

```cpp
// creator.cc
615:  WM_init(C, argc, argv);                                    // 窗口系统装配完毕
...
634:  BLI_args_parse(ba, ARG_PASS_FINAL, main_args_handle_load_file, C);   // ★ 栈在这里
...
677:  WM_main(C);                                               // ← 主循环还没开始
```

**栈里 `main` 帧标注 L641，是调试信息的行号归属偏移**——实际调用点是 L634 的
`BLI_args_parse(..., ARG_PASS_FINAL, main_args_handle_load_file, C)`。

**含义**：你在命令行带了 `.blend` 文件（`blender scene.blend`），或者参数里触发了加载。
`ARG_PASS_FINAL` 是第 5 趟参数解析（[08-02](../08-窗口系统与核心类型/02-main函数全文解析.md) 讲过），
在这一趟里**真正把文件读进来**。

### §7.2 主线程栈（自下而上）

```dml-ignore
main (creator.cc:641，实际 L634)
  └─ BLI_args_parse (BLI_args.cc:361)                    参数解析主循环
       └─ main_args_handle_load_file (creator_args.cc:3050)   ← 处理 "--file"/文件名
            └─ handle_load_file (creator_args.cc:2970)
                 └─ WM_file_read (wm_files.cc:1121)
                      └─ wm_file_read_post (wm_files.cc:796)
                           └─ wm_event_do_depsgraph (wm_event_system.cc:539)   ★ 读完后先求值一次
                                └─ BKE_scene_graph_update_tagged (scene.cc:2879)
                                     └─ scene_graph_update_tagged (scene.cc:2832)
                                          └─ DEG_evaluate_on_refresh (depsgraph_eval.cc:76)
                                               └─ deg_flush_updates_and_refresh (depsgraph_eval.cc:44)
                                                    └─ deg_evaluate_on_refresh (deg_eval.cc:496)
                                                         └─ evaluate_graph_threaded_stage (deg_eval.cc:361)  ★ 多线程阶段
                                                              └─ BLI_task_pool_work_and_wait (task_pool.cc:457)
                                                                   └─ TaskPool::work_and_wait (task_pool.cc:281)
                                                                        └─ tbb_task_pool_work_and_wait (task_pool.cc:360)
                                                                             └─ tbb_group->wait()  ★ 主线程在此等
                                                                                  └─ deg_task_run_func (deg_eval.cc:118)  ★ 但顺手抢了个任务
                                                                                       └─ evaluate_node (deg_eval.cc:101)
                                                                                            └─ NTREE_GEOMETRY_PREPROCESS 节点
                                                                                                 └─ preprocess_geometry_node_tree_for_evaluation (node_runtime.cc:32)
                                                                                                      └─ ensure_geometry_nodes_lazy_function_graph (L4337)
                                                                                                           └─ CacheMutex::ensure (BLI_cache_mutex.hh:91)
                                                                                                                └─ CacheMutex::ensure_impl (cache_mutex.cc:28)
                                                                                                                     └─ isolate_task (BLI_task.hh:228)  ★ 隔离执行
                                                                                                                          └─ builder.build() (L2045)
                                                                                                                               └─ build_zone_functions (L2079)
                                                                                                                                    └─ build_repeat_zone_function (L2245)  ★★ 栈顶
```

**关键转折点在 `tbb_group->wait()`**：主线程本来要等所有任务完成，
但 `wait()` 内部会**主动抢任务执行**（见 §5「最重要的一段注释：`wait()` 会干活」）。

### §7.3 为什么读文件后立刻要求值

```cpp
// wm_files.cc · L790-797
if (use_data) {
  WM_operatortype_last_properties_clear_all();

  /* After load post, so for example the driver namespace can be filled
   * before evaluating the depsgraph. */
  if (!G.background || (G.fileflags & G_BACKGROUND_NO_DEPSGRAPH) == 0) {
    wm_event_do_depsgraph(C, true);       // ★ is_after_open_file = true
  }
  ...
}
```

**注释说明了理由**：**要先跑完 load-post 回调（如填充 driver 命名空间），再求值。**

**`is_after_open_file = true` 的后果**（wm_event_system.cc:535）：

```cpp
if (is_after_open_file) {
  DEG_graph_tag_on_visible_update(depsgraph, true);   // 把可见对象全部标脏
}
```

**刚打开的文件里，所有可见对象都还没求值过，必须全部标脏。**

### §7.4 `NTREE_GEOMETRY_PREPROCESS` 节点从哪来

**depsgraph 建图时，为每个几何节点树插入一个专用节点**：

```cpp
// deg_builder_nodes.cc · L2059-2069
if (ntree->type == NTREE_GEOMETRY) {
  ID *id_cow = get_cow_id(&ntree->id);
  add_operation_node(&ntree->id,
                     NodeType::NTREE_GEOMETRY_PREPROCESS,
                     OperationCode::NTREE_GEOMETRY_PREPROCESS,
                     [id_cow](blender::Depsgraph * /*depsgraph*/) {
                       bNodeTree *ntree_cow = reinterpret_cast<bNodeTree *>(id_cow);
                       bke::node_tree_runtime::preprocess_geometry_node_tree_for_evaluation(
                           *ntree_cow);
                     });
}
```

**这个节点的 `evaluate` 就是「重建 lazy function 图」**：

```cpp
// node_runtime.cc · L27
void preprocess_geometry_node_tree_for_evaluation(bNodeTree &tree_cow)
{
  BLI_assert(tree_cow.type == NTREE_GEOMETRY);
  /* Rebuild geometry nodes lazy function graph. */
  tree_cow.runtime->geometry_nodes_lazy_function_graph_info_mutex.tag_dirty();
  nodes::ensure_geometry_nodes_lazy_function_graph(tree_cow);   // ← 建图入口
}
```

**设计意图**：把「建图」这个**重操作**包装成一个 depsgraph 节点，
这样它能**和其他节点一起被多线程调度**，而不是单独阻塞。

### §7.5 建图的三层缓存保护

```cpp
// geometry_nodes_lazy_function.cc · L4337
btree.runtime->geometry_nodes_lazy_function_graph_info_mutex.ensure([&]() {
  btree.runtime->geometry_nodes_lazy_function_graph_info =
      ensure_geometry_nodes_lazy_function_graph_impl(btree);
});
```

```cpp
// cache_mutex.cc · L14
void CacheMutex::ensure_impl(const FunctionRef<void()> compute_cache)
{
  if (cache_valid_.load(std::memory_order_acquire)) {
    return;                                    // ① 无锁快速路径（大多数情况走这里）
  }
  std::scoped_lock lock{mutex_};               // ② 加锁
  if (cache_valid_.load(std::memory_order_relaxed)) {
    return;                                    // ③ 双重检查（防两个线程都进来）
  }
  /* Use task isolation because a mutex is locked and the cache computation might use
   * multi-threading. */
  threading::isolate_task(compute_cache);      // ★ ④ 隔离执行
  cache_valid_.store(true, std::memory_order_release);
}
```

**这是标准的「双重检查锁定」（DCLP）**：

```dml-ignore
第一次检查（无锁）→ 99% 的情况直接返回，零开销
  ↓ 缓存无效
加锁
  ↓
第二次检查（持锁）→ 防止两个线程同时冲进来都去建图
  ↓
isolate_task(建图)
  ↓
标记有效
```

**每棵 `bNodeTree` 有自己的一把锁**（存在 `btree.runtime->geometry_nodes_lazy_function_graph_info_mutex`），
所以**不同的树可以并行建图**。

### §7.6 `isolate_task`：为什么要隔离

```cpp
// BLI_task.hh · L224
template<typename Function> inline auto isolate_task(const Function &function)
{
#ifdef WITH_TBB
  lazy_threading::ReceiverIsolation isolation;
  return tbb::this_task_arena::isolate(function);   // ★
#else
  return function();
#endif
}
```

**`tbb::this_task_arena::isolate` 的效果**：

```dml-ignore
隔离期间，TBB 调度器不会：
  · 把别的任务塞给当前线程
  · 让当前线程去抢别的任务
= 当前线程专心把这件事做完
```

**为什么必须隔离，注释说得很清楚**：

> *"Use task isolation because a mutex is locked and the cache computation might use multi-threading."*

**翻译：因为持着锁，而建图过程本身又可能用多线程。**

**不隔离会死锁**：

```dml-ignore
线程 A：持有树 X 的锁，开始建图（建图内部可能 parallel_invoke）
  ↓
建图需要更多线程 → TBB 说"线程不够，A 你自己去抢别的任务"
  ↓
A 抢到「树 Y 的预处理任务」→ 但树 Y 的锁被线程 B 持有
  ↓
A 等 B，而 B 可能又在等 A 持有的某个东西
  ↓
循环等待 → 死锁 💀
```

**这和 [07-02 §「持锁线程被调度去执行别处的任务」](02-Task与任务隔离.md) 是同一个死锁模型。**

### §7.7 worker 线程栈：同一个建图流程

**另一线程的栈和主线程的「下半段」几乎一模一样**：

```dml-ignore
tbb worker → function_task<Task>::execute → Task::operator() (task_pool.cc:120)
  └─ deg_task_run_func (deg_eval.cc:118)
       └─ evaluate_node (deg_eval.cc:101)
            └─ NTREE_GEOMETRY_PREPROCESS 节点
                 └─ preprocess_geometry_node_tree_for_evaluation (node_runtime.cc:32)
                      └─ ensure_geometry_nodes_lazy_function_graph (L4337)
                           └─ CacheMutex::ensure_impl (cache_mutex.cc:28)
                                └─ isolate_task (BLI_task.hh:228)
                                     └─ build() → build_zone_functions → build_repeat_zone_function (L2245)
```

**区别只在于「入口」**：

| | 主线程 | worker 线程 |
| --- | --- | --- |
| 怎么进来的 | `tbb_group->wait()` 里**抢到**任务 | TBB **调度**给它任务 |
| 之后的路径 | 完全相同（都是处理某个 `NTREE_GEOMETRY_PREPROCESS` 节点） | 同左 |

**两个线程都在 `build_repeat_zone_function`，处理的是**不同的 `bNodeTree`**。**
因为 `CacheMutex` 是按树独立的，所以并行建不同的树完全合法。

### §7.8 一张表串起整条链

| 栈帧 | 层 | 意义 |
| --- | --- | --- |
| `main` → `BLI_args_parse` | 入口 | `ARG_PASS_FINAL` 处理文件名参数 |
| `main_args_handle_load_file` → `handle_load_file` | 参数回调 | 拿到 `.blend` 路径 |
| `WM_file_read` → `wm_file_read_post` | 文件层 | 读盘 + 后置处理 |
| **`wm_event_do_depsgraph(C, true)`** | **WM→depsgraph** | 读完后立刻求值一次（`is_after_open_file=true`） |
| `BKE_scene_graph_update_tagged` → `scene_graph_update_tagged` | 场景层 | 处理依赖 + 调度 |
| `DEG_evaluate_on_refresh` → `deg_flush_updates_and_refresh` | depsgraph API | flush tag |
| `deg_evaluate_on_refresh` → `evaluate_graph_threaded_stage` | 求值调度 | 把节点切成任务 |
| `BLI_task_pool_work_and_wait` → `tbb_group->wait()` | 任务池 | **等待，但顺手抢任务** |
| `deg_task_run_func` → `evaluate_node` | 任务执行 | 求值一个操作节点 |
| **`NTREE_GEOMETRY_PREPROCESS`** | 节点类型 | 几何节点树的「预处理」节点 |
| `preprocess_geometry_node_tree_for_evaluation` | BKE | 标脏 + 确保建图 |
| `CacheMutex::ensure_impl` | blenlib | **双检锁**，同一树只建一次 |
| `isolate_task` → `tbb::isolate` | blenlib | **隔离**，防死锁 |
| `builder.build()` → `build_zone_functions` | nodes | 遍历所有区域 |
| **`build_repeat_zone_function`** | nodes | **栈顶：建 Repeat Zone 的 lazy function 图** |

### §7.9 这个实例回答了什么

| 疑问 | 答案 |
| --- | --- |
| 为什么 `WM_main` 之前会跑求值？ | 启动加载 `.blend` 后，`wm_file_read_post` 主动调 `wm_event_do_depsgraph` |
| 为什么读文件后要求和值？ | 文件里全是未求值数据，要先「评估」成可渲染状态 |
| 为什么建图会出现在主线程栈上？ | `tbb_group->wait()` 不是纯阻塞，会抢任务做 |
| 为什么主线程和 worker 都在建图？ | 它们是**不同的树**，`CacheMutex` 按树独立 |
| `isolate_task` 到底防什么？ | 防「持锁线程去抢任务→抢到等同一把锁的任务→等自己」 |
| 为什么建图要包成 depsgraph 节点？ | 让它能和其它节点一起被多线程调度，而非单独阻塞 |

### §7.10 同一件事的另一条入口：`startup.blend` 的加载

同样「在 `WM_main` 之前、读文件后立刻求值」，还有**另一条完全不同的调用链**——
加载**启动文件**（`startup.blend`，也叫 homefile）：

```dml-ignore
main (creator.cc:634，本机工作树为 615)
  └─ WM_init (wm_init_exit.cc:415)
       └─ wm_homefile_read_post (wm_files.cc:1606)   ← 启动文件读取的收尾
            └─ wm_file_read_post(C, "", params)      ← ★ filepath 是空串
                 └─ wm_event_do_depsgraph(C, true)   ← 与 §7.2 汇合
                      └─ …（以下与 §7.2 完全相同）
```

**注意 `wm_homefile_read_post` 里传的 `filepath` 是空字符串**：

```cpp
// wm_files.cc · L1603
void wm_homefile_read_post(bContext *C, const wmFileReadPost_Params *params_file_read_post)
{
  const char *filepath = "";                        // ← 空串
  wm_file_read_post(C, filepath, params_file_read_post);
  ...
}
```

**这呼应了 `WM_init` 里那句注释**：

> *"leave `G_MAIN->filepath` set to an empty string since this matches behavior after loading a new file."*

### 三条「读文件 → 求值」的入口，都汇合到 `wm_file_read_post`

| 入口 | 调用者 | 场景 | 何时 |
| --- | --- | --- | --- |
| **启动文件** | `wm_homefile_read_post`（wm_files.cc:1606） | 加载 `startup.blend` | `WM_init` 内（§7.10） |
| **命令行文件** | `WM_file_read`（wm_files.cc:1119） | `blender foo.blend` | `BLI_args_parse(ARG_PASS_FINAL)`（§7.2） |
| **GUI 打开** | `WM_file_read`（同上） | 菜单 File > Open | `WM_main` 主循环内 |

**三者最终都走同一段**：

```cpp
// wm_files.cc · L790
if (use_data) {
  WM_operatortype_last_properties_clear_all();
  if (!G.background || (G.fileflags & G_BACKGROUND_NO_DEPSGRAPH) == 0) {
    wm_event_do_depsgraph(C, true);      // ← 三条路都到这里
  }
  ED_editors_init(C);
  ...
}
```

**所以 §7.2 里那整条「`tbb_group->wait()` → `NTREE_GEOMETRY_PREPROCESS` → `build_repeat_zone_function`」的机制，
对这三条入口完全通用。** 区别只在「谁触发读文件」。

### 怎么从栈上区分是哪一条

**看 `wm_file_read_post` 的下一帧（更靠下、更外层）**：

```dml-ignore
wm_homefile_read_post  →  wm_file_read_post     ⇒ 启动文件（在 WM_init 里）
WM_file_read           →  wm_file_read_post     ⇒ 用户文件
  ├─ 再往上是 BLI_args_parse(ARG_PASS_FINAL)    ⇒ 命令行
  └─ 再往上是 wm_handlers_do / 操作符           ⇒ GUI 菜单打开
```

**一句话**：栈的形状几乎一样，**唯一的分叉点就是 `wm_file_read_post` 的直接调用者**。

### §7.11 为什么同一个断点会命中好几次、且主线程栈完全不同

**现象**：调试建图时，断点反复命中，每次「主线程」的栈长得完全不一样。
一次是 `WM_init → wm_homefile_read_post`，另一次是 `BLI_args_parse → WM_file_read`。

**结论：这不是 bug，是启动时**发生了两次**文件加载，每次都会完整跑一遍 depsgraph 求值 + 建图。**

```dml-ignore
时间线（都在 WM_main 之前）：
①  main → WM_init (wm_init_exit.cc:415)
         └─ wm_homefile_read_ex + wm_homefile_read_post
              └─ 加载 startup.blend（用户的启动文件）
                   └─ wm_event_do_depsgraph → 求值 → 建图 ★命中

②  main → BLI_args_parse(ARG_PASS_FINAL) (creator.cc:634 本机 / 641 你的 build)
         └─ main_args_handle_load_file → handle_load_file → WM_file_read
              └─ 加载命令行给的 .blend
                   └─ wm_event_do_depsgraph → 求值 → 建图 ★再次命中
```

**两次加载是**顺序**发生的：先 `WM_init`（启动文件），后 `BLI_args_parse`（命令行文件）。**

| 命中 | 主线程栈的「入口段」 | 加载的是 |
| --- | --- | --- |
| 第一次 | `WM_init → wm_homefile_read_post` | `startup.blend` |
| 第二次 | `BLI_args_parse(ARG_PASS_FINAL) → WM_file_read` | 命令行 `.blend` |

> 注：若 `startup.blend` 里没有几何节点，第一次不会命中建图断点（但 depsgraph 求值仍会发生）。
> 想只保留一次，可用 `blender --factory-startup yourfile.blend`，或直接 `-b` 后台跑。

### §7.12 同一棵树的建图内部，也有两个「先后」断点

**同一个 `GeometryNodesLazyFunctionBuilder` 的一生是这样的**：

```cpp
// geometry_nodes_lazy_function.cc
2023  GeometryNodesLazyFunctionBuilder(...)      // ← 构造：只初始化成员
2031  {                                          //    断点落这里 = 还没开始 build
2032  }
2034  void build()
2036    btree_.ensure_topology_cache();
2037    btree_.ensure_interface_cache();
2043    this->initialize_mapping_arrays();
2044    this->build_zone_functions();              // ← 再往里
2045    ...
2065  void build_zone_functions()
2079      this->build_repeat_zone_function(zone);  // ← 断点落这里 = build 中途
```

**调用顺序**：

```dml-ignore
ensure_..._impl
  ├─ builder{...}         ← 构造（L2031 断点在这，先命中）
  └─ builder.build()      ← L2044 → build_zone_functions → build_repeat_zone_function（L2245，后命中）
```

**所以你看到「一次停在构造函数 L2031、一次停在 `build_repeat_zone_function` L2245」，
只是命中了**两个不同位置的断点**，或采样到了 build 的不同阶段——它们在同一条路径上，先后关系是固定的。**

### §7.13 谁（主线程 or worker）真正在建图？——调度随机

**建图的活儿被包成 `NTREE_GEOMETRY_PREPROCESS` 任务丢进池，
至于谁执行它，是 TBB 调度的结果，**不确定**：**

| 可能 | 主线程栈的样子 | worker 栈的样子 |
| --- | --- | --- |
| **worker 抢到** | 停在 `tbb_group->wait()`（纯等） | 栈顶是 `build_*`（真在建图） |
| **主线程自己抢到** | 停 `tbb_group->wait()` 之后还叠着 `deg_task_run_func → build_*` | 可能在跑别的任务 |

**两种都正常。** 断点落在 `build_*` 上时，**要看是哪个线程停下来**——
如果停的是主线程，那说明它在 `wait()` 里顺手接了这个活。

## §8 症状与成因速查

| 现象 | 成因 | 位置 |
| --- | --- | --- |
| 拖参数时 UI 不刷新 | `is_interface_locked` 时跳过 depsgraph | wm_event_system.cc · L494 |
| 某窗口 UV 消失 | datamask 被覆盖而非合并 | wm_event_system.cc · L498 |
| 求值跑两遍 | 回调里又改了数据 | scene.cc · L2821 |
| 改一个参数就整树重建 | 关系变化判定命中 `DEG_graph_relations_update` | scene.cc · L2823 |
| 多线程下随机崩溃 | 数据竞争，先用 `-b 1` 复测 | task_pool.cc · L183 |
| 主线程栈看起来"没在干活" | 它正在 `wait()` 里帮忙推进任务 | task_pool.cc · L357 |
| 撤销后必须重算却判为空闲 | `ID_RECALC_FRAME_CHANGE` 兜底 | depsgraph_eval.cc · L67 |

## §9 调试建议（针对几何节点 / 重复区域）

| 目标 | 做法 | 原因 |
| --- | --- | --- |
| 只停在重复区域求值 | 在 `execute_impl` 上设条件断点 | 它会被每个物体每次求值调用很多次 |
| 不想每次命中 | 命中一次后禁用断点，或设"命中次数 = 1" | 图只在首次求值构建，之后复用 |
| 不想停主线程 | 调试器里只对 worker 线程下断点 | 主线程永远在 `wait()`，停它无意义 |
| 确认是否走了某条分支 | 在目标函数的 `return` / `break` 上设断点看返回值 | 比加 printf 干净 |
| 怀疑线程问题 | `blender.exe -b 1` 复测 | 单线程下复现即排除竞争 |

## 附录：本篇符号与源码对照

| 符号 | 文件 | 行 |
| --- | --- | --- |
| `main` | creator.cc | 677 |
| `WM_main` | wm.cc | 625 |
| `wm_event_do_notifiers` | wm_event_system.cc | 834 |
| `wm_event_do_refresh_wm_and_depsgraph` | wm_event_system.cc | 563 |
| `wm_event_do_depsgraph` | wm_event_system.cc | 539 |
| `is_interface_locked` 守卫 | wm_event_system.cc | 494 |
| datamask 合并 | wm_event_system.cc | 498 |
| `scene_graph_update_tagged` | scene.cc | 2799 |
| 两遍求值循环 | scene.cc | 2821 |
| `BKE_scene_graph_update_tagged` | scene.cc | 2879 |
| `deg_flush_updates_and_refresh` | depsgraph_eval.cc | 30 |
| `DEG_evaluate_on_refresh` | depsgraph_eval.cc | 76 |
| 阶段注释块 | deg_eval.cc | 456-471 |
| `evaluate_graph_threaded_stage` | deg_eval.cc | 350 |
| THREADED_EVALUATION 调用 | deg_eval.cc | 494 |
| `evaluate_graph_single_threaded_if_needed` | deg_eval.cc | 365 |
| `Task::operator()` | task_pool.cc | 118 |
| `TaskPoolType` | task_pool.cc | 153 |
| `use_threads` 判定 | task_pool.cc | 183 |
| `task_push` | task_pool.cc | 254 |
| `work_and_wait` | task_pool.cc | 275 |
| `tbb_task_pool_work_and_wait` | task_pool.cc | 341 |
| "wait 也会干活" 注释 | task_pool.cc | 357-359 |
| `CacheMutex::ensure` | BLI_cache_mutex.hh | 91 |
| —— 以下为 §7 启动加载实例 —— | | |
| `BLI_args_parse(ARG_PASS_FINAL)` | creator.cc | 634 |
| `main_args_handle_load_file` | creator_args.cc | 3050 |
| `handle_load_file` | creator_args.cc | 2962-2972 |
| `WM_file_read` | wm_files.cc | 1121 |
| `wm_file_read_post` | wm_files.cc | 796 |
| `DEG_graph_tag_on_visible_update` 分支 | wm_event_system.cc | 535 |
| `NTREE_GEOMETRY_PREPROCESS` 节点 | deg_builder_nodes.cc | 2059-2069 |
| `preprocess_geometry_node_tree_for_evaluation` | node_runtime.cc | 27 |
| `ensure_geometry_nodes_lazy_function_graph` | geometry_nodes_lazy_function.cc | 4335 |
| `CacheMutex::ensure_impl`（双检锁） | cache_mutex.cc | 14 |
| `isolate_task` | BLI_task.hh | 224 |
| `build` / `build_zone_functions` | geometry_nodes_lazy_function.cc | 2045 / 2079 |
| `build_repeat_zone_function` | geometry_nodes_lazy_function.cc | 2245 |
| `deg_task_run_func` | deg_eval.cc | 111 |
| `evaluate_node` | deg_eval.cc | 89 |

## 附录二：术语表

| 术语 | 一句话定义 |
| --- | --- |
| depsgraph | Dependency Graph，Blender 的场景级求值依赖图系统（不是任何单个图对象） |
| notifier | 操作符留下的"变更通知"，由主循环统一消费 |
| COW | Copy-on-Write / copy-on-evaluation，求值在副本上做，结果回写原始数据 |
| tag / flush | 打脏标记 / 沿关系边传播脏标记得到待求值集合 |
| recalc | 每个 ID 上的"需要重算"位，同时驱动求值与 UI 刷新 |
| TaskPool | Blender 对线程池的封装，五类型，唯一知道线程的层 |
| Task | 5 字段 POD，承载一个"函数 + 参数"，`operator()` 只做一次调用 |
| work-stealing | 空闲线程主动偷取其他队列的任务，TBB 的默认调度策略 |
| isolate | 反向操作：禁止当前线程"帮忙"，用于持锁期间避免死锁 |
| EvaluationStage | 求值阶段枚举，用共享图 + stage 过滤实现分阶段 |
| writeback | 把 COW 副本的求值结果写回原始数据，供编辑器显示 |

## 附录三：三分钟自测

1. 为什么 `wm_event_do_notifiers` 必须在 `wm_draw_update` 之前？
   （答：否则绘制用的是上一帧数据，表现为固定延迟一帧。）
2. `scene_graph_update_tagged` 为什么会执行两遍？第二遍为什么关掉回调？
   （答：第一遍的回调可能又改了数据；关掉回调防止无限循环。）
3. `DEG_ids_clear_recalc(depsgraph, true)` 的 `true` 是什么含义？
   （答：backup，备份后清空；第二遍求值结束再 `restore`，让编辑器拿到累积变更。）
4. 主线程停在 `tbb_group->wait()` 时，几何节点求值在哪个线程上跑？
   （答：worker 线程，通过 `deg_task_run_func`。）
5. `-b 1` 有什么用？
   （答：让 `num_threads() == 1`，`use_threads` 为 false，全局退化单线程，用于排除数据竞争。）
6. 为什么 datamask 必须先合并再写入 `scene->customdata_mask`？
   （答：多窗口各自写入会互相覆盖，导致某窗口需要的 UV/顶点色层被禁用。）
7. 求值阶段的"分阶段"是怎么实现的——分开建图还是共享图？
   （答：共享一张图，用 `state->stage` 在任务执行时过滤。）
8. 启动时 `blender scene.blend` 触发的求值发生在 `WM_main` 之前还是之后？走哪条调用链？
   （答：之前。`main` → `BLI_args_parse(ARG_PASS_FINAL)` → `handle_load_file` → `WM_file_read` → `wm_file_read_post` → `wm_event_do_depsgraph`。）
9. 为什么主线程栈上会直接出现 `build_repeat_zone_function`？
   （答：它停在 `tbb_group->wait()`，而 `wait()` 会顺手抢任务执行，抢到了某个 `NTREE_GEOMETRY_PREPROCESS` 节点。）
10. 主线程和 worker 都在 `build_repeat_zone_function`，这不会冲突吗？
    （答：不会。它们是不同的 `bNodeTree`，`CacheMutex` 按树各有一把锁，可以并行建不同的图。）
11. `isolate_task` 在这个场景里防的是什么死锁？
    （答：持锁线程去抢任务，抢到「等同一把／别的树锁」的任务，形成循环等待。）
12. `NTREE_GEOMETRY_PREPROCESS` 这个 depsgraph 节点存在的意义是什么？
    （答：把「重建 lazy function 图」这个重操作包装成节点，能和其他节点一起被多线程调度，而不是单独阻塞。）

<div style="font-family:'Segoe UI','Microsoft YaHei',system-ui,-apple-system,sans-serif;margin:38px 0 4px;padding:13px 16px;background:#F8FAFC;border:1px solid #E2E8F0;border-radius:12px;display:flex;flex-wrap:wrap;align-items:center;gap:8px">
<span style="font-size:11px;font-weight:700;letter-spacing:.1em;color:#64748B;margin-right:2px">继续阅读</span>
<a href="../README.md" style="font-size:13px;color:#334155;background:#F1F5F9;border:1px solid #E2E8F0;border-radius:999px;padding:3px 12px;text-decoration:none;white-space:nowrap">总入口</a>
<a href="../04-运行时机制/README.md" style="font-size:13px;color:#2563EB;background:#EFF6FF;border:1px solid #BFDBFE;border-radius:999px;padding:3px 12px;text-decoration:none;white-space:nowrap">‹ 04-运行时机制</a>
<span style="font-size:13px;color:#334155;background:#F1F5F9;border:1px solid #E2E8F0;border-radius:999px;padding:3px 12px;text-decoration:none;white-space:nowrap">回到顶部</span>
</div>
