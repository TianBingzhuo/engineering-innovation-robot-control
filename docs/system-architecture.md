# System Architecture

> **Do not run or import the script with actuators connected.** The [two default test flags](../src/robot_control.py#L34-L36) let the program [skip the button wait](../src/robot_control.py#L1374-L1376). The [test branch](../src/robot_control.py#L1803-L1822) can command both motors, wait 1.5 seconds and request a stop.

The diagrams below describe the competition task and the interfaces used by the main control path. They leave out the motor test.

```mermaid
flowchart LR
  A["Camera"] --> B["OpenCV"]
  B --> C["Target color and position"]
  C --> E["Main control loop"]
  H["Gamepad via pygame"] --> E
  K["Gyroscope via I²C"] --> E
  E --> I["Autonomous or assisted control"]
  I --> J["GPIO / PWM"]
  J --> F["Motors / rollers / fans / release mechanism"]
  E --> G["Logs and debugging"]
```

See the [gamepad event loop](../src/robot_control.py#L1722-L1732), [gyroscope reader](../src/robot_control.py#L624-L670) and [PWM setup](../src/robot_control.py#L279-L324).

## Task-Driven Control Flow

These rules explain the transition from autonomous to assisted control.

1. The robot has to start on its own — no remote control allowed at the beginning.
2. The first valid target must be an ordinary target, moved into your own safety zone autonomously.
3. After that's done, the operator can jump in with remote or manual assistance, but the whole run is then scored as autonomous plus remote.
4. Fast recovery matters because the match is short, two robots share the field, and contact can force a reset back to the starting zone under the 10-second collision rule.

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
- 田秉卓 wrote the non-vision control logic, integrated the sensor, gamepad and actuator interfaces, and helped bring up the robot.
- Mechanical structure fabrication and mechanism bring-up were mainly handled by 王朔 and 张家毓.
- The stored script depends on the original hardware. Review the [startup notes](../README.md) before inspecting it.
- The intake, fan, roller, and release code exists because the task rewards moving small rescue targets into a safety zone without robotic-arm grasping. The red/blue side switch and color thresholds are there because of the random side draw and different target ownership across matches.

---

# 中文版本

## 系统架构

> **接有执行机构时，切勿运行或导入脚本。** [两个调试开关](../src/robot_control.py#L34-L36)默认开启，程序可能[跳过按键等待](../src/robot_control.py#L1374-L1376)。[调试分支](../src/robot_control.py#L1803-L1822)会发出电机驱动指令，等待 1.5 秒后请求停止。

下图只展示比赛任务与主控制流程涉及的接口。默认电机测试分支另见上方说明。

```mermaid
flowchart LR
  A["摄像头"] --> B["OpenCV"]
  B --> C["目标颜色和位置"]
  C --> E["主控制循环"]
  H["pygame 手柄输入"] --> E
  K["I²C 陀螺仪"] --> E
  E --> I["自主或人工辅助控制"]
  I --> J["GPIO / PWM"]
  J --> F["电机 / 滚轮 / 风扇 / 释放机构"]
  E --> G["日志和调试"]
```

可以直接查看[手柄事件循环](../src/robot_control.py#L1722-L1732)、[陀螺仪读取](../src/robot_control.py#L624-L670)与 [PWM 配置](../src/robot_control.py#L279-L324)。

## 赛题驱动的控制流程

下列赛题规则决定了自主与人工辅助控制之间的切换条件。

1. 机器人必须自主启动——开局不允许遥控。
2. 第一个有效目标必须是普通目标，由机器人自主送入本方安全区。
3. 满足这个条件后，操作员可以接管遥控或手动辅助，但本轮运行会被按"自主+遥控"模式计分。
4. 快速恢复很重要：比赛时间短、两台机器人共享场地，碰撞达到 10 秒可能触发重置回起始区。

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
- 田秉卓编写非视觉控制程序，接入传感器、手柄和执行机构，参与整车联调。
- 机械结构制作和机构调试主要由王朔和张家毓负责。
- 存档程序依赖原车硬件，建议先读[启动说明](../README.md)。
- 吸球、风扇、滚轮和释放机构的代码是因为赛题要求用非机械臂抓取的方式把救援小球送进安全区。红蓝边切换和颜色阈值的存在，是因为比赛现场要随机抽签，不同队伍的目标颜色也不同。
