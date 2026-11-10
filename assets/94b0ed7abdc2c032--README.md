# 联合 LoRA＋50 步轨迹约束：18.5K 试教显示

此入口参照 BF16 试教显示：由你按现有方法人工示教或遥操作，脚本只读获取 G1 的状态和三路相机，在一个 RViz 窗口同步显示模型预测及平滑轨迹。

模型使用本机 RTX 4090 **物理 GPU1**，固定加载 2026-10-30 完成的 20K 联合 rank16 LoRA＋完整 50 步轨迹约束训练中的**综合最佳 18,500 步检查点**。任务指令是把桌上的牛奶瓶放进蓝筐。

## 启动

在本机终端运行：

    bash '/home/lsy03/文档/ChatGPT/VLA G1 项目/g1_lora_trajectory_teach/run_teach_view.sh'

首次使用会启动常驻 GPU1 模型并校验训练镜像、检查点、配置和参考预测；若模型已就绪则直接复用。随后通过 G1 有线地址读取 URDF、时钟、相机和关节状态，启动 RViz。看到“示教观察就绪”后，按原有方式进行示教。默认一直显示，按 Ctrl+C 或关闭 RViz 结束。

脚本只建立 **observe** 观察客户端：不启用或切换示教模式，不发送手臂、夹爪、停止或控制器切换指令；示教/遥操作仍由你自己操作。它不占用模型控制锁，不停止 GPU0 上的任务。仅首次装载要求 GPU1 可用显存至少 21,000 MiB；模型已驻留时无需再次满足此余量，不会关闭其他任务。

如需从另一个终端结束本入口：

    bash '/home/lsy03/文档/ChatGPT/VLA G1 项目/g1_lora_trajectory_teach/run_teach_view.sh' stop

结束试教窗口后模型继续留在 GPU1。要释放模型显存，在试教和控制会话结束后运行：

    bash '/home/lsy03/文档/ChatGPT/VLA G1 项目/g1_lora_trajectory_resident/stop_model.sh'

常驻服务的启动、查询与清理说明见 [常驻模型说明](../g1_lora_trajectory_resident/README.md)。

只观察 60 秒：

    bash '/home/lsy03/文档/ChatGPT/VLA G1 项目/g1_lora_trajectory_teach/run_teach_view.sh' --seconds 60

仅打印配置，不连接 GPU 或机器人：

    bash '/home/lsy03/文档/ChatGPT/VLA G1 项目/g1_lora_trajectory_teach/run_teach_view.sh' --dry-run

使用保存的相机画面检查模型，不连接机器人：

    bash '/home/lsy03/文档/ChatGPT/VLA G1 项目/g1_lora_trajectory_teach/run_teach_view.sh' --model-only-check

## 窗口中的含义

| 显示 | 含义 |
|---|---|
| 绿色路径 | 人工示教时已经测得的末端安装点路径 |
| 蓝色路径和点 | 同一份观测下，模型的原始 50 步预测 |
| 青色路径 | 对该预测进行 7 点加权关节滤波后的 50 点 |
| 橙色路径 | 固定 5 秒的五次 B 样条约束拟合，显示 101 个采样点 |
| 粉色箭头 | 当前测得末端指向原始第 0 步预测 |
| 右上粉色曲线 | 原始 50 步左夹爪开度预测，单位 mm；绿色虚线是当前实测开度 |
| 灰色预测 | 输入过期、反馈失效或会话结束后的历史参考 |

预测曲线用**采集该观测时的全身姿态**计算位置；机器人模型和绿色路径跟随最新实测。绿色是已发生的运动，预测是模型设想的未来，两者不是逐点配对误差。若输入年龄超过 1 秒，预测显示为灰色。

橙线以当次实测关节位置和速度作为起点；若速度缺失或过高、起点越限、约束不可行或求解超时，会隐藏橙线并显示原因，蓝线、青线和夹爪原始预测仍保留。青线采用关节限位裁剪，原始蓝线不裁剪。夹爪图会显示模型预测越界，不发送夹爪命令。橙线仅用于比较，不表示实际执行或成功抓取。

## 日志和回放

每次运行目录为 lerobot_runs/lora_full50_teach_时间_PID/，终端会打印完整路径。events.jsonl 保存观测、原始预测与平滑结果；teaching_report.json 是实时观察统计；model_service.log 保留常驻模型服务的最近日志。录制画面测试另外生成 smoke_result.json；其中的平滑起始速度假设为零，不能当作实时示教速度。

回放本次已验证的录制画面和真实模型结果：

    bash '/home/lsy03/文档/ChatGPT/VLA G1 项目/g1_rviz_sim/run_action_view.sh' replay \
      --events '/home/lsy03/文档/ChatGPT/VLA G1 项目/lerobot_runs/lora_full50_teach_20261102_203119_3725650/events.jsonl' \
      --light-meshes --frame-rate 10 --render-gpu 1 --domain-id 89 --speed 0.1

回放实际示教时，把 --events 换成本轮日志，可省略 --speed 0.1 按原速回放。

## 验证与限制

2026-11-02 在本机使用已保存的真实相机画面进行模型检查：18.5K 权重、训练配置及保存时参考预测一致，参考最大误差为 0；三次输出均为 50×8 且完全一致；GPU1 模型推理约 596–624 ms。ROS 消息检查得到 50 个原始点、50 个滤波点、101 个平滑点和 50 个夹爪点，过期变灰和不可行时清除旧橙线均通过。模型与 RViz 同时使用 GPU1 的录制画面回放也已通过；一次采样时 GPU1 显存占用约 13,971 MiB，同时推理约 645–651 ms；实际显存和延迟会随负载变化。观察端在禁用网络的 SDK 容器中完成导入检查。上述验证未连接机器人；模型加载耗时、现场输入时效和实时示教表现需要现场验证。

真机固定5秒平滑控制入口另见 [18.5K控制说明](../g1_lora_trajectory_control/README.md)。本试教入口继续只读。