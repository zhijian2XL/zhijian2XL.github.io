---
title: Markdown 写作示例
date: 2026-12-22 20:00:00
tags:
  - 教程
categories:
  - 技术
description: 展示博客中常用的 Markdown 语法，写文章时可以参考。
---

这是一篇示例文章，演示博客里常用的 Markdown 写法。写新文章时可以参考这里的语法。

## 标题

用 `##`、`###` 表示二、三级标题。

## 文字样式

**加粗**、*斜体*、~~删除线~~、`行内代码`，以及 [链接](https://hexo.io/)。

## 列表

- 无序列表项一
- 无序列表项二
  - 嵌套子项

1. 有序列表项一
2. 有序列表项二

## 代码块

```python
def hello(name: str) -> str:
    return f"Hello, {name}!"

print(hello("blog"))
```

```bash
npx hexo new "文章标题"
npx hexo server
```

## 引用

> 好记性不如烂笔头。

## 表格

| 命令 | 作用 |
| --- | --- |
| `npx hexo new "标题"` | 新建文章 |
| `npx hexo server` | 本地预览 |
| `npx hexo generate` | 生成静态页面 |
