# Codex 使用技巧 -- 源码阅读技巧

## 1 从具体问题学源码
- 你如果正在学习 LlamaIndex，不要直接：帮我讲解 LlamaIndex 源码。
- 可以从**具体问题进入源码**，例如：
  ```text
    LlamaIndex 的 VectorStoreIndex 查询时，用户 query 是如何一步步变成 VectorStore 查询的？
  ```
- 然后让 Codex，按照如下步骤去吃透这个问题处理逻辑：
  ```text
    请从 public API 入口开始追踪源码。

    目标：

    解释：

    query
    → QueryEngine
    → Retriever
    → Embedding
    → VectorStore

    要求：

    1. 找到入口
    2. 按调用顺序追踪
    3. 每一步给出文件路径
    4. 类名
    5. 方法名
    6. 核心输入输出
    7. 忽略无关实现

    暂时不要解释实现细节。
  ```

## 2 四遍源码深度理解

### 2.1 第一遍：只看骨架
不要第一遍就看每一行代码，第一遍只回答如下问题，先把地图建立起来：
```text
入口在哪里？
核心对象是谁？
调用链是什么？
```

示例：
```text
VectorStoreIndex
      ↓
as_query_engine()
      ↓
RetrieverQueryEngine
      ↓
VectorIndexRetriever
      ↓
retrieve()
      ↓
VectorStore.query()
``` 

### 2.2 第二遍：理解关键数据结构
```text
现在只分析这条调用链中的数据结构。

重点解释：

QueryBundle
NodeWithScore
VectorStoreQuery
VectorStoreQueryResult

对每个类型说明：

1. 它解决什么问题
2. 在哪里创建
3. 谁消费它
4. 核心字段
5. 生命周期

最后画出：

QueryBundle
→ ...
→ NodeWithScore

的数据转换过程。
```
- 理解框架代码，**数据结构往往比函数本身更重要**。因为真正串起框架的是：Object A--> Object B-->Object C

### 2.3 第三遍：理解扩展点
> 阅读框架源码不是为了看懂所有代码。而是为了知道：**如果我要改它，我应该在哪里插进去**。

```text
如果我要自定义 Retriever，
LlamaIndex 为开发者提供了哪些扩展点？

不要泛泛介绍。

请基于当前源码找出：

- interface / abstract class
- 必须实现的方法
- 默认实现
- registration / factory
- 调用入口

然后给出最小实现。
```

### 2.4 第四遍：问设计原因
```text
为什么 LlamaIndex 把 Retriever 和 QueryEngine 分开？

请结合源码回答，而不是只讲概念。

分析：

1. 两者职责
2. 调用关系
3. 解耦带来的扩展能力
4. 如果合并会出现什么问题
```
- 此时你就开始进入：**读源码 --> 学架构**
- 而不是：读源码 --> 记代码

## 3 五问源码法
打开任何框架模块，都问 Codex 五个问题（EFDED）：
    ```text
    1. Entry
    入口在哪里？

    2. Flow
    完整调用链是什么？

    3. Data
    核心数据结构是什么？

    4. Extension
    扩展点在哪里？

    5. Design
    为什么这样设计？
    ```

或者可以简化为：
    ```text
    按照 EFDED 方法分析这个模块：

    Entry
    Flow
    Data
    Extension
    Design
    ```

### 例如阅读 Mem0 Memory
- 第 1 步：
  ```text
    我正在学习 Mem0。

    目标不是修改源码，而是理解 Memory 写入链路。

    请先扫描源码，找出：

    memory.add()

    调用链。

    按照下面结构输出：

    # Entry

    用户调用入口。

    # Flow

    从 add() 到最终存储的完整调用链。

    # Data

    主要的数据结构：

    message
    memory
    metadata
    embedding

    之间如何转换。

    # Extension

    LLM
    Embedding
    VectorStore

    分别在哪里抽象。

    # Design

    为什么系统需要：

    LLM extraction
    +
    Embedding
    +
    Vector Store

    三层。

    第一次只讲主链路，不展开辅助代码。
  ```

- 第二步：
    ```text
    现在深入 Memory extraction 部分。

    重点解释：

    用户：

    "I like Italian food."

    是如何最终变成类似：

    "User likes Italian food"

    这样的长期记忆的。

    从源码逐步追踪。
    ```


