# 我的博客

基于 [Hexo](https://hexo.io/) + [Butterfly](https://butterfly.js.org/) 主题的静态博客，可直接部署到 Vercel。

## 本地运行

```bash
npm install
npx hexo server
```

打开 http://localhost:4000 预览。生成静态文件：

```bash
npx hexo clean
npx hexo generate
```

## 写文章

```bash
npx hexo new "文章标题"
```

文章保存在 `source/_posts/`，用 Markdown 编写。

## 发布到 GitHub + Vercel

1. 在 GitHub 新建一个仓库（不要勾选 README）。在本项目目录执行：

   ```bash
   git init -b main
   git add .
   git commit -m "init blog"
   git remote add origin https://github.com/你的用户名/你的仓库名.git
   git push -u origin main
   ```

   如果 Git 提示没有身份，先设置一次：

   ```bash
   git config --global user.name "你的名字"
   git config --global user.email "你的邮箱"
   ```

2. 打开 [Vercel](https://vercel.com/) → Add New → Project，导入该 GitHub 仓库。
3. Framework Preset 选 **Other**（或 Hexo），Vercel 会读取根目录的 `vercel.json`：
   - Build Command：`hexo generate`
   - Output Directory：`public`
4. 点击 Deploy，之后每次 `git push` 都会自动重新部署。

## 需要修改的地方

- `_config.yml`：博客标题、作者、描述、`url`（部署后改成实际域名）
- `_config.butterfly.yml`：导航菜单、头像、封面、评论等主题配置
- `vercel.json`：Vercel 的构建命令和输出目录

> 提示：`*.vercel.app` 域名在国内访问可能不稳定，建议绑定自己的域名。
