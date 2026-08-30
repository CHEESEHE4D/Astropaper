---
author: Sat Naing
pubDatetime: 2023-01-30T15:57:52.737Z
title: AstroPaper 2.0 发布说明
slug: astro-paper-2
featured: false
draft: false
ogImage: https://user-images.githubusercontent.com/53733092/215771435-25408246-2309-4f8b-a781-1f3d93bdf0ec.png
tags:
  - AstroPaper
  - 版本发布
description: AstroPaper 2.0 升级到 Astro 2，并带来类型安全内容、更好的开发体验和多项修复。
---

AstroPaper 2.0 跟随 Astro 2 完成升级，重点改善内容类型安全、开发体验和项目结构。

## 主要变化

- 升级到 Astro 2
- 使用内容集合管理 Markdown 文章
- 通过 schema 校验 frontmatter
- 改善文章类型提示与错误信息
- 修复主题和布局中的已知问题
- 更新依赖与构建配置

内容集合可以在构建前发现缺少标题、日期或摘要等问题，减少发布后才发现页面异常的情况。

升级旧项目时，应先备份自己的文章、配置和样式，再对照新版目录逐项迁移。不要直接覆盖包含个人修改的文件。完成后运行类型检查与正式构建，确认所有文章均可生成。
