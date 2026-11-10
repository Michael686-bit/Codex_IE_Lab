# 本机 GPU1：牛奶完整轨迹约束联合 LoRA

用户于2026-10-29选择本机物理GPU1、完整联合LoRA rank16，从官方原版预训练权重开始新一轮20K。与Pro5000全参数实验保持独立。

- 官方起点：robbyant/lingbot-vla-v2-6b，revision 11c703bf6a5c1f45b3b69168482da11fdbba53d7。不加载历史牛奶或RoboTwin微调检查点。
- GPU1 UUID：GPU-9adb97dd-1c95-4957-aa93-4d8b55a0d438。GPU0的服务可同时运行，启动器不停止其他进程。
- 七组联合LoRA：语言、视觉、动作注意力、MoE路由专家、共享专家、路由器rank16/alpha32；状态及动作投影全参数更新。可训练参数和AdamW状态为FP32，主体冻结权重和计算为BF16。
- micro batch4 × 累积4，有效batch16；20,000次正式优化器更新。预热500步，随后cosine衰减。
- 数据固定为40训练、9验证、9独立测试示教，50步、10Hz、三路256×256 RGB。校准尺度仅来自4,431个训练窗口。
- 保留FM损失，并使用FP32原始动作目标和物理差分计算速度拟合、速度超限、加速度拟合、jerk拟合及额外抖动惩罚。前500步线性增加轨迹约束权重。夹爪开合事件单独处理。
- 每500步验证和保存。FM覆盖948个验证窗口，完整轨迹验证为72个固定窗口×2个固定噪声。
- 独立保留1–10,000和10,001–20,000范围的阶段最佳；阶段最佳优先选择跟踪准确性优于保持当前状态基线的候选。无合格候选时明确标记eligible=false。额外保留全程最佳、精确10K/20K节点、最近两个恢复点及临时最低分候选。
- 原始预测未经滤波/限幅再评估。夹爪范围诊断包含1e-6米浮点容差，避免把float32的0.1米误报为超限。

## 运行

在项目根目录执行：

    python3 -B milk_gpu1_trajectory/launch.py selftest
    python3 -B milk_gpu1_trajectory/launch.py preflight
    python3 -B milk_gpu1_trajectory/launch.py verify
    python3 -B milk_gpu1_trajectory/launch.py train
    python3 -B milk_gpu1_trajectory/launch.py status

GPU阶段在独立后台Docker容器执行，完整命令和源码快照在control目录，运行日志可用docker logs读取。预检32步并保存，独立恢复后比较第33步损失、梯度和完整可训练权重摘要；预检通过后正式训练重新从官方原版权重初始化。

stop命令写入保存后退出标记，不直接杀死训练进程。resume要求原配置、源码、数据身份一致，且用户停止标记已在明确恢复授权后移除。

本模块只做离线训练，不加载机器人SDK或发送运动指令。训练损失是软约束，不构成实际执行限速认证。