# Transformer

算法页按十八章写，从循环网络的计算瓶颈推到 GPT 的损失和 KV 缓存。请打开这个地址，不要点仓库里的 html 文件（那是源码）：

https://htmlpreview.github.io/?https://github.com/kxhappy/VLA-/blob/main/transformer/site/index.html

检索截止 2026-11。论文在 [papers.md](papers.md)，图解和课程站在 [sites.md](sites.md)，视频在 [videos.md](videos.md)。

VLA 不是另一套网络。它是一个已经预训练好的视觉语言模型，再学着输出动作。读 VLA 代码之前，下面这些机制要能自己推一遍。

## 阅读顺序

1. 图解把编码器、解码器、Q/K/V、多头、残差和层归一化拆开。[The Illustrated Transformer](https://jalammar.github.io/illustrated-transformer/)。
2. 李宏毅把「为什么不用 RNN、缩放、多头、位置编码为什么能相加」用中文讲完。课程页在 [sites.md](sites.md)。
3. 李沐对着 *Attention Is All You Need* 逐段讲。视频在 [videos.md](videos.md)。
4. 哈佛注解版把论文段落和 PyTorch 行号对齐。[The Annotated Transformer](https://nlp.seas.harvard.edu/annotated-transformer/)。
5. Karpathy 从空文件写出 decoder-only 的 GPT。现在的操作 VLA 很多是「VLM 骨干 + 一段连续动作」，骨干更接近这一支，而不是 2017 年的翻译模型。
6. 再补 VLA 动作头会用到的三件东西：动作分块（ACT）、扩散策略、flow matching。论文在 [papers.md](papers.md) 后半。

## 原论文在算什么

缩放点积注意力是

\[
\mathrm{softmax}(QK^\top / \sqrt{d})\, V
\]

除以 \(\sqrt{d}\) 是为了让点积的方差不随维度涨，softmax 不至于一步饱和。多头把向量切成几组，每组学一种对应，再拼回去。编码器看整段，解码器训练时用因果掩码挡住未来位置。原论文在 WMT 2014 英德上 28.4 BLEU，八张 GPU 训练 3.5 天。https://arxiv.org/abs/1706.03762

位置不能从注意力本身读出来。原论文把正弦位置编码加在词向量上。现在的 VLM 骨干多用 RoPE：按位置旋转 Q 和 K，点积只依赖相对偏移。https://arxiv.org/abs/2104.09864

## 和 VLA 直接对应的三处

| Transformer 里的东西 | 到了 VLA 里变成什么 |
|---|---|
| 下一个词的分类头 | RT-2、OpenVLA 把动作各维离散成 token，仍走语言模型头 |
| 一段未来 token | ACT 的动作块；flow matching / 扩散头一次吐出一段连续动作 |
| 编码器对解码器的交叉注意力 | 动作专家去读视觉语言骨干的 token。π0 的动作专家和骨干在同一 Transformer 里逐层互看 |

π0 因此仍算一个网络，不是「慢网络把一个向量交给另一个网络」的双系统。双系统的代表是 GR00T N1、CogACT，见 [vla/manipulation.md](../vla/manipulation.md)。
