# 面包双教师 B128 · Step 8500

模型目录为 `/mnt/data/robot_archives/bread-dualteacher-b128-step8500`。脚本使用本机 GPU1 的 RTX 4090 和项目现有的 LingBot 镜像。启动时校验导出记录与全部文件 SHA-256，并严格装载三个 safetensors 分片。在线推理接收四路 RGB、左臂七关节、左夹爪开度和固定任务文本。按导出归一化参数恢复绝对关节角和夹爪宽度。

常驻服务监听 `127.0.0.1:8112`。控制退出后模型继续驻留，重启主机后需要手动启动。

```bash
cd '/home/lsy03/文档/ChatGPT/VLA G1 项目/g1_bread_dualteacher8500'
bash resident.sh start
bash resident.sh status
bash resident.sh verify
```

`verify` 只检查机械盘上的模型文件，不需要 GPU 或机器人。启动服务需要 GPU1 至少 21,000 MiB 空闲显存，控制会话退出后可运行 `bash resident.sh stop` 释放显存。

首次上机前先用保存的四路照片做离线检查，再在机器人静止且处于 `left_arm_pvt_ctrl` 时做只读预演。多段控制每段结束后先确认停稳，再重新观测和推理。

```bash
bash run_smooth.sh --dry-run
bash run_smooth.sh check
bash run_smooth.sh preview --chunks 1
bash run_smooth.sh execute --chunks 1
```

`check` 默认用项目保存的四路画面和状态。历史帧按零起始速度规划，可通过 `check --frames /绝对路径` 指定包含 `observation.json` 和四张相机同名 JPEG 的目录。 `preview` 读取现场反馈并构造轨迹，但不发送运动或夹爪指令。 `execute` 在本机交互终端启动，预检通过后会驱动左臂与左夹爪。 `--chunks` 可设 1–20，会话预算 120 秒。

每段使用 50 个模型动作和固定 5 秒的五次 B 样条规划。参考关节速度、加速度和 jerk 上限为 0.5 rad/s、0.5 rad/s²、2 rad/s³。夹爪按 100 ms 节拍下发，开度范围为 0–100 mm，限速 60 mm/s。规划不可行、观测过期或跟踪反馈异常会拒绝或中止执行。参考轨迹的导数限制不能替代现场跟踪验证，规划器不做在线碰撞检测。

在执行终端按 `Ctrl+C` 或输入 `STOP` 回车，也可以在另一终端运行 `bash run_smooth.sh stop`。执行报告的 `stationary_verified=true` 表示已从反馈确认停稳，现场应保留物理急停。每次离线检查、预演或控制的日志路径在终端打印。常驻模型退出后的日志位于 `reports/g1_bread_dualteacher8500_resident/model_service.log`。

## 2026-11-21 本机验证

机械盘上的 18 个文件已逐一通过 SHA-256 校验。GPU1 使用这份权重严格装载并预热成功。默认录制画面连续推理三次均得到相同的 50×8 输出，模型推理耗时 487–521 ms。固定 5 秒拟合通过，在禁网 SDK 容器中核对了 200 个左臂轨迹点和 50 个夹爪节拍。

报告位于 [`offline_check.json`](../lerobot_runs/bread_dualteacher8500_fixed5_20261121_110725_2379291/offline_check.json) 和 [`offline_fixed5_plan.json`](../lerobot_runs/bread_dualteacher8500_fixed5_20261121_110725_2379291/offline_fixed5_plan.json)。临时测试服务已退出。尚未做现场预演、实际运动或物理停止验证。