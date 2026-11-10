# 实现依据与证据边界（2026-11-06）

## G1 迁移依据

源项目 `/home/lsy03/文档/ChatGPT/VLA G1 项目`，本次只读，未改动。

- 当前采集链路：`teleoperation/run_capture_left_bread.sh → capture_pilot.py → run_dual_arm_capture.sh → dual_arm_capture.py → dual_arm_direct.py`。
- `teleoperation/teleop_input.py` 的独立输入线程及按键边沿保留思路；`left_arm_button.py` 的左键索引4/释放稳定30ms；`emergency_stop.py` 的 STOP=-1 先处理原则。
- `dual_arm_direct_profile.json` 的左右绝对1:1映射不是S1标定结果；G1全身数组切片、腿部字段、夹爪量纲与速度上限不继承。
- G1当前直连遥操每100ms提交两点线性覆盖轨迹。位置限步不保证相邻段速度/加速度连续；该采集分支 collision_check=false，不能当作S1避碰依据。
- `g1_policy_control/smooth_reference.py` 提供五次Bézier、整段导数凸包限制及无解时延续旧曲线的思想。本实现独立为7维纯标准库模块，时域T和各阶除T完整参数化，删除G1专用第8维夹爪检查。

## S1只读核验

使用用户明确调用的 `galbot-s1-ssh` 技能，按其中要求先阅读本地 S1 项目 AGENTS/README/knowledge_base/opencode_session_knowledge。SSH采用：

```text
sshpass -f /home/lsy03/.config/galbot-s1/ssh-password
  ssh -o StrictHostKeyChecking=yes -o ConnectTimeout=10
      -o ControlMaster=no -o ControlPath=none -o ControlPersist=no
      galbot@10.34.216.17 '<只读查询>'
```

查询包括 `hostname`、`id -un`、范围限定的 `ls/find/sed/grep`；最后用远端 Python 标准库 pathlib/hashlib/ElementTree/json 读取文件、摘要和URDF限位，本地保存 `reports/s1_file_inspection.json`。凭据仅由 sshpass -f 读取，没有打印、复制或入库。连接均为独立短会话，已退出，未建立长期后台通道。

结果：主机 `galbot-echo`，用户 `galbot`。未导入SDK、未初始化机器人、未读实时关节状态、未启动服务/容器、未控制任何运动、未修改远端。

部署工程 `/home/galbot/ie_lab/projects/s1_sdk110_navigation_experiment_20260928/deploy/runtime-manifest.json` 声明 SDK1.10.0，控制互斥锁路径 `/home/galbot/ie_lab/control.lock`。旧 `chassis_env/build/sdk_runtime/galbot_sdk/__init__.py` 声明1.9.0；不能依靠目录名或历史记录判断实际加载库。

随后找到2026-11-02部署快照：

```text
/home/galbot/ie_lab/data/s1_destack_experiment/deployments/
mainline_false_current_sdk_20261102_145554/sdk_snapshot/galbot_sdk
```

该快照 `__init__.py` 声明1.10.0；`s1/__init__.pyi`核实：

| 原文件行 | 接口事实 |
|---:|---|
| 2442 | get_joint_names(only_active_joint=True, joint_groups=[]) |
| 2480 | get_joint_states(joint_groups=[], joint_names=[])，显式names顺序返回 |
| 2954 | set_joint_commands(..., time_from_start_s=0.0)，普通臂关节仅position有效 |
| 3059 | stop_trajectory_execution() 无group参数，停止所有关节轨迹 |
| 3356 | JointState含joint_name、position、velocity、timestamp_ns |

快照是文件证据，不证明某个正在运行的进程加载该快照。未执行“官方头部100Hz示例”；它只能支持设计候选，不构成左臂100Hz实测。

两份URDF候选位置：

```text
/userdata/update/manual_update/config/galbot_description/galbot_s1_description/galbot_s1_cali_user.urdf
/userdata/update/galbot_0118030020261024_f23851/config/galbot_description/galbot_s1_description/galbot_s1_cali_user.urdf
```

两者 SHA256 同为 `e9f88a770b8a548c5b01124c838bcc005e5f0a42d0fe3f79e776c2419de11755`（实际机器清单中的哈希为准）。本地配置采用候选左臂位置界限，并另加3°余量和启动锚点±10°。它们不是当前加载模型的证明。

尝试的 `/userdata/config/galbot_description/.../galbot_s1_cali_user.urdf` 不存在，已保留这个失败发现；没有建立链接或修改配置。真实模型身份/当前全身姿态/工作区未测，因此不提供直接真机启动命令。

## 重要的工程选择

1. 接合只改变映射锚点，不先让S1去追GP001的绝对姿态。每次接合需要新鲜反馈且静止0.3秒；固定启动活动范围不因重接合扩大。
2. 输入线程持续取帧，控制线程按当前时间重规划，不把过去的目标逐条补发。按键边沿另行保留；本模块事件溢出或多次积压点击拒绝继续。外部QueueSink/串口层溢出和丢帧行为未验证，不承诺整个链路不会丢按键。
3. GP源时间戳回退拒绝，重复时间戳先检查STOP再丢弃，不生成新的按键/位置样本或更新新鲜度；持续停更由输入超时检测。历史真实GP001 61,700帧中存在133次重复、0次回退，其中20次重复的payload还发生变化，因此不将重复直接判为协议故障。设备时间单位未确认。接收时间不是采样时间，主臂链路最大延迟需额外测量，不能把本机到达年龄称作端到端延迟。
4. 反馈逐关节检查源时间戳绝对年龄、未来值、回退及本机接收年龄。真机部署必须核对SDK时间戳是否与本机epoch一致；不能静默偏移或用轮询时间替代源时间。没有时间戳的旧SDK反馈被拒绝。
5. 输入失联且反馈仍可靠时，用已认证曲线减速。反馈异常/软件STOP/调度迟到时只禁止发布，外部独立停止通道负责物理停机。若控制进程被kill或SDK阻塞，Python循环内看门狗不能执行，所以未提供真机runner假装已解决此问题。
6. 没有自碰、环境碰撞或力控制。关节限位和小范围也不保证工作区安全；这些必须在真机闭环阶段接入并验证。
7. `S1LeftArmAdapter`本身是薄接口，只做身份、数据、命令范围和SDK状态合同；它不能代替上层的时序/碰撞/限位/停止控制。不能将 `armed=True` 作为验收通过标记。

## 下一步真机集成顺序

完成一次静态身份/锁/部署路径核对；在明确授权的只读SDK会话下采集七轴及其他组静态基线，验证源时钟与控制器状态；标定主臂顺序和方向；设计独立停止和看门狗并确认受影响组；对具体小范围动作、速度、工作区与现场急停作步骤确认，再做一次左臂低速测试。每一步的授权不自动覆盖后一步。禁止复用 `restore_pre_example2_pose.py`，不猜测零位或home。

双臂扩展采用统一全身反馈快照、两套接合状态及共同碰撞门控，再协调发送；夹爪另做单位/开闭力上限验证。VLA入口需明确absolute/delta、rad/deg、关节顺序、action时间尺度，复用参考平滑但不照搬实时主臂按键协议。