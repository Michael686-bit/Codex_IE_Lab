# S1 左臂闭环数采：逐关节目标限幅版

此目录是从 `s1_live_teleop` 复制出的独立版本。推荐入口是 `run_capture_left_joint_clamp.sh`；它固定启用 C 版绝对角、J5～J7 的 1.5 倍腕部配置、G1 左夹爪 0～120 mm、满开报零复读、按键语音和逐关节目标限幅。旧目录与旧入口不受此版本影响。本目录仍依赖原有 `S1  VLA 控制`、模型、ROS 和音频资源，并不是可脱离这些依赖的单文件程序。

## 本机检查

```bash
bash '/home/lsy03/文档/ChatGPT/读取额外的硬盘/s1_live_teleop_joint_clamp/run_capture_left_joint_clamp.sh' check
```

此检查只验证本机配置、模型、音频资源和启动包，不连接机器人，不发送控制命令。

## 数采入口

```bash
bash '/home/lsy03/文档/ChatGPT/读取额外的硬盘/s1_live_teleop_joint_clamp/run_capture_left_joint_clamp.sh' --execute --target-episodes 40 --seconds 3600
```

`--execute` 必须显式提供。启动参数默认 40 条、3600 秒；只读检查和离线模拟不能证明真机运动效果。首次实机试用应单独确认运动范围、限速、人员与障碍物净空及物理急停，并从空载小幅动作开始。C 版没有桌面或自碰撞检测，逐轴限幅后其他轴仍可能运动，末端路径应由现场人员确认。

## 限幅行为

- 首次按固定键接合时，主臂映射目标和 S1 实测位置仍须在校准限位内缩 3° 的允许区间；主臂目标未回界前不会开始跟随。
- 接合条件通过后，任一主臂映射目标超出允许范围时，只将相应关节的有效目标限制在边界；未越界的轴继续使用其目标。多个关节独立限幅，回界的关节独立恢复跟随。J6 的方向仍反向。没有积累越界距离或修改机械限位。
- 有效目标仍经过原有短轨迹速度、加减速、制动和反馈限制。主臂跳变/断流、S1 实测越界、超速、跟随偏差、目标不可安全制动、夹爪异常、手动暂停及 STOP 等原保护仍有效。限幅目标并不保证真实反馈不会超出范围。
- 逐关节目标限幅版暂不支持与可选的 `--left-wrist-force-guard` 叠加；启用该组合会在启动前拒绝。原目录中的腕力保护入口没有改变。
- 显示表新增“限幅目标”列。正在受限的关节显示“目标已限幅”；“左已受理”仍是 SDK 最近受理的短段终点，不是最终有效目标。

## 数据和审计

新会话 `result.json` 和 `capture.json` 的 `joint_target_policy` 为 `absolute-joint-clamp-v1`；`capture.json` 还保存该次使用的七轴 `joint_clamp_bounds_rad`。

`telemetry/control.jsonl` 的 `raw_target_rad` 是未经限幅的主臂映射目标，`effective_target_rad` 是限幅后的跟随目标，`clamped_joints` 列出受限轴；`would_send_rad` 和 `accepted_action` 仍分别表示候选短段和 SDK 回执。主臂目标检查未通过时 `effective_target_rad` 为空；即使该字段有值，夹爪等其他保护也可能阻止下发，是否受理以 `accepted_action` 为准。双端每帧复核目标和受限轴，任何不一致会拒发并执行原有停止流程。

把完整会话复制到本机后，可使用 `bash run.sh audit 会话目录` 进行原有数据审计及新增限幅记录、已受理轨迹边界检查。历史无该策略字段的会话仍可用原审计格式读取。

## 离线验证

```bash
cd '/home/lsy03/文档/ChatGPT/读取额外的硬盘/s1_live_teleop_joint_clamp'
PYTHONDONTWRITEBYTECODE=1 python3 -B -m unittest -q test_joint_clamp
```

测试使用合成主臂、模拟 SDK 和模拟相机；如果本机保留 `s1_capture_compare_20261127_150420_03fe7654`，还会对其中两次越限快照执行离线短段计算。该快照检查不构成真实闭环或碰撞验证。