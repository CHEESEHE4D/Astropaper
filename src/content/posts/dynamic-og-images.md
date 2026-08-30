---
author: Sat Naing
pubDatetime: 2022-12-28T04:59:04.866Z
modDatetime: 2026-06-03T00:00:00.000Z
title: 为 AstroPaper 文章生成动态社交分享图
slug: dynamic-og-image-generation-in-astropaper-blog-posts
featured: false
draft: false
tags:
  - AstroPaper
  - SEO
description: 介绍 AstroPaper 如何为每篇文章自动生成 Open Graph 社交分享图片。
---

Open Graph 图片通常会在文章链接分享到社交平台或聊天软件时显示。清晰的标题和统一的视觉风格可以帮助读者快速识别内容。

AstroPaper 可以根据文章标题、作者和站点信息自动生成分享图。只要在配置中启用动态图片：

```ts
features: {
  dynamicOgImage: true,
}
```

构建时会为文章生成对应的图片路由。如果某篇文章在 frontmatter 中设置了 `ogImage`，则优先使用指定图片。

```yaml
---
title: "文章标题"
ogImage: ./assets/share-cover.png
---
```

`ogImage` 既可以是本地图片，也可以是远程 URL。使用本地图片时应确认路径相对于文章文件正确，并在正式构建中检查资源是否成功生成。

动态图片依赖站点字体和图片渲染逻辑。修改字体后，建议重新运行：

```sh
pnpm run build
```

然后检查 `dist/posts/文章路径/index.png` 是否存在。生产域名也必须在站点配置中填写正确，社交平台才能抓取到完整的绝对地址。
