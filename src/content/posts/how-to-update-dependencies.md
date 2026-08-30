---
title: 如何安全更新 AstroPaper 依赖
author: Sat Naing
pubDatetime: 2023-07-20T15:33:05.569Z
featured: false
draft: false
ogImage: ../../assets/images/forrest-gump-quote.png
tags:
  - AstroPaper
  - 依赖管理
description: 使用 pnpm 检查、更新并验证 AstroPaper 项目依赖的安全流程。
---

依赖更新不只是修改版本号。Astro、集成插件、TypeScript 和构建工具之间可能存在兼容关系，因此每次更新都应保留可回退的 Git commit，并完成正式构建验证。

## 更新前准备

先确认工作区干净：

```sh
git status
```

然后查看过期依赖：

```sh
pnpm outdated
```

建议先阅读 Astro 和主要插件的发布说明，尤其要注意大版本升级中的破坏性变更。

## 更新依赖

更新当前版本范围内的依赖：

```sh
pnpm update
```

需要升级大版本时，应逐个指定并测试：

```sh
pnpm add astro@latest
```

不要只修改 `package.json` 而忘记提交 `pnpm-lock.yaml`。Vercel 会按照锁文件安装依赖，两者不一致会造成线上构建失败。

## 完整验证

```sh
pnpm install --frozen-lockfile
pnpm run lint
pnpm astro check
pnpm run build
```

还应检查首页、文章列表、文章详情、RSS、站点地图、搜索和图片资源。确认无误后再提交并推送。

如果升级失败，应先阅读具体错误并确定是代码、插件还是 Node/pnpm 版本问题，不要连续删除锁文件或盲目重装。
