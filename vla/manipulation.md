# 操作 VLA

检索截止 2026-11。表按首次公开时间排，内容对应生命周期综述 Table 5。https://arxiv.org/abs/2611.18372

数据量是各论文实验节里的数字。只写「数千小时」而没有条数的，表里就写论文的原话，不换算成轨迹数。带星号的是预印本，或只有技术报告和发行说明。

## 2022–2023：动作还不是 VLA，配方已经在了

| 模型 | 时间 | 论文或项目 | 数据 | 它定下来的东西 |
|---|---|---|---|---|
| RT-1 | 2022-12 | https://arxiv.org/abs/2212.06817 ，https://robotics-transformer1.github.io/ | 约 13 万条，700 多个任务，13 台同一型号 | 图像和语言 token 上的 Transformer。数据多样性比单纯堆量有用 |
| PaLM-E | 2023-03 | https://arxiv.org/abs/2303.03378 | 网页视觉语言、仿真、Language-Table、移动操作 | 562B 的具身语言模型当规划器，本身不是 50 Hz 的策略 |
| Diffusion Policy | 2023-03 | https://arxiv.org/abs/2303.04137 ，https://diffusion-policy.cs.columbia.edu/ | 每个任务几十到两百条真机 | 策略是对动作序列的条件去噪 |
| ACT | 2023-04 | https://arxiv.org/abs/2304.13705 ，https://tonyzhaozh.github.io/aloha/ | ALOHA 上每任务约 50 条 | 动作分块加条件变分 Transformer。低成本双臂平台也是从这里来的 |
| RT-2 | 2023-07 | https://arxiv.org/abs/2307.15818 ，https://robotics-transformer2.github.io/ | RT-1 的数据与网页视觉问答一起微调 | 提出 VLA。动作写成文本 token。55B 约 1–3 Hz，5B 变体约 5 Hz，云端 TPU |
| Open X-Embodiment | 2023-10 | https://arxiv.org/abs/2310.08864 ，https://robotics-transformer-x.github.io/ | 数据集：100 万条以上轨迹，22 种本体 | 跨实验室的统一格式。RT-X 显示跨本体有正迁移 |
| RoboFlamingo | 2023-11 | 综述 Table 5 | CALVIN 上约 2.4 万条带语言标注的演示 | 开放视觉语言模型加一个显式历史策略头，轻量微调就能在 CALVIN 上竞争 |

## 2024：开源通才和 flow matching

| 模型 | 时间 | 论文或项目 | 数据 | 它定下来的东西 |
|---|---|---|---|---|
| 3D-VLA | 2024-03 | 综述 Table 5 | 机器人数据、RLBench、CALVIN、人类视频做成的三维指令集 | 生成目标图像和点云的三维语言模型 |
| Octo | 2024-05 | https://arxiv.org/abs/2405.12213 ，https://octo-models.github.io/ | 80 万条，25 个 OXE 数据集 | 开源 93M 扩散策略。换传感器和动作空间时改的是适配器 |
| OpenVLA | 2024-06 | https://arxiv.org/abs/2406.09246 ，https://openvla.github.io/ ，https://github.com/openvla/openvla | 97 万条筛选过的 OXE | 开源 7B。约 6 Hz，一张 RTX 4090。以大约七分之一的参数超过 55B 的 RT-2-X。支持 LoRA 和量化 |
| ECoT | 2024-07 | 综述 Table 5，Embodied Chain-of-Thought | BridgeData V2 约 6 万条，推理文本是合成的 | 先写计划、子任务、运动、框和夹爪，再动作。没有新的机器人数据，OpenVLA 绝对成功率加 28 个点 |
| TinyVLA | 2024-09 | https://arxiv.org/abs/2409.12514 | 不做机器人预训练。每任务约 50 条 | 小视觉语言模型加扩散解码器。A6000 上单次预测约 14 ms |
| GR-2 | 2024-10 | 综述 Table 5，预印本 | 3800 万段网页视频，然后约 4 万条机器人轨迹 | 先做视频生成预训练，再联合预测视频和动作 |
| RDT-1B | 2024-10 | https://arxiv.org/abs/2410.07864 | 46 个数据集、100 万条以上；双臂微调 6 千条 | 1.2B 扩散 Transformer。统一的物理动作空间 |
| LAPA | 2024-10 | https://arxiv.org/abs/2410.11758 | 没有动作标签的视频：Bridge、OXE 或 SSv2 | VQ-VAE 潜动作。没有动作标签也能预训练 |
| π0 | 2024-10 | https://arxiv.org/abs/2410.24164 ，https://www.physicalintelligence.company/blog/pi0 ，https://github.com/Physical-Intelligence/openpi | 内部约 1 万小时、7 种构型，加 OXE | PaliGemma 骨干加 flow-matching 动作专家。3.3B。板上每块动作 73 ms，控制最高约 50 Hz。一张 4090 |
| CogACT | 2024-11 | https://arxiv.org/abs/2411.19650 | OXE 约 100 万条；真机微调 400 条 | 视觉语言模型的认知特征去条件一个扩散动作 Transformer |

## 2025：配方、小模型、家务、强化学习

| 模型 | 时间 | 论文或项目 | 数据 | 它定下来的东西 |
|---|---|---|---|---|
| FAST | 2025-01 | https://arxiv.org/abs/2501.09747 | DROID 7.5 万条；π 的 1 万小时混合 | DCT 压缩动作 token。自回归训练最快约 5 倍 |
| SpatialVLA | 2025-01 | https://arxiv.org/abs/2501.15830 | 110 万条，OXE 子集加 RH20T | 自我中心的三维位置编码。按机器人自适应的动作网格 |
| HAMSTER | 2025-02 | 综述 Table 5 | 域外：1 万 Bridge、约 4.5 万 DROID 路径、RLBench、77 万点 | 高层视觉语言模型画二维路径，三维低层策略去执行 |
| DexVLA | 2025-02 | 综述 Table 5 | 约 100 小时跨本体演示 | 1B 的可插入扩散专家。按本体排课程 |
| Hi Robot | 2025-02 | 综述 Table 5 | 遥操作技能，加视觉语言模型生成的提示 | 高层处理开放提示和执行中的口头纠正 |
| OpenVLA-OFT | 2025-02 | https://arxiv.org/abs/2502.19645 | 在 LIBERO、ALOHA、BridgeData V2 上微调 | 并行解码、动作块、连续动作、L1。LIBERO 从 76.5% 到 97.1%。吞吐约 71 Hz，延迟 0.11 s。真机双臂 25 Hz。一张 A100。吞吐相对原 OpenVLA 约 26 倍 |
| GR00T N1 | 2025-03 | https://arxiv.org/abs/2503.14734 ，https://github.com/NVIDIA/Isaac-GR00T | 人类视频、78 万条仿真、30 万条神经轨迹、真人形数据 | 开源双系统。2.2B。16 步动作块 63.9 ms。视觉语言骨干约 10 Hz，动作 120 Hz。一张 L40。后续 N1.5–N1.7 只有发行说明，见 [open-source.md](open-source.md) |
| Gemini Robotics | 2025-03 | 技术报告。综述不把未写清的连接方式当成已验证结构 | ALOHA 2 数千小时遥操作，加 Gemini 数据 | 云端骨干加机载解码器。端到端约 250 ms，有效控制 50 Hz |
| π0.5 | 2025-04 | https://arxiv.org/abs/2504.16054 ，https://www.physicalintelligence.company/blog/pi05 | 约 100 个家庭的联合训练、跨本体、网页、子任务 | 在训练时没见过的家里做长程打扫。先预测子任务再预测动作 |
| UniVLA | 2025-05 | https://arxiv.org/abs/2505.06111 | OXE 子集、GNM 导航、Ego4D | 任务中心的潜动作，落在 DINOv2 空间。操作和导航放进同一个预训练 |
| π0.5 的知识隔离 | 2025-05 | 综述 Table 5，π0.5-KI | π 的混合数据加视觉语言数据 | 挡住从动作专家反传到骨干的梯度，避免动作损失冲掉语义 |
| SmolVLA | 2025-06 | https://arxiv.org/abs/2506.01844 ，https://huggingface.co/blog/smolvla ，https://github.com/huggingface/lerobot | 2.29 万条，481 个社区 SO-100 数据集 | 0.45B。异步推理。面向消费级 GPU 和 CPU |
| Real-Time Chunking | 2025-06 | 综述引用的推理方法，用在 π0.5 上 | 不重新训练 | 已经要执行的动作锁住，其余位置按上一段的剩余动作补全，换块时不跳 |
| MolmoAct | 2025-08 | 综述 Table 5。第二代仓库见开源页 | OXE 子集、1 万条 MolmoAct 轨迹、网页数据 | 深度 token、可编辑的轨迹痕迹，然后才是动作。权重和数据公开 |
| VLA-Adapter | 2025-09 | https://arxiv.org/abs/2509.09372 | 不做机器人预训练。LIBERO、CALVIN 的演示 | 0.5B，Bridge Attention。单卡约 8 小时训完。LIBERO 上吞吐 219 Hz、延迟 0.04 s，硬件是 H100 |
| Gemini Robotics 1.5 | 2025-10 | 技术报告 | ALOHA、双臂 Franka、Apollo 人形，加网页 | 跨本体的 Motion Transfer。动作之前有自然语言推理 |
| X-VLA | 2025-10 | 综述 Table 5 | 29 万条：DROID、RoboMind、AgiBot World | 每个数据源一个软提示。0.9B flow-matching Transformer。LIBERO 约 98% |
| VLA-0 | 2025-10 | https://arxiv.org/abs/2510.13054 | 不做机器人预训练。LIBERO，真机每任务 100 条 | 动作写成普通文本，视觉语言模型结构不动。桌面 RTX 5090 上约 4 Hz |
| MemER | 2025-10 | 综述 Table 5。ICLR 2026 | 每任务 50 条。骨干是 π0.5-DROID 和 Qwen2.5-VL-7B | 高层选出关键帧当情景记忆。高层约 1 Hz，低层约 2 Hz |
| AsyncVLA（flow matching） | 2025-11 | 综述 Table 5，预印本 | OXE 预训练；LIBERO、Bridge、Fractal 微调 | 异步 flow matching，按置信度自我纠正 |
| π\*0.6 | 2025-11 | 综述 Table 5。方法名 RECAP | 多机演示、自主 rollout、专家纠正 | 价值函数加按优势条件化的策略。叠衣服、做咖啡、装箱。最难的任务吞吐翻倍以上，失败率大约减半 |

## 2026：数据规模、可控和统一

| 模型 | 时间 | 论文或项目 | 数据 | 它定下来的东西 |
|---|---|---|---|---|
| LingBot-VLA | 2026-01 | 综述 Table 5，预印本。2.0 仓库 https://github.com/Robbyant/lingbot-vla-v2 | 论文报告约 2 万小时遥操作，9 种双臂 | 从 3 千小时加到 2 万小时，下游持续变好。4 个平台、100 个任务 |
| VLA-JEPA | 2026-02 | https://arxiv.org/abs/2602.10098 | DROID 7.6 万条加 22 万段人类视频 | JEPA 式的潜在世界模型预训练。22 个主模型里，它和 π0.7 是仅有的两个把未来观测当成预测目标的 |
| SimVLA | 2026-02 | 综述 Table 5，预印本。不要和 2026-10 的另一篇同名论文混用 | 基准模型不做机器人预训练。真机模型约 500 小时 Galaxea | SmolVLM-0.5B 编码器加小 flow-matching 头。LIBERO 98.6%。用来说明很多涨点分不清是方法还是训练配方 |
| π0.7 | 2026-04 | 综述 Table 5，预印本 | 含失败的演示、自主 rollout、人类视频 | 用元数据和子目标图像做引导，低质量数据可以留下来。报告跨本体零样本叠衣服 |
| Qwen-VLA | 2026-05 | https://arxiv.org/abs/2605.30280 ，https://github.com/QwenLM/Qwen-VLA | 真机、第一人称人类视频、720 万条仿真、视觉语言导航和视觉语言数据 | 一个模型做操作、导航和轨迹预测。LIBERO 97.9%，RxR 59.6%。两种本体一起训的消融里没有明显互损。2026-11 盘点时官方仓库主要是技术报告 |

2026-10 另有一篇题目是 *SimVLA: Zero-Shot Sim-to-Real VLA Learning for Mobile Manipulation*，https://arxiv.org/abs/2610.11248 。它和综述 Table 5 里 2026-02 的 0.5B 受控基线不是同一篇，引用时写全标题。

## 部署时的硬件

综述 Table 2 里，点名硬件的模型都跑在单张桌面或数据中心 GPU，或云端 TPU。机器人内嵌电脑只出现在拆分系统的边缘半边。导航模型常见是 7B–8B 放在远程 4090 或 A100 上。速度有的写吞吐，有的写每块延迟，有的写控制频率，不能排成一张榜。VLA-Perf 用解析的延迟模型来补这件事，见综述第 9 节。

大模型几赫兹时，同步执行会在每个动作块边界把机器人停住。异步执行（SmolVLA、导航 AsyncVLA）让下一块在当前块执行时就算。若两段计划不一致，切换时会跳。Real-Time Chunking 把已经承诺的动作固定，只补全还没执行的部分。
