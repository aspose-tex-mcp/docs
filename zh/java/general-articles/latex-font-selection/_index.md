---
translation: true
template: /templates/_template-java.md
linktitle: 字体选择方案
title: LaTeX 字体选择方案 | Aspose.TeX 教程
weight: 60
url: /java/latex-font-selection/
keywords: latex、latex 字体、latex 字体选择、nfss
description: 本文简要描述了在处理文档时使用 LaTeX 字体的方式，并提及了 TeX 字体度量和字符形状。
lastmod: "2026-11-23"
---

{{<section overview>}}


在处理源文档时，LaTeX 排版系统对所使用的字体了解不多。它仅计算字符的位置，而无需了解形状。它所需的最关键信息是字符的 *黑盒*，即由宽度、高度和深度定义。这些尺寸存储在每种字体对应的名为 TeX 字体度量 (`.tfm`) 文件的独立外部文件中。

字符形状随后发挥作用。如果 LaTeX 系统生成 `.dvi` 文件，*驱动程序* 会将 `.dvi` 文件中的字符定位数据与 `.pk` 文件中的字符形状信息或轮廓描述（例如 PostScript）相结合，以在输出介质上生成字符图像。然而，其他 LaTeX 系统如 **PDF TeX** 或 **VTEX** 会跳过 `.dvi` 文件的生成，而是直接生成 **PDF** 或 **PostScript** 输出。在这种情况下，字符形状会在相应的格式化程序生成最终输出时嵌入。

## LaTeX 字体选择方案

LaTeX 通过新字体选择方案（New Font Selection Scheme，NFSS）将逻辑排版与底层字体文件分离。LaTeX 不会在文档中直接硬编码特定的字体文件名，而是使用五个独立属性来描述每种字体——编码、字体族、字重系列、字体形状和字号，并在编译时将这些属性组合映射到外部字体度量数据（`.tfm` 文件）和字形轮廓。在 Aspose.TeX for Java 中，Object TeX 引擎使用 Java 原生实现了这一标准选择架构，使您无需安装外部 TeX 发行版，即可切换字体、配置自定义字体包并解析编码。

### NFSS 如何解析字体

在排版文本或数学表达式时，LaTeX 会分两个阶段评估当前的属性状态：

- 高级逻辑命令（例如 `\textrm`、`\textbf`、`\textit` 或 `\large`）每次只修改一个字体属性，同时保留其他属性不变。例如，可以将常规字重切换为粗体，而不影响当前使用的字体族或磅值大小。

- 底层选择表通过字体定义（Font Definition，`.fd`）文件，将最终得到的五个属性组合映射到具体的外部字体。每次触发 `\selectfont` 时，系统都会将相应的 `.tfm` 度量数据加载到内存中。

### 本章涵盖的核心主题

本节中的指南从高级文本格式化命令逐步深入到 NFSS 的底层内部机制、自定义字体安装以及字符编码模型：

基础知识和属性

- 输入和输出 — 介绍 LaTeX 如何处理源代码中的字符编码，以及如何在编译期间将内部字形索引映射到输出字体编码。

- 字体特征 — 定义 NFSS 的五个相互独立的字体属性（编码、字体族、字重系列、字体形状和字号），并说明它们如何协同作用以确定特定字体。

标准文档排版

- LaTeX 文本字体 — 介绍用于在文档正文中切换字体族（`\textrm, \textsf, \texttt`）、字重系列（`\textbf, \textmd`）、字体形状（`\textit, \textsc, \textsl`）和相对字号的高级命令与声明。

- LaTeX 标准字体 — 详细介绍默认的 Computer Modern 字体族、标准字体包以及开箱即用的字号缩放规则。

底层控制与自定义

- 底层接口 — 介绍直接的 NFSS 基本命令（`\fontencoding, \fontfamily, \fontseries, \fontshape, \fontsize, \selectfont`），用于在宏和软件包中以编程方式切换字体。

- 如何设置新字体 — 逐步介绍如何注册外部字体、编写字体定义（`OT1, T1, TS1` 以及数学编码），并介绍在不同字体编码之间如何实现字形替换和重音符号构造。