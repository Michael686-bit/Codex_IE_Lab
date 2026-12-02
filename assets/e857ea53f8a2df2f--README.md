# 双 4090 双教师预检

本目录仅用于短测，不是正式训练器。详细结果、速度和限制见 [双4090短测报告](/mnt/data/robot_archives/dual4090_bread_aux_preflight_20261118/双4090短测报告_20261118.md)。

可在两卡空闲时用 `bash run_preflight.sh full RUN_NAME full-20261118b 14502 replay` 重新运行恢复重放；RUN_NAME 必须是未使用的新名称。模型、数据和原训练代码只读挂载，输出写入独立归档目录。

## 按层放置测速

2026-11-18 的本机短测使用同一份 14,500 步模型、原训练窗口和教师特征，三种本机方案的有效 batch 均为 16。按层放置使用原 Pro 5000 的 micro-batch 4 和梯度累积 4。语言层与动作层成对放置，GPU 0 负责前 14 对、视觉和输出头，GPU 1 负责后 22 对。两张卡都参与前后向和全参数更新。

| 方案 | 秒 / 更新 | 前向＋反向 | 优化器更新 |
|---|---:|---:|---:|
| 双卡 FSDP，CPU 卸载 | 89.19 | 79.67 | 7.59 |
| 按层放置，顺序更新 | 15.19 | 3.98 | 9.34 |
| 按层放置，并行更新 | 10.83 | 4.00 | 5.89 |

FSDP 表中使用预热后的 1 步，按层放置各使用预热后的 3 步。历史 Pro 5000 用同一个有效 batch，原训练去重后的 20,000 步平均 6.71 秒。这里统计取数、前后向、梯度裁剪和更新，不计启动、验证和保存。

并行更新仍使用 bitsandbytes 0.50.2 AdamW8bit 和 CPU 上的 FP32 主权重。GPU 0/1 分别保留约 3/4 GiB 的优化器状态，其他状态放在 CPU。四步全模型对照的损失和梯度范数最大差异为 0，小模型的参数、主权重和优化器状态逐值对照及恢复也通过。训练区间的 PyTorch 显存保留峰值分别为 17.60、19.29 GiB。

在项目根目录可以用一个新名称复测。

```bash
BREAD4090_LAYOUT=layers BREAD4090_PARALLEL_OPTIM=1 BREAD4090_BENCH_STEPS=4 \
  bash bread_full_aux_2x4090/run_preflight.sh full speed-repeat-01
```

结果在 [基线分阶段日志](/mnt/data/robot_archives/dual4090_bread_aux_preflight_20261118/speed-fsdp-baseline-20261118a.log)、[按层顺序更新数据](/mnt/data/robot_archives/dual4090_bread_aux_preflight_20261118/speed-layers-20261118a/benchmark.json)、[并行更新数据](/mnt/data/robot_archives/dual4090_bread_aux_preflight_20261118/speed-layers-parallel-20261118a/benchmark.json) 和 [混合存放恢复测试](/mnt/data/robot_archives/dual4090_bread_aux_preflight_20261118/speed-layer-optimizer-check.log)。原模型从本机 BF16 14.5K 权重开始，测试中新建了优化器状态。按层方案目前已验证短测和小模型恢复，完整长训、检查点恢复和验证选模仍需在该方案上验证。