# Reading the Raspberry Pi control script

[中文说明](#中文说明) · [Competition rules](competition-task.md) · [Team roles](contribution-scope.md)

> **Do not run or import the script with actuators connected.** The [two default test flags](../src/robot_control.py#L34-L36) let the program [skip the button wait](../src/robot_control.py#L1374-L1376). The [test branch](../src/robot_control.py#L1803-L1822) can command both motors, wait 1.5 seconds and request a stop.

The [startup loop](../src/robot_control.py#L1371-L1410) handles side selection and start input when the button wait is active. Holding START for at least one second there can set `auto_completed` before any camera processing. The [match branch](../src/robot_control.py#L1437-L1473) requires `test_part == False`. Its autonomous section needs `calibration/camera_calibration.npz` with `camera_matrix` and `dist_coeffs`, absent from this archive.

## What triggers intake?

The following is a static trace of the match branch assuming its dependencies are available. [Blue detection](../src/robot_control.py#L1218-L1296) filters by color, finds circles and sorts them by estimated distance. The caller names the first result `ball_RED` even when it represents a blue ball.

```text
if auto_completed is false
    start the I²C sensor thread, load calibration, set camera angle to 10°
    overwrite side with blue and start the camera

    for each frame in the approach loop
        read the latest yaw and capture an image
        if the frame is missing, leave this loop
        get the nearest blue candidate and a separate result for other colors
        if a blue candidate exists
            update camera angle from height in frame and distance, clamp to 10°–70°
            if horizontal error exceeds 150 pixels
                request a turn and skip to the next frame
            if camera angle ≥ 62° and estimated distance ≤ 0.1 m
                stop drive, wait 0.1 s, call ball_in, wait 2.5 s, call ball_off
                leave this loop
            otherwise request forward motion
        if q is detected, leave this loop

    while yaw > −90°, refresh yaw and request a turn
    stop drive and set camera angle to 15°
    for each frame in the region loop
        read yaw and capture an image
        if frame is missing, leave this loop
        find the largest blue region
        if no center and (yaw > −85° or yaw < −95°)
            correct heading and skip to the next frame
        if a center exists and −95° < yaw < −85°
            drive forward and adjust camera if vertical error exceeds 20 pixels
        if camera angle > 20° or q is detected, leave this loop
    close camera, stop and join sensor thread, stop drive, set auto_completed

if auto_completed is true
    enter the assisted gamepad loop
```

- **Losing sight of the ball.** In the [approach loop](../src/robot_control.py#L1485-L1557), a frame with no primary candidate issues no explicit stop. The second color result is unpacked but does not steer the robot.
- **Leaving a loop.** A missing frame or a detected `q` exits that loop only. The [turn and region loop](../src/robot_control.py#L1563-L1636) can still lead to assisted mode. The autonomous block neither calls `ball_out()` nor verifies a scored delivery. The [sensor thread](../src/robot_control.py#L618-L647) sleeps 0.2 seconds between reads. The turn loop has no timeout or freshness check if yaw stops updating.

## What the gamepad controls

The [event loop](../src/robot_control.py#L1721-L1802) queues work on an executor. [Intake and release](../src/robot_control.py#L539-L614) can decline a request when the shared lock is busy. [Drive mixing](../src/robot_control.py#L1673-L1717) reads the left stick for both axes despite the local name `right_x_axis`.

```text
for each pygame event in a batch
    queue a check for button or axis activity
    A down → queue intake     Y down → queue release     B down → queue rejection
    A or Y up → queue ball_off
    on the normal path, queue change_speed
        mix LEFT_Y, LEFT_X and both triggers into left and right commands
        clamp each to [−1, 1] and scale by 0.6
wait 0.1 s before polling again
```

The [watchdog](../src/robot_control.py#L1649-L1670) can request a **system reboot** after more than 15 seconds without a button or axis event. The event loop can also request a reboot after five START presses with gaps of at most one second. Releasing START after holding it for at least three seconds instead requests a process restart.

---

# 中文说明

[赛题规则](competition-task.md) · [团队分工](contribution-scope.md)

> **接有执行机构时，切勿运行或导入脚本。** [两个调试开关](../src/robot_control.py#L34-L36)默认开启，程序可能[跳过按键等待](../src/robot_control.py#L1374-L1376)。[调试分支](../src/robot_control.py#L1803-L1822)会发出电机驱动指令，等待 1.5 秒后请求停止。

当程序等待按键时，[启动循环](../src/robot_control.py#L1371-L1410)处理选边和发车输入。此时长按 START 至少一秒，摄像头还没工作就可能置位 `auto_completed`。[比赛分支](../src/robot_control.py#L1437-L1473)的条件是 `test_part == False`。其中自主阶段需要从 `calibration/camera_calibration.npz` 读取 `camera_matrix` 和 `dist_coeffs`，仓库缺少这份标定文件。

## 什么时候开始收球？

下列伪代码按依赖齐备的前提静态梳理比赛分支。[蓝球识别函数](../src/robot_control.py#L1218-L1296)按颜色筛选、检测圆形，再按估算距离排序。即使选中的是蓝球，调用处仍把第一个结果命名为 `ball_RED`。

```text
若 auto_completed 为假
    启动 I²C 传感器线程，读取标定，将摄像头角度设为 10°
    把先前选边覆盖为蓝方，启动摄像头

    接近目标时逐帧循环
        读取最近一次偏航角，获取图像
        若无图像，退出本层循环
        取最近的蓝球候选和单独的其他颜色识别结果
        若有蓝球候选
            按纵向位置和估算距离调整摄像头，角度限制在 10° 至 70°
            若水平偏差超过 150 像素
                请求转向，直接处理下一帧
            若摄像头角度 ≥ 62° 且估算距离 ≤ 0.1 米
                停车，等待 0.1 秒，调用 ball_in，等待 2.5 秒，调用 ball_off
                退出本层循环
            否则请求前进
        若检测到 q，退出本层循环

    偏航角 > −90° 时，循环读取偏航角并请求转向
    停车，将摄像头角度设为 15°
    搜索色块时逐帧循环
        读取偏航角，获取图像
        若无图像，退出本层循环
        寻找最大蓝色色块
        若未找到中心且（偏航角 > −85° 或偏航角 < −95°）
            修正航向，直接处理下一帧
        若找到中心且 −95° < 偏航角 < −85°
            前进，若纵向偏差超过 20 像素则调整摄像头
        若摄像头角度 > 20° 或检测到 q，退出本层循环
    关闭相机，停止并等待传感器线程退出，停车，置位 auto_completed

若 auto_completed 为真
    进入手柄辅助循环
```

- **有画面但丢球。** [接近目标的循环](../src/robot_control.py#L1485-L1557)在主目标丢失时没有显式发出停车指令。另一种颜色的结果虽被解包，却没有参与转向。
- **提前退出。** 图像缺失或检测到 `q` 只会退出当前循环。[转向和色块搜索](../src/robot_control.py#L1563-L1636)后仍可能进入人工辅助。自主段未调用 `ball_out()`，也没有确认目标已有效送达。[传感器线程](../src/robot_control.py#L618-L647)每轮读取后休眠 0.2 秒。若偏航角停止更新，转向循环没有超时或数据时效检查。

## 手柄如何控制执行机构？

[事件循环](../src/robot_control.py#L1721-L1802)把任务交给线程池。[进球和出球](../src/robot_control.py#L539-L614)在共享锁被占用时可能拒绝执行。[轮速计算](../src/robot_control.py#L1673-L1717)读取左摇杆的两个轴，虽然横轴变量名为 `right_x_axis`。

```text
依次处理每批 pygame 事件
    提交按键或轴活动检查
    按下 A → 提交进球任务    按下 Y → 提交出球任务    按下 B → 提交拒球任务
    松开 A 或 Y → 提交 ball_off
    常规路径下，提交 change_speed
        混合 LEFT_Y、LEFT_X 和两个扳机输入，得到左右轮指令
        分别限制到 [−1, 1] 后乘以 0.6
等待 0.1 秒，再次轮询
```

若超过 15 秒没有按键或轴事件，[看门狗](../src/robot_control.py#L1649-L1670)可能请求**重启系统**。连续按五次 START，任意相邻两次间隔均不超过一秒，也可能触发系统重启。长按 START 至少三秒后松开，则请求重启程序进程。
