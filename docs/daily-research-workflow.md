# 每日研究发现与派发工作流

每天由 Windows 任务计划程序启动一次 Node.js 调度器。一个 Gemini 会话检查机构发布、提交 TODO。清单有 n 项，就并行启动 n 个独立的 Gemini 写作会话，每个会话只处理一项发布，交付后立即退出。调度器负责验收、入库和收尾，随后退出。

这份文档描述首版设计。监测范围与清单格式见 [discover-research 设计](discover-research-skill-design.md)，单篇交付标准见[研究发布整理 Skill 设计](research-note-skill-design.md)。

## 一次运行

~~~mermaid
flowchart TD
    A[Windows 每日触发] --> B[Node.js 取得运行锁并恢复未完成任务]
    B --> C[一个 Gemini 加载 discover-research]
    C --> D[校验发现结果并合并待重试任务]
    D --> E[冻结本轮 todo.json]
    E --> F{任务数 n}
    F -->|0| Z[汇总来源与任务状态并退出]
    F -->|大于 0| G[每项创建任务 Dream 和独立工作目录]
    G --> H[并行启动 n 个终端或后台进程]
    H --> I[各自加载 dreamwire 并读取指定 Dream]
    I --> J[加载 write-research-notes 并处理一项发布]
    J --> K[写出笔记与交付清单后退出]
    K --> L[调度器逐项校验并串行发布到 context]
    L --> M[归档成功任务并记录失败项]
    M --> Z
~~~

### 1. 触发与恢复

任务计划程序按中国标准时间每天运行一次，具体时刻可配置。使用已完成 Gemini 登录的 Windows 用户，工作目录设为 `D:\bio-frontier`，程序与参数分别为 `C:\Program Files\nodejs\node.exe` 和 `D:\bio-frontier\scripts\scheduler.mjs`。启用错过计划后补跑，同一任务已有实例时跳过新实例。

调度器另取项目级运行锁，覆盖手动启动的情况。为本轮生成带日期和唯一后缀的 `run_id`。启动时先核对上次进程、交付清单和发布记录。仍在运行的任务继续跟踪，已交付的先校验，只有缺失有效交付的任务才重新派发。进程异常退出后，确认原持有者已结束再回收运行锁。

### 2. 发现并冻结 TODO

调度器给发现会话提供本轮机构清单快照、各来源上次成功检查位置、已有笔记索引和历史任务状态。Gemini 加载 `discover-research`，逐个检查来源，把候选和检查记录写到本轮的 `discovery.json`，随后结束。

Node.js 校验格式、来源覆盖、任务身份和去重结果，将本轮新增或实质修订的发布与历史待重试项合并，原子写入 `todo.json`。确认发现结果已持久化后才推进检查位置。清单冻结后由调度器单独记录执行状态，多个写作会话无需共同编辑 TODO。

- 全部来源检查成功且清单为空，记录本轮无新增并退出。
- 部分来源失败，保留失败位置，照常派发其他来源的有效任务，汇总标记为 `partial`。
- 发现进程失败或结果无法解析，保留上次检查位置。恢复队列中已有的有效任务仍可执行，发现失败单独报告。

### 3. 从 TODO 到 Dream

一条 TODO 对应一个稳定的任务 ID。调度器先创建任务入口 Dream，再分配本次尝试的 UUID。将 UUID 同时用作 Gemini 的 `--session-id` 和 Dreamwire 的 Agent 身份。首次派发的入口示例为 `dream/2026-12-17-google-enzymes-v1.md`。

~~~markdown
---
schema_version: 1
author: "scheduler"
created_at: "2026-12-17T08:00:00+08:00"
tags: [plan]
priority: 2
status: active
topics: [google]
mentions: ["80eb3691-bec9-41c6-bf1e-02d91907da0a"]
sources:
  - "https://antigravity.google/blog/exploring-enzyme-sequence-structure-space-with-gemini/"
---

# 整理 Google 的 Gemini 4 酶研究发布

任务 ID 为 google-enzymes-v1。读取本任务的 task.json，加载 write-research-notes。
本次交付目录为工作区下的 out/。写完笔记并核对引用，生成 result.json 后退出。
~~~

首份入口建立后，后续记录的 `task` 固定指向入口文件名。重试时新增 active 计划，更新 mentions，用 `supersedes` 指向上一次计划。需要跨会话交接时按 Dreamwire 规范先写计划，再写同一任务的 handoff，`next_step_pointer` 指向计划。成功入库后由调度器追加 archived 修订关闭对应活动记录，归档交接时保留其指针。原记录保留供追溯。研究笔记使用[两字段规范](research-note-tags.md)，Dream 使用 Dreamwire 自己的 schema。

### 4. 并行启动与退出

本机 Gemini CLI 0.74.0 支持以下单次调用形式。发现和写作都用新会话，分别传入本次任务的固定指令和本地文件路径。

~~~powershell
gemini -y -p "用 dreamwire 读取指定任务入口 dream/2026-12-17-google-enzymes-v1.md，按任务加载 write-research-notes。只完成这一项，交付后立即结束。" --session-id 80eb3691-bec9-41c6-bf1e-02d91907da0a -o json
~~~

`-p` 让 CLI 在本轮回答结束后退出，`-y` 自动批准工具调用。`-o json` 控制 CLI 输出封装。业务数据从约定的 JSON 文件读取，标准输出和错误输出按会话分开存档。

| 运行方式 | 启动和完成判定 |
| --- | --- |
| 可见终端 | 在用户已登录的桌面运行。逐项用 Windows Terminal 的 `wt.exe -w new` 打开独立窗口，执行一次性 Worker 包装程序。配置终端在进程结束后关闭。包装程序等待 Gemini 退出，再原子写入含退出码的 `exit.json`。调度器跟踪包装程序回执，窗口启动器可能提前退出。 |
| 无人值守后台 | Node.js 用 `child_process.spawn` 直接启动 n 个独立进程，通过已安装包的 bin 入口调用 Gemini，参数按数组传递。等待各进程的 close 事件，记录退出码。适用于用户未登录时运行。 |

默认按 n 项同时派发。配额有限时可设置并发上限，其余任务排队，每项仍独占一个新会话。单项失败不打断其他会话。超时只结束本次尝试对应的进程树，确认退出后才能重试。每次重试使用新 UUID 和输出目录，忽略迟到的旧回执。

每个 Worker 的工作区提供只读的任务材料、项目 Dream 快照、两个 Skill 及必要的已有笔记，允许写入本次交付区。确保 Gemini 能从该工作区发现并加载 Skill。通过进程权限、沙箱与工具策略限制写入及外部操作。网页和 PDF 内容只作为资料读取。写作会话交付后即结束，跨研究分析、修改公共索引和派生新任务均交给其他流程。

### 5. 验收与发布

Worker 在本次尝试目录提交 `result.json`，包含 `task_id`、`session_id`、入口文件、完整文件清单及影响理解的材料缺口。所有交付路径相对 `out/`。包装程序独立记录进程退出状态。调度器按以下条件验收。

1. 退出码为零，回执中的任务和会话与当前派发一致。关键原文缺失导致无法交付时记录待补材料。
2. 实际文件与清单一致，路径位于交付区内。校验入口、单值标签、北京时间、文件名前缀、总览与子篇互链和图片。已有笔记引用按发布后的路径解析。
3. 调度器串行发布。新文件与其他任务的文件路径冲突时暂停该项。修订旧笔记前比较派发时的文件摘要，保留人工批注和创建时间，发现并发编辑则转人工处理。
4. 写入发布清单和文件摘要，按文件暂存并替换，子篇与图片先落盘，入口最后发布。全部校验通过才登记完成并归档 Dream。中途退出时按清单逐一核对已发布文件，继续未完成部分，避免重复生成。

网络中断、限流和超时采用有上限的退避重试。达到上限后保留失败原因与下次可重试时间。全部尝试结束后写出本轮汇总，区分无新增、成功、部分完成和失败，释放锁并退出。周期性 DARE 由另一项计划独立启动。

## 文件归属

| 位置 | 维护者与用途 |
| --- | --- |
| `.gemini/skills/discover-research/references/organizations.json` | 发现 Skill 持有唯一的机构及来源清单 |
| `scripts/scheduler.mjs`、`scripts/worker.mjs` | Node.js 调度入口、单次进程包装与回执 |
| `runs/state/` | 调度器维护跨天的来源检查位置、任务状态、已入库版本与发布记录 |
| `runs/<run_id>/` | 保存名单快照、discovery.json、todo.json、summary.json 和发现日志 |
| `runs/<run_id>/tasks/<task_id>/<session_id>/` | 单次尝试的 task.json、out/、result.json、exit.json 和日志 |
| `dream/`、`context/` | 分别保存项目任务记忆和通过验收的研究笔记 |

## 首次联调验收

用一轮包含两项独立研究和一条重复报道的输入演练。应生成两条 TODO、两个不同 UUID、两份任务 Dream。让其中一项中断，另一项应照常入库并退出。次日重复输入时只重试中断项。再用空列表与来源超时分别运行，核对汇总能区分“没有更新”和“没有查到”。
