# System Architecture

Here's how the control system hangs together at a high level:

```mermaid
flowchart LR
  A["Camera / sensor input"] --> B["OpenCV processing"]
  B --> C["Target color / position estimate"]
  C --> D["Autonomous rescue decision"]
  D --> E["Main control loop"]
  H["Gamepad / manual input"] --> E
  E --> I["Mode state: autonomous first, then manual-assisted if needed"]
  I --> J["GPIO / PWM / I2C / serial interface"]
  J --> F["Motors / rollers / fan / release mechanism"]
  J --> K["Gyroscope and actuator feedback"]
  K --> E
  E --> G["Logs and debugging"]
```

## Task-Driven Control Flow

The rescue rules directly shaped how we organized the control architecture. Here's why the state machine looks the way it does:

1. The robot has to start on its own — no remote control allowed at the beginning.
2. The first valid target must be an ordinary target, moved into your own safety zone autonomously.
3. After that's done, the operator can jump in with remote or manual assistance, but the whole run is then scored as autonomous plus remote.
4. Fast recovery matters because the match is short, two robots share the field, and contact can force a reset back to the starting zone. That 10-second collision rule is no joke.

```mermaid
stateDiagram-v2
  [*] --> HardwareInit
  HardwareInit --> SideSelect
  SideSelect --> AutonomousSearch
  AutonomousSearch --> ApproachTarget
  ApproachTarget --> IntakeTarget
  IntakeTarget --> TransferToSafetyZone
  TransferToSafetyZone --> FirstOrdinaryCompleted
  FirstOrdinaryCompleted --> ContinueAutonomous
  FirstOrdinaryCompleted --> ManualAssisted
  ContinueAutonomous --> IntakeTarget
  ManualAssisted --> IntakeTarget
  ContinueAutonomous --> ReleaseTarget
  ManualAssisted --> ReleaseTarget
  ReleaseTarget --> AutonomousSearch
```

## Notes

- Camera and OpenCV processing provide the main perception input. This vision/perception code was mainly written by 苏玉轩.
- The downstream non-vision software — decision/control flow, GPIO, I2C, serial, actuator interfaces, manual/automatic modes, integration debugging — was mainly written by 田秉卓.
- Mechanical structure fabrication and mechanism bring-up were mainly handled by 王朔 and 张家毓.
- This is a hardware-bound script; it needs to run on the actual robot platform. The repo keeps the original integrated control script rather than adding desktop-only demo modules.
- The intake, fan, roller, and release code exists because the task rewards moving small rescue targets into a safety zone without robotic-arm grasping. The red/blue side switch and color thresholds are there because of the random side draw and different target ownership across matches.

---

# 中文版本

## 系统架构

先看一下控制系统整体是怎么串起来的：

```mermaid
flowchart LR
  A["Camera / sensor input"] --> B["OpenCV processing"]
  B --> C["Target color / position estimate"]
  C --> D["Autonomous rescue decision"]
  D --> E["Main control loop"]
  H["Gamepad / manual input"] --> E
  E --> I["Mode state: autonomous first, then manual-assisted if needed"]
  I --> J["GPIO / PWM / I2C / serial interface"]
  J --> F["Motors / rollers / fan / release mechanism"]
  J --> K["Gyroscope and actuator feedback"]
  K --> E
  E --> G["Logs and debugging"]
```

## 赛题驱动的控制流程

救援赛题的规则直接决定了我们的控制架构为什么长这样。状态机的设计逻辑是这样的：

1. 机器人必须自主启动——开局不允许遥控。
2. 第一个有效目标必须是普通目标，由机器人自主送入本方安全区。
3. 满足这个条件后，操作员可以接管遥控或手动辅助，但本轮运行会被按"自主+遥控"模式计分。
4. 快速恢复很重要——比赛时间短、两台机器人共享场地、碰撞可能触发重置回起始区。10 秒碰撞规则真不是闹着玩的。

```mermaid
stateDiagram-v2
  [*] --> HardwareInit
  HardwareInit --> SideSelect
  SideSelect --> AutonomousSearch
  AutonomousSearch --> ApproachTarget
  ApproachTarget --> IntakeTarget
  IntakeTarget --> TransferToSafetyZone
  TransferToSafetyZone --> FirstOrdinaryCompleted
  FirstOrdinaryCompleted --> ContinueAutonomous
  FirstOrdinaryCompleted --> ManualAssisted
  ContinueAutonomous --> IntakeTarget
  ManualAssisted --> IntakeTarget
  ContinueAutonomous --> ReleaseTarget
  ManualAssisted --> ReleaseTarget
  ReleaseTarget --> AutonomousSearch
```

## 补充说明

- 摄像头和 OpenCV 处理提供主要的感知输入。视觉感知代码主要由苏玉轩编写。
- 下游的非视觉软件——决策/控制流程、GPIO、I2C、串口、执行机构接口、手动/自动模式、联调——主要由田秉卓编写。
- 机械结构制作和机构调试主要由王朔和张家毓负责。
- 这是绑定硬件的脚本，得在实际的机器人平台上跑。仓库保留了原始的集成控制脚本，没有加桌面专用的演示模块。
- 吸球、风扇、滚轮和释放机构的代码是因为赛题要求用非机械臂抓取的方式把救援小球送进安全区。红蓝边切换和颜色阈值的存在，是因为比赛现场要随机抽签，不同队伍的目标颜色也不同。
