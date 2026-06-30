<h1 align="center">HUST Graduate Literature Review Report Template</h1>
<p align="center"><b>华中科技大学研究生文献综述报告 LaTeX 模板</b></p>

<p align="center">
  <a href="#english">English</a> ·
  <a href="#中文">中文</a>
</p>

<p align="center">
  <img alt="LaTeX" src="https://img.shields.io/badge/LaTeX-XeLaTeX-008080">
  <img alt="Overleaf" src="https://img.shields.io/badge/Overleaf-ready-47A141">
  <img alt="Language" src="https://img.shields.io/badge/Language-中文%20%7C%20English-blue">
  <img alt="License" src="https://img.shields.io/badge/License-MIT-lightgrey">
</p>

<p align="center">
  An unofficial, clean, Overleaf-ready LaTeX template for HUST graduate literature review reports.<br>
  一套非官方、整洁、可直接上传 Overleaf 编译的华中科技大学研究生文献综述报告模板。
</p>

---

<a id="english"></a>

## English

[切换到中文](#中文)

### What This Is

This repository provides a LaTeX template for the **Huazhong University of Science and Technology (HUST) graduate literature review report**. It follows the official Word template structure and keeps the layout close to the HUST graduate school form:

| Page | Content |
|------|---------|
| Cover | HUST title image, report title, topic, student information fields |
| Form notes | Official-style filling instructions |
| Body | Notes, title, abstract, keywords, four literature-review sections |
| Last page | Signature lines and date |

The template is designed for **XeLaTeX** and works with free TeX Live / Overleaf fonts, so no local commercial fonts are required.

### Quick Start on Overleaf

1. Download [`Literature_Review_Report_Overleaf.zip`](Literature_Review_Report_Overleaf.zip).
2. Open Overleaf and choose **New Project → Upload Project**.
3. Upload the zip file.
4. In **Menu → Compiler**, choose **XeLaTeX**.
5. Set the main document to `Literature_Review_Report.tex`.
6. Recompile. If you use references, compile in this order: XeLaTeX → BibTeX → XeLaTeX → XeLaTeX.

### Local Compilation

From the `template/` directory:

```bash
xelatex Literature_Review_Report
bibtex  Literature_Review_Report
xelatex Literature_Review_Report
xelatex Literature_Review_Report
```

### Repository Layout

| Path | Description |
|------|-------------|
| `template/Literature_Review_Report.tex` | Main file: student info, body skeleton, references |
| `template/Literature_Review_Report.cls` | Document class and page layout |
| `template/Literature_Review_Report.bib` | Placeholder BibTeX library |
| `template/Literature_Review_Report.bst` | Bibliography style |
| `template/hust-title-clean.png` | HUST calligraphic title image used on the cover |
| `Literature_Review_Report_Overleaf.zip` | Ready-to-upload Overleaf package |

### How to Fill It In

Edit only the content blocks you need:

```latex
\title{XXX（题目）}
\stunum{}
\author{}
\major{}
\instructor{}
\school{}
```

Then replace the blue instructional text in the body with your own literature review. References should be written in `Literature_Review_Report.bib` and cited with `\cite{key}`.

### Notes

- Use **XeLaTeX**, not pdfLaTeX.
- Keep `.cls`, `.bst`, and the cover image unless you know exactly what you are changing.
- This is an unofficial template. Final submission requirements should follow your school or department's latest official rules.

---

<a id="中文"></a>

## 中文

[Switch to English](#english)

### 这是什么

本仓库提供一套 **华中科技大学研究生文献综述报告** LaTeX 模板。模板结构参考学校提供的 Word 版文献综述报告表格，并尽量保持研究生院表格风格：

| 页面 | 内容 |
|------|------|
| 封面 | 校名字图、报告标题、题目、学生信息栏 |
| 填表说明 | 官方风格的填表注意事项 |
| 正文 | 说明文字、题目、摘要、关键词、四个文献综述章节 |
| 末页 | 研究生、导师、院系领导签字栏和日期 |

模板使用 **XeLaTeX** 编译，字体采用 TeX Live / Overleaf 可用的免费字体，不需要额外上传商业字体。

### Overleaf 快速使用

1. 下载 [`Literature_Review_Report_Overleaf.zip`](Literature_Review_Report_Overleaf.zip)。
2. 打开 Overleaf，选择 **New Project → Upload Project**。
3. 上传这个 zip 文件。
4. 在 **Menu → Compiler** 中选择 **XeLaTeX**。
5. 将主文件设为 `Literature_Review_Report.tex`。
6. 点击重新编译。如果使用参考文献，建议按 XeLaTeX → BibTeX → XeLaTeX → XeLaTeX 的顺序编译。

### 本地编译

在 `template/` 目录下执行：

```bash
xelatex Literature_Review_Report
bibtex  Literature_Review_Report
xelatex Literature_Review_Report
xelatex Literature_Review_Report
```

### 仓库结构

| 路径 | 说明 |
|------|------|
| `template/Literature_Review_Report.tex` | 主文件：基本信息、正文骨架、参考文献 |
| `template/Literature_Review_Report.cls` | 文档类与页面版式 |
| `template/Literature_Review_Report.bib` | BibTeX 参考文献占位库 |
| `template/Literature_Review_Report.bst` | 参考文献样式 |
| `template/hust-title-clean.png` | 封面使用的华中科技大学校名字图 |
| `Literature_Review_Report_Overleaf.zip` | 可直接上传 Overleaf 的压缩包 |

### 如何填写

先修改 `Literature_Review_Report.tex` 顶部的信息区：

```latex
\title{XXX（题目）}
\stunum{}
\author{}
\major{}
\instructor{}
\school{}
```

然后把正文中的蓝色说明文字替换为自己的文献综述内容。参考文献写入 `Literature_Review_Report.bib`，正文使用 `\cite{key}` 引用。

### 注意事项

- 编译器请选择 **XeLaTeX**，不要使用 pdfLaTeX。
- 不建议修改 `.cls`、`.bst` 和封面图片，除非你明确知道对应作用。
- 本模板为非官方模板，最终提交要求请以学院或研究生院最新通知为准。
