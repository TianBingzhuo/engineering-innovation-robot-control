# Engineering Innovation Robot Control

This repo is where I've gathered the software and mechanical artifacts from an intelligent rescue robot project. We built it for the "Intelligence+" track of the Hebei Provincial College Student Engineering Practice and Innovation Ability Competition — a.k.a. the 工创赛.

This public version includes Raspberry Pi control scripts, OpenCV recognition logic, GPIO/I2C/serial hardware interfaces, actuator control code, and a small set of mechanical CAD files. These are the parts of the control chain that can be shared publicly.

## Project At A Glance

| Item | Summary |
|---|---|
| Competition | 2025 China College Student Engineering Practice and Innovation Ability Competition, "Intelligence+" intelligent rescue event. |
| System type | Raspberry Pi based rescue robot control system with camera perception, actuator control, and manual/autonomous mode handling. |
| Repository focus | Public-safe code and mechanism artifacts that explain the control chain. |
| My role | Non-vision software: main control flow, GPIO/I2C/serial interfaces, actuator logic, manual/automatic modes, integration debugging, and repository maintenance. |
| Not included | Private competition packages, teammate-private files, unreviewed media, build/runtime artifacts, and third-party binary tools. |

## Competition Task Context

The robot was built for the intelligent rescue event. Two teams each bring one robot onto the same field. Your robot has to start autonomously, complete at least one ordinary rescue target into your own safety zone, and then keep going — collecting ordinary, core, and dangerous targets while dealing with scoring rules and collision constraints.

The core of this competition is not just "follow a line" or "drive a remote-control car." It combines same-field head-to-head play, autonomous first-move requirements, and target relocation. The robot needs to identify targets by color and position, move ordinary, core, and dangerous targets into its own safety zone, and avoid violations like entering the opponent's zone, prolonged collisions, or deliberate blocking.

See [docs/competition-task.md](docs/competition-task.md) for field layout, target types, match flow, scoring logic, and how those requirements shaped our code and mechanism design.

## Visual Materials

No project photos or screenshots in this public repo yet — we're intentionally not putting up placeholder images. Real mechanism or field photos can go in later, once we've reviewed things with teammates and checked what's okay to share from the competition side.

## System Overview

```text
camera input
  -> OpenCV / image processing
  -> target decision / robot control logic
  -> GPIO / I2C / serial / actuator commands
  -> motors, servos, fan, release gate
  -> logs and debugging
```

## Repository Layout

| Path | Description |
|---|---|
| `src/robot_control.py` | Original integrated Raspberry Pi robot control script from the competition project. |
| `docs/contribution-scope.md` | Team contribution split, public repository scope, and attribution notes. |
| `docs/competition-task.md` | Competition task, field, scoring, and engineering constraints. |
| `docs/system-architecture.md` | Control architecture notes. |
| `hardware/cad/` | SolidWorks part files for mechanism components. |

A heads-up: `src/robot_control.py` targets Raspberry Pi hardware. It won't run on a normal desktop machine — you'd need GPIO, camera, serial, and actuator devices actually hooked up. We kept the original integrated code as-is instead of splitting it into simplified demo modules.

## Suggested Reading Order

1. [docs/competition-task.md](docs/competition-task.md) — start here to understand the task and scoring rules.
2. [docs/system-architecture.md](docs/system-architecture.md) — then look at the control and data flow.
3. [docs/contribution-scope.md](docs/contribution-scope.md) — who did what, and what's in (or out of) the public repo.
4. [src/robot_control.py](src/robot_control.py) — the original integrated robot script itself.

## Team And Copyright

This was a team effort, the way all competition projects are. The award and the engineering results belong to all of us who worked on it together.

Known contribution split:

| Member | Main contribution |
|---|---|
| 王朔 | Mechanical structure fabrication and mechanism bring-up. |
| 张家毓 | Mechanical structure fabrication and mechanism bring-up. |
| 苏玉轩 | Vision/perception code, including camera and OpenCV recognition logic. |
| 田秉卓 | All non-vision software work: Raspberry Pi main control flow, GPIO/I2C/serial interfaces, actuator logic, manual/automatic control modes, integration debugging, and public repository maintenance. |

Original authorship note: during the competition period, part of the non-vision software was drafted or debugged with assistance from the then-available ChatGPT. Codex was not available at that time and was not part of the original competition development. The responsibility split above refers to the team's original engineering work and later public-safe repository cleanup.

Unless otherwise stated, code and documents authored for this repository are released under the Apache License 2.0. Third-party libraries, hardware SDKs, and vendor materials retain their original licenses.

---

# 中文版本

## 工程创新智能救援机器人控制系统

这个仓库整理的是我们参加工创赛"智能+"赛道智能救援赛项时做的机器人项目资料。里面有树莓派控制脚本、OpenCV 识别逻辑、GPIO/I2C/串口硬件接口、执行机构控制代码，还有一些机械结构的 CAD 文件——基本上就是控制系统这条链路上能公开分享的东西。

## 项目概览

| 项目 | 说明 |
|---|---|
| 竞赛 | 2025 年中国大学生工程实践与创新能力大赛，"智能+"赛道智能救援赛项。 |
| 系统类型 | 基于树莓派的救援机器人控制系统，包含摄像头感知、执行机构控制、手动/自主模式切换。 |
| 仓库范围 | 可公开分享的代码和机构资料，主要展示控制链路。 |
| 我的分工 | 非视觉代码：主控流程、GPIO/I2C/串口接口、执行机构逻辑、手动/自动模式、联调、以及这个公开仓库的维护。 |
| 不包含 | 比赛内部提交材料、队友私人文件、未审核的媒体资料、构建产物、第三方二进制工具。 |

## 赛题背景

我们做的是智能救援赛项。两队各带一台机器人上场，同场竞技。机器人得先自主启动，把至少一个普通救援目标送进自己的安全区，然后继续收集普通、核心和危险目标——同时要遵守计分规则和碰撞约束。

说实话，这个赛项的核心不是简单巡线或遥控小车，而是"同场对抗 + 自主先手 + 救援目标转移"。机器人需要识别目标颜色和位置，把普通、核心、危险救援目标搬进本方安全区，还得避免进入对方安全区、长时间碰撞和恶意阻挡这些违规操作。

想了解场地布局、目标类型、比赛流程和计分规则的话，可以看 [docs/competition-task.md](docs/competition-task.md)，里面也写了这些需求是怎么影响我们的代码和机构设计的。

## 图片资料

这个公开仓库暂时没有放项目照片或截图——我们故意没放占位图。等和队友一起审核完、确认哪些比赛资料可以公开之后，再补上实际的机构照片和现场照片。

## 系统概览

```text
摄像头输入
  -> OpenCV / 图像处理
  -> 目标判断 / 机器人控制逻辑
  -> GPIO / I2C / 串口 / 执行机构指令
  -> 电机、舵机、风扇、释放闸门
  -> 日志和调试
```

## 仓库结构

| 路径 | 说明 |
|---|---|
| `src/robot_control.py` | 比赛项目原始的树莓派集成控制脚本。 |
| `docs/contribution-scope.md` | 团队分工、公开仓库范围、署名说明。 |
| `docs/competition-task.md` | 赛题、场地、计分和工程约束。 |
| `docs/system-architecture.md` | 控制架构说明。 |
| `hardware/cad/` | 机构零件的 SolidWorks 文件。 |

提前说一下：`src/robot_control.py` 是给树莓派写的，在普通电脑上跑不起来——你得真的接上 GPIO、摄像头、串口和执行机构才行。我们保留了原始的集成代码，没有把它拆成简化版的演示模块。

## 建议阅读顺序

1. [docs/competition-task.md](docs/competition-task.md) — 先了解赛题和计分规则。
2. [docs/system-architecture.md](docs/system-architecture.md) — 然后看控制流程和数据流。
3. [docs/contribution-scope.md](docs/contribution-scope.md) — 谁做了什么，公开仓库的边界在哪。
4. [src/robot_control.py](src/robot_control.py) — 原始的集成机器人控制脚本。

## 团队与版权

这是团队竞赛成果——比赛项目都是这样的。获奖和工程成果属于所有参与的同学。

已知分工如下：

| 成员 | 主要贡献 |
|---|---|
| 王朔 | 机械结构制作与机构调试。 |
| 张家毓 | 机械结构制作与机构调试。 |
| 苏玉轩 | 视觉代码编写，包括摄像头输入与 OpenCV 识别逻辑。 |
| 田秉卓 | 除视觉代码之外的其他代码编写：Raspberry Pi 主控流程、GPIO/I2C/串口接口、执行机构逻辑、手动/自动控制模式、系统联调，以及本公开仓库维护。 |

原始代码说明：竞赛开发阶段，部分非视觉代码曾使用当时可用的 ChatGPT 辅助起草或排错；彼时 Codex 尚不存在，也未参与原竞赛开发。上表分工描述的是团队在原始工程中的实际责任，以及后续公开仓库整理维护工作。

除非另有说明，本仓库的代码和文档采用 Apache License 2.0 许可协议发布。第三方库、硬件 SDK 和供应商材料保留其原始许可协议。
