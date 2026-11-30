# 视频和带演示的项目页

检索截止 2026-11。VLA 没有一门和 CS224N 同等级、把所有模型讲完的公开课。能看的是：先把 Transformer 讲完，再看带录像的项目页，最后在 LeRobot 或 openpi 里把微调跑起来。

Transformer 的视频在 [transformer/videos.md](../transformer/videos.md)。

## 按这个顺序看

1. Transformer 三件套：3Blue1Brown 的注意力、李沐论文精读、Karpathy 手写 GPT。
2. ACT 和 Diffusion Policy 的项目页。看它们怎么把「一段动作」而不是「下一个词」当成模型输出。
3. RT-2 的项目页。看动作 token 和网页数据一起微调之后，语义泛化长什么样。
4. OpenVLA 项目页，然后 π0 的博客。前者是离散 token 的开源 7B，后者是 flow matching。
5. SmolVLA 博客。0.45B，社区数据，异步推理，有微调命令。
6. GR00T 仓库的 README 和发行说明。双系统人形，以及 N1 之后没有论文的版本差。

## 项目页

这些页面带录像或可复现的演示，比同题演讲转载稳定。

| 材料 | 链接 | 看什么 |
|---|---|---|
| RT-1 | https://robotics-transformer1.github.io/ | 大规模真机采集长什么样 |
| RT-2 | https://robotics-transformer2.github.io/ | 动作 token。网页知识迁移到抓取和摆放 |
| Open X-Embodiment | https://robotics-transformer-x.github.io/ | 22 种本体的数据格式 |
| Octo | https://octo-models.github.io/ | 小扩散通才，换机器人时改适配器 |
| OpenVLA | https://openvla.github.io/ | 7B 开源模型的任务录像 |
| π0 | https://www.physicalintelligence.company/blog/pi0 | 折衣服、收拾桌面。flow-matching 动作块 |
| π0.5 | https://www.physicalintelligence.company/blog/pi05 | 没见过的家庭里的长程打扫 |
| SmolVLA | https://huggingface.co/blog/smolvla | 结构图、异步推理、微调命令 |
| ALOHA / ACT | https://tonyzhaozh.github.io/aloha/ | 低成本双臂和动作分块 |
| Diffusion Policy | https://diffusion-policy.cs.columbia.edu/ | 动作扩散的任务录像 |
| DROID | https://droid-dataset.github.io/ | 野外采集协议 |
| Isaac GR00T | https://github.com/NVIDIA/Isaac-GR00T | 权重、微调和发行说明 |
| LeRobot 文档 | https://huggingface.co/docs/lerobot | 采集、训练、部署。SmolVLA 一节在 https://huggingface.co/docs/lerobot/en/smolvla |
| RoboChallenge | https://robochallenge.ai/ | 真机榜。Table30 的任务录像和年度报告 |

## 机器人学习的前置课

VLA 论文默认读者知道模仿学习、扩散策略和离线强化学习。公开课是 Berkeley CS285：https://rail.eecs.berkeley.edu/deeprlcourse/ 。它不讲 2025 年以后的 VLA，讲的是这些模型下面的决策和学习。

LeRobot 的硬件入口是 SO-100 / SO-101：https://github.com/TheRobotStudio/SO-ARM100 。SmolVLA 博客写的微调起点是大约 50 条演示，同一种变化要重复多次。25 条在他们的叠方块实验里不够。
