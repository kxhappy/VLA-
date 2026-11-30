# 开源仓库

检索截止 2026-11。前半是论文系统的代码。后半是 2026 年的工程发布。星标和「项目自述」的小时数来自深蓝学院 2026-11-15 的盘点，统计日 2026-11-11，会过时，只用来判断仓库还在不在维护，不用来排名。https://www.shenlanxueyuan.com/news/detail/224

发行说明里的数字没有独立论文。GR00T N1.5 到 N1.7 属于这一类，生命周期综述 Table 4 把它们单独列出，并写明不能按论文标准核查。

## 有论文的代码入口

| 系统 | 仓库或项目页 |
|---|---|
| RT-1 | https://robotics-transformer1.github.io/ |
| RT-2 | https://robotics-transformer2.github.io/ |
| Open X-Embodiment | https://robotics-transformer-x.github.io/ |
| Diffusion Policy | https://diffusion-policy.cs.columbia.edu/ |
| ACT / ALOHA | https://tonyzhaozh.github.io/aloha/ |
| Octo | https://octo-models.github.io/ |
| OpenVLA | https://github.com/openvla/openvla |
| π0、π0-FAST、π0.5 | https://github.com/Physical-Intelligence/openpi |
| OpenVLA-OFT | 论文 https://arxiv.org/abs/2502.19645 |
| SmolVLA | https://github.com/huggingface/lerobot |
| GR00T N1 及后续发行 | https://github.com/NVIDIA/Isaac-GR00T |
| Qwen-VLA | https://github.com/QwenLM/Qwen-VLA |
| DROID 数据 | https://droid-dataset.github.io/ |
| LIBERO | https://libero-project.github.io/ |
| SO-100 / SO-101 手臂 | https://github.com/TheRobotStudio/SO-ARM100 |

openpi 的 README 写明：仓库里有 π0、基于 FAST 的自回归 π0，以及 π0.5。PyTorch 与 JAX 都有。π0-FAST、混合精度、FSDP、LoRA 和训练时的 EMA，在读到的 README 版本里还没有 PyTorch 实现。底模在 1 万小时以上的机器人数据上预训练。作者写明这些模型是为自己的机器人做的，换到 ALOHA 或 DROID 上不保证能用。

## GR00T 发行线

只有 N1 有论文，https://arxiv.org/abs/2503.14734 。下面四行里后三行来自仓库发行说明。

| 版本 | 骨干 | 相对上一版 |
|---|---|---|
| N1 | Eagle-2 | 双系统：视觉语言模型加 flow-matching 的 diffusion transformer。2.2B。真人形、人类视频、仿真、生成轨迹 |
| N1.5 | Eagle 2.5，预训练和微调都冻结 | MLP 适配器。FLARE 未来潜变量对齐，用来学第一人称人类视频。DreamGen 轨迹。Fourier GR-1 上的语言跟随从 N1 的 46.6% 报到 93.3%。增加单臂末端头和 AgiBot Genie-1 |
| N1.6 | 内部 Cosmos-Reason-2B 变体。发行说明里的权重名和 N1.7 更新日志里的 Eagle-Block2A-2B-v2 可能是同一个 | DiT 加到 32 层。去掉适配器，视觉语言模型最上 4 层解冻。相对状态的动作块。YAM 双臂、AgiBot Genie-1、仿真 Galaxea R1 Pro、Unitree G1 移动操作。机器人数据合计 1 万小时以上 |
| N1.7 | Cosmos-Reason2-2B，Qwen3-VL 架构 | 3B。人和机器人共用相对末端动作空间。预训练加入约 2 万小时 EgoScale。DiT 减到 16 层。状态和动作维度从 29 到 132，动作视野从 16 步到 40。可导出 ONNX / TensorRT。Apache-2.0。发行说明称和 N1.6 相当，泛化和听指令更好 |

## 2026 年盘点里的仓库

| 项目 | 时间 | 团队 | 仓库 | 盘点时公开了什么 |
|---|---|---|---|---|
| GR00T N1.7 | 2026-07 | NVIDIA | https://github.com/NVIDIA/Isaac-GR00T | 代码、权重、微调、部署。系列累计星标约 8.3k |
| LingBot-VLA 2.0 | 2026-07 | 蚂蚁灵波 | https://github.com/Robbyant/lingbot-vla-v2 | 代码、预训练权重、RoboTwin 后训练。项目自述约 5 万小时机器人轨迹加 1 万小时第一人称视频，约 20 种构型，含灵巧手、腰、头和底盘。这是 2.0 的自述，不要和 2026-01 论文里的约 2 万小时混成一个数 |
| Ψ0 | 2026-03 | PSI Lab | https://github.com/physical-superintelligence-lab/Psi0 | 训练代码、检查点、SIMPLE 仿真、真机说明。约 2.9k 星。高层出全身动作块，底层跟踪控制器负责走稳 |
| MolmoAct2 | 2026-05 | Ai2 | https://github.com/allenai/molmoact2 | 权重、训练、数据、LeRobot、部署。约 820 星。示例从 SO-100、Franka DROID、双臂 YAM 开始 |
| Qwen-VLA | 2026-05 | 通义 | https://github.com/QwenLM/Qwen-VLA | 盘点时主要是技术报告和实验表，不是完整可跑权重。约 780 星 |
| Xiaomi-Robotics-1 | 2026-07 | 小米机器人 | https://github.com/XiaomiRobotics/Xiaomi-Robotics-1 | 权重、后训练、推理、评测。约 700 星。项目自述超过 10 万小时真实操作轨迹，大量来自不绑死构型的 UMI |
| UnifoLM-VLA-0 | 2026-01 | 宇树 | https://github.com/unitreerobotics/unifolm-vla | 训练、推理、权重、仿真和真机。约 640 星。官方展示单策略 12 类人形操作 |
| InternVLA-A1.5 | 2026-07 | 上海人工智能实验室 | https://github.com/InternRobotics/InternVLA-A-series | 代码和模型。约 570 星。训练时用视频模型做未来动态监督，推理时丢掉视频分支 |
| Hy-Embodied-0.5-VLA | 盘点未写月份 | 腾讯混元 | https://github.com/Tencent-Hunyuan/Hy-Embodied-0.5-VLA | 代码、模型、2000 小时以上 UMI 数据、从采集到强化学习后训练的流程。约 300 星 |
| TurboVLA | 2026-07 | 华中科技大学 | https://github.com/H-EmbodVis/TurboVLA | 训练、评测、权重。约 720 星。一块 RTX 4090 上约 32 Hz |
| τ0-VLA | 2026-08 | 上海创新研究院 | https://github.com/sii-research/tau-0-vla | 低层策略、高层提案、世界模型的权重和微调。约 640 星。长任务拆成可替换的两层 |
| OpenWAM | 2026-09 | 新加坡国立大学 | https://github.com/OpenWAM-Official/OpenWAM | 可替换的世界模型和动作模块。约 1.2k 星。项目自述训练规模超过 5 亿帧 |
| StarVLA | 盘点未写月份 | 见仓库 | https://github.com/starVLA/starVLA | 换骨干、动作头和数据不用重写训练框架。约 3.9k 星 |
| verl-vla | 2026-10 | 浙江大学 | https://github.com/verl-project/verl-vla | 仿真、训练卡、真机和人工干预放进同一条后训练。约 150 星 |
| vla-evaluation-harness | 2026-03 | Ai2 | 盘点原文的链接不完整，以 Ai2 组织下的仓库名为准 | 模型和榜拆成可插模块，环境隔离。约 610 星 |

盘点原文写明筛选标准是代码能否拿到、项目是否还活跃，遗漏是预期中的。星标不是质量排序。
