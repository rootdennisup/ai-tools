# Codex 使用技巧 -- AGENTS.md & Prompt 技巧

## 1 AGENTS.md
> AGENTS.md 可以理解成：给 Codex看的项目开发规范

示例项目结构如下：
```text
rag-lab/
    ├── src/
    ├── tests/
    ├── pyproject.toml
    ├── README.md
    └── AGENTS.md
```
Codex 会在开始工作前读取适用的 AGENTS.md 指令。官方目前支持“全局规则 + Repository规则 + 子目录覆盖规则”的层级体系；从项目根目录向当前目录逐层加载，更靠近当前目录的规则具有更高优先级。


### 1.1 AGENTS.md 分层
> Codex 官方是按“从根目录向当前目录”的方式合并规则，因此大型仓库里的模块级规范是原生支持的。

```text
rag-lab/
    ├──AGENTS.md                    -- 全项目规则
    ├──src/
        ├── ingestion/
        ├── retrieval/
        │   └── AGENTS.md           -- retrieval 目录规则
        ├── memory/
        │   └── AGENTS.md
        └── agent/
            └── AGENTS.md
```

retrieval/AGENTS.md 示例：
```text
# Retrieval Rules

Retrieval implementations must return List[Node].

Every retriever must support:

- top_k
- metadata filters

Retriever implementations must not invoke the LLM directly.

Any retrieval algorithm change must include tests for ranking behavior.
```

### 1.2 RAG 项目 AGENTS.md 示例
```text
# Project Overview

This repository is a learning and experimental project for
building production-style RAG systems.

Main modules:

- ingestion
- parsing
- chunking
- embedding
- indexing
- retrieval
- reranking
- context building
- generation
- evaluation


# Development Principles

Prefer:

- simple implementations
- explicit abstractions
- small modules
- testable components

Avoid:

- unnecessary abstractions
- large refactors
- hidden side effects
- introducing dependencies without clear benefit


# Architecture

Keep the RAG pipeline modular:

Document
  ↓
Parser
  ↓
Chunker
  ↓
Embedding
  ↓
Index
  ↓
Retriever
  ↓
Reranker
  ↓
Context Builder
  ↓
LLM


Do not tightly couple retrieval implementations with generation logic.


# Python

- Use Python 3.12+
- Use type hints
- Prefer dataclasses or Pydantic for structured data
- Follow existing project naming conventions


# Dependencies

Before adding a production dependency:

1. Check whether an existing dependency already solves the problem.
2. Explain why the dependency is required.
3. Prefer lightweight libraries.


# Testing

For new retrieval functionality:

- add unit tests
- cover empty results
- cover TopK boundaries
- cover invalid input
- cover metadata filtering

Run:

pytest

before considering the task complete.


# RAG-specific rules

Retrieval changes must consider:

- Recall
- Precision
- latency
- TopK
- metadata filtering
- ranking behavior


# Change Policy

Prefer minimal changes.

Do not:

- change public APIs unless required
- refactor unrelated modules
- rename unrelated files
- modify tests only to make them pass


# Workflow

For non-trivial changes:

1. Inspect relevant code.
2. Explain the current implementation.
3. Propose a plan.
4. Implement.
5. Run tests.
6. Review the diff.
```

### 1.3 不要让 AGENTS.md 变成“百科全书”

> 官方建议：倾向于保持 AGENTS.md 精炼，把真正稳定、长期适用的项目规则放进去。

- Codex 默认组合读取的项目说明还有大小限制，目前官方文档描述默认 project_doc_max_bytes 为 32 KiB；大型项目更适合在子目录放局部规则。
- 判断依据：如果这条规则未来 30 个开发任务都适用，就适合放 AGENTS.md。

### 1.4 AGENTS.md 和 Prompt 的区别
- AGENTS.md：用于长期、稳定规则
- Prompt：用于当前任务


## 2 Prompt 模板

Coding Prompt 最核心其实只有五部分（CTCPV）：
```text
Context         上下文
Task            任务
Constraints     约束规则
Process         实现
Verification    验证
```

### 2.1 万能 Codex Prompt 模板
> OpenAI 当前官方 Prompting 指南其实浓缩成四个重点：**明确目标行为、指出相关代码/复现步骤、保留重要约束、说明验证方式**。

```text
Context

当前模块负责：
xxx

相关代码：
xxx


Task

实现：
xxx


Constraints

- 不修改 xxx
- 保持 xxx 兼容
- 尽量复用 xxx
- 不增加不必要依赖
- 不做无关重构


Process

先：

1. 阅读相关代码
2. 分析现有实现
3. 给出修改方案

方案完成后再开始实现。


Verification

实现完成后：

1. 补充测试
2. 运行相关测试
3. 运行 lint/type check
4. Review diff

最后总结：

- 修改文件
- 核心逻辑
- 测试结果
- 潜在风险
```


### 2.2 Bug 修复模板
> 官方推荐的 Bug Prompt 结构：给出可复现步骤、约束，让 Codex先复现，再 patch，最后重新执行 repro 和测试。

```text
Bug:
Metadata Filter 在 filter 不存在时返回空结果。

Reproduction:
1. 创建 query
2. metadata_filter = {"category": "unknown"}
3. 调用 retriever.retrieve()
4. 当前返回异常

Expected:
应该返回空 List，而不是抛异常。

Constraints:
- 不修改 Retriever API
- 不影响现有正常查询
- 最小修改
- 添加 regression test

Process:
先复现问题。
然后：
    1. 找到 root cause
    2. 解释原因
    3. 给出修复方案
    4. 实现修复
    5. 运行测试

最后报告：
- Root cause
- 修改内容
- 测试结果
```

### 2.3 重构 Prompt 模板
```text
分析 retrieval 模块。

目标：
    降低 Retriever 与 VectorStore 的耦合。

当前问题：
    Retriever 直接依赖 QdrantVectorStore，
    导致无法方便替换 pgvector。


约束：
- 不改变外部行为
- 不修改 Retriever public API
- 不一次性重构整个项目
- 现有测试必须继续通过


先完成：
    1. 当前依赖分析
    2. 重构目标
    3. 设计方案
    4. 文件级修改计划
    5. 风险

暂时不要修改代码。
```

### 2.4 新功能 Prompt 模板
例如实现 Rerank：
```text
我要给当前 RAG pipeline 增加 Rerank。

目标链路：

Query
 ↓
Retriever
 ↓
Candidate Nodes
 ↓
Reranker
 ↓
Top Nodes
 ↓
Context Builder


要求：

- 新增 Reranker abstraction
- 支持 top_n
- 保留原始 retrieval score
- 增加 rerank score
- 当前 Retriever 不需要感知 Reranker


首先：

分析当前 retrieval 和 context builder 代码。

然后设计：

Reranker interface
数据结构
pipeline integration

暂时不要实现。
```

















