# G1 面包双教师 13K / 15K 离线比较

完成时间：2026-11-24。此目录包含实际运行本地 13K、15K 权重得到的验证样本预测、图表和统计；没有连接机器人或下发运动命令。临时推理服务完成后均已停止。

## 对比方法

- 从两个导出的共同 manifest 中，选取来自三个不同采集会话的三个 validation 窗口：`[1,915,4,"episode_000006"]`、`[8,58,0,"episode_000001"]`、`[11,4802,30,"episode_000033"]`。
- 依原数据集中的 LeRobot 读取逻辑提取当前四路图像、当前状态和后续 50 个数据集 action 示教目标；校验对应数据与视频文件的 SHA-256。图像通过 PyAV 解码后编码为质量 95 的 JPEG，供既有推理服务读取。
- 每个模型对同一组图像、状态和语言任务进行预测，使用固定噪声种子 165；10 Hz、50 个动作点，对应相对时刻 0.0–4.9 s。左臂 7 个关节的值为绝对角度 rad，夹爪为绝对开度 mm。
- `old_1104` 上每个模型各重复预测一次，输出逐数值完全一致；另外两个样本各只推理一次。
- 黑色虚线是数据集 action 中的示教目标，蓝色和橙色是未经过平滑或限幅的离线模型预测；不是实际执行或实测跟踪结果。

## 结果

三个样本、每样本 50 点，7 个关节和全部采样点共同平均的示教目标 MAE：13K 为 0.082965 rad，15K 为 0.082940 rad；夹爪 MAE 分别为 17.701 mm 和 17.620 mm。这只是这三个窗口的结果，不代表完整验证集，也不能直接推断实机成功率。

各关节和夹爪的单独 MAE、模型之间平均与最大绝对差见 `joint_metrics.csv`。以样本 C 为例，夹爪预测和示教目标首次低于 50 mm 的时刻分别为 1.4 s 和 2.1 s；这说明该离线窗口存在约 0.7 s 的阈值时刻差异，并非机器人实际夹持动作的测量。

## 图片和原始数据

- `joint_curves_old_1104.png`、`joint_curves_new_1114.png`、`joint_curves_new_1117.png`：三个样本的 7 关节及夹爪曲线。
- `model_difference_curves.png`：逐时刻 15K 减 13K 的预测差。
- `joint_mae_overview.png`：三个窗口的分关节示教目标误差。
- `predictions_step13000.json`、`predictions_step15000.json`：输出、初始状态、示教目标和推理时间。
- `summary_metrics.json`、`joint_metrics.csv`：统计结果。
- `prepare_validation.py`、`predict_validation.py`、`plot_results.py`：数据准备、离线预测和绘图代码；图像与输入散列记录在 `validation_fixtures/`。

## 训练损失记录

本机现有三个同一训练标识的导出记录保存了离散验证综合分数：8.5K 为 1.514234，13K 为 1.506568，15K 为 1.508047。分数见 `available_validation_score_points.png`，其纵轴局部放大。13K 是 10K–15K 区间的最低验证分数；这不是训练 loss 曲线。

本机项目及相关归档中未找到训练标识 `b983a8001d8ac34627cc0b74bfa859cdd3331ca33a5fe9f74d8120aabc8a71e6` 对应的逐步 metrics.jsonl 或 TensorBoard 日志；此前找到的 `curve_data_20261116/metrics.jsonl` 属于另一轮 Pro 5000 训练，不能作为本次 A800 训练的曲线。需要从 A800 的原训练输出目录取得匹配本次标识的指标日志，才能绘制总 loss、flow matching 和深度/视频教师等实际记录的分项。