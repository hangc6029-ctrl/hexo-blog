---
title: Hexo + GitHub + Vercel 部署速记
date: 2026-12-22 20:40:00
tags:
  - Hexo
  - Vercel
  - GitHub
categories:
  - 教程
---

这篇笔记记录如何把这个博客发布到网上。

## 本地写作

```bash
npm install
npx hexo new "文章标题"
npx hexo server
```

浏览器打开 http://localhost:4000 预览。

## 推送到 GitHub

```bash
git add .
git commit -m "update blog"
git push
```

## Vercel 部署

在 Vercel 中新建项目，导入这个 GitHub 仓库：

- Framework Preset：Other 或 Hexo
- Build Command：`hexo generate`
- Output Directory：`public`

以后每次 push，Vercel 会自动重新构建。

> vercel.app 域名在国内访问可能不稳定，建议绑定自己的域名。
