# 模块与抽象 — 原文引述库

逐字摘自 John Ousterhout《软件设计的哲学》第二版中文译本（`yingang/aposd2e-zh`，`docs/ch04.md`–`ch09.md`）。每条只引一至两句原文，不改写、不编造。

引用格式：

> “原文。”
>
> — 《软件设计的哲学》第 X 章，`quotes/modules-and-abstraction-quotes.md#anchor`

---

## deep-module

> “最好的模块是那些提供强大功能但具有简单接口的模块。我用“深”一词来描述这样的模块。”

（第 4 章 §4.4 深模块，`docs/ch04.md`）

---

## interface-not-bigger-better

> “接口是个好东西，但更多或更大的接口不一定更好！”

（第 4 章 §4.4，`docs/ch04.md`）

---

## common-case-simple

> “设计接口时应该使常见情况尽可能简单。”

（第 4 章 §4.7 示例：Java 和 Unix I/O，`docs/ch04.md`）

---

## information-hiding

> “基本思想是每个模块应封装一些知识，这些知识代表设计决策。”

（第 5 章 §5.1 信息隐藏，`docs/ch05.md`）

---

## focus-on-knowledge-not-order

> “在设计模块时，应专注于执行每个任务所需的知识，而不是任务的执行顺序。”

（第 5 章 §5.3 时间顺序分解，`docs/ch05.md`）

---

## best-features-unknown

> “最好的功能是那些你甚至不知道它们存在的功能。”

（第 5 章 §5.7 示例：HTTP 响应中的默认值，`docs/ch05.md`）

---

## specialization-complexity

> “我不断地发现，专用化会导致复杂性；我现在认为，过于专用化可能是软件中最大的复杂性来源。相反，通用的代码更简单、更整洁，也更容易理解。”

（第 6 章，`docs/ch06.md`）

---

## somewhat-general

> “以我的经验，最有效的办法是以有点通用的方式实现新模块。”

（第 6 章 §6.1 使类的接口足够通用，`docs/ch06.md`）

---

## different-layers-different-abstractions

> “如果系统中包含的相邻层级具有相似的抽象，则这是一个危险信号，表明类的分解存在问题。”

（第 7 章，`docs/ch07.md`）

---

## pull-complexity-down

> “让模块的接口简单比让其实现简单更为重要。”

（第 8 章，`docs/ch08.md`）

---

## split-combine-by-complexity

> “拆分或组合模块的决定应基于复杂性。请选择一种可以提供最好的信息隐藏、最少的依赖关系和最深的接口的结构。”

（第 9 章 §9.9 结论，`docs/ch09.md`）

---

## depth-over-length

> “深度比长度更重要：首先使函数变深，然后尝试使它们足够短，以便易于阅读。不要为了长度而牺牲深度。”

（第 9 章 §9.8 不同的观点：整洁的代码，`docs/ch09.md`）
