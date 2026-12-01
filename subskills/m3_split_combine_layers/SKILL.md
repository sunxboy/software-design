---
name: m3-split-combine-layers
description: >
  Decide together versus separate Ousterhout-style: judge whether two
  functions, methods, classes or layers should be combined or split, detect
  Pass-through Methods, Pass-through Variables, Decorator bloat and
  Conjoined Methods. Use when the user asks whether to split or combine,
  whether a method is too long, or whether two layers do the same thing.
  Part of software-design-philosophy-ousterhout; run standalone or via the
  master SKILL.md router.
---

# M3 — 拆合与层级 Split / Combine / Layers（第 7、9 章）

**知识来源**：《软件设计的哲学》第 7、9 章。**引文库**：`../../quotes/modules-and-abstraction-quotes.md`。**引用映射**：`references/case_library.md`。
**独立使用**：可独立运行，也可作为总控 `../../SKILL.md` 的路由结果。

## When to Use

- “这两个功能放一起还是分开？”
- “这个方法太长了，该拆吗？”
- “这两层是不是在做同一件事？”
- “装饰器/包装类是不是太多了？”

## Inputs

- 两个待判定的代码段（功能、方法、类、服务）及其调用方。
- 它们共享什么信息、是否总是一起被用、能否独立理解。
- 层级关系：谁调谁、签名是否相同、中间层做了什么。

## Outputs

- 拆/合决定：Combine / Separate + 理由 + 接口变化清单。
- 透传与连体诊断：Pass-through Method / Pass-through Variable / Conjoined Methods 命中与否。
- 方法拆分决定：抽子任务 / 拆成两个独立方法 / 不拆。

## Execution Flow

### Step 1：测相关性（四信号）

两段代码相关的信号：共享信息；总是被一起使用（且是双向的——磁盘缓存总用哈希表，但哈希表不总用磁盘缓存，所以分开）；概念上重叠（有个更高层的简单类别能同时盖住两者）；不看一段就很难理解另一段。

**细分代价提醒**：组件越多越难追踪、接口越多；要写管理多个对象的额外代码；组件离得越远越难同时看到、越难发现依赖；还可能重复。

### Step 2：该合的三条理由（满足一条即可考虑合）

1. **共享信息就合**：如 HTTP 读请求与解析请求——不解析就不知道请求在哪结束，两个类都懂同一格式。
2. **合起来能简化接口**：中间接口消失；还能自动做掉一些事，让大多数用户根本不用知道它存在。
3. **合起来能消除重复**：重复代码抽成一个方法（长重复、签名简单时最值）；或重构执行流让重复只执行一次。

### Step 3：该分的两条理由

1. **分离通用代码和专用代码**：通用机制只提供通用机制，专用代码放进与特定用途相关的模块。
2. **方法拆分只在产生更清晰抽象时做**（见 Step 5）。

### Step 4：查层级问题

| Red Flag | 判断 | 修复 |
|---|---|---|
| Pass-through Method 透传方法 | 除了调一个签名相同的方法外几乎不做事 | 让调用者直接调下层；或重分职责；或合并 |
| Pass-through Variable 透传变量 | 变量沿一长串方法向下传，只有最底层用 | 共享对象 / Context 对象（首选）；全局变量是下策 |
| Decorator 装饰器泛滥 | 每个小功能一个包装类，大量透传方法 | 功能并进基础类 / 并进用例 / 并进已有装饰器 / 做成独立类 |
| 不同层级相同抽象 | 相邻两层抽象相似 | 引用 `REF-M3-001`：这是分解出问题的信号 |

**例外**：分发器（Dispatcher）不是透传——它按参数从几个方法里挑一个，做了有用的选择工作。同一接口的不同实现（磁盘驱动）也不是透传——用过一个就会用其他的。让接口简单比让实现简单更重要（引用 `REF-M3-004`），常见情况要尽可能简单（引用 `REF-M3-005`），这两条是判断透传值不值得的标尺。

**Context 对象**：把全局状态放进一个对象，每个系统实例一个；主要对象持有引用，创建新对象时传过去。缺点：变量为什么存在、在哪用都不明显，容易变大杂烩；最好让里面的变量不可变。

### Step 5：方法拆分决定

长方法本身不是罪。先问：拆完是否产生更清晰的抽象？

| 拆法 | 适用条件 | 危险信号 |
|---|---|---|
| 抽子任务 | 子任务与父方法其余部分完全可分；读子方法不用懂父方法，读父方法不用懂子方法实现；子任务通用，别的父方法也能用 | 拆完要在父子之间来回跳才能看懂 = Conjoined Methods 连体方法，拆错了 |
| 拆成两个独立方法 | 原方法接口太复杂、做了几件不密切相关的事；拆完每个接口都更简单；多数调用者只调其中一个 | 调用者必须两个都调、还要在中间传状态，拆错了 |
| 不拆 | 五个各 20 行、相对独立的代码块顺序组成，一次读一块就能懂；或块之间交互复杂，放一起更重要 | 不要为了长度拆；深度比长度更重要（引用 `REF-M3-003`） |

**总原则**：拆合决定基于复杂性——选信息隐藏最好、依赖最少、接口最深的结构（引用 `REF-M3-002`）。

## Output Format

```markdown
## M3 拆合决定 — [对象 A] vs [对象 B]

**相关性：** 共享信息… / 总是一起用… / 概念重叠… / 可独立理解…
**决定：** Combine / Separate（理由：…）
**层级诊断：** Pass-through Method 是/否 / Pass-through Variable 是/否 / Conjoined Methods 是/否
**接口变化：** 合并后消失的接口… / 拆分后新增的接口… / 调用方要改…
**引文：** REF-M3-…
```

## Do Not

- 不要按长度拆方法；不要把“短”当成目标。
- 不要为每个小功能建一个装饰器/包装类。
- 不要把“调用者必须两个都调”的拆分当成好拆分。
- 不要忽略细分代价：接口、管理工作、距离、重复。
