# Karpathy 的 LLM Wiki，能不能把 RAG 召回做准

草稿。先钉住原文和核心判断，后面补完整分析与 BuildQuote 落地取舍。

## 原文

Andrej Karpathy，《LLM Wiki》（2026-04-04，GitHub Gist idea file）：

https://gist.github.com/karpathy/442a6bf555914893e9891c11519de94f

核心不是「换一个更强的向量库」，而是：不要每次提问都从 raw chunk 临时拼知识；让 LLM 在原始材料与人之间维护一层持久、可交叉引用的 wiki（raw 不可变 → wiki 由模型维护 → schema 约束流程）。配套操作是 ingest / query / lint，并用 index.md、log.md 导航。

## 先写结论（待展开）

- 能改善的，多半是跨源综合题上「找得到、找得对、找得一致」的有效召回，不是自动抬高同一套 embedding 的 Recall@k。
- 对 BuildQuote 这类合同 + 签证 + 结算 + 多源报价的库，值得加编译层（主材/科目/供应商页）和 lint；不要宣布 drop RAG，也不要用 wiki 摘要取代「句句能指回 raw」。
- 引用可追溯、T+1 新鲜度、规模假设，是原文个人研究节奏里没替你解决的三件事。
