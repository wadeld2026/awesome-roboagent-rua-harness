# Awesome RoboAgent（RUA） Harness

**[English](README.md) · [简体中文](README_CN.md)** &nbsp; / &nbsp; 2026-12-28 &nbsp; / &nbsp; 13 repositories · 33 source and documentation links pinned to commits

A curated survey of **robot-use agents (RUAs)**. How does a coding agent operate a robot? What can it learn between episodes? Which parts of the system can someone else actually rebuild?

[Survey](docs/survey.md) · [Source audit](docs/evidence.md) · [Reported results](docs/benchmarks.md) · [Evaluation protocol](docs/protocol.md) · [CSV](data/projects.csv) · [Contribute](CONTRIBUTING.md)

## Start with a drawer

Ask an agent to close a drawer. Its Python call returns normally. The camera still shows a gap. Which part of the system notices? Which component can try again? What survives a new session?

A **harness** connects model decisions to tools, observations, execution and feedback. Here, *coding agent* describes how an agent can solve a problem, while *robot-use agent* describes what it operates. The same system can be both. The [OpenRUA study](https://arxiv.org/abs/2610.02459) gives a concrete test of that overlap. The [RUA essay](https://web.mit.edu/phillipi/www/writing/robot-use-agents.html) motivates the broader category.

| Question | Read first | What to hold constant |
|---|---|---|
| How far an ordinary coding agent gets | [OpenRUA](docs/evidence.md#openrua) | Empty workspace, native sensors, time budget |
| Whether a smaller API helps | [uni-robot-agent](docs/evidence.md#uni-robot-agent) and [HexaShell](docs/evidence.md#hexashell) | Camera inputs, depth access, action budget |
| What survives a fresh session | [Kinex](docs/evidence.md#kinex) and [RAX](docs/evidence.md#rax) | Frozen weights, new layouts, no transcripts |
| How to accept or reject a proposed edit | [RACaP](docs/evidence.md#racap) | Paired starts and independent success checks |
| What training changes | [Fast-RUA](docs/evidence.md#fast-rua) and [RoboRSI](docs/evidence.md#roborsi) | Tool revision, model revision, scoring protocol |

## Robot interfaces and agent loops

| Project | What to look for | Evidence |
|---|---|---|
| [**OpenRUA**](https://github.com/terminalworld/OpenRUA) | A coding agent writes ROS 2 clients and measurement code from a workspace. The reviewed revision can review past runs and save procedures as project skills. | [Source](docs/evidence.md#openrua) · [Study](https://arxiv.org/abs/2610.02459) |
| [**HexaShell**](https://github.com/HexaFuture/HexaShell) | The model writes Python cells against a shared robot API. Each adapter supplies benchmark-specific observations, motion and task checks. | [Source](docs/evidence.md#hexashell) |
| [**uni-robot-agent**](https://github.com/Open-RUA/uni-robot-agent) | Direct and Hybrid modes expose robot tools and optional learned action models. The Clean tool profile reduces the action vocabulary. | [Source](docs/evidence.md#uni-robot-agent) · [Study](https://arxiv.org/abs/2611.01560) |
| [**RPent**](https://github.com/RLinf/RPent) | The planner can steer a frozen action model or execute bounded Python cells. JSON memo state carries information between cells. | [Source](docs/evidence.md#rpent) · [Study](https://arxiv.org/abs/2607.08448) |

## Exploration, skills and verification

| Project | What to look for | Evidence |
|---|---|---|
| [**Kinex**](https://github.com/stacx-lab/kinex) | A campaign schedules isolated trials and distills a versioned library. Independent task programs and agent-invoked skills have different deployment costs. | [Source](docs/evidence.md#kinex) · [Study](https://arxiv.org/abs/2612.12448) |
| [**RAX**](https://github.com/robot-agent-exploration/rax) | An agent explores with a frozen model and turns experience into robot programs. The main branch indexes environment-specific branches and provides skill instructions. | [Source](docs/evidence.md#rax) · [Study](https://arxiv.org/abs/2610.22496) |
| [**RACaP**](https://github.com/Robo-Harness/racap) | An offline coding agent edits reusable policy APIs and the harness. The runtime visual agent selects calls from a frozen policy version. | [Source](docs/evidence.md#racap) |
| [**PhyAgentOS**](https://github.com/PhyAgentOS/PhyAgentOS-core) | The runtime separates planning, execution and verification. Verified experiences can feed skills and lessons. One verifier asks a model for a structured decision. | [Source](docs/evidence.md#phyagentos) · [Study](https://arxiv.org/abs/2607.16636) |

## Robot-use model training

| Project | What to look for | Evidence |
|---|---|---|
| [**Fast-RUA**](https://github.com/roboterax/Fast-RUA) | A persistent Python session exposes 3D tools. The repository links decision data and model weights and includes SFT and online GRPO entry points. | [Source](docs/evidence.md#fast-rua) · [Study](https://arxiv.org/abs/2612.06021) |
| [**SenseNova-RoboRSI**](https://github.com/OpenSenseNova/SenseNova-RoboRSI) | The agent can inspect a proposed VLA trajectory and choose a segment or switch to code. The report compares three rounds of harness and student-model updates. | [Source](docs/evidence.md#roborsi) · [Study](https://huggingface.co/blog/sensenova/roborsi) |

## Physical execution and evidence

| Project | What to look for | Evidence |
|---|---|---|
| [**Hebbian RUA**](https://github.com/Hebbian-Robotics/rua) | The application owns the agent loop. The server compiles typed jobs, and controllers execute them against live robot feedback. | [Source](docs/evidence.md#hebbian-rua) |
| [**ROSClaw**](https://github.com/ros-claw/rosclaw) | The runtime handles action requests. The receipt verifier checks simulation evidence. A separate Darwin runner generates synthetic metrics for testing. | [Source](docs/evidence.md#rosclaw) |
| [**OpenRAL**](https://github.com/OpenRAL/openral) | Typed contracts connect a reasoner, skills, world state and a separate safety layer. The ROS action definition exposes the skill execution boundary. | [Source](docs/evidence.md#openral) |

## Reading order

1. [From policy code to interactive agents](docs/survey.md) follows a single manipulation failure across interfaces, feedback and learning.
2. [Reported results](docs/benchmarks.md) separates task success, progress scores and decision latency. It includes a case where two generations of a harness differ in several ways at once.
3. [Source audit](docs/evidence.md) links implementation files, experiment guides, data and model releases. Each entry names a reproduction pitfall.
4. [A controlled comparison](docs/protocol.md) tests whether an improved skill transfers to a clean episode with a frozen model.

**Scope.** The catalog includes robot-facing runtimes, reusable skills, verification and model training for tool use. A general coding framework or a standalone motor policy enters the survey only through a concrete robot integration. The four headings group projects by their most informative use. They do not imply mutually exclusive architectures.

**Evidence.** This edition reviews source and publications. Experiment numbers come from the original authors. Independent replications are welcome with configuration and episode records.
