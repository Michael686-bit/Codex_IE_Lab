# G1 牛奶 ACT 检查与只读预览

2026-10-27 核验：正式训练完成 2000 次更新，验证选择 best=1500。输入为头左、左腕、右前环视三路 RGB 与实测左臂七关节+夹爪；输出 10×8 绝对目标（rad/m），训练采样 10Hz。当前不能判定为可直接执行抓奶。

在项目根目录执行：

```bash
bash g1_act_deploy/run.sh status    # 状态和检查点哈希
bash g1_act_deploy/run.sh check     # GPU0 离线加载、预处理和预测一致性检查
bash g1_act_deploy/run.sh evaluate  # 重新评估完整验证集，耗时比 check 长
```

实时只读预览使用两个本机终端：

```bash
# 终端 1：保持运行；结束时 Ctrl+C 停止此服务
bash g1_act_deploy/run.sh serve
# 终端 2：只读连接 192.168.1.88，预览 10 秒
bash g1_act_deploy/run.sh preview
```

使用 127.0.0.1:8097，避免占用已有 LingBot 服务端口。token 自动创建于 lerobot_runs/act_milk_preview.token，权限600。preview 使用现有控制锁、URDF 校验、实时 SSH 时钟补偿与观察角色，不创建运动角色，不提供 --execute 参数。正常退出但预览验收失败时返回退出码3；SDK等运行失败保留原退出码。日志在 lerobot_runs/act_preview_*；report.json 是验收结果。请在 PC 本机终端运行。

本适配器在官方已保存预/后处理器前补齐与训练一致的双线性抗锯齿等比例缩放和居中黑边。只读检查权重和训练清单哈希，保留所有原始预测，不将非法夹爪预测裁成合法输出。checkpoint 指向原 1500 步模型，不转换或改写权重。

本次检查结果：

- GPU0 离线重载成功，10×8 输出有限；非等尺寸图像预处理与训练代码逐值一致；真实验证窗口经 JPEG 编解码后的适配器预测与保存的 runtime 一致。单样本预热后约5.8–6.4ms，非整机端到端延迟。
- G1 10秒预览：96次预测，0次接受，96次拒收，输入拒收0次。95次因目标距实测关节太远；首次因冷推理导致RGB超过600ms时效。SDK清理确认，运动API调用0。
- 历史完整验证集1255窗口：1500步关节MAE 2.701°、夹爪MAE 9.995mm、夹爪越界53.30%；夹爪转换窗口MAE 31.626mm。没有真机抓取成功率证据。

结论：已打通 G1 实时观测→ACT 推理→保护检查；当前姿态和场景下未通过预览验收。需要检查训练起始姿态/场景分布和夹爪学习问题，再开展受限运动验证。不要为让当前权重运行而跳过目标差或夹爪范围保护。

证据：reports/act_g1_20261027/readiness.json、check_20261027_155803.log，以及 lerobot_runs/act_preview_20261027_155855_3124480/report.json。历史完整验证来自 reports/act_milk_training_review_20261009/diagnostics.json。