# 双4090定向整体网络LoRA

从已核验的30k LoRA继续：保留旧rank8动作LoRA为冻结分支，新增语言/视觉/动作注意力LoRA，以及MoE路由/共享专家和路由器LoRA；状态/动作投影更新。默认命令只检查，不会停止其他GPU服务。

在项目根目录执行。依赖现成Docker镜像 lingbo-competition-model-train:be969b8；下载使用宿主机python3/curl，其余使用镜像依赖。

## 检查

    bash scripts/targeted_lora.sh check
    bash scripts/targeted_lora.sh selftest

缺少随机化数据时check会提示formal_data_ready=false。每张训练GPU要求至少21000MiB空闲显存。

## 下载与准备

    bash scripts/targeted_lora.sh download
    bash scripts/targeted_lora.sh prepare

默认官方端点；网络需要时显式指定：

    bash scripts/targeted_lora.sh download --endpoint https://hf-mirror.com --interface wlp7s0

下载固定版本5个目标任务各100个原始HDF5和seen指令，通过ZIP字节范围读取并校验CRC/SHA，重复下载复用校验通过的文件。位置data/targeted_lora_randomized/。prepare生成reports/targeted-lora-randomized-manifest.json，每任务90训练/10验证，并将已有clean验证episode编号排除出随机化训练。图像通道和state[t]→action[t+1]沿用现有转换约定。建议人工抽查演示质量。

## 双卡预检

两张卡均空闲后：

    bash scripts/targeted_lora.sh preflight --gpus 0,1 --run-name preflight-full
    bash scripts/targeted_lora.sh verify --gpus 0,1 --run-name preflight-full

默认100步，验证30k继承、零初始化动作一致性、梯度、冻结参数、两卡同步及完整检查点。通过后记录与配置、数据和卡数匹配的凭据。verify独立重建模型、恢复优化器和随机状态，并核对参考动作。

随机化数据未下载时，可只跑隔离诊断：

    bash scripts/targeted_lora.sh preflight --gpus 1 --run-name diagnostic-clean --clean-only --steps 2 --micro-batch 1 --accum 1 --quick-validation
    bash scripts/targeted_lora.sh verify --gpus 1 --run-name diagnostic-clean --clean-only --micro-batch 1 --accum 1 --quick-validation

此诊断不能替代正式双卡完整数据预检。

## 正式训练

    bash scripts/targeted_lora.sh train --gpus 0,1 --run-name targeted-v1

默认1000步、每卡batch4、累积2次、全局batch16、BF16、rank=16/16/16、alpha=2×rank。采样目标randomized 50%、目标clean 25%、其余45任务clean 25%。配置位于configs/targeted-full-lora.json。配置/数据/代码或world size变动后需重新预检；正式训练不会自动降级为clean-only。

## 查看、暂停和继续

    bash scripts/targeted_lora.sh status --run-name targeted-v1
    bash scripts/targeted_lora.sh stop --run-name targeted-v1
    bash scripts/targeted_lora.sh resume --gpus 0,1 --run-name targeted-v1
    bash scripts/targeted_lora.sh verify --gpus 0,1 --run-name targeted-v1

stop在当前更新结束后保存并暂停；前台Ctrl+C也发送此请求。强制结束只能恢复到最近已提交检查点。恢复要求相同配置、数据、代码和world size，恢复优化器、各rank的torch/CUDA/NumPy/Python随机状态及采样器。

输出在outputs/targeted_full_lora/<run-name>/，含日志、metrics.jsonl、status.json、latest.json及checkpoints/。临时检查点完成后原子提交，未完成目录不会成为latest。首轮保留所有检查点，保存前要求至少8GiB磁盘余量。

每250步验证并保存。留出动作损失不是仿真成功率；正式选模仍需固定种子的闭环评测。

## 候选加载

保存格式是30k父模型＋新增LoRA＋投影，不是原server可直接读取的HF目录。评测适配器可调用 targeted_lora.model.load_candidate(config, checkpoint, device) 重建候选。每个检查点保存固定观测/噪声下的参考动作，verify会校验独立重建一致性。

GPU0的G1服务必须由使用者安排释放显存后才能跑双卡预检。脚本不会终止该服务。单卡检查不代表双卡训练已经验收。

## 本次实现校验

7项CPU测试通过（含双进程梯度一致性）、真实30k零初始化动作误差0、单卡两步训练通过、初始化期间暂停保存及独立重载通过。正式1000步训练和双卡真实模型预检由使用者执行。详细记录见 reports/targeted-lora-script-validation.json。

## 30K训练与每10K保留

30K配置为 configs/targeted-full-lora-30k.json，表示在父模型30K基础上新增30K更新。
每500步验证和保存，保留最近2个恢复点、各10K阶段最优、全程最优以及10K/20K/30K整点模型。
最优依据固定留出集动作损失的加权值（randomized目标50%/clean目标25%/回放25%），优先要求回放损失不超过父模型基线的1.1倍。
若某阶段没有通过回放约束的模型，仍保留该阶段损失最优者，但明确标注 replay_guard_passed=false。
best_010000.json、best_020000.json、best_030000.json 指向各阶段最优；best_global.json 指向全程最优。
milestone_010000.json等保留整点模型，selection.json保存选择依据。
这不等同于闭环成功率最优，后续使用保留模型做配对仿真对比。