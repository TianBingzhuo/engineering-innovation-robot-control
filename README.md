# Raspberry Pi 5 Rescue Robot

> **Motor startup warning · 电机启动警告**
>
> This archived script defaults to a motor test. It can move the robot without a button press. **Do not run or import it with actuators connected.**
>
> 这份存档默认进入电机测试，可能跳过按键等待，直接让车移动。**接有执行机构时，切勿运行或导入该脚本。**

> **许可证变更 · MITNC-1.0**　从本版起，维护者在指定文档中撰写的说明文字由 Apache-2.0 调整为 MITNC-1.0。本次变更不含整份混合控制脚本、CAD、队友贡献、竞赛规则及厂商资料。 [许可全文](LICENSES/LicenseRef-MITNC-1.0.txt) · [范围清单](LICENSE_SCOPE.md)
>
> **Licence change · MITNC-1.0**  This release changes the licence from Apache-2.0 to MITNC-1.0 for the maintainer’s own explanatory text in the listed documents. This change excludes the entire mixed-author control script, CAD, teammates’ work, competition rules and vendor resources. [Licence](LICENSES/LicenseRef-MITNC-1.0.txt) · [Scope](LICENSE_SCOPE.md)

Once the camera spots a ball, how does the robot collect, carry and release it? I wrote the non-vision control software on a Raspberry Pi 5 and integrated it with my teammates’ vision module and mechanical systems.

Our four-person team won **Second Prize in Intelligent Rescue** at the 10th Hebei Provincial College Student Engineering Practice and Innovation Ability Competition. The [provincial event held on December 6–8, 2024](https://etc.hebut.edu.cn/djgh/zbjs/3498136384204be7a84bb82f3c162db6.htm) also served as a qualifier for the 2025 national competition.

[Control flow and pseudocode](docs/system-architecture.md) · [Team roles](docs/contribution-scope.md) · [中文说明](#中文说明)

## Competition Task

Two robots operate on the same field. Each robot must start autonomously, move an ordinary rescue target into its own safety zone, and then continue collecting ordinary, core, and dangerous targets. The task rewards autonomous transfer heavily and places practical limits on vehicle size, weight, collection mechanisms, collisions, and mode switching.

The rules shaped five parts of the match logic.

- The rules call for an autonomous start and transfer of the first ordinary target.
- The script has red and blue detection paths. Autonomous setup overwrites the earlier selection with blue.
- The rules permit manual assistance after the required autonomous transfer.
- GPIO and PWM coordinate the intake, rollers, fans, storage board and release mechanism.
- Contact with another robot can interrupt a short match, so the operator needs immediate feedback.

See [docs/competition-task.md](docs/competition-task.md) for the field, targets, scoring logic, and engineering constraints.

## Control Chain

```mermaid
flowchart LR
  Camera["Camera input"] --> Vision["OpenCV perception"]
  Vision --> Decision["Target and mission decision"]
  Gyro["I2C gyroscope"] --> Control["Main control flow"]
  Gamepad["Gamepad via pygame"] --> Control
  Decision --> Control
  Control --> Interface["GPIO / PWM"]
  Interface --> Drive["Drive motors"]
  Interface --> Intake["Rollers / fans / storage board"]
  Interface --> Servo["Camera and release servos"]
```

This diagram shows the match logic. The default debug path skips it. See the [startup notes](docs/system-architecture.md) before inspecting the archived script.

## Repository Map

| Path | Contents |
|---|---|
| `src/robot_control.py` | Raspberry Pi control program: startup checks, hardware configuration, motor/servo/fan/roller control, gyroscope input, gamepad handling, color-side selection, camera hooks, and task-state logic. |
| `hardware/cad/` | SolidWorks parts used in the collection and release mechanism. |
| `docs/system-architecture.md` | Data flow and task-driven state transitions. |
| `docs/competition-task.md` | Rule context and its effect on the design. |
| `docs/contribution-scope.md` | Team roles, authorship, and reuse notes. |

## Hardware notes

The script configures physical pins at module scope. [Both test flags](src/robot_control.py#L34-L36) are enabled, so the program can [skip the button wait](src/robot_control.py#L1374-L1376) and reach a [motor test](src/robot_control.py#L1803-L1822) that commands the drive, waits 1.5 seconds and requests a stop. This describes the code path. It cannot guarantee a physical stop.

The autonomous branch expects a [camera calibration file](src/robot_control.py#L1452-L1455) missing from the archive. In assisted mode the [watchdog](src/robot_control.py#L1652-L1670) and [repeated START presses](src/robot_control.py#L1777-L1779) can request a **system reboot**.

Review the original wiring, GPIO assignments, actuator directions, servo limits, I²C address, gamepad mapping, color thresholds and emergency stop provisions separately. The script depends on the original hardware.

## Team

This was a team competition project. The award and the complete robot belong to the work of all four members.

| Member | Main contribution |
|---|---|
| 王朔 | Mechanical structure fabrication and mechanism bring-up. |
| 张家毓 | Mechanical structure fabrication and mechanism bring-up. |
| 苏玉轩 | Vision and perception code, including camera and OpenCV recognition logic. |
| 田秉卓 | Non-vision control software, including GPIO/PWM, I²C sensing, pygame input and mode switching. Integrated the team's modules and maintains this repository. |

## Maintenance and contributions

This competition project is archived. The maintainer has limited time and may use AI tools for documentation updates or code cleanup. Corrections, offline tests and safety improvements are welcome as pull requests and will be reviewed as time permits. Follow the motor warning above and preserve team credits. There is no fixed review or release schedule, and not every pull request can be merged.

## License And Reuse

The repository contains mixed-authorship competition material. Apache-2.0 applies only where the relevant author has granted that license. Team-authored CAD and the mixed-authorship integrated control script are not automatically relicensed by the repository-level `LICENSE` file. Read [LICENSE_SCOPE.md](LICENSE_SCOPE.md) and [NOTICE](NOTICE) before reuse.

---

# 中文说明

> **接有执行机构时，切勿运行或导入脚本。** 当前默认设置可能跳过按键等待，直接进入电机测试。

摄像头找到了球，接下来怎么把它收进去、运走、放下？我在树莓派 5 上编写非视觉控制程序，接入队友的视觉模块，和队友一起完成整车联调。

我们四人团队获**第十届河北省大学生工程实践与创新能力大赛“智能+”赛道智能救援赛项二等奖**。[本届省赛于 2024 年 12 月 6 日至 8 日举行](https://etc.hebut.edu.cn/djgh/zbjs/3498136384204be7a84bb82f3c162db6.htm)，同时承担 2025 年国赛选拔。

## 赛题任务

两台机器人在同一场地运行。机器人需要自主启动，先把一个普通救援目标送入本方安全区，再继续收集普通、核心和危险目标。自主转移得分更高，同时还要满足尺寸、重量、收集机构、碰撞和模式切换等规则约束。

赛题的五个要求影响了程序的设计。

- 赛题要求机器人自主启动并完成首个普通目标的转移。
- 程序有红蓝两套识别分支。自主阶段初始化时会把先前选边覆盖为蓝方。
- 比赛规则允许在完成规定的自主转移后使用人工辅助。
- 程序通过 GPIO 和 PWM 协调进球、滚轮、风扇、舱内挡板和释放机构。
- 比赛时间短，碰撞后需要尽快恢复，操作员也需要及时看到反馈。

[控制流程伪代码](docs/system-architecture.md) · [赛题背景](docs/competition-task.md) · [团队分工](docs/contribution-scope.md)

## 控制链路

```mermaid
flowchart LR
  Camera["摄像头输入"] --> Vision["OpenCV 感知"]
  Vision --> Decision["目标与任务决策"]
  Gyro["I2C 陀螺仪"] --> Control["主控制流程"]
  Gamepad["pygame 手柄输入"] --> Control
  Decision --> Control
  Control --> Interface["GPIO / PWM"]
  Interface --> Drive["驱动电机"]
  Interface --> Intake["滚轮 / 风扇 / 舱内挡板"]
  Interface --> Servo["摄像头与释放舵机"]
```

上图展示比赛逻辑。默认调试分支会跳过这一流程，建议先读[启动说明与控制流程](docs/system-architecture.md)。

## 仓库结构

| 路径 | 内容 |
|---|---|
| `src/robot_control.py` | 树莓派控制程序：启动检查、硬件配置、电机/舵机/风扇/滚轮控制、陀螺仪、手柄、红蓝方切换、摄像头接口和任务状态逻辑。 |
| `hardware/cad/` | 收集与释放机构使用的 SolidWorks 零件。 |
| `docs/system-architecture.md` | 数据流与赛题驱动的状态转换。 |
| `docs/competition-task.md` | 赛题规则与工程设计的对应关系。 |
| `docs/contribution-scope.md` | 团队分工、署名与复用说明。 |

## 硬件与启动行为

脚本会在模块顶层配置物理引脚。[两个调试开关](src/robot_control.py#L34-L36)均已开启。程序可能[跳过按键等待](src/robot_control.py#L1374-L1376)，进入[电机测试](src/robot_control.py#L1803-L1822)，发出驱动指令、等待 1.5 秒，再请求停止。仅凭源码无法保证实车如期停止。

自主分支所需的[相机标定文件](src/robot_control.py#L1452-L1455)未随仓库提供。人工辅助模式下，[看门狗](src/robot_control.py#L1652-L1670)和[连续按下 START](src/robot_control.py#L1777-L1779)都可能请求**重启树莓派系统**。

程序依赖原车硬件。原车接线、GPIO 分配、执行机构方向、舵机限位、I²C 地址、手柄映射、红蓝方阈值和急停措施都需要单独核实。

## 团队分工

这是团队竞赛项目，奖项和整机成果属于四位成员共同完成的工作。

| 成员 | 主要贡献 |
|---|---|
| 王朔 | 机械结构制作与机构调试。 |
| 张家毓 | 机械结构制作与机构调试。 |
| 苏玉轩 | 视觉与感知代码，包括摄像头和 OpenCV 识别逻辑。 |
| 田秉卓 | 非视觉控制程序，包括 GPIO/PWM、I²C 传感器读取、pygame 手柄输入与模式切换。负责整车联调和仓库维护。 |

## 维护与贡献

这是竞赛项目存档。维护者个人时间有限，按需借助 AI 工具修订文档或整理代码。欢迎提交勘误、离线测试和安全改进 PR，维护者会尽量审阅，酌情采纳。请遵守文首的电机启动警告，保留团队署名。回复和发布没有固定时间，也无法保证每个 PR 都会合并。

## 许可与复用

本仓库包含多人署名的竞赛材料。Apache-2.0 只适用于相关作者确实授权的内容；队友创作的 CAD 和多人共同组成的集成控制脚本不会因为根目录存在 `LICENSE` 就自动改变权利归属。复用前请阅读 [LICENSE_SCOPE.md](LICENSE_SCOPE.md) 和 [NOTICE](NOTICE)。
