# WS-06 GPU 后端与线程上下文

<div style="font-family:'Segoe UI','Microsoft YaHei',system-ui,-apple-system,sans-serif;display:flex;flex-wrap:wrap;align-items:center;gap:8px;margin:16px 0 20px;padding:10px 14px;background:#F8FAFC;border:1px solid #E2E8F0;border-radius:12px">
<span style="font-size:11px;font-weight:700;letter-spacing:.1em;color:#64748B;margin-right:2px">导航</span>
<a href="../README.md" style="font-size:13px;color:#334155;background:#F1F5F9;border:1px solid #E2E8F0;border-radius:999px;padding:3px 12px;text-decoration:none;white-space:nowrap">总入口</a>
<a href="./README.md" style="font-size:13px;color:#2563EB;background:#EFF6FF;border:1px solid #BFDBFE;border-radius:999px;padding:3px 12px;text-decoration:none;white-space:nowrap">本章 08-窗口系统与核心类型</a>
<a href="./01-WM主循环与核心数据类.md" style="font-size:13px;color:#7A3AED;background:#F5F3FF;border:1px solid #DDD6FE;border-radius:999px;padding:3px 12px;text-decoration:none;white-space:nowrap">‹ WM主循环与核心数据类</a>
</div>

<div style="font-family:'Segoe UI','Microsoft YaHei',system-ui,-apple-system,sans-serif;margin:18px 0 22px;padding:14px 18px;background:#F5F3FF;border-left:4px solid #7C3AED;border-radius:10px">

**基准说明**：Blender **5.4.0-alpha** 本地工作树。

本文解剖 [`source/blender/gpu/intern/gpu_context.cc`](../../../source/blender/gpu/intern/gpu_context.cc) 的核心状态管理：

1. `thread_local Context *active_ctx` —— 为什么必须线程私有？
2. `static GPUBackend *g_backend` —— 为什么是全局唯一？
3. `GPUBackend` 的四个子类与抽象类指针
4. `GPU_render_begin/end` 的**真实用途**（Metal 的 autoreleasepool）
5. GPU shader `printf` 为什么这么复杂

</div>

## §1 `thread_local` 是什么

```cpp
// gpu_context.cc · L59
static thread_local Context *active_ctx = nullptr;
```

### 1.1 三种存储期

| 存储期 | 写法 | 何时创建/销毁 |
| --- | --- | --- |
| **自动**（栈） | `int x;` 在函数内 | 进入作用域 / 离开 |
| **静态** | `static int x;`（全局或函数内） | 程序启动 / 退出，**全程序一份** |
| **线程** | `thread_local int x;` | **线程创建 / 线程结束，每线程一份** |

```cpp
static int a = 0;               // 所有线程共享 a（要加锁）
static thread_local int b = 0;  // 每个线程自己的 b（无需加锁）
```

```dml-ignore
线程 A:  b = 1  →  A 的 b 是 1
线程 B:  b = 2  →  B 的 b 是 2
线程 A:  读 b   →  1     ← 互不影响
```

### 1.2 `static` + `thread_local` 各管一件事

```cpp
static thread_local Context *active_ctx;
 │        │
 │        └── 存储期：每线程一份
 └─────────── 链接性：内部（只本 .cc 可见）
```

**这两个关键字不冲突**——`static` 在这里只管「符号可见性」，
`thread_local` 管「存储期」。

> ⚠️ 别把「函数内 `static`」（程序级生命周期）和这里的 `static`（内部链接）搞混。
> 它们是同一个关键字的不同用法（见 [05 §6](05-内存模型与Global与类型注册.md)）。

### 1.3 为什么 `active_ctx` 必须是 `thread_local`

**因为 GPU 上下文天然是「线程绑定」的。**

OpenGL 的 current context、Vulkan 的 `VkDevice` 命令缓冲、Metal 的
`MTLCommandQueue` —— 这些**在 API 层就是 per-thread 状态**。

```dml-ignore
主线程：   active_ctx → 主窗口的 GL context
渲染线程： active_ctx → 渲染专用的 GL context
```

**如果共用一个全局变量**：

```dml-ignore
主线程 set A
渲染线程 set B
主线程 读  →  拿到 B   → 💥 用了别的线程的 context
```

**这就是 `GPU_context_active_set` 里 `deactivate/activate` 的原因**：

```cpp
// gpu_context.cc · L244
void GPU_context_active_set(GPUContext *ctx_)
{
  Context *ctx = unwrap(ctx_);

  if (active_ctx) {
    GPU_shader_unbind();
    active_ctx->deactivate();      // ← 旧 context 退出
  }

  active_ctx = ctx;                // ★ 赋值

  if (ctx) {
    ctx->activate();               // ← 新 context 激活
    ctx->shader_builtin_srgb_is_dirty = true;
  }
}
```

**注意 `shader_builtin_srgb_is_dirty = true` 那一行**，注释解释了理由：

> *"It can happen that the previous context drew with a different color-space.
> In the case where the new context is drawing with the same shader that was previously bound
> (shader binding optimization), the uniform would not be set again because the dirty flag
> would not have been set... (see #137855)"*

**翻译**：不同 context 可能有不同色彩空间。如果切换后复用同一个 shader，
uniform 不会重设（因为 dirty 标志没变）→ 用错色彩空间。所以强制标脏。

### 1.4 `active_ctx` 的完整生命周期

| 时机 | 代码 | 值 |
| --- | --- | --- |
| 程序启动 | `static thread_local ... = nullptr` | `nullptr` |
| 线程启动 | 每个新线程第一个 `GPU_context_active_set` | 该线程的 context |
| **创建 context** | `GPU_context_create` → `GPU_context_active_set`（L210） | 新分配的值 |
| **切换 context** | 同 `GPU_context_active_set`（L253） | 新值 |
| **销毁 context** | `GPU_context_discard`（L231） | 置 `nullptr` |
| 线程结束 | 自动销毁（POD 指针，无析构） | — |

**读取入口**：

```cpp
// gpu_context.cc · L127
Context *Context::get()
{
  return active_ctx;      // ← 就是这一行
}

// L267
GPUContext *GPU_context_active_get()
{
  return wrap(Context::get());
}
```

### 1.5 `GPU_context_create` 的完整流程

```cpp
// gpu_context.cc · L193
GPUContext *GPU_context_create(...)
{
  {
    std::scoped_lock lock(backend_users_mutex);
    if (num_backend_users == 0) {
      /* Automatically create backend when first context is created. */
      gpu_backend_create();          // ★ 第一个 context → 惰性创建后端
    }
    num_backend_users++;             // ★ 引用计数
  }

  ...

  Context *ctx = GPUBackend::get()->context_alloc(ghost_window, ghost_context);
  GPU_context_active_set(wrap(ctx));     // ★ active_ctx = ctx
  draw::DebugDraw::get().acquire();

  return wrap(ctx);
}
```

**销毁时反向**：

```cpp
// L217
void GPU_context_discard(GPUContext *ctx_)
{
  Context *ctx = unwrap(ctx_);
  BLI_assert(active_ctx == ctx);    // ★ 断言：必须是当前 active

  draw::DebugDraw::get().release();

  GPUBackend *backend = GPUBackend::get();
  printf_end(ctx);
  backend->render_end();
  delete ctx;
  active_ctx = nullptr;             // ★ 置空

  {
    std::scoped_lock lock(backend_users_mutex);
    num_backend_users--;
    if (num_backend_users == 0) {
      /* Discard backend when last context is discarded. */
      gpu_backend_discard();        // ★ 最后一个 context → 销毁后端
    }
  }
}
```

**这是一个「引用计数式」生命周期**：

```dml-ignore
context 1 创建 → num=1，创建 backend
context 2 创建 → num=2
context 1 销毁 → num=1
context 2 销毁 → num=0，销毁 backend
```

<hr style="border:none;height:1px;background:linear-gradient(90deg,#BFDBFE,#E2E8F0 55%,transparent);margin:34px 0">

## §2 `g_backend` 为什么是全局唯一

```cpp
// gpu_context.cc · L367
static GPUBackend *g_backend = nullptr;
static GHOST_ISystem *g_ghost_system = nullptr;

// L642
GPUBackend *GPUBackend::get()
{
  return g_backend;
}
```

### 2.1 与 `active_ctx` 的对照

| | `active_ctx` | `g_backend` |
| --- | --- | --- |
| 存储期 | **`thread_local`**（每线程一份） | **`static`**（全程序一份） |
| 是什么 | 「**当前线程**在用哪个 context」 | 「**整个进程**用哪个 GPU 后端」 |
| 数量 | 每线程一个 | 全进程一个 |
| 为什么 | context 是线程绑定的 | 后端管理驱动/编译器/内存池，**必须共享** |

### 2.2 为什么后端必须共享

```dml-ignore
g_backend（全局唯一）
  └─ GLBackend / VKBackend / MTLBackend 实例
       ├─ ShaderCompiler      ← 编译着色器（缓存要共享）
       ├─ 内存池 / 资源管理   ← 显存分配要统一
       ├─ GPU 能力查询        ← 驱动信息只查一次
       └─ context_alloc()     ← 为各线程分配 context
```

**如果每个线程各建一个后端**：

| 后果 | 说明 |
| --- | --- |
| 着色器编译缓存重复 | 每个线程重编一遍，浪费 |
| 显存池分裂 | 无法共享大块分配 |
| 驱动状态重复初始化 | 浪费启动时间 |

### 2.3 `g_backend` 何时赋值

**只在 `gpu_backend_create()`（L566）里**：

```cpp
static void gpu_backend_create()
{
  BLI_assert(g_backend == nullptr);       // ← 只能创建一次
  BLI_assert(GPU_backend_supported());

  switch (g_backend_type) {
#ifdef WITH_OPENGL_BACKEND
    case GPU_BACKEND_OPENGL:
      g_backend = MEM_new<GLBackend>(__func__);     // ★
      break;
#endif
#ifdef WITH_VULKAN_BACKEND
    case GPU_BACKEND_VULKAN:
      g_backend = MEM_new<VKBackend>(__func__);
      break;
#endif
#ifdef WITH_METAL_BACKEND
    case GPU_BACKEND_METAL:
      g_backend = MEM_new<MTLBackend>(__func__);
      break;
#endif
    case GPU_BACKEND_NONE:
      g_backend = MEM_new<DummyBackend>(__func__);
      break;
    default:
      BLI_assert(0);
      break;
  }
}
```

**这是**工厂模式**：根据 `g_backend_type` 创建对应子类。**

### 2.4 其他相关全局变量

```cpp
// L362-L368
static GPUBackendType g_backend_type = GPU_BACKEND_OPENGL;         // 用户选择的后端类型
static std::optional<GPUBackendType> g_backend_type_override;      // 命令行覆盖
static std::optional<bool> g_backend_type_supported;               // 是否支持（缓存）
static std::optional<GHOST_GPUDevice> g_preferred_device_override;  // 指定 GPU 设备
static std::optional<int> g_vsync_override;                         // vsync 覆盖
static GPUBackend *g_backend = nullptr;                             // ★ 后端实例
static GHOST_ISystem *g_ghost_system = nullptr;                     // GHOST 系统句柄
```

**注意 `g_backend_type`（枚举）和 `g_backend`（实例）是两回事**：

| 变量 | 类型 | 含义 |
| --- | --- | --- |
| `g_backend_type` | `GPUBackendType` | **要哪种**（OpenGL / Vulkan / Metal / None） |
| `g_backend` | `GPUBackend *` | **实际那个实例** |

<hr style="border:none;height:1px;background:linear-gradient(90deg,#BFDBFE,#E2E8F0 55%,transparent);margin:34px 0">

## §3 `GPUBackend` 的四个子类

### 3.1 子类清单

| 子类 | 文件 | 平台/场景 |
| --- | --- | --- |
| **`GLBackend`** | `gpu/opengl/gl_backend.hh:43` | OpenGL（跨平台，默认） |
| **`VKBackend`** | `gpu/vulkan/vk_backend.hh:29` | Vulkan |
| **`MTLBackend`** | `gpu/metal/mtl_backend.hh:27` | macOS Metal |
| **`DummyBackend`** | `gpu/dummy/dummy_backend.hh:21` | 无 GPU（`-b` 无头） |

**编译期由 CMake 开关控制**：`WITH_OPENGL_BACKEND` / `WITH_VULKAN_BACKEND` / `WITH_METAL_BACKEND`。

### 3.2 基类的纯虚接口

```cpp
// gpu/intern/gpu_backend.hh
class GPUBackend {
 public:
  ...
  virtual void compute_dispatch(int gx, int gy, int gz) = 0;
  virtual Context *context_alloc(GHOST_IWindow *ghost_window,
                                 GHOST_IContext *ghost_context) = 0;

  /* 各种资源分配器（全部纯虚） */
  virtual Batch *batch_alloc() = 0;
  virtual Fence *fence_alloc() = 0;
  virtual FrameBuffer *framebuffer_alloc(const char *name) = 0;
  virtual IndexBuf *indexbuf_alloc() = 0;
  virtual Shader *shader_alloc(const char *name) = 0;
  virtual Texture *texture_alloc(const char *name) = 0;
  virtual UniformBuf *uniformbuf_alloc(size_t size, const char *name) = 0;
  virtual StorageBuf *storagebuf_alloc(size_t size, GPUUsageType usage, const char *name) = 0;
  virtual VertBuf *vertbuf_alloc() = 0;
  ...

  /* Render Frame Coordination —— 每帧的全局动作 */
  virtual void render_begin() = 0;
  virtual void render_end() = 0;
  virtual void render_step(bool force_resource_release = false) = 0;
};
```

**注意 `render_begin/end/step` 是**纯虚**——每个后端必须实现。**

**但 OpenGL 的实现是空的**：

```cpp
// gpu/opengl/gl_backend.hh · L221
void render_begin() override {};       // ← GL 不需要额外处理
```

**这正好说明这个接口是为 Metal 设计的**（见 §4）。

<hr style="border:none;height:1px;background:linear-gradient(90deg,#BFDBFE,#E2E8F0 55%,transparent);margin:34px 0">

## §4 `GPU_render_begin/end` 的真实用途

### 4.1 源码注释的原文

```cpp
// gpu_context.cc · L316-L321
/* -------------------------------------------------------------------- */
/** \name GPU Begin/end work blocks
 *
 * Used to explicitly define a per-frame block within which GPU work will happen.
 * Used for global autoreleasepool flushing in Metal
 * \{ */
```

**翻译**：

> **用于显式定义一个「每帧的 GPU 工作块」。**
> **在 Metal 上用于全局 autoreleasepool 的排空（flushing）。**

### 4.2 什么是 `autoreleasepool`

**这是 Objective-C 的内存管理机制**（不是 C++ 的 RAII）。

```objective-c
@autoreleasepool {
  id obj = [[NSObject alloc] init];    // 引用计数 1
  [obj autorelease];                    // 加入「自动释放池」
}                                       // ← 池结束，obj 被 release
```

**关键点**：

| 概念 | 说明 |
| --- | --- |
| `autorelease` | 「延迟 release」——把对象登记到当前 autoreleasepool |
| `@autoreleasepool { }` | 一个作用域，退出时**统一 release** 里面所有登记的对象 |
| `[pool drain]` | 手动排空池（release 所有登记对象） |

**为什么需要它**：Objective-C 里大量 API 返回「autoreleased 对象」
（如 `[NSString stringWithFormat:...]`）。如果每帧不排空，**临时对象会累积**。

### 4.3 Metal 后端的完整实现

**全局变量**（`mtl_backend.mm` · L44-L46）：

```objective-c
/* Global per-thread AutoReleasePool. */
thread_local NSAutoreleasePool *g_autoreleasepool = nil;
thread_local int g_autoreleasepool_depth = 0;
```

**注意也是 `thread_local`** —— 和 `active_ctx` 同一个理由（每线程一个池）。

**`render_begin`（L147）**：

```objective-c
void MTLBackend::render_begin()
{
  /* All Rendering must occur within a render boundary */
  /* Track a call-count for nested calls, used to ensure we are inside an
   * autoreleasepool from all rendering path. */
  BLI_assert(g_autoreleasepool_depth >= 0);

  if (g_autoreleasepool == nil) {
    g_autoreleasepool = [[NSAutoreleasePool alloc] init];   // 建池
  }
  g_autoreleasepool_depth++;                                 // 引用计数 +1
  BLI_assert(g_autoreleasepool_depth > 0);
}
```

**`render_end`（L161）**：

```objective-c
void MTLBackend::render_end()
{
  /* If call-count reaches zero, drain auto release pool.
   * Ensures temporary objects are freed within a frame's lifetime. */
  BLI_assert(g_autoreleasepool != nil);
  g_autoreleasepool_depth--;                                 // 引用计数 -1
  BLI_assert(g_autoreleasepool_depth >= 0);

  if (g_autoreleasepool_depth == 0) {
    [g_autoreleasepool drain];                               // ★ 排空池
    g_autoreleasepool = nil;
  }
}
```

**三个设计要点**：

| 要点 | 说明 |
| --- | --- |
| **`depth++/--` 引用计数** | 支持**嵌套**——只有最外层结束才真正 drain |
| **`[pool drain]` 在 depth==0 时** | 确保一帧的所有临时对象一次性释放 |
| **`nil` 后重新建** | 下一帧重新开始 |

### 4.4 为什么 OpenGL 不需要

```cpp
// gpu/opengl/gl_backend.hh · L221
void render_begin() override {};
```

**因为 OpenGL 没有 autoreleasepool 概念**（那是 Objective-C 的）。
GL 的资源由驱动自己管理，Blender 通过显式的 `delete` / `GPU_batch_free` 等控制。

**所以这个接口的 90% 意义在 Metal，但为了统一 API，所有后端都得实现（空的也行）。**

### 4.5 `render_step` —— 帧内的资源释放点

```objective-c
void MTLBackend::render_step(bool force_resource_release)
{
  /* NOTE(Metal): Primarily called from main thread, but below data-structures
   * and operations are thread-safe, and GPUContext rendering coordination
   * is also thread-safe. */

  /* Flush any MTLSafeFreeLists which have previously been released by any MTLContext. */
  MTLContext::get_global_memory_manager()->update_memory_pools();

  /* End existing MTLSafeFreeList and begin new list --
   * Buffers wont `free` until all associated in-flight command buffers have completed. */
  MTLSafeFreeList *cmd_free_buffer_list =
      MTLContext::get_global_memory_manager()->get_current_safe_list();
  if (cmd_free_buffer_list->should_flush()) {
    MTLContext::get_global_memory_manager()->begin_new_safe_list();
  }

  if (force_resource_release && g_autoreleasepool) {
    [g_autoreleasepool drain];                    // ★ 强制排空
    g_autoreleasepool = [[NSAutoreleasePool alloc] init];
  }
}
```

**Metal 特有的「安全释放」机制**：

```dml-ignore
原因：GPU 是异步的。你调 free(buffer) 时，
      GPU 可能还在用这块 buffer！
     ↓
方案：MTLSafeFreeList —— 延迟释放列表
      · buffer 先放进「待释放列表」
      · 等关联的 command buffer 全部完成
      · 才真正 free
```

**`render_step` 就是那个「检查并释放」的时机。**

### 4.6 `GPU_render_begin/end/step` 在 `gpu_context.cc` 的实现

```cpp
// L323
void GPU_render_begin()
{
  GPUBackend *backend = GPUBackend::get();
  BLI_assert(backend);
  /* WORKAROUND: Currently a band-aid for the heist production. Has no side effect for GL backend
   * but should be fixed for Metal. */
  if (backend) {
    backend->render_begin();      // ← 各后端自己实现
    printf_begin(active_ctx);     // ← 调试用：准备 printf buffer
  }
}

// L334
void GPU_render_end()
{
  GPUBackend *backend = GPUBackend::get();
  BLI_assert(backend);
  if (backend) {
    printf_end(active_ctx);       // ← 先处理 printf（可能在 GPU 仍活跃时）
    backend->render_end();
  }
}

// L343
void GPU_render_step(bool force_resource_release)
{
  GPUBackend *backend = GPUBackend::get();
  BLI_assert(backend);
  if (backend) {
    printf_end(active_ctx);                              // 先把已有 printf 读回
    backend->render_step(force_resource_release);
    printf_begin(active_ctx);                            // 重新准备
  }

  GPU_pass_cache_update();        // ← 注意：这在 if 外面
}
```

**`printf_end` 和 `render_end` 的顺序很关键**：

```dml-ignore
printf_end 必须在 render_end 之前！
  因为 render_end 会 drain autoreleasepool
  → printf buffer 可能被释放
  → 之后再读就是悬空指针

而 render_begin 时先 render_begin 再 printf_begin：
  因为 printf_begin 要分配 GPU buffer
  → 必须在 render 边界内
```

### 4.7 与 `WM_main` 的关系：**四个函数，四对边界**

> ⚠️ **勘误**：本节早期版本写成「只有两个函数有 GPU 边界」，那是**错的**。
> 实际**四个函数全部各自开了一对 `GPU_render_begin/end`**。

```cpp
// wm.cc · L632
while (true) {
  wm_window_events_process(C);   // ① GPU 边界  wm_window.cc:2232 / :2251
  wm_event_do_handlers(C);       // ② GPU 边界  wm_event_system.cc:4249 / :4519
  wm_event_do_notifiers(C);      // ③ GPU 边界  wm_event_system.cc:600  / :851
  wm_draw_update(C);             // ④ GPU 边界  wm_draw.cc
  PRF_frame_mark;
}
```

| # | 函数 | `begin` | `end` | 为什么需要 GPU |
| --- | --- | --- | --- | --- |
| ① | `wm_window_events_process` | wm_window.cc:2232 | :2251 | `dispatchEvents` 回调里 jobs / timers / XR 可能用 GPU |
| ② | `wm_event_do_handlers` | wm_event_system.cc:4249 | :4519 | **部分事件处理器需要 GPU**（如 GPU 拾取） |
| ③ | `wm_event_do_notifiers` | wm_event_system.cc:600 | :851 | 通知触发 depsgraph 求值 → GPU 纹理重建 |
| ④ | `wm_draw_update` | wm_draw.cc | 同函数 | 绘制本身 |

**源码注释直接说明了理由**：

```cpp
// wm_event_system.cc · L4248（wm_event_do_handlers 开头）
/* Begin GPU render boundary - Certain event handlers require GPU usage. */
GPU_render_begin();

// wm_event_system.cc · L599（wm_event_do_notifiers 开头）
/* Ensure inside render boundary. */
GPU_render_begin();
```

**注意 ③ 的措辞是 "Ensure inside render boundary"（确保在边界内）**——
说明它是**防御性**的：即使外层已经开过，这里也再开一层（`depth` 计数保证安全）。

### 4.8 为什么每层都要开，而不是只在 `WM_main` 开一层

**因为这四个函数都可能被单独调用。**

```dml-ignore
如果只在 WM_main 开一层：
  while (true) {
    GPU_render_begin();
    wm_window_events_process(C);
    wm_event_do_handlers(C);
    wm_event_do_notifiers(C);
    wm_draw_update(C);
    GPU_render_end();
  }

  问题：WM_redraw_windows() 只调 wm_draw_update()
       → 没有边界 → Metal 断言失败 💥
```

**实际情况**：

| 函数 | 谁还会单独调它 |
| --- | --- |
| `wm_draw_update` | `WM_redraw_windows`（窗口尺寸变化后强制重绘） |
| `wm_event_do_notifiers` | `wm_event_do_refresh_wm_and_depsgraph` |
| `wm_event_do_handlers` | 部分 `WM_event_*` 接口 |

**所以每个「可能被单独调用的边界点」都必须自己开边界**——
这正是 RAII 守卫的思路，只是用**引用计数**代替了构造/析构。

### 4.9 提前返回也必须配对（最容易漏的地方）

**`wm_event_do_handlers` 有 4 个 `GPU_render_end()`——1 个主路径 + 3 个提前返回**：

| 行 | 场景 |
| --- | --- |
| **4376** | 文件读取导致 `CTX_wm_window(C) == nullptr` |
| **4436** | 其他提前退出 |
| **4466** | `break_events_handling` 被置位 |
| **4519** | 主路径结尾 |

```cpp
// wm_event_system.cc · L4373-L4378（典型提前返回）
/* File-read case. */
if (CTX_wm_window(C) == nullptr) {
  wm_event_free_and_remove_from_queue_if_valid(event);
  GPU_render_end();        // ← 必须补！否则 depth 永远不减
  return;
}
```

**`wm_event_do_notifiers` 同理**：

```cpp
// L605-L609
wmWindowManager *wm = CTX_wm_manager(C);
if (wm == nullptr) {
  GPU_render_end();        // ← 提前返回也要配对
  return;
}
```

**漏掉任何一处 `GPU_render_end()` 的后果**：

```dml-ignore
g_autoreleasepool_depth 永远 > 0
  → render_end 时 depth != 0 → 不 drain
  → 每帧的临时 GPU 对象累积 → 内存持续增长
```

### 4.10 嵌套的真实场景

**为什么 `depth` 计数是必需的**：

```dml-ignore
wm_event_do_refresh_wm_and_depsgraph(C)
  └─ wm_event_do_depsgraph(C)         ← 可能触发求值
  └─ wm_event_do_notifiers(C)         ← ③ 开边界（depth: 0→1）
       └─ ...触发 depsgraph 求值...
            └─ 若求值中回调到 wm_event_do_handlers(C)
                 └─ ② 再开一层（depth: 1→2）
                      └─ 结束（depth: 2→1）
       └─ 结束（depth: 1→0）→ 真正 drain
```

**如果没有计数、用一个 bool 标志**：

```dml-ignore
外层设标志 = true
  内层结束时把标志 = false → 以为可以 drain
    外层还在用 → 池没了 → 💥
```

**所以计数是唯一正确的做法。**

<hr style="border:none;height:1px;background:linear-gradient(90deg,#BFDBFE,#E2E8F0 55%,transparent);margin:34px 0">

## §5 抽象类指针的 C++ 语义

```cpp
GPUBackend *backend = GPUBackend::get();   // ✅ 合法
```

### 5.1 纯虚类不能实例化，但指针可以

```cpp
GPUBackend b;                      // ❌ 抽象类不能实例化
GPUBackend *p = new GPUBackend();  // ❌ 同样错误
GPUBackend *p;                     // ✅ 指针合法
```

**为什么**：

| 操作 | 需要完整类型吗 | 为什么 |
| --- | --- | --- |
| `GPUBackend b;` | ✅ 需要 | 要知道对象多大、怎么构造、虚表怎么填 |
| `GPUBackend *p;` | ❌ 不需要 | 指针只存地址（8 字节） |
| `p->render_begin();` | ✅ 需要 | 但通过**虚表**动态派发，用的是**实际对象**的虚表 |

### 5.2 实际对象是子类

```cpp
// gpu_backend_create 里
g_backend = MEM_new<GLBackend>(__func__);    // ← 真实对象是 GLBackend
```

```dml-ignore
内存里：
┌───────────────────────────┐
│ GLBackend 实例            │
│  ├─ vtable 指针 → GLBackend 的虚表
│  ├─ ShaderCompiler*       │
│  └─ ...                   │
└───────────────────────────┘
        ↑
        │ g_backend（GPUBackend*，静态类型）
        │ 动态类型 = GLBackend
```

**`backend->render_begin()` 的派发过程**：

```dml-ignore
1. 读 backend 指向对象的 vtable
2. GLBackend 的 vtable 里 render_begin 槽 = GLBackend::render_begin
3. 调用它
```

**所以 `gpu_context.cc` 完全不知道底层是 GL 还是 Metal——这就是「依赖抽象」。**

### 5.3 `static` 成员函数可以在抽象类里

```cpp
// L642
GPUBackend *GPUBackend::get()      // ← static 成员函数
{
  return g_backend;
}
```

**为什么合法**：`static` 成员函数**不访问 `this`**，所以不需要对象实例。

```cpp
GPUBackend::get();      // ✅ 不需要对象
```

**如果它是普通成员函数**：

```cpp
GPUBackend *get();       // 非 static
GPUBackend::get();      // ❌ 需要对象，但抽象类不能实例化 → 死锁
```

### 5.4 一张表

| 表达式 | 合法？ | 原因 |
| --- | --- | --- |
| `GPUBackend b;` | ❌ | 抽象类不能实例化 |
| `new GPUBackend()` | ❌ | 同上 |
| `GPUBackend *p;` | ✅ | 指针不需要完整定义 |
| `GPUBackend &r = ...;` | ✅ | 引用同理 |
| `p->render_begin();` | ✅ | 虚函数动态派发 |
| `GPUBackend::get()` | ✅ | `static` 成员函数 |
| `sizeof(GPUBackend)` | ✅ | 编译期可算（有 vtable 指针） |

<hr style="border:none;height:1px;background:linear-gradient(90deg,#BFDBFE,#E2E8F0 55%,transparent);margin:34px 0">

## §6 GPU shader `printf` 为什么这么复杂

### 6.1 核心难点：GPU 没有 `stdout`

**着色器运行在 GPU 上，它不能调用 CPU 的 `printf`。**

```dml-ignore
CPU 程序：printf("x = %d\n", x)  → 直接写 stdout ✅

GPU 着色器：printf(...)  → GPU 没有文件描述符、没有终端 ❌
```

**所以必须两阶段**：

```dml-ignore
阶段 1（GPU 侧）：
  着色器执行时 → 把格式化后的内容写进一块 GPU storage buffer

阶段 2（CPU 侧）：
  帧结束 → 把 buffer 读回 CPU → 解析 → 用 printf 输出
```

### 6.2 `printf_begin`（L382）—— 准备 buffer

```cpp
void printf_begin(Context *ctx)
{
#if GPU_SHADER_PRINTF_ENABLE == 0
  return;                            // ① 生产构建：整个函数是空的
#endif
  if (ctx == nullptr) {
    return;                          // ② 无 context 不能分配 GPU 资源
  }
  if (!shader::gpu_shader_dependency_has_printf()) {
    return;                          // ③ 没有 shader 用 printf → 省掉分配
  }

  StorageBuf *printf_buf = GPU_storagebuf_create(
      GPU_SHADER_PRINTF_MAX_CAPACITY * sizeof(uint32_t));   // ④ 分配 GPU buffer
  GPU_storagebuf_clear_to_zero(printf_buf);                 // ⑤ 清零
  ctx->printf_buf.append(printf_buf);                       // ⑥ 压栈（支持嵌套）
}
```

**六步各自的理由**：

| 步 | 理由 |
| --- | --- |
| ① `#if ENABLE == 0` | **默认关闭**。这是调试功能，生产构建零开销 |
| ② `ctx == nullptr` | 无 context 时不能碰 GPU |
| ③ `has_printf()` | **没有 shader 用 printf 就不分配**——省显存 |
| ④ 分配 buffer | GPU 侧的输出容器 |
| ⑤ 清零 | `data[0]` 会被当作长度，必须初始化 |
| ⑥ **压栈 `append`** | 支持嵌套的 `render_begin` |

### 6.3 `printf_end`（L399）—— 读回并打印

```cpp
void printf_end(Context *ctx)
{
#if GPU_SHADER_PRINTF_ENABLE == 0
  return;
#endif
  if (ctx == nullptr) {
    return;
  }
  if (ctx->printf_buf.is_empty()) {
    return;                          // ① 没压过栈
  }

  StorageBuf *printf_buf = ctx->printf_buf.pop_last();    // ② 出栈

  Vector<uint32_t> data(GPU_SHADER_PRINTF_MAX_CAPACITY);
  GPU_storagebuf_read(printf_buf, data.data());            // ③ ★ GPU → CPU 同步拷贝
  GPU_storagebuf_free(printf_buf);                         // ④ 释放 GPU buffer

  uint32_t data_len = data[0];                             // ⑤ data[0] = 长度
  if (data_len == 0) {
    return;                          // ⑥ 没输出
  }

  /* data[0] contains the length of the data. */
  ...
}
```

**关键在 ③ `GPU_storagebuf_read`**：

> **这是一次同步的 GPU→CPU 拷贝**——它会让 GPU 停下等 CPU 读完。

**所以只在调试构建启用。**

### 6.4 为什么不用更简单的方案

**几个替代方案都不行**：

| 方案 | 为什么不行 |
| --- | --- |
| 着色器直接写文件 | GPU 没有文件系统 |
| 用 `glGetError` 之类 | 只能传错误码，传不了字符串 |
| 每帧 `printf` 后立刻读 | 太慢（每行都同步一次 GPU） |
| 用 debug output 扩展（`glDebugMessage`） | 有长度限制，且不跨平台 |

**所以「写 buffer → 帧末批量读回」是唯一实用方案。**

### 6.5 完整流程图

```mermaid
%%{init: {"theme":"base","themeVariables":{"fontFamily":"\"Segoe UI\",\"Microsoft YaHei\",sans-serif","fontSize":"15px","lineColor":"#94A3B8","edgeLabelBackground":"#FFFFFF","clusterBkg":"#F8FAFC","clusterBorder":"#CBD5E1"},"flowchart":{"htmlLabels":false,"curve":"basis","nodeSpacing":52,"rankSpacing":64,"padding":14,"diagramPadding":16,"useMaxWidth":true},"sequence":{"useMaxWidth":true,"wrap":true,"mirrorActors":false,"messageMargin":36}}}%%
flowchart TB
  A["GPU_render_begin()"]:::input
  A1["backend->render_begin()<br/>（Metal: 建 autoreleasepool）"]:::compute
  A2["printf_begin(active_ctx)<br/>检查后分配 storage buffer 并压栈"]:::data
  B["渲染开始"]:::abstraction
  B1["着色器: printf(...)<br/>→ 写进 storage buffer"]:::compute
  C["GPU_render_step()<br/>（可选，帧内）"]:::compute
  C1["printf_end → 读回 → printf_begin"]:::data
  D["GPU_render_end()"]:::input
  D1["printf_end(active_ctx)<br/>GPU→CPU 同步读回 → 解析 → 打印"]:::error
  D2["backend->render_end()<br/>（Metal: drain autoreleasepool）"]:::result
  A --> A1 --> A2 --> B --> B1 --> C --> C1 --> D --> D1 --> D2
  classDef input fill:#DBEAFE,stroke:#2563EB,color:#172554,stroke-width:2px;
  classDef data fill:#CFFAFE,stroke:#0891B2,color:#164E63,stroke-width:2px;
  classDef abstraction fill:#EDE9FE,stroke:#7C3AED,color:#3B0764,stroke-width:2px;
  classDef compute fill:#FEF3C7,stroke:#D97706,color:#78350F,stroke-width:2px;
  classDef result fill:#DCFCE7,stroke:#16A34A,color:#14532D,stroke-width:2px;
  classDef error fill:#FEE2E2,stroke:#DC2626,color:#7F1D1D,stroke-width:2px;
```

<hr style="border:none;height:1px;background:linear-gradient(90deg,#BFDBFE,#E2E8F0 55%,transparent);margin:34px 0">

## §7 总结表

| 问题 | 答案 |
| --- | --- |
| `thread_local` 是什么 | **每线程一份**。`active_ctx` 必须如此，因为 GPU context 是线程绑定的 |
| `static` 在这里是什么 | 文件作用域 → **内部链接**（只本 `.cc` 可见） |
| `static thread_local` | 各管一件事：`static` 管可见性，`thread_local` 管存储期 |
| `active_ctx` 何时赋值 | `GPU_context_active_set`（创建/切换，L253）；`GPU_context_discard` 置空（L231） |
| `g_backend` 为何不是 thread_local | **后端全进程共享**（驱动/编译器/内存池），只有 context 线程私有 |
| `g_backend` 何时赋值 | `gpu_backend_create()`（L566），第一个 context 创建时；最后一个销毁时释放 |
| `GPUBackend` 子类 | 4 个：`GLBackend` / `VKBackend` / `MTLBackend` / `DummyBackend` |
| 抽象类能用指针吗 | **能**。指针只存地址；实际对象是子类；虚函数动态派发 |
| `static` 成员可存在于抽象类 | ✅ 不访问 `this`，不需要实例 |
| GPU Begin/end work blocks | **显式的「每帧 GPU 工作块」**，Metal 用于 autoreleasepool 排空 |
| `autoreleasepool` 是什么 | Objective-C 的延迟释放机制。每帧 drain 一次，防临时对象累积 |
| 为什么 OpenGL 不需要 | GL 没有 autoreleasepool（Objective-C 概念） |
| GPU printf 为何复杂 | GPU **没有 stdout**，必须「写 buffer → 帧末同步读回 → 解析打印」 |

## 附录：源码索引

| 符号 | 文件 | 行 |
| --- | --- | --- |
| `active_ctx` 定义 | gpu_context.cc | 59 |
| `Context::get()` | gpu_context.cc | 127 |
| `GPU_context_create` | gpu_context.cc | 193 |
| `GPU_context_discard` | gpu_context.cc | 217 |
| `GPU_context_active_set` | gpu_context.cc | 244 |
| `GPU_context_active_get` | gpu_context.cc | 267 |
| GPU Begin/end work blocks 注释 | gpu_context.cc | 316-321 |
| `GPU_render_begin` | gpu_context.cc | 323 |
| `GPU_render_end` | gpu_context.cc | 334 |
| `GPU_render_step` | gpu_context.cc | 343 |
| `g_backend` / `g_ghost_system` | gpu_context.cc | 367-368 |
| `g_backend_type` | gpu_context.cc | 362 |
| `gpu_backend_create` | gpu_context.cc | 566 |
| `GPUBackend::get()` | gpu_context.cc | 642 |
| `GPUBackend` 基类 | gpu/intern/gpu_backend.hh | 56-99 |
| `GLBackend` | gpu/opengl/gl_backend.hh | 43 |
| `render_begin` 空实现（GL） | gpu/opengl/gl_backend.hh | 221 |
| `VKBackend` | gpu/vulkan/vk_backend.hh | 29 |
| `MTLBackend` | gpu/metal/mtl_backend.hh | 27 |
| `DummyBackend` | gpu/dummy/dummy_backend.hh | 21 |
| `g_autoreleasepool` 声明 | gpu/metal/mtl_backend.mm | 45-46 |
| `MTLBackend::render_begin` | gpu/metal/mtl_backend.mm | 147 |
| `MTLBackend::render_end` | gpu/metal/mtl_backend.mm | 161 |
| `MTLBackend::render_step` | gpu/metal/mtl_backend.mm | 175 附近 |
| `printf_begin` | gpu/intern/gpu_shader_log.cc | 381 |
| `printf_end` | gpu/intern/gpu_shader_log.cc | 399 |

## 附录二：三分钟自测

1. `thread_local` 和 `static` 各管什么？为什么 `active_ctx` 必须用 `thread_local`？
2. 如果一个全局变量存 GPU context 会发生什么？
3. `g_backend` 为什么不能是 `thread_local`？
4. `g_backend` 由谁创建、何时销毁？引用计数加在哪？
5. `GPUBackend` 有几个子类？各自用于什么平台？
6. 抽象类为什么不能实例化，但指针可以使用？
7. `GPUBackend::get()` 为什么可以定义在抽象类里？
8. 源码注释中 "global autoreleasepool flushing in Metal" 指什么？
9. `g_autoreleasepool_depth` 为什么需要引用计数？
10. 为什么 OpenGL 的 `render_begin` 是空函数？
11. GPU shader 里为什么不能直接 `printf`？
12. `printf_end` 里哪一步最贵？为什么默认关闭？
13. `printf_end` 为什么要排在 `render_end` 之前？
14. `WM_main` 的四个步骤里，一共有几对 `GPU_render_begin/end`？分别在哪个文件的哪一行？
15. 为什么不在 `WM_main` 只开一层边界，而是每个函数各开一层？
16. `wm_event_do_handlers` 里有几个 `GPU_render_end()`？为什么需要这么多个？
17. 如果漏掉一处 `GPU_render_end()`，会产生什么后果？

<div style="font-family:'Segoe UI','Microsoft YaHei',system-ui,-apple-system,sans-serif;margin:38px 0 4px;padding:13px 16px;background:#F8FAFC;border:1px solid #E2E8F0;border-radius:12px;display:flex;flex-wrap:wrap;align-items:center;gap:8px">
<span style="font-size:11px;font-weight:700;letter-spacing:.1em;color:#64748B;margin-right:2px">继续阅读</span>
<a href="../README.md" style="font-size:13px;color:#334155;background:#F1F5F9;border:1px solid #E2E8F0;border-radius:999px;padding:3px 12px;text-decoration:none;white-space:nowrap">总入口</a>
<a href="./01-WM主循环与核心数据类.md" style="font-size:13px;color:#2563EB;background:#EFF6FF;border:1px solid #BFDBFE;border-radius:999px;padding:3px 12px;text-decoration:none;white-space:nowrap">‹ WM主循环与核心数据类</a>
<span style="font-size:13px;color:#334155;background:#F1F5F9;border:1px solid #E2E8F0;border-radius:999px;padding:3px 12px;text-decoration:none;white-space:nowrap">回到顶部</span>
</div>
