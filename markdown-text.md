---
title: "Markdown Kitchen Sink"
tags: [markdown, test, vscode]
date: 2025-12-18
---

- [H1 标题（ATX）](#h1-标题atx)
  - [H2 标题（ATX）](#h2-标题atx)
    - [H3 标题（ATX）](#h3-标题atx)
      - [H4 标题（ATX）](#h4-标题atx)
        - [H5 标题（ATX）](#h5-标题atx)
          - [H6 标题（ATX）](#h6-标题atx)
  - [强调（Emphasis）](#强调emphasis)
  - [引用（Blockquote）](#引用blockquote)
    - [任务列表（GFM Task List）](#任务列表gfm-task-list)
  - [列表（Lists）](#列表lists)
    - [无序列表](#无序列表)
    - [有序列表](#有序列表)
  - [代码（Code）](#代码code)
    - [行内代码](#行内代码)
    - [围栏代码块（无语言）](#围栏代码块无语言)
    - [围栏代码块（带语言）](#围栏代码块带语言)
  - [链接（Links）](#链接links)
    - [行内链接](#行内链接)
    - [自动链接](#自动链接)
    - [引用式链接](#引用式链接)
  - [图片（Images）](#图片images)
  - [表格（Tables, GFM）](#表格tables-gfm)
  - [分隔线（Thematic Break）](#分隔线thematic-break)
  - [转义（Escapes）](#转义escapes)
  - [HTML 内联/块（Embedded HTML）](#html-内联块embedded-html)
  - [结尾：混合压力测试](#结尾混合压力测试)
  - [Highlight Regex 高亮测试](#highlight-regex-高亮测试)
    - [数字高亮 (整数/小数)](#数字高亮-整数小数)
    - [语义标签](#语义标签)
    - [标签、提及、双链](#标签提及双链)
    - [日期、时间、版本号](#日期时间版本号)
    - [路径（Unix/Windows）](#路径unixwindows)
    - [百分比](#百分比)
    - [无序列表嵌套](#无序列表嵌套)
    - [有序列表嵌套](#有序列表嵌套)
    - [占位符和变量](#占位符和变量)
    - [混合测试](#混合测试)
    - [TODO / CRITICAL 标记](#todo--critical-标记)

# H1 标题（ATX）

## H2 标题（ATX）

### H3 标题（ATX）

#### H4 标题（ATX）

##### H5 标题（ATX）

###### H6 标题（ATX）

---

## 强调（Emphasis）

*斜体（星号）*  

**粗体（星号）**  

***粗斜体***

~~删除线（GFM）~~  

---

## 引用（Blockquote）

> 这是一级引用。
>
> > 这是嵌套引用。
>
> 引用里也可以有 **粗体**、*斜体*、`行内代码` 和 [链接](https://example.com)

---

### 任务列表（GFM Task List）

- [ ] 未完成任务
- [x] 已完成任务
- [ ] 任务里也能放 `code` 和 **bold**

## 列表（Lists）

### 无序列表

- 项目 A
- 项目 B
  - 子项目 B.1
  - 子项目 B.2
    - 子项目 B.2.a

### 有序列表

1. 第一项
2. 第二项
   1. 第二项-子项 1
   2. 第二项-子项 2
3. 第三项

---

## 代码（Code）

### 行内代码

使用 `npm i` 安装依赖，或者运行 `python -V` 查看版本。

### 围栏代码块（无语言）

```plaintext
No language fenced code block
Symbols: * _ ~ > | [] () ` \ - # . 
```

### 围栏代码块（带语言）

```python
def hello(name: str) -> str:
    return f"Hello, {name}!"

print(hello("Markdown"))
```

```json
{
  "editor.tokenColorCustomizations": {
    "textMateRules": [
      { "scope": "markup.bold.markdown", "settings": { "fontStyle": "bold" } }
    ]
  }
}
```

---

## 链接（Links）

### 行内链接

- [Example](https://example.com)
- 带标题的链接：[Example](https://example.com "Hover Title")

### 自动链接

- [https://example.com](https://example.com)
- [https://example.com](https://example.com)

### 引用式链接

这是一个引用式链接：[VS Code][vscode]

[vscode]: https://code.visualstudio.com/ "Visual Studio Code"

---

## 图片（Images）

![占位图片 alt 文本](https://via.placeholder.com/240x80.png?text=Markdown+Image)

---

## 表格（Tables, GFM）

| 列1 左对齐 | 列2 居中 | 列3 右对齐 |
| :--------- | :------: | ---------: |
| a          |    b     |          c |
| 123        |    45    |        678 |
| `code`     | **bold** |   *italic* |

---

## 分隔线（Thematic Break）

---

---

## 转义（Escapes）

这些符号被转义：* _ # ~ > | [ ] ( ) ` \
显示反斜杠：\

---

## HTML 内联/块（Embedded HTML）

这是 <span style="color: red;">HTML 内联</span>。

<div>
  <strong>HTML 块</strong>
  <em>（在某些渲染器里会按 HTML 解析）</em>
</div>

---

## 结尾：混合压力测试

- **Bold** *Italic* ~~Strike~~ `InlineCode` [Link-example](https://example.com)
- 引用 + 列表：

  > - [x] 引用里的任务
  > - 普通项目

---

## Highlight Regex 高亮测试

### 数字高亮 (整数/小数)

- 不高亮: 1 2 3 4 5 6 7 8 9
- 高亮整数: 10 99 100 1024 65535
- 高亮小数: 3.14 0.5 2.718 100.25
- 不高亮(连字): abc123 test1 v1

### 语义标签

NOTE: 这是一条提示信息
Info: 这也是提示
提示: 中文标签也支持

WARNING: 这是警告信息
WARN: 简写警告
CAUTION: 注意事项
注意: 中文警告

DANGER: 危险操作
ERROR: 错误信息
危险: 中文危险标签

TIP: 这是一个技巧
HINT: 这是一个提示
技巧: 中文技巧

IMPORTANT: 重要信息
重要: 中文重要标签

### 标签、提及、双链

标签测试: #todo #bug #feature #中文标签 #project/sub-tag

提及测试: @zhangsan @john_doe @用户名

双链测试: [[笔记名称]] [[文件夹/子笔记]] [[中文双链]]

### 日期、时间、版本号

日期: 2024-01-15 2024/12/31 2025-06-01

时间: 14:30 09:00:00 3:30 PM 11:59 AM

版本: v1.0.0 v2.3.1 v0.1.0-beta v10.20.30-rc.1

### 路径（Unix/Windows）

Unix 相对路径: ./src/index.js ../config/settings.json ../../lib/utils.ts

Windows 绝对路径: C:\Users\Administrator\Desktop D:\Projects\my-app\src\index.ts

Windows 相对路径: .\src\main.cpp ..\config\app.ini ..\..\lib\core.dll

### 百分比

基础百分比: 50% 100% 0% 99.9% 12.5%

负百分比: -10% -50.5% -0.1%

带符号: +25% +100% +0.5%

区间范围: 0%-100% 25%-75% 50.0%-99.9%

进度表示: Loading... 85% Complete: 100% Progress: 67.5%

不高亮(无%): 50 percent 100 pct

### 无序列表嵌套

- 项目 A
- 项目 B
  - 子项目 B.1
  - 子项目 B.2
    - 子项目 B.2.a
    - 子项目 B.2.b
      - 深层嵌套 B.2.b.i
      - 深层嵌套 B.2.b.ii
        - 最深层 B.2.b.ii.α
- 项目 C
  - 子项目 C.1
    - 子项目 C.1.a

### 有序列表嵌套

1. 第一项
2. 第二项
   1. 第二项-子项 1
   2. 第二项-子项 2
      1. 第二项-子项 2.a
      2. 第二项-子项 2.b
         1. 深层嵌套 2.b.i
         2. 深层嵌套 2.b.ii
3. 第三项
   1. 第三项-子项 1
      1. 第三项-子项 1.a

### 占位符和变量

模板变量: {name} {user.email} {{template}} {{config.value}}

环境变量: $HOME $PATH $NODE_ENV $JAVA_HOME

### 混合测试

NOTE: 在2024-01-15发布了v2.0.0版本，包含 128 个新功能。

TIP: 使用 Ctrl+Shift+P 打开命令面板，输入 `highlight regex` 查看设置。

WARNING: ==重要== - 配置 $NODE_ENV 环境变量前请先备份 {config.json}。

- [ ] 检查 #bug 标签的 [[问题追踪]] 文档 @zhangsan
- [x] 完成 v1.2.3 版本的 100 个测试用例

### TODO / CRITICAL 标记

TODO 这是一个待办事项标记

CRITICAL 这是一个关键/紧急标记

普通文本中的 TODO 和 CRITICAL 也会被高亮

标签形式测试: #todo #CRITICAL #Todo
