# AstroPaper 博客上传与发布工作文档

## 1. 目的

本文档用于指导本项目从“准备文章”到“线上发布”的完整流程，适用于新增或更新 Markdown/MDX 博客文章。

本项目当前的发布链路是：

```text
本地编写文章
  → AstroPaper 本地预览与构建检查
  → 提交并推送到 GitHub 仓库
  → Vercel 自动拉取代码、构建并上线
```

当前 GitHub 仓库：`https://github.com/CHEESEHE4D/Astropaper.git`

当前站点配置：`https://cheesehead0128.vercel.app`

> 注意：仓库中没有 GitHub Pages 的部署工作流，当前配置指向 Vercel。只有在 Vercel 项目已经连接此 GitHub 仓库和 `main` 分支时，推送后才会自动上线。

## 2. 发布前的一次性检查

正式发布第一篇文章前，检查 `astro-paper.config.ts`：

- `site.url` 是否为实际线上域名；
- `site.title`、`site.description`、`site.author` 是否正确；
- `site.profile` 是否指向自己的主页；
- `features.editPost.url` 是否指向自己的 GitHub 仓库；
- `socials` 中是否仍有主题作者或占位链接。

当前项目中以下配置仍需要特别确认：

- `features.editPost.url` 仍指向 `satnaing/astro-paper`；
- GitHub 社交链接仍指向 `satnaing/astro-paper`；
- X、LinkedIn 和邮箱仍是示例值。

这些设置不会阻止文章构建，但会让博客页面上的“编辑文章”和社交链接跳到错误位置。

## 3. 新建文章

### 3.1 文件位置

把文章放在：

```text
src/content/posts/
```

支持两种格式：

- `.md`：普通 Markdown，适合大多数文章；
- `.mdx`：需要导入 Astro 组件或编写 JSX 时使用。

建议使用英文小写文件名和短横线，例如：

```text
src/content/posts/my-first-post.md
```

对应网址通常为：

```text
/posts/my-first-post/
```

子目录会进入网址路径：

```text
src/content/posts/notes/astro-guide.md
→ /posts/notes/astro-guide/
```

以下划线开头的目录只用于整理，不进入网址路径；以下划线开头的文章不会被内容集合加载。

### 3.2 Frontmatter 模板

每篇文章顶部必须包含 YAML Frontmatter：

```yaml
---
author: Wenle Huang
pubDatetime: 2026-08-28T12:00:00+08:00
title: 文章标题
featured: false
draft: true
tags:
  - AstroPaper
  - 随笔
description: 用一两句话概括文章内容，建议清楚、具体，并适合搜索结果展示。
---
```

项目强制要求的字段只有：

- `title`：文章标题；
- `description`：文章摘要；
- `pubDatetime`：发布日期，必须是可识别的日期。

常用可选字段：

- `author`：作者；不填时使用站点默认作者；
- `modDatetime`：修改时间，只在文章修改后添加；
- `featured`：是否显示在首页精选区域；
- `draft`：是否为草稿；
- `tags`：标签列表；不填时默认为 `others`；
- `ogImage`：社交分享图，可以是远程网址或当前文章附近的本地图片；
- `canonicalURL`：文章已在其他网站首发时填写原始地址；
- `hideEditPost`：是否隐藏“编辑文章”按钮；
- `timezone`：为单篇文章覆盖站点时区。

建议先将新文章设为：

```yaml
draft: true
```

确认无误后再改为：

```yaml
draft: false
```

### 3.3 正文结构

文章标题已经由 Frontmatter 的 `title` 生成，因此正文建议从二级标题开始，不要再写一个 `# 一级标题`：

```md
这里是文章导语。

## Table of contents

## 第一部分

正文内容。
```

写入 `## Table of contents` 后，主题会生成可折叠目录。

## 4. 添加图片

### 推荐方式：由 Astro 优化

把图片放在 `src/assets/`，或放在文章目录附近，然后使用 Markdown 图片语法引用：

```md
![图片说明](@/assets/images/example.jpg)
```

也可以为一篇文章单独建立资源目录，例如：

```text
src/content/posts/assets/my-post/cover.jpg
```

再从文章中使用正确的相对路径引用。

### 直接公开的静态文件

把图片放在 `public/` 后，以站点根路径引用：

```md
![图片说明](/images/example.jpg)
```

`public/` 中的图片不会由 Astro 自动优化，上传前应先压缩。图片必须有清楚的替代文字，避免使用 `![图片]` 这类无意义描述。

分享图建议使用约 `1200 × 640` 像素。未配置 `ogImage` 时，当前主题可以自动生成分享图。

## 5. 本地预览

首次使用先安装依赖：

```powershell
pnpm install
```

本项目要求开发服务器使用后台模式：

```powershell
pnpm astro dev --background
```

管理后台服务器：

```powershell
pnpm astro dev status
pnpm astro dev logs
pnpm astro dev stop
```

启动后打开终端显示的本地地址，重点检查：

- 首页能否看到文章；
- 文章标题、日期、摘要和标签是否正确；
- 标题层级和目录是否正确；
- 图片、表格、代码块和外部链接是否正常；
- 手机宽度下是否出现横向溢出；
- `draft: true` 的文章是否符合预期地隐藏。

> 定时文章可能暂时不会展示。项目允许的发布时间误差为 15 分钟；发布日期明显晚于当前时间时，文章会被当作尚未发布。

## 6. 发布前校验

依次运行：

```powershell
pnpm run format:check
pnpm run lint
pnpm run build
```

其中 `pnpm run build` 会执行 Astro 类型检查、静态构建和 Pagefind 搜索索引生成，是发布前最重要的一步。

如果格式检查失败，并且确认格式化不会影响不相关文件，可对文章文件单独格式化：

```powershell
pnpm prettier --write "src/content/posts/文章文件名.md"
```

不要在未检查变更范围时直接格式化整个仓库。

## 7. 上传到 GitHub

### 使用 VS Code Source Control（推荐）

1. 点击 VS Code 左侧的 **Source Control** 图标；
2. 在 **Changes** 中逐项检查本次修改；
3. 点击文章和对应图片右侧的 `+`，将它们加入 **Staged Changes**；
4. 在消息框输入提交说明，例如 `content: publish 文章标题`；
5. 点击 **Commit**；
6. 点击 **Sync Changes** 或菜单中的 **Push**，把提交推送到 GitHub。

不要使用 **Discard Changes**，它会丢弃尚未提交的本地内容。提交前也不要把无关文件一起暂存。

### 使用命令行（可选）

先查看本次变更：

```powershell
git status
git diff
```

只暂存本次文章和它使用的资源，不建议直接暂存所有无关改动：

```powershell
git add "src/content/posts/文章文件名.md"
git add "src/content/posts/assets/文章资源目录"
```

提交：

```powershell
git commit -m "content: publish 文章标题"
```

推送到远程主分支：

```powershell
git push origin main
```

如果只是修改已有文章，可使用类似提交信息：

```powershell
git commit -m "content: update 文章标题"
```

## 8. Vercel 上线检查

推送成功不等于已经上线。进入 Vercel 项目检查最新 Deployment：

1. 确认部署对应刚刚推送的 commit；
2. 确认 Production Branch 是 `main`；
3. 确认 Build Command 使用项目的 `pnpm run build`；
4. 确认部署状态为 Ready；
5. 打开 `https://cheesehead0128.vercel.app` 检查首页和文章详情页；
6. 搜索文章标题，确认 Pagefind 搜索索引已经更新；
7. 检查分享预览、RSS 和 sitemap 是否使用正确域名。

如果 GitHub 已经收到提交，但 Vercel 没有产生新部署，优先检查：

- Vercel 项目是否连接了 `CHEESEHE4D/Astropaper`；
- GitHub 集成是否仍有仓库权限；
- Production Branch 是否为 `main`；
- Vercel 是否配置了忽略构建规则。

当 Git Repository、Production Branch 和构建设置已经正确配置后，日常发布不需要再进入 Vercel 点击 **Deploy** 或 **Redeploy**。进入 Vercel 只用于首次核对配置、查看自动部署状态或排查失败日志。

## 9. 更新已有文章

更新已有文章时：

1. 编辑原来的 `.md` 或 `.mdx` 文件；
2. 保留 `pubDatetime`；
3. 新增或更新 `modDatetime`；
4. 本地预览并执行构建检查；
5. 提交并推送到 `main`；
6. 等待 Vercel 重新部署。

示例：

```yaml
pubDatetime: 2026-08-01T10:00:00+08:00
modDatetime: 2026-08-28T15:30:00+08:00
```

不要通过修改文件名来更新文章，否则文章网址会变化，原链接可能失效。

## 10. 常见失败原因

### Frontmatter 校验失败

常见原因：

- 缺少 `title`、`description` 或 `pubDatetime`；
- 日期格式无法解析；
- `tags` 写成单个字符串而不是 YAML 数组；
- `featured` 或 `draft` 写成了带引号的字符串；
- `ogImage` 的相对路径错误。

### 本地能打开，线上没有文章

检查：

- `draft` 是否仍为 `true`；
- `pubDatetime` 是否设置到了未来；
- 文件名或所在目录是否以下划线开头；
- Vercel 是否部署了最新 commit；
- 线上环境是否构建失败。

### 页面可以打开，但图片丢失

检查路径大小写。Windows 文件系统通常不区分大小写，但 Vercel 的 Linux 构建环境区分大小写，因此 `Cover.jpg` 和 `cover.jpg` 是不同文件。

### 网站域名或编辑链接错误

检查 `astro-paper.config.ts` 的 `site.url`、`features.editPost.url` 和 `socials`。修改后需要重新构建和部署。

## 11. 每次发布的最短操作清单

```text
[ ] 文章位于 src/content/posts/
[ ] Frontmatter 必填字段完整
[ ] draft 已按发布状态设置
[ ] 日期、标签、图片路径正确
[ ] 本地页面检查完成
[ ] pnpm run format:check 通过
[ ] pnpm run lint 通过
[ ] pnpm run build 通过
[ ] git status / git diff 已复核
[ ] 仅暂存本次文章及资源
[ ] commit 并 push 到 origin/main
[ ] Vercel Deployment 为 Ready
[ ] 线上文章、搜索、图片和链接检查完成
```

## 12. 推荐的日常流程

```powershell
# 1. 后台启动本地站点
pnpm astro dev --background

# 2. 编写并检查文章后，停止本地站点
pnpm astro dev stop

# 3. 发布校验
pnpm run format:check
pnpm run lint
pnpm run build

# 4. 复核并上传
git status
git diff
git add "src/content/posts/文章文件名.md"
git commit -m "content: publish 文章标题"
git push origin main

# 5. 到 Vercel 确认 Production 部署成功
```
