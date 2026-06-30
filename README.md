# MemoryWiki Agent

  

基于 **Qwen Cloud** 的长期记忆 Agent。

  

**MemoryWiki Agent** 可以把原始资料、学习笔记和对话内容持续整理成一个可维护、可检索、可更新的 **Markdown Wiki**。它不是普通的 **RAG** 文档问答系统，而是一个会维护长期记忆、召回关键上下文、检测过期信息，并能将高价值回答写回知识库的 AI Agent。

  

本项目面向 **Qwen Cloud Global AI Hackathon** 的 **Track 1: MemoryAgent**。

  

## 一句话介绍

  

**MemoryWiki Agent 是一个基于 Qwen 的长期记忆 Agent，它把原始资料和对话持续整理成一个可查看、可复用、可演化的 Markdown Wiki。这个记忆层可以被 Agent 检索，可以被 Git 版本控制，也可以在 Obsidian 中可视化成知识图谱。**

  

## 核心理念

  

普通 **RAG** 通常是：

  

```text

query → retrieve chunks → answer

```

  

MemoryWiki Agent 是：

  

```text

source → update persistent wiki → query wiki → answer → optionally write back

```

  

普通 RAG 更像是临时查资料。  

MemoryWiki Agent 更像是持续维护一个长期知识库。

  

核心功能链路：

  

```text

Ingest → Wiki updated

Query → Memory recalled

Lint → Stale / contradiction detected

```

  

<details>

<summary>核心差异：MemoryWiki Agent vs 普通 RAG</summary>

  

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

  

核心差异：

  

```text

普通 RAG 主要是 retrieval。

MemoryWiki Agent 重点是 memory maintenance。

```

  

也就是说，系统不是每次都从零开始重新检索和推理，而是把知识逐步沉淀成一个可演化的长期记忆层。

  

</details>

  

## Obsidian-compatible Memory

  

MemoryWiki Agent 的长期记忆存储为普通 **Markdown files**。这意味着记忆层是开放、可查看、可编辑、可版本控制的。

  

这些 Markdown 文件可以直接作为 **Obsidian vault** 打开。系统生成的 topic pages、entity pages、source summaries 和 analysis pages 会通过 Markdown links / Obsidian-style backlinks 互相连接，从而形成可视化知识网络。

  

```text

raw source

→ generated wiki pages

→ cross-linked topics/entities

→ visual knowledge graph in Obsidian

```

  

**Obsidian 不是运行 Agent 的必要依赖。**  

它在本项目中被定位为一个强大的 **inspectable memory viewer**：用于展示 Agent 的长期记忆如何增长、连接和演化。

  

<details>

<summary>为什么使用 Obsidian 作为演示层？</summary>

  

MemoryWiki Agent 的核心卖点是：

  

```text

Agent 不只是回答问题，而是在持续维护一个可读、可查、可连接的 Markdown Wiki。

```

  

Obsidian 可以很好地展示这个过程：

  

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

<summary>Obsidian 页面格式示例</summary>

  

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

  

## Last Updated

  

2026-07-01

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

  |     |-- read source

  |     |-- extract entities/topics

  |     |-- generate source summary

  |     |-- update wiki pages

  |     |-- update index/log

  |

  |-- Query Agent

  |     |-- read index.md

  |     |-- retrieve relevant wiki pages

  |     |-- retrieve raw chunks if needed

  |     |-- answer with citations

  |

  |-- Memory Lint Agent

  |     |-- detect stale pages

  |     |-- detect contradictions

  |     |-- detect orphan pages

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

<summary>架构说明</summary>

  

项目分为四层：

  

### 1. Frontend

  

前端负责用户交互：

  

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

  

### 2. Backend

  

后端负责任务编排：

  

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

  

### 3. Memory Layer

  

记忆层是项目核心：

  

```text

Markdown Wiki: 长期结构化记忆

SQLite metadata: 记忆状态和元信息

Vector DB: 快速语义检索

```

  

### 4. Qwen Cloud

  

Qwen 模型负责：

  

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

<summary>Ingest 示例</summary>

  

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

  

这里的重点不是简单保存原文，而是让 Agent 把原始资料转化成结构化长期记忆。

  

</details>

  

<details>

<summary>Ingest Agent 工作流程</summary>

  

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

<summary>为什么 Markdown Wiki 是核心？</summary>

  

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

  

Vector DB 只是辅助检索，不是记忆本体。

  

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

<summary>Memory Recall 示例</summary>

  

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

  

这样用户可以看到 Agent 到底用了哪些长期记忆来回答问题。

  

</details>

  

<details>

<summary>Query Agent 工作流程</summary>

  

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

<summary>为什么需要 Forgetting？</summary>

  

MemoryAgent 不只是记住信息，还要能判断：

  

```text

哪些信息过期了

哪些信息互相矛盾

哪些信息可信度低

哪些页面没有被引用

哪些 topic 重复了

哪些 source 已经不再可靠

```

  

这属于：

  

```text

memory lifecycle management

```

  

也就是长期记忆的生命周期管理。

  

</details>

  

<details>

<summary>Memory Metadata 示例</summary>

  

每个 memory page 可以带 YAML metadata：

  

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

  

</details>

  

<details>

<summary>Memory Lint 输出示例</summary>

  

用户点击：

  

```text

Run Memory Lint

```

  

Agent 输出：

  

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

<summary>示例</summary>

  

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

<summary>最小可行技术栈</summary>

  

如果时间紧，MVP 可以使用：

  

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

  

先保证核心链路能跑通：

  

```text

Ingest → Wiki updated

Query → Memory recalled

Lint → Stale / contradiction detected

```

  

</details>

  

## API 设计

  

后端主要 API：

  

```text

POST /ingest

POST /chat

POST /lint

POST /save-answer

GET /wiki/tree

GET /wiki/page

```

  

<details>

<summary>API 说明</summary>

  

```text

POST /ingest

```

  

上传 source，并触发 Ingest Agent 更新 Wiki。

  

```text

POST /chat

```

  

用户提问，Query Agent 基于 Wiki memory 回答。

  

```text

POST /lint

```

  

触发 Memory Lint Agent，检查长期记忆健康状态。

  

```text

POST /save-answer

```

  

把高价值回答保存成 `wiki/analyses/` 下的 Markdown 页面。

  

```text

GET /wiki/tree

```

  

返回 Wiki 文件树，用于前端展示。

  

```text

GET /wiki/page

```

  

读取指定 Wiki 页面内容。

  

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

<summary>目录说明</summary>

  

```text

raw_sources/

```

  

存放原始资料，原则上不修改。

  

```text

wiki/

```

  

存放 Agent 生成和维护的长期记忆。

  

```text

index.md

```

  

内容索引，帮助 Agent 快速找到相关页面。

  

```text

log.md

```

  

时间线日志，记录 ingest、query、lint、update。

  

```text

topics/

```

  

概念页，例如：

  

```text

Memory Coalescing.md

GPU Memory.md

Retrieval-Augmented Generation.md

```

  

```text

entities/

```

  

实体页，例如：

  

```text

CUDA.md

Qwen.md

Alibaba Cloud.md

```

  

```text

sources/

```

  

原始资料的摘要页。

  

```text

analyses/

```

  

从对话中保存下来的高价值分析。

  

```text

data/

```

  

存放 SQLite metadata 和 Vector DB 文件。

  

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

<summary>为什么需要 Structured Update Plan？</summary>

  

如果让 LLM 直接改文件，可能出现：

  

```text

重复页面

覆盖旧内容

格式不一致

引用丢失

交叉链接混乱

新旧信息矛盾

```

  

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

  

例如：

  

```text

TCP vs UDP notes

Two-pointer algorithm notes

PETSc benchmark notes

CUDA memory coalescing article

Qwen API documentation notes

```

  

<details>

<summary>推荐 Demo 流程</summary>

  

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

  

</details>

  

<details>

<summary>示例 Demo 问题</summary>

  

用户问：

  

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

<summary>暂时不做的功能</summary>

  

MVP 阶段不建议做：

  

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

  

这些可以作为 future work。

  

</details>

  

## 主要风险

  

### 风险 1：项目变成普通 RAG

  

如果最后只是：

  

```text

上传文件 → embedding → 问答

```

  

项目会非常普通。

  

<details>

<summary>解决方式</summary>

  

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

  

</details>

  

### 风险 2：Markdown 更新变乱

  

LLM 自动写 Markdown 可能导致：

  

```text

文件重复

页面过长

格式漂移

旧内容被覆盖

引用关系混乱

```

  

<details>

<summary>解决方式</summary>

  

使用：

  

```text

structured update plan

simple page template

append-only log

Git version control

backend validation

```

  

</details>

  

### 风险 3：过度依赖 Obsidian

  

如果项目被理解成 Obsidian 自动整理脚本，会削弱 Agent 本身的价值。

  

<details>

<summary>解决方式</summary>

  

项目定位必须清楚：

  

```text

Agent 是主角

Markdown Wiki 是记忆层

Qwen Cloud 是大脑

Obsidian 是展示器

```

  

更准确的表达：

  

```text

Obsidian is not required to run the agent.

It is used as an inspectable memory viewer.

```

  

</details>

  

### 风险 4：功能太多导致 Demo 不稳

  

黑客松时间短，如果功能太多，最后容易每个功能都半成品。

  

<details>

<summary>解决方式</summary>

  

只保证三条主线稳定：

  

```text

Ingest → Wiki updated

Query → Memory recalled

Lint → Stale / contradiction detected

```

  

这三条能跑，就已经是一个完整的 MemoryAgent demo。

  

</details>

  

## 开发优先级

  

### 第一优先级

  

```text

Qwen API 跑通

FastAPI 后端跑通

Markdown Wiki 写入跑通

Obsidian-style links 生成跑通

Ingest Agent 跑通

Query Agent 跑通

```

  

### 第二优先级

  

```text

index.md 自动更新

log.md 自动追加

memory trace 展示

SQLite metadata

Chroma 检索

Obsidian vault demo

```

  

### 第三优先级

  

```text

Memory Lint

前端美化

Docker Compose

Demo video

Alibaba Cloud ECS deployment

Qwen-Agent 重构

```

  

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

  

## Future Work

  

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

  

## Final Pitch

  

**MemoryWiki Agent** is a Qwen-powered long-term memory agent that maintains an inspectable Markdown memory layer. The memory can be queried by the agent, version-controlled by Git, and visualized as a knowledge graph in Obsidian.

  
  

**MemoryWiki Agent 是一个基于 Qwen 的长期记忆 Agent。它维护一个可查看的 Markdown 记忆层，这个记忆层既可以被 Agent 检索，也可以被 Git 版本控制，还可以在 Obsidian 中可视化成知识图谱。**