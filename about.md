---
layout: book
title: 关于本站
permalink: /about.html
tags: ["说明"]
---

<div class="qr-float">{% include qr.html %}</div>


# 关于本站

这是一个用 **GitHub Pages + Jekyll** 搭起来的静态书库站，没有任何后端、没有数据库，全部内容都是 Markdown 文件，仓库一提交，GitHub 自动构建成网页。

## 内容结构

- 每一类书对应一篇 Markdown，文件名就是书名（例如 `伤寒论全集683本.md`）
- 文件开头是 Jekyll 的 front matter（`title` / `book` / `kinds` / `files`），正文是这类书的电子书清单
- 首页卡片与统计数字直接由这些 front matter 汇总，新增文件后无需额外生成索引

## 怎么加新的一类书

1. 在仓库根目录新建 `新书名全集N本.md`
2. 文件头写：

```yaml
---
title: "新书名全集N本"
book: true
date: 2026-11-26
tags: ["中医", "电子书"]
kinds: N
files: N
desc: "电子书合集，共 N 个文件，含 PDF / EPUB / MOBI 等格式。"
---
```

3. 开头加一行二维码卡片：

```
<div class="qr-float">{% include qr.html %}</div>
```

4. 正文按 `【大小】文件名.pdf` 每行一条列清单，提交仓库即可自动发布

## 说明

本站只做目录整理与版本索引，不提供书籍下载。所有内容用于查阅、对照与学习。
