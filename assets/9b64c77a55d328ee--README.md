# 50任务clean均衡采样：C组完整联合LoRA

本实验参考“10_20 10_19 评估4090双卡VLM训练方案 (2)”，保留C组网络和训练预算，改用全部50个任务的clean训练数据均衡采样。代码从已使用的 targeted_lora 实现独立复制，输出及编译缓存独立保存。

## 已固定的实验设置

| 项目 | 设置 |
|---|---|
| 父检查点 | `outputs/robotwin50_lora_continue_10000_to30000/checkpoints/step_030000` |
| 父权重SHA256 | `f3a23bef0939242f7a3e11333c5b0451bf2fa5efb094987c6e0e98ce1499cd4d` |
| 数据 | `reports/robotwin50-data-manifest.json`；50任务clean，每任务45训练＋5验证 |
| 训练／验证 | 2250条训练轨迹、250条验证轨迹；保持原始划分，清单SHA固定 |
| 采样 | 任务等概率2%，任务内训练轨迹等概率，再在该轨迹内等概率选帧；有放回随机采样，不是逐epoch遍历 |
| GPU | 本机物理0号4090；UUID固定为 `GPU-25d3bc21-79e1-c01d-3906-22a120990f4a` |
| 新增训练量 | 30,000个优化器更新；父模型已有30K，本轮从step 0计数 |
| batch | micro batch 4，累积4，单卡有效batch 16 |
| 精度 | BF16计算，新增可训练参数FP32 |
| LoRA | rank 16、alpha 32；保留父模型rank 8、alpha 16动作LoRA且冻结 |
| 输入和输出 | 三路256×256图像，action chunk 50；沿用父归一化和数据预处理 |
| 损失 | 动作Flow Matching；不启用语言／深度／未来图像辅助损失 |
| 优化器 | 新建AdamW；weight decay 0.01，梯度裁剪1.0；不继承父30K优化器 |
| 学习率 | warmup 500，然后cosine降到各组峰值的10% |
| 验证／保存 | 每500步；全部250条验证轨迹各取中间帧起始的动作窗口，固定随机种子 |
| 模型选择 | 全部250个验证窗口的FM loss均值；另记录每任务loss |
| 保留规则 | 最新2个、每个10K阶段最优、全程最优、精确10K/20K/30K节点 |

可训练模块与学习率：语言LoRA `1e-5`，视觉LoRA `2e-6`，动作注意力LoRA `1e-5`，MoE路由专家及共享专家LoRA `1e-5`，路由器LoRA `1e-6`，动作输入／输出和状态投影全参数 `5e-6`。原始大权重及父动作LoRA冻结。初始化会检查新增LoRA为零增量时预测与父模型一致，预检会检查七个模块组都产生梯度和实际更新。

## 使用方式

以下命令在项目根目录执行：

```bash
cd '/home/lsy03/文档/ChatGPT/蚂蚁灵波具身大模型挑战赛'
bash scripts/balanced50_lora.sh check
bash scripts/balanced50_lora.sh selftest
```

一键执行100步预检、检查点重载校验和正式30K训练：

```bash
bash scripts/run_balanced50_lora_gpu0.sh balanced50-clean30k
```

这个命令在前台运行；可以在tmux会话里执行。若同名预检已经通过，自动重用并重新校验。正式训练始终重新从原动作30K父检查点初始化，预检的100步更新不会加入正式实验。

也可分阶段执行：

```bash
bash scripts/balanced50_lora.sh preflight --run-name balanced50-clean30k-preflight
bash scripts/balanced50_lora.sh verify --run-name balanced50-clean30k-preflight
bash scripts/balanced50_lora.sh train --run-name balanced50-clean30k
```

正式训练要求匹配配置、数据、代码的完整预检及重载验证已通过。修改Python源码或配置后需使用新名称重新预检；已有运行不能覆盖。`--steps`、`--quick-validation`只能用于诊断预检，不合格的短预检不会放行正式训练。正式实验使用配置中的batch和梯度累积，不接收临时覆盖。

状态、保存后暂停、断点恢复：

```bash
bash scripts/balanced50_lora.sh status --run-name balanced50-clean30k
bash scripts/balanced50_lora.sh stop --run-name balanced50-clean30k
# 等status显示paused且进程退出，再恢复
bash scripts/balanced50_lora.sh resume --run-name balanced50-clean30k
```

恢复会重建父模型及新增适配器，核对权重／优化器／参考动作SHA，校验固定输入预测一致，再恢复AdamW、随机数状态和任务采样器。正式训练只支持从正式训练的检查点恢复。失败或中断的预检应使用新名字重新执行。

GPU入口仅允许物理0号卡并核对UUID，最低空闲显存要求21000 MiB，每步保留1536 MiB余量；空间不足会保存后停止。不会停止已有GPU服务。Docker镜像ID锁定；容器内本卡映射为cuda:0，1号卡不暴露给该容器。

## 产物与后续评测

正式输出目录：`outputs/balanced50_full_lora/balanced50-clean30k/`。

- `run.json`、`purpose.json`：运行配置、数据代码身份及用途。
- `initialization.json`、`parameter_manifest.json`：父预测一致性、参数量和训练模块。
- `validation-baseline.json`：原动作30K父模型在本轮固定验证窗口上的loss。
- `metrics.jsonl`、`status.json`：每步loss、显存、耗时和每个任务实际采样次数。
- `latest.json`、`best_010000.json`、`best_020000.json`、`best_030000.json`、`best_global.json`：恢复点及最优模型指针。
- `milestone_010000.json`、`milestone_020000.json`、`milestone_030000.json`：精确阶段节点。
- `checkpoints/step_XXXXXX/`：新增可训练权重、训练状态、元数据、归一化文件和参考动作。

新检查点仍依赖原父30K检查点和原始预训练权重，不能直接当作独立完整模型加载。评测端使用 `balanced50_lora.model.load_candidate(config, checkpoint, device)`；该函数会验证父权重和新权重摘要，加载父模型＋新适配器。部署应使用checkpoint元数据中的config并保留对应代码版本。

本次的C组clean均衡策略与原C组“5任务randomized＋clean重点采样＋其他45任务回放”同时改变了数据组成和采样比例。对比结果只能回答两套数据策略总体上哪种更好。正式成功率需要将父30K、原重点训练模型和本模型放到同样的50任务、clean/randomized设置、种子、执行horizon与重置协议下做闭环评测。训练期验证FM loss不能替代任务成功率；两种训练脚本的各自最佳loss也不宜直接比较。