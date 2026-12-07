# S1 20K 示教时实时预测

先在本机启动常驻模型并等待显示 `ready`，然后启动示教观察：

```bash
bash '/home/lsy03/文档/ChatGPT/S1  VLA 控制/run_s1_lingbot_20k_resident.sh' start
bash '/home/lsy03/文档/ChatGPT/S1  VLA 控制/run_s1_lingbot_20k_teach.sh'
```

常驻模型已在运行时无需重复启动。示教入口启动时校验常驻服务身份和就绪状态，服务未就绪会提示先启动，不会自动加载第二份模型。机器人保持原有操作方式，由现场人员自行示教或遥操作。关闭 RViz 窗口或在启动终端按 Ctrl+C 只结束显示，常驻模型继续运行。该入口读取机器人状态及相机，不切换示教模式，也不发送运动或夹爪命令。

查看常驻服务或在其他使用者结束后释放显存：

```bash
bash '/home/lsy03/文档/ChatGPT/S1  VLA 控制/run_s1_lingbot_20k_resident.sh' status
bash '/home/lsy03/文档/ChatGPT/S1  VLA 控制/run_s1_lingbot_20k_resident.sh' stop
```

常驻服务串行处理预测请求，若试教显示和控制程序同时调用，二者会排队并增加延迟。需要独立加载模型时，可给示教入口加 `--standalone`；独立模型会在关闭显示时释放。

默认通过与 `run_s1_lingbot_20k.sh execute` 相同的 S1 有线地址连接；两路相机和状态都走这条连接，也可显式使用无线：

```bash
bash '/home/lsy03/文档/ChatGPT/S1  VLA 控制/run_s1_lingbot_20k_teach.sh' --connection wifi
```

需要本机 ROS 2 Humble、S1 RViz 的 Python 环境、已启动的常驻服务以及 S1 有线或无线 SSH 凭据。首次启动常驻服务或使用 `--standalone` 时，需要本地 LingBot 容器镜像及至少 21000 MiB 空闲 GPU 显存；复用已加载的常驻模型不需要再预留一份。Python 路径可通过 `S1_RVIZ_PYTHON` 指定。已有 RViz 会话占用了相同 ROS domain 时，先关闭旧窗口或使用 `--domain-id` 指定其他域。只发布话题、运行 30 秒的排查命令：

```bash
bash '/home/lsy03/文档/ChatGPT/S1  VLA 控制/run_s1_lingbot_20k_teach.sh' --no-rviz --seconds 30
```

模型与 `run_s1_lingbot_20k.sh execute` 一样，固定为 S1 原生面包双教师 20K：输入为头左、左腕画面和左臂七关节加左夹爪开度；输出为 50 步、30 Hz 的左臂绝对角度和夹爪绝对开度。左腕画面在接收时旋转一次，不套用 G1 关节反号或夹爪比例换算。画面与反馈按源时间对齐，过期数据不会用于新预测。推理在本机隔离容器中运行。

- 绿色：实时测得的左臂法兰历史路径；机器人模型显示最新实测姿态。
- 蓝色：模型原始 50 步路径；粉色曲线为原始夹爪开度，保留越界值。
- 橙色：同一次观测下由 20K 控制器生成的平滑候选。它可能只保留预测的前一部分，也可能重定时至超过原预测的约 1.67 秒；夹爪图横轴覆盖原始预测和平滑候选各自的完整时长。图中显示保留步数、开度修正次数和两者时长。
- 灰色：观测已过期或机器人反馈不新鲜。图中给出模型输入年龄。

该规划器按静止起点生成候选；示教中机器人若正在运动，橙线仍只是静止起点假设下的数值对照。窗口中的 `ACCEPTED` 只代表软件轨迹判据，没有现场碰撞检查或真机执行结果。蓝线和橙线是预测，与绿色的历史轨迹不是逐时刻误差对比。

底层实时对齐与显示实现沿用 [S1 实时状态与模型预测 RViz](s1_rviz_live_prediction.md)。这个入口不保存逐帧预测日志；如需使用常驻模型离线读取已录示教并保存预测，可使用 `bash run_s1_lingbot_20k.sh check --resident --frame 120 --plot`。