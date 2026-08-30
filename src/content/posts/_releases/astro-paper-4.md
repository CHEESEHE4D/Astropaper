---
author: Sat Naing
pubDatetime: 2024-01-04T09:30:41.816Z
title: AstroPaper 4.0 发布说明
slug: astro-paper-v4
featured: false
draft: false
ogImage: ../../../assets/images/AstroPaper-v4.png
tags:
  - AstroPaper
  - 版本发布
description: AstroPaper 4.0 带来更顺畅的写作流程、归档功能和多项界面改进。
---

AstroPaper 4.0 继续改善博客的内容组织与阅读体验，并更新到相应版本的 Astro 工具链。

## 主要变化

- 新增按年份整理的归档页面
- 改进文章列表与分页
- 优化移动端导航和可访问性
- 完善文章日期处理
- 改善开发和构建体验
- 更新依赖并修复已知问题

归档页适合文章数量逐渐增加的网站，让读者可以按时间快速浏览历史内容。文章的发布日期和修改日期应使用合法的 ISO 日期格式，以便排序、RSS 和结构化数据保持一致。

升级时请重点检查自定义配置、导航组件和文章 schema。正式部署前应运行完整构建，并检查归档、标签、RSS 和文章详情页。
