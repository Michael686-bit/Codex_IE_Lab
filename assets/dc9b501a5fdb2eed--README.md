# G1 牛奶联合 LoRA：2K / 20K 首动作验证

同观测、双卡、同一 RViz 窗口比较 2K/20K 的原始预测和夹爪开度：运行 `bash g1_milk_joint_deploy/run_dual_teach_view.sh`。仅用于人工示教观察，详见 [DUAL_TEACH_VIEW.md](DUAL_TEACH_VIEW.md)。

对应训练 `milk-joint20k-gpu1-20261022-v2`，两者均从 `robbyant/lingbot-vla-v2-6b` 通用预训练初始化。2K 是验证最优，20K 是最终检查点。

两个用户入口（从任意目录运行均可）：

```bash
bash '/home/lsy03/文档/ChatGPT/VLA G1 项目/g1_milk_joint_deploy/run_2k.sh' execute --seconds 120
bash '/home/lsy03/文档/ChatGPT/VLA G1 项目/g1_milk_joint_deploy/run_20k.sh' execute --seconds 120
```

每次只运行一个。默认无参数为5秒只读预览；支持 `preview|execute --seconds 5|15|60|120`、`start`、`status`、`logs`、`stop` 和 `--dry-run`。execute 必须在本机交互终端执行，预检完成后直接运动；STOP回车或Ctrl+C停止。

入口自动加载并预热所选模型。两版本共用专用8093端口，切换时仅停止本项目专用牛奶推理容器；已有会话持有共享锁时拒绝切换。模型固定使用物理GPU0，要求至少21000MiB空闲显存；RViz保留物理GPU1。启动器核对Docker实际DeviceRequests，旧GPU1模型不会被复用，将在共享锁保护下迁移；不自动回退至GPU1。原8092服务及其他容器不受管理器操作。

## 沿用的控制流程

复用 `g1_policy_control.pretrained_motion` 的 `UrdfRangeMotionRobot` 和 `run_experiment`：每份新预测仅取第0步，100ms两点线性轨迹，预测之间保持，不重播、不放大。左臂0.5rad/s、0.3rad/s²；部署/标定URDF交集内缩3°，J7 ±45°；无起点5°限制。RGB最大年龄1秒，反馈300ms，预测年龄1000ms，心跳及HTTP等待1200ms，推理预留450ms。

夹爪保持当前开度。模型预测的夹爪值仍在输出中，但此入口不执行夹爪命令，因此不能用它验证完整抓取开合。该行为与指定的10月23日首动作脚本一致。

## 模型一致性

使用原训练代码加载七组联合LoRA，核对实验身份、冻结权重摘要、增量权重SHA、归一化和映射。服务启动前复现检查点内固定输入/噪声参考预测，误差门槛atol/rtol=1e-5。随后将恒定的MoE有效权重一次性物化，并要求优化前后参考预测逐元素完全相同；不改动磁盘权重。三路RGB缩放256×256，50步输出，seed=165与离线评测一致。输出经训练时FeatureTransform反归一化，恢复为7关节绝对rad及夹爪m。

运动入口只接受对应step的固定profile和服务实例；2K入口不能消费20K或原始模型服务。训练目录和历史权重不修改。

## 日志与验证范围

每轮机器人报告：`lerobot_runs/model_*/milk_joint_motion_report.json`，包含checkpoint_step、checkpoint、weights_sha256、profile_id、instance_id、指令数、停稳和清理结果。

GPU合成HTTP检查保存在 `g1_milk_joint_deploy/validation/`；服务切换/停止前保存日志至 `service_logs/`。这些离线检查不代表真机运动或抓取成功。新模型实机操作由用户执行。

## 2026-10-27 离线验收

37项相关测试通过。2K和20K均通过训练参考预测重载检查，最大误差0；推理优化前后参考预测逐元素一致。两模型各6次合成HTTP预测均为有限的50×8输出，重复误差0。2K为464–474ms，20K为458–469ms；20K的1280×720合成图像为471–482ms。真实相机采集、网络及机器人执行未在本次验证，仍由现场运行检查时效。完整证据见 `validation/acceptance.json`。

2026-10-27 按用户要求将2K/20K入口预测时效改为1000ms，专用配置为 `motion_safety.json`。为满足 prediction age < watchdog 的校验并使HTTP等待覆盖该预算，模型心跳和HTTP超时配套为1200ms。原始预训练入口仍使用500/600ms，RGB1000ms及反馈300ms不变。模型服务无需重启，新一次控制运行生效。

## 本机 RViz 实时 action chunk

先在终端A启动对应显示器：

```bash
bash '/home/lsy03/文档/ChatGPT/VLA G1 项目/g1_milk_joint_deploy/run_rviz.sh' 2k
# 或：同一路径 run_rviz.sh 20k
```

显示器等待启动之后新建的匹配模型日志；终端B再启动 `run_2k.sh preview --seconds 120`（只读预测）或用户现场执行的 `run_2k.sh execute --seconds 120`。20K时两处均替换为20k。日志出现后自动打开RViz，一个窗口绑定一轮运行；下一轮重开显示器。若模型已运行，使用 `run_rviz.sh 2k --events '/本轮绝对路径/events.jsonl'` 直接跟随本轮。

蓝线/点为完整50步模型预测的末端安装点路径，粉色箭头为当前实测末端到action[0]，黄色球为受限目标，橙色线为已下发两点参考（preview明确标为未下发），绿色为实测轨迹。窗口显示模型名、预测点数、新鲜度和SESSION ENDED。过期/结束的预测变灰；缺失全身关节明确标为UNKNOWN。显示基于base_link下的末端安装点，不是标定夹爪TCP。

此显示器只读日志，不连接SDK、不调用模型服务、不发送动作。退出RViz不会停止另一终端的机器人控制；STOP/Ctrl+C仍在原控制终端使用。模型预测按步序连接，完整蓝线不代表机器人实际走完50步。

历史回放使用：

```bash
bash '/home/lsy03/文档/ChatGPT/VLA G1 项目/g1_rviz_sim/run_action_view.sh' replay --events '/历史运行绝对路径/events.jsonl'
```

## 手动示教时只看模型方向（推荐使用独立入口）

```bash
bash '/home/lsy03/文档/ChatGPT/VLA G1 项目/g1_milk_joint_deploy/run_teach_view.sh' 20k
# 2K：将20k改为2k。默认持续显示，Ctrl+C退出。
# 关闭由后台启动的本入口：
bash '/home/lsy03/文档/ChatGPT/VLA G1 项目/g1_milk_joint_deploy/run_teach_view.sh' stop
```

此入口自动启动/复用GPU0模型、打开GPU1 RViz并跟随同一轮日志。只创建一个observe角色的SDK客户端；RPC白名单不允许apply或emergency_stop。手动移动全身关节、改变夹爪开度不会触发控制流程的静止、目标跟踪、起点位移或未选关节漂移检查。它不切换控制器、不启动示教模式、不发送手臂、夹爪或停止命令，机器人示教由操作者负责。

显示三路实时RGB及实测状态对应的原始50步预测，粉色箭头为当前末端到action[0]；没有黄色已接纳目标或橙色下发轨迹，因为本模式完全不执行预测。过期预测会标灰；源数据仍做有限值和时间戳检查。输入暂停或异常会显示错误/STALE，不能把旧轨迹当新结果。

`--seconds 15`可进行限定时长显示。报告名为`teaching_report.json`，日志事件为`teaching_prediction`。默认无限时显示直到关闭窗口、Ctrl+C或stop。停止本显示程序只清理观察客户端，模型服务继续保留。

### RViz夹爪预测曲线

示教显示现在在机器人旁显示 `LEFT GRIPPER | predicted opening [mm]` 曲线面板。横轴为模型预测步序0–49，纵轴为左夹爪绝对开度毫米。粉色曲线保留原始50个预测值，绿色虚线为当前实测开度，黄色点是第0步，橙色点是最后一步；文字显示实测/首步/末步数值。通常纵轴0–100mm，预测超出时扩展纵轴并显示RAW OUTSIDE提示，不静默裁剪。过期预测变灰。此面板是数据图表，不是机器人空间轨迹，不会发送夹爪指令。

## 整段顺序执行：数采限速＋模型夹爪开合（2026-10-27更新）

```bash
# 若只读示教显示正在运行，先关闭并等待退出：
bash '/home/lsy03/文档/ChatGPT/VLA G1 项目/g1_milk_joint_deploy/run_teach_view.sh' stop
# 20K连续最多3段；2K将20k替换为2k。
bash '/home/lsy03/文档/ChatGPT/VLA G1 项目/g1_milk_joint_deploy/run_full_chunk.sh' 20k execute --chunks 3
```

每段仍使用全部action[0..49]，100ms一步、共5秒；手臂一次发布51点线性轨迹，夹爪在每个100ms区间起点发该步受限目标，最后一步在4.9秒下发。完整50步及段末低速反馈确认后，才读取新观测并重新预测，不在执行途中替换chunk。

关节使用牛奶数采的1.0rad/s速度上限：原始目标先限制到部署/标定URDF交集内缩3°、J7±45°的范围，再将相邻实际参考点位移限制到每关节0.1rad/100ms。取消原始相邻预测点超过0.15rad即拒绝整段的检查；不再叠加数采没有的0.3rad/s²软件加速度上限。实际限速算法已与采集ArmGate逐点对照。

夹爪按模型第8维开合，目标0–100mm、速度60mm/s、effort=5（与采集相同）。每步目标变化不超过6mm，原始开度越界先截到物理命令范围并记录，不静默改写原始预测。夹爪与手臂由同一个共享I/O SDK进程按同一时间轴发送，重复、跳号、过期请求拒绝；迟到超过80ms不补发旧开合序列。未完成50个夹爪步不会记作整段成功。

保留300ms反馈新鲜度、0.1rad实测跟踪误差、URDF实测范围、非选定关节漂移及独立停止。关节实测速度超过1.2rad/s立即拒绝，超过1.1rad/s连续150ms也停止。正常模型夹爪开合不再触发“保持开度变化2mm”检查；夹爪反馈时间戳、有限值、物理范围和段末速度仍检查。停止时先终止共享I/O发送进程，再通过独立停止进程停止轨迹、读取当前夹爪开度并保持；此时停稳确认由独立停止通道读取反馈。跟踪误差0.1rad比遥操作15°更严格，继续保留。

新配置为 `full_chunk_safety.json`，通过专用SDK契约传递，首步/旧smooth/纯示教入口不随之放宽。模型GPU0、RViz GPU1不变。预测时效1000ms、下一次推理/HTTP等待1200ms；整段运行使用5秒计划时限，同时持续监督反馈。`--chunks`为1–20、默认3；总预算120秒，不启动剩余时间装不下的整段。execute只允许本机交互终端，STOP回车/Ctrl+C停止。`preview`仅规划和显示、`--dry-run`不连接服务。

报告`full_chunk_report.json`增加`gripper_commands`、`gripper_policy=model_sequence_60mm_s`、关节/夹爪速度。事件日志保存原始50步、受限51点、50个夹爪目标和所有限幅步号，拒绝时也保留原始预测。SDK实际运动验收由用户执行；本次只做离线验证，没有发送机器人运动命令。

## 2026-10-28 三轨迹对照入口

`run_compare_view.sh 20k`（或`2k`）一键打开只读示教比较：蓝色原始预测、青色5点关节平滑、橙色近期目标五次候选轨迹，以及旁侧原始夹爪预测曲线。详细配方、图例和回放命令见 [COMPARE_VIEW.md](COMPARE_VIEW.md)。该入口不执行任何轨迹。

## 2026-10-28 共享反馈优化（本轮只读验证）

当前整段入口只创建两个SDK客户端：

1. `milk_io`：统一相机读取、20Hz关节/夹爪反馈采样和缓存、手臂轨迹与夹爪指令。模型输入、规划、跟踪监测和段末检查共享缓存；读取缓存不会刷新原始源时间戳。
2. `stop`：独立进程，正常运行不持续轮询状态；故障/取消时先终止主I/O进程，再由此通道停止手臂、保持夹爪，并在主I/O退出后读取反馈确认停稳。

只读预演对应`milk_io_readonly`＋`feedback`两个角色。前者仅开放传感器/缓存读取和不下发的预演RPC，禁止真实publish及emergency_stop；后者只初始化独立通道并清理，不发停止或保持命令。只读预演同样通过主I/O缓存规划50步，并在5秒内发50个只读夹爪节拍RPC，以覆盖真实的IPC负载。它不会向机器人发布目标。

全部客户端初始化后，连续3秒反馈满足原300ms限制且源时间戳持续推进，才放行本轮。启动期违规重新累计稳定窗口；进入运行后不清除/忽略反馈故障。原始反馈源年龄超过300ms时，缓存读取和独立看门狗仍拒绝旧数据。20Hz是唯一正常SDK反馈查询频率，模型仍仅在完成整段50步之后重新预测。

独立停止与主I/O阻塞时的分离通过模拟测试；本次真实连接只验证读取与预演，未验证重构后的实际运动和物理停止。报告增加`sdk_clients=2`、`normal_feedback_channels=1`、`native_feedback_reads`、`feedback_cache_hits`和就绪后的故障计数。

只读验证发现右前相机偶尔约500ms旧，原450ms推理预留不足以覆盖约500ms实际调用。整段入口现单独使用550ms推理预留，先等图像年龄≤450ms再请求；最终RGB1000ms、预测1000ms、段间1200ms及反馈300ms上限均不变。其他入口保留原预留配置。

### 2026-10-28 共享执行状态修复

实际执行首段夹爪曾因手臂与夹爪共用previous_end字段而被误判为上一段未完成。已分离arm_*与gripper_*状态，并校验开合请求对应当前手臂段；上一段50个夹爪步骤未完成时不允许启动下一条手臂段。使用同一个SharedIOBackend的真实execute分支配合模拟SDK，修复前复现同一错误，修复后连续3段、150个夹爪步骤通过；相关82项测试通过。只读预演不能替代此组合执行分支测试。本次修复未启动机器人运动。

## 2026-10-29 跟踪检查按关节反馈源时间对齐

整段执行的跟踪检查现逐关节使用反馈源时间，在已经下发的同一条线性轨迹上取参考位置。使用缓存已有的源时间到单调时钟映射，加上该关节与整包最早源时间的差值；不以读取缓存、RPC返回或当前检查时刻替代采样时刻，也不使用固定延迟补偿。夹爪或其他关节较旧时，不会把左臂统一对齐到它们的时间。

反馈更新和对齐检查在同一状态锁内处理同一份快照；SDK读取仍在锁外，独立停止不等待阻塞读取。关节时间戳缺失、格式错误或超出原时效窗口时拒绝本次反馈。重复读取同一份缓存不刷新300ms看门狗。

`full_chunk_safety.json`字节内容未修改：跟踪误差阈值仍为0.1rad，反馈时效仍为300ms，其他动作限位、速度、夹爪时序和独立停止流程沿用原配置。这次只修正跟踪比较的时间，不接入轨迹滤波或候选轨迹。

本机运行命令不变，先用2K单段测试：

```bash
bash '/home/lsy03/文档/ChatGPT/VLA G1 项目/g1_milk_joint_deploy/run_full_chunk.sh' 2k execute --chunks 1
```

若需要RViz，先在另一终端运行`run_rviz.sh 2k`，再启动控制入口。控制终端STOP回车或Ctrl+C停止。启动提示包含“跟踪误差按各关节反馈采样时刻对齐检查”。下一次控制启动会使用当前工作区代码。

日志增加`full_chunk_tracking_check`，记录7个关节的源时间、反馈年龄、对应轨迹时间、实测和参考位置、误差及最大误差关节。`current_time_error_rad`保留原来按当前时刻比较的误差，仅作诊断。整轮报告增加`tracking_time_basis=per_joint_feedback_source_timestamp`、`tracking_checks`及`max_aligned_tracking_error_rad`。超限报错附带关节名、对齐误差、反馈年龄和参考时刻。

离线验收：92项相关测试通过，覆盖逐关节不同时间、旧夹爪反馈、真实误差0.100001rad、301ms过期/冻结反馈、关节时间戳缺失、段首段末、多段夹爪顺序、停止和原首动作入口回归。本轮`model_20261029_095308_3303257`的23帧运动反馈回放，旧比较最大误差0.103895rad，按记录源时间对齐后最大0.039402rad。旧日志只有整包最早源时间，因此历史回放显式假定各关节时间相同；不能据此重建当时每关节精确时间，逐关节差异另由模拟测试覆盖。新日志保留各关节时间。

验收证据：`reports/g1_tracking_time_alignment_20261029/acceptance.json`、`tests.log`和`offline_replay.json`。本次没有连接机器人、启动模型服务或发送运动；实际运动效果由用户现场测试。