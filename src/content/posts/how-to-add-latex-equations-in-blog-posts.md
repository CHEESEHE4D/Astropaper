---
author: Alberto Perdomo
pubDatetime: 2024-09-08T20:58:52.737Z
modDatetime: 2025-03-22T09:25:46.734Z
title: 在 Astro 博客中添加 LaTeX 数学公式
draft: true
tags:
  - Astro
  - LaTeX
description: 使用 Markdown、KaTeX 以及 remark/rehype 插件在 Astro 文章中渲染数学公式。
---

技术文章经常需要展示数学公式。Astro 可以通过 `remark-math` 解析公式语法，再由 `rehype-katex` 将其渲染为网页内容。

## 安装依赖

```sh
pnpm add remark-math rehype-katex katex
```

## 配置 Astro

在 `astro.config.ts` 中导入插件，并加入 Markdown 配置：

```ts
import remarkMath from "remark-math";
import rehypeKatex from "rehype-katex";

export default defineConfig({
  markdown: {
    remarkPlugins: [remarkMath],
    rehypePlugins: [rehypeKatex],
  },
});
```

同时在全局样式入口中引入 KaTeX 样式：

```css
@import "katex/dist/katex.min.css";
```

## 在文章中书写公式

行内公式使用一对美元符号：

```md
质能方程是 $E = mc^2$。
```

独立公式使用两对美元符号：

```md
$$
\int_{-\infty}^{\infty} e^{-x^2}\,dx = \sqrt{\pi}
$$
```

完成配置后运行 `pnpm run build`。如果公式在开发环境正常、生产构建却缺少样式，应检查 KaTeX CSS 是否被全局入口实际引用。
