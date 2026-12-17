# 研究笔记标签

本规范适用于后续写入 `context/` 的研究笔记。每个 Markdown 文件在 YAML frontmatter 中只能有一个标签，取值为 `source`、`evidence` 或 `conclusion`。如果同一份草稿符合多个标签，把它拆成各自能独立阅读的笔记，再用 Obsidian 双链连接。

| 标签 | 使用时机 |
| --- | --- |
| `source` | 整理当前处理的研究发布。需要精读的研究、对该研究的局部拆解，以及在一篇笔记中完整讲解的研究，都使用这个标签。 |
| `evidence` | AI 为当前研究问题主动使用 Web 工具或 MCP 搜索，并把从当前研究之外找到的材料整理成证据笔记时使用。记下原始链接及它支持或质疑的主张。 |
| `conclusion` | 对已有笔记做总结。输入可以是一个或多个 `source`、`evidence` 或 `conclusion`，并通过双链标出所依据的笔记。 |

例如，拆解当前论文的某一节时，子笔记仍用 `source`。如果需要另查一篇独立论文来核对某个说法，把外部材料另写为 `evidence`。综合两者得出的总结写在 `conclusion` 中。

[单篇研究笔记](../context/2026-12-15-openai-preserving-human-understanding.md)和[总结笔记](../context/2026-11-28-conclusions-on-openai-gpt6-protein-design.md)展示了已有笔记的组织方式。后续写研究整理 skill 时，由 skill 规定如何判断哪些发布值得精读、如何拆解，以及如何在单篇内讲清并保留必要细节。

## Frontmatter 写法

在新笔记开头写入 `tags` 和 `time` 两个字段。

~~~yaml
---
tags: source
time: "2026-12-17 09:30:00"
---
~~~

`tags` 使用单个字符串。`time` 记录笔记创建时间，使用中国标准时间（CST，UTC+08:00），格式为 `yyyy-mm-dd hh:mm:ss`，使用 24 小时制和双引号。

## 文件命名

文件名使用 `yyyy-mm-dd-<file-name>.md`。日期前缀取 `time` 中的中国标准时间日期，例如 `2026-12-17-research-note.md`。
