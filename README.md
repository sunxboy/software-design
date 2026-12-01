# 软件设计的哲学 — Ousterhout

用 John Ousterhout《软件设计的哲学》（第二版）做代码评审、接口设计与重构判断的 Agent Skill。

- **来源**：John Ousterhout, *A Philosophy of Software Design*, 2nd edition；中文译本 https://yingang.github.io/aposd2e-zh/（源码 https://github.com/yingang/aposd2e-zh，已通读 `preface.md`、`ch01.md`–`ch22.md`、`summary.md`）。
- **方法**：`skill-creator`（`simbajigege/book2skills` 自带元技能）+ `book2skills` 架构规范，对标成熟技能 `intelligent-investor-graham`（总控 + `quotes/` + 7 个子技能）。
- **三原则**：Actionable（判断框架、检查清单、反模式诊断，禁止章节摘要）、Verifiable（每条核心规则标注章节，`quotes/` 逐字引文 + 锚点，严禁编造改写）、Modular（先 Workflow Inventory 分流，再拆子技能）。

## 结构

```text
software-design-philosophy-ousterhout/
├── SKILL.md                          # 总控路由、触发场景、Workflow Inventory、Routing Rules、Citation Rules
├── quotes/                           # 原文引述库（逐字摘自 docs/*.md，带锚点与章节号）
│   ├── complexity-and-strategy-quotes.md
│   ├── modules-and-abstraction-quotes.md
│   ├── errors-and-comments-quotes.md
│   └── naming-and-evolution-quotes.md
└── subskills/                        # 7 个可执行子技能，各含 SKILL.md + references/case_library.md
    ├── m1_complexity_diagnosis/      # Ch2-3 复杂性诊断
    ├── m2_deep_module_design/        # Ch4-6, 8 深模块设计
    ├── m3_split_combine_layers/      # Ch7, 9 拆合与层级
    ├── m4_errors_design_twice/       # Ch10-11 异常与设计两次
    ├── m5_comments_naming/           # Ch12-15 注释与命名
    ├── m6_evolution_consistency/     # Ch16-18 演进、一致性与易读性
    └── m7_performance_priorities/    # Ch19-21 (+22) 性能与优先级
```

本地适配：子技能主文件用 `SKILL.md`（而非 Graham 的 `module.md`），以便本机技能加载器直接识别；其余结构与 Graham 技能一致。

## 用法

- 评审代码/设计：总控先跑 M1 定复杂性来源，再按路由跑 M2–M7。
- 设计接口：跑 M2；有备选方案时加 M4 的设计两次比较。
- 只问注释/命名：直接跑 M5；只问性能：直接跑 M7（先测量）。

## 引用规则

实质性结论必须引用 `quotes/` 原文锚点；无恰好引文时引用最接近锚点并注明为转述应用；严禁编造或改写引文。
