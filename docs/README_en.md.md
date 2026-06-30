# MemoryWiki Agent

A self-maintaining long-term memory agent powered by Qwen Cloud.

MemoryWiki Agent is an AI agent that turns raw documents, notes, and conversations into a persistent Markdown-based wiki. Unlike ordinary RAG systems that retrieve raw chunks at query time, MemoryWiki Agent continuously maintains a structured memory layer that can grow, update, forget, and explain what it remembers.

The project is designed for the Qwen Cloud Global AI Hackathon, Track 1: MemoryAgent.

## Core Idea

Most document-based AI systems work like this:

```text
query → retrieve chunks → answer
```

MemoryWiki Agent works differently:

```text
source → update persistent wiki → query wiki → answer → optionally write back
```

The agent does not rediscover knowledge from scratch every time. Instead, it compiles knowledge into a persistent, evolving Markdown wiki.

```text
Ingest → Wiki updated
Query → Memory recalled
Lint → Stale or contradictory memory detected
```

The project focuses on three things:

1. Persistent memory
    
2. Reliable memory recall
    
3. Memory lifecycle management
    

## Why This Project

Ordinary RAG is useful, but it has a limitation: the system retrieves relevant chunks every time and tries to synthesize an answer from scratch.

MemoryWiki Agent treats memory as a long-term artifact.

When a new source is added, the agent updates existing pages, creates new topic pages, maintains an index, records changes in a log, and detects contradictions or stale knowledge.

Ordinary RAG:

```text
upload documents
→ split into chunks
→ embed chunks
→ retrieve chunks
→ answer
```

MemoryWiki Agent:

```text
upload source
→ summarize source
→ extract topics and entities
→ update Markdown wiki
→ maintain index and log
→ recall structured memory
→ answer with citations
→ save useful answers back into the wiki
```

The key difference is that memory is not only retrieved. It is maintained.

## Main Features

### 1. Source Ingestion

Users can upload or paste a document. The Ingest Agent reads the source and updates the wiki.

```text
raw source
→ source summary
→ topic extraction
→ entity extraction
→ update wiki pages
→ update index.md
→ append log.md
```

If the user uploads a document about CUDA memory coalescing, the system may generate:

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

### 2. Persistent Wiki Memory

The long-term memory is stored as Markdown files, not only inside a vector database.

```text
Markdown Wiki: long-term structured memory
Vector DB: retrieval acceleration
SQLite: metadata and memory status tracking
```

Markdown is simple, readable, portable, and version-controllable.

It allows the memory layer to be inspected directly by humans and updated by agents.

The wiki can also be used with tools such as Obsidian, Git, static site generators, or custom search tools.

### 3. Query with Memory Recall

When the user asks a question, the Query Agent first checks the wiki memory before returning an answer.

```text
read index.md
→ retrieve relevant topic pages
→ retrieve relevant source summaries
→ inspect raw source if needed
→ answer with citations
```

```text
Recalled memories:
- topics/Memory Coalescing.md
- sources/cuda-memory-coalescing.md
- log entry 2026-07-01
```

This makes the answer explainable. The user can see which memory pages were used.

### 4. Memory Hygiene and Forgetting

The Memory Lint Agent checks whether the memory is still healthy.

It can detect:

```text
stale pages
contradictions
low-confidence claims
orphan pages
duplicate topics
missing cross-references
```

Each memory page can include metadata:

```yaml
created: 2026-07-01
updated: 2026-07-02
confidence: high
source_count: 3
status: active
expires: null
```

This allows the system to track whether a memory is current, reliable, outdated, or needs review.

User action:

```text
Run Memory Lint
```

Agent output:

```text
Potential stale memory:
topics/Qwen API.md was last updated before the latest source.

Suggested action:
Update this page with the new source or mark the old claim as outdated.
```

### 5. Save Useful Answers Back to Wiki

Important answers can become part of the long-term memory.

```text
question → answer → save as wiki page
```

User asks:

```text
Compare ordinary RAG and MemoryWiki Agent.
```

After the agent answers, the user can save the answer as:

```text
wiki/analyses/RAG vs MemoryWiki.md
```

This means that useful conversations do not disappear into chat history. They become reusable knowledge.

## System Architecture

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

The system has four main layers:

1. Frontend  
    A user interface for uploading sources, chatting with the agent, browsing wiki pages, and inspecting memory traces.
    
2. Backend  
    A FastAPI service that coordinates source ingestion, memory retrieval, memory linting, and file operations.
    
3. Memory Layer  
    A hybrid memory system composed of Markdown files, SQLite metadata, and vector search.
    
4. Qwen Cloud  
    Qwen models are used for summarization, extraction, reasoning, memory updates, contradiction detection, and answer generation.
    

## Tech Stack

|Module|Technology|Priority|
|---|---|---|
|LLM|Qwen models on Qwen Cloud|Required|
|Backend|Python, FastAPI|Required|
|Agent orchestration|Custom tool loop or Qwen-Agent|Required|
|Long-term memory|Markdown file system|Required|
|Metadata|SQLite|Recommended|
|Retrieval|Chroma, FAISS, or pgvector|Recommended|
|Frontend|Next.js, React, Tailwind CSS|Recommended|
|File parsing|pathlib, pypdf, pymupdf, markdown parser|Recommended|
|Deployment|Docker Compose, Alibaba Cloud ECS|Bonus|
|Demo|GitHub README, demo video, live or local app|Required|

Recommended stack:

```text
Next.js
React
Tailwind CSS
```

The frontend should include:

```text
source upload
chat interface
wiki tree
memory trace panel
lint result panel
```

A simple layout:

```text
Left: uploaded sources and wiki tree
Center: chat interface
Right: recalled memories and updated files
```

Recommended stack:

```text
Python
FastAPI
```

Main API routes:

```text
POST /ingest
POST /chat
POST /lint
POST /save-answer
GET /wiki/tree
GET /wiki/page
```

FastAPI is suitable because the project needs file handling, LLM calls, retrieval, and agent orchestration.

The project uses Qwen models available on Qwen Cloud.

Two possible implementation paths:

Option A:

```text
OpenAI-compatible API
+ Alibaba Cloud Model Studio base_url
+ Qwen model name
```

This is the fastest way to build the MVP.

Option B:

```text
Qwen-Agent
+ tool calling
+ memory tools
+ custom file tools
```

This is closer to the Qwen ecosystem, but it may require more setup time.

For the hackathon MVP, the recommended path is:

```text
Build with OpenAI-compatible API first.
Refactor into Qwen-Agent if time allows.
```

Recommended MVP storage:

```text
Markdown files
+ SQLite metadata
+ Chroma vector index
```

More production-ready option:

```text
PostgreSQL
+ pgvector
+ object storage
```

For the hackathon, Markdown files are the core feature. The vector database should support retrieval, not replace the wiki memory.

Recommended support priority:

```text
Priority 1: Markdown, TXT, pasted text
Priority 2: PDF
Priority 3: Web URL
```

Suggested tools:

```text
Markdown/TXT: pathlib
PDF: pypdf or pymupdf
URL: trafilatura or readability-lxml
```

Images, videos, and complex multimodal sources should be avoided in the MVP unless there is extra time.

Recommended deployment:

```text
Docker Compose
```

Services:

```text
frontend
backend
chroma
```

Optional production deployment:

```text
Alibaba Cloud ECS
```

For hackathon submission, a stable local demo plus a clear demo video is acceptable.

## Project Structure

```text
memorywiki-agent/
  README.md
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

```text
raw_sources/
```

Stores immutable original documents.

```text
wiki/
```

Stores the persistent Markdown memory.

```text
index.md
```

A content-oriented catalog of wiki pages.

```text
log.md
```

A chronological record of ingests, queries, lint checks, and memory updates.

```text
topics/
```

Concept-level pages.

```text
entities/
```

Pages for people, organizations, technologies, models, products, or projects.

```text
sources/
```

Summaries of original documents.

```text
analyses/
```

Useful answers, comparisons, and synthesized insights saved from conversations.

```text
data/
```

Stores SQLite metadata and vector database files.

## Agent Design

### Ingest Agent

The Ingest Agent turns raw sources into structured memory.

```text
Input:
raw document

Output:
source summary
topic pages
entity pages
updated index
updated log
memory metadata
```

```text
1. Read the source.
2. Generate a source summary.
3. Extract key topics.
4. Extract key entities.
5. Decide which wiki pages need to be created or updated.
6. Generate a structured update plan.
7. Validate the plan.
8. Apply file changes.
9. Update index.md.
10. Append log.md.
```

### Query Agent

The Query Agent answers questions using the persistent wiki memory.

```text
Input:
user question

Output:
answer with recalled memory pages and citations
```

```text
1. Read index.md.
2. Retrieve relevant wiki pages.
3. Retrieve source summaries.
4. Retrieve raw chunks only if needed.
5. Generate an answer.
6. Show recalled memories.
7. Optionally save the answer as a new wiki page.
```

### Memory Lint Agent

The Memory Lint Agent checks the quality of long-term memory.

```text
Input:
wiki directory

Output:
memory health report
```

```text
stale claims
contradictory pages
orphan pages
duplicate topic pages
low-confidence claims
missing source references
missing backlinks
```

## Safe File Update Strategy

LLMs should not directly overwrite files without structure.

MemoryWiki Agent uses a structured update plan before applying changes.

```json
{
  "files_to_create": [],
  "files_to_update": [],
  "claims_to_add": [],
  "contradictions": [],
  "log_entry": ""
}
```

Automatic Markdown updates can become unstable if the model directly edits files.

Possible issues:

```text
duplicate pages
format drift
overwritten content
unclear citations
contradictory claims
broken links
```

A structured update plan makes file changes reviewable and safer.

## Demo Scenario

A recommended demo uses technical learning notes as sources.

Example sources:

```text
TCP vs UDP notes
Two-pointer algorithm notes
PETSc benchmark notes
CUDA memory coalescing article
Qwen API documentation notes
```

Demo flow:

```text
1. Upload a source.
2. Show the generated source summary.
3. Show updated topic and entity pages.
4. Ask a question.
5. Show recalled memory pages.
6. Run Memory Lint.
7. Save a useful answer back to the wiki.
```

```text
I am preparing for an AI engineering interview. Based on my current wiki memory, what should I review today?
```

Expected behavior:

```text
The agent recalls algorithm notes, computer network notes, and project notes.
It generates a review plan.
It cites the memory pages it used.
It offers to save the review plan into wiki/analyses/.
```

## Risks and Mitigations

### Risk 1: The project becomes ordinary RAG

If the system only uploads files, embeds chunks, and answers questions, it is not differentiated enough.

Emphasize the persistent memory layer.

The core message should be:

```text
This is not just retrieval.
The agent maintains a persistent, evolving wiki memory.
```

The demo must show that wiki pages are created, updated, recalled, linted, and reused.

### Risk 2: Markdown updates become messy

LLM-generated file updates may create duplicates, overwrite useful content, or produce inconsistent formatting.

Use structured JSON update plans.

Validate file paths before writing.

Keep page templates simple.

Append log entries for every update.

Use Git history to inspect changes.

### Risk 3: Too many features reduce demo stability

Trying to support every file type and every memory feature may make the final demo unstable.

Focus on three stable demo paths:

```text
Ingest → Wiki updated
Query → Memory recalled
Lint → Stale or contradiction detected
```

A stable small system is better than a large unfinished system.

## MVP Scope

The MVP should support:

```text
Markdown upload
TXT upload
pasted text input
source summary generation
topic page generation
entity page generation
index.md update
log.md update
chat with wiki memory
memory trace display
basic memory lint
save answer as wiki page
```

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

These can be future work.

## Future Work

```text
Obsidian plugin integration
Git-based memory versioning
Human review mode
Team knowledge base mode
Automatic source freshness checking
Memory confidence scoring
Visual knowledge graph
Multi-agent memory debate
Alibaba Cloud ECS deployment
PostgreSQL and pgvector production backend
```

## Submission Checklist

```text
Working demo
Qwen Cloud model integration
GitHub repository
README.md
Architecture diagram
Demo video
Clear Devpost description
Track 1 MemoryAgent positioning
Explanation of persistent memory
Explanation of memory recall
Explanation of memory hygiene
```

## One-Sentence Pitch

MemoryWiki Agent is a Qwen-powered long-term memory agent that turns raw sources and conversations into a persistent, self-maintaining Markdown wiki, making AI memory inspectable, reusable, and continuously improving.