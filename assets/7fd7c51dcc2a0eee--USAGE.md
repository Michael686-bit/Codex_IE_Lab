# S1 有线遥操数采：无运动入口

此版本始终是影子模式，没有 --execute。启动、固定键、记录键和扳机均不会让 S1 运动。跟随仅计算候选参考；accepted_action=null、training_ready=false。当前不应将影子会话导出为训练示教。

## 新版无运动预演（2026-11-18）

run_shadow.sh 默认改为 capture-preview。ready 显示 mode=shadow_preview、control_feedback=virtual。
固定键接合后可以连续移动GP001，S1保持只读；虚拟参考与静止S1相差超过0.10rad仅是诊断，不触发真实跟踪失败。
记录中 measured/source_timestamps_ns 仍是实际S1，virtual_positions/virtual_velocities 是软件模型，二者不混用。
模型是一步延迟的理想跟随器，不是动力学/碰撞仿真，也不证明真实执行已通过。

主臂可以移动，虚拟参考仍按原速度、加速度、jerk、模型限位及启动姿态±10°包络限幅；到边界会饱和，clipped_joints显示受限轴，不代表S1可执行这个范围。
输入突跳、数据过期/回退、通信失联、STOP和控制周期保护继续有效。原sdk-shadow严格诊断模式与0.10rad门限仍保留，真实执行尚未启用。

## 从 G1 复用左臂映射

2026-11-20 用户确认 S1 左臂采用 [left_arm_gp001_via_g1.json](../configs/left_arm_gp001_via_g1.json)。J1～J7 按原编号对应，角度增量比例为 1:1，J6 取反，其余同向。接合时记录 GP001 和 S1 的姿态，之后计算 `q_S1目标 = q_S1接合 + 方向 × (q_GP001当前 - q_GP001接合)`，再按 S1 自身限位裁剪。例如 GP001 J6 增加 5°，S1 裁剪前的 J6 目标减少 5°。本机影子预演可通过 `--config configs/left_arm_gp001_via_g1.json` 加载，沿用速度及启动活动范围保护。示例输入含七次独立的 +5° 动作，可执行 `python3 -B reports/g1_to_s1_urdf_20261120/check_cli.py` 验证。11 月 18 日已部署的有线预演由它的冻结发布加载配置。

## 启动

在本机终端：
```bash
bash '/home/lsy03/文档/ChatGPT/S1  VLA 控制/wired_capture_20261118/run_shadow.sh' --seconds 180
```

需要 S1 网线连接本机 eno1、GP001连接本机串口且未被其他程序占用。脚本沿用已有 SynthNova 认证文件及 S1 SSH 凭据文件，不把凭据写入项目或镜像。启动后等待 ui_event=ready；初始状态 PAUSED。程序实时显示状态和录制事件。

静态自动诊断（不依赖记录按键）：
```bash
bash '/home/lsy03/文档/ChatGPT/S1  VLA 控制/wired_capture_20261118/run_shadow.sh' --seconds 60 --capture-auto
```

时间范围1..600秒。到时退出本次程序及私有容器；提前退出可 Ctrl+C，未结束记录应标记中断。没有后台自动重启或断线重接。

## 按键

- 左固定键：PAUSED→FOLLOWING影子参考；再次按下进入BRAKING，再回PAUSED。
- 左记录键：开始一条，再按结束。
- 左取消键：取消当前记录。
- STOP：锁存故障并结束；优先于其他输入。
- 按键每次短按并松开，至少间隔1秒，不长按连击。
- 首次按键验证优先在PAUSED状态先录一条结束，再录一条取消，最后短暂测试固定键。PAUSED中的记录用于诊断，也不是有效示教。

旧的sdk-shadow严格诊断模式会在参考与静止真机相差0.10rad时退出；新版capture-preview使用独立虚拟反馈，实际差值只作诊断。失联150ms租约和数据年龄限制仍保留，不把网络旧帧当新帧。

## 原始数据

本机：reports/<RUN_ID>，包含桥接状态及两端日志。
S1：/home/galbot/ie_lab/data/s1_wired_capture/<RUN_ID>/，包含：
- telemetry/control.jsonl：实测七轴/速度/源时间、夹爪实测、候选参考、影子标签。
- telemetry/master.jsonl：主臂七轴、扳机原值、按键、源时间与协议序号。
- telemetry/episodes.jsonl：记录开始/结束/取消窗口，基于S1接收单调时钟。
- sensors/*.bin及*.jsonl：完整原始protobuf消息、源时间戳、接收时钟、offset/length/sha256。包含头左和左腕H264、左腕16UC1原始深度及三路camera_info。
- capture.json、server.summary.json：质量、故障原因、落盘及零运动结果。

原始流在会话全程持续记录，episode仅定义窗口，不裁剪视频前置关键帧。结束后数据保留，不自动删除或自动上传。不要在记录中人工重启机器人相机/服务或切换时钟。

## 离线审计

在已取回完整原件的目录执行：
```bash
python3 -B '/home/lsy03/文档/ChatGPT/S1  VLA 控制/wired_capture_20261118/scripts/audit_capture.py' /绝对路径/已关闭会话 --report /绝对路径/新审计.json
```
原始完整性通过不等于曝光同步、图像深度配准或训练就绪。H264包数不等于可独立解码的图像帧数，开头依赖参考帧/关键帧的部分不能随意压缩时间或补造图像。

## 隔离边界

原S1工程、旧遥操和关节工具不修改。新arm64镜像固定基础镜像，只新增项目层；非root、只读rootfs/config、cap-drop ALL、no-new-privileges、资源上限。真实反馈模式取得原control.lock；忙则退出，不停止其他任务。host网络/IPC仅用于现有中间件读取，容器不是物理运动安全保证。

当前保留保守S1参考参数0.15rad/s、0.30rad/s²、jerk2.0rad/s³和原预测平滑器；未照搬G1的1.5rad/s。现版本是影子/原始采集里程碑，真实运动发送、停止/看门狗的物理验收、映射标定和夹爪动作仍需后续单独完成及确认。