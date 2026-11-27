---
title: "岐黄书库总目录"
date: 2026-11-27
tags: ["书籍", "索引"]
permalink: /catalog.html
---

<section class="hero">
  <div class="hero-main">
    <h1>岐黄书库总目录</h1>
    <p>全部书目录一览，按文件数排序。</p>
  </div>
  {% include qr.html %}
</section>

{%- assign books = site.pages | where_exp: "p", "p.book" | sort: "files" | reverse -%}
<table>
  <thead>
    <tr><th>目录</th><th>品种</th><th>文件</th></tr>
  </thead>
  <tbody>
    {%- for b in books %}
    <tr>
      <td><a href="{{ b.url | relative_url }}">{{ b.title }}</a></td>
      <td>{{ b.kinds }}</td>
      <td>{{ b.files }}</td>
    </tr>
    {%- endfor %}
  </tbody>
</table>
