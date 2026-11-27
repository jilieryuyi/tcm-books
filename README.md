# 岐黄书库 · tcm-books

中医藏书阁 —— 中医古籍与名家全集电子书的目录索引站，用 GitHub Pages + Jekyll 生成。

访问地址：<https://jilieryuyi.github.io/tcm-books/>

找书请扫站内二维码卡片（微信扫一扫 / 长按识别，备注：找书）。

## 结构

```
_config.yml          站点配置（url / baseurl / 默认布局）
_layouts/            default / home / book 三套布局
_includes/qr.html    扫码找书卡片（全站唯一模板）
assets/css/style.css 全站样式
resources/wechat.png 二维码图片
index.md             首页（卡片目录 + 搜索）
catalog.md           总表（全部目录一览）
about.md / 404.md    关于页与 404 页
*.md                 每类书一篇，文件名即书名
```

## 本地预览

```bash
gem install jekyll jekyll-feed jekyll-sitemap
jekyll serve --baseurl ""
```

打开 <http://127.0.0.1:4000/> 即可。

## 改文案

二维码上的文字只存在于 `_includes/qr.html` 一处，改完重新构建即可全站生效。

## 说明

本站只做目录整理与索引，不提供书籍下载，不存储任何书籍文件。
