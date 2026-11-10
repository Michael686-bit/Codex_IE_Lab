# G1：A800 一体训练镜像

**镜像和导出包已完成。** 单个 Docker 镜像内含本次牛奶、面包处理后的训练／验证／测试数据、LingBot-VLA 2.0 6B 原始权重与网络架构、四种全参数训练代码，以及两任务的 L1 教师缓存和 L2 训练／验证点图。A800 上只需挂载持久化输出目录。

- 镜像名称：`g1-lingbot-a800:allinone-20261109-v1`
- 压缩 Docker 归档：[g1_lingbot_a800_allinone_20261109.tar.gz](/mnt/data/robot_archives/a800_allinone_20261109/delivery/g1_lingbot_a800_allinone_20261109.tar.gz)，52.772 GiB
- [归档 SHA-256](/mnt/data/robot_archives/a800_allinone_20261109/delivery/g1_lingbot_a800_allinone_20261109.tar.gz.sha256)
- [A800 分步使用说明](/mnt/data/robot_archives/a800_allinone_20261109/delivery/A800使用说明.md)
- [宿主机启动脚本](/mnt/data/robot_archives/a800_allinone_20261109/delivery/run_a800.sh)
- [镜像信息及检查结果](/mnt/data/robot_archives/a800_allinone_20261109/delivery/IMAGE_INFO.json)
- [本项目交付记录](all_in_one/DELIVERY.json)

四种配方分别为 `fm`、`fm_trajectory`、`l1_aux`、`l2_point`；均为学生全参数微调，全局 batch 可选256或1024。牛奶和面包分别训练，L1/L2的教师目标为冻结的离线特征。

完成的检查包括618个镜像内文件的完整SHA-256、8项CPU回归、48组配置生成和16组真实数据读取，以及归档gzip完整性和SHA-256。镜像在目标A800上的八卡前后向、实际显存与梯度、检查点恢复尚未实测。自动验证集评估和最优检查点选择尚未接入。

镜像包含选定的已处理训练数据；原始多传感器采集巨包和历史训练检查点没有放入。L2教师特征与点图缓存用于训练／验证，测试集点图尚未内置，后续测试L2时还需准备。

前版分包方案与原始说明保留在 `_history/` 和原有小脚本压缩包中；当前应使用上面的一体镜像说明。