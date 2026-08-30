---
pubDatetime: 2026-05-17T07:15:45.792Z
title: AstroPaper 6.0 发布说明
slug: astro-paper-v6
featured: true
draft: false
ogImage: assets/AstroPaper-v6.png
tags:
  - AstroPaper
  - 版本发布
description: AstroPaper 6.0 基于 Astro 6 和 Tailwind CSS 4 重写，并引入新的集中式配置系统。
---

AstroPaper 6.0 是一次较大的重写。它升级到 Astro 6 与 Tailwind CSS 4，并把分散的站点选项集中到类型安全的配置文件中。

![AstroPaper 6.0](./assets/AstroPaper-v6.png)

## 新配置系统

主要设置集中在 `astro-paper.config.ts`：

```ts
import { defineAstroPaperConfig } from "./src/types/config";

export default defineAstroPaperConfig({
  site: {
    url: "https://example.com",
    title: "AstroPaper",
    description: "一个简洁的 Astro 博客。",
    author: "你的名字",
    lang: "zh-CN",
    timezone: "Asia/Shanghai",
  },
});
```

类型检查可以在编辑阶段提示拼写错误和不合法字段。

## Markdown 与 MDX

新版内置 `@astrojs/mdx`，文章既可以使用 `.md`，也可以使用 `.mdx`。普通写作优先选择 Markdown；需要导入组件或使用 JSX 时再选择 MDX。

## 内容集合

文章 frontmatter 由内容集合 schema 校验。标题、发布日期和摘要等字段必须符合预期类型，错误会在构建阶段直接报告。

## 样式系统

Tailwind CSS 4 简化了集成方式。主题颜色通过 CSS 变量管理，并新增用于强调文字和弱化文字的颜色变量。升级自定义主题时，应检查变量名称是否完整。

## 升级建议

由于这是一次结构性更新，建议从 AstroPaper 6 的新项目开始，逐步迁移文章、图片、站点信息和必要的自定义样式。迁移完成后运行：

```sh
pnpm run lint
pnpm astro check
pnpm run build
```

确保首页、文章、标签、归档、搜索、RSS、站点地图和分享图片都能正常生成后，再部署到生产环境。
