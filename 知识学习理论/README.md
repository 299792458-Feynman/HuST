# 知识学习理论：推理几何与行为重建

2026-12-31 研究记录。本文档组是当前对话的结构化整理稿，并非逐字对话导出。保留研究问题、主要数学定义、定理、证明、反例、实验结果、局限与可复现附件。历史研究见仓库根目录的《知识分层》《知识表达数学结构》《核心结论》。

## 目录

- [00：两条理论的核心结论](00.md)
- [01：知识空间与推理距离](01.md)
- [02：从动态响应重建知识空间](02.md)
- [03：多前提盲重建与最小完备任务族](03.md)
- [04：未知知识原子的规范提取](04.md)

## 可复现计算

- [knowledge_reconstruction.zip](experiments/knowledge_reconstruction.zip)：动态响应、最小区分任务、距离骨架恢复
- [blind_horn_reconstruction.zip](experiments/blind_horn_reconstruction.zip)：多前提带成本 Horn 系统盲重建
- [latent_knowledge.zip](experiments/latent_knowledge.zip)：匿名表达、隐藏坐标、留出预测

上述附件模拟正成本证明系统；不代表真实认知时间测量。各压缩包包含源码、数据与运行说明。

## 数学主线

$$
R \longrightarrow L_R \longrightarrow
(J(L_R),M(L_R)) \longrightarrow
\mathcal R^* \longrightarrow D
$$

从行为响应恢复知识格、最小生成元、潜在坐标、规范操作及推理距离。学习改变操作与费用，因而使推理几何演化。所有存在性、唯一性和稳定性结论都必须与各章的模型假设一同理解。

## 人类学习理论与百层证明

[对话记录](对话记录.md) 收录从自由落体例子到五次方程百层优化的 8 条用户消息，以及已找回的助手回答。前 5 轮回答的原文缺口已在对应位置标注。

| 研究笔记 | 复算材料 |
|---|---|
| [05 · 从已有能力构造未知知识的表达](HuST-05.md) | [实验包](experiments/HuST-05-experiments.zip) |
| [06 · 层熵与尚未整合的信息](HuST-06.md) | [实验包](experiments/HuST-06-experiments.zip) |
| [07 · 证明中哪些差异值得学会](HuST-07.md) | [实验包](experiments/HuST-07-experiments.zip) |

[原始 100 层](../25.html) · [百层重读与三种学习路线](HuST-07.html)

下载 HTML 后用浏览器打开即可切换阅读顺序。各篇使用的成本和已有能力均为模型设定。

## 知识的数学结构 · 2027-01-01

- [理论原文](../知识的数学结构.html)
- [对话记录 · 数学工具与理论推进](知识的数学结构-对话记录.md)
- [从自然性恢复到操作成本的可辨识性 · 补论与 Python 验证代码](HuST-从自然性恢复到操作成本的可辨识性.md)
