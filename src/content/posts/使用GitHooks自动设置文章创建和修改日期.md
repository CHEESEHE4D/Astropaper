---
author: 黄文乐
pubDatetime: 2026-08-03
title: 如何使用 Git Hooks 自动设置文章创建和修改日期
featured: false
draft: false
tags:
  - AstroPaper
  - Git
  - 教程
description: 使用 Git Hooks 和 Husky 自动管理 AstroPaper 博客文章的创建时间与修改时间。
---

# 如何使用 Git Hooks 自动设置创建日期和修改日期

本文介绍如何使用 Git 的 `pre-commit hook`（提交前钩子），自动填写 AstroPaper 博客主题 frontmatter 中的创建时间（`pubDatetime`）和修改时间（`modDatetime`）。

## 目录

---

# 让它无处不在

Git Hooks 非常适合自动化各种任务，例如：

- 自动将分支名称添加到 commit message；
- 检查提交信息；
- 阻止提交包含明文密码等敏感信息。

不过 Git Hooks 最大的问题是：

> 客户端 Hook 是针对单台机器配置的。

例如：

```
电脑 A
├── Git Hook
└── 自动运行

电脑 B
└── 没有配置 Hook
```

换一台电脑后，原来的配置不会自动存在。

---

一种解决方法是：

创建一个 `hooks` 文件夹，然后手动复制到：

```
.git/hooks
```

目录。

或者创建软链接。

但是这些方法的问题是：

> 你必须记得手动配置，而这通常容易被遗忘。

---

由于 AstroPaper 使用 npm，因此可以利用一个叫 **Husky** 的工具。

Husky 可以帮助我们自动安装和管理 Git Hooks。

AstroPaper 项目已经预安装 Husky。

---

# Hook（钩子）

我们的目标是：

当执行：

```bash
git commit
```

时：

自动更新时间字段。

因此我们使用：

```
pre-commit hook
```

（提交前钩子）

如果项目没有配置，可以运行：

```bash
npx husky add .husky/pre-commit 'echo "This is our new pre-commit hook"'
```

创建。

---

进入：

```
hooks/pre-commit
```

文件。

我们可以加入以下代码。

---

# 编辑文章时自动更新时间

## 更新说明

新版 Hook 更智能：

- 草稿状态不会更新时间；
- 只有正式发布的文章才更新时间；
- 第一次发布时，可以将：

```yaml
draft: first
```

自动转换为：

```yaml
draft: false
```

---

## 更新修改时间 `modDatetime`

```bash
# 修改过的文件，更新 modDatetime

git diff --cached --name-status |
grep -i '^M.*\.md$' |
while read _ file; do

  filecontent=$(cat "$file")

  frontmatter=$(echo "$filecontent" | awk -v RS='---' 'NR==2{print}')

  draft=$(echo "$frontmatter" | awk '/^draft: /{print $2}')

  if [ "$draft" = "false" ]; then

    echo "$file modDateTime updated"

    cat $file |
    sed "/---.*/,/---.*/s/^modDatetime:.*$/modDatetime: $(date -u "+%Y-%m-%dT%H:%M:%SZ")/" > tmp

    mv tmp $file

    git add $file

  fi

done
```

---

# 代码解释

执行：

```bash
git diff --cached --name-status
```

会获取：

已经加入暂存区、准备提交的文件。

例如：

```text
A src/content/posts/example.md
```

其中：

- `A` 表示 Added（新增）
- `M` 表示 Modified（修改）

---

之后通过 grep 筛选：

只处理：

```
M 开头
.md 结尾
```

的 Markdown 文件。

也就是：

只更新时间已经存在的文章。

---

# 获取文章 Frontmatter

Markdown 文件顶部通常包含：

```yaml
---
title: 我的文章
pubDatetime: 2026-01-01
draft: false
---
```

这一部分称为：

```
frontmatter
```

代码：

```bash
filecontent=$(cat "$file")

frontmatter=$(echo "$filecontent" | awk -v RS='---' 'NR==2{print}')

draft=$(echo "$frontmatter" | awk '/^draft: /{print $2}')
```

作用：

1. 读取文件内容；
2. 使用 `---` 分割 frontmatter；
3. 获取 `draft` 状态。

---

之后根据 draft 状态：

## 情况 1：正式文章

如果：

```yaml
draft: false
```

则更新：

```yaml
modDatetime
```

为当前时间。

---

## 情况 2：第一次发布

如果：

```yaml
draft: first
```

则：

- 设置：

```yaml
draft: false
```

- 删除：

```yaml
modDatetime
```

---

## 情况 3：其他状态

不进行修改。

---

# 新文件自动添加发布时间

新增 Markdown 文件时：

检测：

```
A
```

状态。

然后自动修改：

```yaml
pubDatetime
```

代码：

```bash
git diff --cached --name-status |
egrep -i "^(A).*\.(md)$" |
while read a b; do

cat $b |
sed "/---.*/,/---.*/s/^pubDatetime:.*$/pubDatetime: $(date -u "+%Y-%m-%dT%H:%M:%SZ")/" > tmp

mv tmp $b

git add $b

done
```

---

# 使用 IDE 自动生成 Frontmatter

如果你的 IDE 支持 Snippet（代码片段），可以创建自定义模板。

例如输入：

```
post
```

自动生成：

```yaml
---
title:
pubDatetime:
description:
tags:
---
```

AstroPaper v4 默认会提供 VS Code snippet。

---

# 空的 modDatetime 设置

Astro 在编译 Markdown 时，需要知道 frontmatter 中允许哪些字段。

这些规则定义在：

```
src/content/config.ts
```

中。

如果希望允许：

```yaml
modDatetime:
```

为空，需要修改：

原本：

```ts
modDatetime: z.date().optional(),
```

改为：

```ts
modDatetime: z.date().optional().nullable(),
```

这样 `modDatetime` 可以为空。

---

另外还需要修改：

## Layout.astro

添加：

```ts
modDatetime?: Date | null;
```

---

## Datetime.tsx

修改：

```ts
modDatetime: string | Date | undefined | null;
```

---

# 总结

Git Hooks + Husky 可以让 AstroPaper 自动维护：

```yaml
pubDatetime
modDatetime
```

减少手动更新时间的工作。

不过对于刚开始搭建博客的阶段，这不是必须功能。

推荐优先完成：

1. 中文化博客界面；
2. 修改个人配置；
3. 发布第一批文章；
4. 等文章数量增加后，再加入自动化维护功能。
