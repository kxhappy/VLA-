# 数据和评测

检索截止 2026-11。模型表里的数据量不要和这一页的「数据集本身有多大」混在一起。一个模型往往只用某个数据集的子集。

## 机器人数据

| 数据 | 链接 | 规模和用途 |
|---|---|---|
| RT-1 采集 | https://robotics-transformer1.github.io/ | 约 13 万条，700 多个任务。RT-2 的机器人半边 |
| Open X-Embodiment | https://arxiv.org/abs/2310.08864 ，https://robotics-transformer-x.github.io/ | 100 万条以上，22 种本体。Octo、OpenVLA、RDT-1B、SpatialVLA 的预训练底 |
| BridgeData V2 | 综述 Table 5 引用 | 约 6 万条。ECoT 和一批 WidowX 微调用它 |
| DROID | https://arxiv.org/abs/2403.12945 ，https://droid-dataset.github.io/ | 野外真机操作。FAST 用其中 7.5 万条。VLA-JEPA 用 7.6 万条 |
| ALOHA | https://tonyzhaozh.github.io/aloha/ | 低成本双臂。ACT 和后续双臂微调的硬件来源 |
| RH20T | 综述 Table 5，SpatialVLA 用它 | 和 OXE 子集一起，SpatialVLA 训到 110 万条 |
| RoboMind、AgiBot World | X-VLA 的训练混合，见综述 Table 5 | 和 DROID 一起共 29 万条 |
| Ego4D | https://arxiv.org/abs/2110.07058 | 第一人称人类视频。UniVLA 用它做无动作标签的预训练 |
| GR00T 的数据金字塔 | https://github.com/NVIDIA/Isaac-GR00T | 真人形、人类视频、仿真（N1 为 78 万条）、生成的神经轨迹（约 30 万）。N1.7 发行说明另加约 2 万小时 EgoScale |
| LingBot-VLA | 综述 Table 5 | 论文报告约 2 万小时遥操作，9 种双臂。从 3 千加到 2 万小时下游还在涨 |
| SmolVLA 的社区数据 | https://huggingface.co/blog/smolvla | 2.29 万条，481 个 SO-100 数据集，许可证允许再分发的那一部分 |
| π0 / π\*0.6 | https://arxiv.org/abs/2410.24164 | π0 约 1 万小时内部数据。π\*0.6 只写「数万小时」，并加入自主 rollout 和人工纠正 |

43 篇操作论文里，只有 16 篇给出单一的轨迹条数。有的只写小时，有的写「数千小时」。11 篇没有给出部署时的参数量。所以数据效率目前不能严格横比。综述附录给了一份最低报告清单：每个训练阶段的条数和小时、非机器人数据占比、本体数量、推理时参数量、在点名硬件上每个动作块的延迟。

异构动作空间放在一起训的办法，综述第 3.5 节列了几种：统一的物理动作空间（RDT-1B）、按数据源的软提示（X-VLA）、写进文本的本体条件（Qwen-VLA）、潜动作（LAPA、UniVLA）。Gemini Robotics 1.5 的 Motion Transfer 没有公开设计。

## 仿真榜

没有一个榜被当成 VLA 的唯一尺度。下面是论文里反复出现的。

| 榜 | 链接或出处 | 测什么 | 2026 年它还能说明什么 |
|---|---|---|---|
| LIBERO | https://arxiv.org/abs/2306.03310 ，https://libero-project.github.io/ | 仿真 Franka。空间、物体、目标、长程四套 | 报告最多。OpenVLA-OFT 97.1%，Qwen-VLA 97.9%，X-VLA 约 98%，综述中的 SimVLA 98.6%。VLA-0、VLA-Adapter 和该 SimVLA 没有机器人预训练也能到这个区间。它看不出大规模预训练加了什么 |
| CALVIN | https://arxiv.org/abs/2112.03227 | 四个环境里的语言条件长程序列。从 A–C 泛化到 D | 长程。Video Prediction Policy 在 ABC 到 D 上报告过相对提升 |
| SimplerEnv | https://arxiv.org/abs/2405.05941 | Google Robot 和 WidowX 的仿真复刻 | 少数和真机对过齐的仿真。相关强，只覆盖两种平台 |
| RoboCasa | 综述 Table 9，RSS 2024 | 大规模生成资产下的 100 个厨房任务 | Cosmos Policy 报告 67.1% |
| VLABench | 综述 Table 9，ICCV 2025 | 100 类任务、2000 个以上物体。世界知识、含蓄指令、长程推理 | 用来看模型会不会用常识，而不只是复现动作 |
| RoboTwin 2.0 | 综述 Table 9，ICML 2026 | 50 个双臂任务，5 种本体。杂乱、光照、背景、桌高、语言都做随机化 | 随机化写进榜本身。LeWAM 报告 92.3% |
| R2R-CE / RxR-CE | 综述 Table 9 | Habitat 连续环境里的视觉语言导航 | Qwen-VLA 在 RxR 上 59.6% |
| LIBERO-PRO | https://arxiv.org/abs/2510.03827 | 物体稍微离开训练位置 | OpenVLA 和 π0 在标准 LIBERO 上高于 90%，这里掉到 0%。π0.5 在其中一套上保住 38% |
| LIBERO-Plus | 综述第 9 节，CVPR 2026 | 七类扰动，含相机和起始姿态 | 相机或起始姿态把约 95% 打到 30% 以下。不少模型基本不听指令 |

## 真机评测

| 做法 | 出处 | 它解决的问题 |
|---|---|---|
| AutoEval | 综述第 9 节 | 自动判断成功并复位场景，可以昼夜跑。分数和人评接近。WidowX 场景对外开放 |
| RoboArena | 综述第 9 节 | 七个机构用同一套 DROID。盲比两个策略。600 次以上比较之后的排序，比单一中心评测更准 |
| RoboChallenge Table30 | https://robochallenge.ai/ | Dexmal 与 Hugging Face。UR5、Franka、ARX5、ALOHA 等约 20 台真机，30 个桌面任务。2025 年度报告：榜首平均成功率约 51%。叠碗、把物体放进盒子已经像入门任务。整理纸杯、做三明治仍接近做不动。精细操作成功率不足 15%。过程分普遍高于成功率，失败局里往往已经做完一半以上的步骤 |
| 视频模型当仿真器 | DreamGen Bench、GE-Sim | 便宜、可重复。综述写明还没有和真机对过齐 |

SimVLA 这篇受控基线的用途是：结构改动通常和数据、骨干、训练时长绑在一起，涨点归不到其中一件事上。报告时要有一个配方写死的对照。

效率可以单独成指标。VLA-Adapter 在 H100 上的 LIBERO 吞吐是 219 Hz，OpenVLA 在 4090 上约 6 Hz。硬件不同，这两个数不能写成「快 36 倍」。
