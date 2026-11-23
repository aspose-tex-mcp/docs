---
translation: true
template: /templates/_template-java.md
linktitle: AMS的乳胶包装
title: 用AMS的乳胶包装建造数学 | Aspose.TeX 教程
weight: 40
url: /java/what-is-ams-latex/
keywords: AMS-LATEX，AMS乳胶，乳胶数学，乳胶配方，乳胶AMS，乳胶方程，乳胶数学表达式
description: 本文阐明了AMS-LATEX的内容，并简要说明何时使用AMS提供的软件包。
lastmod: "2026-11-23"
---

{{<section overview>}}


## 什么是 *ams *-latex

基础 LaTeX 拥有相当广泛的功能，可以在简单的文档中排版数学内容。但是，当经常使用复杂的显示公式或更高级的数学结构时，您可能需要更多功能。您可以定义新的 LaTeX 控制结构（命令和环境）来简化公式的输入，但基本上不应该这样做。美国数学学会 (AMS) 提供的 `amsmath` 包可以让您的排版过程更轻松、更一致。实际上，它是 AMS-LATEX 的核心包。本章的内容主要介绍这个包。

## 使用 AMS 的 LaTeX 宏包（AMS-LaTeX）构建数学公式

虽然标准 LaTeX 能够有效处理简单的数学表达式，但复杂的科学文档通常需要多行公式对齐、结构化矩阵、专用运算符以及扩展符号集。AMS-LaTeX 由美国数学学会（American Mathematical Society，AMS）开发，提供了一套标准化的宏包集合，主要包括 `amsmath`、`amssymb` 和 `amsfonts`。这些宏包消除了为特定需求创建自定义宏的必要性，并确保数学排版的一致性和出版级质量。

在 Aspose.TeX for Java 中，核心 AMS-LaTeX 宏包直接集成到 Object TeX 引擎中，使您能够在 Java 应用程序中编译高级数学符号和公式，而无需安装外部 TeX 发行版或管理第三方宏包依赖项。

### 为什么选择 AMS-LaTeX 而不是 LaTeX 的标准数学功能？

LaTeX 的标准数学显示环境（例如 `eqnarray`）在关系运算符周围的水平间距处理方面缺乏一致性，并且对换行的控制能力有限。通过加载 `\usepackage{amsmath}` 和 `\usepackage{amssymb}`，可以借助以下功能扩展数学排版能力：

- 语义化公式环境（`align, gather, multline, split`），支持自动列对齐和灵活的标签编号。

- 专用矩阵环境（`pmatrix, bmatrix, vmatrix, smallmatrix`），无需手动指定定界符和列格式。

- 复合式和可扩展结构，支持多行下标、堆叠重音符号、带标签的水平箭头以及模运算符号表示法。

- 扩展的数学字体系列和符号目录，包括 Blackboard Bold（`\mathbb`）、Fraktur（`\mathfrak`），以及数百种二元关系符号、运算符和箭头。

### 本章涵盖的核心主题

本节中的指南将介绍 AMS-LaTeX 的架构，并详细讲解其公式结构、布局控制、数学字体和符号集：

- 基础知识和公式结构

- 复合符号、文本和精细布局控制

- 数学字体和符号参考