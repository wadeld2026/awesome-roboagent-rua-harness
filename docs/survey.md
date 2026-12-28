# When a coding agent operates a robot

[Home](../README.md) · [中文](survey_CN.md) · [Source audit](evidence.md) · [Reported results](benchmarks.md)

A simulated drawer stays open by a few centimeters. The agent issued a valid motion, the controller finished, and the last picture was taken before the gripper let go. Three explanations fit this trace. The drawer may have moved back, the gripper may have slipped, or the picture may simply be stale. This example is illustrative. It shows why a robot harness needs to keep track of what each observation can establish.

## 1. Where does the agent make a decision?

A coding agent can write a program once, or observe its effects and revise it while it runs. [Code as Policies](https://arxiv.org/abs/2209.07753) expresses control logic in generated programs. [CodeAct](https://arxiv.org/abs/2402.01030) gives an agent executable actions and interpreter feedback over multiple turns. [OpenRUA](evidence.md#openrua) applies a familiar [coding-agent loop](https://openai.com/index/unrolling-the-codex-agent-loop/) to a ROS 2 workspace. These are three compatible design choices.

One question distinguishes their deployments. If the drawer moves back after the first command, **who chooses the next action**? A generated controller can branch on a sensor reading. A model can ask for a new image and change its plan. A learned action model can generate a short sequence that a planner inspects before execution. [RoboRSI](evidence.md#roborsi) exposes this last choice explicitly.

The terms S2 and S1 below indicate planner and action executor. A project can use different terminology or combine both roles. We identify the component that actually changes before calling an update “learning.”

## 2. What does the harness own?

| Boundary | Example | What a fair comparison must disclose |
|---|---|---|
| Agent to workspace | [OpenRUA](evidence.md#openrua) exposes the robot’s native software interfaces | Starter scripts, skills and files present before the first turn |
| Model to tool | [HexaShell](evidence.md#hexashell) accepts Python cells against a shared API | Camera calibration, depth, masks and geometry available to the caller |
| Planner to policy | [RPent](evidence.md#rpent) can steer a frozen action model | Which policy ran, who chose its arguments and when it could be interrupted |
| Server to controller | [Hebbian RUA](evidence.md#hebbian-rua) compiles typed jobs | Device configuration, controller status and the observation that ends the job |

Moving geometry from generated code into a tool can save computation. Adding a depth image at the same time makes the intervention ambiguous. [uni-robot-agent](evidence.md#uni-robot-agent) is useful here because the observation and tool profiles can be specified separately.

## 3. What is the evidence of success?

For the drawer example, retain the **capture timestamp**, the command identifier, the execution interval and a new observation after release. A stale frame leaves the outcome unknown. A call that returns an error may already have changed the world. Before retrying, the agent needs an observation that resolves that ambiguity.

Three checks answer different questions. A [simulation receipt](evidence.md#rosclaw) can establish which run produced the evidence. A [semantic verifier](evidence.md#phyagentos) can judge a visible goal. An independent simulator predicate can score the final state without showing it to the acting model. Disagreement between the last two is a measurable verification error. Count false positives as well as missed successes.

## 4. What survives a reset?

| State that survives | Test | Failure the test can reveal |
|---|---|---|
| Interpreter variables | Start a new session with the same scene | A cached handle location was doing the work |
| Task program | Execute with the model disconnected on new layouts | A procedure memorized one start pose |
| Shared skill | Load only its declared dependencies into a fresh agent on a new task | A hidden file or prompt was necessary |
| Model weights | Replace only the checkpoint and replay the paired evaluation | A tool change caused the apparent training gain |

[RAX](evidence.md#rax) turns exploration into programs. [Kinex](evidence.md#kinex) distinguishes a standalone program from a library still invoked by a model. [RACaP](evidence.md#racap) compares parent and candidate policies before promoting changes. Each offers a different way to test whether the drawer lesson travels beyond one trace.

## 5. How strong is a self-improvement claim?

A useful claim states **what changed, who changed it, who judged it and what ran next**. [Fast-RUA](evidence.md#fast-rua) supplies a supervised and reinforcement learning path for an S2 model. [RoboRSI](https://huggingface.co/blog/sensenova/roborsi) reports alternating harness revisions and model training. To substantiate autonomous joint improvement, retain an edit, independent verdict, training run, new checkpoint and the next episode using that checkpoint, together with a log of human intervention.

A four-cell [comparison](protocol.md) can measure whether the two revisions work particularly well together. It cannot by itself show that an agent originated either revision. That requires provenance.

## Selected milestones

Dates refer to the first paper submission or the dated technical report. They do not specify the first implementation or imply direct code ancestry.

| Date | Work | Research question |
|---|---|---|
| 2022-09 | [Code as Policies](https://arxiv.org/abs/2209.07753) | Can generated programs implement feedback policies? |
| 2024-02 | [CodeAct](https://arxiv.org/abs/2402.01030) | Can executable code unify agent actions? |
| 2026-07 | [Harness VLA](https://arxiv.org/abs/2607.08448) · [PhyAgentOS](https://arxiv.org/abs/2607.16636) | How should planners steer actions and retain experience? |
| 2026-10 | [OpenRUA](https://arxiv.org/abs/2610.02459) · [RAX](https://arxiv.org/abs/2610.22496) | Can existing coding agents operate robots and turn practice into programs? |
| 2026-11 | [Unified harness](https://arxiv.org/abs/2611.01560) · [RoboRSI](https://huggingface.co/blog/sensenova/roborsi) | How much capability lies in interfaces and how much in weights? |
| 2026-12 | [Fast-RUA](https://arxiv.org/abs/2612.06021) · [Kinex](https://arxiv.org/abs/2612.12448) · [Lento](https://arxiv.org/abs/2612.18627) | Can specialization, reusable skills or a smaller interface reduce decision cost? |
