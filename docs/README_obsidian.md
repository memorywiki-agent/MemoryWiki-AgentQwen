# MemoryWiki Agent 项目笔记

> [!summary]- 核心要点
> **MemoryWiki Agent** 是一个基于 **Qwen Cloud** 的长期记忆 Agent。
> 
> 它不是普通的 **RAG**，而是把用户上传的资料、笔记和对话，持续整理成一个可维护、可检索、可更新的 **Markdown Wiki**。
> 
> 核心价值：
> 
> ```text
> Ingest → Wiki updated
> Query → Memory recalled
> Lint → Stale / contradiction detected
> ```
> 
> 一句话：
> 
> **普通 RAG 是临时检索，MemoryWiki Agent 是长期知识生长系统。**

---

## 1. 项目定位

这个项目适合参加 **Qwen Cloud Global AI Hackathon** 的 **Track 1: MemoryAgent**。

它的重点不是做一个普通文档问答系统，而是做一个具有长期记忆能力的 Agent。

> [!important]- 需要了解
> Track 1: **MemoryAgent** 关注的是：
> 
> - **Persistent memory**：长期记忆
>     
> - **Cross-session memory**：跨会话记忆
>     
> - **Memory retrieval**：记忆检索
>     
> - **Memory forgetting**：遗忘机制
>     
> - **Limited context recall**：有限上下文中的关键记忆召回
>     
> 
> 所以项目必须强调：
> 
> ```text
> The agent maintains a persistent, evolving wiki memory.
> ```
> 
> 也就是：
> 
> ```text
> Agent 不只是检索资料，而是在持续维护一个可演化的长期记忆层。
> ```

---

## 2. 核心问题

普通 RAG 的流程是：

```text
query → retrieve chunks → answer
```

MemoryWiki Agent 的流程是：

```text
source → update persistent wiki → query wiki → answer → optionally write back
```

> [!question]- 为什么普通 RAG 不够？  
> 普通 **RAG** 的问题是：
> 
> - 每次查询都重新检索 raw chunks
>     
> - 系统不会真正“积累”知识
>     
> - 多篇文档之间的关系需要每次重新推理
>     
> - 旧信息、新信息、矛盾信息不容易被管理
>     
> - 对话里的高价值结论容易消失在 chat history 里
>     
> 
> 所以普通 RAG 更像是：
> 
> ```text
> 临时查资料
> ```
> 
> 而 MemoryWiki Agent 更像是：
> 
> ```text
> 长期维护一个知识库
> ```

> [!summary]- 项目差异点  
> 普通 RAG：
> 
> ```text
> 上传文档
> → 切 chunk
> → embedding
> → retrieve
> → answer
> ```
> 
> MemoryWiki Agent：
> 
> ```text
> 上传 source
> → 生成 source summary
> → 抽取 topics / entities
> → 更新 Markdown Wiki
> → 维护 index.md / log.md
> → 查询时召回结构化记忆
> → 回答后可写回 Wiki
> ```

---

## 3. 项目总架构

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

> [!note]- 架构分层  
> 项目可以分成四层：
> 
> ## 1. Frontend
> 
> 前端负责：
> 
> - 上传 source
>     
> - 和 Agent 对话
>     
> - 浏览 Wiki tree
>     
> - 查看 memory trace
>     
> - 触发 memory lint
>     
> 
> ## 2. Backend
> 
> 后端负责：
> 
> - 文件解析
>     
> - Agent 编排
>     
> - Qwen API 调用
>     
> - Markdown 文件读写
>     
> - SQLite metadata 管理
>     
> - Vector DB 检索
>     
> 
> ## 3. Memory Layer
> 
> 记忆层包括：
> 
> - Markdown Wiki
>     
> - SQLite metadata
>     
> - Vector DB
>     
> 
> ## 4. Qwen Cloud
> 
> Qwen 模型负责：
> 
> - Summarization
>     
> - Topic extraction
>     
> - Entity extraction
>     
> - Reasoning
>     
> - Contradiction detection
>     
> - Answer generation
>     

---

## 4. 核心功能

### 4.1 Ingest Source

用户上传或粘贴一篇文章后，Agent 自动处理并更新 Wiki。

```text
raw source
→ source summary
→ topic extraction
→ entity extraction
→ update wiki pages
→ update index.md
→ append log.md
```

> [!example]- 示例理解  
> 如果用户上传一篇关于 **CUDA memory coalescing** 的文章，系统可能生成：
> 
> ```text
> wiki/
>   index.md
>   log.md
>   sources/
>     cuda-memory-coalescing.md
>   topics/
>     GPU Memory.md
>     Memory Coalescing.md
>   entities/
>     CUDA.md
> ```
> 
> 这里的重点不是“把原文存起来”，而是：
> 
> ```text
> Agent 把原始资料消化成结构化长期记忆。
> ```

> [!important]- Ingest Agent 要做什么？  
> **Ingest Agent** 的任务：
> 
> ```text
> 1. 读取 source
> 2. 生成 source summary
> 3. 抽取 key topics
> 4. 抽取 key entities
> 5. 判断哪些 wiki pages 需要创建
> 6. 判断哪些 wiki pages 需要更新
> 7. 生成 structured update plan
> 8. 写入 Markdown Wiki
> 9. 更新 index.md
> 10. 追加 log.md
> ```

---

### 4.2 Persistent Wiki Memory

记忆不是只存在向量数据库里，而是以 Markdown Wiki 的形式长期保存。

```text
Markdown Wiki: 长期结构化记忆
Vector DB: 快速检索辅助
SQLite: metadata 和状态管理
```

> [!summary]- 为什么用 Markdown？  
> Markdown 的好处：
> 
> - 可读性强
>     
> - 易于版本控制
>     
> - 可以直接放进 Git
>     
> - 可以被 Obsidian 浏览
>     
> - 可以被 Agent 修改
>     
> - 不依赖复杂数据库也能工作
>     
> 
> 本项目的核心不是 Vector DB，而是：
> 
> ```text
> Markdown Wiki as persistent memory
> ```

> [!warning]- 常见误区  
> 不要把项目做成：
> 
> ```text
> 上传文件 → embedding → 问答
> ```
> 
> 这样会变成普通 RAG。
> 
> 必须展示：
> 
> ```text
> 上传资料后，Wiki 页面真的被创建、更新、引用、维护。
> ```

---

### 4.3 Query with Memory Recall

用户提问时，Agent 先检索 Wiki 记忆，再生成回答。

```text
read index.md
→ retrieve relevant topic pages
→ retrieve relevant source summaries
→ inspect raw source if needed
→ answer with citations
```

> [!example]- Memory Trace 示例  
> 用户问：
> 
> ```text
> CUDA memory coalescing 为什么重要？
> ```
> 
> Agent 可以显示：
> 
> ```text
> Recalled memories:
> - topics/Memory Coalescing.md
> - topics/GPU Memory.md
> - sources/cuda-memory-coalescing.md
> - log entry 2026-07-01
> ```
> 
> 这样用户能看到：
> 
> ```text
> Agent 到底用了哪些长期记忆来回答。
> ```

> [!important]- Query Agent 要做什么？  
> **Query Agent** 的任务：
> 
> ```text
> 1. 读取 index.md
> 2. 找到相关 wiki pages
> 3. 检索相关 source summaries
> 4. 必要时回看 raw source
> 5. 生成 answer
> 6. 显示 recalled memories
> 7. 可选：把高价值回答保存回 Wiki
> ```

---

### 4.4 Memory Hygiene / Forgetting

长期记忆必须能维护，否则 Wiki 会越来越乱。

Memory Lint Agent 负责检查记忆健康状态。

```text
Find stale pages
Find contradictions
Find low-confidence claims
Find orphan pages
Find duplicate topics
Find missing cross-references
```

> [!important]- 为什么需要 Forgetting？  
> **MemoryAgent** 不是只会记住，还要会判断：
> 
> - 哪些信息过期了
>     
> - 哪些信息互相矛盾
>     
> - 哪些信息可信度低
>     
> - 哪些页面没有被引用
>     
> - 哪些 topic 重复了
>     
> 
> 这就是 **memory lifecycle management**。

> [!example]- Metadata 示例  
> 每个 memory page 可以带 YAML metadata：
> 
> ```yaml
> created: 2026-07-01
> updated: 2026-07-02
> confidence: high
> source_count: 3
> status: active
> expires: null
> ```
> 
> 字段含义：
> 
> - `created`：创建时间
>     
> - `updated`：最近更新时间
>     
> - `confidence`：可信度
>     
> - `source_count`：支持该页面的 source 数量
>     
> - `status`：状态，例如 active / stale / deprecated
>     
> - `expires`：可选过期时间
>     

> [!example]- Memory Lint 输出示例  
> 用户点击：
> 
> ```text
> Run Memory Lint
> ```
> 
> Agent 输出：
> 
> ```text
> Potential stale memory:
> topics/Qwen API.md was last updated before the latest source.
> 
> Suggested action:
> Update this page with the new source or mark the old claim as outdated.
> ```

---

### 4.5 Save Useful Answers Back to Wiki

高价值对话可以变成长期知识。

```text
question → answer → save as wiki page
```

> [!example]- 示例  
> 用户问：
> 
> ```text
> Compare ordinary RAG and MemoryWiki Agent.
> ```
> 
> Agent 回答后，可以保存为：
> 
> ```text
> wiki/analyses/RAG vs MemoryWiki.md
> ```
> 
> 这样一来：
> 
> ```text
> 聊天结果不会消失，而是变成可复用的长期记忆。
> ```

---

## 5. 推荐技术栈

|模块|技术|优先级|
|---|---|---|
|LLM|Qwen models on Qwen Cloud|必须|
|Backend|Python, FastAPI|必须|
|Agent orchestration|Custom tool loop / Qwen-Agent|必须|
|Long-term memory|Markdown file system|必须|
|Metadata|SQLite|推荐|
|Retrieval|Chroma / FAISS / pgvector|推荐|
|Frontend|Next.js / React / Tailwind CSS|推荐|
|File parsing|pathlib / pypdf / pymupdf|推荐|
|Deployment|Docker Compose / Alibaba Cloud ECS|加分|
|Demo|README / demo video / local app|必须|

> [!important]- 最小技术栈  
> 如果时间紧，最小可行技术栈：
> 
> ```text
> Python
> FastAPI
> Qwen Cloud API
> Markdown files
> SQLite
> Chroma
> Next.js
> Tailwind CSS
> Docker Compose
> ```

---

## 6. 前端设计

推荐：

```text
Next.js + React + Tailwind CSS
```

> [!note]- 页面布局  
> 可以设计成三栏：
> 
> ```text
> Left: source list + wiki tree
> Center: chat interface
> Right: memory trace + updated files + lint report
> ```
> 
> 核心页面元素：
> 
> - Source upload
>     
> - Chat box
>     
> - Wiki tree
>     
> - Memory trace
>     
> - Updated files panel
>     
> - Memory lint button
>     
> - Save answer button
>     

> [!tip]- Demo 重点  
> 前端不要追求复杂。
> 
> 只要能清晰展示这三件事：
> 
> ```text
> 1. 上传资料后 Wiki 真的更新了
> 2. 提问时 Agent 真的召回了记忆
> 3. Lint 能发现 stale / contradiction
> ```

---

## 7. 后端设计

推荐：

```text
Python + FastAPI
```

主要 API：

```text
POST /ingest
POST /chat
POST /lint
POST /save-answer
GET /wiki/tree
GET /wiki/page
```

> [!note]- Backend 职责  
> 后端负责：
> 
> ```text
> 文件上传
> 文本解析
> Qwen API 调用
> Agent workflow
> Markdown 文件读写
> SQLite metadata 更新
> Vector DB 检索
> Wiki tree 返回
> ```

---

## 8. LLM / Agent 层

项目必须使用 **Qwen Cloud** 上的 Qwen 模型。

可以有两种路线。

> [!summary]- 方案 A：OpenAI-compatible API  
> 最快路线：
> 
> ```text
> OpenAI-compatible API
> + Alibaba Cloud Model Studio base_url
> + Qwen model name
> ```
> 
> 优点：
> 
> - 上手快
>     
> - 代码简单
>     
> - 适合 MVP
>     
> 
> 缺点：
> 
> - 官方 Agent 生态体现较弱
>     

> [!summary]- 方案 B：Qwen-Agent  
> 更贴 Qwen 生态：
> 
> ```text
> Qwen-Agent
> + tool calling
> + memory tools
> + custom file tools
> ```
> 
> 优点：
> 
> - 更像正式 Agent 项目
>     
> - 更容易讲 architecture depth
>     
> 
> 缺点：
> 
> - 学习成本更高
>     
> - 容易拖慢开发
>     

> [!important]- 推荐路线  
> 黑客松 MVP 推荐：
> 
> ```text
> 先用 OpenAI-compatible API 跑通
> 有余力再包装成 Qwen-Agent
> ```
> 
> 不要一开始就陷入框架学习。

---

## 9. Memory Storage 设计

推荐组合：

```text
Markdown files + SQLite metadata + Chroma vector index
```

> [!summary]- 三层记忆
> 
> ## 1. Markdown Wiki
> 
> 负责长期结构化记忆。
> 
> ```text
> wiki/topics/
> wiki/entities/
> wiki/sources/
> wiki/analyses/
> ```
> 
> ## 2. SQLite
> 
> 负责 metadata。
> 
> ```text
> page_path
> created_at
> updated_at
> confidence
> status
> source_count
> ```
> 
> ## 3. Vector DB
> 
> 负责快速检索。
> 
> ```text
> query → relevant wiki pages
> ```

> [!warning]- 不要让 Vector DB 喧宾夺主  
> Vector DB 只是辅助检索。
> 
> 项目真正的核心是：
> 
> ```text
> 可读、可维护、可演化的 Markdown Wiki memory
> ```

---

## 10. 文件处理

支持优先级：

```text
Priority 1: Markdown / TXT / pasted text
Priority 2: PDF
Priority 3: Web URL
```

> [!note]- 推荐工具
> 
> ```text
> Markdown/TXT: pathlib
> PDF: pypdf 或 pymupdf
> URL: trafilatura 或 readability-lxml
> ```
> 
> MVP 阶段不建议做：
> 
> - 图片理解
>     
> - 视频理解
>     
> - 音频理解
>     
> - 复杂网页爬取
>     
> - 多用户权限系统
>     

---

## 11. 项目目录结构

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

> [!note]- 目录解释  
> `raw_sources/`
> 
> 存放原始资料，原则上不修改。
> 
> `wiki/`
> 
> 存放 Agent 生成和维护的长期记忆。
> 
> `index.md`
> 
> 内容索引，帮助 Agent 快速找到相关页面。
> 
> `log.md`
> 
> 时间线日志，记录 ingest、query、lint、update。
> 
> `topics/`
> 
> 概念页，例如 `Memory Coalescing.md`。
> 
> `entities/`
> 
> 实体页，例如 `CUDA.md`、`Qwen.md`。
> 
> `sources/`
> 
> 原始资料的摘要页。
> 
> `analyses/`
> 
> 从对话中保存下来的高价值分析。

---

## 12. 安全更新策略

LLM 不应该直接随意覆盖 Markdown 文件。

推荐让 LLM 先输出 **structured update plan**。

```json
{
  "files_to_create": [],
  "files_to_update": [],
  "claims_to_add": [],
  "contradictions": [],
  "log_entry": ""
}
```

> [!warning]- 为什么需要 update plan？  
> 如果直接让 LLM 改文件，可能出现：
> 
> - 重复页面
>     
> - 覆盖旧内容
>     
> - 格式不一致
>     
> - 引用丢失
>     
> - 交叉链接混乱
>     
> - 新旧信息矛盾
>     
> 
> 所以正确流程应该是：
> 
> ```text
> LLM proposes update plan
> → backend validates plan
> → apply file changes
> → update index
> → append log
> ```

---

## 13. Demo 设计

推荐用自己的学习资料做 Demo。

例如：

```text
TCP vs UDP notes
Two-pointer algorithm notes
PETSc benchmark notes
CUDA memory coalescing article
Qwen API documentation notes
```

> [!example]- Demo 流程
> 
> ```text
> 1. 上传一篇 source
> 2. 展示 generated source summary
> 3. 展示 updated topic pages
> 4. 展示 updated index.md / log.md
> 5. 提一个问题
> 6. 展示 recalled memories
> 7. 运行 Memory Lint
> 8. 保存一个高价值回答到 wiki/analyses/
> ```

> [!example]- Demo 问题  
> 用户问：
> 
> ```text
> 我正在准备 AI engineering interview，基于我的当前 wiki memory，今天应该复习什么？
> ```
> 
> Agent 应该：
> 
> - 召回算法笔记
>     
> - 召回计算机网络笔记
>     
> - 召回 HPC/PETSc 项目笔记
>     
> - 生成复习计划
>     
> - 显示 used memory pages
>     
> - 提供保存为 analysis page 的按钮
>     

---

## 14. MVP 范围

> [!important]- MVP 必须包含
> 
> ```text
> Markdown upload
> TXT upload
> pasted text input
> source summary generation
> topic page generation
> entity page generation
> index.md update
> log.md update
> chat with wiki memory
> memory trace display
> basic memory lint
> save answer as wiki page
> Qwen Cloud model integration
> ```

> [!note]- MVP 暂时不做
> 
> ```text
> multi-user authentication
> real-time collaboration
> full Obsidian plugin
> large-scale enterprise search
> image understanding
> video understanding
> complex permission system
> advanced graph database
> automatic web crawling
> ```

---

## 15. 最大风险

### 15.1 风险一：做成普通 RAG

> [!warning]- 问题  
> 如果最后只是：
> 
> ```text
> 上传文件 → embedding → 问答
> ```
> 
> 那项目会非常普通。

> [!tip]- 解决办法  
> Demo 必须展示：
> 
> ```text
> 上传 source 后，Wiki 页面被创建
> 再上传 source 后，已有 Wiki 页面被更新
> 提问时，Agent 显示 recalled memories
> Lint 时，Agent 检查 stale / contradiction
> ```

---

### 15.2 风险二：Markdown 更新变乱

> [!warning]- 问题  
> LLM 自动写 Markdown 可能导致：
> 
> - 文件重复
>     
> - 页面过长
>     
> - 格式漂移
>     
> - 旧内容被覆盖
>     
> - 引用关系混乱
>     

> [!tip]- 解决办法  
> 使用：
> 
> ```text
> structured update plan
> simple page template
> append-only log
> Git version control
> backend validation
> ```

---

### 15.3 风险三：功能太多导致 Demo 不稳

> [!warning]- 问题  
> 黑客松时间短，如果想做太多功能，最后很容易每个都半成品。

> [!tip]- 解决办法  
> 只保证三条主线稳定：
> 
> ```text
> Ingest → Wiki updated
> Query → Memory recalled
> Lint → Stale / contradiction detected
> ```
> 
> 这三条能跑，就已经是一个完整 MemoryAgent Demo。

---

## 16. 开发优先级

> [!important]- 第一优先级
> 
> ```text
> Qwen API 跑通
> FastAPI 后端跑通
> Markdown Wiki 写入跑通
> Ingest Agent 跑通
> Query Agent 跑通
> ```

> [!important]- 第二优先级
> 
> ```text
> index.md 自动更新
> log.md 自动追加
> memory trace 展示
> SQLite metadata
> Chroma 检索
> ```

> [!note]- 第三优先级
> 
> ```text
> Memory Lint
> 前端美化
> Docker Compose
> Demo video
> Alibaba Cloud ECS deployment
> Qwen-Agent 重构
> ```

---

## 17. 最终提交 Checklist

```text
Working demo
Qwen Cloud model integration
GitHub repository
README.md
docs/obsidian-note.md
Architecture diagram
Demo video
Clear Devpost description
Track 1 MemoryAgent positioning
Persistent memory explanation
Memory recall explanation
Memory hygiene explanation
```

> [!summary]- 最终 Pitch  
> **MemoryWiki Agent** is a Qwen-powered long-term memory agent that turns raw sources and conversations into a persistent, self-maintaining Markdown wiki, making AI memory inspectable, reusable, and continuously improving.

中文表达：

> **MemoryWiki Agent 是一个基于 Qwen 的长期记忆 Agent，它把原始资料和对话持续整理成一个可维护、可检索、可更新的 Markdown Wiki，让 AI 的记忆变得可查看、可复用、可演化。**