# 面包全参数双教师模型：GPU0 常驻与 G1 固定 5 秒控制

模型来自 Pro5000 上 `bread-full-aux-fp32master-20k-20261113` 训练：20,000 步完成，验证综合分最低的 14,500 步作为本入口模型。输入是头左、左腕、右前环视、左前环视四路 RGB、左臂七关节和左夹爪开度；输出是 50×8 个绝对关节角度（弧度）与夹爪开度（米）。任务文本固定为 “Pick up the bread from the table and place it into the blue bin.”

入口使用 `bread_full_aux_full50_fixed5/1` 独立身份、物理 GPU0、回环地址 `127.0.0.1:8110`，不复用旧面包 LoRA 模型。启动会核对权重、训练时四相机配置、基座、处理器、训练代码、参考数据和模型镜像，并用训练保存的参考帧和固定噪声复算预测。由于 Pro5000 与本机 4090 的 BF16 数值存在差异，本入口固定使用这台物理 GPU0 专用参考，同时校验跨设备审计文件及与 Pro5000 的差异上界；参考未通过时不提供可用服务。

## 手动启动及停止常驻模型

在本机终端运行：

```bash
bash '/home/lsy03/文档/ChatGPT/VLA G1 项目/g1_bread_full_aux_resident/start_model.sh'
bash '/home/lsy03/文档/ChatGPT/VLA G1 项目/g1_bread_full_aux_resident/status_model.sh'
bash '/home/lsy03/文档/ChatGPT/VLA G1 项目/g1_bread_full_aux_resident/stop_model.sh'
```

服务不连接机器人，停止控制会话后继续驻留，但不配置开机自启。需要 GPU0 至少有 21,000 MiB 空闲；其他计算进程存在时拒绝启动，不结束其他任务。常驻服务被控制会话持有时不允许停止。

## 先离线检查，再只读预演

```bash
bash '/home/lsy03/文档/ChatGPT/VLA G1 项目/g1_bread_full_aux_control/run_fixed5.sh' check --resident
bash '/home/lsy03/文档/ChatGPT/VLA G1 项目/g1_bread_full_aux_control/run_fixed5.sh' preview --chunks 1 --resident
```

`check` 使用本机保存的四路录制画面，不连接机器人；`preview` 读取真机相机和反馈但不下发运动或夹爪命令。预演必须在机器人静止、控制器为 `left_arm_pvt_ctrl`、其他控制/遥操作程序已退出的现场进行。数据采集的物理同步及在线因果可用性尚未完整认证。

## 真机执行与停止

确认现场工作空间清空、物理急停可用，且本模型 GPU 参考检查和现场只读预演通过后，在本机交互终端运行：

```bash
bash '/home/lsy03/文档/ChatGPT/VLA G1 项目/g1_bread_full_aux_control/run_fixed5.sh' execute --chunks 1 --resident
```

`execute` 在预检通过后直接运动，没有第二次确认。每段固定 5 秒；如果请求多段，每段先确认停稳，再重新取图、推理和规划。运行终端输入 `STOP` 并回车或按 `Ctrl+C` 请求停止；也可另开终端运行：

```bash
bash '/home/lsy03/文档/ChatGPT/VLA G1 项目/g1_bread_full_aux_control/run_fixed5.sh' stop
```

以报告的 `stationary_verified=true` 和现场反馈判断是否停稳；进程退出或 SDK 回执不等于停稳。软件停止不能代替物理急停。本方案没有在线碰撞规划。

## 限制与日志

平滑器采用固定 5 秒的五次 B 样条约束拟合，参考速度不超过 0.5 rad/s、加速度不超过 0.5 rad/s²、数学参考 jerk 不超过 2 rad/s³；拟合不可行则拒绝本段。夹爪目标限于 0–0.1 m、最大 0.06 m/s。模型关节和夹爪原始预测、限幅与拟合均记录在日志中；样条参考约束不是实测物理 jerk 的保证。

输入源至下发最多 1.3 秒、单次观测请求至下发最多 1 秒、反馈最多 300 ms；跟踪错误、反馈过期、未选关节漂移或规划失败会拒绝或停止。日志位于 `lerobot_runs/bread_full_aux_fixed5_时间_PID/`，重点查看 `events.jsonl`、`bread_full_aux_fixed5_chunk_report.json` 和 `launcher_result.json`。

使用训练时保存的 128 组验证预测，并假设起点静止，Pro5000 与本机 GPU0 分别有同样的 114 组通过规划、14 组被拒绝。两端原始预测的最大差异为关节 0.0313 rad、夹爪 2.91 mm；两端均可规划的轨迹最大差异为 0.0093 rad。这是有限样本的离线对照，不是现场通过率、物理误差保证或抓取成功率。尚无此版本真机成功率结论。

## 2026-11-16 本机验证

- 两份推理权重均已复制至 `/mnt/data/robot_archives/bread_full_aux_pro5000_20261113/checkpoints/` 并通过 SHA-256；本机副本不包含训练优化器和 FP32 主权重。
- 新模型已在本机 GPU0 成功加载，专用参考校验和预热通过；常驻服务只监听 127.0.0.1:8110。
- 录制四相机画面推理三次输出一致，单次推理约 458–496 ms；50 步输出通过固定 5 秒规划，拟合最大偏差约 0.106 rad，详见 `lerobot_runs/bread_full_aux_fixed5_20261116_093731_1361024/`。
- 本机和禁网 SDK 镜像各 53 项离线测试通过；已用 SDK 构造五秒左臂目标消息。跨显卡结果与轨迹对照保存在 `reports/g1_bread_full_aux_deploy_20261116/gpu0_cross_device/`。
- 本次没有连接 G1 或发送运动命令，现场相机、控制器、轨迹跟踪、停止和抓取效果尚待现场预演与验证。

## 200 段和 3600 秒会话上限

本入口的 `--chunks` 支持 1–200，单次会话从预检后开始计时，上限为 3600 秒。例如：

```bash
bash '/home/lsy03/文档/ChatGPT/VLA G1 项目/g1_bread_full_aux_control/run_fixed5.sh' execute --chunks 200 --resident
```

`execute` 通过预检后立即驱动左臂和左夹爪。每段轨迹仍固定 5 秒；200 段的轨迹时间总计 1000 秒（16 分 40 秒），段间停稳、取图和推理会增加实际时间。出现反馈过期、跟踪异常、规划失败、人工停止或达到总时限时会提前停止；会话未完成请求的段数时报告失败。

停止方式保持不变：终端输入 `STOP` 并回车、按 `Ctrl+C`，或另开终端运行 `run_fixed5.sh stop`；以现场反馈和 `stationary_verified=true` 确认停稳。先完成现场预演并保持物理急停可用。