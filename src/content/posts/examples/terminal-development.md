---
title: 我是如何用 React 开发终端风格作品集的
author: Sat Naing
pubDatetime: 2022-06-09T03:42:51Z
featured: false
draft: false
tags:
  - React
  - 作品集
  - 前端开发
description: 介绍终端风格个人作品集的界面设计、命令系统和实现思路。
---

终端风格作品集把传统导航变成命令输入体验。它很适合展示前端交互能力，但仍然需要照顾不熟悉命令行的访客。

## 设计命令

先定义一组简单、容易猜测的命令：

- `help`：显示帮助
- `about`：查看个人介绍
- `projects`：列出项目
- `contact`：显示联系方式
- `clear`：清空终端

页面首次打开时应主动显示提示，而不是让访客面对一个空白输入框。

## React 状态

可以用数组保存命令历史，用当前输入状态控制命令行。提交命令后，将输入和输出追加到历史记录中，再清空输入框。

```tsx
const [history, setHistory] = useState<Entry[]>([]);
const [command, setCommand] = useState("");

function runCommand(value: string) {
  setHistory(items => [...items, execute(value)]);
  setCommand("");
}
```

命令解析应忽略首尾空格，并对大小写做统一处理。未知命令要给出明确提示，例如“未找到命令，请输入 help”。

## 可访问性

终端效果不能牺牲基本可用性。输入框需要标签和清晰焦点状态；文字颜色必须有足够对比度；链接仍应支持键盘访问；重要内容最好同时提供普通导航入口。

## 部署

开发完成后运行测试和正式构建，再将项目推送到托管平台。终端界面只是展示形式，作品内容、加载速度和移动端体验仍然是核心。
