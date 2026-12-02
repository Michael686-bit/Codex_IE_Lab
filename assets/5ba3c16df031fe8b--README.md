# 面包全参数双教师 20K：GPU1 常驻与固定 5 秒控制

此入口加载 Pro5000 训练的 `step_020000` 最终检查点，绑定本机物理 GPU1 及 `127.0.0.1:8111`。它和原有 GPU0／14,500 步入口使用独立的容器、端口、认证文件、模型身份及会话记录。服务只监听本机，不连接机器人，也不配置开机自启。

模型使用头左、左腕、右前环视和左前环视四路 RGB，加左臂七关节和左夹爪开度；输出 50×8 的绝对动作目标。任务文本为 “Pick up the bread from the table and place it into the blue bin.”

## 常驻服务

```bash
bash '/home/lsy03/文档/ChatGPT/VLA G1 项目/g1_bread_full_aux20k_resident/start_model.sh'
bash '/home/lsy03/文档/ChatGPT/VLA G1 项目/g1_bread_full_aux20k_resident/status_model.sh'
bash '/home/lsy03/文档/ChatGPT/VLA G1 项目/g1_bread_full_aux20k_resident/stop_model.sh'
```

启动会校验模型、训练配置、基座、处理器、代码、参考数据、GPU1 专用参考及镜像，检查 GPU1 至少有 21,000 MiB 空闲且无其他计算任务，然后加载模型并预热。服务被本入口的控制或预演会话使用时，停止脚本会拒绝停止。

## 离线检查与真机预演

```bash
bash '/home/lsy03/文档/ChatGPT/VLA G1 项目/g1_bread_full_aux20k_control/run_fixed5.sh' check --resident
bash '/home/lsy03/文档/ChatGPT/VLA G1 项目/g1_bread_full_aux20k_control/run_fixed5.sh' preview --chunks 1 --resident
```

`check` 使用本机保存的四路录制画面，不连接机器人；`preview` 读取真机相机与反馈，不下发运动或夹爪命令。预演时保持机器人静止、使用 `left_arm_pvt_ctrl`，并先结束其他控制或遥操作程序。

## 真机执行与停止

完成上述检查和现场预演，确认工作空间清空并能使用物理急停后，在本机交互终端执行：

```bash
bash '/home/lsy03/文档/ChatGPT/VLA G1 项目/g1_bread_full_aux20k_control/run_fixed5.sh' execute --chunks 1 --resident
```

`execute` 预检通过后会直接驱动左臂与左夹爪。每段固定 5 秒，`--chunks` 支持 1–200，单次会话上限 3600 秒。多段执行时，每段先确认停稳，然后重新取图、推理和规划；故障或人工停止可提前结束会话。

在运行终端输入 `STOP` 并回车，或按 `Ctrl+C`。也可从另一终端运行：

```bash
bash '/home/lsy03/文档/ChatGPT/VLA G1 项目/g1_bread_full_aux20k_control/run_fixed5.sh' stop
```

以现场反馈和报告中的 `stationary_verified=true` 确认停稳。软件停止不能代替物理急停；本方案没有在线碰撞规划。

## 平滑及限制

平滑器延续原 14,500 步版本：固定 5 秒五次 B 样条约束拟合；关节参考速度、加速度分别不超过 0.5 rad/s 和 0.5 rad/s²，数学参考 jerk 不超过 2 rad/s³。夹爪范围 0–0.1 m、最大 0.06 m/s。拟合不可行、反馈过期、跟踪错误、未选关节漂移等情况会拒绝或停止动作；数学参考约束不是实测物理 jerk 的保证。

本入口保留与其他模型共享的控制互斥锁，避免两套模型同时控制机器人。日志位于 `lerobot_runs/bread_full_aux20k_fixed5_时间_PID/`，重点查看 `events.jsonl`、`bread_full_aux20k_fixed5_chunk_report.json` 和 `launcher_result.json`。原始数据的物理同步及在线因果可用性尚未完整认证；离线验证不代表真机抓取成功率。

## 2026-11-16 本机离线验证

- `step_020000` 推理权重 SHA-256 与训练记录一致。服务已在本机 GPU1 启动，参考预测校验和预热通过，GPU0 上的 14,500 步服务同时保持就绪。
- 用训练服务器保存的 128 组验证预测与 GPU1 复算值对照，原始输出最大差异：关节 0.0124 rad、夹爪 3.27 mm。假设起始速度为零，两端均有 114 组通过固定 5 秒规划、14 组被拒；两端均可规划的轨迹最大差异约 0.00692 rad。对照文件见 `reports/g1_bread_full_aux20k_deploy/gpu1_cross_device/`。
- 录制四路画面连续推理三次结果一致，推理约 470–477 ms；固定 5 秒规划通过，假设初始速度为零。已在禁网 SDK 镜像中构造并核对 203 个左臂轨迹目标点，未发送目标。日志见 `lerobot_runs/bread_full_aux20k_fixed5_20261116_210745_1451837/`。
- 本机及禁网 SDK 镜像完成身份、控制路由、停止及安全约束的模拟测试。本次没有连接 G1，也没有发送运动命令；现场预演、跟踪、停止和抓取效果仍需实机验证。