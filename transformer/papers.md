# Transformer 论文

检索截止 2026-11。这一页只保留后面 VLA 还会用到的算法，不是每一份语言模型检查点。编号是 arXiv。

## 注意力和位置

| 论文 | 链接 | 读它是为了什么 |
|---|---|---|
| Attention Is All You Need | https://arxiv.org/abs/1706.03762 | 缩放点积、多头、残差、层归一化、正弦位置编码、编码器-解码器 |
| RoFormer | https://arxiv.org/abs/2104.09864 | 旋转位置编码。点积只依赖相对位置 |
| FlashAttention | https://arxiv.org/abs/2205.14135 | 公式不变，按块在片上存储里算 softmax，不把 \(n\times n\) 矩阵写回显存 |
| GQA | https://arxiv.org/abs/2305.13245 | 多组查询共享同一组键值，推理时缩小 KV 缓存 |
| RMSNorm | https://arxiv.org/abs/1910.07467 | 只做均方根缩放的归一化。后来的骨干常用它，并且放在残差支路之前 |
| GLU Variants / SwiGLU | https://arxiv.org/abs/2002.05202 | 前馈层的门控线性单元。LLaMA 一系和许多 VLM 骨干用 SwiGLU |
| Formal Algorithms for Transformers | https://arxiv.org/abs/2207.09238 | 把伪代码写死，避免「注意力」一词在不同论文里指不同东西 |
| LoRA | https://arxiv.org/abs/2106.09685 | 低秩增量微调。OpenVLA 把 7B 模型接到新机器人时用它 |
| The Illustrated Transformer 对应的家族长文 | https://lilianweng.github.io/posts/2023-01-27-the-transformer-family-v2/ | 稀疏注意力、线性注意力、长上下文变体的索引，不是必读正文 |

## 三种预训练目标

同一个块，换损失函数就是不同的模型。VLA 的骨干几乎都来自后两行，再接到视觉。

| 目标 | 论文 | 看见什么 | 预测什么 |
|---|---|---|---|
| 掩码语言建模 | BERT，https://arxiv.org/abs/1810.04805 | 两侧上下文 | 被遮住的词 |
| 跨度去噪 | T5，https://arxiv.org/abs/1910.10683 | 把任务都写成文本进文本出 | 被挖掉的片段 |
| 因果语言建模 | GPT-3，https://arxiv.org/abs/2005.14165 | 左侧上文 | 下一个词 |

RT-2 把机器人动作写成文本 token，走的是因果语言建模那一头，并和网页视觉问答一起微调。

## 视觉和视觉语言骨干

VLA 不从零训练视觉。它继承这些模型的权重。

| 论文 | 链接 | 在 VLA 里的位置 |
|---|---|---|
| ViT | https://arxiv.org/abs/2010.11929 | 图像切成块，当成 token 送进 Transformer |
| CLIP | https://arxiv.org/abs/2103.00020 | 图像和文本对齐。后来的开放词汇感知从这里来 |
| SigLIP | https://arxiv.org/abs/2303.15343 | 用 sigmoid 损失做图文对比。GR00T N1 的视觉塔用 SigLIP-2 |
| DINOv2 | https://arxiv.org/abs/2304.07193 | 自监督视觉特征。UniVLA 的潜动作落在这个空间里 |
| Flamingo | https://arxiv.org/abs/2204.14198 | 冻结视觉编码器，用交叉注意力把视觉接进语言模型。RoboFlamingo 直接沿用 |
| LLaVA | https://arxiv.org/abs/2304.08485 | 一个投影层把视觉 token 送进因果语言模型。OpenVLA 这一路的结构祖先 |
| PaliGemma | https://arxiv.org/abs/2407.07726 | π0 的视觉语言骨干 |

## 生成动作时用的生成模型

离散 token 走语言模型头。连续动作块走下面三篇，再加机器人论文里的 ACT 和 Diffusion Policy。

| 论文 | 链接 | 读它是为了什么 |
|---|---|---|
| DDPM | https://arxiv.org/abs/2006.11239 | 条件去噪。Diffusion Policy 和一批扩散动作头的训练目标从这里来 |
| Flow Matching | https://arxiv.org/abs/2210.02747 | 学习一条从噪声到数据的速度场。π0、SmolVLA、X-VLA 的动作专家用它 |
| DiT | https://arxiv.org/abs/2212.09748 | 用 Transformer 做扩散骨干。GR00T N1 的动作模块是 diffusion transformer |

ACT 和 Diffusion Policy 的机器人论文在 [vla/manipulation.md](../vla/manipulation.md)。它们比 DDPM 原文更直接告诉你：动作是一段向量，不是一张图。

## 缩放、对齐、推理

VLA 论文会假设这些已经知道。需要时再翻，不必在写动作头之前读完。

| 论文 | 链接 | 一句话 |
|---|---|---|
| Switch Transformer | https://arxiv.org/abs/2101.03961 | 每个 token 只走一个专家，用来把总参数做大 |
| Chinchilla | https://arxiv.org/abs/2203.15556 | 算力固定时，参数和 token 大约按同样比例增加 |
| InstructGPT | https://arxiv.org/abs/2203.02155 | 监督微调、奖励模型、PPO。指令跟随的起点 |
| Direct Preference Optimization | https://arxiv.org/abs/2305.18290 | 用成对偏好直接改策略，不再单独训奖励模型 |
| Chain-of-Thought | https://arxiv.org/abs/2201.11903 | 先写中间步骤再给答案。ECoT 把这件事搬到机器人上 |
