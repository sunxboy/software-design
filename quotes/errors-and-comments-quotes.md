# 错误与注释 — 原文引述库

逐字摘自 John Ousterhout《软件设计的哲学》第二版中文译本（`yingang/aposd2e-zh`，`docs/ch10.md`–`ch13.md`）。每条只引一至两句原文，不改写、不编造。

引用格式：

> “原文。”
>
> — 《软件设计的哲学》第 X 章，`quotes/errors-and-comments-quotes.md#anchor`

---

## exceptions-shallow-interface

> “具有大量异常的类具有复杂的接口，并且比具有较少异常的类浅。”

（第 10 章 §10.2 异常过多，`docs/ch10.md`）

---

## reduce-exception-handlers

> “抛出异常很容易，处理它们很困难。因此，异常的复杂性来自异常处理代码。减少由异常处理引起的复杂性破坏的最佳方法是减少必须处理异常的位置的数量。”

（第 10 章 §10.2，`docs/ch10.md`）

---

## simplify-reduces-bugs

> “总体而言，减少代码缺陷的最好方法是简化软件。”

（第 10 章 §10.5 示例：Java 中的 substring 方法，`docs/ch10.md`）

---

## design-twice-smart

> “如果你想获得非常好的结果，那么无论你多么聪明，都必须考虑第二种可能性，或者第三种可能性。”

（第 11 章 设计两次，`docs/ch11.md`）

---

## comments-improve-design

> “编写注释的过程（如果正确完成）实际上会改善系统的设计。”

（第 12 章 不写注释的四个借口，`docs/ch12.md`）

---

## no-abstraction-without-comments

> “如果用户必须阅读方法的代码才能使用它，那就没有任何抽象可言。”

（第 12 章 §12.1 好的代码是自解释的，`docs/ch12.md`）

---

## comments-describe-hard-parts

> “注释应该描述代码中难以理解的内容。”

（第 13 章，`docs/ch13.md`）

---

## interface-comment-must-not-describe-implementation

> “如果接口注释也必须描述实现，则该类或方法是浅的。”

（第 13 章 §13.5 接口文档，`docs/ch13.md`）
