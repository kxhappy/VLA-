# 学习站

检索截止 2026-11。视频单独在 [videos.md](videos.md)。这里是可以停下来读图、读代码或做练习的网页。

## 先看图

| 材料 | 链接 | 覆盖 |
|---|---|---|
| The Illustrated Transformer | https://jalammar.github.io/illustrated-transformer/ | 编码器堆栈、自注意力、多头、残差、解码器交叉注意力 |
| 上文的前一篇：序列到序列里的注意力 | https://jalammar.github.io/visualizing-neural-machine-translation-mechanics-of-seq2seq-models-with-attention/ | RNN 时代的注意力，用来对照「自注意力拿掉了循环」 |
| The Illustrated GPT-2 | https://jalammar.github.io/illustrated-gpt2/ | 只有解码器时，掩码和生成是怎么接起来的 |
| Illustrated Transformer 的更新课程入口 | https://jalammar.github.io/illustrated-transformer/ | 页首指向 LLM-book.com 第 3 章，补了多查询注意力和 RoPE |
| Peter Bloem, Transformers from Scratch | http://peterbloem.nl/blog/transformers | 用少量 NumPy 把公式写成代码 |
| Lilian Weng, Attention? Attention! | https://lilianweng.github.io/posts/2018-06-24-attention/ | 2018 年的注意力分类，适合查名词 |
| Lilian Weng, The Transformer Family v2 | https://lilianweng.github.io/posts/2023-01-27-the-transformer-family-v2/ | 2023 年为止的变体索引 |
| Transformer Circuits | https://transformer-circuits.pub/2021/framework/index.html | 把残差流当成可相加的方向。解释头在干什么时用，不是入门第一篇 |
| 图解 Transformer 社区中译 | https://zhuanlan.zhihu.com/p/48508221 | 对应 Jay Alammar 原文。以原文为准 |

## 课程和书

| 材料 | 链接 | 覆盖 |
|---|---|---|
| 动手学深度学习，注意力机制章 | https://zh.d2l.ai/chapter_attention-mechanisms-and-transformers/index.html | 注意力打分、自注意力、位置编码、Transformer、BERT。有中文课 |
| 动手学深度学习课程总页 | https://courses.d2l.ai/zh-v2/ | 视频、幻灯片、习题 |
| 李宏毅 ML2021 课程页 | https://speech.ee.ntu.edu.tw/~hylee/ml/2021-spring.html | Self-Attention 与 Transformer。中文讲授 |
| Stanford CS224N | https://web.stanford.edu/class/cs224n/ | 词向量、RNN、注意力、预训练。每年讲义会换，以当年课程页为准 |
| Stanford CS25: Transformers United | https://web.stanford.edu/class/cs25/ | 客座讲座。录音索引在 https://web.stanford.edu/class/cs25/recordings/ |
| Hugging Face NLP Course（中文） | https://huggingface.co/learn/nlp-course/zh-CN/chapter1/1 | 用 `transformers` 跑模型，第 1–3 章对应分词、模型和微调 |
| Hugging Face LLM Course | https://huggingface.co/learn/llm-course/chapter1/1 | 解码器语言模型、对齐之后的用法 |
| Hugging Face Transformers 文档 | https://huggingface.co/docs/transformers | API。原理不在这里 |

## 对着论文写代码

| 材料 | 链接 | 覆盖 |
|---|---|---|
| The Annotated Transformer | https://nlp.seas.harvard.edu/annotated-transformer/ | 论文段落旁边就是 PyTorch。当前维护的版本 |
| 2018 年注解原文 | https://nlp.seas.harvard.edu/2018/04/03/attention.html | 历史版本，公式排版和现在的库不一致，以上一行为准 |
| 注解版仓库 | https://github.com/harvardnlp/annotated-transformer | 可运行的笔记本 |
| nanoGPT | https://github.com/karpathy/nanoGPT | 很小的 GPT 训练循环。视频课的代码在 https://github.com/karpathy/ng-video-lecture |
| minGPT | https://github.com/karpathy/minGPT | 更早的教学实现 |
| Datawhale 基于 Transformers 的 NLP 入门 | https://github.com/datawhalechina/learn-nlp-with-transformers | 中文笔记加 Hugging Face 练习 |
| PyTorch `nn.Transformer` | https://docs.pytorch.org/docs/stable/generated/torch.nn.Transformer.html | 库里的编码器-解码器。掩码形状以文档为准 |

CS224N 的第三方中英配音合集在 B 站：https://www.bilibili.com/video/BV11o3y6wE7n/ 。它不是斯坦福官方发布，讲次顺序要和课程页对一下。
