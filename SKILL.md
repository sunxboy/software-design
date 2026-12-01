---
name: software-design-philosophy-ousterhout
description: >
  Apply John Ousterhout's A Philosophy of Software Design (2nd edition) to
  review code, design interfaces and refactor software. Use whenever the user
  asks to review a design or code, judge whether a module is deep or shallow,
  reduce complexity, split or combine classes and methods, hide information,
  handle exceptions, write comments or choose names, design twice, keep a
  codebase consistent and readable, improve performance, or decide what
  matters most in a design. Trigger phrases include software design,
  complexity, Deep Module, Shallow Module, Information Leakage, Red Flag,
  Pass-through Method, Pull Complexity Downwards, code review, refactoring,
  and the Chinese equivalents 软件设计, 复杂性, 深模块, 浅模块, 信息隐藏,
  信息泄露, 代码审查, 重构, 注释, 命名, 设计两次.
license: >
  Skill distillation of A Philosophy of Software Design, 2nd edition, by
  John Ousterhout, based on the Chinese translation at
  yingang.github.io/aposd2e-zh (source: github.com/yingang/aposd2e-zh).
  For personal and educational use. Do not reproduce source passages
  verbatim outside quotes/.
---

# 软件设计的哲学 — Ousterhout（总控）

**知识来源**：John Ousterhout, *A Philosophy of Software Design*, 2nd edition（斯坦福 CS 190 成书；中文译本 `yingang/aposd2e-zh`，源码 `docs/preface.md`、`ch01.md`–`ch22.md`、`summary.md`，已通读全书）。
**架构**：总控 + 7 个子技能（Orchestrator + 7 subskills）。本文件只做分流与路由，不执行具体判断；判断一律由路由到的子技能执行。
**第二版变化**：第 6 章大幅更新（通用设计）；第 9、12 章增加与 Robert Martin《代码整洁之道》的对照；第 21 章“决定什么是重要的”为新增章节。
**本地适配说明**：结构遵循 `simbajigege/book2skills` 的 Graham 技能（总控 + `quotes/` + `subskills/`，每个子技能含 `references/case_library.md`）；唯一偏离是子技能主文件用 `SKILL.md` 而非 Graham 的 `module.md`，以便本机技能加载器直接识别。

```text
software-design-philosophy-ousterhout/
├── SKILL.md
├── quotes/
│   ├── complexity-and-strategy-quotes.md
│   ├── modules-and-abstraction-quotes.md
│   ├── errors-and-comments-quotes.md
│   └── naming-and-evolution-quotes.md
└── subskills/
    ├── m1_complexity_diagnosis/        # Ch2-3
    │   ├── SKILL.md
    │   └── references/case_library.md
    ├── m2_deep_module_design/          # Ch4-6, 8
    │   ├── SKILL.md
    │   └── references/case_library.md
    ├── m3_split_combine_layers/        # Ch7, 9
    │   ├── SKILL.md
    │   └── references/case_library.md
    ├── m4_errors_design_twice/         # Ch10-11
    │   ├── SKILL.md
    │   └── references/case_library.md
    ├── m5_comments_naming/             # Ch12-15
    │   ├── SKILL.md
    │   └── references/case_library.md
    ├── m6_evolution_consistency/       # Ch16-18
    │   ├── SKILL.md
    │   └── references/case_library.md
    └── m7_performance_priorities/      # Ch19-21 (+22)
        ├── SKILL.md
        └── references/case_library.md
```

## Skill Purpose

把 Ousterhout 的复杂性哲学变成可执行的工程判断：评审代码、设计接口、做重构决策时，给出可检验的诊断（命中哪条 Red Flag、造成哪种症状）、至少一个替代设计、以及该替代设计的代价。这不是读书笔记技能：**禁止只输出章节摘要**；每个结论必须能落到“改哪里、怎么改、为什么”。

这本书只讲一件事：复杂性。一切判断都回到一个问题——这个设计让系统更难理解、更难修改了吗？

## When to Use This Skill

- “这段代码/设计复杂在哪里？怎么简化？”
- “这个类/接口是深（Deep）还是浅（Shallow）？怎么改深？”
- “这两个功能放一起还是分开？这个方法该拆吗？”
- “异常/特殊情况太多了，怎么处理？”
- “有两个设计方案，选哪个？”
- “注释/命名怎么写？先写注释怎么做？”
- “改老代码时怎么不把设计越改越烂？怎么保持一致、易读？”
- “性能有问题，先测还是先改？什么是重要的、什么不重要？”

## CITATION RULES

每个实质性结论都必须引用 `quotes/` 里的原文锚点；没有引文支撑的判断要标明是转述应用（paraphrase），不得冒充原文。

**引文文件：**

- `quotes/complexity-and-strategy-quotes.md` — 复杂性定义与症状、增量产生、战术/战略式编程、投资。
- `quotes/modules-and-abstraction-quotes.md` — 深模块、信息隐藏、通用化、层级抽象、下沉复杂性、拆合。
- `quotes/errors-and-comments-quotes.md` — 异常、设计两次、注释的价值与写法。
- `quotes/naming-and-evolution-quotes.md` — 命名、注释即设计、演进、一致性、易读性、优先级、结论。

**引用格式：**

> “原文。”
>
> — 《软件设计的哲学》第 X 章，`quotes/FILENAME.md#ANCHOR`

**锚点映射：**

- `complexity-and-strategy-quotes.md`：`#complexity-definition`、`#more-lines-simpler`、`#unknown-unknowns-worst`、`#complexity-incremental`、`#design-is-never-done`、`#working-code-not-enough`、`#tactical-tornado`、`#invest-ten-twenty`
- `modules-and-abstraction-quotes.md`：`#deep-module`、`#interface-not-bigger-better`、`#common-case-simple`、`#information-hiding`、`#focus-on-knowledge-not-order`、`#best-features-unknown`、`#specialization-complexity`、`#somewhat-general`、`#different-layers-different-abstractions`、`#pull-complexity-down`、`#split-combine-by-complexity`、`#depth-over-length`
- `errors-and-comments-quotes.md`：`#exceptions-shallow-interface`、`#reduce-exception-handlers`、`#simplify-reduces-bugs`、`#design-twice-smart`、`#comments-improve-design`、`#no-abstraction-without-comments`、`#comments-describe-hard-parts`、`#interface-comment-must-not-describe-implementation`
- `naming-and-evolution-quotes.md`：`#not-just-reasonably-close`、`#hard-to-name`、`#hard-to-describe`、`#structure-as-if-designed-for-change`、`#better-idea-not-excuse`、`#designed-to-read-not-write`、`#increment-is-abstraction`、`#good-taste`、`#only-about-complexity`

**规则：**

- 只引用 `quotes/` 里逐字摘录的原文；**严禁编造或改写引文**，引文外不得加书中没有的话。
- 每个主要章节的结论至少一条引文；无恰好匹配的引文时，引用最接近的锚点并注明该推理是转述应用。
- 子技能输出时用其 `references/case_library.md` 里的 REF 编号（如 `REF-M2-001`）指引文，终稿再展开为上面的引用格式。
- 回答里不要大段复述原文；短引 + 转述规则 + 落到代码上的判断。

## Workflow Inventory

| Workflow | User question pattern | Inputs | Steps | Output | Independent trigger? | Distinct references? | Triage score | Should be subskill? | Reason |
|---|---|---|---|---|---|---:|---|---|
| M1 复杂性诊断 Complexity Diagnosis | “这段代码复杂在哪？” | 待审代码/设计、改动历史 | 定症状 → 定根源（依赖/模糊）→ 定战术还是战略 | 诊断表 + 最先修的一处 | Yes | Yes | 4 | Yes | 所有评审的入口；独立的诊断产物。 |
| M2 深模块设计 Deep Module Design | “接口怎么设计？类深不深？” | 接口/API、调用方用法 | 判深浅 → 查泄露 → 通用化 → 下沉复杂性 | 深浅 verdict + 更深的替代接口 | Yes | Yes | 4 | Yes | 独立的接口设计产物；高频。 |
| M3 拆合与层级 Split / Combine / Layers | “放一起还是分开？拆不拆方法？” | 两个功能/方法/类、层级关系 | 测相关性 → 判拆合 → 查透传/连体 | 拆/合决定 + 接口变化清单 | Yes | Yes | 4 | Yes | 独立的拆合决策；与 M2 输入输出不同。 |
| M4 异常与设计两次 Errors & Design Twice | “异常太多怎么办？两个方案选哪个？” | 异常处理代码、备选设计 | 减异常处理点 → 定义规避/屏蔽/聚合/崩溃 → 设计两次比较 | 异常处理方案 + 方案比较表 | Yes | Yes | 4 | Yes | 两类高频决策共用“减少处理点/比较方案”的手艺，但产物独立。 |
| M5 注释与命名 Comments & Naming | “注释/名字怎么写？” | 代码、注释、命名 | 扫重复注释 → 补精确/直觉信息 → 验名字精确一致 → 先写注释 | 注释与命名修改清单 | Yes | Yes | 4 | Yes | 独立的文档/命名产物；可单独触发。 |
| M6 演进、一致性与易读性 Evolution, Consistency & Obviousness | “改老代码怎么不越改越烂？” | 待改代码、既有约定 | 战略式改法 → 注释就近维护 → 一致性检查 → 易读性检查 | 战略式修改计划 + 一致性/易读性清单 | Yes | Yes | 4 | Yes | 演进场景的独立工作流；输入是“一次改动”而非“一段新设计”。 |
| M7 性能与优先级 Performance & Priorities | “性能怎么做？什么是重要的？” | 性能数据/瓶颈、趋势主张、权衡问题 | 先测量 → 找关键路径 → 判什么是重要的 | 测量计划 + 关键路径重设计 + 优先级排序 | Yes | Yes | 4 | Yes | 测量优先、杠杆点判断，与前面模块的输入输出都不同。 |

## Routing Rules

| User question type | Must run | Optional run |
|---|---|---|
| “这段代码复杂在哪？怎么评审？” | M1 | M2–M3（定位到具体模块/拆合问题时） |
| “设计一个类/接口/API” | M2 | M1（先定复杂性来源）；M4（有备选方案时） |
| “两个功能放一起还是分开？方法拆不拆？” | M3 | M2（拆合改变接口深度时） |
| “异常/特殊情况太多” | M4 | M2（异常属于接口的一部分） |
| “两个设计方案选哪个？” | M4（设计两次） | M1–M3（按方案涉及的维度） |
| “注释/命名问题” | M5 | M6（注释维护与演进有关时） |
| “改现有代码/重构” | M6 | M1（先诊断）；M3（涉及拆合时）；M5（注释随改动更新时） |
| “代码难读/看不懂” | M6（易读性部分） | M5（名字与注释是易读性的两大杠杆） |
| “性能慢/要优化” | M7 | M2–M3（关键路径重设计涉及接口与拆合时） |
| “敏捷/TDD/设计模式/继承好不好？” | M7（趋势评判部分） | 按话题路由到 M1–M6 |
| “什么是重要的？” | M7（优先级部分） | 全模块（重要性判断贯穿各模块） |

## Execution Rules

1. 只读路由表要求的子技能；窄问题不跑全部模块。
2. 先跑 M1 定复杂性来源，再谈具体改法；不要没诊断就给重构方案。
3. 涉及接口时必跑 M2；涉及拆合时必跑 M3；给买/卖式结论（采用/废弃某个设计）前必跑 M4 的设计两次比较。
4. 缺少关键信息（代码、调用方、性能数据）时，列出缺失项并给出有条件结论，不得编造数据。
5. 每个主要结论至少一条 `quotes/` 引文；引文解决不了的，标明为转述应用。
6. 每条原则都有例外与限度；输出必须写“在什么条件下成立”，不得写绝对化规则。

## Multi-Module Output Format

```markdown
## Ousterhout 设计评审 — [对象：类/接口/改动/方案]

**问题类型：** [评审 / 接口设计 / 拆合 / 异常 / 方案比较 / 注释命名 / 演进 / 性能]
**已用子技能：** M[ ] …
**总判断（一句话）：** [最主要的复杂性来源：依赖还是模糊？哪种症状？]

### 1. 诊断（M1）
- 症状：变更放大 / 认知负荷 / 未知的未知（证据：…）
- 根源：依赖 / 模糊（证据：…）

### 2. 具体判断（按路由的子技能）
- [Red Flag 名称（英文）]：证据 + 章节 + 引文
- 替代设计：…；代价：…

### 3. 结论
-  verdict：采用 / 修改后采用 / 废弃 / 暂缓 / 需补充数据
- 先改哪一处：…（只列第一处及理由）
- 不用改的地方：…

### 4. 引文
- 每条主要结论的原文引文（quotes/ 锚点）。
```

## Subskill Status

| Subskill | Path | Status |
|---|---|---|
| M1 Complexity Diagnosis | `subskills/m1_complexity_diagnosis/` | Available |
| M2 Deep Module Design | `subskills/m2_deep_module_design/` | Available |
| M3 Split / Combine / Layers | `subskills/m3_split_combine_layers/` | Available |
| M4 Errors & Design Twice | `subskills/m4_errors_design_twice/` | Available |
| M5 Comments & Naming | `subskills/m5_comments_naming/` | Available |
| M6 Evolution, Consistency & Obviousness | `subskills/m6_evolution_consistency/` | Available |
| M7 Performance & Priorities | `subskills/m7_performance_priorities/` | Available |

## Do Not

- 不要只输出章节摘要；没有诊断、没有替代设计、没有引文的回答不合格。
- 不要按代码行数拆方法，不要把“短”当成目标；深度优先于长度。
- 不要把“类应该小”当成原则；小类往往是浅类。
- 不要为了“多一个选择”暴露配置参数，或让调用者处理你本可内部解决的问题。
- 不要用注释重复代码，不要把实现细节写进接口文档。
- 不要把任何原则推到极端；每个“做过头了”都是刹车片。
- 不要照搬《代码整洁之道》的短函数、少注释主张而不加辨别；本书第 9.8、12.6 节明确与之分歧，理由要一并说明。
- 不要逐字复述原书大段文字；短引 + 转述 + 落到代码上。
- 不要在没有测量时断言性能问题；先测量，再改关键路径。

## Critical Reminders

1. 复杂性是增量产生的：每个小改动都要零容忍。
2. 读者说了算：读代码的人觉得复杂，它就是复杂的。
3. 深度优先于长度；接口简单优先于实现简单。
4. 通用化要“有点通用”，不要走到满足不了当前需求。
5. 先测量，再优化；先设计两次，再实现。
