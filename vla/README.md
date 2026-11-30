# VLA

检索截止 2026-11。VLA 是把网页上预训练的视觉语言模型微调成机器人策略：输入图像、语言和本体状态，输出动作。RT-2 把这个做法叫出来。https://arxiv.org/abs/2307.15818

| 文件 | 内容 |
|---|---|
| [surveys.md](surveys.md) | 综述。更长的论文名单从这里进 |
| [manipulation.md](manipulation.md) | 操作。从 RT-1 到 2026 年的通才 |
| [navigation.md](navigation.md) | 导航。路点一条线，视频语言模型一条线 |
| [humanoid.md](humanoid.md) | 人形全身。分层控制器和端到端 |
| [world-action.md](world-action.md) | 世界动作模型。先预测画面怎么变 |
| [data-benchmarks.md](data-benchmarks.md) | 数据和评测，以及分数为什么会骗人 |
| [open-source.md](open-source.md) | 2026 年能 clone 的仓库和工具 |
| [videos.md](videos.md) | 讲解、课程和带演示的项目页 |

## 三条结构

综述用生命周期而不是用「第几代」给模型归类。结构只有三种。图见综述 Figure 3。https://arxiv.org/abs/2611.18372

| 结构 | 数据怎么流 | 代表 |
|---|---|---|
| 单体 | 一次前向从观测到动作 | RT-2、OpenVLA、π0。π0 有单独的动作专家权重，但专家和骨干在同一 Transformer 里逐层互看，所以仍算单体 |
| 双系统 | 慢的视觉语言模型把隐变量交给快的动作模块，两边一起训 | GR00T N1、CogACT |
| 分层 | 高层吐出人能读的子任务、路径或关键帧，低层策略另训 | Hi Robot、HAMSTER、MemER、NaVILA |

π0.5 仍是单网络，只是先生成文本子任务再生成动作。

## 动作怎么写出来

| 家族 | 代表 | 取舍 |
|---|---|---|
| 离散分箱 token | RT-2、OpenVLA | 语言模型头不用改。高频灵巧数据上吃力，自回归解码慢 |
| DCT 压缩 token | FAST、SpatialVLA | 自回归训练可快到约 5 倍，用来追上扩散头 |
| 纯文本数字 | VLA-0 | 视觉语言模型不改结构。LIBERO 上能超过更复杂的设计 |
| 潜动作 | LAPA、UniVLA、VLA-JEPA | 人类视频可以没有动作标签。小解码器再接到真机 |
| 扩散头 | Octo、CogACT、RDT-1B、DexVLA、GR00T N1 | 多峰分布。推理要迭代采样 |
| Flow matching | π0、π0.5、SmolVLA、X-VLA | 一段平滑的高频率动作。2025 年以后前沿系统的默认 |
| 连续回归，L1 | OpenVLA-OFT、VLA-Adapter | 并行解码，推理最快。适合窄任务微调 |

## 四年

| 阶段 | 发生了什么 |
|---|---|
| 2023 | RT-2 把动作写成 token，和网页数据一起微调 |
| 2024 | Octo、OpenVLA 放出 Open X-Embodiment 上的开源通才。π0 用约 1 万小时灵巧数据和 flow-matching 专家 |
| 2025 | 微调配方、亚十亿参数、双系统人形、没见过的家庭里做长程家务、从部署里做强化学习 |
| 2026 | 开源真机数据到万小时以上。一个模型同时做操作和导航。用上下文引导跨本体。潜在世界模型预训练 |

## 读的时候盯住的三件事

训练数据从遥操作扩开：目标机真机、跨本体轨迹、人类第一视角、仿真、机器人自己的尝试。π0 约 1 万小时内部数据。LingBot-VLA 的论文报告约 2 万小时，并从 3 千加到 2 万小时时下游还在涨。GR00T N1.7 的发行说明加入约 2 万小时 EgoScale 人类视频。发行说明没有独立论文，数字不能按论文标准核查。

参数量分成两截。2025–2026 的主流策略是 3B–7B。另一截低于 1B：SmolVLA 0.45B，VLA-Adapter 和综述里的 SimVLA 基线 0.5B，X-VLA 0.9B。RT-2 的 55B 仍是这份综述里最大的机器人策略。PaLM-E 更大，但是规划器，不是低层策略。

评测还没有统一标尺。LIBERO 已经挤在 97% 以上，物体一挪，高分模型可以掉到 0。真机 Table30 的榜首平均成功率约 51%。数字和出处在 [data-benchmarks.md](data-benchmarks.md)。
