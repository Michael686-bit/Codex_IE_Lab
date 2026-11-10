# 面包 LingBot-VLA 18K：固定 5 秒平滑真机控制

本入口使用面包四视角联合 LoRA 20K 训练中，验证综合分数最优的 **18,000 步**检查点。训练和归档均已完成。它与牛奶 `g1_lora_trajectory_control/run_fixed5.sh` 的模型身份、端口和日志分开，默认在本机物理 GPU0 加载模型。

## GPU0 常驻选项

也可先启动面包18K常驻模型；执行控制、预演或录制画面检查时显式加 `--resident`，会话结束后模型继续驻留。启动、状态与停止命令见 `g1_bread_lora_resident/README.md`。不加 `--resident` 时仍采用下述按轮加载方式。

## 用户执行

先等待 GPU0 上其他训练/计算任务结束。入口检查到占用时会退出，不会停止其他任务。2026-11-09 检查时，GPU0 上有面包 ACT 训练，因此本次未加载新的 GPU 模型，也未连接机器人或执行运动。

先读相机、检查规划，不发送动作：

```bash
bash '/home/lsy03/文档/ChatGPT/VLA G1 项目/g1_bread_lora_control/run_fixed5.sh' preview --chunks 1
```

用户现场执行三段：

```bash
bash '/home/lsy03/文档/ChatGPT/VLA G1 项目/g1_bread_lora_control/run_fixed5.sh' execute --chunks 3
```

每段执行完整 50 步预测，固定 5 秒。段末先确认停稳，再取四路新图像、重新推理下一段；三段总动作时间约 15 秒，另有模型加载、预检、推理及停稳等待。`execute` 必须在本机交互终端运行。默认只控制左臂和左夹爪，不打开 RViz；可显式增加 `--rviz`。

运行终端输入 `STOP` 并回车或按 `Ctrl+C` 请求停止。也可从另一终端停止本入口会话：

```bash
bash '/home/lsy03/文档/ChatGPT/VLA G1 项目/g1_bread_lora_control/run_fixed5.sh' stop
```

以终端停稳确认及报告 `stationary_verified=true` 判断停稳是否已确认；进程退出本身不等于停稳。

仅打印配置、完全不连接 GPU/机器人：

```bash
bash '/home/lsy03/文档/ChatGPT/VLA G1 项目/g1_bread_lora_control/run_fixed5.sh' execute --chunks 3 --dry-run
```

GPU0 空闲后可只用已录制的四路图像检查真实 GPU 推理和规划，完全不连接机器人：

```bash
bash '/home/lsy03/文档/ChatGPT/VLA G1 项目/g1_bread_lora_control/run_fixed5.sh' check
```

## 模型与输入

- 检查点：`/mnt/data/robot_archives/bread_lora_fourview_gpu0_20261105/stage_020000/stage_best`。
- 物理 GPU0 UUID：`GPU-25d3bc21-79e1-c01d-3906-22a120990f4a`；启动要求至少 21,000 MiB 空闲，并拒绝其他计算任务占用。
- 输入：头左、左腕、右前环视、左前环视 RGB，7 维实测左臂关节＋夹爪开度，以及训练时的面包任务文本。缺失第四路相机时不会使用替代图像。
- 任务文本：`Pick up the bread from the table and place it into the blue bin.`
- 推理服务只监听 `127.0.0.1:8108`，需要本轮随机令牌，不导入机器人 SDK。
- 每次调用自动加载本轮模型，核验归档 SHA-256、训练源快照身份、冻结基座及保存的参考预测，然后预热。模型检查通过后才进入机器人预检。退出本轮后释放本入口创建的 GPU 模型；不影响其他容器。
- 机器人有线默认地址为 `192.168.1.88`，沿用旧入口的部署 URDF、时钟和反馈预检。

## 平滑和停止约束

沿用原固定 5 秒 B 样条规划：关节速度上限 0.5 rad/s、加速度 0.5 rad/s²、数学参考 jerk 上限 2 rad/s³、拟合偏差上限 0.2 rad。不可行时拒绝，不延长这段的时间，也不放宽限值。

夹爪目标每 100 ms 更新，范围 0–0.1 m，速度上限 0.06 m/s。仅将边界外不超过 1e-8 m 的浮点舍入归回边界，记录修正量；真实越界仍拒绝。

源图像/观测状态至发布上限 1.3 秒；单次观测请求至发布上限 1 秒；反馈要求 300 ms 内；每段停稳确认预算 1.2 秒，停稳后下一段取图/推理预算 1.8 秒。最多 120 秒会话，独立停止和未选关节漂移检查继续生效。

## 验证范围

2026-11-09：本机 202 项模拟及共享控制回归通过；训练镜像的 CPU 检查确认归档代码/配置身份与训练一致，并从真实面包数据提取了四路录制图像。保存的 18K 验证预测共 128 组，在假设起点静止并处理 float32 边界舍入后，117 组通过原固定 5 秒规划器，11 组因约束不可行或起点限位被拒绝。这不是实机抓取成功率。

实际 SDK 枚举与轨迹消息的禁网检查结果见 `reports/g1_bread_control_build_20261109/sdk_check.json`。本次没有进行新的 GPU18K推理、机器人连接或真实运动；用户启动时必须通过真实模型参考复现及现场预检。数据的物理同步/在线因果可用性仍未完整认证。

## 日志

每轮输出到 `lerobot_runs/bread_lora_fixed5_时间_PID/`。重点查看 `events.jsonl`、`bread_lora_fixed5_chunk_report.json`、`model_service.log`、`launcher_result.json`。请求三段但未完整完成时返回失败。