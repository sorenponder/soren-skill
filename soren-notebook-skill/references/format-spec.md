# 笔记格式规范

## 适用范围

规范文件和可追溯信息，不规定正文观点、篇幅、语气或章节结构。优先沿用目标笔记库已经存在且一致的约定；只有在没有既有约定时才使用本文件的默认值。

## 基础文件格式

- 使用 UTF-8 编码的 `.md` 文件作为默认格式。
- 使用标准 Markdown 编写正文；目标明确为 Obsidian 时才使用 Obsidian 专属语法。
- 不为追求格式统一而改写用户未要求修改的正文。
- 保持换行、列表和代码块合法，避免无意义的尾随空格与空标题。

## 文件名

- 优先保留笔记库现有的命名规则。
- 没有既有规则时，使用简短、稳定、可识别的标题作为文件名，并保留用户使用的语言。
- 只有日记、会议记录等时间驱动型笔记才默认使用 `YYYY-MM-DD-主题.md`。
- 避免创建 `副本`、`final`、`v2` 等含义不明的重复文件；先按管理流程查找可更新的现有笔记。
- 在 Windows 或 OneDrive 中避免 `< > : " / \ | ? *`、结尾句点和结尾空格。

## Frontmatter

为需要长期管理的笔记使用 YAML frontmatter。最小结构如下：

```yaml
---
title: "笔记标题"
created: "YYYY-MM-DD"
updated: "YYYY-MM-DD"
---
```

按实际信息添加可选字段，不要为了填满模板而编造值：

```yaml
type: "note"
sources:
  - "https://example.com/source"
tags:
  - "example"
aliases:
  - "其他名称"
```

执行规则：

- `title`、`created`、`updated` 用于新建且需要长期管理的笔记。
- 修改既有笔记时更新 `updated`，保留原始 `created`。
- 只有笔记依赖外部材料时才添加 `sources`；保存真实 URL、文件标识或文献标识。
- `type`、`tags`、`aliases` 属于可选分类信息；没有现成分类体系或用户指示时不要自行发明。
- 沿用既有日期精度和字段名称，不为统一格式强制迁移整个笔记库。

## 链接

- 外部网页使用标准 Markdown 链接：`[说明文字](https://example.com)`。
- 普通 Markdown 笔记库默认使用相对路径链接：`[相关笔记](../folder/note.md)`。
- 目标明确为 Obsidian 时，可使用 `[[笔记名称]]`、`[[笔记名称#标题]]` 和 `![[附件.png]]`。
- 不自动创建大量推测性链接；只链接真实存在、与当前内容明确相关的文件。
- 重命名或移动文件后，按管理流程检查并更新受影响的内部链接。

## 来源与引用

- 对转述内容保留可识别来源；同一笔记使用多个来源时，使每条重要信息能够回溯到对应来源。
- 直接引用保持原文，不把改写内容放进引号。
- 能确定时记录页码、章节、段落、时间戳或小节；不能确定时不要猜测。
- 本地来源优先保存可迁移的相对路径或稳定标识，避免写入只在一台电脑有效的绝对路径。

## 附件

- 优先沿用笔记库现有附件目录。
- 没有既有约定时，将附件放入笔记库根目录下的 `assets/`，并使用相对路径引用。
- 不复制同一附件生成多个名称相近的副本；写入前按文件名和内容标识检查重复。
- 不移动或重命名附件，除非同步更新所有已知引用。

## 写入后检查

- 文件名在目标系统中合法。
- YAML frontmatter 可以解析，日期和列表格式一致。
- 内部链接指向预期文件，外部链接保留原始地址。
- 引用与转述能够区分，定位信息没有被猜测。
- 附件使用可迁移路径，不依赖无关的本机绝对目录。

## 设计参考

概念级参考：

- [kepano/obsidian-skills — obsidian-markdown](https://github.com/kepano/obsidian-skills/blob/main/skills/obsidian-markdown/SKILL.md)
- [kepano/obsidian-skills — obsidian-cli](https://github.com/kepano/obsidian-skills/blob/main/skills/obsidian-cli/SKILL.md)
