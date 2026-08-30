---
author: Sat Naing
pubDatetime: 2023-09-25T10:25:54.547Z
title: AstroPaper 3.0 发布说明
slug: astro-paper-v3
featured: false
draft: false
ogImage: https://github.com/satnaing/astro-paper/assets/53733092/1ef0cf03-8137-4d67-ac81-84a032119e3a
tags:
  - AstroPaper
  - 版本发布
description: AstroPaper 3.0 升级到 Astro 3，并加入视图过渡等体验改进。
---

AstroPaper 3.0 基于 Astro 3，继续保持静态优先和简洁阅读体验，同时改进页面导航和项目内部结构。

## 主要变化

- 升级到 Astro 3
- 支持 Astro 视图过渡
- 改进页面切换体验
- 更新内容集合 API
- 调整文章类型与工具函数
- 更新依赖并修复兼容性问题

视图过渡可以让页面切换更自然，但网站仍然保留普通链接的基本行为。即使浏览器不支持相关能力，页面也应正常访问。

从旧版本升级时，建议以新版项目为基准迁移个人文章和配置。尤其要保留已经修改过的组件、样式和静态资源，并逐项解决类型错误，而不是一次性覆盖整个目录。
