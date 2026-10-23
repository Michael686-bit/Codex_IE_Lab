# G1 牛奶放蓝箱：原始预训练 + 双4090完整联合 LoRA 20K

2026-10-22 用户已确认：完整联合 LoRA；左臂抓起桌上牛奶并放进蓝色箱子；等现有 500 回合评测结束后使用双4090开训。

## 固定实验

- 原始模型 `robbyant/lingbot-vla-v2-6b`，revision `11c703bf6a5c1f45b3b69168482da11fdbba53d7`。六个原始分片已逐一校验；不加载 RoboTwin 后训练权重或任何历史适配器。
- 五批 G1 原件与 LeRobot v3 数据保持只读；按既有审计规则划分 40 训练、9 验证、9 测试，排除1条存在裁剪的轨迹。有效50步窗口为4431/948/1008。最后一批专作测试，训练和调参阶段不读取其图像。
- 三路RGB（头左、左腕、右前辅助），256×256；当前左臂7关节+夹爪、任务文本。任务为 `Pick up the milk bottle from the table and place it into the blue bin.`
- 10Hz、chunk50。关节为相对当前测量状态的目标增量，夹爪为绝对宽度；统一55维的有效槽位0–6、28。损失只覆盖8维。归一化仅使用训练窗口，按预测步计算动作均值和标准差。SDK接受目标仍不等于实际执行轨迹。
- 七组可训练模块：语言、视觉、动作注意力、MoE路由专家、共享专家、路由器 LoRA rank16/alpha32，加上状态/动作输入输出投影全参数训练。原始大权重冻结；BF16计算，FP32可训练参数和AdamW状态。
- 双卡DDP，每卡micro4×累积2，global batch16；训练轨迹等概率，再在该轨迹中等概率抽取有效窗口。两卡共享全局采样流后分片，恢复保存两卡RNG。
- 20,000次正式优化器更新；warmup500后cosine到峰值10%。各组学习率见config.json。动作Flow Matching，不启用教师或辅助损失。
- 每500步验证全部948个验证窗口，使用固定随机数；同时预测每条验证轨迹首/中/末三个有效窗口，记录关节误差和完整夹爪开合曲线。选模依据全部验证窗口FM loss，物理误差单独报告。
- 保留最新两个恢复点、每5K阶段最优、全程最优和精确5K/10K/15K/20K。检查点包含适配器、完整优化器、各rank随机数/采样状态、映射、归一化和固定输入参考预测。

## 自动启动流程

`python3 -B -m lingbot_joint_g1.launch advance` 仅在全部条件满足时派发一次独立后台流程：

1. 现有评测status和summary均complete、100任务组、500正式回合、无缺口/待修复项；逐组journal身份与记录一致，500视频存在。派发后再次核对视频SHA。
2. 现有评测容器均已退出；物理GPU UUID匹配，两卡各至少21000MiB空闲，磁盘至少25GiB。
3. CPU数据检查和回归检查通过、实验身份一致，无停止标记、无既有流程。
4. 100步双卡GPU预检，核对零增量适配器预测一致、七组梯度及更新、冻结权重不变、完整验证集和检查点。
5. 新容器重载预检检查点，恢复优化器/RNG并比较参考预测。
6. 从原始预训练重新初始化，正式训练20K，预检更新不计入正式训练。
7. 重载正式20K检查点，然后对验证集选中的全程最优模型和原始预训练，在独立1008测试窗口上各评测一次。测试集不用于选模。

每阶段保留独立日志，代码快照和镜像ID固定；每次启动都重新校验数据和权重。失败或人为暂停会进入needs_attention，入口不会盲目重启、覆盖旧运行或清除停止标记。GPU预检是实际放行条件；CPU检查不代表GPU训练已通过。

现有原始模型常驻服务 `lingbot_vla_2_0-pretrain-service`（端口8092）也占GPU。当前启动器不会停止它或任何其他进程；如它仍占显存，会保持等待。是否允许在空闲时暂停并在训练结束后恢复，以本聊天用户后续回复为准。

## 运行与检查

在项目根目录执行：

```bash
python3 -B -m lingbot_joint_g1.launch check
python3 -B -m lingbot_joint_g1.launch advance
python3 -B -m lingbot_joint_g1.launch status
python3 -B -m lingbot_joint_g1.launch stop
```

`check`只读；`advance`写入等待状态，只有通过门槛才启动。`stop`只给本训练写入保存后暂停标记，不操作现有评测。

主要文件：`prepared/manifest.json`、`prepared/norm_stats.json`、`prepared/base_verified.json`、`cpu_check.json`、`readiness.json`、`control/last_check.json`、`control/pipeline.json`。正式产物位于 `runs/milk-joint20k-20261022`，预检使用独立的 `-preflight` 目录。

## 复用来源与边界

联合LoRA、双卡训练及保留策略从比赛项目已经完成30K的`balanced50_ddp`实现独立复制后适配；五批数据审计复用`pi05_deploy/scripts/milk_expert/data.py`；G1映射沿用已验收入口。CPU回归覆盖窗口边界、数据隔离、DDP分片/恢复、评测完成门槛和模型保留，真实CPU数据检查覆盖49条训练/验证轨迹的147个窗口。

本任务只训练和离线评测，不连接机器人或启动运动。离线动作误差不是抓取成功率，真机闭环验证另行进行。

## 2026-10-22 资源安排更新

用户随后要求现在只用物理GPU1，GPU0给其他工作，21:00后空闲时再恢复双卡。本目录正式运行已在509步保存暂停，保留作历史与回退。后续当前运行请查 `lingbot_joint_g1_flex/control/pipeline.json` 及该目录README；不要恢复本目录旧双卡控制器。