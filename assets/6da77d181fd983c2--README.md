# 面包：全参数 FM＋双教师蒸馏

目标服务器：catl@10.34.216.18（RTX PRO 5000 Blackwell，48 GB）。
独立远端目录：/home/catl/vla-g1-migration/bread_full_aux_20261113/。
状态：用户已明确选择 FM＋双教师蒸馏、不加轨迹约束，并授权上传程序和教师特征缓存。正式训练已启动；最新启动快照见 ../reports/pro5000_bread_full_aux_20261113/训练启动记录.md，实时状态以服务器control/pipeline_status.json和runs中的status.json为准。

从原始 robbyant/lingbot-vla-v2-6b 固定 revision 初始化学生全参数，不从旧 15.5K 模型续训。
配方为 masked FM＋当前/未来深度特征蒸馏＋当前/未来视频特征蒸馏。trajectory_enabled=false，不计算或加入轨迹约束训练项。验证阶段继续记录动作误差和轨迹诊断指标。
原 51 条面包示教保持 35/8/8 划分，当前四路 RGB、8维状态、50步动作，10 Hz；教师仅监督头部视角，未来为 t+49。
学生不输入未来图像；无效未来目标仅屏蔽相应蒸馏项，不改变动作窗口。蒸馏分母按完整梯度累积更新的有效样本数计算。
BF16 前反向，CPU FP32 主权重保留小更新，AdamW8bit 优化器状态；主权重纳入 checkpoint。
micro-batch 4 × 累积 4，有效 batch 16，计划 20,000 次更新。每500步完整验证和保存；保留最近、阶段/全程最优和5,000步整数节点。

程序入口为 launch.py；pipeline.py 依次运行 CPU 测试、教师特征准备/校验、100步优化器一致性与恢复测试、32步全模型预检、独立恢复下一步一致性验证，然后才从原始预训练重新初始化正式训练。
每阶段容器离线运行，源数据与原权重只读挂载。正式模型保存在远端 runs/，进度在 control/pipeline_status.json。
训练结束后校验最优与最终检查点的权重、训练状态和参考输出 SHA-256，生成 control/results.json 和 control/训练完成报告.md。

本地既有教师缓存为 /mnt/data/robot_archives/a800_allinone_20261109/preparation/bread/teacher/，约7.3 GiB，可在授权后复制并重核哈希；也可只上传程序后在服务器重新提取。
公共 MoGe2 固定版本权重已由 Pro 5000 直接从 Hugging Face 下载且 SHA-256 匹配。重新提取还需公开 utils3d 固定版本依赖。
正式训练与GPU预检未执行，不声明显存适配、恢复或模型效果已经通过。

用户已要求每5K区间最佳checkpoint归档到Pro5000机械硬盘：/media/catl/D/robot_archives/bread_full_aux_20261113/。归档包含FP32主权重和优化器，逐文件校验后原子发布。