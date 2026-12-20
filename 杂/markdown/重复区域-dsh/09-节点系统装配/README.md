# 09-节点系统装配

<div style="font-family:'Segoe UI','Microsoft YaHei',system-ui,-apple-system,sans-serif;display:flex;flex-wrap:wrap;align-items:center;gap:8px;margin:16px 0 20px;padding:10px 14px;background:#F8FAFC;border:1px solid #E2E8F0;border-radius:12px">
<span style="font-size:11px;font-weight:700;letter-spacing:.1em;color:#64748B;margin-right:2px">导航</span>
<a href="../README.md" style="font-size:13px;color:#334155;background:#F1F5F9;border:1px solid #E2E8F0;border-radius:999px;padding:3px 12px;text-decoration:none;white-space:nowrap">总入口</a>
<a href="../08-窗口系统与核心类型/README.md" style="font-size:13px;color:#2563EB;background:#EFF6FF;border:1px solid #BFDBFE;border-radius:999px;padding:3px 12px;text-decoration:none;white-space:nowrap">‹ 08-窗口系统与核心类型</a>
<a href="../90-实现依赖专题/README.md" style="font-size:13px;color:#7C3AED;background:#F5F3FF;border:1px solid #DDD6FE;border-radius:999px;padding:3px 12px;text-decoration:none;white-space:nowrap">90-实现依赖专题 ›</a>
</div>

本章回答：**Blender 那 700 多个节点类型是怎么被"装"进去的，以及为什么不同的注册表选了不同的容器。**

前面 08 章讲了 `CPPType`（类型层）的注册。本章讲 `bNodeType`（节点层）的注册——
两者是不同层次，但用的是同一套「显式 init + 全局表」的模式。

## 阅读顺序

- [09-01 节点类型注册表与容器选择](01-节点类型注册表与容器选择.md)
- [09-02 为什么自研容器（附实测）](02-为什么自研容器.md)

## 本章问题

- `node_system_init()` 为什么只有一层转发？真正的装配在哪？
- 三个 `register_*_nodes()` 在源码里搜不到定义，它们从哪来？
- `NOD_REGISTER_NODE` 宏到底做了什么？为什么要绕这一圈？
- `get_node_type_map()` 名字里有 `map`，为什么实际用的是 `CustomIDVectorSet`？
- `CustomIDVectorSet` / `CustomIDHash` / `CustomIDEqual` 是什么，为什么需要"异构查找"？
- 为什么区域类型（`bNodeZoneType`）只用 plain `Vector`？
- 为什么 `node_system_exit()` 清了四张表，却不清 `zone_types`？
- 函数内 `static` 和文件作用域 `static` 差在哪，为什么 Blender 偏爱前者？
- **BLI 容器比 `std::` 快多少倍？有没有反例？**
- **`UString` 为什么按值返回却零成本？**

## 本章要建立的三个心智模型

1. **注册表 = 全局容器 + 确定性初始化顺序**。不用静态构造（跨 TU 顺序未定义），
   一律用「函数内 `static` + 显式 `init()` 调用链」。
2. **容器选择由访问模式决定，不由"数据结构名字"决定**。需要字符串查 + 遍历 → `CustomIDVectorSet`；
   只查不遍历 → `Map`；量小无字符串查 → `Vector`。
3. **代码生成是为了对抗"静默失效"**。手写 300 行注册调用，漏一行不报错、只让节点消失；
   用宏标记 + 构建期扫描，把"忘记"变成不可能。

```mermaid
%%{init: {"theme":"base","themeVariables":{"fontFamily":"\"Segoe UI\",\"Microsoft YaHei\",sans-serif","fontSize":"15px","lineColor":"#94A3B8","edgeLabelBackground":"#FFFFFF","clusterBkg":"#F8FAFC","clusterBorder":"#CBD5E1"},"flowchart":{"htmlLabels":false,"curve":"basis","nodeSpacing":52,"rankSpacing":64,"padding":14,"diagramPadding":16,"useMaxWidth":true},"sequence":{"useMaxWidth":true,"wrap":true,"mirrorActors":false,"messageMargin":36}}}%%
flowchart TB
  E["09-节点系统装配"]:::input
  A["装配入口<br/>init 链与 14 个子步骤"]:::abstraction
  B["代码生成<br/>宏标记 + Python 扫描"]:::compute
  C["容器选择<br/>访问模式决定结构"]:::data
  D["生命周期<br/>谁清谁不清，为什么"]:::result
  E -->|"先看全链"| A
  A -->|"发现三个函数是生成的"| B
  B -->|"生成的目标是注册表"| C
  C -->|"注册表需要清理"| D
  classDef input fill:#DBEAFE,stroke:#2563EB,color:#172554,stroke-width:2px;
  classDef data fill:#CFFAFE,stroke:#0891B2,color:#164E63,stroke-width:2px;
  classDef abstraction fill:#EDE9FE,stroke:#7C3AED,color:#3B0764,stroke-width:2px;
  classDef compute fill:#FEF3C7,stroke:#D97706,color:#78350F,stroke-width:2px;
  classDef result fill:#DCFCE7,stroke:#16A34A,color:#14532D,stroke-width:2px;
  classDef error fill:#FEE2E2,stroke:#DC2626,color:#7F1D1D,stroke-width:2px;
```

<div style="font-family:'Segoe UI','Microsoft YaHei',system-ui,-apple-system,sans-serif;margin:38px 0 4px;padding:13px 16px;background:#F8FAFC;border:1px solid #E2E8F0;border-radius:12px;display:flex;flex-wrap:wrap;align-items:center;gap:8px">
<span style="font-size:11px;font-weight:700;letter-spacing:.1em;color:#64748B;margin-right:2px">继续阅读</span>
<a href="./01-节点类型注册表与容器选择.md" style="font-size:13px;color:#7C3AED;background:#F5F3FF;border:1px solid #DDD6FE;border-radius:999px;padding:3px 12px;text-decoration:none;white-space:nowrap">节点类型注册表与容器选择 ›</a>
<span style="font-size:13px;color:#334155;background:#F1F5F9;border:1px solid #E2E8F0;border-radius:999px;padding:3px 12px;text-decoration:none;white-space:nowrap">回到顶部</span>
</div>
