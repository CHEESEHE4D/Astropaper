---
author: FjellOverflow
pubDatetime: 2024-07-25T11:11:53Z
modDatetime: 2025-03-12T12:28:53Z
title: 在 AstroPaper 中接入 Giscus 评论
featured: false
draft: false
tags:
  - AstroPaper
  - 评论系统
  - Giscus
description: 使用 GitHub Discussions 和 Giscus 为静态 AstroPaper 博客添加评论功能。
---

静态网站没有自己的数据库，但可以借助 [Giscus](https://giscus.app/zh-CN) 把评论保存到 GitHub Discussions。读者使用 GitHub 登录后即可留言。

## 准备 GitHub 仓库

1. 仓库必须是公开仓库。
2. 在仓库设置中启用 **Discussions**。
3. 安装 Giscus GitHub App，并授权它访问目标仓库。
4. 打开 Giscus 配置页面，选择仓库、页面映射方式、Discussion 分类和主题。

配置页面会生成 `repo`、`repo-id`、`category` 和 `category-id` 等参数。仓库 ID 与分类 ID 不是普通名称，必须使用生成器提供的值。

## 添加评论组件

可以直接嵌入 Giscus 脚本，也可以使用框架组件。无论采用哪种方式，都应把配置集中保存，避免散落在多个页面中。

```html
<script
  src="https://giscus.app/client.js"
  data-repo="用户名/仓库名"
  data-repo-id="仓库 ID"
  data-category="Announcements"
  data-category-id="分类 ID"
  data-mapping="pathname"
  data-strict="0"
  data-reactions-enabled="1"
  data-emit-metadata="0"
  data-input-position="top"
  data-theme="preferred_color_scheme"
  data-lang="zh-CN"
  crossorigin="anonymous"
  async
></script>
```

`data-mapping="pathname"` 会让每个文章路径对应一个 Discussion。文章 URL 一旦改变，评论映射也可能变化，因此发布后尽量不要随意修改 slug。

## 深浅色主题

如果博客支持主题切换，可以在切换时向 Giscus iframe 发送 `setConfig` 消息，同步 `light` 与 `dark` 主题。还应设置 `data-lang="zh-CN"`，确保评论界面显示中文。

最后分别在本地开发环境和 Vercel 生产域名测试登录、评论、主题切换和移动端布局。
