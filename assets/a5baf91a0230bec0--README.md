# S1 左臂遥操作与平滑控制

S1 面包模型控制使用独立的 [run_s1_smooth.sh](run_s1_smooth.sh)。[模型平滑控制与插件接口](docs/s1_model_smoothing.md) 包含 G1 13K／15K 替代模型、S1 离线轨迹对照、只读预演及设备后端用法。S1 原生 20K 示教时实时预测见 [试教显示说明](docs/s1_lingbot_20k_teach.md)。G1 13K 小范围左臂单段试动另有 [操作说明](docs/s1_g1_arm_trial.md)。以下内容讲解 GP001 遥操作。

基于“VLA G1 项目”的 GP001 输入、固定键和停止事件设计，采用其五次 Bézier 连续参考思路，重新实现 S1 左臂适配。当前交付已增加**独立 S1 容器、电脑端输入容器、SSH 通信、真实 SDK 只读观测及影子运行**。已在17上完成候选镜像构建和真实左臂反馈读取；具体版本、跨机验收结果以 [部署说明](docs/deployment.md) 及本次验收报告为准。本节所述 GP001 入口均为无运动模式；真机遥操发送尚未解锁。

首版范围是 `left_arm_joint1..7`。夹爪、右臂、头、升降与底盘不在此版命令集合中。程序不导入 G1 项目、不使用 G1 关节数组切片，不执行 home 或历史恢复姿态。

## 快速运行

Python 3.8+，控制核心与测试只需要标准库。在本项目目录执行：

```bash
bash run_preview.sh demo --output reports/my_demo.jsonl
python3 -B -m unittest discover -s tests -v
```

输出 JSONL 记录逐帧主臂输入、参考 q/v/a、模拟反馈、状态和约束信息；旁边生成 `my_demo.summary.json`。拒绝覆盖已有文件。默认演示 9 秒模拟时间，计算无需实际等待 9 秒。默认零向量仅是**合成演示初值**，不是机器人启动姿态。

已完成的演示见 [结果摘要](reports/demo.summary.json)、[曲线图](reports/demo.png)。这是数值轨迹和理想一拍跟随器，不是机器人动力学仿真或碰撞验证。

### GP001 主臂预览

在已有 G1 遥操的 SynthNova `remote_control_lite` 可用环境下运行；该依赖与凭据应由原有环境提供，本项目不复制或读取密码。

```bash
bash run_preview.sh gp001-preview \
  --port /dev/serial/by-id/实际GP001串口 \
  --seconds 30 --output reports/master_preview.jsonl
```

此模式只读取主臂并控制本地理想跟随器，不 SSH、不初始化 S1 SDK。若需用某个姿态观察可达范围，可传 `--initial '[q1,q2,q3,q4,q5,q6,q7]'`（实际数字，单位 rad），其含义仍是预览初值。

使用 G1 原有主臂驱动 `GalbotDriver(robot='golf', port=...)`，不表示使用 G1 机器人控制接口。输入要求 `joint_states.left_arm.name/position` 七轴、`button_state[18]`、推进的源 `timestamp`（重复时间戳丢弃，不更新输入新鲜度）。其时间戳单位不用于换算延迟，只检查是否推进；接收新鲜度使用本机单调时钟。驱动重连、时钟回退或坏帧锁存故障，需重新运行。

左固定键采用 G1 已辨识的 `button_state[4]`：先观察稳定释放 `2` 至少 30 ms，再以 `1/3` 产生一次按键。等待模拟/实际反馈静止至少 0.3 秒后，按一次接合，再按一次减速暂停。暂停完成后再次按键重新取当前主从锚点，不追赶暂停期间的手动主臂变化。软件 STOP（`action_list.buttons` 含 `-1`）优先于其他坏字段处理。

### 记录回放

回放文件每行：`{"t":0.01,"frame":{完整GP001帧}}`。`t` 是从启动计的正秒数，严格递增；它不接受已经映射的机器人命令文件。

```bash
bash run_preview.sh replay --input recordings/master.jsonl \
  --output reports/replay.jsonl
```

结束输入后默认再模拟 2 秒，使输入失联路径可观测。若此前处于跟随，预期减速后锁存 FAULT，返回码 2；正常暂停/演示返回 0。传 `--seconds` 可改变观察时间。演示和回放不会重发任何记录到机器人。

## 控制设计

```mermaid
flowchart LR
    A[GP001 独立读取线程] --> B[校验 源时序 按键 STOP]
    B --> C[左臂状态机和相对接合]
    C --> D[20Hz 五次 Bézier 重规划]
    D --> E[100Hz 参考采样]
    E --> F[本地理想跟随器]
    E -. 待完成真机集成验收 .-> G[S1LeftArmAdapter]
    G -. 显式左臂关节名 .-> H[S1 set_joint_commands]
```

映射采用 `q目标 = q接合时S1 + 方向 × 比例 × (q当前主臂 − q接合时主臂)`。它避免接合瞬间要求 S1 对齐 G1/GP001 的绝对零位。默认方向全 +1、比例 0.5，仅供预览；真实左右轴方向及物理关节对应还需标定。

每个关节用 6 个控制点构成五次 Bézier 曲线。重规划继承当前参考的 q、v、a，保证参考 C2 连续；终点速度和加速度为 0。对位置及一、二、三阶导数的控制点凸包施加界限，覆盖整条连续参考。未找到可行新曲线时继续原来已认证的停车曲线，不重置运动状态。jerk 有界，但不声称 jerk 连续或全局最短停车距离。

默认配置在 [left_arm_preview.json](configs/left_arm_preview.json)，完整控制参数定义在 [config.py](s1_teleop/config.py)。

| 参数 | 首版默认值 | 含义 |
|---|---:|---|
| 参考采样频率 | 100 Hz | 软件设计值，尚未实测 S1 左臂吞吐与抖动 |
| 目标重规划 | 20 Hz | 每 50 ms 更新参考曲线 |
| 参考时域 | 1 s | 保守停止终点；可能产生明显跟随延迟 |
| 最大参考速度 | 0.15 rad/s | 约 8.6°/s |
| 最大参考加速度 | 0.30 rad/s² | 由软件曲线约束 |
| 最大参考 jerk | 2.0 rad/s³ | 由软件曲线约束 |
| 单次启动活动范围 | 初始实测各轴 ±10° | 多次暂停接合不会重置此范围 |
| 模型限位余量 | 3° | 与活动范围取交集，不构成避碰 |
| 主臂失联门限 | 200 ms | 反馈仍有效时减速，再锁存故障 |
| 反馈过期门限 | 150 ms | 同时检查每轴源时间戳和接收时间 |
| 控制循环超时 | 50 ms | 停止产生新指令，不追赶补发 |
| 跟踪误差 | 0.10 rad | 超出即禁止继续发布 |
| 主臂相邻帧跳变 | 0.25 rad | 拒绝重连/突跳 |

`PAUSED → FOLLOWING → BRAKING → PAUSED` 为普通操作。主臂失联是 `FOLLOWING → BRAKING → FAULT`；STOP、坏反馈、控制超时等直接进入 `FAULT`，不自动恢复。

**禁止发布不等于物理急停。** CLI 只操作理想跟随器。真实流式命令失联后底层是否持位、多久停止，以及能否只停止左臂，尚未实测。现有 `stop_trajectory_execution()` 无关节组参数，不能包装成“只停左臂”。本项目不自动调用该全局接口，也不自动停止/释放控制器。

## S1 接口与启用边界

[SDK 适配器](s1_teleop/sdk_adapter.py)接收外部已初始化的 `robot`、`JointCommand` 和 `ControlStatus.SUCCESS`，构造默认 `armed=False`。只有显式 `armed=True` 才可 send；这个布尔量只是程序接口，不代表已获得操作授权或完成现场验收。适配器没有 live CLI 开关，没有自动 init/acquire/start/switch。

- `read(now)` 按显式左臂关节名取七轴 q/v/源 timestamp_ns，并核对每项 joint_name。
- `send(q)` 构造七条位置命令，指定 `joint_groups=['left_arm']`、精确 joint_names、`time_from_start_s=0.0`；检查返回类型和状态，失败本地 disarm。
- SDK 普通臂关节忽略速度/加速度字段，故本项目不依靠这些字段限速。高层参考平滑不证明硬件执行 C2 连续。
- `disarm()` 仅防止后续调用发送，不发送机器人停止命令。

完成真机入口前需以本次机器人/SDK环境验证：模型与映射、反馈时钟域和各轴刷新、控制权与 `control.lock` 互斥、左臂流式模式的停止/失联机制及调用超时、实际执行频率与跟踪误差、包含身体和工作台的碰撞/工作区约束。真实初始化、状态读取、控制器操作和运动分开审查；运动须说明数值范围/速度/相关设备、工作区和现场物理急停后另行确认。本次不需要为离线程序额外申请运动授权。

## 文件说明与后续扩展

| 文件 | 作用 |
|---|---|
| `s1_teleop/input.py` | GP001 解码、按键、STOP、独立读取和有界事件缓存 |
| `s1_teleop/controller.py` | 左臂状态机、映射、输入/反馈/调度保护 |
| `s1_teleop/tracking.py` | 新低延迟跟随器，附认证停车尾段；通过 `--tracking predictive` 选择 |
| `s1_teleop/transport.py` | SSH管道内的会话、短时租约、序号与新鲜度控制 |
| `s1_teleop/server.py` | S1容器端 simulated/sdk-shadow，无运动命令 |
| `s1_teleop/client.py` | 电脑GP001/合成输入客户端 |
| `s1_teleop/smoothing.py` | 七轴纯数学 C2 参考，独立用于其他目标源 |
| `s1_teleop/sdk_adapter.py` | 注入式 S1 接口适配器，fake SDK 合同测试 |
| `s1_teleop/__main__.py` | demo、replay、gp001-preview；全部无 S1 连接 |
| `docs/design_and_evidence.md` | G1 迁移取舍、S1 文件证据、剩余集成工作 |
| `reports/s1_file_inspection.json` | 本次只读 SSH 提取的 SDK 签名、文件哈希和 URDF 候选 |
| `tests/` | 数学约束、状态机故障路径、接口范围测试 |

后续双臂应新增各自映射/锚点与两臂共同碰撞检查，再通过统一调度器提交；不能只将左臂代码复制运行两个进程。夹爪另设开度、力、速度单位和使能合同。VLA 可把解码后的七轴绝对目标交给同一个 `BoundedSmoother.replan`，但整段 action 的时间尺度、旧 chunk 淘汰、推理失联与重新接合需要独立入口，当前 CLI 不接受 VLA 命令。

## 初版离线验证记录（部署前）

44项离线测试通过；9秒演示900tick、两次接合/跟随/制动/暂停，最终PAUSED。参考峰值速度0.069260 rad/s、加速度0.127486 rad/s²，采样差分jerk最大1.050384 rad/s³。另对61,700帧历史GP001数据完整解码：接受61,567帧、忽略133个重复时间戳、0异常；该记录没有STOP帧，STOP由单元测试覆盖。实际结果与源文件哈希见 [验证报告](reports/validation.json)、[测试日志](reports/tests.log)、[历史解码报告](reports/gp001_historical_validation.json)。未做现场串口/实际SDK调用/硬件运动/碰撞验证。

## 新低延迟跟踪器

`demo --tracking predictive`选择新跟踪器；原quintic保留用于回归比较。保持原速度/加速度/jerk上限，小幅0.02rad、0.25Hz正弦稳定段相位滞后由613.8ms降至31.7ms；原始七轴900tick演示第一段J1峰值差由610ms降至260ms。两种测试口径不同，不能宣称所有输入≤100ms。真实硬件平滑、停止和跟随延迟尚未验证。