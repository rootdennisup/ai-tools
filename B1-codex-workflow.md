# Codex 使用技巧 -- 高效工作流

> OpenAI 官方对 Codex 的定位：
> - 它不只是生成代码，而是可以在仓库里读取文件、执行命令、修改代码、跑测试和 Review；
> - 一个好的任务描述应该至少说明“想要什么行为、相关代码/复现方式、约束、以及如何验证”。

从「日常开发 + RAG/Agent 项目」角度，系统说明 Codex 的使用技巧。大致可以分成 6 块：
- **上下文管理**：怎么让 Codex 快速理解整个仓库，而不是每次重复解释。
- **任务拆解**：怎么把“实现一个 RAG 系统”拆成 Codex 能稳定执行的小任务。
- **Prompt 技巧**：如何写需求，让 Codex 少改错代码、少过度设计。
- **AGENTS.md**：如何给项目建立长期有效的开发规范和约束。
- **开发工作流**：`分析 → 设计 → 编码 → 测试 → Review → 修复` 怎么配合 Codex。
- **高级用法**：并行任务、Git、测试、代码 Review、重构、源码阅读，以及如何使用 Codex 帮助学习 LlamaIndex / Mem0 等项目。

_注：不要把 Codex 当成“代码生成器”，而要把它当成一个能读仓库、执行命令、修改代码、跑测试和自我检查的工程师。_


## 1 不要一上来就让 Codex 写代码
比如你正在 rag-lab 做企业知识库，想增加 Hybrid Search。

- 不推荐直接：帮我实现 Hybrid Search。
- 因为 Codex 不知道：
  - 当前 Retriever 怎么设计
  - VectorStore 是什么
  - BM25 有没有现成实现
  - 返回的数据结构是什么
  - 是否允许增加依赖
  - 原来的接口是否允许修改
  - 怎么判断实现正确
- 所以 AI 会去猜、编：
  ```text
    猜架构-->新建一堆类-->修改原接口-->引入新依赖-->最后能运行，但和项目设计不一致
  ```

## 2 推荐 6 阶段工作流
```text
1. Explore      找文件
2. Understand   理解代码
3. Plan         设计修改方案
4. Implement    编码
5. Verify       测试验证
6. Review       Code Review
```
对于复杂任务，Codex 也支持 /plan，官方建议在多步骤任务中先让 Codex调查并提出方案，再进入编辑阶段。

## 1 阶段：Explore -- 先让它找代码
```text
我准备给当前项目增加 Hybrid Search。

先不要修改代码；暂时不要设计方案。

请扫描当前仓库，找出与下面内容相关的代码：

1. Retriever
2. Vector Search
3. BM25 / Keyword Search
4. Embedding
5. Document / Node 数据结构
6. Query Pipeline
7. 配置文件
8. 测试代码

输出：

- 相关目录
- 核心文件
- 每个文件的职责
- 主要调用关系

暂时不要设计方案。
```

- 注，这句话很重要：先不要修改代码；暂时不要设计方案。
  

## 2 阶段：Understand -- 让 Codex 解释“调用链”
```text
请分析当前检索请求从用户 query 到最终返回 context 的完整调用链。

重点说明：

1. Query 从哪里进入
2. Retriever 在哪里调用
3. Embedding 在哪里生成
4. Vector Store 在哪里查询
5. Metadata Filter 在哪里处理
6. Search Result 如何转换成 Node
7. 最终 Context 在哪里组装

请按照真实代码调用顺序说明。

每一步注明：文件、类、方法、输入、输出

不要修改代码。
```

得到的结果会类似：
```text
query
 ↓
QueryService.query()
 ↓
Retriever.retrieve()
 ↓
EmbeddingService.embed()
 ↓
VectorStore.search()
 ↓
MetadataFilter.apply()
 ↓
NodeConverter.convert()
 ↓
ContextBuilder.build()
```
OpenAI 官方给源码理解任务的模式也很接近：打开相关文件，让 Codex 解释请求如何流过代码、各模块职责、数据在哪里验证，以及改动时需要注意的问题；之后再让它输出编号调用流程和涉及文件进行验证。

## 3 阶段：Plan -- 先设计，后实现
```text
基于刚才分析的现有检索架构，

设计 Hybrid Search 实现方案。

要求：

Vector Search
+
BM25 Search
+
Fusion
+
TopK

约束：

1. 尽量复用当前 Retriever 抽象
2. 不修改现有 Vector Retriever 公共接口
3. 不修改 Node 数据结构
4. 不做无关重构
5. 优先最小改动
6. 新增逻辑必须可单元测试

输出：

1. 设计方案
2. 调用链
3. 需要新增的类
4. 需要修改的类
5. 每个文件修改原因
6. 潜在风险
7. 测试方案

暂时不要写代码。
```

- 不要把“Plan”当形式主义，Plan 的核心作用是：把 AI脑中的**隐式设计** 变成 你能检查的**显式设计**。
- 工程师通常需要详细 review 实现方案，判断是否符合预期。

## 4 阶段：Implement -- 只执行已经确认的 Plan
```text
按照刚才确认的方案开始实现。

要求：

1. 严格按照方案修改
2. 不扩大修改范围
3. 不做无关重构
4. 遵循当前项目代码风格
5. 优先复用已有组件
6. 新增必要的类型声明
7. 补充单元测试

完成后不要继续重构。

最后输出：

- 新增文件
- 修改文件
- 核心实现
- 测试情况
```

注意：minimal change、优先最小、安全的修改方案，等约束关键词非常重要。


## 5 阶段：Verify -- 一定让 Codex自己证明代码能工作
> OpenAI 官方最佳实践明确建议：在修改后写/更新测试、运行相关测试、检查 lint / formatting / type checks、确认行为符合需求，并 Review diff。

```text
现在验证刚才的修改。

执行：

1. 相关单元测试
2. lint
3. type check
4. 必要的集成测试

如果失败：先分析原因，再修复，然后重新运行。

不要通过删除测试、降低断言、忽略错误的方式让测试通过。

最后报告：

- 执行了什么命令
- 哪些测试通过
- 哪些测试失败
- 是否存在未验证内容
```
- 很多人使用 AI 编码会停在：代码生成成功；
- 但工程师真正应该停在：代码被验证成功。

## 6 阶段：Review -- 把 Codex 当第二个工程师
> Codex CLI 本身提供 /review，可以针对未提交改动、单个 commit 或基准分支做专门 Review，而且 Review 阶段不会直接修改 working tree。

```text
请 Review 当前所有未提交修改。

重点检查：

1. Bug
2. 边界条件
3. 空值问题
4. 异常处理
5. 并发问题
6. 性能问题
7. 不必要复杂度
8. 重复代码
9. API兼容性
10. 测试覆盖不足

不要直接修改。

按照：

P0
P1
P2
P3

输出问题。

没有问题也明确说明。
```



















