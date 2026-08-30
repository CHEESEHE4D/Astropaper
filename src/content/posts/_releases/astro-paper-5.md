---
pubDatetime: 2025-03-08T08:18:19.693Z
title: AstroPaper 5.0 发布说明
slug: astro-paper-v5
featured: false
draft: false
ogImage: ../../../assets/images/AstroPaper-v5.png
tags:
  - AstroPaper
  - 版本发布
description: AstroPaper 5.0 保持原有简洁外观，并更新内部架构和开发工具。
---

AstroPaper 5.0 的视觉风格变化不大，主要升级集中在内部实现、依赖版本和开发体验。

## 主要变化

- 更新 Astro 与相关集成
- 改善类型定义和内容处理
- 调整项目导入别名
- 优化构建与代码质量工具
- 修复样式、导航和文章页面问题

新版导入别名统一使用 `@/` 前缀：

```ts
import { slugifyStr } from "@/utils/slugify";
import IconHash from "@/assets/icons/IconHash.svg";
```

如果自定义组件仍使用旧别名，升级后可能出现“找不到模块”错误。可以在编辑器中全局搜索旧路径并逐项修改。

完成升级后，运行 lint、Astro check 和正式构建，并特别检查自定义组件是否仍能正确解析资源路径。
