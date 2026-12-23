# 我的博客

基于 [Hexo](https://hexo.io/) + [Butterfly](https://butterfly.js.org/) 主题搭建的个人博客，通过 GitHub Actions 自动部署到 GitHub Pages。

## 本地使用

依赖已安装好。如果换了电脑或删了 `node_modules`，先执行：

```bash
pnpm install
```

### 写文章

```bash
# 新建文章，会在 source/_posts/ 下生成 Markdown 文件
pnpm new "文章标题"

# 新建页面（比如友链页）
pnpm new page "友链"
```

文章文件顶部是 front-matter，可以设置标题、日期、标签、分类等：

```yaml
---
title: 文章标题
date: 2026-12-23 12:00:00
tags:
  - 标签1
categories:
  - 分类1
description: 文章摘要
---
```

### 本地预览

```bash
pnpm server
```

浏览器打开 <http://localhost:4000> 查看效果，修改文章后会自动刷新。

### 生成静态文件

```bash
pnpm build
```

生成结果在 `public/` 目录（已在 `.gitignore` 中忽略，不需要提交）。

## 个性化配置

| 想改什么 | 改哪个文件 |
| --- | --- |
| 博客标题、副标题、作者、关键词、站点 URL | `_config.yml` |
| 导航菜单、头像、公告、GitHub 链接、代码块样式等 | `_config.butterfly.yml` |
| 首页封面图、头像图片 | 把图片放到 `source/img/`，再在配置里引用 `/img/xxx.png` |
| 关于页内容 | `source/about/index.md` |

需要替换的占位内容：

- `_config.yml`：`title`、`subtitle`、`description`、`author`、`url`
- `_config.butterfly.yml`：`card_author.button.link`（GitHub 链接）、`avatar.img`（头像）
- `source/about/index.md`：个人介绍、GitHub、邮箱

## 部署到 GitHub Pages

### 1. 创建 GitHub 仓库

在 GitHub 上新建一个 **Public** 仓库，名称填 `<你的GitHub用户名>.github.io`（例如 `zhangsan.github.io`）。
这样部署后的地址就是 `https://<你的GitHub用户名>.github.io`，不需要额外配置子路径。

### 2. 修改站点 URL

把 `_config.yml` 里的 `url` 改成：

```yaml
url: https://<你的GitHub用户名>.github.io
```

### 3. 推送代码

在博客目录执行：

```bash
git init -b main
git add .
git commit -m "init blog"
git remote add origin https://github.com/<你的GitHub用户名>/<你的GitHub用户名>.github.io.git
git push -u origin main
```

### 4. 开启 GitHub Pages

打开仓库页面：**Settings → Pages → Build and deployment**，把 **Source** 选为 **GitHub Actions**。

之后每次 `git push` 到 `main` 分支，`.github/workflows/pages.yml` 会自动构建并发布。在仓库的 **Actions** 页面可以看到部署进度，完成后访问 `https://<你的GitHub用户名>.github.io` 即可。

### 5. 绑定自己的域名（可选）

1. 在域名服务商处添加 DNS 记录：
   - `CNAME` 记录：`www` → `<你的GitHub用户名>.github.io`
   - 或用 `A` 记录把根域名指向 GitHub Pages 的 IP（详见 GitHub 文档）
2. 在仓库 **Settings → Pages → Custom domain** 填入你的域名并保存。
3. 在 `source/` 目录下新建 `CNAME` 文件，内容为你的域名（例如 `blog.example.com`），提交推送。

## 目录结构

```
.
├── .github/workflows/pages.yml   # GitHub Actions 自动部署配置
├── _config.yml                   # Hexo 站点配置
├── _config.butterfly.yml         # Butterfly 主题配置
├── package.json
├── pnpm-lock.yaml
├── scaffolds/                    # 新建文章/页面的模板
└── source/
    ├── _posts/                   # 文章
    ├── about/index.md            # 关于页
    ├── categories/index.md       # 分类页
    ├── tags/index.md             # 标签页
    └── img/                      # 图片资源
```

## 常用命令

| 命令 | 作用 |
| --- | --- |
| `pnpm new "标题"` | 新建文章 |
| `pnpm server` | 本地预览（默认 <http://localhost:4000>） |
| `pnpm build` | 生成静态文件到 `public/` |
| `pnpm clean` | 清理缓存和 `public/` |
