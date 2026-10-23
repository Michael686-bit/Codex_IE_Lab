# 本机 GPU 1 仿真评测环境

部署目录：`/home/lsy03/文档/ChatGPT/蚂蚁灵波具身大模型挑战赛/deployments/local-gpu1`

本环境用于后续全参数 BF16 30K 检查点评测。GPU 固定为本机物理 1 号 RTX 4090，UUID `GPU-9adb97dd-1c95-4957-aa93-4d8b55a0d438`；容器内显示为 `cuda:0`。模型和仿真均使用该卡。所有操作使用 `manage.py` 入口，避免直接使用复制来的旧脚本（部分旧脚本默认暴露全部 GPU）。

## 已完成验收

- CUDA、BF16 运算与全参数评测依赖导入通过。
- click_bell 的 clean 和 randomized 场景均完成原生专家轨迹，原生成功判定通过。
- 三路 320×240 RGB 相机和 14 维关节状态正常；模型输入由已有客户端/策略调整为 256×256。
- 容器内可读取 50 个任务的数据及标签、基座模型和父检查点。
- 父检查点权重及归一化 SHA256 与全参数训练配置匹配。
- 最终全参数 30K 已完成文件校验、GPU 1 加载和 click_bell clean/randomized 两回合闭环验收，两个回合均成功；验收容器已退出。

详细证据位于 `reports/deployment-acceptance.json` 及对应日志、输出图片。

## 固定依赖与资源

仿真镜像：`sha256:adee5219ad5464c2e84d635ccb174151b0dd9e2bc01a05e99d1117dfe3312e4d`。
模型镜像：`sha256:5eacc8bb2a81954789b82ea3ae6614ce0755fd1c1ea46fda2ac3925f1705e90a`。
仿真：PyTorch 2.4.1、SAPIEN 3.0.0b1、mplib 0.2.1、NumPy 1.26.4、warp-lang 1.12.0。
模型：PyTorch 2.8.0、Transformers 4.57.3、PEFT 0.15.2、safetensors 0.5.3。

代码、配置、缓存、报告和结果位于此独立目录。数据资产、基座模型和父权重复用项目已有文件，通过只读挂载提供给容器。没有下载或复制 30GB 仿真资产。仿真使用宿主 NVIDIA Vulkan/EGL ICD；关闭光追降噪器，保留原生物理、专家轨迹、任务成功判据。

远端参考主机为 HMY 4090 (`c@10.34.216.13`)；用户已授权读取并复制 `/home/c/LSY_doc/lingbo-fdp5k` 的评测代码、配置和资源清单。参考快照保存在 `reference-hmy-20261023/`。已核对并对齐全部 1561 个 RoboTwin 普通源码文件、26 个核心/恢复 Python 脚本，9 项核心依赖版本完全一致。评测配置只在镜像 ID 及来源 ID 字段存在差异；本机 runner 保留 GPU 隔离相关的标签、网络和协议哈希变更。远端恢复工具已保留，但不作为新评测默认入口。镜像 ID 不同，尚未做整个镜像文件系统逐字节比对。

已从 PRO 5000 只读确认 `fullbf16_adam8/clean50-parent30k-20261020` 的训练状态为 `complete`、`step=30000`，最终权重 SHA256 为 `deb0776094b5db963cd99d89cfdad48d41561572a2b2bef05a6335c52e349174`。用户已明确授权复制约 12GB 权重到本机并执行两回合 smoke；四文件 SHA256 校验与两回合 smoke 均已完成。环境对齐后的 GPU 1 场景复验通过。

## 操作

```bash
cd "/home/lsy03/文档/ChatGPT/蚂蚁灵波具身大模型挑战赛/deployments/local-gpu1"
python3 manage.py status
python3 manage.py scene
python3 manage.py model-check
```

接入已经完成的全参数 30K 检查点（参数替换为实际本地目录）：

```bash
python3 manage.py prepare30k --checkpoint /实际路径/step_030000
```

该操作要求 `metadata.json` 中 `step=30000`、`training_mode=all_original_weights_unfrozen`，校验归一化和参考动作 SHA256，复制推理所需的四个文件并固定权重哈希。训练状态和优化器不复制。LoRA 30K 与旧的 5K/8.5K 模型无法通过此入口。现有目标检查点及不同的固定评测配置不会被覆盖。

成功后生成以下两份配置，再依次运行：

```bash
python3 manage.py evaluate --config configs/local-gpu1-full30k-smoke.json
python3 manage.py evaluate --config configs/local-gpu1-full30k-500.json
```

smoke 为 click_bell × clean/randomized × 1 回合，共 2 回合；500 回合验证为 50 任务 × 2 场景 × 5 回合。500 回合启动前会检查同一权重的 smoke 已完成。这属于本地验证，不能当作比赛要求的 50×2×100 回合正式结果。默认 seed_group=4、reset seed=42、chunk/horizon=50、unseen 指令、32 spp、无降噪器，停止时间沿用配置的北京时间 2026-10-26 23:00。正式启动前按实际评测计划核对这些设置。

Ctrl+C 会请求保存进度并停止本次容器。相同配置再次执行可恢复已提交回合；耗尽重试次数的失败需要检查证据后处理。结果、视频和逐回合日志位于 `outputs/evaluation/`，网络 `lingbo-local-gpu1-internal` 不向宿主发布策略端口。首次运行要求 GPU 1 至少 21000 MiB 空闲，过程中保留 1024 MiB 显存和 25 GiB 磁盘。

## 最终验收结果

完成时间：北京时间 2026-10-23 14:15。四文件 SHA256 与 PRO 5000 源端一致，模型身份为 fullbf16 / step30000，完整权重 SHA256 为 `deb0776094b5db963cd99d89cfdad48d41561572a2b2bef05a6335c52e349174`。

| 场景 | 任务 | 种子 | 成功 | 策略调用 | 动作步数 |
|---|---|---|---|---|---|
| clean | click_bell | 500000 | 1/1 | 2 | 67 |
| randomized | click_bell | 500000 | 1/1 | 2 | 88 |

两种场景都是首次尝试完成。两次有效动作调用合计各约1秒。真实模型输出为50×14，加载/推理过程中PyTorch显存分配峰值13661 MiB，warmup约0.48秒。模型与仿真容器均通过Docker DeviceRequests固定到GPU1 UUID，GPU0已有服务始终保留。完成后本任务容器及SSH传输均退出，GPU1空闲24065 MiB。

跨GPU参考值：固定 `adjust_bottle/clean/episode5/frame73`、seed165 下，归一化内部动作张量（1×50×55）的最大绝对差为0.140625；此值在反归一化和映射到RoboTwin14维之前计算，不能解释为弧度或百分比。当前代码没有跨GPU容差阈值，因此不能据此认定两平台数值等价。两个闭环成功结果仅用于部署smoke，不能替代50任务完整评测。

查询完整结果：

```bash
python3 complete30k_acceptance.py status
```

一次性流水线已经正常结束。`reports/full30k-acceptance-status.json` 保留最终完成状态；阶段日志为 `full30k-transfer.log`、`full30k-import.log`、`full30k-smoke-launch.log`，宿主日志为 `full30k-pipeline.log`。完整验收报告为 `reports/deployment-acceptance.json`；视频、episode journal、动作日志和汇总保存在 `outputs/evaluation/full30k_gpu1_smoke/eval_fullbf16_30000/`。

500回合验证已于北京时间2026-10-23 14:18:06启动，后台服务为 `lingbo-local-gpu1-full30k-eval500.service`。模型身份与GPU1绑定已核实，首个任务为 `clean/adjust_bottle`，已产生实际策略动作。实时进度读取 `outputs/evaluation/full30k_gpu1_500/eval_fullbf16_30000/summary.json` 与 `status.json`；启动日志为 `reports/full30k-eval500-launch.log`，启动证据为 `reports/full30k-eval500-job.json`。

真实加载预检修复了一项部署遗漏：补齐了基座配套 `lingbotvla_cli.yaml` 的只读挂载。评测核心模型与任务成功判据未作修改。