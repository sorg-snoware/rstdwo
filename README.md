# 信息技术 程序设计语言 Rust 编码规则（报批稿）

# Rust Coding Rules for Information Technology (Draft for Approval)

> **仓库目的 / Purpose**
>
> **身份说明 / Who we are**：本仓库由 **Snoware**（GitHub 组织 [`sorg-snoware`](https://github.com/sorg-snoware)）维护，Sal 负责整理与撰写。Snoware 是一个独立、非官方的民间团队，**不是起草组的官方渠道，也不代表任何机构**。我们的目的很直接：把散落的建议拉到这里，逐条核对并汇总成一份可递交的材料。
>
> **中文**：本仓库用于**收集并汇总建议**——对即将发布的 Rust 行业标准逐条修改优化，并在 **12 月 30 日** 整理成一份意见汇总递交（意见收集截止 **12 月 29 日**），同时公开一份汇总副本。更长远的目的，是促进 Rust 在中国的推广与应用。这是一份**中国行业标准报批稿，不是国际 RFC**。官方反馈渠道以电话联系为主，书面意见不易沉淀；这里补上一条可追溯、可汇总的路径，让更多一线开发者也能留下具体建议，而不只是既有专家或大厂。欢迎按条款号提出可读性问题、示例无法运行、术语不一致等具体意见。**如果贡献者愿意，我们会在意见稿上标注姓名，无论国籍；不愿署名则匿名处理。专门指向标准本身的问题请统一打 `std-issue` 标签，中文或英文都可以。**
>
> **English**: This repository is maintained by **Snoware** (GitHub organization [`sorg-snoware`](https://github.com/sorg-snoware)); Sal is the person compiling the repository and the write-up. Snoware is a small, independent, non-official group, **not an official channel of the drafting group and not representing any institution**. Our purpose is straightforward: pull scattered suggestions into one place, verify them clause by clause, and consolidate them into a submittable summary.
>
> **Purpose**: This repository exists to **gather and consolidate suggestions** on the upcoming Rust industry standard, turn that feedback into concrete revisions, consolidate comments received by **29 December**, submit a consolidated summary on **30 December 2026**, and publish a copy of that summary. The broader aim is to promote the adoption and use of Rust in China. This is **a Chinese industry-standard draft for approval — not an international RFC**. Where the official contact route is mainly by phone, written feedback is hard to accumulate; this repository adds a traceable, consolidatable path so more working developers can leave concrete comments, not only established experts or large companies. Please report issues by rule number: unclear wording, non-running examples, inconsistent terminology, and so on. **Contributors who wish to be credited will be named in the submitted summary, regardless of nationality; otherwise feedback will be handled anonymously. Tag issues about the standard itself `std-issue`; Chinese and English are both welcome.**

反馈入口 / Where to leave feedback: GitHub Issues（权威 / authoritative）— <https://github.com/sorg-snoware/rstdwo/issues>；Gitee（国内备份 / domestic backup）— <https://gitee.com/rustembed/rstdwo>（标签 / tag：`std-issue`）

---

## 中文说明

本目录存放从 PDF 转写出的 Markdown 文本，按章节拆分。正文逐字转写；PDF 水印 `std.miit.gov.cn`、页眉页脚与纯页码已去除；表格重排为 Markdown 表格，列表与代码围栏为格式美化。

- 仓库：GitHub 为权威源，Gitee 为国内备份
- 原件来源：工信部标准网站 `std.miit.gov.cn` 公开的报批稿；`source.pdf` 保留于本仓库仅用于核验对照，版权归原发布方
- 来源 PDF：`source.pdf`
- 英文全文翻译 PDF：`source.en.pdf`（英文 Markdown 源文件在 `en/`）
- 原始页面：60 页
- 章节清单：`manifest.sml`
- 切分：封面/目次/前言/引言独立；第 1～5 章合并为总则；第 15 章按 4 个小节拆分。

## English

This directory holds the Markdown transcription of the PDF, split by chapter. The body text is transcribed verbatim; the `std.miit.gov.cn` watermark, headers/footers and bare page numbers were removed. Tables were re-laid-out as Markdown tables; lists and code fences are presentation-only changes.

- Repository: GitHub is authoritative; Gitee is a domestic backup
- Source: the original is a draft for approval published on the MIIT standards site `std.miit.gov.cn`; `source.pdf` is kept in this repository for verification only, and copyright belongs to the original publisher
- Source PDF: `source.pdf`
- Full-text English translation PDF: `source.en.pdf` (English Markdown sources in `en/`)
- Original length: 60 pages
- Chapter manifest: `manifest.sml`
- Split: cover / table of contents / foreword / introduction are separate files; Chapters 1–5 are merged into one general file; Chapter 15 is split into four subfiles.

## 提交纪律 / Commit discipline

- 中文：提交信息一律用英文，且以 `(scope)` 开头。**`(std)` 专门表示与标准有关的事项**——规则正文、正例/反例、表格、标准译本内容，以及对应的 issue 和 commit。其他 scope：`docs`（仓库说明）、`fmt`（排版）、`en`（英文出版流程）、`meta`（仓库元数据）、`fix`（修复）、`chore`。历史提交不改写。
- English: Commit messages must be in English and start with a `(scope)`. **`(std)` is reserved for standard-related work** — rule text, examples, tables, translation of the standard, and the corresponding issues and commits. Other scopes: `docs`, `fmt`, `en`, `meta`, `fix`, `chore`. Existing history is not rewritten.

## 文件 / Files

| 文件 / File | 中文 | English | PDF 页 / Pages |
| --- | --- | --- | --- |
| `source.pdf` | 原始 PDF（中文） | Original PDF (Chinese) | 1-60 |
| `source.en.pdf` | 英文全文翻译 PDF | Full-text English translation PDF | 1-60 |
| [00-cover.md](00-cover.md) | 封面 | Cover | 1-3 |
| [00-toc.md](00-toc.md) | 目次 | Table of Contents | 3-5 |
| [00-foreword.md](00-foreword.md) | 前言 | Foreword | 5-7 |
| [00-introduction.md](00-introduction.md) | 引言 | Introduction | 7-9 |
| [01-general.md](01-general.md) | 1～5 总则 | Chapters 1–5: General | 9-10 |
| [06-identifier-naming.md](06-identifier-naming.md) | 6 标识符命名 | 6 Identifier Naming | 10-13 |
| [07-formatting-and-comments.md](07-formatting-and-comments.md) | 7 格式与注释 | 7 Formatting and Comments | 13-14 |
| [08-data-types.md](08-data-types.md) | 8 数据类型 | 8 Data Types | 14-19 |
| [09-expressions-and-flow-control.md](09-expressions-and-flow-control.md) | 9 表达式与流程控制 | 9 Expressions and Flow Control | 19-20 |
| [10-functions.md](10-functions.md) | 10 函数 | 10 Functions | 20-23 |
| [11-generics-and-traits.md](11-generics-and-traits.md) | 11 泛型与特型 | 11 Generics and Traits | 23-26 |
| [12-error-handling.md](12-error-handling.md) | 12 出错处理 | 12 Error Handling | 26-27 |
| [13-modules.md](13-modules.md) | 13 模块 | 13 Modules | 27-29 |
| [14-macros.md](14-macros.md) | 14 宏 | 14 Macros | 29-34 |
| [15-unsafe.md](15-unsafe.md) | 15 安全 — unsafe 关键字 | 15 Safety — `unsafe` Keyword | 34-40 |
| [15-ffi.md](15-ffi.md) | 15 安全 — 外部函数接口 | 15 Safety — Foreign Function Interface | 40-49 |
| [15-concurrency.md](15-concurrency.md) | 15 安全 — 并发与并行 | 15 Safety — Concurrency and Parallelism | 49-52 |
| [15-memory.md](15-memory.md) | 15 安全 — 内存与指针 | 15 Safety — Memory and Pointers | 52-60 |
| [16-references.md](16-references.md) | 参考文献 | References | 60 |
