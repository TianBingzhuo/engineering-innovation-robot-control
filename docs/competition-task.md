# Competition Task Context

Our team competed in Intelligent Rescue at the 10th Hebei provincial event. [Hebei University of Technology’s event report](https://etc.hebut.edu.cn/djgh/zbjs/3498136384204be7a84bb82f3c162db6.htm) dates the event to December 6–8, 2024 and identifies it as a qualifier for the 2025 national competition.

The 2025 “Intelligence+” materials below give context for the design. Competition officials determine which rules apply at each event. These notes describe match requirements. The archived script defaults to a [motor test](../README.md) and may move the robot without a button press.

### Reference materials

- `附件2-1-2025年中国大学生工创大赛智能+赛道命题与运行(发布).pdf`
- `附件2-2-2025年中国大学生工创大赛智能+赛道评分与规则(发布).pdf`
- `附件2：智能+赛道命题规则.pdf`
- `2025年中国大学生工程实践与创新能力大智能+赛道竞赛过程解析.pdf`

## Task Summary

The intelligent rescue task asks each team to design and build one rescue robot. Two teams compete on the same field at the same time. Each robot starts from its own starting zone, grabs rescue targets from the field, and tries to get as many valid targets as possible into its own safety zone.

The scoring task involves more than driving toward a target. The robot must distinguish target types, preserve ownership information, and coordinate autonomous and operator-assisted phases:

- perception: figuring out target colors and roughly where they are;
- motion: moving fast, turning, approaching, backing off, dealing with obstacles;
- collection: gathering targets without using a robotic-arm grasping method;
- transfer and release: carrying or guiding targets into the safety zone;
- robustness: taking hits, surviving collisions, not flipping over, handling repeated field resets;
- mode control: starting autonomously, then optionally switching to remote control once the required autonomous condition is met.

## Field And Targets

| Item | Rule context |
|---|---|
| Field | About `2400 mm x 2400 mm`, surrounded by protective walls. |
| Zones | Each side has a starting zone and a rectangular safety zone. Red/blue sides are decided by draw. |
| Safety-zone fence | The fence cross-section is triangular so targets can be pushed in from outside and are less likely to roll out. |
| Target types | Ordinary targets, core targets, and dangerous targets. Ordinary targets belong to red or blue sides; core and dangerous targets are shared targets. |
| Preliminary targets | 14 balls, about `phi 40 mm` and `3-10 g`: 4 red ordinary, 4 blue ordinary, 4 black core, and 2 yellow dangerous targets. |
| Final targets | Quantity, shape, color, weight, size, and placement are announced on site. Rule limits allow abstract geometry up to about `140 mm` diameter and `800 g`. |

The preliminary field looks roughly like this:

```mermaid
flowchart TB
  R["Red safety zone"] --- C["Central target cluster"]
  C --- B["Blue safety zone"]
  L["Starting zone"] --- C --- Rt["Starting zone"]
```

## Match Flow

1. Teams draw field, side, target color, and match order.
2. Each team can send up to two members to debug the robot on field. The preliminary rule gives a 3-minute debugging window.
3. After debugging, the robot is placed in its starting zone and may no longer be touched.
4. The robot must start autonomously and leave the starting zone within the required start window.
5. The first completed target must be an ordinary target moved autonomously into the team's own safety zone.
6. After that condition is satisfied, the robot may continue collecting ordinary, core, and dangerous targets. Remote control can be used, but using wireless remote control changes the run mode to autonomous plus remote.
7. The robot may transfer any number and type of targets at once.
8. The robot must not enter the opponent's safety zone. If two robots touch for more than 10 seconds, they are separated and returned to their starting zones while match timing continues.
9. The preliminary match run time is 3 minutes. The match ends when time expires or all targets have been moved into safety zones.

## Scoring Logic

The scoring rules are a big reason why we made certain software and mechanical design choices. Here's what mattered:

- Autonomous transfer is heavily rewarded: one target completed in fully autonomous mode is worth four times the corresponding autonomous plus remote score. That's a massive incentive.
- In autonomous plus remote mode, if you switch to remote before autonomously completing one ordinary target, your score is invalid. So you can't just skip the autonomous part.
- In autonomous plus remote mode, ordinary targets are worth 5 points, core targets 10 points, and dangerous targets 15 points.
- Moving an opponent's ordinary target into your own safety zone causes a deduction. Moving your own target into the opponent's safety zone gives the opponent credit, so target ownership must remain explicit throughout the run.
- Targets ejected from the safety zone do not score.
- Entering or pressing onto the opponent's safety zone causes deductions.
- Malicious attack can make the round score zero, especially when the opponent has not touched any rescue target, is overturned or unrecovered, or all targets have already been moved.

At the event level, the preliminary score combines task documentation, creative design, and on-site preliminary performance. The final score combines the on-site innovation practice session and the on-site final run. That's why this repo has both software/control notes and mechanical CAD files — the project was judged as an integrated engineering system, not just source code.

## Engineering Constraints

| Constraint | Design implication |
|---|---|
| Maximum weight about `1.5 kg` | The mechanism and battery layout need to stay compact. |
| Maximum starting footprint about `300 mm x 300 mm`, height about `200 mm` | Collection and release mechanisms must fold or fit inside the starting envelope. |
| No component replacement during a match | Code and mechanism must tolerate repeated runs without mid-match repair. |
| Same-field collision | Chassis, mounts, wiring, and sensors need basic impact protection. |
| No dangerous mechanisms, electronic interference, strong light, laser, smoke, or exposed sharp/high-speed structures | Actuation must stay within competition safety boundaries. |
| No robotic-arm grasping for target collection | The design favors intake, rolling, guiding, storing, and releasing targets rather than arm-based grasping. |

## How This Maps To The Repository

| Repository part | Competition role |
|---|---|
| `src/robot_control.py` | Main Raspberry Pi control script: GPIO, PWM, I2C gyroscope, pygame gamepad input, motor control, intake/release actuators, autonomous/manual mode transition, and integration debugging. |
| Vision/OpenCV code in `src/robot_control.py` | Camera-based target recognition and target-position estimation used by the autonomous stage. The vision/perception contribution was mainly written by 苏玉轩. |
| Intake, fan, roller, and release logic | Supports collecting small rescue balls, holding them, and releasing them toward the safety zone. |
| Red/blue side switch and color thresholds | Supports side draw and target-color differences between red and blue teams. |
| `hardware/cad/` | Mechanical parts related to the collection/release path and robot body. Mechanical fabrication and bring-up were mainly handled by 王朔 and 张家毓. |
| `docs/system-architecture.md` | Higher-level control and data-flow notes. |

In short, the code is a competition robot integration script, not a desktop demo. Its structure reflects the constraints of a three-minute field run: initialize hardware quickly, complete the required autonomous ordinary-target transfer, then keep the robot controllable and mechanically recoverable for the rest of the match.

---

# 中文版本

## 赛题背景

我们参加的是第十届河北省大学生工程实践与创新能力大赛智能救援赛项。[河北工业大学赛事报道](https://etc.hebut.edu.cn/djgh/zbjs/3498136384204be7a84bb82f3c162db6.htm)记载，本届省赛于 2024 年 12 月 6 日至 8 日举办，同时承担 2025 年国赛选拔。

下列 2025 年“智能+”赛道材料用于说明设计背景。具体比赛以组委会发布的规则和现场要求为准。本文描述比赛要求。存档脚本默认进入[电机测试](../README.md)，可能无需按键就让车移动。

### 参考材料

- `附件2-1-2025年中国大学生工创大赛智能+赛道命题与运行(发布).pdf`
- `附件2-2-2025年中国大学生工创大赛智能+赛道评分与规则(发布).pdf`
- `附件2：智能+赛道命题规则.pdf`
- `2025年中国大学生工程实践与创新能力大智能+赛道竞赛过程解析.pdf`

## 赛题概述

智能救援赛项要求每支队伍自主设计并制作一台救援机器人。比赛时两队机器人在同一块场地上同时运行，各自从起始区出发，从场地上收集救援目标，把尽可能多的有效目标转移到本方安全区。

听起来简单？实际上真不只是"把车开过去捡个球"。它涉及的东西挺多的：

- 感知：识别目标颜色、判断大概位置；
- 运动：快速移动、转弯、靠近、后退、处理障碍物；
- 收集：不用机械臂抓取的方式把目标收进来；
- 转移和释放：把目标带进或推进安全区；
- 鲁棒性：扛得住碰撞、有翻车风险、场地会反复重置；
- 模式控制：先自主启动，满足条件之后可以切遥控。

## 场地与目标

| 项目 | 规则要点 |
|---|---|
| 场地 | 约 `2400 mm x 2400 mm`，四周有防护围墙。 |
| 区域 | 每边有一个起始区和一个长方形安全区。红蓝方由抽签决定。 |
| 安全区围栏 | 围栏截面为三角形，这样目标可以从外面推进去，不太容易滚出来。 |
| 目标类型 | 普通目标、核心目标和危险目标。普通目标分属红蓝双方；核心和危险目标是共享目标。 |
| 预赛目标 | 14 个球，约 `phi 40 mm`，`3-10 g`：4 个红色普通、4 个蓝色普通、4 个黑色核心、2 个黄色危险目标。 |
| 决赛目标 | 数量、形状、颜色、重量、尺寸和放置方式现场公布。规则允许的最大范围约 `140 mm` 直径、`800 g`。 |

预赛场地大致可以理解为这样的布局：

```mermaid
flowchart TB
  R["Red safety zone"] --- C["Central target cluster"]
  C --- B["Blue safety zone"]
  L["Starting zone"] --- C --- Rt["Starting zone"]
```

## 比赛流程

1. 抽签决定场地、出场顺序、目标颜色和比赛次序。
2. 每队最多派两名队员上场调试机器人。预赛规则给了 3 分钟的调试时间。
3. 调试结束后，机器人放入起始区，之后不能再碰。
4. 机器人必须自主启动，并在规定时间内离开起始区。
5. 第一个完成的目标必须是普通目标，由机器人自主送入本方安全区。
6. 满足这个条件后，机器人可以继续收集普通、核心和危险目标。可以使用遥控，但一旦使用无线遥控，本轮运行模式就变成了"自主+遥控"。
7. 机器人一次可以转移任意数量、任意类型的目标。
8. 机器人不能进入对方安全区。两个机器人接触超过 10 秒，会被分开并放回各自起始区，比赛计时继续。
9. 预赛运行时间 3 分钟。时间到或所有目标都已进入安全区，比赛结束。

## 计分逻辑

计分规则直接影响了我们的很多软件和机械设计决策。下面这几条尤其关键：

- 纯自主转移得分非常高：完全自主模式下完成一个目标的得分，是"自主+遥控"模式下对应分数的四倍。这个激励太大了，不可能忽略。
- "自主+遥控"模式下，如果在自主完成一个普通目标之前就切了遥控，得分判无效。所以不能跳过自主阶段。
- "自主+遥控"模式下，普通目标 5 分，核心目标 10 分，危险目标 15 分。
- 把对方的普通目标送入本方安全区会扣分。把本方目标送入对方安全区，给对方加分。（调试的时候吃过这个亏——真的得时刻注意目标归属。）
- 从安全区弹出来的目标不计分。
- 进入或压到对方安全区会扣分。
- 恶意攻击可能导致本轮零分，尤其是对方还没碰过任何救援目标、被推翻无法恢复、或者所有目标已经转移完毕的情况。

现场层面，预赛成绩由任务文档、创意设计和现场预赛表现组成。决赛成绩由现场创新实践环节和决赛运行表现组成。这就是为什么仓库里既有软件控制文档也有机械 CAD 文件——项目是作为整体工程系统来评审的，不只看代码。

## 工程约束

| 约束 | 对设计的影响 |
|---|---|
| 最大重量约 `1.5 kg` | 机构和电池布局要紧凑。 |
| 最大起始尺寸约 `300 mm x 300 mm`，高度约 `200 mm` | 收集和释放机构必须能折叠或收进起始包络内。 |
| 比赛中不能更换部件 | 代码和机构要能撑住连续多轮，不能中途修。 |
| 同场碰撞 | 底盘、支架、走线和传感器需要基本的抗冲击保护。 |
| 不允许危险机构、电子干扰、强光、激光、烟雾、裸露尖锐或高速结构 | 执行机构必须在比赛安全范围内。 |
| 收集目标不能用机械臂抓取 | 设计偏向吸入、滚动、引导、存储和释放，而不是用臂抓取。 |

## 代码和赛题的对应关系

| 仓库内容 | 比赛中的作用 |
|---|---|
| `src/robot_control.py` | 树莓派主控脚本：GPIO、PWM、I2C 陀螺仪、pygame 手柄输入、电机控制、吸入/释放执行机构、自主/手动模式切换、联调。 |
| `src/robot_control.py` 中的视觉/OpenCV 代码 | 自主阶段用的摄像头目标识别和位置估计。视觉感知部分主要由苏玉轩编写。 |
| 吸入、风扇、滚轮和释放逻辑 | 负责收集救援小球、保持住、然后朝安全区方向释放。 |
| 红蓝边切换和颜色阈值 | 对应抽签决定场地边和目标颜色的差异。 |
| `hardware/cad/` | 收集/释放路径和机器人本体的机械零件。机械结构制作和调试主要由王朔和张家毓负责。 |
| `docs/system-architecture.md` | 更高层的控制和数据流说明。 |

简单来说，这份代码是竞赛机器人的集成脚本，不是桌面演示。它围绕三分钟比赛的实际约束组织：快速初始化硬件、完成必需的自主普通目标转移，并在剩余时间内保持机器人可控、机构可恢复。
