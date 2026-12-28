# Source audit · 源码核查

[English](../README.md) · [中文](../README_CN.md) · [CSV](../data/projects.csv) · [Results / 实验结果](benchmarks.md)

**2026-12-28** · 13 repositories. Each section links to the exact revision inspected. We read the linked files and repository metadata. No environment was installed and no result was independently reproduced. A linked release is evidence of an advertised artifact. Downloads, completeness and licensing of associated models and data require separate checks.

每节均链接到核查时的固定提交。核查覆盖所列源码、文档和仓库元数据，未安装运行环境或独立复现实验。权重与数据链接表示已找到发布入口，未逐份验证文件完整性。许可证栏来自 GitHub 仓库级元数据，仅用于定位原始许可文件。

## Release scope · 开放范围

Each cell describes what the pinned source or release materials support. “Unverified” means the review could not establish that step. Click the project for paths. A repository license does not automatically cover linked assets.

下表按可以核实的交付物区分开放程度。未核实的环节仍需证据。点击项目可查看具体入口，外链数据和模型的授权需单独确认。

| Project / 项目 | Runnable entry or artifact / 入口 | What still needs checking / 待核实 |
|---|---|---|
| [OpenRUA](#openrua) | Workspace, skill review / 工作区与技能复查 | Paper-era workspace parity / 论文时的初始工作区 |
| [HexaShell](#hexashell) | Episode loop, sandbox / 回合调度与沙箱 | Missing historical skills and logs / 缺少部分历史技能与开发记录 |
| [uni-robot-agent](#uni-robot-agent) | Hybrid runner, tool profiles / 混合执行与工具配置 | Exact observation flags / 观测开关 |
| [RPent](#rpent) | Cell execution, validation / 代码执行与校验 | Matching action-model service / 配套动作模型服务 |
| [Kinex](#kinex) | Practice driver, sandbox, simulator project / 练习、隔离与仿真入口 | Independent scoring of each version / 各版本独立评测 |
| [RAX](#rax) | Environment branches, logs / 环境分支与真机记录 | Branch and session correspondence / 分支与实验记录对应关系 |
| [RACaP](#racap) | Evolution orchestrator / 候选生成和版本晋升 | Cross-task regressions / 跨任务回归 |
| [PhyAgentOS](#phyagentos) | Skill runtime, semantic verifier / 技能运行时与语义验证 | Agreement with physical outcomes / 与物理结果的一致性 |
| [Fast-RUA](#fast-rua) | Action data, weights, SFT, GRPO / 数据、权重与训练入口 | End-to-end run, exact data revision / 全流程复跑和数据版本 |
| [RoboRSI](#roborsi) | Evaluation, checkpoint, iteration report / 评测、权重与迭代报告 | Unattended training and harness edits / 自动训练与工具修改 |
| [Hebbian RUA](#hebbian-rua) | Job contracts, controller / 任务约定与控制器 | Matching device configuration / 设备配置匹配 |
| [ROSClaw](#rosclaw) | Simulation receipts, synthetic fixtures / 仿真回执与合成测试 | Evidence origin per run / 每次运行的证据来源 |
| [OpenRAL](#openral) | ROS action schema, layered runtime / ROS 动作定义与分层执行 | Driver and hardware coverage / 驱动与硬件覆盖 |

<a id="openrua"></a>

## OpenRUA

[terminalworld/OpenRUA](https://github.com/terminalworld/OpenRUA) · [6100d5d2c0](https://github.com/terminalworld/OpenRUA/tree/6100d5d2c0ab266abc5bba74f13bf3bd4441b114) · [Apache-2.0](https://github.com/terminalworld/OpenRUA/blob/6100d5d2c0ab266abc5bba74f13bf3bd4441b114/LICENSE)

A coding agent writes ROS 2 clients and measurement code from a workspace. The reviewed revision can review past runs and save procedures as project skills. For the paper baseline, start with a clean workspace. A skill left over from an earlier trial changes what zero-shot means.

编程智能体在工作目录里编写 ROS 2 客户端和测量脚本。当前版本还能复查执行记录，并把操作流程保存为项目技能。 **复现要点**　复现论文的零样本基线时要清空技能目录。沿用上一轮保存的技能会改变实验条件。

[skills.md](https://github.com/terminalworld/OpenRUA/blob/6100d5d2c0ab266abc5bba74f13bf3bd4441b114/docs/skills.md) · [skill_review.py](https://github.com/terminalworld/OpenRUA/blob/6100d5d2c0ab266abc5bba74f13bf3bd4441b114/openrua/runner/skill_review.py) · [architecture.md](https://github.com/terminalworld/OpenRUA/blob/6100d5d2c0ab266abc5bba74f13bf3bd4441b114/docs/architecture.md)

[Study / 文献](https://arxiv.org/abs/2610.02459)

<a id="hexashell"></a>

## HexaShell

[HexaFuture/HexaShell](https://github.com/HexaFuture/HexaShell) · [cedcc8049b](https://github.com/HexaFuture/HexaShell/tree/cedcc8049b850efed76bdf769a2b4375889bfb10) · [Apache-2.0](https://github.com/HexaFuture/HexaShell/blob/cedcc8049b850efed76bdf769a2b4375889bfb10/LICENSE)

The model writes Python cells against a shared robot API. Each adapter supplies benchmark-specific observations, motion and task checks. The maintainers flag missing development records and some withheld skills. A public episode comparison changes perception, the loop and prompts together.

模型用 Python 调用统一机器人接口。适配器提供各环境的观测、动作和任务判定。 **复现要点**　维护者说明部分技能和开发记录未发布。公开回合对比同时改变了感知、执行循环和提示词，无法分离单项收益。

[episode.py](https://github.com/HexaFuture/HexaShell/blob/cedcc8049b850efed76bdf769a2b4375889bfb10/hexashell/runtime/episode.py) · [sandbox.py](https://github.com/HexaFuture/HexaShell/blob/cedcc8049b850efed76bdf769a2b4375889bfb10/hexashell/kernel/sandbox.py)

<a id="uni-robot-agent"></a>

## uni-robot-agent

[Open-RUA/uni-robot-agent](https://github.com/Open-RUA/uni-robot-agent) · [96c72ba9dc](https://github.com/Open-RUA/uni-robot-agent/tree/96c72ba9dc6f840deac8ff5cba001c91f4100bd2) · [MIT](https://github.com/Open-RUA/uni-robot-agent/blob/96c72ba9dc6f840deac8ff5cba001c91f4100bd2/LICENSE)

Direct and Hybrid modes expose robot tools and optional learned action models. The Clean tool profile reduces the action vocabulary. The RoboDojo default enables depth. For the paper’s RGB-only condition, check the depth flag and retain the camera calibration.

Direct 模式直接调用机器人工具，Hybrid 模式还能调用动作模型。Clean 配置把可用工具缩减到四个。 **复现要点**　RoboDojo 默认开启深度。按论文的纯 RGB 设置复现时需核对深度开关，并保留相机标定。

[architecture.md](https://github.com/Open-RUA/uni-robot-agent/blob/96c72ba9dc6f840deac8ff5cba001c91f4100bd2/docs/architecture.md) · [runner.py](https://github.com/Open-RUA/uni-robot-agent/blob/96c72ba9dc6f840deac8ff5cba001c91f4100bd2/uni_robot_agent/tools/hybrid/runner.py)

[Study / 文献](https://arxiv.org/abs/2611.01560)

<a id="rpent"></a>

## RPent

[RLinf/RPent](https://github.com/RLinf/RPent) · [ed2f68d930](https://github.com/RLinf/RPent/tree/ed2f68d9308accf5084a0cb147aceed6921f13d9) · [Apache-2.0](https://github.com/RLinf/RPent/blob/ed2f68d9308accf5084a0cb147aceed6921f13d9/LICENSE)

The planner can steer a frozen action model or execute bounded Python cells. JSON memo state carries information between cells. Log the policy mode and whether the action model ran. A code-only rollout and a VLA-assisted rollout use different capabilities.

规划器可以调度冻结的动作模型，也能执行受限 Python 代码。跨轮信息通过 JSON 格式的 memo 保存。 **复现要点**　记录策略模式及动作模型是否参与。纯代码与 VLA 辅助两种路径的能力边界不同。

[runtime.py](https://github.com/RLinf/RPent/blob/ed2f68d9308accf5084a0cb147aceed6921f13d9/rpent/code_policy/runtime.py) · [validation.py](https://github.com/RLinf/RPent/blob/ed2f68d9308accf5084a0cb147aceed6921f13d9/rpent/planner/rollout/validation.py)

[Study / 文献](https://arxiv.org/abs/2607.08448) · [Lento 1.0](https://arxiv.org/abs/2612.18627)

<a id="kinex"></a>

## Kinex

[stacx-lab/kinex](https://github.com/stacx-lab/kinex) · [f95fca4989](https://github.com/stacx-lab/kinex/tree/f95fca4989775a6286e94ea55c6975289840998e) · [Apache-2.0](https://github.com/stacx-lab/kinex/blob/f95fca4989775a6286e94ea55c6975289840998e/LICENSE)

A campaign schedules isolated trials and distills a versioned library. Independent task programs and agent-invoked skills have different deployment costs. Install each library in a fresh workspace. The campaign guide separates practice from evaluation and warns that stale files can survive an install.

系统隔离并调度多轮练习，提炼出带版本的能力库。独立运行的任务程序与智能体调用的技能有不同的部署成本。 **复现要点**　每版技能库都应装进全新的工作区。文档把练习和独立评测分开，旧工作区还可能残留上版文件。

[driver.py](https://github.com/stacx-lab/kinex/blob/f95fca4989775a6286e94ea55c6975289840998e/src/campaign/driver.py) · [code-as-skill.md](https://github.com/stacx-lab/kinex/blob/f95fca4989775a6286e94ea55c6975289840998e/docs/code-as-skill.md) · [sandbox.py](https://github.com/stacx-lab/kinex/blob/f95fca4989775a6286e94ea55c6975289840998e/src/campaign/sandbox.py)

[Study / 文献](https://arxiv.org/abs/2612.12448) · [Kinex-Sim](https://github.com/stacx-lab/kinex-sim) · [Practice loop](https://kinex-agent.org/docs/self-improvement/)

<a id="rax"></a>

## RAX

[robot-agent-exploration/rax](https://github.com/robot-agent-exploration/rax) · [db744f5950](https://github.com/robot-agent-exploration/rax/tree/db744f5950582c7c301f249192c0ed3c76517dd8) · [Apache-2.0](https://github.com/robot-agent-exploration/rax/blob/db744f5950582c7c301f249192c0ed3c76517dd8/LICENSE)

An agent explores with a frozen model and turns experience into robot programs. The main branch indexes environment-specific branches and provides skill instructions. Record the exact simulator branch, exploration budget and whether a skill library was mounted. The snapshot below covers the index and shared instructions.

冻结模型的智能体通过在线探索生成机器人程序。主分支提供各环境分支索引与技能说明。 **复现要点**　复现时记录仿真分支、探索预算和技能库挂载情况。下方固定版本覆盖主分支索引及共享说明。

[SKILL.md](https://github.com/robot-agent-exploration/rax/blob/db744f5950582c7c301f249192c0ed3c76517dd8/skills/experience-memory/SKILL.md) · [SKILL.md](https://github.com/robot-agent-exploration/rax/blob/db744f5950582c7c301f249192c0ed3c76517dd8/skills/continual-learning/SKILL.md) · [AGENT_HARNESSES.md](https://github.com/robot-agent-exploration/rax/blob/db744f5950582c7c301f249192c0ed3c76517dd8/docs/AGENT_HARNESSES.md)

[Study / 文献](https://arxiv.org/abs/2610.22496) · [LIBERO-PRO branch](https://github.com/robot-agent-exploration/rax/tree/libero-pro/container) · [Robot sessions](https://huggingface.co/datasets/robot-agent-exploration/robot-session-logs)

<a id="racap"></a>

## RACaP

[Robo-Harness/racap](https://github.com/Robo-Harness/racap) · [f93c37abd3](https://github.com/Robo-Harness/racap/tree/f93c37abd37c54432a8cc53740e1bd3e55520729) · [MIT](https://github.com/Robo-Harness/racap/blob/f93c37abd37c54432a8cc53740e1bd3e55520729/LICENSE)

An offline coding agent edits reusable policy APIs and the harness. The runtime visual agent selects calls from a frozen policy version. Paired promotion is local to the evaluated task group. Report old-task regressions and held-out transfer separately.

离线编程智能体修改策略接口和执行框架。运行时视觉智能体从已冻结版本中选择调用。 **复现要点**　候选版本在指定任务组上胜出，只说明该组有收益。旧任务退化与未见任务迁移需另测。

[orchestrator.py](https://github.com/Robo-Harness/racap/blob/f93c37abd37c54432a8cc53740e1bd3e55520729/evolution/harness/orchestrator.py) · [EVOLUTION.md](https://github.com/Robo-Harness/racap/blob/f93c37abd37c54432a8cc53740e1bd3e55520729/docs/EVOLUTION.md)

<a id="phyagentos"></a>

## PhyAgentOS

[PhyAgentOS/PhyAgentOS-core](https://github.com/PhyAgentOS/PhyAgentOS-core) · [1487929691](https://github.com/PhyAgentOS/PhyAgentOS-core/tree/1487929691f7e07383f408cdb15605bb260f5a52) · [MIT](https://github.com/PhyAgentOS/PhyAgentOS-core/blob/1487929691f7e07383f408cdb15605bb260f5a52/LICENSE)

The runtime separates planning, execution and verification. Verified experiences can feed skills and lessons. One verifier asks a model for a structured decision. Compare model judgements against an independent task predicate before treating them as labels. A valid JSON reply can still describe the wrong outcome.

框架分离规划、执行和验证。经验可以沉淀为技能和教训，其中一种验证器调用模型生成结构化判定。 **复现要点**　用独立任务判据核验模型评分后再用作标签。JSON 格式正确也可能误判物理结果。

[engine.py](https://github.com/PhyAgentOS/PhyAgentOS-core/blob/1487929691f7e07383f408cdb15605bb260f5a52/PhyAgentOS/verification/engine.py) · [manager.py](https://github.com/PhyAgentOS/PhyAgentOS-core/blob/1487929691f7e07383f408cdb15605bb260f5a52/PhyAgentOS/skill_runtime/manager.py)

[Study / 文献](https://arxiv.org/abs/2607.16636)

<a id="fast-rua"></a>

## Fast-RUA

[roboterax/Fast-RUA](https://github.com/roboterax/Fast-RUA) · [5c2f02c3d3](https://github.com/roboterax/Fast-RUA/tree/5c2f02c3d39a2fb89b7c31e9df61e7ded58ababc) · [Apache-2.0](https://github.com/roboterax/Fast-RUA/blob/5c2f02c3d39a2fb89b7c31e9df61e7ded58ababc/LICENSE)

A persistent Python session exposes 3D tools. The repository links decision data and model weights and includes SFT and online GRPO entry points. Check the exact action dataset variant. Decision latency ends at a complete tool call. Motion, perception services and retries all affect end-to-end time.

持久化 Python 会话提供三维测量工具。仓库链接决策数据与权重，包含 SFT 和在线 GRPO 训练入口。 **复现要点**　区分直接动作与带简短推理的训练数据。决策延迟计至完整工具调用生成，任务总耗时还受运动、感知服务和重试影响。

[episode.py](https://github.com/roboterax/Fast-RUA/blob/5c2f02c3d39a2fb89b7c31e9df61e7ded58ababc/src/fast_rua/agent_loop/episode.py) · [train.py](https://github.com/roboterax/Fast-RUA/blob/5c2f02c3d39a2fb89b7c31e9df61e7ded58ababc/sft/train.py) · [_launch_grpo.sh](https://github.com/roboterax/Fast-RUA/blob/5c2f02c3d39a2fb89b7c31e9df61e7ded58ababc/rl/scripts/_launch_grpo.sh) · [agent_loop.py](https://github.com/roboterax/Fast-RUA/blob/5c2f02c3d39a2fb89b7c31e9df61e7ded58ababc/src/fast_rua/agent_loop/agent_loop.py)

[Study / 文献](https://arxiv.org/abs/2612.06021) · [Method](https://roboterax.github.io/Fast-RUA/) · [Action data](https://huggingface.co/datasets/Haodong082399/Fast-RUA-SFT-Action) · [RL weights](https://huggingface.co/Haodong082399/Fast-RUA-27B-RL)

<a id="roborsi"></a>

## SenseNova-RoboRSI

[OpenSenseNova/SenseNova-RoboRSI](https://github.com/OpenSenseNova/SenseNova-RoboRSI) · [d703fea7d7](https://github.com/OpenSenseNova/SenseNova-RoboRSI/tree/d703fea7d7fac320b3996197b436358608d3a931) · [Apache-2.0](https://github.com/OpenSenseNova/SenseNova-RoboRSI/blob/d703fea7d7fac320b3996197b436358608d3a931/LICENSE)

The agent can inspect a proposed VLA trajectory and choose a segment or switch to code. The report compares three rounds of harness and student-model updates. The checkpoint, evaluation runner and training narrative provide different evidence. A command that reproduces the autonomous three-round development process remains unverified.

智能体可以检查 VLA 候选轨迹、选取片段或切换到代码执行。技术报告对比了三轮工具与学生模型迭代。 **复现要点**　公开权重、评测程序和训练描述分别证明不同环节。尚未核实能自动重跑三轮研发全过程的入口。

[sdk_episode.py](https://github.com/OpenSenseNova/SenseNova-RoboRSI/blob/d703fea7d7fac320b3996197b436358608d3a931/roborsi/planner/sdk_episode.py) · [runner.py](https://github.com/OpenSenseNova/SenseNova-RoboRSI/blob/d703fea7d7fac320b3996197b436358608d3a931/roborsi/evaluation/runner.py) · [sensenova-roborsi-27b.md](https://github.com/OpenSenseNova/SenseNova-RoboRSI/blob/d703fea7d7fac320b3996197b436358608d3a931/docs/sensenova-roborsi-27b.md)

[Study / 文献](https://huggingface.co/blog/sensenova/roborsi) · [27B weights](https://huggingface.co/sensenova/SenseNova-RoboRSI-27B)

<a id="hebbian-rua"></a>

## Hebbian RUA

[Hebbian-Robotics/rua](https://github.com/Hebbian-Robotics/rua) · [318cbcc5ca](https://github.com/Hebbian-Robotics/rua/tree/318cbcc5cab462d54b2b9985a292a301391796f1) · [MIT](https://github.com/Hebbian-Robotics/rua/blob/318cbcc5cab462d54b2b9985a292a301391796f1/LICENSE)

The application owns the agent loop. The server compiles typed jobs, and controllers execute them against live robot feedback. Track the robot configuration ID as well as the job. A new mounting or calibration can change the identity of the setup.

应用管理智能体循环。服务端编译带类型的任务，控制器结合机器人实时反馈执行。 **复现要点**　执行记录应包含机器人配置 ID。安装位置或标定变化可能改变设备配置标识。

[architecture.md](https://github.com/Hebbian-Robotics/rua/blob/318cbcc5cab462d54b2b9985a292a301391796f1/docs/architecture.md) · [runner.rs](https://github.com/Hebbian-Robotics/rua/blob/318cbcc5cab462d54b2b9985a292a301391796f1/controller/src/control_loop/runner.rs)

<a id="rosclaw"></a>

## ROSClaw

[ros-claw/rosclaw](https://github.com/ros-claw/rosclaw) · [311fe755ce](https://github.com/ros-claw/rosclaw/tree/311fe755ce5a7ea651346510b9dadb09b2a12adf) · [MIT](https://github.com/ros-claw/rosclaw/blob/311fe755ce5a7ea651346510b9dadb09b2a12adf/LICENSE)

The runtime handles action requests. The receipt verifier checks simulation evidence. A separate Darwin runner generates synthetic metrics for testing. Record which integration produced the evidence. A valid simulation receipt alone cannot establish hardware performance.

运行时管理动作请求和仿真证据。回执验证器核对仿真证据。独立的 Darwin 评测器生成合成指标用于测试。 **复现要点**　记录证据来自哪个适配器。有效的仿真回执无法单独证明真机性能。

[evidence.py](https://github.com/ros-claw/rosclaw/blob/311fe755ce5a7ea651346510b9dadb09b2a12adf/src/rosclaw/sandbox/evidence.py) · [runner.py](https://github.com/ros-claw/rosclaw/blob/311fe755ce5a7ea651346510b9dadb09b2a12adf/src/rosclaw/darwin/runner.py) · [SAFETY.md](https://github.com/ros-claw/rosclaw/blob/311fe755ce5a7ea651346510b9dadb09b2a12adf/docs/SAFETY.md)

<a id="openral"></a>

## OpenRAL

[OpenRAL/openral](https://github.com/OpenRAL/openral) · [afeb5a6acc](https://github.com/OpenRAL/openral/tree/afeb5a6accd3f8ff36a134c2a0f718d156f88e65) · [Apache-2.0](https://github.com/OpenRAL/openral/blob/afeb5a6accd3f8ff36a134c2a0f718d156f88e65/LICENSE)

Typed contracts connect a reasoner, skills, world state and a separate safety layer. The ROS action definition exposes the skill execution boundary. The project documents partial safety coverage. Track the driver and runtime used for each result and distinguish software checks from hardware tests.

推理、技能、世界状态与独立安全层通过带类型的接口连接。ROS 动作定义展示了技能执行边界。 **复现要点**　架构文档说明安全层仍有未覆盖部分。报告结果时区分软件检查和硬件试验，并标注驱动及运行时。

[overview.md](https://github.com/OpenRAL/openral/blob/afeb5a6accd3f8ff36a134c2a0f718d156f88e65/docs/architecture/overview.md) · [ExecuteRskill.action](https://github.com/OpenRAL/openral/blob/afeb5a6accd3f8ff36a134c2a0f718d156f88e65/packages/msgs/action/ExecuteRskill.action)
