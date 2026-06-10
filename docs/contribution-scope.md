# Contribution Scope

This file lays out what's in this public repo, what's not, and who did what. It's not about taking credit away from anyone on the team — it's just trying to be honest about which parts I can meaningfully walk you through and which parts belong to the broader team effort or stayed private.

## Project Scope

This repository covers the public-safe slice of our intelligent rescue robot project:

- Raspberry Pi based integrated control script.
- OpenCV/camera perception hooks, kept inside the original script where they've always lived.
- GPIO, PWM, I2C, serial, motor, fan, roller, and release-actuator control.
- Mechanical CAD files that help explain how the collection/release mechanism actually works.
- Documentation derived from competition rules, explaining why the control system ended up organized the way it is.

Fair warning: the code is hardware-bound. It reflects a competition-stage robot integration process, not a desktop demo or a polished robotics framework. You'll need the actual robot to run it.

## Team Contribution Notes

| Member | Main contribution |
|---|---|
| 王朔 | Mechanical structure fabrication and mechanism bring-up. |
| 张家毓 | Mechanical structure fabrication and mechanism bring-up. |
| 苏玉轩 | Vision/perception code, including camera and OpenCV recognition logic. |
| 田秉卓 | Non-vision software: Raspberry Pi main control flow, GPIO/I2C/serial interfaces, actuator logic, manual/automatic control modes, integration debugging, and public repository maintenance. |

中文分工说明：

| 成员 | 主要贡献 |
|---|---|
| 王朔 | 机械结构制作与机构调试。 |
| 张家毓 | 机械结构制作与机构调试。 |
| 苏玉轩 | 视觉代码编写，包括摄像头输入与 OpenCV 识别逻辑。 |
| 田秉卓 | 除视觉代码之外的其他代码编写：Raspberry Pi 主控流程、GPIO/I2C/串口接口、执行机构逻辑、手动/自动控制模式、系统联调，以及本公开仓库维护。 |

## Public Repository Boundaries

What's in here:

- Source and CAD files that help explain the engineering chain from start to finish.
- Documentation written for people who actually want to read it — useful for resume reviews, project retrospectives, or just understanding how the thing was built.
- Rule-derived task notes that explain control requirements, without trying to replace the official competition documents.

What's deliberately left out:

- Private raw competition packages.
- Unreviewed photos, videos, certificates, or materials that belong to teammates.
- Build artifacts, runtime outputs, local environment files, or third-party binary tools.
- Any suggestion that this repo alone could reproduce the exact competition robot — you'd still need the original hardware platform for that.

## Authorship Note

During the original competition period, part of the non-vision software was drafted or debugged with the then-available ChatGPT. Codex wasn't a thing yet and wasn't part of the development process at all.

The public repo cleanup happened later — mostly to make the project easier to read, attribute, and review when looking back on it.

---

# 中文版本

## 贡献范围

这个文件是想说清楚：公开仓库里有什么、没有什么、谁做了什么。不是要从团队成果里拎出个人贡献，只是诚实地说明——哪些内容我能详细讲解，哪些属于团队整体协作或者没有公开的素材。

## 项目范围

这个仓库覆盖的是智能救援机器人项目中可以公开分享的那部分：

- 基于树莓派的集成控制脚本。
- OpenCV/摄像头感知接口，保留在原始脚本里——它们一直都在那里。
- GPIO、PWM、I2C、串口、电机、风扇、滚轮和释放执行机构的控制代码。
- 机械 CAD 文件，帮助理解收集/释放机构是怎么工作的。
- 从比赛规则出发写的文档，解释控制系统为什么是这样组织的。

说实话：这些代码是绑定硬件的，反映的是竞赛阶段的机器人集成过程，不是桌面演示也不是打磨好的机器人框架。你得有实际的机器人才能跑起来。

## 团队贡献说明

| 成员 | 主要贡献 |
|---|---|
| 王朔 | 机械结构制作与机构调试。 |
| 张家毓 | 机械结构制作与机构调试。 |
| 苏玉轩 | 视觉代码编写，包括摄像头输入与 OpenCV 识别逻辑。 |
| 田秉卓 | 除视觉代码之外的其他代码编写：Raspberry Pi 主控流程、GPIO/I2C/串口接口、执行机构逻辑、手动/自动控制模式、系统联调，以及本公开仓库维护。 |

## 公开仓库边界

包含的内容：

- 对理解整个工程链路有帮助的源码和 CAD 文件。
- 写给真正想看的人读的文档——简历复盘、项目回顾，或者只是想了解这东西怎么搭出来的，都用得上。
- 从规则整理出的赛题说明，解释控制需求，但不是要替代组委会的官方文件。

有意不包含的内容：

- 比赛内部提交的原始材料。
- 未审核的照片、视频、证书，或者属于队友的私人资料。
- 构建产物、运行输出、本地环境文件、第三方二进制工具。
- 任何"只看这个仓库就能完全复现比赛机器人"的暗示——你还需要原始硬件平台才行。

## 代码署名说明

竞赛开发阶段，部分非视觉代码曾使用当时可用的 ChatGPT 辅助起草或排错。那时候 Codex 还不存在，也完全没有参与开发过程。

公开仓库整理是后来做的——主要是让项目回头看的时候更好读、更好追溯、更好审核。
