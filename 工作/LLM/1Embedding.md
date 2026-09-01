# Embedding

Embedding 是把文本等对象映射成一组浮点数向量，LLM 用这组向量衡量文本字符串之间的相关性，用于语义相似度、语义搜索和聚类。向量之间距离较小，通常表示相关性较高

```
原始文本
  ↓ Tokenizer
input_ids（Token ID 序列）+ 辅助输入
  ↓ Embedding Lookup，并加入位置等信息
初始 Token Embedding
  ↓ Transformer 编码
上下文化 Token 表示
  ↓ Pooling / 专门的句向量头
Sentence / Text Embedding
```

1. Tokenizer 输出 Token ID，以及其他辅助信息
1. 利用 Token Embedding 矩阵对 Token ID 进行向量化。同一模型同一个 Token ID 在这一步通常会取得相同的初始向量
1. Transformer 让每个位置融合当前序列中的上下文。相同的 Token ID 经过Transformer 后会得到不同的上下文化向量，它已经不是单纯查表得到的静态 Token Embedding，而是经过多层注意力和前馈网络计算后的结果
1. Pooling 得到整段文本的 Embedding

## Embedding 在 LLM 系统中的位置

Embedding 最常出现在 RAG 的检索阶段：

```
离线入库：文档 → 切分 Chunk → 生成 Embedding → 保存向量与元数据

在线查询：问题 → 生成 Query Embedding → 最近邻搜索 → Top-K 文档片段
                                               ↓
                                      组装上下文 → LLM 生成答案
```

