# G1 双臂 RViz 仿真

这个包提供离线运动学可视化：腰部/升降机构 5 个关节、头部 2 个关节和左右臂各 7 个关节由滑块控制，`robot_state_publisher` 发布 TF，RViz2 显示机器人和两个末端坐标轴。仿真只发布 ROS 话题，不连接 Galbot SDK，也不发送真机运动命令。

## 1. 构建

```bash
cd "/home/lsy03/文档/ChatGPT/VLA G1 项目"
source /opt/ros/humble/setup.bash
colcon build --symlink-install --packages-select g1_rviz_sim
source install/setup.bash
```

## 2. 先用内置模型验证链路

```bash
source /opt/ros/humble/setup.bash
source install/setup.bash
ros2 launch g1_rviz_sim display.launch.py
```

此模式使用包内的可移植几何模型，确保即使没有厂商网格，也能先验证 21 个关节、TF 和 RViz 配置。

## 3. 使用本机的银河 G1 网格模型

当前机器已有 SynthNova 资源包中的真实 `galbot_one_golf.urdf`。启动时把它传给 launch：

```bash
source /opt/ros/humble/setup.bash
source install/setup.bash
ros2 launch g1_rviz_sim display.launch.py \
  urdf_path:=/home/lsy03/Lsy03_document/仿真软件/extracted/synthnova_delivery_20260801/delivery_dir/synthnova_delivery/sythnova_assets/robots/galbot_one_golf/urdf/galbot_one_golf.urdf
```

也可以先设置环境变量，之后省略参数：

```bash
export G1_URDF_PATH=/home/lsy03/Lsy03_document/仿真软件/extracted/synthnova_delivery_20260801/delivery_dir/synthnova_delivery/sythnova_assets/robots/galbot_one_golf/urdf/galbot_one_golf.urdf
ros2 launch g1_rviz_sim display.launch.py
```

启动器会把 G1 的网格引用解析为本地 `file://` URI，把夹爪关节固定在 URDF 零位，并保留真实模型中的 `leg_joint1~5`、`head_joint1~2` 和双臂 14 个关节，因此会生成 21 个滑块。当前供应商 URDF 中的 `torso_joint` 是固定连接；这里的腰部控制对应其实际下方的五关节升降机构。

头部滑块就是 `head_joint1` 和 `head_joint2`，角度单位为弧度；启动后可在 `joint_state_publisher_gui` 窗口中拖动它们观察头部姿态变化。

## 4. 可观察的话题

```bash
ros2 topic echo /joint_states
ros2 topic echo /g1/left_ee_pose
ros2 topic echo /g1/right_ee_pose
ros2 run tf2_tools view_frames
```

RViz 中的两个末端坐标轴分别对应：

- `left_arm_end_effector_mount_link`
- `right_arm_end_effector_mount_link`

ROS 关节角使用弧度；滑块的上下限来自 G1 双臂关节的 URDF 限位。第一版的 RViz RobotModel 使用 visual geometry，碰撞检测和动力学仿真留到后续 MoveIt/Gazebo 阶段。

## 5. 实时姿态与 action chunk（2026-10-22）

入口为 `run_action_view.sh`，直接使用本机 ROS 2 Humble，不需要重新 colcon 构建。与上面的滑块演示入口不同，这个入口读取 `run_smooth.sh` 的 `events.jsonl`，用当前部署 URDF 的运动学和已有厂商网格显示反馈姿态。`live`/`replay` 模式不导入 Galbot SDK，仅读取日志。独立连接真机的 `state` 模式见第 6 节。各模式均不提供运动按钮。

### 先回放已经有的运动日志

```bash
bash '/home/lsy03/文档/ChatGPT/VLA G1 项目/g1_rviz_sim/run_action_view.sh' replay \
  --events '/home/lsy03/文档/ChatGPT/VLA G1 项目/lerobot_runs/model_20261019_205946_797711/events.jsonl'
```

可加 `--speed 0.5` 半速回放。时间按照日志的 monotonic 时间推进；回放结束后显示 `REPLAY FINISHED`，保留最后画面。Ctrl+C 关闭本次启动的显示进程。

### 实时跟随下一次运行

先在独立终端启动：

```bash
bash '/home/lsy03/文档/ChatGPT/VLA G1 项目/g1_rviz_sim/run_action_view.sh' live
```

它会等待启动之后新建的 smooth 运行日志，不会把旧的运行自动当成当前机器人。随后在另一终端启动已有 `run_smooth.sh` 流程。若只验证模型方向、不希望运动，可运行现有只读入口：

```bash
bash '/home/lsy03/文档/ChatGPT/VLA G1 项目/lingbot_pretrain_g1/run_smooth.sh' preview --seconds 15
```

机器人运动仍由原执行终端和原控制逻辑管理。可视化窗口退出不会停止或改变机器人运动；停止机器人须使用原控制终端。若原流程的状态或模型就绪检查不通过，显示程序不会绕过它。

也可以跟随明确指定的本次日志：

```bash
bash '/home/lsy03/文档/ChatGPT/VLA G1 项目/g1_rviz_sim/run_action_view.sh' live \
  --events '/绝对路径/本次运行/events.jsonl'
```

同一显示实例绑定一轮运行，下一轮重新启动显示命令。实时模式要求日志来自本机同一次开机；跨机器或历史日志使用 replay。

### 图例与坐标

| 显示 | 含义 |
|---|---|
| G1 模型 | 21 个关节的反馈姿态；不是下发目标 |
| 蓝线、蓝点及沿线箭头 | 最新接纳的完整 action chunk，经现有适配器输出的绝对关节角逐点 FK；按预测顺序连接，不表示已执行 |
| 粉色箭头 | 当前实测末端到最新 action[0] 的方向，旁边给出 base_link 下的 X/Y/Z 位移（毫米） |
| 黄色球 | 经过控制边界处理的首个关节目标所对应的末端位置 |
| 橙色粗线 | 最新成功发布窗口的实际参考采样点，约 100 ms，10 ms 采样；preview 时明确标为未下发 |
| 橙色细线 | 近期发布时刻的参考位置历史；不等于机器人实测轨迹 |
| 绿色线 | 实测末端历史轨迹 |
| RGB 坐标轴 | 红 X、绿 Y、蓝 Z；显示当前及预测首尾的末端安装坐标系，帮助看转腕 |
| 状态文字 | LIVE/REPLAY、反馈年龄、完整/缺失全身数据、预测年龄、request ID、失效记录数量 |

固定坐标为部署 URDF 的 `base_link`，位置单位米，关节单位弧度。末端取 `left_arm_end_effector_mount_link`，不是经标定的两指中心/TCP。若需精确显示指尖到牛奶的距离，需提供夹爪 TCP 偏移以及牛奶在同一坐标系内的位置。

当前控制策略仍是每个新 chunk 只取 action[0]，重新规划平滑参考。蓝色整段预测与橙色已下发窗口应当分别解读；25 点预测没有经过验证的时间间隔，因此界面只显示点的顺序，不换算成未来多少秒。箭头使用实际位移，不放大。

### 数据新鲜度及限制

- 界面以约 20 Hz 读取追加日志，频率不代表 SDK 反馈实际更新率。模型路径仅随新预测更新。
- 同一源时间戳重复不会刷新新鲜度。反馈超出配置阈值（目前 300 ms）或发生反馈异常时显示红色 `STALE`；旧模型路径变灰。最后模型姿态保留用于排查，不能当作实时姿态。
- 新日志的 `continuous_feedback` 增加 `joint_positions`；`smooth_command`/`smooth_preview` 增加 `command_samples`。这些字段复用已有反馈和已生成参考，不新增 SDK 客户端或控制接口。
- 旧日志缺少全身关节时，明确显示 `PARTIAL / UNKNOWN`，身体和右臂零位仅是占位。旧日志没有采样窗口时，仅显示橙色参考历史，不伪造完整下发窗口。
- 底盘在 base_link 中固定；不包含底盘里程计。2026-10-23 起已接入原厂双夹爪，模型开度随反馈宽度更新；缺少某侧宽度时明确提示，并使用 50 mm 显示占位。当前只可视化左臂策略的动作路径。
- 界面未加入桌面/牛奶检测、碰撞检测或动力学仿真。它能帮助判断动作几何方向，不自动判断动作能否成功抓取。
- 默认 `ROS_DOMAIN_ID=77`、`ROS_LOCALHOST_ONLY=1`，显示话题为 `/g1_view/joint_states`、`/g1_view/markers`、`/g1_view/status`。若同时开多个显示实例，分别指定不同 `--domain-id`。
- 可以用 `--urdf` 和 `--mesh-root` 指定模型与网格目录。默认从 `teleoperation/limits/galbot_one_golf.urdf` 读取实际运动学，只从原厂资源读取网格；不静默退回简化演示模型。

### 验证

2026-10-22 已通过 9 项数据/FK/时间戳测试、60 项受影响控制回归测试；本机 RViz 成功加载模型并回放历史运行，ROS 消息检查确认 25 个预测点及 21 个显示关节、无无效记录。另以合成的实时追加日志验证完整 21 关节、11 点参考窗口与重复源时间戳触发 STALE。以上均未连接机器人或发送运动命令；真机实时联调仍需机器人反馈恢复后验证。

测试入口：

```bash
cd '/home/lsy03/文档/ChatGPT/VLA G1 项目'
source /opt/ros/humble/setup.bash
PYTHONPATH="$PWD/g1_rviz_sim:$PWD:$PYTHONPATH" python3 -B -m unittest discover -s g1_rviz_sim/test -v
PYTHONPATH="$PWD/g1_rviz_sim:$PWD:$PYTHONPATH" ROS_DOMAIN_ID=78 ROS_LOCALHOST_ONLY=1 python3 -B g1_rviz_sim/test/smoke_live.py
```

RViz 的显示机制可参照 [ROS 官方 Marker 文档](https://github.com/ros2/ros2_documentation/blob/rolling/source/Developer-Tools/Visualization/RViz/Marker-Display-types/Marker-Display-types.rst)。

## 6. 独立读取真机全身姿态（2026-10-23）

无需启动模型或控制程序，直接运行：

```bash
bash '/home/lsy03/文档/ChatGPT/VLA G1 项目/g1_rviz_sim/run_action_view.sh' state
```

`state` 模式通过有线 SSH 在 G1 本机建立一个只读 SDK 状态客户端，以约 20 Hz 读取完整 21 个关节：升降机构 5 轴、头部 2 轴、左臂 7 轴、右臂 7 轴。先测量 PC 与机器人时钟偏差，再依据源时间戳计算反馈年龄；重复源时间戳不刷新状态新鲜度。左右夹爪宽度以毫米显示，原厂夹爪连杆按反馈宽度更新，底盘无里程计更新。

SDK 仅调用初始化、状态读取与客户端资源清理接口，不发布目标、不切换控制器。退出 RViz 或在启动终端 Ctrl+C，会结束本次显示与本次只读状态客户端。状态日志写入 `lerobot_runs/state_日期_时间_PID/events.jsonl`。

如果已启动本次策略运行，可以把同一次开机、同一轮运行的模型动作日志叠加到实时全身姿态上：

```bash
bash '/home/lsy03/文档/ChatGPT/VLA G1 项目/g1_rviz_sim/run_action_view.sh' state \
  --action-events '/绝对路径/本次策略运行/events.jsonl'
```

该模式的姿态来自独立真机状态流，仅从策略日志取预测与参考轨迹，不使用策略日志里的姿态覆盖全身测量值。未指定动作日志时显示 `State only: no policy chunk attached`，不绘制任何新的预测折线。`live` 和 `replay` 仍维持原先的纯日志读取方式。

2026-10-23 已在 G1 上验证：短时会话取得 409 次完整全身采样、400 次源时间戳更新，其中 1 次反馈年龄超过 300 ms；关闭时客户端清理确认。ROS 显示端连续 6 秒取得 120 条诊断，均显示完整实测 21 关节、反馈新鲜。12 项离线测试及合成实时流验证通过。没有发送运动指令。

## 7. 原厂双夹爪与任务示意演示（2026-10-23）

显示模型现在由部署 URDF 的全身机构加上原厂 `galbot_gripper1` 的左右夹爪构成，包含 18 个新增 link、2 个主动关节和 10 个 mimic 联动关节。全身关节坐标和限位保持来自部署 URDF。夹爪使用原厂 OBJ 网格、安装方向及连杆参数。

SDK 返回的是两指开度（米），URDF 使用连杆转角（弧度）。显示端按原厂几何关系换算：

```text
width_m = 0.0391 + 0.09 * sin(1.2465 - q_rad)
```

该关系使用 26 mm 内连杆轴偏移、45 mm 连杆长度，以及 OBJ 指套内侧面偏移。已通过正向运动学验证左右夹爪在 0/20/50/100 mm 输入下的两指内侧间距。它只服务于显示，不是电机控制标定。未知侧夹爪开度显示为 50 mm 并明确提示 unknown。

实时查看双夹爪仍使用：

```bash
bash '/home/lsy03/文档/ChatGPT/VLA G1 项目/g1_rviz_sim/run_action_view.sh' state
```

### 播放“抓牛奶放入蓝箱”示意任务

```bash
bash '/home/lsy03/文档/ChatGPT/VLA G1 项目/g1_rviz_sim/run_action_view.sh' demo --loop
```

不加 `--loop` 时播完停留在完成画面；可用 `--speed 0.5` 半速播放。关闭该窗口结束演示。

每轮约 30 秒，循环间隔另有 3 秒。阶段为：双爪张开、左手接近牛奶、左爪闭合、提起、移到蓝箱、降低、张开放置、退回。右臂在旁保持，右爪在开场展示开合。场景有桌面、牛奶纸盒和蓝色浅箱。

**演示是预设任务动画。** 机械臂关节通过部署 URDF 的逆运动学计算，纸盒在夹持阶段随末端运动，释放后按动画落入箱内。界面标注 `VISUAL DEMO / Scripted`；橙线是预设 TCP 路径，不是 VLA 预测。该入口没有机器人或模型连接，没有碰撞接触仿真，也不表示已完成真机抓取验证。

演示默认使用 ROS domain 79，实时显示默认使用 77，可同时打开。窗口标题分别含 `G1_milk_demo` 与 `G1_state`，避免混淆。

本次验证：18 项离线测试通过；实机只读显示已确认双夹爪及 21 个全身关节。演示实际播放到 DONE，ROS 检查确认 23 个发布关节（21 个全身 + 2 个夹爪主关节），双侧 12 个可动夹爪 link 的 TF 均正常，任务物体最后位于箱底。截图保存在 `reports/g1_grippers_demo_20261023/`。

## RViz 与模型 GPU 分离（2026-10-23）

`run_action_view.sh` 的 state、demo、live、replay 模式现在只给 RViz 子进程设置 NVIDIA PRIME OpenGL 渲染变量，选择本机 GPU 1 对应的 `NVIDIA-G0` 提供者。模型继续使用 GPU 0，命令用法不变。提供者不存在时拒绝启动 RViz，避免静默回落至 GPU 0；`--no-rviz` 不要求图形提供者。这里的 NVIDIA-G0 是显示提供者名称，不是 nvidia-smi 的 GPU 0。该映射需在更换显卡或显示配置后重新核验。

此默认配置仅适用于本项目 `run_action_view.sh`；其他独立启动的 RViz 不会自动继承。使用 OpenGL 渲染选择，不依赖 CUDA_VISIBLE_DEVICES。

## 2026-10-27 首动作与牛奶微调模型日志兼容

`live`/`replay`现同时支持 `smooth_start` 和 `continuous_start`。首动作流程的 `inference` 记录提供完整action chunk，`command`/`preview`提供实测起点和受限目标，`continuous_report`标记运行结束。支持2K/20K的50点预测，模型名和当前日志的时效配置显示在窗口中。

牛奶专用入口：`g1_milk_joint_deploy/run_rviz.sh 2k` 或 `20k`。先启动显示器，再启动对应策略运行；亦可用 `--events` 指定已开始的本轮日志。显示器不会自行启动模型推理或机器人运动。通用入口可加 `--model-step 2000` 或 `20000` 筛选模型，错误模型日志会被拒绝。

## 夹爪 action chunk 开度图（2026-10-27）

`/g1_view/markers` 新增 `gripper_action_curve` 命名空间，在机器人旁绘制开度/预测步序图。使用每步action[7]的绝对米值乘1000，保留原始预测并显示当前实测开度参考线。首步黄色、末步橙色，过期曲线灰色；状态话题增加`gripper_curve`数值用于核对。实测机器人夹爪网格仍跟随反馈，不改成预测姿态。