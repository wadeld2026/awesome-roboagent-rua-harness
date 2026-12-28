# Awesome RoboAgent（RUA） Harness

**[English](README.md) · [简体中文](README_CN.md)** &nbsp; / &nbsp; 2026-12-28 &nbsp; / &nbsp; 13 个仓库 · 33 个固定版本的源码与文档入口

一份关于 **Robot-Use Agent（RUA，机器人使用智能体）** 的技术综述。编程智能体怎样操作机器人？一次操作的经验如何带入下次任务？公开材料究竟支持复现到哪一步？

[专题综述](docs/survey_CN.md) · [源码核查](docs/evidence.md) · [实验结果](docs/benchmarks.md) · [评测方案](docs/protocol.md) · [CSV 清单](data/projects.csv) · [参与贡献](CONTRIBUTING.md)

## 从一次关抽屉说起

让机器人关上抽屉。Python 调用正常返回，画面中却还留着一条缝。谁能发现？谁负责纠正？换一个新会话，上次的经验还能用吗？

**Harness** 把模型决策、工具、观测、执行和反馈连接起来。Coding Agent 描述智能体怎么解题，RUA 描述它操作什么。一个智能体可以同时属于两类。[OpenRUA 论文](https://arxiv.org/abs/2610.02459)直接检验了这一交集。[RUA 短文](https://web.mit.edu/phillipi/www/writing/robot-use-agents.html)介绍了更宽泛的定义。

| 研究问题 | 优先阅读 | 对照时要固定什么 |
|---|---|---|
| 通用编程智能体能走多远？ | [OpenRUA](docs/evidence.md#openrua) | 空工作区、原生传感器、时间预算 |
| 缩小工具接口有帮助吗？ | [uni-robot-agent](docs/evidence.md#uni-robot-agent)、[HexaShell](docs/evidence.md#hexashell) | 相机输入、深度信息、动作预算 |
| 什么能力能跨会话保留？ | [Kinex](docs/evidence.md#kinex)、[RAX](docs/evidence.md#rax) | 冻结权重、更换布局、清空历史记录 |
| 如何判断是否接受一次技能修改？ | [RACaP](docs/evidence.md#racap) | 配对初始状态、独立成功判据 |
| 模型训练带来了什么？ | [Fast-RUA](docs/evidence.md#fast-rua)、[RoboRSI](docs/evidence.md#roborsi) | 工具版本、模型版本、计分规则 |

## 机器人接口与执行循环

| 项目 | 关键机制 | 证据 |
|---|---|---|
| [**OpenRUA**](https://github.com/terminalworld/OpenRUA) | 编程智能体在工作目录里编写 ROS 2 客户端和测量脚本。当前版本还能复查执行记录，并把操作流程保存为项目技能。 | [源码](docs/evidence.md#openrua) · [文献](https://arxiv.org/abs/2610.02459) |
| [**HexaShell**](https://github.com/HexaFuture/HexaShell) | 模型用 Python 调用统一机器人接口。适配器提供各环境的观测、动作和任务判定。 | [源码](docs/evidence.md#hexashell) |
| [**uni-robot-agent**](https://github.com/Open-RUA/uni-robot-agent) | Direct 模式直接调用机器人工具，Hybrid 模式还能调用动作模型。Clean 配置把可用工具缩减到四个。 | [源码](docs/evidence.md#uni-robot-agent) · [文献](https://arxiv.org/abs/2611.01560) |
| [**RPent**](https://github.com/RLinf/RPent) | 规划器可以调度冻结的动作模型，也能执行受限 Python 代码。跨轮信息通过 JSON 格式的 memo 保存。 | [源码](docs/evidence.md#rpent) · [文献](https://arxiv.org/abs/2607.08448) |

## 探索、技能与验证

| 项目 | 关键机制 | 证据 |
|---|---|---|
| [**Kinex**](https://github.com/stacx-lab/kinex) | 系统隔离并调度多轮练习，提炼出带版本的能力库。独立运行的任务程序与智能体调用的技能有不同的部署成本。 | [源码](docs/evidence.md#kinex) · [文献](https://arxiv.org/abs/2612.12448) |
| [**RAX**](https://github.com/robot-agent-exploration/rax) | 冻结模型的智能体通过在线探索生成机器人程序。主分支提供各环境分支索引与技能说明。 | [源码](docs/evidence.md#rax) · [文献](https://arxiv.org/abs/2610.22496) |
| [**RACaP**](https://github.com/Robo-Harness/racap) | 离线编程智能体修改策略接口和执行框架。运行时视觉智能体从已冻结版本中选择调用。 | [源码](docs/evidence.md#racap) |
| [**PhyAgentOS**](https://github.com/PhyAgentOS/PhyAgentOS-core) | 框架分离规划、执行和验证。经验可以沉淀为技能和教训，其中一种验证器调用模型生成结构化判定。 | [源码](docs/evidence.md#phyagentos) · [文献](https://arxiv.org/abs/2607.16636) |

## 机器人使用模型训练

| 项目 | 关键机制 | 证据 |
|---|---|---|
| [**Fast-RUA**](https://github.com/roboterax/Fast-RUA) | 持久化 Python 会话提供三维测量工具。仓库链接决策数据与权重，包含 SFT 和在线 GRPO 训练入口。 | [源码](docs/evidence.md#fast-rua) · [文献](https://arxiv.org/abs/2612.06021) |
| [**SenseNova-RoboRSI**](https://github.com/OpenSenseNova/SenseNova-RoboRSI) | 智能体可以检查 VLA 候选轨迹、选取片段或切换到代码执行。技术报告对比了三轮工具与学生模型迭代。 | [源码](docs/evidence.md#roborsi) · [文献](https://huggingface.co/blog/sensenova/roborsi) |

## 物理执行与证据

| 项目 | 关键机制 | 证据 |
|---|---|---|
| [**Hebbian RUA**](https://github.com/Hebbian-Robotics/rua) | 应用管理智能体循环。服务端编译带类型的任务，控制器结合机器人实时反馈执行。 | [源码](docs/evidence.md#hebbian-rua) |
| [**ROSClaw**](https://github.com/ros-claw/rosclaw) | 运行时管理动作请求和仿真证据。回执验证器核对仿真证据。独立的 Darwin 评测器生成合成指标用于测试。 | [源码](docs/evidence.md#rosclaw) |
| [**OpenRAL**](https://github.com/OpenRAL/openral) | 推理、技能、世界状态与独立安全层通过带类型的接口连接。ROS 动作定义展示了技能执行边界。 | [源码](docs/evidence.md#openral) |

## 阅读顺序

1. [专题综述](docs/survey_CN.md)用同一个操作失败案例，串起接口、反馈、技能和模型训练。
2. [实验结果](docs/benchmarks.md)区分任务成功率、进度分和决策延迟，并拆解一次同时改动多个模块的版本对比。
3. [源码核查](docs/evidence.md)定位具体实现、评测指南、数据与权重，每项附一条复现注意事项。
4. [独立评测方案](docs/protocol.md)在冻结模型的前提下，检验新技能能否迁移到全新回合。

**收录范围**　关注机器人交互、技能复用、执行验证和工具使用训练。通用编程框架与底层动作模型只在具体的机器人集成中讨论。四组按主要阅读价值划分，同一项目可以跨越多种机制。

**证据边界**　本版进行了资料与源码核查。实验数字均来自原作者，尚未独立复现。欢迎提交包含配置和逐回合记录的复现结果。
