# 03 章 · 几何节点执行架构（一）：ZoneBodyFunction 与 ZoneBuildInfo

<div style="font-family:'Segoe UI','Microsoft YaHei',system-ui,-apple-system,sans-serif;display:flex;flex-wrap:wrap;align-items:center;gap:8px;margin:16px 0 20px;padding:10px 14px;background:#F8FAFC;border:1px solid #E2E8F0;border-radius:12px">
<span style="font-size:11px;font-weight:700;letter-spacing:.1em;color:#64748B;margin-right:2px">导航</span>
<a href="../README.md" style="font-size:13px;color:#334155;background:#F1F5F9;border:1px solid #E2E8F0;border-radius:999px;padding:3px 12px;text-decoration:none;white-space:nowrap">总入口</a>
<a href="./README.md" style="font-size:13px;color:#2563EB;background:#EFF6FF;border:1px solid #BFDBFE;border-radius:999px;padding:3px 12px;text-decoration:none;white-space:nowrap">本章 03-几何节点执行架构</a>
<a href="./02-Repeat循环体函数构建详解.md" style="font-size:13px;color:#7C3AED;background:#F5F3FF;border:1px solid #DDD6FE;border-radius:999px;padding:3px 12px;text-decoration:none;white-space:nowrap">02-Repeat循环体函数构建详解 ›</a>
</div>

<div style="font-family:'Segoe UI','Microsoft YaHei',system-ui,-apple-system,sans-serif;margin:18px 0 22px;padding:14px 18px;background:#F5F3FF;border-left:4px solid #7C3AED;border-radius:10px">

系列定位：本篇是《重复区域（Repeat Zone）全面学习》系列 03 章第 1 篇。它讲 ZoneBuildInfo 与 ZoneBodyFunction 这两个结构，以及 zone 如何一步步被翻译成 LazyFunction 图再插回父图。

</div>

<hr style="border:none;height:1px;background:linear-gradient(90deg,#BFDBFE,#E2E8F0 55%,transparent);margin:34px 0">

Repeat Zone（重复区域）在 Blender 几何节点的运行体系中，并不是一个"节点"，而是**两个互相咬合的 LazyFunction**：一个代表循环体（body），一个代表整个 zone（wrapper）。本文讲解承载这两个函数的三个核心数据结构——`ZoneFunctionIndices`、`ZoneBuildInfo`、`ZoneBodyFunction`——并把"zone 是如何一步步被翻译成 LazyFunction 图、再插回父图"的完整构建流程讲清楚。

## 1. 先回答一个具体问题：为什么循环体要先包成一个函数，再被另一个函数包装？

初读 Repeat Zone 相关代码时，最常见的困惑是：明明一个 zone 就是"框住一批节点"，为什么源码要拆成 `ZoneBodyFunction` 和 `ZoneBuildInfo` 两层，还要先 `build_zone_body_function` 再 `build_repeat_zone_lazy_function`？

答案写在头文件的注释里。看 [NOD_geometry_nodes_lazy_function.hh · L613-L621](../../../source/blender/nodes/NOD_geometry_nodes_lazy_function.hh#L613)：

```cpp
/**
 * Contains the lazy-function for the "body" of a zone. It contains all the nodes inside of the
 * zone. The "body" function is wrapped by another lazy-function which represents the zone as a
 * hole. The wrapper function might invoke the zone body multiple times (like for repeat zones).
 */
struct ZoneBodyFunction {
  const LazyFunction *function = nullptr;
  ZoneFunctionIndices indices;
};
```

把这段注释翻译成三条设计动机：

1. **"body 可能被调用多次"**。Repeat Zone 的本质是把 zone 内部那批节点重复执行 N 次。LazyFunction 的执行模型里，一个函数节点就是图上的一个点，执行器按数据流调度它。要让"重复 N 次"成立，最自然的做法是：把 body 编译成一个可复用的 `LazyFunction`（`GraphExecutor`），然后在运行期把它作为函数节点往执行图里放 N 份。这正是 [geometry_nodes_repeat_zone.cc · L249-L252](../../../source/blender/nodes/intern/geometry_nodes_repeat_zone.cc#L249) 做的事——`for` 循环里 `add_function(*body_fn_.function)` 加了 `iterations` 个 body 节点。

2. **"wrapper 把 zone 当成一个黑洞（hole）"**。对 zone 外面的图来说，Repeat Zone 只是一个有输入输出的普通函数节点；它内部循环了几次、怎么传递状态，外界一概不关心。所以需要第二个 LazyFunction（`LazyFunctionForRepeatZone`，debug 名就叫 `"Repeat Zone"`）来实现"黑洞语义"：吃进主输入、吐出主输出，内部决定调几次 body。

3. **"两套接口要对得上号"**。body 图和 wrapper 图是两张不同的 lf 图，接口顺序并不天然一致（wrapper 的输入来自 zone 输入节点的 **input** sockets，body 的输入却来自 zone 输入节点的 **output** sockets，方向相反！）。`ZoneFunctionIndices` 就是两张图之间的"对账单"：记录每一组输入/输出分别在各自接口向量里的下标，wrapper 靠这些下标把数据接到 body 上。

**body 函数 = zone 内部的可复用编译产物；wrapper 函数 = 对外暴露的黑洞；`ZoneBuildInfo`/`ZoneBodyFunction` 里的 `indices` = 把黑洞接到身体上的接线表。**

</div>

## 2. 预备知识：LazyFunction 的接口与 `ValueUsage`

在读两个核心结构之前，需要先掌握 LazyFunction 层最基础的三件套：`ValueUsage`、`Input`、`Output`。它们定义在 [FN_lazy_function.hh · L61-L76](../../../source/blender/functions/FN_lazy_function.hh#L61)：

### 2.1 三种使用意图：`Used` / `Maybe` / `Unused`

```cpp
enum class ValueUsage : uint8_t {
  /**
   * The value is definitely used and therefore has to be computed.
   */
  Used,
  /**
   * It's unknown whether this value will be used or not. Computing it is ok but the result may be
   * discarded.
   */
  Maybe,
  /**
   * The value will definitely not be used. It can still be computed but the result will be
   * discarded in all cases.
   */
  Unused,
};
```

<details> <summary>核对原始源码：FN_lazy_function.hh · L61—L76</summary>

```cpp
enum class ValueUsage : uint8_t {
  /**
   * The value is definitely used and therefore has to be computed.
   */
  Used,
  /**
   * It's unknown whether this value will be used or not. Computing it is ok but the result may be
   * discarded.
   */
  Maybe,
  /**
   * The value will definitely not be used. It can still be computed but the result will be
   * discarded in all cases.
   */
  Unused,
};
```

</details>

三者的语义梯度是"必算 / 可算可不算 / 不算"。zone 的 wrapper 接口几乎全部声明为 `Maybe`（见 [initialize_zone_wrapper · L1716](../../../source/blender/nodes/intern/geometry_nodes_lazy_function.cc#L1716)），唯一例外是 Repeat 的 Iterations 输入——`LazyFunctionForRepeatZone` 构造函数里显式改成了 `Used`（[geometry_nodes_repeat_zone.cc · L135-L136](../../../source/blender/nodes/intern/geometry_nodes_repeat_zone.cc#L135)），因为不管外部要不要输出，循环次数都必须先算出来。

### 2.2 `Input` 与 `Output`：接口的最小描述单元

[Input 定义 · L202-L227](../../../source/blender/functions/FN_lazy_function.hh#L202)：

```cpp
struct Input {
  /**
   * Name used for debugging purposes. The string has to be static or has to be owned by something
   * else.
   */
  const char *debug_name;
  /**
   * Data type of this input.
   */
  const CPPType *type;
  /**
   * Can be used to indicate a caller or this function if this input is used statically before
   * executing it the first time. ...
   */
  ValueUsage usage;
};
```

`Output` 结构与之对称（`debug_name` + `type`，见 [FN_lazy_function.hh · L229-L239](../../../source/blender/functions/FN_lazy_function.hh#L229)）。`LazyFunction` 内部就是两条 `Vector<Input> inputs_` 与 `Vector<Output> outputs_`；而 zone 构建过程中反复出现的 `r_inputs.append_and_get_index_as(...)`，本质就是"往接口向量里追加一项，并顺手把下标记进 `indices` 的某一组"。**这就是 `ZoneFunctionIndices` 存在的全部理由：append 的同时记账。**

另外两个与后文相关的 `Params` 能力（[FN_lazy_function.hh · L127-L164](../../../source/blender/functions/FN_lazy_function.hh#L127)）：

- `try_get_input_data_ptr_or_request(index)`：输入还没就绪就"挂起等待"，这是延迟求值的调度基础；
- `get_output_usage(index)` / `output_was_set(index)`：函数可以探测"调用方到底还要不要我这个输出"。Repeat wrapper 用后者判断 Iterations 的 usage 输出是否已经设置过（[geometry_nodes_repeat_zone.cc · L164-L168](../../../source/blender/nodes/intern/geometry_nodes_repeat_zone.cc#L164)）。

### 2.3 `lf::Graph` 是什么（与 `LazyFunction` / `GraphExecutor` 的关系）

后面 `GeometryNodesLazyFunctionGraphInfo::graph`（`NOD_geometry_nodes_lazy_function.hh:451`）就是它。
定义在 [`FN_lazy_function_graph.hh · L207`](../../../source/blender/functions/FN_lazy_function_graph.hh#L207)：

```cpp
class Graph : NonCopyable, NonMovable {
 private:
  LinearAllocator<> allocator_;        // 节点/socket 都从这里分配
  StringRefNull name_;                 // debug 名
  Vector<Node *> nodes_;               // 所有节点（前两个是图的接口输入/输出节点）
  InterfaceNode *graph_input_node_ = nullptr;
  InterfaceNode *graph_output_node_ = nullptr;
  Vector<GraphInputSocket *> graph_inputs_;
  Vector<GraphOutputSocket *> graph_outputs_;
  int socket_num_ = 0;                 // socket 总数（用作数组长度）
  ...
};
```

**一句话：`lf::Graph` 是一张「数据流有向图」——节点是运算，边是 socket 连接。**

#### 三个概念别混

| 概念 | 是什么 | 类比 | 定义 |
| --- | --- | --- | --- |
| **`LazyFunction`** | **一个**运算的接口（若干输入 → 若干输出），但**不含图** | 一个「函数」 | `FN_lazy_function.hh` |
| **`lf::Graph`** | **一张图**：多个节点（`FunctionNode`/`InterfaceNode`）+ 它们之间的连线 | 一个「程序」 | `FN_lazy_function_graph.hh:207` |
| **`lf::GraphExecutor`** | **能执行一张 `Graph` 的 `LazyFunction`** | 「把程序包成函数」 | `FN_lazy_function_graph_executor.hh` |

**关键关系**：

```dml-ignore
LazyFunction（接口）
   ├─ 简单实现：直接写 execute()（如 LazyFunctionForRepeatZone）
   └─ GraphExecutor：持有一整张 lf::Graph，execute() 时调度图中的节点
```

**所以 `Graph` 是「复杂 LazyFunction 的内部实现方式」**——
你把一堆节点连成 `Graph`，再用 `GraphExecutor` 把它包成一个 `LazyFunction` 对外提供。

#### 图的两种节点

```cpp
graph.add_input(CPPType, name);      // → GraphInputSocket（图的对外输入）
graph.add_output(CPPType, name);     // → GraphOutputSocket（图的对外输出）
graph.add_function(lazy_function);   // → FunctionNode（图内部的一个运算节点）
graph.add_link(from_output, to_input);// → 连线
```

| 节点类型 | 作用 |
| --- | --- |
| `InterfaceNode` | 图的「边界」：`graph_input_node_` / `graph_output_node_` |
| `FunctionNode` | 图内部的运算，每个持有一个 `LazyFunction` |

**`nodes_[0]` 和 `nodes_[1]` 固定是接口输入/输出节点**（注释写了：「The first two nodes are the interface input and output nodes」）。

#### 为什么 `Graph` 是 `NonCopyable, NonMovable`

```cpp
class Graph : NonCopyable, NonMovable {
```

**因为节点和 socket 都从内部的 `LinearAllocator<> allocator_` 分配，
彼此之间靠裸指针互连**（`OutputSocket*`、`InputSocket*`）。
**一旦拷贝/移动，指针就全指向旧地址**——所以禁止。

**这也解释了为什么 `GraphInfo` 用 `shared_ptr` 管理而不是值传递**：
`lf::Graph` 根本不能复制，只能共享所有权。

#### 典型用法（Repeat Zone 就是这条路）

```dml-ignore
build_zone_body_function:
   lf::Graph lf_body_graph{"Repeat Body"};      ← 建一张图
   给 body 里每个节点 add_function(...)
   连边 add_link(...)
   ──────────────────────────────────────────
   用 GraphExecutor 把这张图包成 body_fn_（一个 LazyFunction）
      ↓
build_repeat_zone_function:
   在外层图里，把 body_fn_ 作为 FunctionNode 插 N 份
```

**这正是 §4 后面反复出现 `lf_body_graph.add_input(...)` 的原因**——
**「body 图」就是一张独立的 `lf::Graph`**，被 `GraphExecutor` 包装后当成一个函数用。

#### 构造与析构：为什么用 `LinearAllocator` + `destruct_ptr`

[`lazy_function_graph.cc · L17-24`](../../../source/blender/functions/intern/lazy_function_graph.cc#L17) 是 `Graph` 的构造函数：

```cpp
Graph::Graph(const StringRef name)
{
  name_ = allocator_.copy_string(name);                                  // ① 名字也放进 allocator
  graph_input_node_ = allocator_.construct<InterfaceNode>().release();   // ② 造接口输入节点
  graph_output_node_ = allocator_.construct<InterfaceNode>().release();  // ③ 造接口输出节点
  nodes_.append(graph_input_node_);    // ④ 前两个节点固定是接口输入/输出
  nodes_.append(graph_output_node_);
}
```

逐行：

| 行 | 做什么 | 为什么 |
| --- | --- | --- |
| ① `copy_string(name)` | 把 debug 名拷进 `allocator_` 管理的内存 | `name_` 是 `StringRefNull`（**不拥有**），必须有稳定存储；放 allocator 里免单独管理 |
| ②③ `allocator_.construct<InterfaceNode>()` | 在 allocator 里构造两个接口节点 | 节点/socket 都用同一个 `LinearAllocator` 分配 → **析构时整块归还，无需逐块 free** |
| ④ `nodes_.append(...)` | 前两个槽固定是输入/输出接口节点 | 与「`nodes_[0]`/`nodes_[1]` 固定」一致 |

**`allocator_.construct<T>()` 返回的是 `destruct_ptr<T>`（独特指针）：**

```cpp
// BLI_linear_allocator.hh · L135
T *value = new (buffer) T(std::forward<Args>(args)...);   // placement new
return destruct_ptr<T>(value);                            // 只负责"调析构"，不负责 free
```

**`.release()` 的作用：拿到裸指针，但放弃 `destruct_ptr` 的自动析构——
因为析构由 `Graph::~Graph` 手动统一处理：**

```cpp
// lazy_function_graph.cc · L26
Graph::~Graph()
{
  for (FunctionNode *node : this->function_nodes()) {
    for (InputSocket *socket : node->inputs_)  { std::destroy_at(socket); }
    for (OutputSocket *socket : node->outputs_) { std::destroy_at(socket); }
    std::destroy_at(node);
  }
  for (const InterfaceNode *node : {graph_input_node_, graph_output_node_}) { ... }
  ...
}
```

**三件事连起来看**：

| 机制 | 作用 |
| --- | --- |
| `LinearAllocator allocator_` | **分配**：一大块内存切着用，`Graph` 析构时整块归还 |
| `destruct_ptr` | **只跑析构**（不 free），因为内存归 allocator |
| **手写 `~Graph()`** | 显式 `std::destroy_at` 每个节点/socket（它们含 `Vector` 等非平凡成员，必须逐个析构） |

**为什么不用 `new`/`delete`**：图里有成百上千个节点和 socket，逐个 `new` 有大量分配器开销与内存碎片；
用 `LinearAllocator` **一次分配、零散 construct**，析构时只跑析构函数、内存整块回收。
**这就是「内存池 + placement new」的典型用法**（同类思路见 [05 章 `LinearAllocator`](../08-窗口系统与核心类型/05-内存模型与Global与类型注册.md)）。

#### 类关系总览（FN_lazy_function_graph.hh · L38-315）

```mermaid
%%{init: {"theme":"base","themeVariables":{"fontFamily":"\"Segoe UI\",\"Microsoft YaHei\",sans-serif","fontSize":"14px","lineColor":"#94A3B8","clusterBkg":"#F8FAFC","clusterBorder":"#CBD5E1"},"flowchart":{"htmlLabels":false,"curve":"basis","nodeSpacing":40,"rankSpacing":56,"padding":10,"diagramPadding":12,"useMaxWidth":true},"sequence":{"useMaxWidth":true,"wrap":true,"mirrorActors":false,"messageMargin":30}}}%%
flowchart TB
  subgraph S["Socket 家族"]
    SOCK["Socket（基类）<br/>node_ / type_ / is_input_<br/>index_in_node_ / index_in_graph_"]:::abstraction
    IN["InputSocket<br/>+ origin_（唯一来源）<br/>+ default_value_"]:::data
    OUT["OutputSocket<br/>+ targets_（多个下游）"]:::data
    SOCK --> IN
    SOCK --> OUT
  end

  subgraph N["Node 家族"]
    NODE["Node（基类）<br/>fn_ / inputs_ / outputs_<br/>index_in_graph_"]:::abstraction
    FN["FunctionNode<br/>fn_ ≠ nullptr"]:::compute
    IF["InterfaceNode<br/>fn_ == nullptr<br/>+ socket_names_"]:::compute
    NODE --> FN
    NODE --> IF
  end

  G["Graph（容器）<br/>allocator_ / name_ / nodes_<br/>graph_input/output_node_<br/>graph_inputs_ / graph_outputs_ / socket_num_"]:::input

  G -->|"拥有 1 个"| IF
  G -->|"拥有 N 个"| FN
  NODE -->|"每个有 N 个"| SOCK
  IN -->|"origin_ 指向"| OUT
  OUT -->|"targets_ 指向"| IN

  A1["GraphInputSocket = OutputSocket"]:::result
  A2["GraphOutputSocket = InputSocket"]:::result
  classDef input fill:#DBEAFE,stroke:#2563EB,color:#172554,stroke-width:2px;
  classDef data fill:#CFFAFE,stroke:#0891B2,color:#164E63,stroke-width:2px;
  classDef abstraction fill:#EDE9FE,stroke:#7C3AED,color:#3B0764,stroke-width:2px;
  classDef compute fill:#FEF3C7,stroke:#D97706,color:#78350F,stroke-width:2px;
  classDef result fill:#DCFCE7,stroke:#16A34A,color:#14532D,stroke-width:2px;
```

**两条继承线 + 一条「拥有」线**：

- **Socket** 分 `InputSocket` / `OutputSocket`
- **Node** 分 `FunctionNode` / `InterfaceNode`
- **Graph** 拥有所有节点（`nodes_`），节点拥有所有 socket，socket 之间形成链接

#### `Socket`（L42）—— 成员的职责

| 成员 | 类型 | 含义 |
| --- | --- | --- |
| `node_` | `Node *` | **所属节点**（回指） |
| `type_` | `const CPPType *` | **数据类型**；只有同类型才能连（注释明说） |
| `is_input_` | `bool` | 是输入还是输出（用 bool 而非两个类，省一次 `dynamic_cast`） |
| `index_in_node_` | `int` | 在**本节点内**的序号（第 0 个输入…） |
| `index_in_graph_` | `int` | 在**整张图内**的全局唯一序号（用于数组索引） |

**`is_input_` 的设计值得注意**：`InputSocket`/`OutputSocket` 是子类，但基类还存一个 bool。
**好处**：拿到 `Socket&` 时用 `is_input()` 判断无需 RTTI；`as_input()/as_output()` 只是 `static_cast`。

> **RTTI 是什么**：Run-Time Type Information，C++ 的运行时类型信息。
> 开启它（MSVC `/GR`、GCC/Clang 默认）后，每个多态类对象里会有一个**类型信息指针**（指向 `type_info`），
> 才能使用 `dynamic_cast<T*>`（运行时检查向下转型是否安全）和 `typeid`（查真实类型）。
> **代价**：每个对象多一个指针 + 运行时字符串比较，且在关闭 RTTI 的构建（游戏主机、部分嵌入式）里不可用。
> **Blender 的对策**：**用 `bool is_input_` 手动打标签**，判断走 `if`、转型走 `static_cast`——
> 语义完全等价，但**零运行时开销、不依赖 RTTI**。

#### `InputSocket`（L88）—— 两个专属成员

| 成员 | 含义 |
| --- | --- |
| **`origin_`** | **唯一的数据来源**（一个输入最多一条链接）。注释：origin 类型必须和本 socket 相同 |
| **`default_value_`** | 可为 `nullptr`，**非拥有**指针；输入未链接时用它 |

**「为什么不造一个常量节点」的展开**：

如果把「未连接输入的默认值」也做成图里的节点（一个只输出常量的 `FunctionNode`，再把它的输出连到输入），
那么**每个未连接的输入都要多一个节点 + 一条链接**。而现实是——

```dml-ignore
绝大多数输入都未连接（用户只连了少数关键的几个）
  ↓
给每个未连接输入造常量节点 = 节点数爆炸
  ↓
更多内存、更多调度开销、图也更大更难分析
```

**所以 `default_value_` 是「常量折叠」的极致版本**：**默认值不占节点，直接挂在输入 socket 上**，
执行器读「输入无 origin → 用 `default_value_`」。注释原话：
*"This is technically not needed, because one could just create a separate node that just outputs the value, but that would have more overhead."*

#### 多输入接口怎么办？（`origin_` 只能一个）

这是一个很自然的问题：**几何节点里有「多输入 socket」**（如 Join Geometry 的几何可连好几个），
但 `InputSocket::origin_` 只能指一个来源。怎么兼容？

**答案：多输入不是靠 `InputSocket` 实现的，而是靠一个专门的「收集节点」。**
[`geometry_nodes_lazy_function.cc · L307-339`](../../../source/blender/nodes/intern/geometry_nodes_lazy_function.cc#L307)：

```cpp
/**
 * Used to gather all inputs of a multi-input socket. A separate node is necessary because
 * multi-inputs are not supported in lazy-function graphs.
 */
class LazyFunctionForMultiInput : public LazyFunction {
  Vector<const bNodeLink *> links;
 public:
  LazyFunctionForMultiInput(const bNodeSocket &socket) {
    debug_name_ = "Multi Input";
    for (const bNodeLink *link : socket.directly_linked_links()) {
      ...
      inputs_.append({"Input", CPPType::get<SocketValueVariant>()});  // ① 每条链接一个普通输入
      this->links.append(link);
    }
    outputs_.append({"Output", CPPType::get<GeoNodesMultiInput<SocketValueVariant>>()}); // ② 输出一个"列表"
  }
  void execute_impl(lf::Params &params, const lf::Context &) const override {
    auto &values = *new (output_ptr) GeoNodesMultiInput<SocketValueVariant>();
    for (int i : inputs_.index_range()) {
      values.values.append(params.extract_input<SocketValueVariant>(i));  // ③ 逐个收集进列表
    }
    params.output_set(0);
  }
};
```

**做法**：

```dml-ignore
几何节点的"多输入 socket"（可连 N 条）
  ↓ 建图时
插入一个 LazyFunctionForMultiInput 节点：
   · N 个普通 InputSocket（每条链接对应一个，各自 origin_ 唯一）
   · 1 个输出，类型是 GeoNodesMultiInput<SocketValueVariant>（一个"值列表"）
  ↓
下游节点的那个输入 socket，接收这一个"列表值"
```

**关键洞察**：

| 层 | 是否支持「一输入多来源」 |
| --- | --- |
| `lf::Graph` 的 `InputSocket` | ❌ 只有 `origin_` 一个 |
| **几何节点层（多输入 socket）** | ✅ 用**一个收集节点**把 N 条链接聚成一个列表 |

**所以「多输入」是在几何节点建图时被「翻译」成「N 个普通输入 + 1 个列表输出」的**，
`lf::Graph` 本身保持「一输入一来源」的简单模型——**用一层适配换取了核心数据结构的简单性**。

#### `OutputSocket`（L116）

| 成员 | 含义 |
| --- | --- |
| **`targets_`** | `Vector<InputSocket *>`——**一个输出可连任意多个输入** |

**输入/输出的不对称是这套设计的核心**：

```dml-ignore
InputSocket  : origin_   （至多 1 个来源）→ 数据"从哪来"
OutputSocket : targets_  （任意多个下游）→ 数据"到哪去"
```

#### `Node`（L133）—— 成员的职责

| 成员 | 类型 | 含义 |
| --- | --- | --- |
| **`fn_`** | `const LazyFunction *` | 本节点对应的函数。**`nullptr` 表示是 `InterfaceNode`**。**不拥有**（注释：函数不属于 Node，也不属于 Graph） |
| `inputs_` | `Span<InputSocket *>` | 输入 socket 数组（**Span 非拥有**） |
| `outputs_` | `Span<OutputSocket *>` | 输出 socket 数组 |
| `index_in_graph_` | `int` | 由 `Graph::update_node_indices()` 填；默认 `-1`。**用一个数组索引替代 hash map**（注释：性能考虑） |

**`fn_ == nullptr` 就是类型标签**——省掉虚函数/枚举；`is_interface()` 就是 `fn_ == nullptr`。

#### `FunctionNode`（L179）/ `InterfaceNode`（L188）

| 类 | 差异 |
| --- | --- |
| `FunctionNode` | 只有一个 `function()` 返回 `*fn_` |
| `InterfaceNode` | 多一个 `Vector<std::string> socket_names_`（因为接口节点的 socket 名需要自己存） |

**都是 `final`**——不允许再派生，保证「节点只有这两种」。

#### 两个容易搞混的别名（L201-202）

```cpp
using GraphInputSocket  = OutputSocket;   // ★ 图输入 = 输出 socket
using GraphOutputSocket = InputSocket;    // ★ 图输出 = 输入 socket
```

**注释解释了原因**：

> *"Interface input sockets are actually output sockets on the input node. This renaming makes the code less confusing."*

**从「图」的角度看**：

```dml-ignore
用户往图里喂数据 → 图"输出"给内部 → 所以图的 input socket 在内部是 OutputSocket（数据源）
图向外吐数据     → 图"输入"自内部 → 所以图的 output socket 在内部是 InputSocket（数据汇）
```

**站在「节点的输入/输出节点」视角就懂了**：`graph_input_node_` 是一个 `InterfaceNode`，
它的**输出** socket 才是「图的输入」。所以别名把语义掰正。

#### `Graph`（L207）—— 成员一览

| 成员 | 类型 | 含义 |
| --- | --- | --- |
| `allocator_` | `LinearAllocator<>` | **所有节点和 socket 的分配器**（析构时整块释放） |
| `name_` | `StringRefNull` | debug 名（指向 allocator 内存，不拥有） |
| `nodes_` | `Vector<Node *>` | **所有节点**；`[0]`=接口输入节点，`[1]`=接口输出节点 |
| `graph_input_node_` | `InterfaceNode *` | 图输入接口节点（= `nodes_[0]`） |
| `graph_output_node_` | `InterfaceNode *` | 图输出接口节点（= `nodes_[1]`） |
| `graph_inputs_` | `Vector<GraphInputSocket *>` | 图的对外输入 socket 列表（= 输入节点的 outputs） |
| `graph_outputs_` | `Vector<GraphOutputSocket *>` | 图的对外输出 socket 列表（= 输出节点的 inputs） |
| `socket_num_` | `int` | socket 总数；**用作 `index_in_graph` 的数组长度** |

**为什么同时存 `nodes_` 和 `graph_input_node_`/`graph_output_node_`**：
`nodes_` 用于**遍历所有节点**；两个裸指针用于**直接访问接口节点**（O(1)，不用按下标找）。

**`socket_num_` 的作用**：`Socket::index_in_graph_` 取值范围是 `[0, socket_num_)`，
所以外部可以用 `Array<T, socket_num()>` 直接按 socket 下标索引——**这就是 `index_in_graph` 存在的意义**。

**关键方法分组**：

| 类别 | 方法 |
| --- | --- |
| **建图**（构建期） | `add_function` / `add_input` / `add_output` / `add_link` / `clear_origin` |
| **索引**（建图后） | `update_node_indices` / `update_socket_indices` / `node_indices_are_valid` |
| **查询** | `nodes()` / `function_nodes()` / `graph_inputs()` / `graph_outputs()` / `socket_num()` |
| **调试** | `to_dot(options)`（导出 Graphviz） |

**注意「建图 ↔ 索引」是两阶段**：`add_*` 时不维护 `index_in_graph`；
全部加完后调 `update_*_indices()` 一次性编号（省去每次 add 都重编号的开销）。

### 2.4 隐式类型转换表：`get_implicit_type_conversions()`

`build()` 第 ④ 步那句 `conversions_ = &bke::get_implicit_type_conversions();` 拿到的，就是这张表。

#### 它解决什么

几何节点的 socket 类型很多（`float` / `float3` / `int` / `bool` / `Color` / `Quaternion`…）。
**两个不同类型能连吗？** 比如 `float` 输出接 `float3` 输入——可以（自动扩展）。
**这些「隐式可转换」关系就是一张静态表**，建图时查它决定「要不要在中间插一个转换节点」。

#### 表是怎么建出来的

[`type_conversions.cc · L657`](../../../source/blender/blenkernel/intern/type_conversions.cc#L657)：

```cpp
static DataTypeConversions create_implicit_conversions()
{
  DataTypeConversions conversions;

  add_implicit_conversion<float, float2, float_to_float2>(conversions);   // ← L661
  add_implicit_conversion<float, float3, float_to_float3>(conversions);   // ← L662 你问的这行
  add_implicit_conversion<float, float4, float_to_float4>(conversions);
  ...
  add_implicit_conversion<math::Quaternion, float3, quaternion_to_float3>(conversions);
  ...
  return conversions;
}
```

**每一行 = 一条「From → To」规则**，模板参数依次是：
`<源类型, 目标类型, 具体的转换函数>`。

**`add_implicit_conversion` 模板（L51）内部为每条规则做三件事**：

```cpp
template<typename From, typename To, To (*ConversionF)(const From &)>
static void add_implicit_conversion(DataTypeConversions &conversions)
{
  static const CPPType &from_type = CPPType::get<From>();
  static const CPPType &to_type = CPPType::get<To>();
  static auto multi_function = mf::build::SI1_SO<From, To>(...)  // ① 多函数版（支持整段数组）
  static auto convert_single_to_initialized = ...;               // ② 单值版（目标已构造）
  static auto convert_single_to_uninitialized = ...;             // ③ 单值版（目标未构造，需 placement new）
  conversions.add(from_type, to_type, multi_function,
                  convert_single_to_initialized, convert_single_to_uninitialized);
}
```

**三条实现各有用处**：

| 变量 | 场景 |
| --- | --- |
| `multi_function` | 一次转一整段（field 求值时批量） |
| `convert_single_to_initialized` | 目标内存已有对象，直接赋值 |
| `convert_single_to_uninitialized` | 目标内存是裸内存，需 `new (dst) To(...)` |

**`static` 关键字的用意**：`from_type`/`to_type`/`multi_function`/两个 lambda 全是 `static`
——**每条规则只初始化一次**（函数内 `static` 局部变量的首次执行初始化），后续调用零成本复用。

#### 关键语法：`To (*ConversionF)(const From &)` 是什么

```cpp
template<typename From, typename To, To (*ConversionF)(const From &)>
static void add_implicit_conversion(DataTypeConversions &conversions)
```

**前两个是「类型」模板参数，第三个是「非类型」模板参数（non-type template parameter）。**

| 参数 | 类别 | 传入的是 |
| --- | --- | --- |
| `typename From` | 类型参数 | 源类型，如 `float` |
| `typename To` | 类型参数 | 目标类型，如 `float3` |
| **`To (*ConversionF)(const From &)`** | **非类型参数** | **一个函数指针（具体函数的地址），如 `&float_to_float3`** |

**怎么读这个声明**：

```dml-ignore
To        (*ConversionF) (const From &)
 │              │              │
 │              │              └─ 参数：一个 const From&
 │              └─ 名字 ConversionF，是个指针
 └─ 返回值类型：To
= "一个函数指针，指向 【To f(const From&)】 形式的函数"
```

**对应调用处**：

```cpp
add_implicit_conversion<float, float3, float_to_float3>(conversions);
//                     ↑From  ↑To     ↑ 这个函数名就是 ConversionF 的实参
```

`float_to_float3` 的签名是 `static float3 float_to_float3(const float &a)`——**完全匹配**，
所以能直接当模板实参传进去。

**为什么「套一层 lambda」才能内联（这是关键，别理解错）**

> ⚠️ **勘误**：早期版本写成「用模板参数而不是普通函数参数才能内联」——**这个说法是错的**。
> `ConversionF` 本来就是模板参数（非类型），问题不在「模板 vs 普通参数」，
> 而在**传给 `SI1_SO` 的「可调用体的类型」是「函数指针」还是「闭包类型」**。

先看 `SI1_SO` 的签名（[FN_multi_function_builder.hh · L156](../../../source/blender/functions/FN_multi_function_builder.hh#L156)）：

```cpp
template<typename In1, typename Out1, typename ElementFn, typename ExecPreset = ...>
inline auto SI1_SO(const char *name, ElementFn &&element_fn, const ExecPreset exec_preset = ...);
```

**`ElementFn` 是从你传进去的可调用体「推导」出来的类型。**

再看这句注释（`type_conversions.cc · L60`）：

```cpp
/* Use lambda instead of passing #ConversionF directly, because otherwise the compiler won't
 * inline the function. */
[](const From &a) { return ConversionF(a); }
```

**两种传法的差别**：

| 传法 | `ElementFn` 推导为 | 运行时怎么调用 |
| --- | --- | --- |
| 直接传 `ConversionF` | `To (*)(const From &)`（**函数指针类型**） | 存的是**地址**，`element_fn(a)` 是**间接跳转** |
| **包一层 lambda** | **一个唯一的闭包类型**（无状态） | `operator()` 的函数体就在你眼前 → **直接调用 `ConversionF`**，可内联 |

**为什么 lambda 版能内联**：

```dml-ignore
闭包类型的 operator() 是一个「有函数体、可见、无状态」的成员函数：
   operator()(const From &a) { return ConversionF(a); }
                                      ↑
                                    这是模板参数，编译期常量（具体函数地址）
   ↓
调用点 = 直接 call 到 float_to_float3 的函数体
   ↓
SI1_SO 生成的逐元素代码里可以把它整个内联掉
```

**函数指针版为什么不行**：

```dml-ignore
ElementFn = To(*)(const From &)   —— 类型里不含"指向哪个函数"
    ↓
进入 SI1_SO 后，element_fn 是一个"运行时指针参数"
    ↓
element_fn(a) = 通过指针间接调用 → 编译器不保证能内联
（即便实参是常量，跨过函数边界后信息丢失）
```

**所以 lambda 的真正作用是**：把「一个函数指针**值**」变成「一个**类型**上就带有确定目标的无状态闭包」——
**让调用点变成直接调用，从而可内联**。

**而 `ConversionF` 之所以能当 lambda 里的常量，是因为它是非类型模板参数**：
`ConversionF` 在**每个模板实例化**里是一个编译期常量，不需要在运行时传。

**一句话**：**模板参数让目标变成「编译期常量」，lambda 让调用变成「直接调用」；两者配合才能内联。**

#### 本段（L51-74）出现的类型与函数逐个说

| 名字 | 是什么 | 作用 |
| --- | --- | --- |
| `DataTypeConversions` | 一张「谁来转 from→to」的二维表 | `conversions_storage_` 存所有 `ConversionFunctions`；`conversions_by_type_index_` 用 `type_index` 二维下标查 |
| **`ConversionFunctions`**（L20） | 一条转换规则的三种实现 | 三个字段：`multi_function`（多函数版）+ 两个单值函数指针（已构造/未构造） |
| `conversions.add(from, to, fn, f1, f2)` | 往表里登记一条规则 | 内部按 `type_index` 扩容二维数组并存指针 |
| `CPPType::get<From>()` | 取类型 `From` 的 `CPPType` 单例 | `CPPType` 是"运行时类型描述"（大小、名字、构造/析构/拷贝），所有类型操作用它 |
| **`mf::build::SI1_SO<From,To>`** | 生成器：把「逐元素函数」包成 `MultiFunction` | 让转换能一次处理整段（field 求值），也能处理单个 |
| `MultiFunction` | 可对 IndexMask 批量调用的函数对象 | 支持「一段值」和「单值」两种调用方式 |
| `mf::build::exec_presets::AllSpanOrSingle()` | 执行预设 | 告诉生成器：允许"全 span（批量）或单值"两种调用形态 |
| `mf::DataType::ForSingle<From>()` | 把 C++ 类型包成「单个值」的 `DataType` | 表里用 `DataType`（还可能是 field/向量）而非裸 `CPPType` |
| `convert_single_to_initialized` | `[](src,dst){ *static_cast<To*>(dst) = ConversionF(*static_cast<const From*>(src)); }` | 目标内存**已构造** → 用赋值 |
| `convert_single_to_uninitialized` | `[](src,dst){ new (dst) To(ConversionF(...)); }` | 目标内存是**裸内存** → placement new |

**为什么需要「已构造 / 未构造」两版**：多函数与 lazy 求值在**裸内存**上操作（不知道对象是否已构造），
`socket` 新建时是未构造的，复用缓冲区时是已构造的——两种场景各要一个函数。

#### `SI1_SO` 这个名字怎么读

**`SI1_SO` = 1 个 Single-Input + 1 个 Single-Output。**

| 片段 | 含义 |
| --- | --- |
| `S` | **Single**（单值，区别于 Vector/Field 的整段） |
| `I` | **Input** |
| `1` | 个数（1 个输入） |
| `_S` | **Single**（输出也是单值） |
| `O` | **Output** |

**同族命名**（[FN_multi_function_builder.hh · L151-400](../../../source/blender/functions/FN_multi_function_builder.hh#L151)）：

| 名字 | 含义 |
| --- | --- |
| `SI1_SO` / `SI2_SO` … `SI8_SO` | N 个单值输入 → 1 个单值输出 |
| `SI1_SO2` / `SI1_SO3` | 1 个单值输入 → 2 / 3 个单值输出 |
| **`SM`** | 1 个 **S**ingle-**M**utable 参数（原地修改，无输出） |
| `SM_SO` | Mutable + Output |

**为什么叫 "Single"**：因为这些模板只接受「每个参数是单个值」的 `element_fn`
（`[](const From &a) { return To(...); }`）。**要处理整段（field），由 `ExecPreset` 决定运行时怎么循环**——
模板本身仍是"单元素函数"。

#### 为什么和 `mf` / field 扯上关系

因为**几何节点的值有两种形态**，而转换表必须两种都能转：

| 形态 | 含义 | 例子 |
| --- | --- | --- |
| **Single（单值）** | 一个值 | 常量 `1.0` |
| **Field（逐元素/向量）** | 每个几何元素一个值 | 每个顶点的位置 |

**`mf::DataType` 正是描述这个的**（[FN_multi_function_data_type.hh · L19](../../../source/blender/functions/FN_multi_function_data_type.hh#L19)）：

```cpp
class DataType {
  enum Category { Single, Vector };   // ← 单值 or 向量（field）
  Category category_;
  const CPPType *type_;
};
```

**所以 `conversions.add(mf::DataType::ForSingle<From>(), mf::DataType::ForSingle<To>(), ...)`
登记的是「单值→单值」的规则**；但同一条规则可以被**向量化执行**——
因为 `MultiFunction` 的调用约定就是「对一段 `IndexMask` 批量调用」：

```dml-ignore
MultiFunction::call(mask, params)
   └─ 对 mask 里每个元素 i：
        读 params[i]（来自 virtual array / field）
        算 element_fn(...)
        写 params[i]
```

**`exec_presets::AllSpanOrSingle()` 的作用**就在这里（[BLI_virtual_array_exec.hh · L84](../../../source/blender/blenlib/BLI_virtual_array_exec.hh#L84)）：
它允许「所有输入都是整段 span」或「单值」两种形态，并**为这两种形态分别生成优化的循环
（`use_devirtualization = true`）**，避免逐元素虚调用。

**一句话串起来**：

```dml-ignore
element_fn（普通 C++ 函数，单值）
   ↓ SI1_SO 包成
MultiFunction（可对 IndexMask 批量调用）
   ↓ 通过 ExecPreset 生成"整段/单值"两种循环
既能转单个值，也能转整条 field
   ↓ 建图时
若链接两端类型不同 → 插一个"转换节点"（内部就是这个 MultiFunction）
```

**为什么非要用 `MultiFunction` 而不能直接存函数指针**：因为几何节点求值**以 field 为主**，
需要「一次算一大段」的向量化能力；`MultiFunction` + `IndexMask` + virtual array 就是这套批量机制的统一接口。

#### 表是「一次性构建、永久只读」

```cpp
// type_conversions.cc · L817
const DataTypeConversions &get_implicit_type_conversions()
{
  static const DataTypeConversions conversions = create_implicit_conversions();  // ← 函数内 static
  return conversions;
}
```

**`static const` 局部变量 = 「首次调用时构建一次，之后所有人共享同一份」。**
所以 `build()` 里每次拿到的都是同一个对象的指针，**不会重复构建上百条规则**。

#### 为什么工厂里的 `DataTypeConversions conversions;`（L659）不是 `static`

```cpp
// L657
static DataTypeConversions create_implicit_conversions()
{
  DataTypeConversions conversions;   // ← L659：普通的栈上局部变量，不是 static
  ...
  return conversions;                // 按值返回（NRVO / move）
}
```

**两个原因，第二个是硬约束**：

**原因 1 — 职责分离**：工厂只负责「造一个」，**是否缓存由调用方决定**。
真正需要「只造一次」的地方是 `get_implicit_type_conversions()` 里的 `static const`。
**工厂保持无状态，才能被别处拿来造「另一份独立可改的表」**。

**原因 2（关键）— `DataTypeConversions` 不可拷贝，`static` 局部 + 按值返回会编译失败**：

```cpp
class DataTypeConversions {
  Vector<std::unique_ptr<ConversionFunctions>> conversions_storage_;   // unique_ptr → 不可拷贝
  Vector<Vector<ConversionFunctions *>> conversions_by_type_index_;
};
```

- **现在写法**：`return conversions;` 对**非 static 局部**，走 **NRVO（具名返回值优化）或移动构造** → 合法。
- **若改成 `static DataTypeConversions conversions;`**：`return conversions;` 就变成**从 static 对象拷贝** →
  而 `unique_ptr` 成员使拷贝构造被删除 → **编译错误**。

**所以这里「不是 static」不是风格选择，而是类型系统的必然。**

**顺带一个对比**：`get_implicit_type_conversions()` 返回的是 **`const &`**（引用），
所以那里可以用 `static const` 而无需拷贝；两个函数一个「按值造」一个「按引用缓存」，配合得刚好。

#### `return conversions;` 按值返回，会多拷贝一遍吗？

**不会。因为这是「具名返回值优化（NRVO）」。**

```cpp
DataTypeConversions create_implicit_conversions() {
  DataTypeConversions conversions;   // ① 表面上看：在栈上构造
  ...
  return conversions;                // ② 表面上看：拷贝/移动到返回值
}

static const DataTypeConversions conversions = create_implicit_conversions();  // ③
```

**编译器实际做的事**：

```dml-ignore
conversions 直接被构造在「调用方那块存储」里（即 ③ 的 static 对象存储）
   ↓
于是 ② 那次"返回"根本不产生新对象
   ↓
零拷贝、零移动
```

**这就是 NRVO（Named Return Value Optimization）**：把「具名局部变量」直接放在调用方提供的存储里构造，
省掉返回值这一步。

**几个要点**：

| 问题 | 回答 |
| --- | --- |
| NRVO 是标准强制的吗？ | **不是强制的**（只有「纯右值」的拷贝消除在 C++17 是强制的；具名变量的 NRVO 是可选的），但**所有主流编译器在 -O0 以外的场景都会做** |
| 万一没做 NRVO 呢？ | 退化为 **move 构造**；`DataTypeConversions` 的成员是 `Vector`/`unique_ptr`（都可移动），**move 只是交换指针，O(1)**，依然不拷贝内容 |
| 那为什么不能干脆 `return std::move(conversions)`？ | **反而有害**：`std::move` 会把具名变量变成右值引用，**阻止 NRVO**，强制走 move —— 更慢。**写 `return conversions;` 才是对的** |

**为什么这里没有「返回引用/指针」的选项**：

```dml-ignore
return &conversions;   ← 悬空：局部变量出作用域就没了
return conversions;    ← 正确：值语义交给调用方（NRVO 零成本）
```

**「按值返回 + 调用方 static 缓存」是唯一既安全又零成本的组合**：
工厂造值（可造多份）、调用方决定只造一次并长期持有。

#### 追问 1：为什么叫「**具名**返回值优化」？为什么只有具名的才（可能）被优化？

C++ 里其实有**两个**相关但强度不同的优化：

| 名字 | 返回表达式 | 是否强制 | 例子 |
| --- | --- | --- | --- |
| **RVO / URVO**（无名） | 一个**临时量（纯右值）** | **C++17 起强制**（"guaranteed copy elision"） | `return Foo();` |
| **NRVO**（具名） | 一个**有名字的局部变量**（左值标识符） | **可选**（编译器自愿做） | `Foo f; return f;` |

**「具名」= 被返回的表达式是「一个局部变量的名字」**，而不是一个临时量。
所以 `return conversions;` 属于 NRVO，`return DataTypeConversions();` 属于 RVO。

**为什么临时量是强制的、具名的却是可选的**：

- 临时量的情形（`return Foo();`）**不改变任何可观察行为**（临时量本来就没有名字、没人能观察它的地址），
  标准可以直接规定"不构造临时量"，无副作用 → **强制**。
- 具名的情形（`return f;`）**会改变可观察行为**：程序里可能有 `&f` 取了它的地址、
  或者有别名指向它。如果"把 f 直接当返回值"，`&f` 的语义就变了。
  所以标准只能说"允许编译器消除这次拷贝"，**不能强制** → **可选**。

**关键**：NRVO 优化的是「本该有的一次构造（+ 一次析构）」；
它之所以能省，是因为标准允许「把局部对象和返回对象视为同一个对象」。

#### 追问 2：没显式写 `move`，凭什么「退化为 move」？

**因为 C++11 有一条专门规则：「返回局部变量时，编译器自动把它当右值」。**

```cpp
T f() {
  T x;
  return x;      // ★ 标准规定：这里对 x 的"隐式移动（implicit move）"
}
```

**规则大意**（[class.copy.elision]）：`return` 语句里，如果表达式是
**「一个非 volatile 的、自动存储期的局部变量（或函数参数）的名字」**，
则**先按右值（xvalue）做重载决议**——也就是**优先选移动构造**。

**所以流程是两段式，全自动**：

```dml-ignore
return conversions;
  ↓
① 编译器先尝试 NRVO（把 conversions 直接建在返回槽里）→ 成功则 0 次额外拷贝/移动
  ↓ 若不做 NRVO
② 语言自动把 conversions 当右值 → 调用「移动构造」→ move（不拷贝内容）
```

**你一行 `std::move` 都没写，但第 ② 步的 move 是语言替你做的**——
这叫**隐式移动（implicit move）**。所以"退化为 move"不是要你手写，而是编译器自动补的。

#### 追问 3：既然会自动 move，为什么手写 `return std::move(conversions);` 反而更慢？

**因为手写 `std::move` 会「破坏 NRVO 的资格」。**

NRVO 的适用条件是：返回表达式必须**是那个局部变量的名字**（一个 id-expression）。
而 `std::move(conversions)` 是一个**函数调用表达式**（结果是 xvalue）——**不再是"名字"**，于是：

```dml-ignore
return conversions;        → 是名字  → ① NRVO 可用（0 次*额外*的拷贝/移动）
return std::move(conversions); → 是调用表达式 → ① NRVO 不可用
                                                → 只能走 ② move（必然 1 次）
```

**对比两个版本的实际开销**（"构造"只数**额外**的拷贝/移动构造，不含那个必然要构造的 `conversions` 本身）：

| 写法 | NRVO | 额外拷贝/移动 | 额外开销 |
| --- | --- | --- | --- |
| `return conversions;` | ✅ 可做 | 0（若 NRVO 生效） | **0** |
| `return std::move(conversions);` | ❌ 被破坏 | 1（必然） | **1 次 move** |

**这就是常说的「不要对你要 return 的局部变量写 std::move」**——
你以为在"帮编译器省一次拷贝"，实际上**把一个可能为 0 的操作变成必然的 1 次**。

> 补充：`std::move` 的意义是"把左值转成右值以匹配移动构造"，用于**你确实要把对象交给别处**时。
> 而 `return 局部变量;` 这个场景语言已经自动帮你转右值了，再手写就是多余且有害。

#### 追问 4：被构造在「调用方存储」里，那出函数作用域时还析构吗？

**NRVO 生效时：不析构。因为这个对象「就是」调用方的那个对象，不是两个对象。**

```dml-ignore
NRVO 生效：
   局部变量 conversions  与  调用方的 static 对象  是【同一个对象】
       ↓
   函数返回（走过 } ）时，对象依然活着（它在调用方那边）
       ↓
   析构发生在【调用方对象的生命周期结束时】
       ↓
   这里是 static const → 在【程序退出】时才析构一次
   （全程只构造 1 次、析构 1 次）
```

**如果 NRVO 没生效（退化为 move）**：

```dml-ignore
存在【两个不同的对象】：
   ① 局部 conversions（A）：先默认构造出来；返回时被 move 走（内容搬给 B）；
      函数走到 } → A 出作用域 → 析构 A（此时 A 内部指针已被搬空，析构很便宜）
   ② 调用方对象（B）：由 A move 构造而成；程序退出时析构 B

计数（把"构造"理解为任何构造函数调用）：
   构造：A 的默认构造 1 次 + B 的移动构造 1 次 = 2 次
   析构：A 1 次 + B 1 次                        = 2 次
```

**为什么是「析构两次」**：因为确实有**两个对象**（A 和 B），各自析构一次。
**而 NRVO 生效时只有一个对象**（A 和 B 是同一个），所以只析构一次。

**所以「构造在调用方存储里」的直接后果是**：
**局部变量的作用域结束了，但对象生命周期没结束**——它的所有者变成了调用方。
`static` 对象要到 `main` 结束（`exit`）才析构，绝不会在工厂函数返回时析构。

**这也是为什么不能返回局部变量的指针/引用**：
一旦 NRVO 生效，"局部变量"其实是调用方的对象（地址是调用方的）——但**语言层面你不该依赖这个**，
因为 NRVO 是可选的，换个编译器可能就悬空了。**返回引用/指针在语义上永远是错的。**

#### 追问 5：`prvalue` 是什么（三个值类别速查）

`prvalue` = **pure rvalue（纯右值）**。要说清它，得先看 C++ 的**三个基本值类别**：

| 值类别 | 有身份吗（能取地址 / 有名字） | 能被"搬走"吗 | 典型例子 |
| --- | --- | --- | --- |
| **lvalue**（左值） | ✅ 有 | ❌ 不能自动搬 | 变量名 `x`、`*p`、`arr[0]` |
| **xvalue**（将亡值） | ✅ 有 | ✅ 能 | `std::move(x)`、`static_cast<T&&>(x)` |
| **prvalue**（纯右值） | ❌ **没有** | （本身就是纯值，无所谓搬） | `42`、`Foo()`、`a + b`、`f()`（返回 `T`） |

**再合成两个大类**：

```dml-ignore
glvalue（泛左值）= lvalue + xvalue       → "有身份"
rvalue（右值）   = xvalue + prvalue      → "可被移动 / 是纯值"
```

**三者的区别用一句话记**：

```dml-ignore
lvalue  : 有名字、有地址，是"一个长期存在的东西"
xvalue  : 有地址，但明确表示"我马上就不用了，可以搬"
prvalue : 连地址都没有，纯粹是"一个算出来的值"
```

**「prvalue 没有身份」是什么意思**：

```cpp
Foo()      // 没有名字，你没法写 &Foo()
42         // 没有名字
a + b      // 计算结果，没有名字
```

**prvalue 只在"需要物化成对象"时才变成临时对象（materialization）**：

```cpp
int x = 42;            // 42 是 prvalue，直接初始化 x，不产生独立临时对象
const int &r = 42;     // 42 是 prvalue，绑定到引用 → 这里才"物化"成临时对象
Foo f = Foo();         // Foo() 是 prvalue，C++17 直接构造 f，无临时
```

**回到本节的三种 return**：

| 返回写法 | 返回表达式是什么类别 | 后果 |
| --- | --- | --- |
| `return Foo();` | **prvalue** | C++17 **强制**无临时量（guaranteed copy elision） |
| `return x;` | **lvalue**（但语言规则把它当 xvalue 做重载决议 = 隐式 move） | NRVO 可选；不做则 move |
| `return std::move(x);` | **xvalue** | NRVO 不可用（不是"名字"）→ 必然 move |

**为什么 `std::move` 会破坏 NRVO**：NRVO 要求返回表达式是**"一个局部变量的名字"（id-expression，属于 lvalue）**；
`std::move(x)` 是**函数调用**，得到的是 **xvalue**，不是名字 → 条件不满足。

#### 追问 6：多出来的到底是「拷贝」还是「移动」？三种构造有啥区别？

**答案：是多出来的那一次是【移动构造（move constructor）】——不是拷贝。**

**为什么是移动而不是拷贝**：`return conversions;` 里返回的是**局部变量**，
标准规定这里做「隐式移动（implicit move）」——**优先匹配移动构造**，
只有当类型没有可用移动构造时才会退回拷贝构造。

**对 `DataTypeConversions` 来说，移动构造是编译器自动生成的**（逐成员 move），
而拷贝构造因 `unique_ptr` 成员被**删除**——所以这里必然走移动。

##### 三种构造对比

| 构造 | 签名 | 从什么建 | 典型开销 | 例 |
| --- | --- | --- | --- | --- |
| **默认构造** | `T()` | **无来源**，从零开始 | 初始化成员（可能廉价） | `DataTypeConversions conversions;` |
| **拷贝构造** | `T(const T& other)` | **另一个对象的内容**（原样复制） | **O(n)**：分配 + 逐元素复制 | `T b = a;` |
| **移动构造** | `T(T&& other)` | **另一个对象的资源**（搬走，并把它掏空） | **O(1)**：只交换指针 | `T b = std::move(a);` |

**核心区别一句话**：

```dml-ignore
默认构造：无中生有
拷贝构造：复制一份（原对象不动，新对象独立）
移动构造：把原对象的"内脏"搬过来（原对象被掏空，但依然合法、可析构）
```

##### 「移动构造」具体干了什么

以 `DataTypeConversions` 为例，编译器生成的移动构造 ≈：

```cpp
DataTypeConversions(DataTypeConversions &&other) noexcept
    : conversions_storage_(std::move(other.conversions_storage_)),   // 偷走 Vector 的堆缓冲
      conversions_by_type_index_(std::move(other.conversions_by_type_index_))
{}
```

**`Vector` 的移动 = 把「数据指针 + 大小 + 容量」直接复制过来，再把源对象的指针置空**：

```dml-ignore
移动前：              移动后：
A.data ──▶ [1,2,3]    B.data ──▶ [1,2,3]   （缓冲原地不动，只是所有者换人）
B.data = ?            A.data = nullptr, A.size = 0   （A 被掏空，但仍是合法对象，可安全析构）
```

**所以「移动」不碰元素本身**——**没有分配、没有逐元素复制**，只是把指针改了名字。这就是 O(1)。

##### 回到那张表（重新排清楚）

| 情形 | 对象个数 | 构造次数 | 其中 | 析构次数 |
| --- | --- | --- | --- | --- |
| **NRVO 生效** | 1 | 1（默认构造，直接造在目标存储） | 额外 0 | 1 |
| **退化为 move** | 2（A、B） | 2 = 默认构造 1 + **移动构造 1** | 额外 **1 次 move** | 2（A、B 各一次） |

**所以"多出来的"是：一次移动构造 + 一次额外析构。**

##### 为什么 `DataTypeConversions` 只能移动、不能拷贝

```cpp
class DataTypeConversions {
  Vector<std::unique_ptr<ConversionFunctions>> conversions_storage_;   // unique_ptr 不可拷贝
  Vector<Vector<ConversionFunctions *>> conversions_by_type_index_;
};
```

- `unique_ptr` 的拷贝构造被 `= delete` → **整个类的拷贝构造被隐式删除**
- 但移动构造逐成员 move（`Vector` 可移动、`unique_ptr` 可移动）→ **移动构造仍可用**

**这就是为什么前面说「工厂返回局部变量」必须靠 NRVO 或 move——因为它根本无法拷贝。**

#### 追问 7：「隐式移动」和「NRVO 优化」到底哪个发生？会不会既优化又移动？

**两者是【互斥的两条路】，不会同时发生。** 它们是"最佳情况"与"保底退路"的关系。

`return conversions;` 的执行分两步决策：

```dml-ignore
第一步：编译器【可以】做 NRVO（拷贝消除）
        ├─ 做了 → 对象直接造在返回槽里
        │        ⇒ 没有源对象、没有目标对象之分 ⇒ 不移动、不拷贝（0 次）
        │
        └─ 没做 → 进入第二步

第二步：语言规定「返回局部变量按右值处理」（implicit move）
        ⇒ 用【移动构造】而不是拷贝构造（1 次 move，不是 copy）
```

**所以：**

| 说法 | 属于哪一层 | 是否保证 |
| --- | --- | --- |
| **NRVO** | **优化**：可以跳过"构造返回对象"这一步 | **可选**（编译器自愿） |
| **隐式移动** | **语义**：一旦不消除，就按 move 而非 copy 来构造 | **保证**（C++11 起） |

**「优化」和「移动」的关系一句话**：

> **隐式移动保证你"最坏也只付一次 move（不是一次 copy）"；**
> **NRVO 是在此之上再"把这次 move 也省掉"。能省就省，省不掉就是 move——不会更差。**

**为什么标准允许 NRVO 偏离"抽象机器"**：拷贝消除（copy elision）是标准**明文豁免**于 as-if 规则的一个特例——
因为它能改变可观察行为（构造/析构次数），所以只能"允许"，不能强制（具名情形）。

**完整决策树（把 3 种写法放进去）**：

```dml-ignore
return Foo();          → prvalue → C++17【强制】零临时量（guaranteed elision）
return x;（x 局部）
   ├─ NRVO 生效 → 0 次额外
   └─ NRVO 不生效 → 隐式 move → 1 次 move
return std::move(x);   → xvalue → 无 NRVO 资格 → 必然 1 次 move
```

**所以「又说是移动、又说优化了」并不矛盾**：
**NRVO 是"能不做就不做"，隐式移动是"非做不可时做最便宜的那种（move 而非 copy）"。**

#### 附录 A：`TypeSequence` 与 `at_index` 那行「丑陋语法」

```cpp
// BLI_parameter_pack_utils.hh · L70
template<typename... T> struct TypeSequence {
  static constexpr size_t size() noexcept { return sizeof...(T); }

  template<size_t I> using at_index = std::tuple_element_t<I, std::tuple<T...>>;   // L82
};
```

**先拆 L82 这行，它其实由三层嵌套组成，从内往外读**：

| 片段 | 作用 |
| --- | --- |
| `std::tuple<T...>` | 把参数包 `T...` **重新打包成一个 `std::tuple`** —— 因为 `tuple_element` 只接受 tuple 形状的东西 |
| `std::tuple_element_t<I, Tuple>` | 标准库 trait：取 `Tuple` 的**第 I 个类型**。`_t` 后缀 = 它的 `::type` 别名 |
| **`template<size_t I> using at_index = …`** | **别名模板**（alias template）—— 一个「**类型层面的函数**」：给它一个下标 `I`，返回一个类型 |

**用法**：

```cpp
using Seq = TypeSequence<float, float3, int>;
Seq::size();              // 3
Seq::at_index<0>          // = float
Seq::at_index<1>          // = float3
Seq::at_index<2>          // = int
```

**为什么必须绕这么一圈**：C++（到 C++23 为止）**不能用下标直接取参数包里的类型**，
标准做法就是「包 → tuple → `tuple_element_t`」。
（C++26 才引入**包下标** `T...[I]`，可以一句话替代这行。）

**`using at_index = ...` 是「别名模板」，不是普通 `typedef`**：它带模板参数 `I`，所以 `at_index<1>` 本身就是个类型名，
可以像类型一样用在任何需要类型的地方（比如 `at_index<1> x;`）。

#### 附录 A-补：`std::tuple` 是什么？为什么「每次用 `at_index`」**不会**构造元组

**`std::tuple` 是「定长、可装不同类型」的聚合体（product type）。**

```cpp
std::tuple<int, std::string, float> t{42, "hi", 1.5f};   // 3 个值，3 种类型
```

| 问题 | 回答 |
| --- | --- |
| 能装不同类型吗 | ✅ 能（这就是它和 `std::array`/`std::vector` 的根本区别） |
| 能装不固定数量吗 | **定义层面是变长的**（`tuple<Ts...>` 是可变参数模板）；但**对某一个具体 tuple，数量和类型在编译期就固定** |
| 有意义的下标 | `0 … N-1`，且**必须是编译期常量**（不能运行时 `t[i]`） |

**关键区分：`std::tuple<T...>` 在 `at_index` 里是「类型」，不是「对象」。**

```cpp
template<size_t I> using at_index = std::tuple_element_t<I, std::tuple<T...>>;
//                                                     ^^^^^^^^^^^^^^^^
//                                         这里出现的 std::tuple<T...> 只作为【类型实参】
```

**`std::tuple_element_t<I, std::tuple<T...>>` 是一个「类型 trait」**——
它**只在编译期**对 **类型** 做计算，返回「第 I 个类型」。**它不创建任何对象。**

**所以「每次用 `at_index` 就构造一次元组」是误解**：

```dml-ignore
at_index<1>  =  float3
     ↑
纯编译期：编译器内部算出"第1个类型是 float3"
     ↓
运行期：没有任何 tuple 对象、没有内存分配、没有构造函数调用
     ↓
开销 = 0（这段代码在生成的机器码里根本不存在）
```

**类比**：`std::tuple_element_t` 之于 `std::tuple`，就像 `int[3]` 的"元素类型"之于数组——
你问"数组里装的是什么类型"，不会为此真的造一个数组。

**（唯一可能付出的是「编译时间」**：`tuple_element_t` 需要 `std::tuple` 类型是完整的，
会触发一次编译期类型实例化。但那是编译期的事，与运行期无关。）

#### 附录 A-补二：`using` 到底是什么？`at_index` 是模板类还是成员？

**`at_index` 三者都不是——它是一个「成员别名模板（member alias template）」。**

| 它是不是… | 答案 |
| --- | --- |
| 一个类/模板类？ | ❌ 不是。它不定义新类型，只是**给已有类型起别名** |
| 一个成员变量？ | ❌ 没有存储、没有对象对应 |
| 一个成员函数？ | ❌ 不能在运行期"调用" |
| **它是什么** | ✅ **一个带模板参数的「类型别名」**，作用域在 `TypeSequence` 里 |

**`using` 的两种用法，别混**：

```cpp
using Seq = TypeSequence<int, float>;              // ① 普通类型别名（无模板参数）
template<size_t I> using at_index = ...;           // ② 别名模板（带模板参数 I）
```

**为什么必须用 `using` 而不能用 `typedef`**：

> **`typedef` 无法带模板参数**（C++ 没有 "typedef template"）。
> **只有 `using` 支持「别名模板」。**

所以想写「一个按下标返回类型的工具」，**唯一办法就是 `template<...> using ...`**——
这就是它看起来不像类型、不像函数、不像类的原因：**它是"类型层面的函数"**。

**作为成员访问时要注意写法**（在依赖上下文中要加 `typename` / `template`）：

```cpp
// 在已知具体类型的上下文里，直接写：
TypeSequence<float, float3>::at_index<1>  x;      // x 是 float3

// 在模板（依赖）上下文里，要这样写：
using T = typename SomeSeq::template at_index<I>; // typename + template 消歧
```

**为什么是 `typename` + `template`**：编译器此时不知道 `SomeSeq` 的具体内容，
得明确告诉它「`at_index` 是个模板」(`template`)、「结果是个类型」(`typename`)——这和 `->`/`.` 的消歧无关，纯粹是语法要求。

**一句话**：

> **`at_index` 是一个「**类型级别的函数**」——输入一个编译期整数 `I`，输出一个类型。
> 它用 `using`（别名模板）实现，因为 `typedef` 没法带模板参数。
> 它既不是类也不是成员变量，是类作用域里的一个"类型别名模板"，**运行期完全不存在**。**

#### 附录 A-补三：`at_index` 在源码里**根本没有使用点**（重要勘误）

**实测（grep 全仓 `source/`）**：

| 搜索 | 结果 |
| --- | --- |
| `at_index<`（任意文件） | **只有定义那一行**（`BLI_parameter_pack_utils.hh:82`），**没有任何调用** |
| `::at_index` / `template at_index` | 只有 `AttributeStorage::at_index`（**同名但无关**的函数） |

**所以：前面的讲解里我拿 `at_index` 当"主线"是**误导**——它是一个"**备而不用的通用工具**"。**

**这个文件里真正被用到的成员，其实只有这些**：

| 成员 | 是否被用 | 用在哪 |
| --- | --- | --- |
| `TypeSequence<T...>`（**作空标签传参**） | ✅ 大量 | `SI1_SO` → `TypeSequence<In1>()`、`CustomMF(..., param_tags)` 等，**只为推导参数包** |
| `ValueSequence<...>::template contains<I>()` | ✅ | [`BLI_virtual_array_exec.hh · L127`](../../../source/blender/blenlib/BLI_virtual_array_exec.hh#L127) |
| `make_value_sequence` / `make_two_value_sequence` | ✅ | 构造 `ValueSequence` 的辅助 |
| **`TypeSequence::at_index`** | ❌ **零调用** | — |
| **`ValueSequence::at_index`** | ❌ 零调用 | — |
| `TypeSequence::size()` | ❌ 未见调用 | — |

**真正被使用的那个「value sequence 用法」长这样**（可对照理解模板套路）：

```cpp
// BLI_virtual_array_exec.hh · L126-130
if constexpr (ParamTag::category == ParamCategory::Input) {
  constexpr bool UseSpan = ValueSequence<size_t, Indices...>::template contains<I>();
  //                                                            ^^^^^^^^^^^^^^^^ 编译期"这个下标在不在列表里"
  const auto &varray_impl = *std::get<I>(loaded_params);
  return VArrayDevirtualizer<T, true, UseSpan>{varray_impl.common_info(), varray_impl.size()};
}
```

**注意 `::template contains<I>()` 的写法**：`ValueSequence` 是依赖类型，得用 `template` 消歧才认得出 `contains` 是模板。

**为什么 `at_index` 存在却没人用**：`BLI_parameter_pack_utils.hh` 是**公共基础库**，
倾向于「把常用的类型级操作都提供出来」，供将来/别处使用；本仓库当前确实没有消费它。
**学习时看它的"设计意图"即可，不必以为它是某条关键路径上的零件。**

#### 附录 B：`TypeSequence` 到底是什么

**它是一个「只在类型层面存在的类型列表」——空结构体，没有任何成员数据。**

| 特性 | 说明 |
| --- | --- |
| 内容 | **空**（`sizeof(TypeSequence<float,int>)` 通常是 1 字节，且不占实际存储） |
| 携带信息 | 只有**类型参数包** `T...` |
| 用途 | **把一串类型当作「一个值」传进函数**，好让模板从参数里**推导出 `T...`** |

**为什么不用 `std::tuple`**：注释明说（L67-68）：

> *"std::tuple can also encode a list of types, but has a much more complex implementation."*

`std::tuple` 要支持真实数据的构造/存储/访问，实现很重；而这里只需要「**在类型系统里挂一串类型**」，
空结构体足够——**零运行期开销**。

**怎么用它把包「送进函数」**：函数参数写作 `TypeSequence<In...>`（末尾不命名，表示只需推导）：

```cpp
template<typename... In>
void f(TypeSequence<In...> /*in_types*/);   // 调用时传 TypeSequence<int,float>() 即可推导出 In... = {int,float}
```

**孪生兄弟 `ValueSequence<T, Elements...>`**（L39）同理，只是装的是**值**而不是类型，
并提供 `contains<Element>()` 等值层面的查询。

#### 附录 C：`SI1_SO` 一路到 `MultiFunction` 的完整展开（L118-133）

`SI1_SO<In1,Out1>(name, fn, preset)` 最终只是转发到这一层：

```cpp
// FN_multi_function_builder.hh · L118
template<typename Out, typename... In, typename ElementFn, typename ExecPreset>
inline auto build_multi_function_with_n_inputs_one_output(const char *name,
                                                          ElementFn &&element_fn,
                                                          const ExecPreset exec_preset,
                                                          TypeSequence<In...> /*in_types*/)
{
  // ① 拼出「参数标签序列」：N 个 Input + 1 个 Output
  constexpr auto param_tags =
      TypeSequence<ParamTag<ParamCategory::Input, In>...,
                   ParamTag<ParamCategory::Output, Out>>();

  // ② 把「返回值风格」的 element_fn 适配成「输出指针风格」的逐元素函数，并包成 call_fn(mask, params)
  auto call_fn = build_multi_function_call_from_element_fn(
      [element_fn = std::forward<ElementFn>(element_fn)](const In &...in, Out &out) {
        new (&out) Out(element_fn(in...));      // ★ out 是裸内存 → placement new
      },
      exec_preset,
      param_tags);

  // ③ 用 call_fn + 签名标签构造出 MultiFunction
  return CustomMF(name, std::move(call_fn), param_tags);
}
```

**逐点解释**：

| 步 | 做什么 | 为什么 |
| --- | --- | --- |
| 模板参数 `typename Out, typename... In, ...` | `Out` 在前、`In...` 是包 | 因为 `Out` 由调用方显式指定（`<Out1>`），`In...` 从 `TypeSequence<In...>` **推导** |
| 末参 `TypeSequence<In...>` **不命名** | **纯粹为了推导 `In...`** | 这就是附录 B 说的「把类型包当参数传」 |
| ① `param_tags` | `N 个 Input 标签 + 1 个 Output 标签` | 这是**函数签名**的编译期描述，后面建 `Signature` 靠它 |
| ② 内层 lambda `(const In&... in, Out& out)` | 参数展开成 `const In1&, const In2&, …` | 对应 `varray_exec` 的调用约定：输入按 `const&`、输出按**指针/引用** |
| `new (&out) Out(element_fn(in...))` | 调用用户函数，结果**原地构造**到 `out` | `out` 指向**未初始化内存**，不能直接赋值，必须 placement new |
| `build_multi_function_call_from_element_fn` | 返回 `[](const IndexMask&, Params){ execute_element_fn_as_multi_function(...); }` | 把逐元素函数包装成「按 mask 批量执行」的多函数调用体 |
| ③ `CustomMF(name, call_fn, param_tags)` | 构造 `MultiFunction`，签名由 `param_tags` 生成 | 见下 |

**`CustomMF` 怎么把 `param_tags` 变成签名**（L82-110）：

```cpp
template<typename CallFn, typename... ParamTags> class CustomMF : public MultiFunction {
  Signature signature_;
  CallFn call_fn_;
 public:
  CustomMF(const char *name, CallFn call_fn, TypeSequence<ParamTags...>) : call_fn_(std::move(call_fn))
  {
    SignatureBuilder builder{name, signature_};
    (   // 折叠表达式：对每个 ParamTag 依类别加进签名
      [&] {
        using ParamTag = ParamTags;
        using T = typename ParamTag::base_type;      // ← 从标签里取回真实类型
        if constexpr (ParamTag::category == ParamCategory::Input)  builder.single_input<T>("");
        else if constexpr (ParamTag::category == ParamCategory::Output) builder.single_output<T>("");
        else builder.single_mutable<T>("");
      }(), ...);
  }
  void call(const IndexMask &mask, Params params, Context) const override { call_fn_(mask, params); }
};
```

**`ParamTag<Category, T>` 就是一个「编译期字典项」**（`BLI_virtual_array_exec.hh:38`）：

```cpp
template<ParamCategory Category, typename T> struct ParamTag {
  static constexpr ParamCategory category = Category;   // 是输入/输出/可改
  using base_type = T;                                  // 真实类型
};
```

**它让「类型 + 类别」成对地塞进一个类型列表**，于是同一个 `TypeSequence` 既能描述参数类型、又能描述方向。

**运行期最终调用链**：

```dml-ignore
MultiFunction::call(mask, params)
  └─ CustomMF::call → call_fn_(mask, params)
       └─ execute_element_fn_as_multi_function(element_fn, preset, mask, params, tags, index_seq)
            └─ varray_exec::execute(...)：遍历 mask 的每个元素 i
                 · params.readonly_single_input(I)  ← 按标签读第 I 个输入
                 · 调 element_fn(in...)             ← 你的转换函数
                 · params.uninitialized_single_output(I) ← 写输出
```

**一句话概括这三层「丑语法」的意义**：

> **它们是一套「纯编译期适配器」**——
> 把「一个普通的 N 进 1 出的 C++ 函数」**零运行期开销**地转换成
> 「一个能按 `IndexMask` 批量调用、带类型化签名、能对大段数据做去虚拟化循环的 `MultiFunction`」。
> `TypeSequence` 负责「在类型系统里搬参数包」，`ParamTag` 负责「给类型标注方向」，`at_index` 负责「按号取类型」。
> **代价是语法难读，收益是运行期没有一次虚调用、没有一次类型擦除。**

#### 建图时怎么用

`conversions_->get_conversion_functions(from, to)` 返回**非空**就说明两类可隐式转换。
如果一条链接两端类型不同，建图器就**插一个「转换函数节点」**把 `From` 变成 `To`。
`get_conversion_functions` 返回 `nullptr` 才意味着「不能直接连」。

### 2.5 `StringRef` / `StringRefNull`：非拥有的字符串视图

`Graph::name_` 是 `StringRefNull`，`add_function(fn)` 等接口也大量用 `StringRef`。
它们是 **Blender 自己的 `std::string_view`**（C++17 之前就得能用的等价物）。

#### 三层结构

```mermaid
%%{init: {"theme":"base","themeVariables":{"fontFamily":"\"Segoe UI\",\"Microsoft YaHei\",sans-serif","fontSize":"14px","lineColor":"#94A3B8","clusterBkg":"#F8FAFC","clusterBorder":"#CBD5E1"},"flowchart":{"htmlLabels":false,"curve":"basis","nodeSpacing":40,"rankSpacing":54,"padding":10,"diagramPadding":12,"useMaxWidth":true},"sequence":{"useMaxWidth":true,"wrap":true,"mirrorActors":false,"messageMargin":30}}}%%
flowchart TB
  BASE["StringRefBase（L49）<br/>data_ : const char*<br/>size_ : int64_t"]:::abstraction
  R["StringRef（L165）<br/>「引用一段 char 数组」<br/>可能不以 \\0 结尾"]:::data
  RN["StringRefNull（L144）<br/>「引用一段 \\0 结尾的 char 数组」<br/>一定有终止符"]:::compute
  BASE --> R
  BASE --> RN
  classDef abstraction fill:#EDE9FE,stroke:#7C3AED,color:#3B0764,stroke-width:2px;
  classDef data fill:#CFFAFE,stroke:#0891B2,color:#164E63,stroke-width:2px;
  classDef compute fill:#FEF3C7,stroke:#D97706,color:#78350F,stroke-width:2px;
```

#### 基类 `StringRefBase`（L49）—— 只有两个成员

| 成员 | 类型 | 含义 |
| --- | --- | --- |
| `data_` | `const char *` | 指向字符串起始。**`StringRef` 里可能是 `nullptr`**（表示空串） |
| `size_` | `int64_t` | 字节数（**不含** `\0`） |

**注释明确：`StringRefBase` 不该在别的文件里用**——它只为省掉两份重复代码而存在。

**`not_found = -1`（L62）**：`string_view::npos` 的**有符号版**，
因为 `find` 返回 `int64_t`，用 `-1` 比 `SIZE_MAX` 更省心。

#### `StringRef`（L157-182）—— 不保证 `\0` 结尾

```cpp
// L165
class StringRef : public StringRefBase {
 public:
  constexpr StringRef();                                     // 空串
  constexpr StringRef(StringRefNull other);                  // 从 StringRefNull 转
  constexpr StringRef(const char *str);                      // 从 C 字符串（算 strlen）
  constexpr StringRef(const char *str, int64_t length);      // 指针 + 长度
  constexpr StringRef(const char *begin, const char *one_after_end);  // 双指针区间
  constexpr StringRef(std::string_view view);                // 从 std::string_view
  constexpr StringRef(Span<char> span);                      // 从 Span
  StringRef(const std::string &str);                         // 从 std::string

  constexpr StringRef drop_prefix(int64_t n) const;          // 去掉前 n 个字符
  constexpr StringRef drop_known_prefix(StringRef prefix) const;  // 去掉已知前缀（不检查）
  constexpr StringRef drop_suffix(int64_t n) const;          // 去掉后 n 个字符
  constexpr StringRef drop_known_suffix(StringRef suffix) const;  // 去掉已知后缀

  constexpr char operator[](int64_t index) const;
};
```

**构造函数矩阵（8 种来源）**：

| 构造方式 | 场景 |
| --- | --- |
| 默认 | 空串（`data_=nullptr, size_=0`） |
| `StringRefNull` | 从"确定 `\0` 结尾"的版本降级 |
| `const char*` | C 字符串（**内部调 `strlen`**，有开销） |
| `const char*, length` | 已知长度（**最快**，无 strlen） |
| `begin, one_after_end` | 双指针区间（iterator 风格） |
| `std::string_view` | 与标准库互操作 |
| `Span<char>` | 与 Blender 的 `Span` 互操作 |
| `std::string` | 从 `std::string`（**隐式转换**，注意它会临时存在） |

**`drop_prefix` vs `drop_known_prefix` 的区别很关键**：

| 方法 | 是否检查 |
| --- | --- |
| `drop_prefix(n)` | 按数量删，**不做内容检查** |
| **`drop_known_prefix(prefix)`** | **调用方保证**"确实以它开头"，**省掉一次比较**（性能优化） |

**注释 "It is valid to pass `nullptr` to the constructor, as it can be used to indicate an empty string."**
——所以 `StringRef{nullptr}` 是合法的空串，不是未定义行为。

#### `StringRefNull`（L139-155）—— 保证 `\0` 结尾

```cpp
// L144
class StringRefNull : public StringRefBase {
 public:
  constexpr StringRefNull();
  constexpr StringRefNull(const char *str, int64_t size);   // 必须保证 str[size]=='\0'
  StringRefNull(std::nullptr_t) = delete;                   // ★ 禁止 nullptr
  constexpr StringRefNull(const char *str);                 // 从 C 字符串（strlen）
  StringRefNull(const std::string &str);

  constexpr char operator[](int64_t index) const;
  constexpr const char *c_str() const;                      // ★ 唯一能拿 c_str() 的
};
```

**和 `StringRef` 的三个关键差异**：

| 差异 | `StringRef` | `StringRefNull` |
| --- | --- | --- |
| `\0` 结尾 | **不保证** | **保证** |
| `nullptr` 构造 | 允许（表示空串） | **`= delete` 禁止** |
| `c_str()` | ❌ 没有 | ✅ **有**（因为可安全当 C 字符串） |

**`StringRefNull(std::nullptr_t) = delete` 的用意**：既然承诺 `\0` 结尾，`nullptr` 就说不通，
**于是显式删掉这个构造，让误用在编译期报错**——这是很地道的「用类型系统表达契约」。

#### 什么时候用哪个

| 需求 | 用 |
| --- | --- |
| 要传给 C API / `printf` / `strlen` | **`StringRefNull`**（有 `c_str()`） |
| 一般只读字符串参数、可能截取子串 | **`StringRef`**（更轻，能表示任意片段） |
| 存到成员里且生命周期你得保证 | 两者皆可，但**别存指向临时 `std::string` 的** |

**`Graph::name_` 用 `StringRefNull` 是因为**：`copy_string(name)` 返回的是 allocator 里
的 `\0` 结尾副本，且 `to_dot()` 等调试输出可能需要 `c_str()`。

## 3. 两个核心结构


先一次性给出头文件里的完整定义（[NOD_geometry_nodes_lazy_function.hh · L591-L621](../../../source/blender/nodes/NOD_geometry_nodes_lazy_function.hh#L591)）：

```cpp
struct ZoneFunctionIndices {
  struct {
    Vector<int> main;
    Vector<int> border_links;
    Vector<int> output_usages;
    Map<ReferenceSetIndex, int> reference_sets;
  } inputs;
  struct {
    Vector<int> main;
    Vector<int> border_link_usages;
    Vector<int> input_usages;
  } outputs;
};

struct ZoneBuildInfo {
  /** The lazy function that contains the zone. */
  const LazyFunction *lazy_function = nullptr;

  /** Information about what the various inputs and outputs of the lazy-function are. */
  ZoneFunctionIndices indices;
};

/**
 * Contains the lazy-function for the "body" of a zone. It contains all the nodes inside of the
 * zone. The "body" function is wrapped by another lazy-function which represents the zone as a
 * hole. The wrapper function might invoke the zone body multiple times (like for repeat zones).
 */
struct ZoneBodyFunction {
  const LazyFunction *function = nullptr;
  ZoneFunctionIndices indices;
};
```

<details> <summary>核对原始源码：NOD_geometry_nodes_lazy_function.hh · L591—L621</summary>

```cpp
struct ZoneFunctionIndices {
  struct {
    Vector<int> main;
    Vector<int> border_links;
    Vector<int> output_usages;
    Map<ReferenceSetIndex, int> reference_sets;
  } inputs;
  struct {
    Vector<int> main;
    Vector<int> border_link_usages;
    Vector<int> input_usages;
  } outputs;
};

struct ZoneBuildInfo {
  /** The lazy function that contains the zone. */
  const LazyFunction *lazy_function = nullptr;

  /** Information about what the various inputs and outputs of the lazy-function are. */
  ZoneFunctionIndices indices;
};

/**
 * Contains the lazy-function for the "body" of a zone. It contains all the nodes inside of the
 * zone. The "body" function is wrapped by another lazy-function which represents the zone as a
 * hole. The wrapper function might invoke the zone body multiple times (like for repeat zones).
 */
struct ZoneBodyFunction {
  const LazyFunction *function = nullptr;
  ZoneFunctionIndices indices;
};
```

</details>

### 3.1 `ZoneFunctionIndices`：七组下标，一张接线表

`ZoneFunctionIndices` 把一个函数（body 或 wrapper 都通用）的全部接口按"语义组"分成 4 组输入 + 3 组输出，每组存的是**该组内第 k 个 socket 在整个接口向量里的全局下标**：

| 组 | 方向 | 存的是什么 | 为什么需要它 |
| --- | --- | --- | --- |
| `inputs.main` | 输入 | zone 主输入（对 Repeat 而言：Iterations + 各 item 的 In socket 值） | 数据通路主体 |
| `inputs.border_links` | 输入 | 越过 zone 边界进入 zone 的链接所携带的值 | 跨 zone 取数（详见 02 篇） |
| `inputs.output_usages` | 输入 | 每个 zone **输出** socket 对应一个 `bool`："调用方还要这个输出吗" | 惰性剪枝：输出没人要，对应链路就可以不算 |
| `inputs.reference_sets` | 输入 | `Map<ReferenceSetIndex, int>`：第 i 个引用集 → 接口下标 | 引用生命周期管理的挂钩（闭包/引用集机制） |
| `outputs.main` | 输出 | zone 主输出（各 item 的 Out socket 值） | 数据通路主体 |
| `outputs.border_link_usages` | 输出 | 每条 border link 一个 `bool`："body 用过这条链接吗" | wrapper 据此合并多次迭代的 usage |
| `outputs.input_usages` | 输出 | 每个 zone **输入** socket 对应一个 `bool`："body 实际用到这个输入了吗" | 反向反馈，供父图做剪枝与循环打断 |

注意 `inputs.output_usages` 与 `outputs.input_usages` 的**交叉对称**：输出的 usage 是输入、输入的 usage 是输出。这不是笔误——"我需不需要你的输出"必须由调用方**喂进来**，"我有没有用到你的输入"必须由函数**报告出去**。usage 在 LazyFunction 图里永远以布尔值的形式沿边流动。

`reference_sets` 用 `Map` 而不是 `Vector`，是因为并非每个引用集都要暴露成接口：只有"接口级"的引用集（例如来自 Group Input 的）才会在 body 图里生成一个图输入 socket，其它局部引用集在 zone 内部消化。Repeat wrapper 构建时 `expose_all_reference_sets = true`，会把 body 里出现的每个引用集都照搬到 wrapper 接口上（[geometry_nodes_lazy_function.cc · L1747-L1755](../../../source/blender/nodes/intern/geometry_nodes_lazy_function.cc#L1747)）。

### 3.2 `ZoneBuildInfo`：wrapper 的"函数 + 接线表"

```cpp
struct ZoneBuildInfo {
  /** The lazy function that contains the zone. */
  const LazyFunction *lazy_function = nullptr;

  /** Information about what the various inputs and outputs of the lazy-function are. */
  ZoneFunctionIndices indices;
};
```

`lazy_function` 指向**wrapper**——即整个 zone 对外的那一个 `LazyFunction`。构建开始时它是 `nullptr`，`build_repeat_zone_function` 的最后一行才把它填上（见 4.3 节）。`indices` 描述的也是 **wrapper** 的接口布局。

在父图构建时，`zone_build_infos_`（按 zone 索引排列的 `Array<ZoneBuildInfo>`）就是所有 zone 的"花名册"：`insert_child_zone_node` 拿着 `child_zone_info.lazy_function` 把 zone 插成父图里的函数节点，再拿 `child_zone_info.indices` 精确对号入座（见 4.6 节）。

### 3.3 `ZoneBodyFunction`：body 的"函数 + 接线表"

```cpp
struct ZoneBodyFunction {
  const LazyFunction *function = nullptr;
  ZoneFunctionIndices indices;
};
```

结构与 `ZoneBuildInfo` 完全同构，只是两点不同：

1. `function` 指向的是 **body** 的 `GraphExecutor`（`build_zone_body_function` 末尾构造，[geometry_nodes_lazy_function.cc · L2381-L2386](../../../source/blender/nodes/intern/geometry_nodes_lazy_function.cc#L2381)）；
2. 它**没有**"包含 zone 的 lazy function"语义，它就是 zone 内部那批节点的编译产物，可以被 wrapper 复用任意多次。

两个结构的 `indices` 类型相同，这正是 wrapper 能"盲接" body 的前提：wrapper 拿着 `body_fn.indices.inputs.main[i]` 去索引 body 节点的输入，拿着自己 `zone_info.indices.inputs.main[i]` 去索引自己的图输入，两边顺序由**同一套构建规则**保证对齐。

### 3.4 接口布局总览：wrapper 的输入/输出分组

`ZoneBuildInfo.indices` 记录的 wrapper 接口布局，由 [initialize_zone_wrapper · L1704-L1756](../../../source/blender/nodes/intern/geometry_nodes_lazy_function.cc#L1704) 统一构建。分组顺序如下图（这是理解第 5 节"小数据走一遍"的钥匙）：

```mermaid
%%{init: {"theme":"base","themeVariables":{"fontFamily":"\"Segoe UI\",\"Microsoft YaHei\",sans-serif","fontSize":"15px","lineColor":"#94A3B8","edgeLabelBackground":"#FFFFFF","clusterBkg":"#F8FAFC","clusterBorder":"#CBD5E1"},"flowchart":{"htmlLabels":false,"curve":"basis","nodeSpacing":52,"rankSpacing":64,"padding":14,"diagramPadding":16,"useMaxWidth":true},"sequence":{"useMaxWidth":true,"wrap":true,"mirrorActors":false,"messageMargin":36}}}%%
flowchart TB
    subgraph W["Repeat Zone wrapper 接口布局（initialize_zone_wrapper）"]
        direction TB
        subgraph IN["inputs_（Vector⟨lf::Input⟩）"]
            direction TB
            A["① inputs.main zone 输入节点的 input sockets SocketValueVariant · Maybe （Repeat 中 Iterations 被改为 Used）"]:::input
            B["② inputs.border_links 每条 border link 一个值 SocketValueVariant · Maybe"]:::data
            C["③ inputs.output_usages 每个 zone 输出 socket 一个 Usage bool · Maybe"]:::compute
            D["④ inputs.reference_sets 每个引用集一个 GeometryNodesReferenceSet · Maybe"]:::abstraction
        end
        subgraph OUT["outputs_（Vector⟨lf::Output⟩）"]
            direction TB
            E["⑤ outputs.main zone 输出节点的 output sockets SocketValueVariant"]:::result
            F["⑥ outputs.input_usages 每个 zone 输入 socket 一个 Usage bool"]:::compute
            G["⑦ outputs.border_link_usages 每条 border link 一个 Usage bool"]:::compute
        end
        A --> E
        C -. "交叉：输出的 usage 是输入" .-> E
        B -.-> G
        A -. "交叉：输入的 usage 是输出" .-> F
    end
    classDef input fill:#DBEAFE,stroke:#2563EB,color:#172554,stroke-width:2px
    classDef data fill:#CFFAFE,stroke:#0891B2,color:#164E63,stroke-width:2px
    classDef abstraction fill:#EDE9FE,stroke:#7C3AED,color:#3B0764,stroke-width:2px
    classDef compute fill:#FEF3C7,stroke:#D97706,color:#78350F,stroke-width:2px
    classDef result fill:#DCFCE7,stroke:#16A34A,color:#14532D,stroke-width:2px
```

记住这个 ①→⑦ 的编号，第 5 节会原样展开成具体下标表。

#### 为什么「输入对输出、输出对输入」？为什么 usage 也反着、还当成普通接口？

**核心心智模型：把 zone 内部看成一个「函数」（一个"洞"）。**

```dml-ignore
body 这个函数：
   参数（GraphInput）  = 进入 zone 的数据
   返回值（GraphOutput）= 离开 zone 的数据
```

于是「node socket 的方向」要**翻译成「函数参数/返回」的方向**，这就是交叉的来源：

| 原接口 | 它在 zone 里的角色 | 在 body 图里变成 | 数据方向 |
| --- | --- | --- | --- |
| `zone.input_node()` 的 **output sockets**（Iterations、各 item 的 Out） | 区域内部的**数据源**（外部经此喂进来） | body 的 **GraphInput** | 外 → 内 |
| `zone.output_node()` 的 **input sockets**（各 value 的 In） | 区域内部的**数据汇**（内部经此吐出去） | body 的 **GraphOutput** | 内 → 外 |

**所以「输入节点的输出」变成「body 的输入」——看起来"输入对输出"，其实只是**换个视角**：
节点里叫 output（它产出数据），到了函数里就是 input（函数接收参数）。**

### usage 为什么是「反向」的

**因为 usage 不是数据，而是「关于数据的元信息」，它沿着数据流「倒着走」：**

```dml-ignore
数据：外 ──(body 输入)──▶ 内 ──(body 输出)──▶ 外
usage：外 ◀──(body 输出)── 内 ◀──(body 输入)── 外
```

具体两块：

| usage | 是谁问谁 | 方向 | 所以是 |
| --- | --- | --- | --- |
| `body.indices.outputs.input_usages` | body 向调用方汇报「**你给我的这个输入，我用到了吗**」 | 内 → 外 | body 的 **GraphOutput**(bool) |
| `body.indices.inputs.output_usages` | 调用方告诉 body「**这个输出，你要不要**」 | 外 → 内 | body 的 **GraphInput**(bool) |

**为什么要这个反向信息**：lazy 求值里「没人要的结果不必算」。
body 需要知道「哪些输出被需要」才能跳过计算；同时也要向外面汇报「我用了哪些输入」，好让上游也跳过不需要的分支。
**这条信息流必须与数据流相反，才能形成"需求向下传、使用向上报"的闭环。**

### usage 为什么被当成「普通接口」（普通 bool socket）而不是特殊通道

**因为 `lf::Graph` 是纯数据流图，没有"旁路/元数据通道"这种东西**——所有东西必须是普通 socket。
而 usage 本质就是个 `bool` 值，于是：

| 做成普通 socket 的好处 | 说明 |
| --- | --- |
| 能被调度器统一处理 | 和普通值一样参与依赖、按需计算 |
| 能被 wrapper 正常接线 | wrapper 自己的 usage 接口 ↔ body 的 usage 接口，`add_link` 即可 |
| 能设默认值 | 不关心时 `set_default_value(false)`，无需真的接线 |
| 能实现懒优化 | 「不需要 → 传 false → body 跳过该输出计算」 |

**这也解释了为什么它们的类型是 `bool`、usage 是 `lf::ValueUsage::Maybe`**：
`Maybe` = "要不要不确定"，配合 `default_value` 使用——调用方可能根本不提供这个 usage 值。

## 4. 构建总流程

整个 zone 构建发生在 `GeometryNodesLazyFunctionBuilder`（`geometry_nodes_lazy_function.cc` 内部的构建器类）中，入口是 `build_zone_functions()`。流程链：

```
compute_zone_build_order  →  build_zone_body_function  →  build_repeat_zone_lazy_function
        （排序）                  （编译 body 图）              （构造 wrapper + 记账）
                                                ↓
insert_child_zone_node（把 wrapper 作为函数节点插进父图，usage/border link 对号接线）
```

下面每步一节。

### 4.0 前奏：`build()` 的五个步骤（L2034-2047）

`build_zone_functions()` 只是 `build()` 里的**一步**。看全貌：

```cpp
// L2034
void build()
{
  btree_.ensure_topology_cache();              // ① 建拓扑缓存
  btree_.ensure_interface_cache();             // ② 建 interface 缓存

  mapping_ = &lf_graph_info_->mapping;         // ③ 拿到"图 ↔ 节点树"映射表
  conversions_ = &bke::get_implicit_type_conversions();  // ④ 拿到隐式类型转换表
  tree_zones_ = btree_.zones();                // ⑤ 拿到 zone 列表

  this->initialize_mapping_arrays();           // ⑥ 预分配映射数组并填 -1
  this->build_zone_functions();                // ⑦ 先建所有 zone（body 图）
  this->build_root_graph();                    // ⑧ 建主图（含 zone wrapper 的插入）
  this->build_geometry_nodes_group_function(); // ⑨ 把整张图包成"一个函数"的接口描述
}
```

**为什么这个顺序**：

| 步 | 为什么必须在此位置 |
| --- | --- |
| ① ② | 后面全都要读 `all_sockets()`/`zones()`/索引，必须先有缓存 |
| ③④⑤ | 只是取指针，但必须在 ⑥⑦⑧⑨ 之前备好 |
| ⑥ | 映射数组要按 socket 数量分配，故在 ① 之后、建图之前 |
| **⑦ 先于 ⑧** | **嵌套 zone 先建**（§4.1）；主图里要把 zone 的 wrapper 当子节点插进去，wrapper 必须已存在 |
| ⑨ 最后 | 它是「把已经建好的 `graph` 包成 `GeometryNodesGroupFunction`」，依赖 ⑧ 完成 |

**`conversions_`（第 ④ 步）是什么**：见 §2.4——**隐式类型转换表**，建图时决定「这个链接要不要插一个转换节点」。

下面每步一节。

### 4.0.1 建图之前：`GeometryNodesLazyFunctionGraphInfo` 与 `CacheMutex`

在 `build_zone_functions()` 被调用之前，外面还包着一层「缓存与生命周期」的壳。
源码就是 [`geometry_nodes_lazy_function.cc · L4265-L4332`](../../../source/blender/nodes/intern/geometry_nodes_lazy_function.cc#L4265)：
`ensure_geometry_nodes_lazy_function_graph_impl`。

**先记住两个类型：**

| 类型 | 位置 | 是什么 |
| --- | --- | --- |
| `GeometryNodesLazyFunctionGraphInfo` | `NOD_geometry_nodes_lazy_function.hh:427` | **一张节点树编译成的「可执行图」+ 它依赖的全部资源**，每个 `bNodeTree` 缓存一份 |
| `CacheMutex` | `BLI_cache_mutex.hh:72` | **「懒计算缓存」的同步器**：保证只算一次 |

#### ① `GeometryNodesLazyFunctionGraphInfo` 是什么

```cpp
// NOD_geometry_nodes_lazy_function.hh · L427
struct GeometryNodesLazyFunctionGraphInfo {
  ResourceScope scope;                    // 图里用到的资源，图不用时统一释放
  std::shared_ptr<const bNodeTree> tree;  // ★ 节点树的"私有副本"
  uint32_t original_tree_session_uid;     // 原始树的 session_uid（回映射用）
  GeometryNodesGroupFunction function;    // 整棵树作为"一个函数"的接口描述
  lf::Graph graph;                        // ★ 真正的 lazy-function 图
  Map<int, const lf::Graph *> debug_zone_body_graphs;   // 调试用：各 zone body 子图
  GeometryNodeLazyFunctionGraphMapping mapping;         // 图 ↔ 节点树的映射表
  int num_inline_nodes_approximate = 0;   // 复杂度启发值
};
```

**一句话**：**它把「一棵节点树」编译成「一张能跑的 lazy-function 图」，并持有运行这张图所需的全部资源。**

**为什么叫 `Info`（信息）而不叫 `Graph`**：因为它不止有 `graph`，还有
**树的副本、映射表、资源作用域、调试子图**——是一个「构建产物包」。

#### ② 为什么必须复制一份 `bNodeTree`

```cpp
// NOD_geometry_nodes_lazy_function.hh · L432-439（注释原文）
/**
 * Owned copy of the tree to evaluate. This allows the original tree to be freed without making
 * the execution graph invalid. This is very common because many changes to a node tree trigger a
 * new depsgraph-copy but not a new evaluation (since the output has not changed).
 *
 * Without an extra copy, one could not output fields/closures to other objects without having
 * those become dangling on trivial tree changes.
 */
std::shared_ptr<const bNodeTree> tree;
```

**翻译 + 解释**：

| 场景 | 没有副本会怎样 |
| --- | --- |
| 原树被释放 | 执行图里的指针全悬空 |
| 树改了一点（但输出没变） | 树被重建、图却还引用旧树的节点 → 悬空 |
| **向其他对象输出 field/closure** | 那些 field 引用树里节点；树一变就悬空 |

**所以图必须「自包含」——复制树，让图不依赖原始树的生命周期。**
这就是 `std::shared_ptr<const bNodeTree>` 的意义（共享所有权 + 只读）。

#### ③ `CacheMutex` 是什么

```cpp
// BLI_cache_mutex.hh · L72
class CacheMutex {
 private:
  Mutex mutex_;
  std::atomic<bool> cache_valid_ = false;
 public:
  void ensure(const FunctionRef<void()> compute_cache);   // 有效则跳过，否则算一次
  void tag_dirty();                                       // 标脏，下次 ensure 重算
  bool is_dirty() const;
  bool is_cached() const;
};
```

**用途（头文件注释原文）**：

> *"A `CacheMutex` is used to **protect a lazily computed cache from being computed more than once**.
> Using `CacheMutex` instead of a "raw mutex" to protect a cache has some benefits:
> - Avoid common pitfalls like **forgetting to use task isolation or a double checked lock**.
> - Cleaner and less redundant code because the same locking patterns don't have to be repeated…"*

**翻译**：**保护「懒计算的缓存」，避免重复计算。**
用专用 `CacheMutex` 而不是裸 `Mutex`，是为了**不让人忘记「任务隔离」和「双重检查锁」这两件事**。

**核心设计：`CacheMutex` 不包含被保护的数据。**

```cpp
// 头文件注释
 * The data protected by #CacheMutex is not part of #CacheMutex. Instead, the #CacheMutex and its
 * protected data should generally be placed next to each other.
```

**所以 `bNodeTreeRuntime` 里是这么放对的**（`BKE_node_runtime.hh:200`）：

```cpp
CacheMutex geometry_nodes_lazy_function_graph_info_mutex;                     // 锁
std::shared_ptr<const nodes::GeometryNodesLazyFunctionGraphInfo>
    geometry_nodes_lazy_function_graph_info;                                  // 被保护的数据
```

**一个 `CacheMutex` 只保护一个缓存**——注释解释了为什么：
「不像自定义 `Mutex` 那样一把锁保护多个缓存（省锁但锁竞争更高）」。

#### ④ `ensure` / `ensure_impl` 的内部实现

```cpp
// BLI_cache_mutex.hh · L85
void ensure(const FunctionRef<void()> compute_cache)
{
  /* Handle fast case when the cache is up-to-date. */
  if (cache_valid_.load(std::memory_order_acquire)) {
    return;                                 // ★ 无锁快路径
  }
  this->ensure_impl(compute_cache);
}

// cache_mutex.cc · L14
void CacheMutex::ensure_impl(const FunctionRef<void()> compute_cache)
{
  if (cache_valid_.load(std::memory_order_acquire)) {
    return;
  }
  std::scoped_lock lock{mutex_};            // ★ 加锁
  /* Double checked lock. */
  if (cache_valid_.load(std::memory_order_relaxed)) {
    return;                                 // ★ 双重检查
  }
  /* Use task isolation because a mutex is locked and the cache computation might use
   * multi-threading. */
  threading::isolate_task(compute_cache);   // ★ 隔离执行

  cache_valid_.store(true, std::memory_order_release);
}
```

**为什么是「两级」**：

| 级 | 开销 | 何时走 |
| --- | --- | --- |
| `ensure()` 的 `if cache_valid_` | 一次原子读（~1ns） | **99% 的情况**（缓存已有效） |
| `ensure_impl()` | 加锁 + 建图（可能几十 ms） | 缓存脏时才走 |

**把「无锁快路径」内联在 `ensure`、把「重活」放进独立函数 `ensure_impl`，
热路径能内联且不膨胀。**

**`memory_order_acquire/release` 的意义**：保证「建图写入的数据」对「读到
`cache_valid_ == true` 的线程」可见（否则可能读到半成品）。

#### ⑤ 为什么必须 `isolate_task`

```cpp
/* Use task isolation because a mutex is locked and the cache computation might use
 * multi-threading. */
threading::isolate_task(compute_cache);
```

**因为：持着 `mutex_` 的时候，建图内部可能又要用多线程。**

**不隔离的死锁**（与 [07-02](../07-调用栈与调试/02-Task与任务隔离.md) 同一个模型）：

```dml-ignore
线程 A 持有树 X 的 CacheMutex，调 build()（内部可能 parallel_invoke）
  ↓
建图要更多线程 → TBB 说"线程不够，A 你自己去抢任务"
  ↓
A 抢到「树 Y 的预处理任务」→ 树 Y 的锁在 B 手里
  ↓
A 等 B → 循环等待 → 死锁
```

`isolate_task` 让 A **不离开**，专心把图建完。

#### ⑥ `ensure_..._impl` 逐段（L4265-4332）

```cpp
static std::shared_ptr<GeometryNodesLazyFunctionGraphInfo>
ensure_geometry_nodes_lazy_function_graph_impl(const bNodeTree &btree)
{
  btree.ensure_topology_cache();        // ① 确保节点/链接索引可用
  btree.ensure_interface_cache();       //    确保 interface 索引可用
```

**接下来是 8 个「早退守卫」——任一不满足就返回 `nullptr`（表示「这棵树不能建图」）：**

| 行 | 检查 | 为什么 |
| --- | --- | --- |
| L4271 | `has_available_link_cycle()` | 有环的树无法线性求值 |
| L4274 | `type != NTREE_GEOMETRY` | 只处理几何节点树 |
| L4279-4282 | `zones() == nullptr` | **zone 结构「不合法」导致发现失败**（有环、节点同时在某 zone 内和其后、zone 父子关系成环、同一节点属于多个 zone、输出节点位于 zone 内等），**不是「没有 zone」** |
| L4283-4288 | 每个 zone 的 `input_node()/output_node()` 存在 | 区域「配对」不完整（如 Repeat 缺配对的 Input/Output 节点） |
| L4289-4293 | `ID_TAG_MISSING` 未置位 | 链接的库文件缺失（如找不到依赖） |
| L4294-4299 | 每个 input interface socket 有 `geometry_nodes_default_value` | 没有默认值就无法补全未连接的输入 |
| L4300-4305 | 每个 output interface socket 同上 | 同上 |

**这是「防御式检查」——节点树可能处于各种不完整状态**（刚被改、依赖缺失、API 不匹配），
而**建图代码假设输入总是完整的**。与其在建图深处崩溃，不如在入口统一过滤。

**然后是真正的构建（L4307-4331）：**

```cpp
  /* Make a copy of the node tree so that the execution graph can be independent of the original
   * tree. */
  std::shared_ptr<bNodeTree> btree_copy{
      bke::node_tree_copy_tree_ex(btree, nullptr, false),
      [](bNodeTree *btree) { BKE_id_free(nullptr, &btree->id); }};
      // ② 深拷贝树（自定义 deleter：用 BKE_id_free 释放）

  auto lf_graph_info = std::make_shared<GeometryNodesLazyFunctionGraphInfo>(
      BKE_id_name(btree_copy->id));       // ③ 建 GraphInfo（debug_name = 树名）
  lf_graph_info->tree = btree_copy;       // ④ 把副本存进 GraphInfo

  if (const bNodeTree *original_tree = DEG_get_original(&btree)) {
    lf_graph_info->original_tree_session_uid = original_tree->id.session_uid;
  } else {
    lf_graph_info->original_tree_session_uid = btree.id.session_uid;
  }                                       // ⑤ 记录原始树 UID（回映射用）

  btree_copy->ensure_topology_cache();
  BLI_assert(btree.all_sockets().size() == btree_copy->all_sockets().size());

  btree_copy->runtime->self_geometry_nodes_lazy_function_graph_info = lf_graph_info.get();
  // ⑥ ★ 反向指针：副本 → GraphInfo（"我是由它拥有的"，见下）

  GeometryNodesLazyFunctionBuilder builder{lf_graph_info};
  builder.build();                        // ⑦ ★ 这里才真正建图（→ build_zone_functions）
  return lf_graph_info;
}
```

#### ⑦ `self_geometry_nodes_lazy_function_graph_info` 这个反向指针干什么

```cpp
// BKE_node_runtime.hh · L204-208
/**
 * Back-pointer if this is a node tree owned by #geometry_nodes_lazy_function_graph_info.
 */
const nodes::GeometryNodesLazyFunctionGraphInfo *self_geometry_nodes_lazy_function_graph_info =
    nullptr;
```

**它是「副本树」指向「拥有它的 GraphInfo」的反向指针。**

**为什么需要**：建图过程中，某些节点（如 Simulation/Repeat 的 wrapper）需要回问
**「我这张图的信息在哪」**——比如往 `debug_zone_body_graphs` 注册子图、或读取 `mapping`。
这个反向指针让「树 → 图信息」一跳可达，不必层层传参。

**注意它是裸指针（非拥有）**：`GraphInfo` 通过 `shared_ptr` 拥有 `tree`，
而 `tree` 只**指向** `GraphInfo`（不拥有），避免循环引用。

#### ⑧ 完整调用关系图

```mermaid
%%{init: {"theme":"base","themeVariables":{"fontFamily":"\"Segoe UI\",\"Microsoft YaHei\",sans-serif","fontSize":"15px","lineColor":"#94A3B8","edgeLabelBackground":"#FFFFFF","clusterBkg":"#F8FAFC","clusterBorder":"#CBD5E1"},"flowchart":{"htmlLabels":false,"curve":"basis","nodeSpacing":48,"rankSpacing":58,"padding":12,"diagramPadding":14,"useMaxWidth":true},"sequence":{"useMaxWidth":true,"wrap":true,"mirrorActors":false,"messageMargin":36}}}%%
flowchart TB
  A["bNodeTree（原始，会变）"]:::input
  B["ensure_geometry_nodes_lazy_function_graph<br/>· CacheMutex::ensure"]:::abstraction
  C{"缓存有效？"}:::compute
  D["直接返回 cache"]:::result
  E["加锁 + 双重检查"]:::compute
  F["isolate_task"]:::error
  G["ensure_..._impl"]:::compute
  G1["8 个早退守卫"]:::data
  G2["深拷贝 btree → btree_copy"]:::data
  G3["make_shared⟨GraphInfo⟩"]:::data
  G4["树的副本 → 反向指针 → GraphInfo"]:::data
  G5["builder.build()"]:::compute
  H["GeometryNodesLazyFunctionGraphInfo<br/>graph / tree / mapping"]:::result
  A --> B --> C
  C -->|是| D
  C -->|否| E --> F --> G --> G1 --> G2 --> G3 --> G4 --> G5 --> H
  classDef input fill:#DBEAFE,stroke:#2563EB,color:#172554,stroke-width:2px;
  classDef data fill:#CFFAFE,stroke:#0891B2,color:#164E63,stroke-width:2px;
  classDef abstraction fill:#EDE9FE,stroke:#7C3AED,color:#3B0764,stroke-width:2px;
  classDef compute fill:#FEF3C7,stroke:#D97706,color:#78350F,stroke-width:2px;
  classDef result fill:#DCFCE7,stroke:#16A34A,color:#14532D,stroke-width:2px;
  classDef error fill:#FEE2E2,stroke:#DC2626,color:#7F1D1D,stroke-width:2px;
```

#### ⑨ 一句话总结

> **`CacheMutex` = 「懒缓存 + 双检锁 + 任务隔离」三合一的同步器；
> `GeometryNodesLazyFunctionGraphInfo` = 「一棵节点树编译成的可执行图 + 它自包含所需的全部资源」。
> `ensure_..._impl` 负责「查缓存 → 深拷贝树 → 建 Info → 调 builder」这一圈外壳。**

#### ⑩ 六个常见疑问

**问 1：建图不是一瞬间吗？为什么要完整复制一遍 `bNodeTree`？**

**建图不是一瞬间，它是 O(节点数) 的编译，而且只做一次。** 一次 `build()` 里要做：

```dml-ignore
· 给每个节点建 lazy-function 节点、连边
· 给每个 zone 编译一张 body 子图（build_zone_body_function）
· 构造 wrapper、插回父图
· 生成 graph ↔ bNodeTree 的 mapping 表
· 分配大量小对象（LinearAllocator）
```

**量级**：几百个节点的树，`build()` 常是**几毫秒到几十毫秒**——
这就是为什么它被 `CacheMutex` 缓存、被包成 `NTREE_GEOMETRY_PREPROCESS` 节点丢进线程池。

**而「复制树」相对很便宜**（一次深拷贝，O(节点数) 的内存拷贝，无编译），
**关键收益是「生命周期独立」**：

| 收益 | 说明 |
| --- | --- |
| 原树随时可释放 | 图不悬空（求值常发生在原树被 COW 替换之后） |
| 树改一点不必重建图 | 「很多改动只触发新的 depsgraph-copy，不触发新求值」 |
| **输出 field/closure 才安全** | field 引用的是「副本」里的节点，原树变也不影响 |

**所以复制不是浪费——它是「图自包含」的必要前提，而代价远小于 build。**

**问 2：`geometry_nodes_default_value` 为什么会缺失？为什么缺失就退出？**

它定义在 [`BKE_node.hh · L216`](../../../source/blender/blenkernel/BKE_node.hh#L216)：

```cpp
/* Default value for this socket type. */
const SocketValueVariant *geometry_nodes_default_value = nullptr;
```

**它是「socket 类型」级别的字段，由 `register_node_socket_type` 系列填入**
（`node_socket.cc` 里几十处 `socktype->geometry_nodes_default_value = &default_value;`）。

**什么时候会是 `nullptr`**：

| 情况 | 说明 |
| --- | --- |
| **socket 类型根本没注册默认值** | 老代码/第三方注册的类型可能没设这个字段 |
| **socket 类型未注册**（`typeinfo == nullptr`） | 例如打开一个引用了某个插件自定义 socket 类型的 `.blend`，但插件没装 |
| **特殊/不支持 GN 的 socket** | 某些只给着色器/合成器用的类型 |

**为什么缺失就退出**：几何节点求值需要「未连接的输入用默认值」，而**没默认值就无值可填**。
如果硬着头皮建图，会在求值深处访问空指针。**所以在入口就判 `nullptr` 直接放弃建图**——
`ensure` 返回 `nullptr`，上层会当作「这张树暂时不可求值」，**不崩溃，下帧树修好后再试**。

**问 3：树里「没有区域节点」会提前退出吗？**

**不会。** 这是最容易误读的一点。区分两件事：

| 代码 | 含义 | 空 zone 的树 |
| --- | --- | --- |
| L4279-4282 `zones() == nullptr` | **zone 结构非法**（有环、节点跨区、配对错乱…） | **不触发**（正常树返回非空的 zones 对象，只是 `zones.zones` 为空） |
| L4283-4288 遍历 `tree_zones->zones` 检查配对 | 每个**存在的** zone 必须有 input/output 节点 | **循环体不执行**，直接跳过 |

**所以「没有 zone 的普通几何节点树」会顺利通过所有守卫，正常建图**——
只是 `build_zone_functions()` 里没有 zone 可遍历（见 §4.2）。

**真正会退出的是「zone 存在但配对不全」**（如只有 Repeat Input 没有 Repeat Output），
或「zone 结构成环」——这些是**损坏的树**，不是「没有区域的树」。

**为什么空 zone 也返回非空对象？看 `discover_tree_zones` 的写法**：

```cpp
// node_tree_zones.cc · L236
std::unique_ptr<bNodeTreeZones> tree_zones = std::make_unique<bNodeTreeZones>();  // 无条件先建对象
tree_zones->tree = &tree;

// L241
tree_zones->zones_ptrs = find_zone_nodes(tree, *tree_zones, zone_by_inout_node);
for (const auto &zone : tree_zones->zones_ptrs) {
  tree_zones->zones.append(zone.get());      // 没有 zone 节点 → 这个 vector 就是空的
}
...
// L377（函数结尾，只有出错时才提前 return {}）
return tree_zones;
```

**关键点**：`nullptr`（`return {}`）**只保留给「结构非法」**，不表示「没有 zone」。
这样调用方才能区分两种完全不同的情况：

| `zones()` 返回 | 含义 | 该怎么做 |
| --- | --- | --- |
| `nullptr` | **树坏了**（有环/跨区/配对错乱） | 放弃建图（`ensure` 返回 `nullptr`） |
| 非空对象，`zones` 为空 | **树正常，只是没有区域** | 正常建图（只是跳过 zone 部分） |

**如果「没有 zone」也返回 `nullptr`，就把「坏树」和「普通树」混为一谈了**——
那样所有不含 Repeat/Simulation 的几何节点树都没法求值。所以必须区分。

**问 4：`DEG_get_original(&btree)` 是什么？**

```cpp
// DEG_depsgraph_query.hh · L128
template<typename T> T *DEG_get_original(T *id)
{
  static_assert(dna::is_ID_v<T>);
  return reinterpret_cast<T *>(DEG_get_original_id(reinterpret_cast<ID *>(id)));
}

// depsgraph_query.cc · L40
static const ID *get_original_id(const ID *id)
{
  if (id == nullptr) return nullptr;
  if (id->orig_id == nullptr) return id;              // ★ 本来就是原始 ID，直接返回自己
  BLI_assert((id->tag & ID_TAG_COPIED_ON_EVAL) != 0);
  return id_cast<ID *>(id->orig_id);                  // ★ 沿 orig_id 回到原始
}
```

**作用：给一个「求值副本（evaluated/COW copy）」，返回它在 `Main` 里的原始 ID。**

```dml-ignore
Main 里的原始树  ←ob->orig_id──  求值副本（COW，depsgraph 里跑的）
     ↑                                    │
     └────── DEG_get_original(副本) ──────┘
```

**为什么这里要用**：`ensure_..._impl` 收到的 `btree` 可能是求值副本。
记录 `original_tree_session_uid` 是为了**把求值结果映射回原始树**（UI、undo、序列化都要用原始 ID）。
`session_uid` 是「同一实体的不同副本共用的身份证」，所以从原始 ID 取它最可靠。

**`orig_id == nullptr` 两种情况**：传进来的是原始 ID（返回自己），或在 depsgraph 之外（没有副本概念）。

**问 5：`has_available_link_cycle()` 的值是什么时候被赋的？**

它**不是每次调用时现算**，而是 **`ensure_topology_cache()` 建立拓扑缓存时一次性算好、存进 `runtime`**：

```cpp
// BKE_node_runtime.hh · L268（字段，默认 false）
bool has_available_link_cycle = false;

// BKE_node_runtime.hh · L575（读取器）
inline bool bNodeTree::has_available_link_cycle() const
{
  BLI_assert(bke::node_tree_runtime::topology_cache_is_available(*this));  // ← 必须先建缓存
  return this->runtime->has_available_link_cycle;
}
```

**赋值点**在 [`node_runtime.cc · L544`](../../../source/blender/blenkernel/intern/node_runtime.cc#L544) 的
`ensure_topology_cache` 里：

```cpp
tree_runtime.topology_cache_mutex.ensure([&]() {   // ← 懒惰 + 只算一次
  ...
  update_toposort(ntree, ToposortDirection::LeftToRight,
                  tree_runtime.toposort_left_to_right,
                  tree_runtime.has_available_link_cycle);   // ★ 作为"出参"被写
  ...
});
```

**`update_toposort`（L430）把它当输出参数 `bool &r_cycle_detected`**：

```cpp
r_sorted_nodes.clear();
r_cycle_detected = false;              // ← 先置 false
... 拓扑排序 ...
if (r_sorted_nodes.size() < tree_runtime.nodes_by_id.size()) {
  r_cycle_detected = true;             // ★ 排不完 = 有环
  ...（对剩余节点也强行排一遍，保证每个节点都被访问）
}
```

**判定逻辑**：拓扑排序若能排完所有节点 → 无环；**排不完（`sorted.size() < 节点总数`）→ 有环**。

**三个关键点**：

| 点 | 说明 |
| --- | --- |
| **懒惰 + 缓存** | 由 `topology_cache_mutex`（也是 `CacheMutex`）保护，只在首次 `ensure_topology_cache()` 时算 |
| **失效时机** | 树拓扑一变（加删节点/连线），拓扑缓存被 `tag_dirty`，下次访问重算 |
| **为什么能提前查** | 建图前先 `btree.ensure_topology_cache()`（L4268），所以这里读到的值一定是最新的 |

**`BLI_assert(topology_cache_is_available(*this))` 就是在强制这个契约**：
**先建缓存、再读标志**，否则断言失败。

**问 6：`ensure_topology_cache()` 第一次调用是什么时候？**

**它没有固定的「第一次」——它是懒惰的（`CacheMutex` 保护），谁先需要拓扑信息，谁就先触发它。**
入口就一个：

```cpp
// node_runtime.cc · L621
void bNodeTree::ensure_topology_cache() const   // 公开 API，纯转发
{
  bke::node_tree_runtime::ensure_topology_cache(*this);
}
```

**常见的最早触发者（按一次启动的时间顺序）：**

| 时机 | 调用链 | 说明 |
| --- | --- | --- |
| **① 文件读取/versioning** | `do_versions()` 里调整节点树 → `ntreeUpdateTree` → `ensure_topology_cache` | 打开老 `.blend` 要做版本迁移，常需拓扑 |
| **② 节点树更新** | `ntreeUpdateTree`（node_tree_update.cc:752/767/870/984 等） | 加删节点/连线后、`BKE_main_ensure_invariants` 时 |
| **③ 几何节点求值（本例）** | `preprocess_...` → `ensure_..._impl` **L4268** `btree.ensure_topology_cache()` | 建 lazy 图之前必先建拓扑 |
| **④ 任何 `zones()` 调用** | `get_tree_zones` **第一步**就 `tree.ensure_topology_cache()`（node_tree_zones.cc:381） | 连 zone 发现都依赖拓扑 |

**注意 ③ 之前往往已经有 ①②**——所以到 `ensure_..._impl` 时通常**缓存已有效，L4268 是空操作**（只做一次原子读）。

**想确认「这一次启动里到底是谁先触发的」，最直接的办法**：

```dml-ignore
在 node_runtime.cc:544（ensure_topology_cache 的函数体）下一个断点
  → 第一次命中时看调用栈
  → 那一段栈就是「第一次调用」的真实来源
```

**为什么设计成懒惰**：一棵树可能从不被求值（如未使用的 node group），
**没必要在加载时给每棵树都算拓扑**——用到才算，省时间也省内存。
**而 `CacheMutex` 保证「用到时」只算一次。**

**问 7：`lf::Graph graph` 这个成员，是不是到 L4313 才被实例化？**

**对，就在 L4313。** 而且这里有两级构造：

```cpp
// L4313-4314
auto lf_graph_info = std::make_shared<GeometryNodesLazyFunctionGraphInfo>(
    BKE_id_name(btree_copy->id));       // ← ① make_shared → 调 GraphInfo 构造函数
```

```cpp
// L4260-4263（GraphInfo 的构造函数）
GeometryNodesLazyFunctionGraphInfo::GeometryNodesLazyFunctionGraphInfo(const char *debug_name)
    : graph(debug_name)                 // ← ② 成员初始化列表：构造 lf::Graph
{}
```

**所以链条是**：

```dml-ignore
make_shared<GraphInfo>(name)
  └─ GraphInfo 构造函数
       └─ 成员 graph(debug_name)  ← 调用 Graph::Graph(name)（lazy_function_graph.cc:17）
            ├─ allocator_.copy_string(name)
            ├─ construct<InterfaceNode>() × 2
            └─ nodes_ = [input_node, output_node]   ← 此时图里只有 2 个接口节点
```

**此刻图是「空图」——只有输入/输出两个接口节点，没有任何实际运算。**
**真正的节点是后面 `builder.build()`（L4330）里才往里加的**（`build_root_graph` 里
`lf::Graph &lf_graph = lf_graph_info_->graph;` 再 `add_function(...)`）。

**一个顺序细节**：`make_shared` 先构造对象（含 `graph` 成员），**再把 `shared_ptr` 返回**；
所以 L4315 `lf_graph_info->tree = btree_copy;` 能安全赋值（对象已完整构造）。

**问 8：L4324 的 `btree_copy->ensure_topology_cache()` 为什么又调一次？**

**因为 L4268 那次是对「原始 `btree`」，L4324 这次是对「新建的副本 `btree_copy`」——两张不同的树。**

```cpp
// L4268（早先）
btree.ensure_topology_cache();          // 为「原始树」建拓扑

// L4309-4311
std::shared_ptr<bNodeTree> btree_copy{  // ★ 深拷贝出一个新的树对象
    bke::node_tree_copy_tree_ex(btree, nullptr, false), ...};

// L4324（这里）
btree_copy->ensure_topology_cache();    // 为「副本」重新建拓扑
```

**关键：`runtime`（含各种缓存）不会随 DNA 深拷贝**。

| 拷贝了什么 | 没拷贝什么 |
| --- | --- |
| 节点、socket、连线（DNA 数据） | `runtime->topology_cache_*`、`has_available_link_cycle`、各索引向量 |

**新树的 `runtime` 是全新初始化的 → 拓扑缓存是「脏的」→ 必须重新 `ensure`。**
否则后面 `btree_copy->all_sockets()`、`zones()`、`add_function` 等都会读到空索引。

**紧跟着的断言也印证了这个用意**：

```cpp
// L4325
BLI_assert(btree.all_sockets().size() == btree_copy->all_sockets().size());
```

**它对比「原始树」和「副本」的 socket 数是否一致——前提就是两边拓扑都已建好。**

**一句话**：**L4268 是给「要读的原始树」建，L4324 是给「要拿去建图的副本」建；两张树，两次都要建。**

### 4.1 `compute_zone_build_order`：嵌套 zone 先建

[geometry_nodes_lazy_function.cc · L2096-L2105](../../../source/blender/nodes/intern/geometry_nodes_lazy_function.cc#L2096)：

```cpp
  Array<int> compute_zone_build_order()
  {
    /* Build nested zones first. */
    Array<int> zone_build_order(tree_zones_->zones.size());
    array_utils::fill_index_range<int>(zone_build_order);
    std::ranges::sort(zone_build_order, [&](const int zone_a, const int zone_b) {
      return tree_zones_->zones[zone_a]->depth > tree_zones_->zones[zone_b]->depth;
    });
    return zone_build_order;
  }
```

[讲解]：

- [L2099] 先开一个与 zone 总数等长的下标数组；
- [L2100] `fill_index_range` 把它填成 `0,1,2,…`，即初始顺序 = zone 在 `tree_zones_->zones` 里的天然顺序；
- [L2101-L2103] 关键一步：按 `depth` **降序**排序。`depth` 的语义定义在 [BKE_node_tree_zones.hh · L28-L29](../../../source/blender/blenkernel/BKE_node_tree_zones.hh#L28)："Zero for top level zones, one for a nested zone, and so on"——所以降序就是**最深的（嵌套最里的）zone 排最前**；
- 注释 `/* Build nested zones first. */` 点明动机：外层 zone 构建时，需要把内层 zone 已经编译好的 wrapper 当作子图节点插进来（见 4.6 节的 `insert_child_zone_node`，它直接解引用 `zone_build_infos_[child_zone_i].lazy_function`）。顺序反了就是空指针。

<details> <summary>核对原始源码：geometry_nodes_lazy_function.cc · L2096—L2105</summary>

```cpp
  Array<int> compute_zone_build_order()
  {
    /* Build nested zones first. */
    Array<int> zone_build_order(tree_zones_->zones.size());
    array_utils::fill_index_range<int>(zone_build_order);
    std::ranges::sort(zone_build_order, [&](const int zone_a, const int zone_b) {
      return tree_zones_->zones[zone_a]->depth > tree_zones_->zones[zone_b]->depth;
    });
    return zone_build_order;
  }
```

</details>

用一张图看三种典型树形下，构建顺序如何展开：

```mermaid
%%{init: {"theme":"base","themeVariables":{"fontFamily":"\"Segoe UI\",\"Microsoft YaHei\",sans-serif","fontSize":"15px","lineColor":"#94A3B8","edgeLabelBackground":"#FFFFFF","clusterBkg":"#F8FAFC","clusterBorder":"#CBD5E1"},"flowchart":{"htmlLabels":false,"curve":"basis","nodeSpacing":52,"rankSpacing":64,"padding":14,"diagramPadding":16,"useMaxWidth":true},"sequence":{"useMaxWidth":true,"wrap":true,"mirrorActors":false,"messageMargin":36}}}%%
flowchart TB
    subgraph TREE1["情形 A：无嵌套"]
        ZA0["Repeat zone（depth 0）"]
    end
    subgraph TREE2["情形 B：Repeat 套 Repeat"]
        ZB0["外层 Repeat（depth 0）"]
        ZB1["内层 Repeat（depth 1）"]
        ZB0 --- ZB1
    end
    subgraph TREE3["情形 C：Simulation 套 Repeat，再套 Closure"]
        ZC0["Simulation zone（depth 0）"]
        ZC1["Repeat zone（depth 1）"]
        ZC2["Closure zone（depth 2）"]
        ZC0 --- ZC1 --- ZC2
    end
    ORDER["构建顺序（depth 降序）"]:::result
    OA["A：Repeat(0)"]:::result
    OB["B：内层 Repeat(1) → 外层 Repeat(0)"]:::result
    OC["C：Closure(2) → Repeat(1) → Simulation(0)"]:::result
    ORDER --> OA
    ORDER --> OB
    ORDER --> OC
    classDef result fill:#DCFCE7,stroke:#16A34A,color:#14532D,stroke-width:2px
```

### 4.2 `build_zone_functions`：按 zone 输出节点类型分发

排好序后逐个构建，[geometry_nodes_lazy_function.cc · L2065-L2094](../../../source/blender/nodes/intern/geometry_nodes_lazy_function.cc#L2065)：

```cpp
  void build_zone_functions()
  {
    zone_build_infos_ = scope_.construct<Array<ZoneBuildInfo>>(tree_zones_->zones.size());

    const Array<int> zone_build_order = this->compute_zone_build_order();

    for (const int zone_i : zone_build_order) {
      const bNodeTreeZone &zone = *tree_zones_->zones[zone_i];
      switch (zone.output_node()->type_legacy) {
        case GEO_NODE_SIMULATION_OUTPUT: {
          this->build_simulation_zone_function(zone);
          break;
        }
        case GEO_NODE_REPEAT_OUTPUT: {
          this->build_repeat_zone_function(zone);
          break;
        }
        case GEO_NODE_FOREACH_GEOMETRY_ELEMENT_OUTPUT:
          this->build_foreach_geometry_element_zone_function(zone);
          break;
        case NODE_CLOSURE_OUTPUT:
          this->build_closure_zone_function(zone);
          break;
        default: {
          BLI_assert_unreachable();
          break;
        }
      }
    }
  }
```

[讲解]：

- [L2067] 先把 `zone_build_infos_` 这个 `Array<ZoneBuildInfo>` 整体分配出来，长度等于 zone 总数——注意此时每个元素的 `lazy_function` 都是 `nullptr`，靠后续循环逐个填充；
- [L2069] 拿到 4.1 节的构建顺序；
- [L2073] 分发依据是 **zone 的输出节点类型**（Simulation/Repeat/Foreach/Closure 四种），每种类型有独立的 build 函数；
- [L2078-L2081] 本文主角：`GEO_NODE_REPEAT_OUTPUT` → `build_repeat_zone_function`；
- [L2088-L2089] `default` 分支 `BLI_assert_unreachable()`：`bNodeTreeZones` 的分析阶段保证不会有别的 zone 输出类型漏进来。

#### 为什么 `zone_build_infos_` 用 `scope_.construct<Array<...>>` 分配

```cpp
// L1990（成员）  MutableSpan<ZoneBuildInfo> zone_build_infos_;   ← 只是"视图"，不拥有
// L2067（分配）  zone_build_infos_ = scope_.construct<Array<ZoneBuildInfo>>(tree_zones_->zones.size());
```

**`scope_` 是一个 `ResourceScope`（[BLI_resource_scope.hh · L37](../../../source/blender/blenlib/BLI_resource_scope.hh#L37)）**，
它的职责是：**接管任意资源的生命周期，在 scope 析构时按「逆序」统一析构/释放**。

```cpp
// 语义（非真实实现）
template<typename T, typename... Args> T &construct(Args &&...args);
// 在 scope 管理的 allocator 里构造 T，登记它的析构函数，返回 T&
```

**所以这一行做三件事**：

| 事 | 说明 |
| --- | --- |
| ① 构造 `Array<ZoneBuildInfo>` | 长度 = zone 总数（**大小已知、固定**） |
| ② 交给 `scope_` 拥有 | 生命周期 = `GeometryNodesLazyFunctionGraphInfo`（图信息活着，数组就活着） |
| ③ 把 `Array&` 赋给 `MutableSpan` | `Array` 可隐式转 `MutableSpan`；**成员只是个视图，不负责释放** |

**为什么用 `Array` 而不是 `Vector`**：长度一开始就确定（zone 数），**不需要增长**，只要连续内存 + 下标访问。
**为什么用 `scope` 而不是成员直接持有 `Array`**：建图过程会往 scope 里塞很多对象（各 zone 的 `lf::Graph`、wrapper、body、side-effect provider…），
**统一交给 scope、统一逆序析构**，比逐个写成员/`unique_ptr` 省事，也不会漏。

**为什么按 `zone.index` 下标访问**（`zone_build_infos_[zone.index]`）：

```dml-ignore
zone_build_infos_ 的长度 = zones.size()
zone_build_infos_[i] 对应 tree_zones_->zones[i]
而 bNodeTreeZone::index 的文档定义就是「这个 zone 在 zones 数组里的下标」
⇒ 必须「同序同长」，否则下标错位
```

#### 附：IDE 里那个 `size:` 提示是怎么来的

在 IDE（clangd / VS / Rider）里看这行，会显示成：

```cpp
scope_.construct<Array<ZoneBuildInfo>>(size: tree_zones_->zones.size());
//                                     ^^^^^ 这是"参数名提示"(inlay hint)，不是源码
```

**这是编辑器做的「参数名提示」（parameter-name inlay hint），源码里没有 `size:`。**

**它是怎么"解析"出来的？靠「模板转发 + 重载决议」三步**：

```dml-ignore
① 查 construct 的声明（BLI_resource_scope.hh:118）
   template<typename T, typename... Args> T &construct(Args &&...args);
   显式模板实参 <Array<ZoneBuildInfo>> ⇒ T = Array<ZoneBuildInfo>
                                          Args... = 由调用实参推导 = {int64_t}

② 看实现（同文件 L219）——纯完美转发：
   destruct_ptr<T> value_ptr = allocator_.construct<T>(std::forward<Args>(args)...);
   ⇒ 实参被【原样转发】给 T 的构造函数（内部是 placement new：T(args...)）

③ 于是要在 Array<ZoneBuildInfo> 的构造函数集合里做重载决议
   · tree_zones_->zones.size() 的类型是 int64_t（Span::size()/Vector::size() 返回 int64_t）
   · 命中：explicit Array(int64_t size, Allocator allocator = {})   ← BLI_array.hh:123
   · 这个形参的名字就叫 size ⇒ 编辑器显示 "size:"
```

**为什么匹配的是"带 size 的那个"构造函数**：`Array` 有多个构造函数——

| 构造 | 形参 | 能否接受一个 `int64_t` 实参 |
| --- | --- | --- |
| `Array(Allocator = {})` | 无尺寸 | ❌ 参数类型不匹配 |
| `Array(Span<U>, Allocator = {})` | Span | ❌ |
| `Array(initializer_list, Allocator = {})` | initializer_list | ❌（花括号初始化才用） |
| **`explicit Array(int64_t size, Allocator allocator = {})`** | **`size`** | ✅ **命中这个** |
| `Array(int64_t size, const T &value, Allocator = {})` | size + value | ❌ 少一个实参 |
| `Array(int64_t size, NoInitialization, Allocator = {})` | size + NoInit | ❌ 少一个实参 |

**两个细节**：

| 细节 | 说明 |
| --- | --- |
| **`explicit` 为什么也能用** | `construct` 内部是**直接初始化** `T(args...)`（placement new），`explicit` 只限制**拷贝初始化**（`T x = ...`），不限制直接初始化 |
| **`Allocator allocator = {}` 为什么可以不传** | 有**默认实参**，所以只给 `size` 一个实参就够 |

**一句话**：**编辑器不是"猜"的——它把 `construct<T>(...)` 的实参沿着完美转发一路追到 `Array` 的构造函数，
做完重载决议后，拿选中构造函数的形参名 `size` 作为 inlay hint 显示。**

#### 为什么不直接把 `zones` 数组排成构建顺序（而要额外造一个 order 数组）

**因为 `zones` 的顺序是「身份/存储顺序」，属于全节点系统共享的契约；构建顺序只是本构建器的「局部策略」。**

具体证据：

| 事实 | 后果 |
| --- | --- |
| `bNodeTreeZone::index` 文档写明 = 「zone 在 `zones` 数组中的下标」 | **`zones[i].index == i`** 是硬约定 |
| 大量代码按 `zone.index` 索引数组 | 如本节 `zone_build_infos_[zone.index]`；`bNodeTreeZones` 内部的 `depend_on_input_flag_array(nodes_num, zones_num, …)`、`zone_by_node_id`（节点→zone 下标）等 |
| `zones` 被多个子系统消费 | 选择、inference、socket usage 等都依赖这个顺序与编号 |
| `compute_zone_build_order` 每次建图都会调 | **不能副作用地打乱树里缓存的 `zones`** |

**所以设计上刻意分成两层**：

```dml-ignore
tree_zones_->zones       ← 「存储顺序」：身份，谁都不能动（zone.index == i）
zone_build_order         ← 「处理顺序」：策略，只影响"先建哪个"，是局部临时数组
```

**好处**：
- 存储顺序稳定 → 所有按 `zone.index` 索引的地方不会错位；
- 处理顺序自由 → 想「嵌套先建」就排个序，**只是排一个 int 下标数组**（`Array<int>`），零副作用；
- 等深度的 zone 之间顺序无所谓（互相独立），所以 `std::ranges::sort` 不稳定也无害。

> **一句话**：**「数组里怎么存」是共享契约，「按什么顺序处理」是局部策略——两者不该混为一谈。**

<details> <summary>核对原始源码：geometry_nodes_lazy_function.cc · L2065—L2094</summary>

```cpp
  void build_zone_functions()
  {
    zone_build_infos_ = scope_.construct<Array<ZoneBuildInfo>>(tree_zones_->zones.size());

    const Array<int> zone_build_order = this->compute_zone_build_order();

    for (const int zone_i : zone_build_order) {
      const bNodeTreeZone &zone = *tree_zones_->zones[zone_i];
      switch (zone.output_node()->type_legacy) {
        case GEO_NODE_SIMULATION_OUTPUT: {
          this->build_simulation_zone_function(zone);
          break;
        }
        case GEO_NODE_REPEAT_OUTPUT: {
          this->build_repeat_zone_function(zone);
          break;
        }
        case GEO_NODE_FOREACH_GEOMETRY_ELEMENT_OUTPUT:
          this->build_foreach_geometry_element_zone_function(zone);
          break;
        case NODE_CLOSURE_OUTPUT:
          this->build_closure_zone_function(zone);
          break;
        default: {
          BLI_assert_unreachable();
          break;
        }
      }
    }
  }
```

</details>

### 4.3 `build_repeat_zone_function`：先身体，后包装

[geometry_nodes_lazy_function.cc · L2243-L2252](../../../source/blender/nodes/intern/geometry_nodes_lazy_function.cc#L2243)：

```cpp
  void build_repeat_zone_function(const bNodeTreeZone &zone)
  {
    ZoneBuildInfo &zone_info = zone_build_infos_[zone.index];
    /* Build a function for the loop body. */
    ZoneBodyFunction &body_fn = this->build_zone_body_function(
        zone, "Repeat Body", &scope_.construct<GeometryNodesLazyFunctionSideEffectProvider>());
    /* Wrap the loop body by another function that implements the repeat behavior. */
    auto &zone_fn = build_repeat_zone_lazy_function(scope_, btree_, zone, zone_info, body_fn);
    zone_info.lazy_function = &zone_fn;
  }
```

[讲解]：

- [L2245] 从花名册里取出本 zone 的 `ZoneBuildInfo` 引用（此刻 `lazy_function == nullptr`）；
- [L2247-L2248] **第一步**：编译循环体。名字 `"Repeat Body"` 会成为 body 图 `lf::Graph` 的 debug 名；同时传入一个 side effect provider，让 body 图执行时能响应"Set Position 等带副作用的节点需要强制求值"的调度请求；
- [L2250] **第二步**：调 [build_repeat_zone_lazy_function · L423-L430（geometry_nodes_repeat_zone.cc）](../../../source/blender/nodes/intern/geometry_nodes_repeat_zone.cc#L423)。这个函数只有一行——`return scope.construct<LazyFunctionForRepeatZone>(btree, zone, zone_info, body_fn);`——真正的活儿全在 `LazyFunctionForRepeatZone` 的构造函数里（见 4.5 节）。注意参数顺序：`zone_info` 以**可变引用**传入（构造函数要在里面记账），`body_fn` 以**只读引用**传入（body 已经定稿，不许改）；
- [L2251] **第三步**：把 wrapper 的地址写回 `zone_info.lazy_function`。从此父图就能通过花名册找到这个 zone。

**两处 `scope_.construct` 的用意（容易忽略）**：

| 代码 | 谁拥有它 | 为什么 |
| --- | --- | --- |
| `&scope_.construct<GeometryNodesLazyFunctionSideEffectProvider>()` | **scope** | 这个 provider 要活到 body 图执行期，不能是临时量；放进 scope 统一管理 |
| `build_repeat_zone_lazy_function(...)` 内部 `scope.construct<LazyFunctionForRepeatZone>(...)` | **scope** | wrapper 是 `LazyFunction`，同样要活到图执行期；`auto &zone_fn` 拿到的是 scope 里的引用 |

**所以 `auto &zone_fn` 里的 `&` 很关键**——不是拷贝，而是**引用 scope 里那个对象**；
`zone_info.lazy_function = &zone_fn` 存的是它的地址，**不会悬空**（scope 活多久它就活多久）。

**为什么 `body_fn` 以 `const &` 传入**：body 已经建好（`build_zone_body_function` 返回引用），
wrapper 只读取它、把它当子函数复制 N 份，**不需要也不允许修改**。

<details> <summary>核对原始源码：geometry_nodes_lazy_function.cc · L2243—L2252 与 geometry_nodes_repeat_zone.cc · L423—L430</summary>

```cpp
  void build_repeat_zone_function(const bNodeTreeZone &zone)
  {
    ZoneBuildInfo &zone_info = zone_build_infos_[zone.index];
    /* Build a function for the loop body. */
    ZoneBodyFunction &body_fn = this->build_zone_body_function(
        zone, "Repeat Body", &scope_.construct<GeometryNodesLazyFunctionSideEffectProvider>());
    /* Wrap the loop body by another function that implements the repeat behavior. */
    auto &zone_fn = build_repeat_zone_lazy_function(scope_, btree_, zone, zone_info, body_fn);
    zone_info.lazy_function = &zone_fn;
  }
```

```cpp
LazyFunction &build_repeat_zone_lazy_function(ResourceScope &scope,
                                              const bNodeTree &btree,
                                              const bke::bNodeTreeZone &zone,
                                              ZoneBuildInfo &zone_info,
                                              const ZoneBodyFunction &body_fn)
{
  return scope.construct<LazyFunctionForRepeatZone>(btree, zone, zone_info, body_fn);
}
```

</details>

同一个模式在 Foreach（`"Foreach Body"`，[L2254-L2264](../../../source/blender/nodes/intern/geometry_nodes_lazy_function.cc#L2254)）和 Closure（`"Closure Body"`，[L2266-L2275](../../../source/blender/nodes/intern/geometry_nodes_lazy_function.cc#L2266)）上完全复用——**"先 body 后 wrapper"是所有多调用 zone 的统一构建范式**，区别只在 wrapper 的实现和 body 名字。

#### 阅读顺序：`initialize_zone_wrapper` / `build_zone_body_function` / `initialize_execution_graph` 先看哪个

这三段代码共享同一套「词汇表」——`zone_info.indices` 与 `body_fn.indices`（**几组下标**）。
所以**正确的阅读顺序是「先搞懂词汇表，再看谁用它」**：

| 顺序 | 代码 | 是什么阶段 | 为什么先/后看 |
| --- | --- | --- | --- |
| **① 先看** | `initialize_zone_wrapper`（geometry_nodes_lazy_function.cc · **L1704-1756**） | **静态：生成 wrapper 的接口清单** | 最短、最独立。它定义了 `zone_info.indices` 的每一组（main / border_links / output_usages / input_usages / border_link_usages / reference_sets）**分别是什么、从哪来**。不先看它，后面两段的 `indices.xxx[i]` 全是天书 |
| **② 再看** | `build_zone_body_function`（同文件 · **L2280-2390**） | **构建期：把 zone 内部编成一张可执行图** | 它生成 `body_fn.indices`（方向与 wrapper **相反**：wrapper 的输入 = body 的 `GraphInput`）。看懂它才知道 body 是「zone 内部节点 → 一个函数」 |
| **③ 最后看** | `LazyFunctionForRepeatZone::execute_impl` + `initialize_execution_graph`（geometry_nodes_repeat_zone.cc · **L139-410**） | **运行期：把 body 复制 N 份并串联执行** | 最复杂，依赖前两段的全部下标。它拿到 `iterations` 后才 `add_function(*body_fn_.function)` × N、并逐轮接线 |

**记忆口诀**：

```dml-ignore
① 先看"接口长什么样"（wrapper 的 indices）
② 再看"内部怎么包成一个函数"（body 的 indices，方向相反）
③ 最后看"运行时怎么复制 N 份、怎么串起来"（用前两者的下标）
```

**为什么会觉得乱**：三段都在写 `indices.xxx[...]`，但**方向不同**：

```dml-ignore
wrapper.indices.inputs.main[i]      ←→  body.indices.inputs.main[i]   （同向：外部喂进来的数据）
wrapper.indices.outputs.main[i]     ←→  body.indices.outputs.main[i]  （同向：吐出去的结果）
wrapper.indices.inputs.output_usages[i]  ←→  body.indices.inputs.output_usages[i]（"output 用没用"的反向布尔）
```

**先抓住「同向的是数据、反向的是 usage 布尔」这条规律，三段就串起来了。**

### 4.4 `build_zone_body_function`：把 zone 内部翻译成一张可复用的 body 图

[geometry_nodes_lazy_function.cc · L2280-L2393](../../../source/blender/nodes/intern/geometry_nodes_lazy_function.cc#L2280)。这是全文件最长的函数之一，这里按"接口构建 → 内部建图 → 收尾"三段拆讲。

**第一段：body 的三组基础接口**（L2289-L2325）：

```cpp
    Vector<lf::GraphInputSocket *> lf_body_inputs;
    Vector<lf::GraphOutputSocket *> lf_body_outputs;
    ZoneBodyFunction &body_fn = scope_.construct<ZoneBodyFunction>();

    for (const bNodeSocket *bsocket : zone.input_node()->output_sockets()) {
      if (ignore_zone_bsocket(*bsocket)) {
        continue;
      }
      lf::GraphInputSocket &lf_input = lf_body_graph.add_input(CPPType::get<SocketValueVariant>(),
                                                               bsocket->name);
      lf::GraphOutputSocket &lf_input_usage = lf_body_graph.add_output(
          CPPType::get<bool>(), "Usage: " + StringRef(bsocket->name));
      body_fn.indices.inputs.main.append(lf_body_inputs.append_and_get_index(&lf_input));
      body_fn.indices.outputs.input_usages.append(
          lf_body_outputs.append_and_get_index(&lf_input_usage));
      graph_params.lf_output_by_bsocket.add_new(bsocket, &lf_input);
    }
```

[讲解]：

- [L2293] 注意方向：body 的输入来自 zone **输入节点的输出侧** sockets（Repeat Input 的 `Index` 和各 item 的 Out）。zone 输入节点在 body 图里的角色是"数据源"；
- [L2294-L2296] `ignore_zone_bsocket` 过滤掉不可用 socket 和没有 `geometry_nodes_default_value` 的 socket（后者典型是 extend socket，见 [L1692-L1702](../../../source/blender/nodes/intern/geometry_nodes_lazy_function.cc#L1692)）——**body 接口与 bsocket 原生序号因此不对齐，必须靠 `indices` 对账**；
- [L2299-L2300] 每个输入值 socket 伴随生成一个 `"Usage: <name>"` 的布尔**输出**——这就是 3.1 节说的交叉对称：body 要向调用方报告"这个输入我用了吗"；
- [L2301-L2303] `append_and_get_index` + `indices...append`：追加的同时把下标记进 `body_fn.indices`，这正是 2.2 节说的"append 即记账"；
- [L2304] 建立 bsocket → lf 输出 socket 的映射，后面内部连线全靠它。

<details> <summary>核对原始源码：geometry_nodes_lazy_function.cc · L2289—L2305</summary>

```cpp
    Vector<lf::GraphInputSocket *> lf_body_inputs;
    Vector<lf::GraphOutputSocket *> lf_body_outputs;
    ZoneBodyFunction &body_fn = scope_.construct<ZoneBodyFunction>();

    for (const bNodeSocket *bsocket : zone.input_node()->output_sockets()) {
      if (ignore_zone_bsocket(*bsocket)) {
        continue;
      }
      lf::GraphInputSocket &lf_input = lf_body_graph.add_input(CPPType::get<SocketValueVariant>(),
                                                               bsocket->name);
      lf::GraphOutputSocket &lf_input_usage = lf_body_graph.add_output(
          CPPType::get<bool>(), "Usage: " + StringRef(bsocket->name));
      body_fn.indices.inputs.main.append(lf_body_inputs.append_and_get_index(&lf_input));
      body_fn.indices.outputs.input_usages.append(
          lf_body_outputs.append_and_get_index(&lf_input_usage));
      graph_params.lf_output_by_bsocket.add_new(bsocket, &lf_input);
    }
```

</details>

border link 部分由两个小工具函数完成（[L2395-L2416](../../../source/blender/nodes/intern/geometry_nodes_lazy_function.cc#L2395)）：`build_zone_border_links_inputs` 为每条 border link 加一个名为 `"Link from <socket>"` 的图输入，`build_zone_border_link_input_usages` 加一个 `"Usage: Link from <socket>"` 的图输出。

输出侧接口（L2312-L2325）方向同样相反：body 的**输出**来自 zone **输出节点的输入侧** sockets（Repeat In），每个伴随一个 `"Usage: <name>"` 的布尔**输入**，分别记入 `indices.outputs.main` 与 `indices.inputs.output_usages`。

**第二段：内部建图**。核心三行：

- [L2327] `insert_nodes_and_zones(zone.child_nodes(), zone.child_zones, graph_params)`——递归地把 zone 内的普通节点和**子 zone**（已经编译好的 wrapper）插进 body 图；
- [L2352-L2354] 把每个有映射的 bsocket 向外发起连线；
- [L2356-L2361] `link_border_link_inputs_and_usages`：把 border link 输入接到 zone 内部的目标 socket，并把 body 内部对 border link 的使用情况汇聚到 usage 输出。

**第三段：收尾与执行器**（L2363-L2392）：

```cpp
    this->add_default_inputs(graph_params);

    Map<int, lf::OutputSocket *> lf_reference_sets;
    this->build_reference_set_for_zone(graph_params, lf_reference_sets);
    for (const auto item : lf_reference_sets.items()) {
      lf::OutputSocket &lf_attribute_set_socket = *item.value;
      if (lf_attribute_set_socket.node().is_interface()) {
        body_fn.indices.inputs.reference_sets.add_new(
            item.key, lf_body_inputs.append_and_get_index(&lf_attribute_set_socket));
      }
    }
    this->link_reference_sets(graph_params, lf_reference_sets);
    this->fix_link_cycles(lf_body_graph, graph_params.socket_usage_inputs);

    lf_body_graph.update_node_indices();

    auto &logger = scope_.construct<GeometryNodesLazyFunctionLogger>(*lf_graph_info_);

    body_fn.function = &scope_.construct<lf::GraphExecutor>(lf_body_graph,
                                                            lf_body_inputs.as_span(),
                                                            lf_body_outputs.as_span(),
                                                            &logger,
                                                            side_effect_provider,
                                                            nullptr);

    lf_graph_info_->debug_zone_body_graphs.add(zone.output_node()->identifier, &lf_body_graph);

    return body_fn;
```

[讲解]：

- [L2369-L2373] 只有挂在**接口节点**上的引用集才暴露成 body 输入并记进 `indices.inputs.reference_sets`——局部引用集不出图；
- [L2375] `fix_link_cycles` 借助 usage 输入（`graph_params.socket_usage_inputs`）打断依赖环，这也是 usage 机制的用途之一（[L1680-L1684](../../../source/blender/nodes/intern/geometry_nodes_lazy_function.cc#L1680) 的注释专门交代了这一点）；
- [L2381-L2386] 最终把 body 图包成 `lf::GraphExecutor`——**body 从此就是一个普通的可调用 LazyFunction**，写入 `body_fn.function`；
- [L2388] body 图的 dot 表示被存进 `debug_zone_body_graphs`，可在节点编辑器的 GraphViz 调试面板里查看。

<details> <summary>核对原始源码：geometry_nodes_lazy_function.cc · L2363—L2392</summary>

```cpp
    this->add_default_inputs(graph_params);

    Map<int, lf::OutputSocket *> lf_reference_sets;
    this->build_reference_set_for_zone(graph_params, lf_reference_sets);
    for (const auto item : lf_reference_sets.items()) {
      lf::OutputSocket &lf_attribute_set_socket = *item.value;
      if (lf_attribute_set_socket.node().is_interface()) {
        body_fn.indices.inputs.reference_sets.add_new(
            item.key, lf_body_inputs.append_and_get_index(&lf_attribute_set_socket));
      }
    }
    this->link_reference_sets(graph_params, lf_reference_sets);
    this->fix_link_cycles(lf_body_graph, graph_params.socket_usage_inputs);

    lf_body_graph.update_node_indices();

    auto &logger = scope_.construct<GeometryNodesLazyFunctionLogger>(*lf_graph_info_);

    body_fn.function = &scope_.construct<lf::GraphExecutor>(lf_body_graph,
                                                            lf_body_inputs.as_span(),
                                                            lf_body_outputs.as_span(),
                                                            &logger,
                                                            side_effect_provider,
                                                            nullptr);

    lf_graph_info_->debug_zone_body_graphs.add(zone.output_node()->identifier, &lf_body_graph);

    return body_fn;
```

</details>

#### L2327 / L2329 两行：`insert_nodes_and_zones` 与 `build_output_socket_usages`

```cpp
this->insert_nodes_and_zones(zone.child_nodes(), zone.child_zones, graph_params);   // L2327
this->build_output_socket_usages(*zone.input_node(), graph_params);                 // L2329
```

##### `insert_nodes_and_zones`（L2695-2719）：把「内部节点 + 子 zone」塞进 body 图

```cpp
void insert_nodes_and_zones(Span<const bNode*> bnodes, Span<const bNodeTreeZone*> zones,
                            BuildGraphParams &graph_params)
{
  Vector<const bNode *> nodes_to_insert = bnodes;
  Map<const bNode *, const bNodeTreeZone *> zone_by_output;
  for (const bNodeTreeZone *zone : zones) {
    nodes_to_insert.append(zone->output_node());      // ★ 子 zone 用它的 output_node 占位
    zone_by_output.add(zone->output_node(), zone);
  }
  /* Insert nodes from right to left so that usage sockets can be build in the same pass. */
  std::ranges::sort(nodes_to_insert, [](const bNode *a, const bNode *b) {
    return a->runtime->toposort_right_to_left_index < b->runtime->toposort_right_to_left_index;
  });

  for (const bNode *bnode : nodes_to_insert) {
    this->build_output_socket_usages(*bnode, graph_params);       // ① 先建该节点 output 的 usage
    if (const bNodeTreeZone *zone = zone_by_output.lookup_default(bnode, nullptr)) {
      this->insert_child_zone_node(*zone, graph_params);          // ② 子 zone → 插 wrapper 节点
    } else {
      this->insert_node_in_graph(*bnode, graph_params);           // ③ 普通节点 → 按类型分派
    }
  }
}
```

三个关键点：

| 点 | 说明 |
| --- | --- |
| **只加 `child_nodes()` + `child_zones`** | `zone.child_nodes()` 是**直接属于本 zone**的节点（不含子 zone 内部）；`child_zones` 是**直接子 zone**。逐层递归，不一次铺平 |
| **子 zone 用 `output_node()` 占位** | 子 zone 在父图里表现为「一个 wrapper 函数节点」，它代表「子 zone 的输出位置」；用 `zone->output_node()` 当排序/查表的句柄，命中就调 `insert_child_zone_node` |
| **按 `toposort_right_to_left_index` 升序** | 见下 |

**为什么从「右到左」（输出→输入）插入**：`usage` 是**逆着数据流**传播的——
一个输出的 usage 取决于「**消费它的下游**是否使用」。所以**必须先把下游节点建好（其 usage socket 已存在），才能建上游的 usage**。
右到左的拓扑序（从 sink 向 source）正好保证这个顺序。

##### `build_output_socket_usages`（L4060-4084）：为每个输出建「用没用」的 bool，并做 OR

```cpp
void build_output_socket_usages(const bNode &bnode, BuildGraphParams &graph_params)
{
  /* Output sockets are used when any of their linked inputs are used. */
  for (const bNodeSocket *socket : bnode.output_sockets()) {
    if (!socket->is_available()) continue;
    Vector<lf::OutputSocket *> target_usages;
    for (const bNodeLink *link : socket->directly_linked_links()) {
      if (!link->is_used()) continue;
      const bNodeSocket &target_socket = *link->tosock;
      if (lf::OutputSocket *is_used_socket = graph_params.usage_by_bsocket.lookup_default(
              &target_socket, nullptr))
        target_usages.append_non_duplicates(is_used_socket);   // 下游的 usage socket
    }
    graph_params.usage_by_bsocket.add(socket, this->or_socket_usages(target_usages, graph_params));
  }
}
```

**语义一句话**：**「这个输出被用到」⟺「任何一个消费它的输入的 usage 为 true」。** 所以要把所有下游 usage **OR** 起来。

**`or_socket_usages`（L4035-4058）三种情况**：

| 下游数量 | 返回 |
| --- | --- |
| 0 | `nullptr`（说明没人用 → 后面接线时 `set_default_value(false)`） |
| 1 | 直接复用那个 usage socket（不新建节点） |
| ≥2 | 新建一个 `LazyFunctionForLogicalOr` 节点把多个 usage OR 起来 |

**注意 ≥2 时有缓存**：`socket_usages_combination_cache`（键是**排序后**的 socket 集合）——
同样的组合只建一个 OR 节点，避免图膨胀；排序是为了让「同一集合」产生**确定的键**。

##### 两行为什么必须配在一起

```dml-ignore
insert_nodes_and_zones        → 把节点加进图（按右→左，保证下游先有 usage）
build_output_socket_usages    → 每个节点加进图前，先给它每个 output 建 usage（靠下游已有的 usage 做 OR）
                                ↑ 因此两件事必须在同一趟、同一顺序里完成
```

**这也是 `build_zone_body_function` 里 L2329 单独再调一次的原因**：
`insert_nodes_and_zones` 只遍历了 `child_nodes()` 和子 zone；而 **`zone.input_node()` 本身也在 body 图里**（它是数据源），
所以要在最后**补建 zone 输入节点各 output 的 usage**——它们就是 body 的 `outputs.input_usages`（"我用了哪些输入"）。

##### 追问：子 zone 为什么当成一个节点？会不会重复插入？

**先看 `child_nodes()` / `child_zones` 到底是什么**（[BKE_node_tree_zones.hh · L36-39](../../../source/blender/blenkernel/BKE_node_tree_zones.hh#L36)）：

```cpp
/** Direct children zones. Does not contain recursively nested zones. */
Vector<bNodeTreeZone *> child_zones;
/** Direct children nodes excluding nodes that belong to child zones. */
Vector<int> child_node_ids;
```

| 成员 | 是否包含嵌套（更深层）的内容 |
| --- | --- |
| `child_nodes()` | ❌ **不包含**：明确"excluding nodes that belong to child zones" |
| `child_zones` | ❌ **不包含**：明确"Does not contain recursively nested zones" |

**结论：这两者都只覆盖「直接子级」，不是"所有后代"。**

**为什么子 zone 在父图里要当成一个节点**：

```dml-ignore
子 zone 已经被编译成一个 wrapper（LazyFunctionForXxxZone）
  ↓
父图不需要（也不应该）知道它内部长什么样
  ↓
它对父图就是「一个普通的函数节点」，有输入有输出
```

**这就是"把 zone 当成节点插入"的含义——信息隐藏 / 分层。**

**那 `zone_by_output` 这张 Map 是干什么的？为什么存 `output_node()`？**

```cpp
Vector<const bNode *> nodes_to_insert = bnodes;
Map<const bNode *, const bNodeTreeZone *> zone_by_output;
for (const bNodeTreeZone *zone : zones) {
  nodes_to_insert.append(zone->output_node());     // ← 用 output_node 当"占位节点"
  zone_by_output.add(zone->output_node(), zone);   // ← 占位节点 → 它代表的 zone
}
```

| 问题 | 回答 |
| --- | --- |
| 为什么把 `output_node()` 塞进 `nodes_to_insert` | **为了让遍历/排序把它当成一个节点**：需要按 `toposort_right_to_left_index` 决定 wrapper 插在图里的位置 |
| **为什么用 output_node 而不是 input_node** | ① zone 的"产物"在 output_node 处；wrapper 的输出与之对应，放它的拓扑位置最自然；② **output_node 是 zone 在全系统的身份锚点**（`mapping_->zone_node_map` 也以 `output_node_id` 为键，见 L2816） |
| **为什么还要 Map** | `nodes_to_insert` 里**混着普通节点和占位节点**；遍历时要 O(1) 判断"这个 bNode 是不是某个 zone 的 output_node" → 命中就走 `insert_child_zone_node`，否则走 `insert_node_in_graph` |

**会不会重复调用 `insert_child_zone_node`？——不会，每个 zone 恰好被插一次。**

> ⚠️ **排序要点先说清**：`build_zone_functions` 是**按 `depth` 降序（最深先建）**，
> 所以**实际执行顺序是 C → B → A → root**（内层先）。下面按**真实执行顺序**列：

```dml-ignore
对嵌套 A ⊃ B ⊃ C（A 最外、depth 0；C 最内、depth 2）
执行顺序 = depth 降序 = C, B, A, root

① build_zone_body_function(C)  → insert_nodes_and_zones(C.child_nodes, C.child_zones=[])
                                  └─（无子 zone，不插任何 wrapper）
② build_zone_body_function(B)  → insert_nodes_and_zones(B.child_nodes, [C])
                                  └─ insert_child_zone_node(C)   ← 插 C（C 的 wrapper 刚建好 ✓）
③ build_zone_body_function(A)  → insert_nodes_and_zones(A.child_nodes, [B])
                                  └─ insert_child_zone_node(B)   ← 插 B（B 的 wrapper 刚建好 ✓）
④ build_root_graph()           → insert_nodes_and_zones(nodes_outside_zones, root_zones=[A])
                                  └─ insert_child_zone_node(A)   ← 插 A
```

**关键**：

| 事实 | 效果 |
| --- | --- |
| 每个 zone 有**唯一的 `parent_zone`** | 它只会出现在**唯一父级**的 `child_zones` 里 |
| `child_zones` 只含直接子级 | 父级 build 时只插直接子 zone，不会去插孙级 |
| 每个 zone 的 body 各自 `build_zone_body_function` 一次 | 内层 zone 由**它自己的父级**在**它自己的 body build** 时插 |
| **按 depth 降序建** | 建 B 的 body 时，C 的 wrapper **已经建好**（否则 `*child_zone_info.lazy_function` 是空指针） |

**所以"从最底层建到最顶层"不是"同一次递归里反复插入"**，而是**每一层各自插自己的直接子级**：
- **建**的顺序：C → B → A（最深先建，这是 `compute_zone_build_order` 的 depth 降序）；
- **插**的顺序：C（在 B 的 body 里）→ B（在 A 的 body 里）→ A（在根图里）——正好也是"内→外"。

**`build_root_graph` 在哪**：[geometry_nodes_lazy_function.cc · L2467](../../../source/blender/nodes/intern/geometry_nodes_lazy_function.cc#L2467)，
由 `build()` 在 `build_zone_functions()` 之后调用（[L2467](../../../source/blender/nodes/intern/geometry_nodes_lazy_function.cc#L2467) 定义，[L2046](../../../source/blender/nodes/intern/geometry_nodes_lazy_function.cc#L2046) 调用）。
它的关键两行是：

```cpp
this->insert_nodes_and_zones(
    tree_zones_->nodes_outside_zones(),    // 所有"不在任何 zone 里"的节点
    tree_zones_->root_zones,               // 顶层 zone（parent_zone == nullptr）
    graph_params);                          // L2497-2498
```

**注意顶层用的是 `root_zones`（不是 `zones`）**：只有 `parent_zone == nullptr` 的那些才是根级。

#### 两个容易看不懂的语法点（L2297-2304）

##### ① `"Usage: " + StringRef(bsocket->name)` 怎么就能拼字符串

```cpp
lf_body_graph.add_output(CPPType::get<bool>(), "Usage: " + StringRef(bsocket->name));
```

拆开看两件事：

| 步骤 | 发生了什么 |
| --- | --- |
| `StringRef(bsocket->name)` | `bsocket->name` 是 DNA 的 `char[66]`，`StringRef` 有 **`StringRef(const char*)` 隐式构造** → 得到一个「字符串视图」 |
| `"Usage: " + <StringRef>` | `"Usage: "` 是 `const char*`，可**隐式转成 `StringRef`**；然后命中 `operator+(StringRef, StringRef)` |

```cpp
// BLI_string_ref.hh · L662-669
/** Adding two #StringRefs will allocate an std::string. This is not efficient, but convenient. */
inline std::string operator+(StringRef a, StringRef b)
{
  return std::string(a) + std::string(b);   // ← 结果类型是 std::string
}
```

**要点**：

- `operator+` 返回 **`std::string`**（会分配堆内存）——注释也承认「不高效，但方便」；
- 这里只用于**接口 debug 名**，不是热路径，所以可接受；
- `add_output` 的形参是 `std::string name = ""`，返回值正好绑定。

**为什么不直接用 `+` 拼两个 `const char*`**：那是指针相加（未定义行为）。这里靠「至少一边是类类型（`StringRef`）」触发了重载的 `operator+`。

##### ② `append_and_get_index(&lf_input)` 为什么「往里添加了个整数」

先看这行**其实是两个 append**：

```cpp
body_fn.indices.inputs.main.append( lf_body_inputs.append_and_get_index(&lf_input) );
//   ↑ Vector<int>，存"下标"            ↑ Vector<GraphInputSocket*>，存"指针"
//                                     ↑ 这个函数返回 int64_t（下标）
```

| 部分 | 类型 | 收到什么 |
| --- | --- | --- |
| `lf_body_inputs.append_and_get_index(&lf_input)` | `Vector<lf::GraphInputSocket*>` | **把指针追加进去**，并**返回它的下标** |
| 外层 `body_fn.indices.inputs.main.append(...)` | `Vector<int>` | **把那个下标追加进去** |

```cpp
// BLI_vector.hh · L521
template<typename... ForwardValue> int64_t append_and_get_index_as(ForwardValue &&...value)
{
  const int64_t index = this->size();   // ← 先记下"将要放的格子号"
  this->append__(...);                  // ← 再追加
  return index;                         // ← 返回格子号
}
```

**所以「整数」不是加到 `lf_body_inputs` 里，而是加到 `indices.inputs.main` 里**——
`append_and_get_index` 会顺手把「刚放进去的位置」返回给你，外加一次 `append` 把它记到账本上。

**为什么账本存 `int` 而不是存指针**：

| 原因 | 说明 |
| --- | --- |
| `indices` 描述的是「**接口列表里的位置**」 | 它不需要知道指针；只要「第 k 个」 |
| 解耦 | `lf_body_inputs` 是**临时**的局部 vector，用完就丢；`indices` 要长期保存 → 存下标更轻、更稳 |
| 运行期要用 | `initialize_execution_graph` 里 `lf_inputs[zone_info.indices.inputs.main[i + offset]]` —— **拿下标去索引另一个 socket 列表** |

**这就是「append 即记账」的写法**：一行里同时「把指针放进工作列表」+「把位置记进账本」。
所以看到 `indices.inputs.main` 里是一堆整数（而不是指针）是**有意设计**，不是笔误。

### 4.5 wrapper：`LazyFunctionForRepeatZone` 与统一接口初始化

wrapper 的构造函数在 [geometry_nodes_repeat_zone.cc · L122-L137](../../../source/blender/nodes/intern/geometry_nodes_repeat_zone.cc#L122)：

```cpp
  LazyFunctionForRepeatZone(const bNodeTree &btree,
                            const bke::bNodeTreeZone &zone,
                            ZoneBuildInfo &zone_info,
                            const ZoneBodyFunction &body_fn)
      : btree_(btree),
        zone_(zone),
        repeat_output_bnode_(*zone.output_node()),
        zone_info_(zone_info),
        body_fn_(body_fn)
  {
    debug_name_ = "Repeat Zone";

    initialize_zone_wrapper(zone, zone_info, body_fn, true, inputs_, outputs_);
    /* Iterations input is always used. */
    inputs_[zone_info.indices.inputs.main[0]].usage = lf::ValueUsage::Used;
  }
```

[讲解]：

- [L132] wrapper 的 debug 名就叫 `"Repeat Zone"`——在惰性求值日志与 dot 图里你看到的就是它；
- [L134] **接口完全交给通用的 `initialize_zone_wrapper` 构建**（[geometry_nodes_lazy_function.cc · L1704-L1756](../../../source/blender/nodes/intern/geometry_nodes_lazy_function.cc#L1704)），第 5 个参数 `expose_all_reference_sets = true`：Repeat 要求所有引用集都上接口（closure zone 则传 `false`，这是两种 zone 在接口层面的可见差异）；
- [L135-L136] 构建完再把第 0 个 main 输入（即 Iterations）的 usage 从 `Maybe` 改成 `Used`——循环次数无论如何都要算。

<details> <summary>核对原始源码：geometry_nodes_repeat_zone.cc · L122—L137</summary>

```cpp
  LazyFunctionForRepeatZone(const bNodeTree &btree,
                            const bke::bNodeTreeZone &zone,
                            ZoneBuildInfo &zone_info,
                            const ZoneBodyFunction &body_fn)
      : btree_(btree),
        zone_(zone),
        repeat_output_bnode_(*zone.output_node()),
        zone_info_(zone_info),
        body_fn_(body_fn)
  {
    debug_name_ = "Repeat Zone";

    initialize_zone_wrapper(zone, zone_info, body_fn, true, inputs_, outputs_);
    /* Iterations input is always used. */
    inputs_[zone_info.indices.inputs.main[0]].usage = lf::ValueUsage::Used;
  }
```

</details>

`initialize_zone_wrapper` 本体（本文最值得逐行读的函数之一，[L1704-L1756](../../../source/blender/nodes/intern/geometry_nodes_lazy_function.cc#L1704)）：

```cpp
void initialize_zone_wrapper(const bNodeTreeZone &zone,
                             ZoneBuildInfo &zone_info,
                             const ZoneBodyFunction &body_fn,
                             const bool expose_all_reference_sets,
                             Vector<lf::Input> &r_inputs,
                             Vector<lf::Output> &r_outputs)
{
  for (const bNodeSocket *socket : zone.input_node()->input_sockets()) {
    if (ignore_zone_bsocket(*socket)) {
      continue;
    }
    zone_info.indices.inputs.main.append(r_inputs.append_and_get_index_as(
        socket->name, CPPType::get<SocketValueVariant>(), lf::ValueUsage::Maybe));
  }

  for (const bNodeLink *link : zone.border_links) {
    zone_info.indices.inputs.border_links.append(r_inputs.append_and_get_index_as(
        link->fromsock->name, CPPType::get<SocketValueVariant>(), lf::ValueUsage::Maybe));
  }

  for (const bNodeSocket *socket : zone.output_node()->output_sockets()) {
    if (ignore_zone_bsocket(*socket)) {
      continue;
    }
    zone_info.indices.inputs.output_usages.append(
        r_inputs.append_and_get_index_as("Usage", CPPType::get<bool>(), lf::ValueUsage::Maybe));
    zone_info.indices.outputs.main.append(
        r_outputs.append_and_get_index_as(socket->name, CPPType::get<SocketValueVariant>()));
  }

  for ([[maybe_unused]] const bNodeSocket *socket : zone.input_node()->input_sockets()) {
    if (ignore_zone_bsocket(*socket)) {
      continue;
    }
    zone_info.indices.outputs.input_usages.append(
        r_outputs.append_and_get_index_as("Usage", CPPType::get<bool>()));
  }

  for ([[maybe_unused]] const bNodeLink *link : zone.border_links) {
    zone_info.indices.outputs.border_link_usages.append(
        r_outputs.append_and_get_index_as("Border Link Usage", CPPType::get<bool>()));
  }

  /* Some zone types (e.g. the closure zone) do not expose all reference sets. */
  if (expose_all_reference_sets) {
    for (const auto item : body_fn.indices.inputs.reference_sets.items()) {
      zone_info.indices.inputs.reference_sets.add_new(
          item.key,
          r_inputs.append_and_get_index_as(
              "Reference Set", CPPType::get<GeometryNodesReferenceSet>(), lf::ValueUsage::Maybe));
    }
  }
}
```

[讲解]（按 3.4 节的 ①→⑦ 编号）：

- [L1711-L1717] **① main 输入**：遍历 zone 输入节点的 *input* sockets（对 wrapper 而言这是"外界塞数据进来的口"），类型 `SocketValueVariant`，usage `Maybe`；
- [L1719-L1722] **② border link 输入**：每条 border link 一个，debug 名取**来源 socket 名**（`link->fromsock->name`）；
- [L1724-L1732] **③ 输出 usage 输入 + ⑤ main 输出**：同一次遍历里成对添加——每有一个 zone 输出 socket，就在输入侧加一个 `"Usage"`（bool），在输出侧加一个同名值输出。**这一对必须同序**，wrapper 接线时靠 `output_usages[k]` ↔ `outputs.main[k]` 的下标对应；
- [L1734-L1740] **⑥ 输入 usage 输出**：每个 zone 输入 socket 一个 `"Usage"` 布尔输出；
- [L1742-L1745] **⑦ border link usage 输出**：每条 border link 一个 `"Border Link Usage"`；
- [L1747-L1755] **④ 引用集输入**：直接照抄 body 的 `reference_sets` 映射——**key（引用集编号）保持一致，value 换成 wrapper 自己的接口下标**，后续接线时两表对查。

<details> <summary>核对原始源码：geometry_nodes_lazy_function.cc · L1704—L1756</summary>

```cpp
void initialize_zone_wrapper(const bNodeTreeZone &zone,
                             ZoneBuildInfo &zone_info,
                             const ZoneBodyFunction &body_fn,
                             const bool expose_all_reference_sets,
                             Vector<lf::Input> &r_inputs,
                             Vector<lf::Output> &r_outputs)
{
  for (const bNodeSocket *socket : zone.input_node()->input_sockets()) {
    if (ignore_zone_bsocket(*socket)) {
      continue;
    }
    zone_info.indices.inputs.main.append(r_inputs.append_and_get_index_as(
        socket->name, CPPType::get<SocketValueVariant>(), lf::ValueUsage::Maybe));
  }

  for (const bNodeLink *link : zone.border_links) {
    zone_info.indices.inputs.border_links.append(r_inputs.append_and_get_index_as(
        link->fromsock->name, CPPType::get<SocketValueVariant>(), lf::ValueUsage::Maybe));
  }

  for (const bNodeSocket *socket : zone.output_node()->output_sockets()) {
    if (ignore_zone_bsocket(*socket)) {
      continue;
    }
    zone_info.indices.inputs.output_usages.append(
        r_inputs.append_and_get_index_as("Usage", CPPType::get<bool>(), lf::ValueUsage::Maybe));
    zone_info.indices.outputs.main.append(
        r_outputs.append_and_get_index_as(socket->name, CPPType::get<SocketValueVariant>()));
  }

  for ([[maybe_unused]] const bNodeSocket *socket : zone.input_node()->input_sockets()) {
    if (ignore_zone_bsocket(*socket)) {
      continue;
    }
    zone_info.indices.outputs.input_usages.append(
        r_outputs.append_and_get_index_as("Usage", CPPType::get<bool>()));
  }

  for ([[maybe_unused]] const bNodeLink *link : zone.border_links) {
    zone_info.indices.outputs.border_link_usages.append(
        r_outputs.append_and_get_index_as("Border Link Usage", CPPType::get<bool>()));
  }

  /* Some zone types (e.g. the closure zone) do not expose all reference sets. */
  if (expose_all_reference_sets) {
    for (const auto item : body_fn.indices.inputs.reference_sets.items()) {
      zone_info.indices.inputs.reference_sets.add_new(
          item.key,
          r_inputs.append_and_get_index_as(
              "Reference Set", CPPType::get<GeometryNodesReferenceSet>(), lf::ValueUsage::Maybe));
    }
  }
}
```

</details>

顺带一提两个调试辅助：[zone_wrapper_input_name · L1758-L1777](../../../source/blender/nodes/intern/geometry_nodes_lazy_function.cc#L1758) 与 [zone_wrapper_output_name · L1779-L1798](../../../source/blender/nodes/intern/geometry_nodes_lazy_function.cc#L1779)。因为所有 usage 接口的 debug 名都叫 `"Usage"`，日志里无法区分；这两个函数通过 `indices.inputs.output_usages.contains(lf_socket_i)` 判断该下标是不是 usage，再减去组内首下标反查出对应的 bsocket 名，返回 `"Usage: <socket名>"`。`LazyFunctionForRepeatZone::input_name/output_name`（[geometry_nodes_repeat_zone.cc · L412-L420](../../../source/blender/nodes/intern/geometry_nodes_repeat_zone.cc#L412)）正是转发到这里。

#### `initialize_zone_wrapper` 到底生成哪 5~6 组下标（速览）

它是**所有 zone 类型共用**的接口生成器：遍历 zone 的 socket/link，**往 `r_inputs`/`r_outputs` 里追加接口**，
同时把每组的**首下标**记进 `zone_info.indices`（用 `append_and_get_index_as`，即"追加即记账"）。

| # | 方向 | 组 | 来自 | 类型 | 含义 |
| --- | --- | --- | --- | --- | --- |
| 1 | 输入 | `inputs.main` | `zone.input_node()` 的 input sockets（Repeat 的 `Iterations` + 各 item） | `SocketValueVariant`（`Maybe`） | 外部喂进 zone 的**数据** |
| 2 | 输入 | `inputs.border_links` | `zone.border_links` | `SocketValueVariant`（`Maybe`） | 穿过区域边界的**链接值** |
| 3 | 输入 | `inputs.output_usages` | `zone.output_node()` 的 output sockets | `bool`（`Maybe`） | 调用方**要不要**这个输出 |
| 4 | 输出 | `outputs.main` | `zone.output_node()` 的 output sockets | `SocketValueVariant` | zone 吐出去的**结果** |
| 5 | 输出 | `outputs.input_usages` | `zone.input_node()` 的 input sockets | `bool` | zone 报告"这个输入我用没用" |
| 6 | 输出 | `outputs.border_link_usages` | `zone.border_links` | `bool` | 边界链接用没用 |
| 7 | 输入 | `inputs.reference_sets`（可选） | `body_fn.indices.inputs.reference_sets` | `GeometryNodesReferenceSet`（`Maybe`） | 引用集；`expose_all_reference_sets` 为 `true` 才暴露（Repeat=true，Closure=false） |

**注意方向上的"交叉对称"**（3.1 节的核心）：

```dml-ignore
数据    ：inputs.main  ←→ outputs.main          （同向）
usage   ：outputs.input_usages（输出侧）        ← "我的输入用没用"
          inputs.output_usages（输入侧）        ← "你的输出要不要"
```

**所以 `initialize_zone_wrapper` 的产物 = 一份"wrapper 的接口说明书"**，
后面 `build_zone_body_function` 生成的 body 接口就是**它的镜像**（方向相反），
`initialize_execution_graph` 再按这两份说明把 N 份 body 接起来。

### 4.6 `insert_child_zone_node`：zone 插回父图

wrapper 建好后，父图（可能是顶层图，也可能是某个 body 图——别忘了 zone 可以嵌套）通过 [insert_child_zone_node · L2810-L2877](../../../source/blender/nodes/intern/geometry_nodes_lazy_function.cc#L2810) 把它当函数节点接入：

```cpp
  void insert_child_zone_node(const bNodeTreeZone &child_zone, BuildGraphParams &graph_params)
  {
    const int child_zone_i = child_zone.index;
    ZoneBuildInfo &child_zone_info = zone_build_infos_[child_zone_i];
    lf::FunctionNode &child_zone_node = graph_params.lf_graph.add_function(
        *child_zone_info.lazy_function);
    mapping_->zone_node_map.add_new(*child_zone.output_node_id, &child_zone_node);

    {
      int valid_socket_i = 0;
      for (const bNodeSocket *bsocket : child_zone.input_node()->input_sockets()) {
        if (ignore_zone_bsocket(*bsocket)) {
          continue;
        }
        lf::InputSocket &lf_input_socket = child_zone_node.input(
            child_zone_info.indices.inputs.main[valid_socket_i]);
        lf::OutputSocket &lf_usage_socket = child_zone_node.output(
            child_zone_info.indices.outputs.input_usages[valid_socket_i]);
        this->add_to_socket_map(graph_params, *bsocket, lf_input_socket);
        graph_params.usage_by_bsocket.add(bsocket, &lf_usage_socket);
        valid_socket_i++;
      }
    }
```

[讲解]：

- [L2814-L2815] `add_function(*child_zone_info.lazy_function)`——**这就是 4.1 节"先建嵌套 zone"的兑现处**：内层 zone 的 wrapper 必须已经构建完成，这里才能安全解引用；
- [L2816] `zone_node_map` 把 zone 的输出节点 id 映射到 lf 函数节点，惰性日志因此能把执行记录挂回正确的 zone；
- [L2820-L2831] **主输入接线**：遍历子 zone 输入节点的 input sockets，跳过不可用的（`valid_socket_i` 只数有效项，正是为了对齐 `indices` 里被过滤后的下标）；每个有效 socket 做两件事——把 wrapper 的 main 输入挂进 socket 映射（父图数据能流进来），把 wrapper 的 `input_usages` 输出挂进 `usage_by_bsocket`（**body 用没用这个输入**，将以布尔值回流给父图）。

<details> <summary>核对原始源码：geometry_nodes_lazy_function.cc · L2810—L2832</summary>

```cpp
  void insert_child_zone_node(const bNodeTreeZone &child_zone, BuildGraphParams &graph_params)
  {
    const int child_zone_i = child_zone.index;
    ZoneBuildInfo &child_zone_info = zone_build_infos_[child_zone_i];
    lf::FunctionNode &child_zone_node = graph_params.lf_graph.add_function(
        *child_zone_info.lazy_function);
    mapping_->zone_node_map.add_new(*child_zone.output_node_id, &child_zone_node);

    {
      int valid_socket_i = 0;
      for (const bNodeSocket *bsocket : child_zone.input_node()->input_sockets()) {
        if (ignore_zone_bsocket(*bsocket)) {
          continue;
        }
        lf::InputSocket &lf_input_socket = child_zone_node.input(
            child_zone_info.indices.inputs.main[valid_socket_i]);
        lf::OutputSocket &lf_usage_socket = child_zone_node.output(
            child_zone_info.indices.outputs.input_usages[valid_socket_i]);
        this->add_to_socket_map(graph_params, *bsocket, lf_input_socket);
        graph_params.usage_by_bsocket.add(bsocket, &lf_usage_socket);
        valid_socket_i++;
      }
    }
```

</details>

后半段（[L2833-L2868](../../../source/blender/nodes/intern/geometry_nodes_lazy_function.cc#L2833)）继续：

- **输出侧**（L2833-L2856）：每个 zone 输出 socket 挂出 wrapper 的 `outputs.main`，同时找它的 usage 来源——父图里谁声明"要这个输出"（`usage_by_bsocket`）就接进 wrapper 的 `output_usages` 输入；没人要就 `set_default_value(&static_false)`（L2851-L2852）；
- **border link**（L2858-L2868）：子 zone 的每条 border link 登记 `lf_input_by_border_link`（wrapper 的 border link 输入等父图连线时再接上），并把 `link.tosock` 映射到该输入、其 usage 映射到 `border_link_usages` 输出——**从父图看，跨 border link 的连线终点就是这个 wrapper 输入**；
- **引用集**（L2870-L2876）：wrapper 暴露的每个引用集输入登记进 `lf_reference_set_inputs`，由父图的引用集构建阶段统一供线。

最后，把三层关系画成一张嵌套图：

```mermaid
%%{init: {"theme":"base","themeVariables":{"fontFamily":"\"Segoe UI\",\"Microsoft YaHei\",sans-serif","fontSize":"15px","lineColor":"#94A3B8","edgeLabelBackground":"#FFFFFF","clusterBkg":"#F8FAFC","clusterBorder":"#CBD5E1"},"flowchart":{"htmlLabels":false,"curve":"basis","nodeSpacing":52,"rankSpacing":64,"padding":14,"diagramPadding":16,"useMaxWidth":true},"sequence":{"useMaxWidth":true,"wrap":true,"mirrorActors":false,"messageMargin":36}}}%%
flowchart TB
    subgraph PARENT["父图（顶层 lf 图）"]
        direction LR
        GI["Group Input 等上游节点"]:::input
        WN["lf 函数节点 “Repeat Zone” （child_zone_info.lazy_function）"]:::abstraction
        GO["Group Output"]:::result
        GI -->|"main 输入"| WN
        WN -->|"main 输出"| GO
        WN -.->|"input_usages（bool）"| GI
        GO -.->|"output_usages（bool）"| WN
    end
    subgraph WRAP["wrapper 内部（首次执行时展开）"]
        direction LR
        B0["body 节点 #0 “Repeat Body”"]:::compute
        B1["body 节点 #1 “Repeat Body”"]:::compute
        B0 -->|"outputs.main 串成迭代链"| B1
    end
    subgraph BODY["body 图（GraphExecutor，复用 N 次）"]
        direction TB
        BI["图输入：Index / In socket 值"]:::data
        INNER["zone 内部普通节点"]:::compute
        BO["图输出：Out socket 值 + 各类 Usage"]:::result
        BI --> INNER --> BO
    end
    WN ==>|"初始化执行图时 add_function(*body_fn_.function) × iterations"| WRAP
    B0 -.-> BODY
    B1 -.-> BODY
    classDef input fill:#DBEAFE,stroke:#2563EB,color:#172554,stroke-width:2px
    classDef data fill:#CFFAFE,stroke:#0891B2,color:#164E63,stroke-width:2px
    classDef abstraction fill:#EDE9FE,stroke:#7C3AED,color:#3B0764,stroke-width:2px
    classDef compute fill:#FEF3C7,stroke:#D97706,color:#78350F,stroke-width:2px
    classDef result fill:#DCFCE7,stroke:#16A34A,color:#14532D,stroke-width:2px
```

注意一个容易混淆的层次：**父图 → wrapper 是编译期静态插入**（`insert_child_zone_node` 发生在整体 lf 图构建时）；**wrapper → body × N 是运行期动态展开**（`LazyFunctionForRepeatZone::initialize_execution_graph` 在首次执行、拿到 `iterations` 值之后才把 body 复制 N 份，见 [geometry_nodes_repeat_zone.cc · L187-L252](../../../source/blender/nodes/intern/geometry_nodes_repeat_zone.cc#L187) 的注释："Since this graph depends on the number of iterations, it can't be reused in general"）。

#### `insert_child_zone_node` 剩下的三段（L2833-2877）

上一段只接了「主输入」，还有三段，模式完全一样——**把 wrapper 的接口注册进 `graph_params` 的映射表，供后续 `insert_links_from_socket` 用**：

| 段 | 行 | 遍历 | 登记什么 |
| --- | --- | --- | --- |
| **主输出** | 2833-2856 | 子 zone 输出节点的 output sockets | `add_to_socket_map(bsocket → wrapper 的 output)`；并处理它的 **usage 输入**（有下游 usage 就 `add_link`，没有就 `set_default_value(false)`）；把这条 usage 输入加入 `socket_usage_inputs`（供 `fix_link_cycles` 用） |
| **border links** | 2858-2868 | 子 zone 的 `border_links` | wrapper 的 border link 输入 + 对应 usage 输出 → 两组表（`lf_input_by_border_link` / `lf_inputs_by_bsocket` / `usage_by_bsocket`） |
| **reference sets** | 2870-2876 | `child_zone_info.indices.inputs.reference_sets` | wrapper 的 reference set 输入 → `lf_reference_set_inputs`（并断言类型是 `GeometryNodesReferenceSet`） |

**共性**：**这个函数几乎不"连线"，只"登记映射"**。
真正的连线发生在后面 `insert_links_from_socket(bsocket, ...)` 遍历这些映射时。
**这也是"建图两阶段"的体现：先登记 socket 对应关系，再统一接线。**

**注意 `valid_socket_i` 的用法**：遍历时用 `ignore_zone_bsocket` 过滤掉不可用 socket，但 `indices` 里存的是**过滤后**的下标，
所以必须用自增的 `valid_socket_i` 去索引，**不能用 `bsocket` 的原始序号**。

#### `insert_node_in_graph`（L2904-2993）：普通节点按类型分派

```cpp
void insert_node_in_graph(const bNode &bnode, BuildGraphParams &graph_params)
{
  const bke::bNodeType *node_type = bnode.typeinfo;
  if (node_type == nullptr) return;                 // 未知类型 → 跳过
  if (bnode.is_muted()) { build_muted_node(...); return; }
  if (bnode.is_group()) { build_group_node(...); return; }

  switch (node_type->type_legacy) {
    case NODE_FRAME:      /* 忽略 */                       break;
    case NODE_REROUTE:    build_reroute_node(...);        break;
    case NODE_GROUP_INPUT:  handle_group_input_node(...); break;
    case NODE_GROUP_OUTPUT: build_group_output_node(...); break;
    case GEO_NODE_VIEWER: build_viewer_node(...);         break;
    case GEO_NODE_SWITCH: build_switch_node(...);         break;
    case GEO_NODE_INDEX_SWITCH: build_index_switch_node(...); break;
    case GEO_NODE_WARNING: build_warning_node(...);       break;
    case GEO_NODE_GIZMO_LINEAR/DIAL/TRANSFORM: build_gizmo_node(...); break;
    case GEO_NODE_BAKE:   build_bake_node(...);           break;
    case GEO_NODE_MENU_SWITCH: build_menu_switch_node(...); break;
    case NODE_EVALUATE_CLOSURE: build_evaluate_closure_node(...); break;
    default:
      if (node_type->geometry_node_execute) { build_geometry_node(...); break; }   // 有手写 execute
      if (auto item = node_multi_functions_.try_get(bnode); item.fn) { build_multi_function_node(...); break; } // 有 multi-function
      if (bnode.is_type("NodeEnableOutput")) { build_enable_output_node(...); break; }
      if (bnode.is_undefined()) { build_undefined_node(...); break; }
      /* 其他一律忽略 */
      break;
  }
}
```

**它其实是一张「`bNode` 类型 → 专用 builder」的分派表**。核心分三类：

| 类别 | 例子 | 为什么特殊处理 |
| --- | --- | --- |
| **透明的** | FRAME（忽略）、REROUTE（`build_reroute_node` 只做连通） | 它们不产生运算，只影响布局/连线 |
| **结构性的** | GROUP_INPUT/OUTPUT、GROUP（`build_group_node`） | 涉及树边界，需展开或映射 |
| **有执行的** | `geometry_node_execute` / multi-function / VIEWER / SWITCH / GIZMO / BAKE … | 每个都要造对应的 `LazyFunction` 节点 |

**`build_muted_node` 一个例子**（L2995-3016）：muted 节点也要在图上占位（否则它的 socket 索引会错位），
所以造一个 `LazyFunctionForMutedNode`，并把每个 socket 按 `mapping_->lf_index_by_bsocket` 登记进映射表。

**共性同样是**：`insert_node_in_graph` 只负责「**造节点 + 登记 socket 映射**」，连线留给后面的统一阶段。

#### 命名为什么不一致：`insert_child_zone_node` vs `insert_node_in_graph`

**你的直觉没错——这两个名字语法结构不一样**：

| 名字 | 语法结构 | 字面意思 |
| --- | --- | --- |
| `insert_node_in_graph` | `insert` + **动词宾语 `node`** + 介词短语 `in_graph` | 「把 node 插入 graph」 |
| `insert_child_zone_node` | `insert` + 宾语是 **`child_zone_node`（名词短语）** | 「插入『子 zone 节点』」 |

**两者其实是"不同视角的命名"，不是笔误**：

```dml-ignore
insert_node_in_graph(bnode)      → 强调"往图里插一个普通 node"
insert_child_zone_node(zone)     → 强调"插的是『代表某个 zone 的那个 node』（不是 zone 本身）"
```

**为什么 `insert_child_zone_node` 里的 `_node` 不能省**：因为参数是 `bNodeTreeZone`（一个区域），
若叫 `insert_child_zone`，会让人误以为「把整个子区域的内容插进来」，而实际只插了**一个代表它的 wrapper 节点**。
`_node` 是在强调「插的是节点，不是区域内容」。

**为什么不该改成你说的 `insert_child_zone_nodes_in_graph`**：

| 改动 | 问题 |
| --- | --- |
| 加 `nodes`（**复数**） | ❌ **错**：每次只插**一个**节点（一个子 zone 一个 wrapper）。复数会误导 |
| 加 `in_graph` | 语法上是统一了，但没必要——`insert_*` 在本类里默认就是"插进 `graph_params.lf_graph`" |

**如果要真正统一，正确做法应是二选一**（都不是加复数）：

```dml-ignore
方案 A：insert_child_zone_node   → insert_child_zone_node_in_graph
方案 B：insert_node_in_graph      → insert_ordinary_node
```

**为什么原样也能接受**：`insert_nodes_and_zones`（复数，插一批）、`insert_child_zone_node`（单数，插一个 zone 的代表节点）、
`insert_node_in_graph`（单数，插一个普通节点）——**单复数其实是一致的**，只是 `in_graph` 后缀只出现在其中两个上。
这属于**可读性上的小瑕疵**，不是语义错误。Blender 代码里这类「历史命名不完全统一」很常见。

## 5. 用小数据走一遍：一个 2-item 的 Repeat Zone

构造一个最小场景（无 border link、无引用集，让下标表最干净）：

- Repeat Input 节点：`Iterations`（整数，item 0）+ `Value`（几何，item 1），另有输出侧 `Index` socket；
- Repeat Output 节点：`Value`（item 0）+ `Value`（item 1）；
- zone 内部只有一条链：`Index → 某运算节点 → Out(Value)`；
- 循环次数 iterations = 2。

### 5.1 wrapper 的全部输入（顺序即 `inputs_` 向量顺序）

| 下标 | debug 名 | 组（3.4 节编号） | 类型 | 声明 usage | 备注 |
| --- | --- | --- | --- | --- | --- |
| 0 | `Iterations` | ① main[0] | SocketValueVariant | `Maybe` → **构造后改 `Used`** | 循环次数，永不可省 |
| 1 | `Value` | ① main[1] | SocketValueVariant | `Maybe` | item 1 的初值 |
| — | （无 border link 输入） | ② | — | — | border_links 为空 |
| 2 | `Usage` | ③ output_usages[0] | bool | `Maybe` | "要 `Value`(item0) 这个输出吗" |
| 3 | `Usage` | ③ output_usages[1] | bool | `Maybe` | "要 `Value`(item1) 这个输出吗" |
| — | （无引用集输入） | ④ | — | — | 无接口级引用集 |

### 5.2 wrapper 的全部输出（顺序即 `outputs_` 向量顺序）

| 下标 | debug 名 | 组 | 类型 | 备注 |
| --- | --- | --- | --- | --- |
| 0 | `Value` | ⑤ main[0] | SocketValueVariant | item 0 最终值 |
| 1 | `Value` | ⑤ main[1] | SocketValueVariant | item 1 最终值 |
| 2 | `Usage` | ⑥ input_usages[0] | bool | "body 用了 `Iterations` 吗" |
| 3 | `Usage` | ⑥ input_usages[1] | bool | "body 用了 `Value` 吗" |
| — | （无 border link usage） | ⑦ | — | border_links 为空 |

（名字歧义时按 4.5 节的 `zone_wrapper_input_name` 逻辑展开成 `Usage: Iterations` / `Usage: Value`。）

### 5.3 body 函数的接口（对照）

body 的接口来自 `build_zone_body_function`，方向与 wrapper 相反：

| 方向 | 下标 | debug 名 | 组 |
| --- | --- | --- | --- |
| 输入 | 0 | `Index` | inputs.main[0] |
| 输入 | 1 | `Value` | inputs.main[1] |
| 输入 | 2 | `Usage` | inputs.output_usages[0] |
| 输出 | 0 | `Value` | outputs.main[0] |
| 输出 | 1 | `Usage: Index` | outputs.input_usages[0] |
| 输出 | 2 | `Usage: Value` | outputs.input_usages[1] |

### 5.4 运行期：wrapper 首次执行时如何用这张接线表

iterations = 2 落地后，`initialize_execution_graph`（[geometry_nodes_repeat_zone.cc · L195-L358](../../../source/blender/nodes/intern/geometry_nodes_repeat_zone.cc#L195)）做以下接线（关键下标全部来自 5.1-5.3 的表）：

1. 建 2 个 body 节点 `lf_body_nodes[0..1]`，`add_function(*body_fn_.function)`（L249-L252）；
2. `Iterations` 不进 body 链：wrapper 的 main[0]（下标 0）被读出数值供 `iterations` 使用，body 节点的 `inputs.main[0]`（Index）直接 `set_default_value(i)`（L275-L281）；
3. **迭代链**：`lf_body_nodes[0].outputs.main[0]` → `lf_body_nodes[1].inputs.main[1]`（L299-L310），即"第 1 次的 Out(Value) 喂第 2 次的 In(Value)"；同时前一节的 `input_usages` 输入被硬编码 `set_default_value(&static_true)`（L309）——**上一轮的输入当然被用了**；
4. **首尾**：wrapper main[1] → body#0 main[1]；body#0 的 `input_usages[1]` 输出 → wrapper 的 `input_usages` 输出（下标 3）（L321-L330）；末节 body#1 → wrapper `outputs.main`，wrapper 的 `output_usages`（下标 2、3）→ 末节 body 的 `output_usages`（L333-L341）；
5. **零迭代兜底**：`iterations == 0` 时不开 body 节点，wrapper main 输入直连 main 输出（L344-L358）。

把 2 次迭代的数据流画出来：

```mermaid
%%{init: {"theme":"base","themeVariables":{"fontFamily":"\"Segoe UI\",\"Microsoft YaHei\",sans-serif","fontSize":"15px","lineColor":"#94A3B8","edgeLabelBackground":"#FFFFFF","clusterBkg":"#F8FAFC","clusterBorder":"#CBD5E1"},"flowchart":{"htmlLabels":false,"curve":"basis","nodeSpacing":52,"rankSpacing":64,"padding":14,"diagramPadding":16,"useMaxWidth":true},"sequence":{"useMaxWidth":true,"wrap":true,"mirrorActors":false,"messageMargin":36}}}%%
flowchart LR
    subgraph WRAP["“Repeat Zone” wrapper 接口（对照 5.1 / 5.2 表）"]
        direction TB
        I0["in0 Iterations=2 · Used"]:::input
        I1["in1 Value（初值）"]:::input
        I2["in2 Usage(Value0)"]:::compute
        I3["in3 Usage(Value1)"]:::compute
        O0["out0 Value（终值）"]:::result
        O1["out1 Value（终值）"]:::result
        O2["out2 Usage(Iterations)"]:::compute
        O3["out3 Usage(Value)"]:::compute
    end
    subgraph BODY0["body 节点 #0"]
        BI0["in: Index=0 / Value"]:::data
        BB0["内部：Index → 运算"]:::compute
        BO0["out: Value / Usage×2"]:::result
        BI0 --> BB0 --> BO0
    end
    subgraph BODY1["body 节点 #1"]
        BI1["in: Index=1 / Value"]:::data
        BB1["内部：Index → 运算"]:::compute
        BO1["out: Value / Usage×2"]:::result
        BI1 --> BB1 --> BO1
    end
    I1 --> BI0
    BI0 -->|"迭代链：outputs.main[0] → inputs.main[1]"| BI1
    BO0 --> O3
    BO1 --> O0
    BO1 --> O1
    I2 --> BB1
    I3 --> BB1
    classDef input fill:#DBEAFE,stroke:#2563EB,color:#172554,stroke-width:2px
    classDef data fill:#CFFAFE,stroke:#0891B2,color:#164E63,stroke-width:2px
    classDef compute fill:#FEF3C7,stroke:#D97706,color:#78350F,stroke-width:2px
    classDef result fill:#DCFCE7,stroke:#16A34A,color:#14532D,stroke-width:2px
```

（图为示意：`Usage` 的实际流向以 L313-L341 的连线代码为准；body#0 的 usage 输出接的是 wrapper 的 `input_usages` 输出。）

## 6. 反例与边界

**反例 1：拿 bsocket 的原生序号当 lf 接口下标。** `ignore_zone_bsocket`（[L1692-L1702](../../../source/blender/nodes/intern/geometry_nodes_lazy_function.cc#L1692)）会跳过不可用 socket 与 extend socket，所以 `indices` 里的下标是"过滤后重新计数"的。拿 `socket->index()` 直接去索引 wrapper 接口（比如 `child_zone_node.input(socket->index())`）在存在不可用 socket 的树里必然错位。正确做法是像 4.6 节那样维护 `valid_socket_i` 与 `indices` 对齐。

**反例 2：先建外层 zone，再建内层 zone。** `compute_zone_build_order` 按 `depth` 降序构建不是风格偏好，而是硬约束：`insert_child_zone_node` 第一时间解引用 `*child_zone_info.lazy_function`（[L2814-L2815](../../../source/blender/nodes/intern/geometry_nodes_lazy_function.cc#L2814)）。若外层先建、内层还没填 `lazy_function`，这里就是对 `nullptr` 解引用。同理，手工调用构建器时若漏掉某个嵌套 zone，也会在父图插入阶段炸掉。

**反例 3：认为"输出没连就不需要 Usage 输入"。** wrapper 的 `output_usages` 输入即使 zone 输出完全没被使用也必须存在——`insert_child_zone_node` 里没连时会显式 `set_default_value(&static_false)`（[L2850-L2852](../../../source/blender/nodes/intern/geometry_nodes_lazy_function.cc#L2850)）。如果某个自定义 zone 类型删掉了这对接口，父图构建阶段（以及 `fix_link_cycles` 的 usage 机制）都会失去锚点。usage 接口是**结构性的**，不是可选优化。

**反例 4：把 `iterations == 0` 当异常。** 零迭代是合法路径，wrapper 内部直接把 main 输入直连 main 输出，并把 border link usage 输出置 `false`（[geometry_nodes_repeat_zone.cc · L344-L358](../../../source/blender/nodes/intern/geometry_nodes_repeat_zone.cc#L344)）。任何假设"body 至少跑一次"的下标推导（例如"末节 body 一定存在"）都必须以 `iterations > 0` 为前提分支处理——源码正是用 `if (iterations > 0)` / `else` 两条路分别接线的。

**边界 5：`Usage` 同名歧义只能靠下标组区分。** `initialize_zone_wrapper` 给所有 usage 接口的 debug 名都是 `"Usage"` / `"Border Link Usage"`，同名大量存在。任何"按名字查接口"的调试代码都不可靠，必须走 `indices` 的组下标；人类可读名要经 `zone_wrapper_input_name/output_name` 二次解析。

**边界 6：`expose_all_reference_sets` 是 zone 类型间的真实分叉。** Repeat 传 `true`，closure 传 `false`（注释原文："Some zone types (e.g. the closure zone) do not expose all reference sets"，[L1747](../../../source/blender/nodes/intern/geometry_nodes_lazy_function.cc#L1747)）。所以"wrapper 一定有引用集输入"对 closure 不成立；跨 zone 类型复用接线代码时要先查 `indices.inputs.reference_sets` 是否含对应 key。

**边界 7：wrapper 图与迭代图是两张图。** `ZoneBuildInfo.indices` 描述的是 wrapper 的静态接口；`LazyFunctionForRepeatZone` 首次执行时另建一张**迭代图**（`RepeatEvalStorage.graph`），并通过 `input_index_map/output_index_map` 做参数重映射——其中 iterations 输入被"吃掉"不进迭代图（[geometry_nodes_repeat_zone.cc · L367-L385](../../../source/blender/nodes/intern/geometry_nodes_repeat_zone.cc#L367)）。想当然地认为"wrapper 下标 == 迭代图下标"会在 `main_inputs_offset` / `body_inputs_offset`（L230-L231）处踩坑。这部分在 [04 章 / RepeatEvalStorage 与一次求值](../04-运行时机制/01-RepeatEvalStorage与一次求值.md) 展开。

## 7. 继续阅读

- 上一篇：[02-Repeat循环体函数构建详解](02-Repeat循环体函数构建详解.md)——本文 4.4 节只给了 body 构建的骨架，border link 与 usage 的细节在那篇。
- 下一篇：[04 章 / RepeatEvalStorage 与一次求值](../04-运行时机制/01-RepeatEvalStorage与一次求值.md)——wrapper 拿到 iterations 之后发生了什么。
- 本章导航：[README](README.md) · 系列总入口：[总入口](../README.md)。
- 关键源码索引：
  - [NOD_geometry_nodes_lazy_function.hh · L591-L678](../../../source/blender/nodes/NOD_geometry_nodes_lazy_function.hh#L591)——三个结构与 wrapper 相关声明；
  - [geometry_nodes_lazy_function.cc · L1692-L1798](../../../source/blender/nodes/intern/geometry_nodes_lazy_function.cc#L1692)——`ignore_zone_bsocket`、`initialize_zone_wrapper`、两个名字解析函数；
  - [geometry_nodes_lazy_function.cc · L2065-L2105](../../../source/blender/nodes/intern/geometry_nodes_lazy_function.cc#L2065)——构建顺序与分发；
  - [geometry_nodes_lazy_function.cc · L2280-L2393](../../../source/blender/nodes/intern/geometry_nodes_lazy_function.cc#L2280)——`build_zone_body_function`；
  - [geometry_nodes_lazy_function.cc · L2810-L2877](../../../source/blender/nodes/intern/geometry_nodes_lazy_function.cc#L2810)——`insert_child_zone_node`；
  - [geometry_nodes_repeat_zone.cc · L113-L137](../../../source/blender/nodes/intern/geometry_nodes_repeat_zone.cc#L113)——`LazyFunctionForRepeatZone` 构造；
  - [geometry_nodes_repeat_zone.cc · L195-L358](../../../source/blender/nodes/intern/geometry_nodes_repeat_zone.cc#L195)——迭代图接线；
  - [FN_lazy_function.hh · L61-L76](../../../source/blender/functions/FN_lazy_function.hh#L61)——`ValueUsage` 三态；
  - [BKE_node_tree_zones.hh · L23-L55](../../../source/blender/blenkernel/BKE_node_tree_zones.hh#L23)——`bNodeTreeZone`（`depth`、`border_links`、`child_zones` 的权威定义）。

*本文基于 Blender 5.4.0-alpha 源码撰写；若行号漂移，请以文中给出的符号名（`ZoneBuildInfo`、`initialize_zone_wrapper` 等）在仓库内搜索定位。*

