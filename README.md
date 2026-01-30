| **🌐 Languages** | [**中文**](#中文版) | [**English**](#english-version) |
| --------------- | ------------------- | ------------------------------- |

---

## 中文版

## [AI编程] 面向文档编程 (1)：把 Markdown 当作源代码

> **系列说明**：这是"面向文档编程"系列的第一篇。

---

### 0. 现状：Markdown 是AI时代的源代码

自从高频使用 AI 辅助编程后，我发现一个明显的趋势：我们在 `.md` 文件里停留的时间，远多于 `.py` 或 `.ts` 文件。

现在的开发流常常是这样：

1. 在 Markdown 里拆解需求
2. 粘贴上下文和技术方案
3. 记录决策（Decision Log）
4. 最后才是让 AI 生成代码

在这种模式下，代码越来越像编译后的"生成物"，而 **Markdown 才是真正的"源代码"**（Single Source of Truth）。

但痛点在于，Markdown 的原生编辑体验远不如代码编辑器。在非预览模式下，它往往是一坨灰白色的文本，重点难找，读起来慢且累，容易漏掉关键的 TODO 或决策点。

**如果我们把 Markdown 当作代码写，它就应该拥有代码级的高亮、约束和阅读体验。**

---

### 1. 理想的 Markdown"编程"体验

我不希望依赖"预览窗口"来阅读文档，那会占用屏幕空间且割裂编辑流。理想的源码级 Markdown 体验应该是：

- **一眼捕获重点**：标题层级分明，不用盯着 `#` 数个数
- **语义可视化**：`TODO`、`CRITICAL`、`DECISION` 等关键词应该像代码里的 `function` 或 `class` 一样，有专属的高亮颜色
- **格式即约束**：通过 Lint 工具自动规范格式，这不仅是为了好看，更是为了符合 LLM 的训练数据分布，让 AI 读起来更"通顺"

---

### 2. 工具箱：4 个核心插件

为了达成上述效果，我精简了一套 VS Code 插件组合：

1. **Markdown All in One**
   - 作用：基础建设，提供快捷键、自动生成目录（TOC）和基础格式化
2. **Markdown Preview Mermaid Support**
   - 作用：图表支持，流程图、时序图直接用 Mermaid 画，保持纯文本的可维护性
3. **markdownlint**
   - 作用：Linter，像 ESLint 一样检查 Markdown，强迫你保持统一的空行、缩进规则，对 AI 读取非常友好
4. **Highlight-Regex** _(核心推荐)_
   - 作用：补齐 Markdown 缺少的"语义高亮"，允许我们用正则自定义关键词的颜色和样式

---

### 3. 核心：两层高亮体系

为了让 Markdown 在编辑模式下就像在看渲染后的网页，我们需要配置两层高亮：

#### 第一层：语法符号高亮 (Token)

通过 VS Code 的 `editor.tokenColorCustomizations`，解决 Markdown 原生语法的样式。

- **目标**：让标题变大变色、让引用块醒目、让代码块背景与正文区分
- **效果**：不再需要去数 `#` 号，H1 到 H3 一眼便知

#### 第二层：语义内容高亮 (Regex)

通过 Highlight-Regex 插件，我们可以给纯文本语义设置高亮。

**期望效果**：

- **状态词**：`TODO:` 标黄，`CRITICAL:` 标红，`DECISION:` 标绿
- **数据类型**：自动高亮版本号（`v1.0.1`）、Unix/Windows 路径、日期时间（`2023-10-01`）
- **标签**：高亮 `#tag` 格式的文本

---

### 4. 实战配置

为了方便大家直接抄作业，我整理了一份可以直接贴入 `.vscode/settings.json` 的配置。它包含了我调优过的配色（适配 Dark 主题）和常用的正则规则。

---

## English Version

## [AI Coding] Document-Oriented Programming (1): Treating Markdown as Source Code

> **Series Note**: This is the first post in the "Document-Oriented Programming" series.

---

### 0. The Reality: Markdown is the Source Code of the AI Era

Since I started using AI-assisted coding heavily, I've noticed a clear trend: we spend far more time in `.md` files than in `.py` or `.ts` files.

The typical dev workflow now looks like this:

1. Break down requirements in Markdown
2. Paste context and technical specs
3. Record decisions (Decision Log)
4. Finally, let AI generate the code

In this paradigm, code increasingly feels like compiled "artifacts," while **Markdown is the true "source code"** (Single Source of Truth).

The pain point? Markdown's native editing experience is nowhere near as good as a code editor. In non-preview mode, it's often just a wall of gray-white text — hard to scan, slow to read, easy to miss critical TODOs or decision points.

**If we're writing Markdown like code, it should have code-level highlighting, constraints, and reading experience.**

---

### 1. The Ideal Markdown "Programming" Experience

I don't want to rely on a "preview pane" to read docs — it eats up screen real estate and breaks the editing flow. The ideal source-level Markdown experience should be:

- **Instant hierarchy recognition**: Headings clearly distinguished without counting `#` symbols
- **Semantic visualization**: Keywords like `TODO`, `CRITICAL`, `DECISION` should have dedicated highlight colors, just like `function` or `class` in code
- **Format as constraint**: Auto-enforce formatting via Lint tools — not just for aesthetics, but to align with LLM training data distributions, making AI "read" it more smoothly

---

### 2. Toolkit: 4 Core Plugins

To achieve the above, I curated a lean VS Code plugin combo:

1. **Markdown All in One**
   - Purpose: Foundation — provides shortcuts, auto-generated TOC, and basic formatting
2. **Markdown Preview Mermaid Support**
   - Purpose: Diagram support — flowcharts and sequence diagrams in Mermaid, keeping everything plain-text maintainable
3. **markdownlint**
   - Purpose: Linter — checks Markdown like ESLint, enforces consistent blank lines and indentation rules, very AI-friendly
4. **Highlight-Regex** _(Key recommendation)_
   - Purpose: Fills the "semantic highlighting" gap in Markdown, lets you define keyword colors and styles via regex

---

### 3. The Core: Two-Layer Highlighting System

To make Markdown in edit mode feel like viewing a rendered webpage, we need to configure two layers of highlighting:

#### Layer 1: Syntax Token Highlighting

Via VS Code's `editor.tokenColorCustomizations`, we style Markdown's native syntax.

- **Goal**: Make headings bigger and colored, blockquotes stand out, code blocks visually distinct from body text
- **Effect**: No more counting `#` symbols — H1 to H3 instantly recognizable

#### Layer 2: Semantic Content Highlighting (Regex)

Via the Highlight-Regex plugin, we can highlight plain-text semantics.

**Expected effects**:

- **Status keywords**: `TODO:` in yellow, `CRITICAL:` in red, `DECISION:` in green
- **Data types**: Auto-highlight version numbers (`v1.0.1`), Unix/Windows paths, date-times (`2023-10-01`)
- **Tags**: Highlight `#tag` formatted text

---

### 4. Practical Config

To make it easy to copy-paste, I've prepared a config you can drop directly into `.vscode/settings.json`. It includes my tuned color scheme (for Dark themes) and commonly used regex rules.
