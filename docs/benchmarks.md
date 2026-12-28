# Reading the numbers · 如何读实验结果

[English](../README.md) · [中文](../README_CN.md) · [Source audit / 源码](evidence.md) · [Protocol / 方案](protocol.md)

These are **author-reported** comparisons. Read each row within its own protocol. Numbers in different rows have different denominators, models or judges.

以下均为**原作者报告**，本项目未复跑。只在行内做对照。不同项目使用的样本、模型和判定方式有差异。

| Source / 来源 | What changed / 干预 | Metric / 指标 | Reported outcomes / 原文结果 |
|---|---|---|---|
| [OpenRUA](https://arxiv.org/abs/2610.02459) | Claude Code with Opus 5 and ROS 2, two simulation suites / 两个仿真套件 | Success / 成功率 | CaP-Bench **99.0%**, LIBERO-PRO **87.0%** |
| [Kinex, Fig. 8](https://arxiv.org/abs/2612.12448) | Empty → frozen round-10 library, same evaluation model / 空库到第十轮冻结库 | RoboCasa target success / 目标集成功率 | **41% → 82%** (+41 percentage points) |
| [HexaShell, public layouts](https://github.com/HexaFuture/HexaShell/blob/cedcc8049b850efed76bdf769a2b4375889bfb10/README.md) | TaskTools → shared API → shared API with skills / 任务工具、通用接口、通用接口加技能 | Successful episodes out of 420 / 成功回合数 | **157 → 284 → 351** |
| [Fast-RUA](https://arxiv.org/abs/2612.06021) | Harness-equipped base → SFT → SFT + RL / 固定工具后逐步训练 | Held-out RoboLab success / 未见基准成功率 | **20.0% → 42.1% → 50.8%** |
| [SenseNova-RoboRSI](https://huggingface.co/blog/sensenova/roborsi) | Preview, harness only, model only, joint / 初始、只改工具、只改模型、共同迭代 | RoboDojo progress / 任务进度分 | **10.0 / 24.8 / 32.2 / 34.7** |

## What each comparison supports · 结论边界

- **OpenRUA.** Two suites test feasibility in simulated manipulation. A zero-shot success rate does not measure decision speed. The paper allows up to 500 turns or 240 minutes of active time per episode. The caps are budgets, not observed averages.

  两项结果说明通用编程智能体能在仿真中完成操作。论文的单回合预算上限为 500 轮或 240 分钟有效时间，不能据此推算平均耗时。

- **Kinex.** Claude Opus 5.5 produced the library on the practice split. GPT-6.2 Astra evaluated each frozen version in fresh sessions on 50 target tasks with two seeds each. This design tests transfer of external artifacts across models. A second result on RoboDojo, 77.4% to 79.8%, shows how much the gain varies by setting.

  练习和评测使用不同模型。每个冻结版本都在 50 个目标任务、每任务两个种子上重新评测，每版 100 回合。RoboDojo 的提升为 77.4% 到 79.8%，因此不能把翻倍收益推广到所有环境。

- **HexaShell.** The public comparison uses seed 0. The first transition changes the agent loop, perception, motion and prompt together. The maintainers separately report 152 successes on 420 development episodes. Mixing those with the 157 public-layout successes changes the population.

  公开布局固定种子 0。第一步同时改变了执行循环、感知、动作和提示词。开发集的 152/420 与公开布局的 157/420 来自两次评测，分母相同也不能混用。

- **Fast-RUA.** The held-out comparison covers 120 tasks with two seeds. Online RL on LIBERO adds 8.7 percentage points over SFT on that evaluation. The reported sub-second metric measures observation submission to receipt of a complete tool call. For deployment, also time perception, motion, recovery and the full episode.

  评测覆盖 120 个任务，每任务两个种子。LIBERO 在线强化学习后，未见基准相对 SFT 提升 8.7 个百分点。亚秒级延迟只统计提交观测到收到完整工具调用的时间。

- **RoboRSI.** At seed 0 and layout 0 the joint run scores 2.5 points above model-only. The four development paths are not a factorial test with the same trained checkpoint crossed with both harnesses. The score difference alone cannot identify an interaction or establish autonomous authorship.

  在种子 0、布局 0 下，共同迭代比只训模型高 2.5 个进度分。四条研发路径没有把同一个训练后权重与两个工具版本逐一交叉测试。这个差值无法单独证明协同效应，也无法证明改动由智能体自主提出。

## A check before aggregating results · 汇总前的一项检查

Inspect how the outcome was calculated. At the pinned revision, ROSClaw’s [Darwin benchmark runner](https://github.com/ros-claw/rosclaw/blob/311fe755ce5a7ea651346510b9dadb09b2a12adf/src/rosclaw/darwin/runner.py) generates deterministic synthetic outcomes from a skill identifier and random seeds. Its [simulation receipt verifier](https://github.com/ros-claw/rosclaw/blob/311fe755ce5a7ea651346510b9dadb09b2a12adf/src/rosclaw/sandbox/evidence.py) is a different path. Treat the former as a software fixture and verify the underlying experiment before using any metric.

先查看分数怎样生成。此版本 ROSClaw 的 Darwin 评测器会依据技能标识和随机种子生成合成指标。另一条仿真回执验证路径单独存在。前者适合测试软件流程，不能直接当作机器人实测。此判断仅适用于链接中的具体实现。
