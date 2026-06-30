# MemoryWiki Agent

基于 **Qwen Cloud** 的长期记忆 Agent。

**MemoryWiki Agent** 可以把原始资料、学习笔记和对话内容持续整理成一个可维护、可检索、可更新的 **Markdown Wiki**。它不是普通的 **RAG** 文档问答系统，而是一个会维护长期记忆、召回关键上下文、检测过期信息，并能将高价值回答写回知识库的 AI Agent。

本项目面向 **Qwen Cloud Global AI Hackathon** 的 **Track 1: MemoryAgent**。

> [!IMPORTANT]
> **MemoryWiki Agent 是一个基于 Qwen 的长期记忆 Agent。**  它维护一个可查看的 Markdown 记忆层，这个记忆层既可以被 Agent 检索，也可以被 Git 版本控制，还可以在 Obsidian 中可视化成知识图谱。

## 核心理念

普通 **RAG** 通常是：

```text
query → retrieve chunks → answer
```

MemoryWiki Agent 是：

```text
source → update persistent wiki → query wiki → answer → optionally write back
```

普通 RAG 更像是临时查资料。MemoryWiki Agent 更像是持续维护一个长期知识库。

> [!NOTE]
> 这个项目的核心叙事是：**Agent 是主角，Markdown Wiki 是记忆层，Qwen Cloud 是大脑，Obsidian 是展示器。**

## 核心功能链路

```text
Ingest → Wiki updated
Query → Memory recalled
Lint → Stale / contradiction detected
```

| Agent | 作用 | 输出 |
|---|---|---|
| **Ingest Agent** | 读取 source，并更新 Wiki | source summary、topic pages、entity pages、index.md、log.md |
| **Query Agent** | 基于长期记忆回答问题 | answer、citations、recalled memories |
| **Memory Lint Agent** | 检查记忆健康状态 | stale pages、contradictions、orphan pages、duplicate topics |

<details>
<summary>展开：MemoryWiki Agent 和普通 RAG 的差异</summary>

> [!NOTE]
> 普通 RAG 的重点是 **retrieval**。MemoryWiki Agent 的重点是 **memory maintenance**。

普通 RAG：

```text
上传文档
→ 切分 chunks
→ embedding
→ retrieve
→ answer
```

MemoryWiki Agent：

```text
上传 source
→ 生成 source summary
→ 抽取 topics / entities
→ 更新 Markdown Wiki
→ 维护 index.md / log.md
→ 查询时召回结构化记忆
→ 回答后可写回 Wiki
```

核心差异：系统不是每次都从零开始重新检索和推理，而是把知识逐步沉淀成一个可演化的长期记忆层。

</details>

## Obsidian-compatible Memory

MemoryWiki Agent 的长期记忆存储为普通 **Markdown files**。这些文件可以直接作为 **Obsidian vault** 打开。系统生成的 topic pages、entity pages、source summaries 和 analysis pages 会通过 Markdown links / Obsidian-style backlinks 互相连接，从而形成可视化知识网络。

```text
raw source
→ generated wiki pages
→ cross-linked topics/entities
→ visual knowledge graph in Obsidian
```

> [!IMPORTANT]
> **Obsidian 不是运行 Agent 的必要依赖。** 它在本项目中被定位为一个强大的 **inspectable memory viewer**，用于展示 Agent 的长期记忆如何增长、连接和演化。

<details>
<summary>展开：为什么使用 Obsidian 作为演示层</summary>

> [!TIP]
> Obsidian 可以把“长期记忆不是黑箱”这件事可视化出来。

Demo 中可以展示：

```text
1. 上传 source 前，Wiki 页面较少
2. 上传 source 后，Agent 生成新页面
3. 已有 topic/entity 页面被更新
4. 页面之间出现 [[双链]]
5. Graph View 展示知识网络变大
6. Query Agent 回答问题时显示 recalled memories
7. 高价值回答被保存到 wiki/analyses/
```

这可以让评委直观看到：

```text
AI memory is inspectable, reusable, and continuously improving.
```

</details>

<details>
<summary>展开：Obsidian 页面格式示例</summary>

> [!NOTE]
> Agent 生成 Markdown 页面时，应主动加入 YAML metadata、双链和 Sources 区域。

Topic page 示例：

```markdown
---
type: topic
created: 2026-07-01
updated: 2026-07-01
confidence: high
source_count: 2
status: active
tags:
  - memorywiki/topic
  - qwen-agent
---

# Memory Coalescing

## Summary

Memory coalescing is a GPU memory access optimization concept in [[CUDA]] and [[GPU Memory]].

## Related

- [[CUDA]]
- [[GPU Memory]]
- [[Memory Bandwidth]]
- [[Global Memory]]

## Sources

- [[cuda-memory-coalescing]]
```

Entity page 示例：

```markdown
---
type: entity
created: 2026-07-01
updated: 2026-07-01
status: active
tags:
  - memorywiki/entity
---

# CUDA

## Type

Technology

## Related Topics

- [[GPU Memory]]
- [[Memory Coalescing]]
- [[Thread Block]]
- [[Warp]]

## Sources

- [[cuda-memory-coalescing]]
```

</details>

## 系统架构

```text
User
  |
  v
Frontend
  |
  v
FastAPI Backend
  |
  |-- Ingest Agent
  |     |-- read source
  |     |-- extract entities/topics
  |     |-- generate source summary
  |     |-- update wiki pages
  |     |-- update index/log
  |
  |-- Query Agent
  |     |-- read index.md
  |     |-- retrieve relevant wiki pages
  |     |-- retrieve raw chunks if needed
  |     |-- answer with citations
  |
  |-- Memory Lint Agent
  |     |-- detect stale pages
  |     |-- detect contradictions
  |     |-- detect orphan pages
  |
  v
Memory Layer
  |-- Markdown Wiki
  |-- SQLite metadata
  |-- Vector DB
  |
  v
Qwen Cloud Model API
```

<details>
<summary>展开：架构说明</summary>

> [!NOTE]
> 系统分为四层：Frontend、Backend、Memory Layer、Qwen Cloud。

### Frontend

```text
source upload
chat interface
wiki tree
memory trace
lint report
save answer
```

推荐技术：

```text
Next.js + React + Tailwind CSS
```

### Backend

```text
file parsing
agent workflow
Qwen API call
Markdown read/write
SQLite metadata update
Vector DB retrieval
```

推荐技术：

```text
Python + FastAPI
```

### Memory Layer

```text
Markdown Wiki: 长期结构化记忆
SQLite metadata: 记忆状态和元信息
Vector DB: 快速语义检索
```

### Qwen Cloud

```text
summarization
topic extraction
entity extraction
reasoning
contradiction detection
answer generation
```

</details>

## 核心功能

### 1. Ingest Source

用户上传或粘贴一篇文章后，**Ingest Agent** 会读取 source，并把它整理进长期 Wiki 记忆。

```text
raw source
→ source summary
→ topic extraction
→ entity extraction
→ update wiki pages
→ update index.md
→ append log.md
```

<details>
<summary>展开：Ingest 示例与工作流程</summary>

> [!NOTE]
> 重点不是简单保存原文，而是让 Agent 把原始资料转化成结构化长期记忆。

如果用户上传一篇关于 **CUDA memory coalescing** 的文章，系统可能生成：

```text
wiki/
  index.md
  log.md
  sources/
    cuda-memory-coalescing.md
  topics/
    GPU Memory.md
    Memory Coalescing.md
  entities/
    CUDA.md
```

Ingest Agent 工作流程：

```text
1. 读取 source
2. 生成 source summary
3. 抽取 key topics
4. 抽取 key entities
5. 判断需要创建哪些 wiki pages
6. 判断需要更新哪些 wiki pages
7. 生成 structured update plan
8. 写入 Markdown Wiki
9. 更新 index.md
10. 追加 log.md
```

</details>

### 2. Persistent Wiki Memory

MemoryWiki Agent 把长期记忆保存为 Markdown 文件，而不是只存在向量数据库里。

```text
Markdown Wiki: long-term structured memory
Vector DB: retrieval acceleration
SQLite: metadata and status tracking
```

<details>
<summary>展开：为什么 Markdown Wiki 是核心</summary>

> [!IMPORTANT]
> Vector DB 只是辅助检索，不是记忆本体。

Markdown 的优势：

```text
可读性强
方便版本控制
可以直接放进 Git
可以被 Obsidian 浏览
可以被 Agent 修改
不依赖复杂数据库也能工作
```

本项目的核心是：

```text
Markdown Wiki as persistent memory
```

</details>

### 3. Query with Memory Recall

用户提问时，**Query Agent** 会先查找长期记忆，再生成回答。

```text
read index.md
→ retrieve relevant topic pages
→ retrieve relevant source summaries
→ inspect raw source if needed
→ answer with citations
```

<details>
<summary>展开：Memory Recall 示例与工作流程</summary>

> [!TIP]
> Memory Trace 可以让用户看到 Agent 到底用了哪些长期记忆来回答问题。

用户问：

```text
CUDA memory coalescing 为什么重要？
```

Agent 可以显示：

```text
Recalled memories:
- topics/Memory Coalescing.md
- topics/GPU Memory.md
- sources/cuda-memory-coalescing.md
- log entry 2026-07-01
```

Query Agent 工作流程：

```text
1. 读取 index.md
2. 找到相关 wiki pages
3. 检索相关 source summaries
4. 必要时回看 raw source
5. 生成 answer
6. 显示 recalled memories
7. 可选：把高价值回答保存回 Wiki
```

</details>

### 4. Memory Hygiene / Forgetting

长期记忆如果不维护，会逐渐变乱。因此本项目设计了 **Memory Lint Agent**，用于检查记忆健康状态。

```text
Find stale pages
Find contradictions
Find low-confidence claims
Find orphan pages
Find duplicate topics
Find missing cross-references
```

<details>
<summary>展开：Forgetting、Metadata 与 Lint 示例</summary>

> [!WARNING]
> MemoryAgent 不只是记住信息，还要能判断哪些信息已经过期、矛盾、低可信或不再可靠。

Memory page 可以带 YAML metadata：

```yaml
created: 2026-07-01
updated: 2026-07-02
confidence: high
source_count: 3
status: active
expires: null
```

字段含义：

```text
created: 创建时间
updated: 最近更新时间
confidence: 可信度
source_count: 支持该页面的 source 数量
status: active / stale / deprecated
expires: 可选过期时间
```

Memory Lint 输出示例：

```text
Potential stale memory:
topics/Qwen API.md was last updated before the latest source.

Suggested action:
Update this page with the new source or mark the old claim as outdated.
```

</details>

### 5. Save Useful Answers Back to Wiki

高价值对话可以变成长期知识。

```text
question → answer → save as wiki page
```

<details>
<summary>展开：保存回答示例</summary>

用户问：

```text
Compare ordinary RAG and MemoryWiki Agent.
```

Agent 回答后，可以保存为：

```text
wiki/analyses/RAG vs MemoryWiki.md
```

这样一来，对话结果不会消失在 chat history 里，而是变成可复用的长期记忆。

</details>

## 技术栈

| 模块 | 技术 | 优先级 |
|---|---|---|
| LLM | Qwen models on Qwen Cloud | 必须 |
| Backend | Python, FastAPI | 必须 |
| Agent orchestration | Custom tool loop / Qwen-Agent | 必须 |
| Long-term memory | Markdown file system | 必须 |
| Metadata | SQLite | 推荐 |
| Retrieval | Chroma / FAISS / pgvector | 推荐 |
| Frontend | Next.js / React / Tailwind CSS | 推荐 |
| File parsing | pathlib / pypdf / pymupdf | 推荐 |
| Visualization | Obsidian Graph View | 演示加分 |
| Deployment | Docker Compose / Alibaba Cloud ECS | 加分 |
| Demo | README / demo video / local app | 必须 |

<details>
<summary>展开：最小可行技术栈与 API 设计</summary>

> [!IMPORTANT]
> 先保证核心链路能跑通，再考虑前端美化、部署和框架重构。

MVP 技术栈：

```text
Python
FastAPI
Qwen Cloud API
Markdown files
SQLite
Chroma
Next.js
Tailwind CSS
Docker Compose
Obsidian as memory viewer
```

后端主要 API：

```text
POST /ingest
POST /chat
POST /lint
POST /save-answer
GET /wiki/tree
GET /wiki/page
```

API 作用：

```text
POST /ingest: 上传 source，并触发 Ingest Agent 更新 Wiki
POST /chat: 用户提问，Query Agent 基于 Wiki memory 回答
POST /lint: 触发 Memory Lint Agent，检查长期记忆健康状态
POST /save-answer: 把高价值回答保存成 wiki/analyses/ 下的 Markdown 页面
GET /wiki/tree: 返回 Wiki 文件树，用于前端展示
GET /wiki/page: 读取指定 Wiki 页面内容
```

</details>

## 项目目录结构

```text
memorywiki-agent/
  README.md
  docs/
    obsidian-note.md
  docker-compose.yml
  .env.example

  app/
    backend/
      main.py
      agents/
        ingest_agent.py
        query_agent.py
        lint_agent.py
      memory/
        wiki_store.py
        vector_store.py
        metadata_store.py
      parsers/
        markdown_parser.py
        pdf_parser.py
        text_parser.py

    frontend/
      package.json
      src/
        app/
        components/
        lib/

  memorywiki/
    raw_sources/
    wiki/
      index.md
      log.md
      topics/
      entities/
      sources/
      analyses/
    data/
      metadata.sqlite
      chroma/
```

<details>
<summary>展开：目录说明</summary>

```text
raw_sources/: 存放原始资料，原则上不修改
wiki/: 存放 Agent 生成和维护的长期记忆
index.md: 内容索引，帮助 Agent 快速找到相关页面
log.md: 时间线日志，记录 ingest、query、lint、update
topics/: 概念页，例如 Memory Coalescing.md
entities/: 实体页，例如 CUDA.md、Qwen.md、Alibaba Cloud.md
sources/: 原始资料的摘要页
analyses/: 从对话中保存下来的高价值分析
data/: 存放 SQLite metadata 和 Vector DB 文件
```

</details>

## 安全更新策略

LLM 不应该直接随意覆盖 Markdown 文件。MemoryWiki Agent 会先生成 **structured update plan**，后端验证后再真正写入文件。

```json
{
  "files_to_create": [],
  "files_to_update": [],
  "claims_to_add": [],
  "contradictions": [],
  "log_entry": ""
}
```

<details>
<summary>展开：为什么需要 Structured Update Plan</summary>

> [!WARNING]
> 如果让 LLM 直接改文件，可能出现重复页面、覆盖旧内容、格式不一致、引用丢失、交叉链接混乱、新旧信息矛盾等问题。

推荐流程：

```text
LLM proposes update plan
→ backend validates plan
→ apply file changes
→ update index.md
→ append log.md
```

这样可以让文件更新更稳定，也方便后续做 human review。

</details>

## Demo 场景

推荐使用真实学习资料作为 demo source。

```text
TCP vs UDP notes
Two-pointer algorithm notes
PETSc benchmark notes
CUDA memory coalescing article
Qwen API documentation notes
```

<details>
<summary>展开：推荐 Demo 流程与问题</summary>

> [!TIP]
> Demo 的重点是让评委看到 Wiki 真的在增长，Obsidian 图谱真的在变化，Agent 回答真的在召回长期记忆。

推荐流程：

```text
1. 在网页前端上传一篇 source
2. 展示 generated source summary
3. 展示 updated topic pages
4. 展示 updated index.md / log.md
5. 打开 Obsidian vault
6. 展示新页面和 [[双链]] 关系
7. 打开 Obsidian Graph View，展示知识网络增长
8. 回到网页前端提问
9. 展示 recalled memories
10. 运行 Memory Lint
11. 保存高价值回答到 wiki/analyses/
12. 回到 Obsidian 查看新增 analysis page
```

示例问题：

```text
我正在准备 AI engineering interview，基于我的当前 wiki memory，今天应该复习什么？
```

Agent 应该：

```text
召回算法笔记
召回计算机网络笔记
召回 HPC/PETSc 项目笔记
生成复习计划
显示 used memory pages
提供保存为 analysis page 的按钮
```

</details>

## MVP 范围

MVP 必须包含：

```text
Markdown upload
TXT upload
pasted text input
source summary generation
topic page generation
entity page generation
Obsidian-style links
index.md update
log.md update
chat with wiki memory
memory trace display
basic memory lint
save answer as wiki page
Qwen Cloud model integration
```

<details>
<summary>展开：暂时不做的功能</summary>

> [!NOTE]
> 这些功能可以作为 future work，不建议在 MVP 阶段投入太多时间。

```text
multi-user authentication
real-time collaboration
full Obsidian plugin
large-scale enterprise search
image understanding
video understanding
complex permission system
advanced graph database
automatic web crawling
```

</details>

## 主要风险

| 风险 | 问题 | 应对 |
|---|---|---|
| 变成普通 RAG | 只做上传、embedding、问答 | 必须展示 Wiki 页面创建、更新、召回和 lint |
| Markdown 更新变乱 | LLM 直接改文件容易覆盖、重复、格式漂移 | 使用 structured update plan、append-only log、Git version control |
| 过度依赖 Obsidian | 容易被理解成 Obsidian 自动整理脚本 | 明确 Obsidian 只是 viewer，Agent 才是主角 |
| Demo 不稳 | 功能太多导致半成品 | 只保证 Ingest、Query、Lint 三条主线稳定 |

<details>
<summary>展开：风险说明</summary>

> [!CAUTION]
> 最危险的是把项目做成普通 RAG。核心 demo 必须证明：Agent 在维护长期记忆，而不是只做文档问答。

Demo 必须展示：

```text
上传 source 后，Wiki 页面被创建
再上传 source 后，已有 Wiki 页面被更新
页面之间出现 Obsidian-style links
提问时，Agent 显示 recalled memories
Lint 时，Agent 检查 stale / contradiction
```

核心表达：

```text
This is not just retrieval.
The agent maintains a persistent, evolving wiki memory.
```

项目定位必须清楚：

```text
Agent 是主角
Markdown Wiki 是记忆层
Qwen Cloud 是大脑
Obsidian 是展示器
```

</details>

## 开发优先级

| 优先级 | 任务 |
|---|---|
| 第一优先级 | Qwen API、FastAPI、Markdown Wiki 写入、Obsidian-style links、Ingest Agent、Query Agent |
| 第二优先级 | index.md 自动更新、log.md 自动追加、memory trace、SQLite metadata、Chroma、Obsidian vault demo |
| 第三优先级 | Memory Lint、前端美化、Docker Compose、Demo video、Alibaba Cloud ECS、Qwen-Agent 重构 |

## 提交 Checklist

```text
Working demo
Qwen Cloud model integration
GitHub repository
README.md
docs/obsidian-note.md
Architecture diagram
Demo video
Obsidian vault demo
Clear Devpost description
Track 1 MemoryAgent positioning
Persistent memory explanation
Memory recall explanation
Memory hygiene explanation
Inspectable memory explanation
```

<details>
<summary>展开：Future Work</summary>

```text
Obsidian plugin integration
Git-based memory versioning
Human review mode
Team knowledge base mode
Automatic source freshness checking
Memory confidence scoring
Visual knowledge graph inside web app
Multi-agent memory debate
Alibaba Cloud ECS deployment
PostgreSQL and pgvector production backend
```

</details>

## Final Pitch

**MemoryWiki Agent** is a Qwen-powered long-term memory agent that maintains an inspectable Markdown memory layer. The memory can be queried by the agent, version-controlled by Git, and visualized as a knowledge graph in Obsidian.

中文版本：

**MemoryWiki Agent 是一个基于 Qwen 的长期记忆 Agent。它维护一个可查看的 Markdown 记忆层，这个记忆层既可以被 Agent 检索，也可以被 Git 版本控制，还可以在 Obsidian 中可视化成知识图谱。**
