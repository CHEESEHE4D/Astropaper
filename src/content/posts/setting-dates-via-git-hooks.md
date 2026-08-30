---
author: Simon Smale
pubDatetime: 2024-01-03T20:40:08Z
modDatetime: 2024-01-08T18:59:05Z
title: 使用 Git Hooks 自动维护文章日期
featured: false
draft: false
tags:
  - Git
  - AstroPaper
  - 自动化
canonicalURL: https://smale.codes/posts/setting-dates-via-git-hooks/
description: 在提交文章时自动设置创建日期和修改日期的实现思路与注意事项。
---

AstroPaper 通过 frontmatter 中的 `pubDatetime` 和 `modDatetime` 记录文章发布时间与修改时间。Git Hooks 可以在提交前检查这些字段，减少手工维护日期的工作。

## 基本思路

- 新文章第一次发布时填写 `pubDatetime`。
- 已发布文章再次修改时更新 `modDatetime`。
- 草稿仍保持 `draft: true`，不因为提交而自动公开。
- Hook 只处理文章目录，不修改其他 Markdown 文件。

示例检查逻辑：

```sh
git diff --cached --name-only --diff-filter=ACM
```

脚本可以从暂存文件中筛选 `src/content/posts/` 下的 `.md` 和 `.mdx` 文件，再读取 frontmatter。只有字段缺失或确实需要更新时才修改文件。

## 日期格式

推荐使用带时区的 ISO 8601 格式：

```yaml
pubDatetime: 2026-08-30T12:00:00+08:00
modDatetime: 2026-08-30T18:30:00+08:00
```

这样本地开发、GitHub Actions 和 Vercel 在不同时区运行时仍能得到一致结果。

## 注意事项

自动修改日期的 Hook 必须可预测，并允许作者跳过不必要的更新时间。脚本修改文件后，还要重新把文件加入暂存区，否则 commit 中可能仍是旧版本。

本项目已经有一篇更完整的中文实践文章：[如何使用 Git Hooks 自动设置文章创建和修改日期](/posts/使用githooks自动设置文章创建和修改日期/)。
