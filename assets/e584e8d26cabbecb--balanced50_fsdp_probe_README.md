# 完整联合LoRA：双4090分片与CPU卸载容量试验

这些入口仅做2到5次优化器更新的短测试。不会启动30K正式训练，不会写入原rank16训练目录。原训练须保持paused。

## 入口

- `probe_balanced50_rank.py`：普通DDP，rank128/192/224。
- `probe_balanced50_fsdp.py`：原生PyTorch FSDP2全参数分片；可选`--cpu-offload`。
- `probe_balanced50_fsdp_lora_offload.py`：冻结参数保持GPU复制，仅可训练参数FSDP分片并CPU卸载，micro batch1。
- `probe_balanced50_fsdp_lora_batch.py`：同上，可设置micro batch1/2/4/8，自动调整累积以保持global batch16。

所有LoRA模块采用指定rank，alpha为rank的两倍；FP32主参数与普通torch.optim.AdamW，BF16 autocast，不使用8-bit优化器。CPU卸载入口中的AdamW计算和动量位于CPU。初始化是原动作侧LoRA30K父检查点＋新建适配器，并非从rank16的8159步继续。

## 已测结果

详见`reports/balanced50-fsdp/summary.json`及各运行子目录的result.json、manifest、phase和launcher.log。

- DDP rank192在构建DDP时OOM，rank128在第一次反向传播OOM；rank224此前也在构建DDP时OOM。
- FSDP2全参数分片rank128和192均完成两次更新，验证七组梯度、冻结参数一致性、适配器更新、FP32状态。
- 仅LoRA分片并CPU卸载：rank224的micro batch1、4、8都通过；batch4和8完成三次更新，且检查主参数与AdamW动量确实在CPU。
- 当前更保守的rank224测试配置为micro batch4、累积2。batch8虽通过三步，但GPU0显存余量低，不代表长训稳定。

## 复跑例子

在项目根目录执行，输出目录必须是新的：

```bash
PYTHONDONTWRITEBYTECODE=1 python3 scripts/probe_balanced50_fsdp.py launch \
  --gpus 0,1 --lora-rank 128 --steps 2 \
  --output reports/balanced50-fsdp/r128-gpu-new

PYTHONDONTWRITEBYTECODE=1 python3 scripts/probe_balanced50_fsdp_lora_batch.py launch \
  --gpus 0,1 --lora-rank 224 --micro-batch 4 --cpu-offload --steps 3 \
  --output reports/balanced50-fsdp/r224-cpu-b4-new
```

每卡需至少21000MiB空闲显存，GPU UUID与镜像ID经过核对。探针最多使用98%的CUDA allocator额度，以测试容量；此设置不是生产安全余量配置。容器最大96GiB内存、16核CPU、网络关闭。

当前试验尚未实现分片检查点保存/恢复、正式30K续训、长期稳定性和闭环评测验收。不能用短测通过或更高rank推断任务成功率提升。CPU-offload各batch保持global batch16，可比较传输次数对耗时的影响；不同rank、不同分片策略之间不能把全部速度差异归因于rank本身。