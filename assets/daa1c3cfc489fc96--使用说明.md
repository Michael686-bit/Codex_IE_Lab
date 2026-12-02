# FLORA 在 Pro5000 上的标注入口

本目录提供动作切分和动作描述两阶段离线标注。模型推理不控制机器人。项目代码与权重遵循 NVIDIA 的非商业研究和评估许可证；商用前必须取得相应授权。

## 环境与精度

- 主机：`catl@10.34.216.18`，RTX PRO 5000 Blackwell，约 48 GiB 显存。
- 官方源码参考：`upstream_reference/`，Git 提交 `d8b755ec9a990418b1f31c7f48c75341c7229ea6`。运行入口使用 `/home/catl/flora_s1_smoke_20261109/Flora` 的相同源码及其隔离 Python 环境。
- 切分默认尝试官方 BF16 基座、FP32 LoRA 与 GDN；描述使用非官方的 bitsandbytes NF4 量化，保留视觉、输出头和 GDN 等模块的精度。量化与原版的标注质量尚未经过系统对照；必须人工审核。
- 此入口覆盖 TempSeg 和 Captioner；Flora-Rewarder 不在此入口中。官方默认环境以 H100 80 GB 验证，48 GB 配置属于适配尝试。
- 模型从 `/media/catl/D/flora_s1_smoke_20261109/models` 离线加载，模型不完整或校验标记缺失时拒绝运行。首次加载需核对大文件完整性，可能花费数分钟。

## 测试现有视频

```bash
B=/media/catl/D/flora_s1_smoke_20261109
"$B/deployment_20261113/run_flora.sh" \
  "$B/data/jobs.jsonl" \
  "$B/deployment_20261113/my_first_run" 1
```

默认切分精度为 BF16。如果显存不足，可在命令前设置 `FLORA_SEGMENT_MODE=nf4` 尝试量化切分，并选择新的输出目录；结果会记录实际精度。

输出目录必须不存在，避免覆盖。三个阶段的日志分别为 `validate.log`、`segment.log`、`caption.log`；`status.txt` 记录最后阶段与退出码；`summary.json` 和以视频 ID 命名的 JSON 是结果。

## 标注自己的视频

准备一个 JSONL 文件，每行一条任务，路径可写绝对路径，也可以相对于 JSONL 文件所在目录。三路摄像头的时间戳、帧数和帧率须同步；夹爪机器人可从 `yam` 配置开始尝试。

```json
{"id":"episode_001","video":"/absolute/path/main.mp4","left_wrist":"/absolute/path/left_wrist.mp4","right_wrist":"/absolute/path/right_wrist.mp4","profile":"yam"}
```

每个输入视频最长 120 秒，大小不超过 256 MiB，帧率至少 4 FPS，分辨率每边不超过 4096 像素。更长的视频需要事先按任务边界处理，拆分后的时间戳要换算回原始时间线。不得覆盖原视频。仅有主视角时可省略两个腕部视频字段。

运行时把示例命令中的 `jobs.jsonl` 替换成自己的任务文件，并指定一个全新的输出目录；最后一个参数是本次处理的最大任务数，默认为 1。输出动作描述目前为英文。自动标注、重叠区间和成功判断都需要结合原视频复核，不能将结果直接当作机器人运动指令或未经审核的训练真值。