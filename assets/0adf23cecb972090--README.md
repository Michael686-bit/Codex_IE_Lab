# rank16 单卡到双4090正式续训

从单卡原运行安全暂停后的8215步迁移，目标仍为本轮30000步。配置为`configs/balanced50-ddp-30k.json`，训练入口为`bash scripts/balanced50_ddp.sh resume --run-name balanced50-clean30k-dual`。

原单卡输出与独立8159步归档保留。新的正式输出为`outputs/balanced50_ddp/balanced50-clean30k-dual`。用户授权此迁移后，旧单卡运行应始终保持暂停，不能与新运行同时恢复。

## 保持的训练内容

完整联合LoRA rank16/alpha32、普通GPU AdamW、FP32适配器与BF16计算、50任务clean原训练/验证划分、学习率、warmup和30K目标均不变。单卡micro4×累积4转换为双卡每卡micro4×累积2，有效global batch仍为16。源模型权重、AdamW动量及优化器step原样迁移。

每个rank恢复同一个全局采样器状态，每次都生成16个描述符，再按微批次顺序分给两张卡，避免两卡重复训练同一份全局样本。日志中的每rank samples记录的是同一份全局累计数，不应跨rank求和。DDP对两卡梯度取平均，每卡累积两次的缩放保持原先四个微批次loss的等权平均。

rank0随机状态恢复原值，rank1采用固定的新噪声种子。由于执行布局和噪声流改变，后续轨迹不保证与单卡逐位相同。切换点的固定输入动作预测必须与源检查点一致。

## 模型保留

原有验证基线与selection记录迁移到新identity；旧阶段最优和全局最优检查点独立复制到`ancestors/`，保持原元数据和权重，不伪装成双卡训练产物。新的检查点保存在`checkpoints/`。阶段改为1..5000、5001..10000、10001..15000、15001..20000、20001..25000、25001..30000，每500步用全部250个固定留出窗口验证，保留各阶段最优、全程最优、精确5K节点和最新两个恢复点。

`migration.json`记录源检查点、权重与优化器摘要、源identity、随机状态策略。`history/`保留单卡运行记录。`verification.json`记录双卡重载校验结果。

## 操作

```bash
bash scripts/balanced50_ddp.sh status --run-name balanced50-clean30k-dual
python3 scripts/balanced50_ddp_status.py --save
bash scripts/balanced50_ddp.sh stop --run-name balanced50-clean30k-dual
# 等状态为paused且两个worker退出后再恢复
bash scripts/balanced50_ddp.sh resume --run-name balanced50-clean30k-dual
```

`migrate`是一次性转换，已存在的运行不能覆盖。`verify`会在两张空闲GPU上加载模型、恢复优化器/RNG并比较参考动作，不更新参数。日常resume也会内部执行检查点完整性与参考动作检查。两卡UUID固定，启动要求每卡至少21000MiB空闲显存；不会停止无关服务。

每30分钟监控应使用新的双卡状态脚本与双卡运行目录，原单卡目录只作为历史与回退来源。

## 2026-10-20保留策略更新

用户在8501步要求每5K保留阶段最优。已备份旧双卡运行并迁移配置/检查点身份，权重、AdamW与RNG数值不变。1..5000阶段最优step5000的权重早已由旧10K规则清理，现保留历史loss与明确缺失标记，无法追溯补回。后续五个5K阶段正常保留。详见reports/balanced50-retention-5k-change.json。