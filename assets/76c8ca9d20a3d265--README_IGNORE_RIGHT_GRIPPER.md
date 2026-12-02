# S1 左臂闭环数采：右夹爪仅观察版

这个独立目录基于逐关节限幅版。入口 `run_capture_left_ignore_right_gripper.sh` 保留 C 版绝对角跟随、腕部 1.5 倍参考限值、0～120 mm 左夹爪、满开报零复读、按键语音和逐关节目标限幅。

右夹爪反馈不再参与程序的开度变化、运动状态、速度、时间戳或停稳判定；启动检查、运行、手动暂停及退出收尾均不要求右夹爪反馈通过检查。程序不会因收到右爪跳零、变化、过期、时间倒退或右爪读取异常而主动暂停跟随。若右爪反馈可取得，仍作为观察记录；无法取得时显示“未取得”，相关字段为 `null`，不使用旧值冒充新值。

这意味着右夹爪真实移动时也不会因右爪反馈停止左臂。**本版无桌面或自碰撞检测，必须由现场人员确认右夹爪及周围物体的净空，保持物理急停可用。** 右臂关节、左臂、左夹爪、反馈、超速、急停等其他检查继续生效。原有需要等待整机 SDK worker 的超时保护也仍存在：右爪读取仍是同一 worker 的同步 SDK 调用，如果该原生调用本身卡死，整个 worker 仍可能超时，不能保证此类 SDK 故障不影响遥操。

停机回执中的 `stop_outcome: confirmed` 只表示程序确认的手臂、底盘等以及所接管左夹爪的停止条件通过；本版不验证右夹爪停稳。完整 `stop` 记录含 `right_gripper_verification: not_checked`。会话结果和 `capture.json` 记录 `right_gripper_policy: right-gripper-observe-only-v1`；终端右爪开度标记“仅观察”。

## 本机检查

```bash
bash '/home/lsy03/文档/ChatGPT/读取额外的硬盘/s1_live_teleop_no_right_guard/run_capture_left_ignore_right_gripper.sh' check
```

`check` 只核对本机模型、配置、音频资源和启动包，不连接机器人，不发送动作。

## 数采入口

```bash
bash '/home/lsy03/文档/ChatGPT/读取额外的硬盘/s1_live_teleop_no_right_guard/run_capture_left_ignore_right_gripper.sh' --execute --target-episodes 40 --seconds 3600
```

必须显式给 `--execute`。首次接合仍要求主臂目标与从臂实测处于允许范围内。当前逐关节限幅版不支持同时启用可选的 `--left-wrist-force-guard`，该组合会在启动前拒绝。原目录中的逐关节限幅版不受此目录影响。

## 离线验证

```bash
cd '/home/lsy03/文档/ChatGPT/读取额外的硬盘/s1_live_teleop_no_right_guard'
PYTHONDONTWRITEBYTECODE=1 python3 -B -m unittest -q test_right_gripper_observe
```

测试使用模拟 SDK 和相机，包括右夹爪跳零、报告运动、时间戳异常或读数缺失，以及左爪保护、停止和备份停止。它不证明硬件反馈或物理停稳效果。