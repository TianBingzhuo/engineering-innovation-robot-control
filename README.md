# Engineering Innovation Robot Control

Control software and mechanism files from an intelligent rescue robot built for the 2025 China College Student Engineering Practice and Innovation Ability Competition, "Intelligence+" track. The team received Second Prize in the Intelligent Rescue event at the 10th Hebei Provincial competition.

The robot used a Raspberry Pi 5 as the main controller. Its software joined camera recognition, an I2C gyroscope, motor and servo control, fan and roller mechanisms, gamepad input, and autonomous/manual mode transitions in one hardware-bound control program.

## Competition Task

Two robots operate on the same field. Each robot must start autonomously, move an ordinary rescue target into its own safety zone, and then continue collecting ordinary, core, and dangerous targets. The task rewards autonomous transfer heavily and places practical limits on vehicle size, weight, collection mechanisms, collisions, and mode switching.

Those rules shaped the software:

- autonomous startup and the first ordinary-target transfer are explicit control stages;
- red/blue side selection changes target-color thresholds and field behavior;
- manual assistance is available only after the required autonomous phase;
- intake, roller, fan, storage-board, and release actions are coordinated through GPIO/PWM;
- short match time and same-field collisions make recovery and direct operator feedback important.

See [docs/competition-task.md](docs/competition-task.md) for the field, targets, scoring logic, and engineering constraints.

## Control Chain

```mermaid
flowchart LR
  Camera["Camera input"] --> Vision["OpenCV perception"]
  Vision --> Decision["Target and mission decision"]
  Gyro["I2C gyroscope"] --> Control["Main control flow"]
  Gamepad["Gamepad / serial input"] --> Control
  Decision --> Control
  Control --> Interface["GPIO / PWM / I2C / serial"]
  Interface --> Drive["Drive motors"]
  Interface --> Intake["Rollers / fans / storage board"]
  Interface --> Servo["Camera and release servos"]
```

The original program is intentionally kept as one integrated script because that is how the competition vehicle was brought up and debugged. It is useful for reading the real control chain, but it is not a desktop simulator or a hardware-independent framework.

## Repository Map

| Path | Contents |
|---|---|
| `src/robot_control.py` | Raspberry Pi control program: startup checks, hardware configuration, motor/servo/fan/roller control, gyroscope input, gamepad handling, color-side selection, camera hooks, and task-state logic. |
| `hardware/cad/` | SolidWorks parts used in the collection and release mechanism. |
| `docs/system-architecture.md` | Data flow and task-driven state transitions. |
| `docs/competition-task.md` | Rule context and its effect on the design. |
| `docs/contribution-scope.md` | Team roles, authorship, and reuse notes. |

## Hardware Notes

`src/robot_control.py` imports Raspberry Pi and camera libraries at startup and directly configures physical pins. Before running it on hardware, review at least:

- GPIO assignments and actuator directions;
- servo limits and zero positions;
- red/blue color thresholds;
- bypass and test-mode flags;
- I2C device address and serial/gamepad device path;
- emergency stop and safe mechanism position.

The program depends on the matching robot wiring and mechanism. Running it unchanged on another platform is not expected to work safely.

## Team

This was a team competition project. The award and the complete robot belong to the work of all four members.

| Member | Main contribution |
|---|---|
| 王朔 | Mechanical structure fabrication and mechanism bring-up. |
| 张家毓 | Mechanical structure fabrication and mechanism bring-up. |
| 苏玉轩 | Vision and perception code, including camera and OpenCV recognition logic. |
| 田秉卓 | All non-vision software: Raspberry Pi main control flow, GPIO/I2C/serial interfaces, actuator logic, manual/automatic modes, and system integration. Maintains this repository. |

## License And Reuse

The repository contains mixed-authorship competition material. Apache-2.0 applies only where the relevant author has granted that license. Team-authored CAD and the mixed-authorship integrated control script are not automatically relicensed by the repository-level `LICENSE` file. Read [LICENSE_SCOPE.md](LICENSE_SCOPE.md) and [NOTICE](NOTICE) before reuse.

---

# 中文说明

本仓库整理的是 2025 年中国大学生工程实践与创新能力大赛“智能+”赛道智能救援项目中的控制软件和机械文件。团队在第十届河北省大学生工程实践与创新能力大赛智能救援赛项中获二等奖。

机器人以 Raspberry Pi 5 为主控，在一份实车集成程序中连接摄像头识别、I2C 陀螺仪、电机与舵机、风扇与滚轮机构、手柄输入，以及自主/手动模式切换。

## 赛题任务

两台机器人在同一场地运行。机器人需要自主启动，先把一个普通救援目标送入本方安全区，再继续收集普通、核心和危险目标。自主转移得分更高，同时还要满足尺寸、重量、收集机构、碰撞和模式切换等规则约束。

这些规则直接决定了软件结构：

- 自主启动和首个普通目标转移是明确的控制阶段；
- 红蓝方切换会改变颜色阈值和场地行为；
- 满足自主阶段要求后才能进入人工辅助流程；
- 进球、滚轮、风扇、舱内挡板和释放机构通过 GPIO/PWM 协同；
- 比赛时间短、同场有碰撞，程序必须保留快速恢复和直接操作反馈。

完整赛题背景见 [docs/competition-task.md](docs/competition-task.md)。

## 控制链路

```mermaid
flowchart LR
  Camera["摄像头输入"] --> Vision["OpenCV 感知"]
  Vision --> Decision["目标与任务决策"]
  Gyro["I2C 陀螺仪"] --> Control["主控制流程"]
  Gamepad["手柄 / 串口输入"] --> Control
  Decision --> Control
  Control --> Interface["GPIO / PWM / I2C / 串口"]
  Interface --> Drive["驱动电机"]
  Interface --> Intake["滚轮 / 风扇 / 舱内挡板"]
  Interface --> Servo["摄像头与释放舵机"]
```

仓库保留原始单文件集成程序，因为实车就是按这种方式完成联调的。它适合用来理解真实控制链，但不是桌面仿真器，也不是与硬件无关的机器人框架。

## 仓库结构

| 路径 | 内容 |
|---|---|
| `src/robot_control.py` | 树莓派控制程序：启动检查、硬件配置、电机/舵机/风扇/滚轮控制、陀螺仪、手柄、红蓝方切换、摄像头接口和任务状态逻辑。 |
| `hardware/cad/` | 收集与释放机构使用的 SolidWorks 零件。 |
| `docs/system-architecture.md` | 数据流与赛题驱动的状态转换。 |
| `docs/competition-task.md` | 赛题规则与工程设计的对应关系。 |
| `docs/contribution-scope.md` | 团队分工、署名与复用说明。 |

## 上机前检查

`src/robot_control.py` 启动时会直接导入 Raspberry Pi/摄像头库并配置物理引脚。换到其他硬件之前，至少需要复核：

- GPIO 分配与执行机构方向；
- 舵机限位和零位；
- 红蓝方颜色阈值；
- 旁通、测试和自动运行开关；
- I2C 地址与串口/手柄设备路径；
- 急停逻辑和机构安全位置。

这份程序依赖原车接线和机械机构，不应在其他平台上原样直接运行。

## 团队分工

这是团队竞赛项目，奖项和整机成果属于四位成员共同完成的工作。

| 成员 | 主要贡献 |
|---|---|
| 王朔 | 机械结构制作与机构调试。 |
| 张家毓 | 机械结构制作与机构调试。 |
| 苏玉轩 | 视觉与感知代码，包括摄像头和 OpenCV 识别逻辑。 |
| 田秉卓 | 除视觉代码外的全部软件：Raspberry Pi 主控流程、GPIO/I2C/串口接口、执行机构逻辑、手动/自动模式与系统联调；维护本仓库。 |

## 许可与复用

本仓库包含多人署名的竞赛材料。Apache-2.0 只适用于相关作者确实授权的内容；队友创作的 CAD 和多人共同组成的集成控制脚本不会因为根目录存在 `LICENSE` 就自动改变权利归属。复用前请阅读 [LICENSE_SCOPE.md](LICENSE_SCOPE.md) 和 [NOTICE](NOTICE)。
