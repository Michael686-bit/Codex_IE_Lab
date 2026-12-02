# 面包入蓝箱：left8 八路采集

2026-11-04 新会话增加左前环视，同时保留右前环视。入口：`run_capture_left_bread.sh`。

```bash
cd '/home/lsy03/文档/ChatGPT/VLA G1 项目'
bash teleoperation/run_capture_left_bread.sh --execute --target-episodes 40 --seconds 3600
```

仅检查配置：在上述命令末尾添加 `--dry-run`。不连接机器人或手柄，不启动采集。

默认目标30条、会话上限3600秒；示例设置本次40条，按需要调整。每次启动新会话、计数从零开始，达到目标只提示。控制仍为左臂＋左夹爪，默认关节速度上限1.5rad/s、夹爪指令速度0.06m/s，既有保护保留。

## 数据通道

四路 RGB：`HEAD_LEFT_CAMERA`、`LEFT_ARM_CAMERA`、`RIGHT_FRONT_SURROUND_CAMERA`、`LEFT_FRONT_SURROUND_CAMERA`。

另外四路：`LEFT_ARM_DEPTH_CAMERA`、`JOINT_left_arm`、`LEFT_GRIPPER`、`LEFT_WRIST_FORCE`。

本入口固定`--sensor-profile left8`。新增左前环视是必需通道，预热缺失或运行中冻结会按原保护逻辑拒绝/停止采集，不会静默退回七路。state/action仍为8维（左臂七关节＋夹爪），八路传感器数与动作维度是不同概念。

## 操作和保存

等待启动预热完成、左臂静止0.5秒并显示READY，按左固定键直接平滑接入跟随，无需手动对齐主从臂；再按固定键暂停。记录键开始，面包放入蓝箱、松爪撤手后再按记录键结束；失败使用取消键。落盘完成后暂停左臂再人工复位；结束时暂停左臂并Ctrl+C退出。先短录一条，检查终端显示八路且左、右前环视均有记录。

PC日志位于终端打印的新`lerobot_runs/dual_arm_capture_日期_时间_PID/`，G1原件位于`/home/galbot/vla_capture/data/capture_sessions/<session_id>/`。采集结束后使用统一`run_data_pipeline.sh`归档、审计和导出。left8导出包含四路RGB，Rerun也展示四路。旧left7数据仍按三路RGB读取，不补造历史左前环视。

现有模型若只接收三路图像，需要单独调整模型输入配置并验证，新增采集通道不会自动改变已训练模型。已有时钟映射与首条夹爪动作上下文问题不由增加相机解决。

## 独立部署

G1新目录：`/home/galbot/vla_capture/releases/capture-left8-20261104-v1`。部署工具仅安装文件并检查空闲配置，不初始化SDK或控制机器人：

```bash
python3 -B -m acquisition.raw_recorder.deploy_left7 --profile left8
```

旧left7部署目录和历史数据保留。当前独立八路实时预览会额外消耗G1资源；正式采集前应结束不需要的独立预览，初次left8真机试采后再评估新增通道的吞吐和时序。

## 2026-11-13 首次平滑接入配置（保留作对照）

本节描述保留的首次平滑对照模式：在原命令末尾添加 `--speed-rad-s 1.0 --smooth-feedback braking`，仍无需手动对齐，并保留2026-11-14的输入调度修复。当前默认已改为下文的1.5rad/s tracking模式。修改不会改变已经运行的进程，需要先结束当前采集、暂停并退出旧进程，再启动新会话。

取消启动时主从各关节差小于15°的门槛，保留绝对关节映射。从按键时的新鲜实测位置、零参考速度开始，追随实时更新的主臂目标；固定目标时慢起、加速、接近时减速。不会把按键时的主从差保存成永久偏移。再次按固定键暂停；重新接入仍从当时实测位置起步，不续用旧速度。

参考轨迹沿用100ms线性插值段，连续段斜率变化按1.0rad/s²限制；每关节速度上限为1.0rad/s。根据制动距离、保守关节限位和实测反馈12°软领先窗口动态降低速度。这组1.0rad/s²与12°制动窗口在理想反馈紧跟参考位置时会把参考速度约束到约0.60rad/s；这一规则与首次平滑接入版本一致。大角差追随期间仍跟踪最新主臂目标，目标突然反向时先制动再反向，可能在制动过程中越过新目标。这里限制的是参考段斜率变化，尚不保证真机连续加速度或jerk。

保留300ms反馈/控制更新超时、实测超速、15°参考轨迹与实测偏差保护及全局急停，以及有时间戳更新但关节持续1秒无进展的检查。起点和初始主臂目标仍须位于保守关节范围内。提前按键不会越过READY条件；有效按键等待新反馈最多300ms。暂停和急停优先执行原停止逻辑，不为完成减速曲线延迟停止。

本入口原有碰撞检查处于关闭状态；没有增加碰撞路径规划。当前版本仅完成离线数值及模拟机器人验证，未由本次恢复操作进行真机运动验证。记录键、40条目标参数、left8传感器配置和夹爪60mm/s规则保留。

仅检查当前配置：

```bash
bash '/home/lsy03/文档/ChatGPT/VLA G1 项目/teleoperation/run_capture_left_bread.sh' --execute --target-episodes 40 --seconds 3600 --dry-run
```

需要手动对齐启动方式时，可显式添加 `--follow-start aligned`；它不是当前默认。其他采集入口默认行为不变。

## 2026-11-14 输入消费时机修复

输入调度修复最初在 `smooth`、1.0rad/s、1.0rad/s²、12°反馈制动窗口和100ms轨迹段下验证，仅修改输入更新判断；以下输入调度规则同样用于后续1.5rad/s版本。

跟随时，主臂帧与机器人反馈分别相对于本臂上一条成功下发指令比较；无需两者在同一轮循环里更新。读取最新缓存不消耗数据，只有轨迹下发成功后才推进消费标记，失败则按原逻辑停止。左右臂独立记录消费位置；暂停会清除标记，再次接入从当前实测起点重新建立基准。首次轨迹还需要两路数据都比接入基准更新。只读预览在预览生成后推进自己的模拟消费位置，不发送机器人指令。

启动静止与阶段确认仍要求新机器人反馈；主臂数据仍须通过时效检查。保留主臂0..300ms、机器人补偿后-100..300ms、轴间跨度20ms、反馈倒退/冻结、控制更新300ms、关节限位、跟随偏差、超速和急停检查。等待新输入时固定键暂停和急停仍优先执行。没有生成轨迹或只有暂停保持指令时，不推进正常跟随周期。

新会话的 `control.metadata.json` 和启动事件包含 `input_policy=new_since_last_accepted_command_v1`。高频sample记录增加 `command_inputs_ready`、`feedback_new_since_command`、`gp_new_since_command`、`input_reference_command_id`、`segment_due`，用于区分数据未更新、周期未到及新数据已等待下发。

2026-11-13历史日志的长间隔可用以下离线工具复核（不导入机器人SDK）：

```bash
python3 -B -m teleoperation.diagnostics.replay_input_pairing \
  lerobot_runs/dual_arm_capture_20261113_143541_2468404 \
  lerobot_runs/dual_arm_capture_20261113_153924_2813680 \
  lerobot_runs/dual_arm_capture_20261113_155032_2876838 \
  --output reports/g1_input_pairing_20261114/replay.json
```

此工具只核对每个历史长间隔内何时具备可用输入，以原来的前一条成功指令为基准，不是完整闭环真机回放，不能把候选时刻当作新版本实测下发时间。修改前源码备份位于 `reports/g1_input_pairing_20261114/source_before/`。

## 2026-11-14 跟随速度1.5rad/s（当前默认）

入口默认 `--speed-rad-s 1.5 --follow-start smooth --smooth-feedback tracking`，直接使用文档顶部的原命令即可。速度解析上限和运行配置上限同步为1.5rad/s，并继续与两份部署URDF的速度上限校验。加减速仍为1.0rad/s²、轨迹段仍为100ms；已验证的输入消费调度保持不变。夹爪速度仍为60mm/s，右臂动作仍禁用。

tracking模式的区别：主臂目标及固定关节限位继续使用完整制动距离；移动的机器人反馈只约束下一段终点的领先量，要求其相对于实测位置位于±12°以内。保留15°参考轨迹与实测偏差停止保护，不预测或外推反馈位置。正常反馈跟得上且目标距离足够时，参考速度可达到1.5rad/s；短动作、接近目标或反馈落后时仍会降低速度。

这是反馈窗口用途的改变：不再要求在相对于当前实测位置固定的12°窗口里完成整条参考制动曲线。若跟踪恶化，常规减速已无法同时满足下一段12°窗口和关节限位，就拒绝下发并执行既有停止流程。参考加减速约束仍仅指相邻线性轨迹段斜率，不是连续硬件加速度或jerk保证。

离线单关节长行程测试（J1从0到2.5rad，其他关节保持0，理想反馈跟随）中，原braking模式参考峰值约0.599rad/s，新tracking模式达到1.5rad/s并减速到目标。新模式尚未做真机运动验证，这个结果不代表每次遥操动作都会达到1.5rad/s。

启动配置检查会显示 `关节上限1.5rad/s` 和 `平滑反馈：下一段领先量限幅（tracking）`。新会话的args与following事件记录smooth_feedback，输入策略标识仍为 `new_since_last_accepted_command_v1`。

回到今天已验证不卡的对照模式：

```bash
bash '/home/lsy03/文档/ChatGPT/VLA G1 项目/teleoperation/run_capture_left_bread.sh' \
  --execute --target-episodes 40 --seconds 3600 \
  --speed-rad-s 1.0 --smooth-feedback braking
```

修改前源码完整备份位于 `reports/g1_follow_1p5_20261114/source_before/`，离线速度对比记录位于同目录上一级的 `validation.json`。

## 2026-11-14 独立温和提速入口

新脚本 `run_capture_left_bread_mild.sh` 固定使用速度上限1.5rad/s、参考加速度/减速度1.5rad/s²、100ms轨迹段、smooth接入与tracking反馈模式。加速步长、目标制动及关节限位制动均使用该加速度值。输入调度、12°下一段领先窗口、15°偏差停止、超时、暂停与急停规则保持；左臂left8与夹爪60mm/s沿用面包入口。

```bash
bash '/home/lsy03/文档/ChatGPT/VLA G1 项目/teleoperation/run_capture_left_bread_mild.sh' \
  --execute \
  --target-episodes 40 \
  --seconds 3600
```

新入口末尾固定运动参数，调用方可调整会话时长、目标条数或添加 `--dry-run`。不提供 `--execute` 时沿用原入口只读模式，不会因为使用新脚本自动启用运动。原来的 `run_capture_left_bread.sh` 文件和默认参考加减速1.0rad/s²保留，可作为对照。

本版不启用速度前馈：历史日志中主臂速度字段的方向和倍率与位置差分不一致，尚未校准，因此继续使用位置闭环参考生成。未来若引入前馈，应单独验证位置差分的速度估计及滤波，不直接使用原始速度字段。

启动配置应显示 `参考加减速：1.5rad/s²；轨迹段：100ms；速度前馈：关闭`。运行参数、start事件和following事件会记录实际参考加减速1.5。入口通用参数名为 `--accel-rad-s2`，原入口默认1.0；运行时校验为有限正数且不超过当前URDF声明的参考加速度上限2.0rad/s²。

同一历史输入、理想反馈回放中，温和版重现了此前约2.28°的七关节平均误差，相对1.0rad/s²基准约降低30%。这是离线预测，不是新版本真机实测或效果保证。修改前相关源码位于 `reports/g1_mild_accel_20261114/source_before/`，验证报告位于 `reports/g1_mild_accel_20261114/validation.json`。