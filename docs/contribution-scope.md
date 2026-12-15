# Project Ownership And Contributions

The rescue robot was built as a four-person competition project. This file records the contribution split that applies to the files and descriptions in this repository.

| Member | Main contribution |
|---|---|
| 王朔 | Mechanical structure fabrication and mechanism bring-up. |
| 张家毓 | Mechanical structure fabrication and mechanism bring-up. |
| 苏玉轩 | Vision/perception code, including camera input and OpenCV recognition logic. |
| 田秉卓 | Non-vision software: Raspberry Pi main control flow, GPIO/PWM, I²C sensing, pygame input, actuator logic, manual/automatic modes, integration debugging, and repository maintenance. |

## Material Map

- `src/robot_control.py` is an integrated competition-stage script. Its vision sections and non-vision control sections have different authorship, as recorded above.
- `hardware/cad/` contains mechanism parts created as part of the team's mechanical work.
- `docs/` was prepared to explain the system, competition task, and contribution split without replacing the official rules.

The repository is a technical record of the original hardware-bound system. It does not turn a mixed-authorship team project into a solo project, and it does not imply that every file can be reused under one blanket license. See [../LICENSE_SCOPE.md](../LICENSE_SCOPE.md).

---

# 项目署名与贡献

智能救援机器人由四人团队共同完成。本文件记录当前仓库中各部分对应的已知分工。

| 成员 | 主要贡献 |
|---|---|
| 王朔 | 机械结构制作与机构调试。 |
| 张家毓 | 机械结构制作与机构调试。 |
| 苏玉轩 | 视觉与感知代码，包括摄像头输入和 OpenCV 识别逻辑。 |
| 田秉卓 | 除视觉代码外的软件：Raspberry Pi 主控流程、GPIO/PWM、I²C 传感器读取、pygame 手柄输入、执行机构逻辑、手动/自动模式、系统联调与仓库维护。 |

## 材料对应关系

- `src/robot_control.py` 是竞赛阶段的集成脚本，其中视觉部分和非视觉控制部分具有不同作者，分工见上表。
- `hardware/cad/` 来自团队机械结构工作。
- `docs/` 用于解释系统、赛题与分工，不替代官方规则。

公开仓库只是原始硬件系统的技术记录，不会把团队项目变成个人项目，也不意味着所有文件都能套用同一份许可。详见 [../LICENSE_SCOPE.md](../LICENSE_SCOPE.md)。
