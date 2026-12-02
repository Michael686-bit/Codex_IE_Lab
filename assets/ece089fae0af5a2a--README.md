# GP001 → S1 左臂有线遥操与数采

各入口共用左臂七轴的编号、方向、1∶1 增益和 S1 校准 URDF。S1 通过 eno1 有线 IPv6 连接，GP001 通过 USB 连接本机。手臂轨迹只包含 S1 左臂七轴，两侧夹爪开度作为观测。绝对角模式另有显式的左扳机控制选项。带碰撞检查的原版使用当次实测腰部、头部、两臂和夹爪开度，并建模约 35 mm 的腕端连接座、二指夹爪和离地 68 cm 的无限桌面。首轮空载，现场结束其他运动任务，确认人员、线缆和工件在左臂及末端扫掠范围外，确保能操作物理急停。

## C 版绝对角闭环数采

### 左腕向下合力 2 N 保护

在接有 GP001 的电脑上使用独立入口。先检查本机的标定、校准 URDF 与启动包，再按需要查看 S1 实时读数或启动数采。

```bash
guard='/home/lsy03/文档/ChatGPT/读取额外的硬盘/s1_live_teleop/run_capture_left_absolute_50ms_c_g1_gripper_120mm_recheck_wrist_1p5_force_guard.sh'
bash "$guard" check
bash "$guard" preflight --seconds 30
bash "$guard" --execute --target-episodes 40 --seconds 3600
```

`check` 完全在本机运行。`preflight` 连接 S1 并保持手臂和夹爪只读，终端每秒显示左腕向下合力，保护状态变化时也会刷新。需要同步保存观测时可给 `preflight` 加 `--with-capture`。采集模式沿用腕部 1.5 倍限值、满开报零复读、左扳机及按键语音。

阈值使用腕力窗口在基座坐标系下显示的 **Sum 总力 Z 分量**，经标定去零偏，包含夹爪及负载的重力。向下为正，`down_n = −Sum.Fz`。例如显示 `Sum.Fz = −1.5 N` 时向下合力为 1.5 N，触发接触。空爪标定质量约 1.06 kg，静止悬空时预期约 10.4 N 向下；若另夹 1 kg 物体，预期约 20.2 N。刚碰桌时读数仍可能高于 2 N，因此这个数值用于判别**已明显卸载**。实际接触压力、制动超程还取决于负载、速度和接触刚度。先在只读模式对照 RViz 的标定总力，验证已知向上外力使 `down_n` 减小。侧向碰撞不能通过这一个垂直阈值可靠识别。

低于 2 N 时进入 `contact`，控制器拦截继续压入的左臂运动。需要退离时小幅上抬主手。只有经过运动学校核的向上退离轨迹才能放行。物体放稳后，可主动松开扳机张爪。连续三个不同源时间戳的样本达 3 N 后进入 `realign`，按关节表把主手对回左臂实测姿态，各轴偏差在 0.5° 内后恢复绝对跟随。运动学退离校核覆盖腕安装点 0.50 m 半径内的夹爪及工件，对超出这个范围的长件需重新核对几何覆盖。

S1 在控制采样和提交短段前检查腕力。50 ms 是轨迹段时长，实际停稳时间及峰值接触力需要现场测量。腕力或配套关节姿态过期、时间不同步或读取失败会结束保护会话，并对已受理的动作执行停稳流程。

采集时，`telemetry/control.jsonl` 的 `feedback.left_wrist_force` 含原始六维力、基座总力、补偿后的外力以及 `down_n`。`telemetry/left_wrist_guard.jsonl` 在状态转换或提交被拦截时记录当次腕力和处理结果。

### 满开报零复读版 · J5～J7 采用 J1 的 1.5 倍限值

在连接 GP001 的电脑上运行，采集目标为 40 条有效样本，会话上限为 3600 秒。

```bash
bash '/home/lsy03/文档/ChatGPT/读取额外的硬盘/s1_live_teleop/run_capture_left_absolute_50ms_c_g1_gripper_120mm_recheck_wrist_1p5.sh' \
  --execute --target-episodes 40 --seconds 3600
```

J5、J6、J7 各轴的参考速度上限为 2.25 rad/s，接合对齐、越限恢复和正常跟随时的参考加减速度均为 2.25 rad/s²。实测速度绝对值超过 2.61 rad/s，或持续超过 2.475 rad/s 达 150 ms 时触发停稳。这个入口沿用左扳机 0～120 mm 行程和满开报零复读。只传 `check` 可在本机查看七轴限值和夹爪配置。

当前腕部 1.5 倍入口默认从 **S1 扬声器**播报 G1 面包数采使用的四段 Vivian 语音。终端显示 `S1 采集语音已就绪` 后，可以按以下回执辨认按键结果。

| 按键 | 语音 | 播放条件 |
|---|---|---|
| 左固定键接合 | 左臂解除锁定 | 本次接合的第一条手臂跟随指令获 SDK 受理 |
| 左固定键暂停 | 左臂锁定 | 手动暂停已完成，如有在途目标则已确认停稳 |
| 左记录键开始一条 | 开始录制 | 录制窗口已建立 |
| 左记录键结束，或左取消键取消 | 结束录制 | 当前窗口已关闭；有效条数以屏幕进度为准 |

空闲时按取消键不播报。STOP 或故障会清除待播语音。音频通过独立有线 SSH 进程送往 S1 的 PCM2704 USB 输出，使用 40% 播放流音量。扬声器或音频连接不可用时终端会提示，采集仍可按屏幕状态操作。

### 0～120 mm 实机数采：满开报零复读版

在连接 GP001 的电脑上启动。该入口沿用 C 版手臂跟随、左扳机 0～120 mm 行程和录制按键。

```bash
bash '/home/lsy03/文档/ChatGPT/读取额外的硬盘/s1_live_teleop/run_capture_left_absolute_50ms_c_g1_gripper_120mm_recheck.sh' \
  --execute --target-episodes 40 --seconds 3600
```

当左扳机持续请求满开、左爪实测稳定在 120 mm 附近，随后突然反馈开度、速度和 effort 都为零并报告静止时，程序暂停提交新动作并复读。24 ms 窗口内第一份源时间戳更新的反馈必须确认左爪仍静止满开，与端点和上次可信开度的差均在 0.7 mm 以内。复读仍异常、窗口内没有新反馈，或恢复后 100 ms 内同类跳零复发，均进入原停稳保护。全扣后的正常 0 mm 反馈按原逻辑处理。

发生复核时，`telemetry/gripper_rechecks.jsonl` 保存上一份可信读数、首次零读数、复读结果和耗时；`result.json` 的 `open_zero_recheck_counts` 汇总各类结果。运行同一脚本并仅传 `check` 可离线检查映射与新选项。

### 移装 G1 二指夹爪的 0～120 mm 实机数采

在连接 GP001 的电脑上启动。该独立入口使用 C 版左臂跟随和数采，默认目标为 40 条有效样本，会话上限为 3600 秒。左扳机全扣请求 0 mm，半扣请求 60 mm，松开请求 120 mm。

```bash
bash '/home/lsy03/文档/ChatGPT/读取额外的硬盘/s1_live_teleop/run_capture_left_absolute_50ms_c_g1_gripper_120mm.sh' \
  --execute --target-episodes 40 --seconds 3600
```

看到 `PAUSED` 后，短按左固定键接合左臂。随后松开扳机启用左夹爪，持续松开会请求张到 120 mm。移装后这两个物理端点尚未在 S1 上实测。接合前请给夹爪全行程留出净空，保持物理急停可及。要离线查看映射，运行同一脚本并仅传 `check`。

### 移装 G1 二指夹爪的 0～120 mm 只读预演

`run_preflight_left_absolute_50ms_c_120mm.sh` 将左扳机全扣、半扣、松开映射到 0、60、120 mm。先在电脑上检查三个目标开度：

```bash
bash s1_live_teleop/run_preflight_left_absolute_50ms_c_120mm.sh check
```

连接 GP001 与 S1 后可读数 60 秒，同时记录相机和遥测：

```bash
bash s1_live_teleop/run_preflight_left_absolute_50ms_c_120mm.sh --seconds 60
```

这个入口以 `preflight` 运行，执行器写入关闭。终端分别显示扳机预演目标和夹爪实测开度，`telemetry/control.jsonl` 保存每帧的 `left_gripper.requested_width_m`，`capture.json` 以 `preview_gripper_120mm: true` 标识预演。这些记录用于核对映射。下面的实机 C 数采入口仍采用 7～76 mm。

### 实机 C 数采入口

在连接 GP001 的电脑上执行本机离线检查：

```bash
bash '/home/lsy03/文档/ChatGPT/读取额外的硬盘/s1_live_teleop/run.sh' check --tracking absolute-50ms-c --left-trigger-gripper
```

现场首轮从空载、主从角度接近且有净空的姿态开始，保持物理急停可及。左固定键接合会驱动左臂对齐，启用扳机后松开可驱动左夹爪张开。C 沿用本入口的无桌面、无自碰撞检测模式。单条试采用：

```bash
bash '/home/lsy03/文档/ChatGPT/读取额外的硬盘/s1_live_teleop/run_capture_left_absolute_50ms_c.sh' \
  --execute --left-trigger-gripper --target-episodes 1 --seconds 60
```

正式采集默认目标为 40 条有效样本、最长 3600 秒。将上面命令中的 `--target-episodes 1 --seconds 60` 改为 `--target-episodes 40 --seconds 3600`。短按左记录键开始或结束一条，左取消键取消当前条，STOP 结束会话。

| 参数 | A 现役入口 | B 时序对照设计 | C 独立入口 |
|---|---|---|---|
| 轨迹段时长、最短运动请求间隔 | 50 ms | 50 ms | 50 ms |
| 取样顺序 | 最后一次反馈之后可能等到提交时刻 | 按提交时隙安排主臂取样，最后一次反馈在到期后取得 | 同 B，按上一轮准备耗时最多提前 12 ms 取首份反馈及主臂输入，最后一次反馈读完即规划提交 |
| 各轴参考速度上限 | 1.5 rad/s | 1.5 rad/s | J1～J7 各 1.5 rad/s |
| 接合或越限恢复时参考加减速度 | 1.5 rad/s² | 1.5 rad/s² | 七轴各 1.5 rad/s² |
| 正常跟随时参考加减速度 | 七轴各 1.5 rad/s² | 七轴各 1.5 rad/s² | J3、J4 各 1.8 rad/s²，其余各 1.5 rad/s² |

B 是对照设计。本次交付 A 和 C 两个可执行的绝对角入口。C 在每次接合或恢复时显示平滑对齐。七轴目标与实测误差都在 3° 内、实测速度和当前参考段斜率相差都不超过 0.20 rad/s，并连续取得 3 个符合条件的新反馈后，切换到正常跟随。切换沿用上段参考位置与斜率。七轴实测超速保护与 C 工作参数独立，瞬时阈值 J1 为 1.74 rad/s、其余为 1.80 rad/s，持续阈值为 1.65 rad/s、150 ms。单段参考领先限制为 12°，参考偏差停机阈值为 15°。

C 在 `result.json` 的 `tracking_limits` 记录生效参数，在 `g1_timing` 汇总控制进程读完反馈到提交的中位数和 P95、提交间隔及跟随周期数。没有手臂回执的跟随周期也包含静止保持。每条已受理手臂动作含阶段、七轴限值、`feedback_read_to_submit_ms`。真机 worker 同时记录 WBC 调用时刻和 `feedback_read_to_wbc_ms`。端到端跟随效果使用同类动作的主臂目标与实测关节角比较。

## 绝对角对齐 · 连续采 40 条有效样本

在连接 GP001 的电脑上运行。下列命令显式启用左扳机控制左夹爪，目标为 40 条有效样本，会话上限 1 小时。

```bash
bash '/home/lsy03/文档/ChatGPT/读取额外的硬盘/s1_live_teleop/run_capture_left_absolute_50ms.sh' \
  --execute --left-trigger-gripper --target-episodes 40 --seconds 3600
```

看到 `PAUSED` 后短按**左固定键**接合。即使主臂静止，S1 也会从实测姿态平滑对齐。首条选主从角度接近、确认扫掠空间有净空的起姿。左扳机松开后接入夹爪控制。短按**左记录键**开始一条，再按结束该条。**左取消键**取消当前条。关节表每次刷新都显示待录制或正在录制的条目编号，以及有效条数、空窗口和已取消条数。编号包含所有尝试，进度只计正常结束且窗口内至少有一条左臂轨迹或左夹爪命令获 SDK 受理的样本。有效进度从 0/40 到 40/40 才自动停稳收尾，**GP001 STOP** 可提前结束。

新会话的 `telemetry/buttons.jsonl` 按序保存已解码的录制或取消事件。`master.jsonl` 里的布尔值表示该采样周期内出现过相应按键。按键日志记录电脑收到 USB 事件的时刻、S1 收包时刻和采用的窗口边界。程序从 S1 收包时刻减去事件在电脑端等待发包的时间，估计 S1 时钟上的按键时刻。该估计含单程网络延迟。迟到按键的边界会避开已经确定归属的动作。同一 USB 帧同时报两个键时记下 `same_frame_both`，按取消处理。手臂与夹爪回执之间也可能发生按键，夹爪记录有自己的 `episode_id`。空窗口、取消和中断的尝试保留在 `capture.json`。短测可显式指定 `--target-episodes 1 --seconds 60`。

`absolute-50ms` 使用固定零偏置，J1～J5、J7 同向，J6 反向。例如 GP001 J6 保持 +30°，S1 的 J6 将从当前位置向 −30° 运动。零偏置取自厂商仿真示例，真机绝对零位和对位手感需现场核对。沿用 50 ms 自适应短段、1.5 rad/s 参考速度上限、1.5 rad/s² 参考加减速和实测保护，接合与跟随均无桌面或自碰撞计算。

每次先按 S1 校准关节上下限（各端留 3°）检查完整七轴目标。任一轴越限就拒发整帧，有在途目标时清除左臂目标并确认停稳。七轴目标全部回界后，接合中的左臂用最新主臂输入和实测关节反馈续跟。手动暂停后需再次按固定键。越限帧在 `telemetry/control.jsonl` 记录触发轴、目标角、实测角和允许区间，该帧的 `accepted_action` 为空。若执行过清除并确认停稳，记录 `clear_confirmed` 和 `clear_and_settle_ms`。等待期间电脑继续监测有效 USB 帧、跳变与断流。

### 左扳机连续开合

绝对角模式的 `--left-trigger-gripper` 选项默认关闭。启用时，左固定键接合左臂后先松开一次左扳机。该帧完成夹爪接合，随后有效帧按扳机位置连续控制开度。持续松开时也会朝张开目标运动。左臂保持静止时，夹爪仍可单独开合。右夹爪只读取反馈。

| 左扳机读数 | 左夹爪目标开度 |
|---|---|
| 全扣，0～0.04 | 7 mm |
| 半扣，0.35 | 41.5 mm |
| 松开，0.66～0.70 | 76 mm |

中间区间线性映射。SDK 接收非阻塞位置命令。C 版左扳机的跟踪速度为 60 mm/s，A 版跟踪及两个版本的停机保持命令均为 30 mm/s。effort 参数为 5 N·m。7～76 mm 取 SDK 文档中长、短行程 S1 夹爪的共同范围。实际安装型号、有效行程、夹持力和停稳效果均需现场验证。[本机 S1 SDK 接口说明](</home/lsy03/Lsy03_document/galbot_s1_SDK_learning/third_party/GalbotSDK_official_full/galbot_sdk/linux-x86_64-gcc940/lib/python/galbot_sdk/s1/__init__.pyi:2296>)

C 版受理反向目标后允许短暂制动。窗口从首次换向回执起计 200 ms，继续向同一方向调整目标沿用原窗口。沿旧方向的允许位移取旧目标剩余距离、按源时间计算的可达距离和 12 mm 三者中的最小值，另计 0.7 mm 开度测量容差。反馈确认已朝新目标移动后立即恢复常规行程检查。到期时可停在已观测到的开度，若继续沿旧方向漂移超出容差，则触发夹爪保护。

若扳机在夹爪运动中将目标调近，夹爪可能在两次下发之间越过新目标。C 版用开度反馈识别这次越过，只允许近期已受理旧目标仍可解释的制动余程。对应窗口从旧目标被替换的回执开始计时。

手动暂停、关节越限或夹爪保护暂停时，程序对已接管的左夹爪按实测开度请求保持。SDK 受理后，左夹爪只需提供跨越至少 350 ms 的新反馈。即使它仍在开合，或实测开度与保持目标有偏差，原会话也可以继续。暂停记录的 `left_gripper_hold.verification` 为 `feedback_only`，`confirmed: false` 表示此次只验证了反馈更新。自动等待解除后用最新扳机值续跟，手动重新接合需再松开一次扳机。

GP001 STOP、断流、会话退出和腕力保护主动制动时，对接管的左夹爪确认实际停稳，并核对保持目标与实测开度。

`telemetry/master.jsonl` 记录原始扳机。`telemetry/control.jsonl` 的 `left_gripper` 分别记录映射目标、接合状态及 SDK 已受理的夹爪命令，实测开度在 `feedback.grippers.left.width`。会话和各条样本用 `accepted_left_gripper_commands` 单独计数，左臂七轴轨迹仍使用原计数。之前的采集文件可以继续使用原审计入口。

在项目目录进行本地离线检查和模拟验收

```bash
bash s1_live_teleop/run.sh check --tracking absolute-50ms --left-trigger-gripper
source /opt/ros/humble/setup.bash
PYTHONNOUSERSITE=1 /usr/bin/python3 -B -m unittest discover -s s1_live_teleop -p 'test_left_trigger.py'
```

## 相对角跟随 · 按 G1 的 50 ms 节拍试采一条

将 GP001 通过 USB 接到电脑，S1 接有线网。在这台电脑的终端运行

```bash
bash '/home/lsy03/文档/ChatGPT/读取额外的硬盘/s1_live_teleop/run_capture_left_g1_50ms.sh' \
  --execute --target-episodes 1 --seconds 60
```

看到 `PAUSED` 后短按**左固定键**接合，再按**左记录键**开始一条。小幅移动左臂，第二次按记录键结束该条，程序会自动停止遥操并写完文件。**左取消键**把当前条目标记为已取消，可以重新录一条。**GP001 STOP** 随时结束会话。60 秒从相机就绪、左臂通过静止检查后开始计。

`g1-50ms` 以接合当下的 GP001 和 S1 实测姿态为锚点，J6 反向。接合和跟随都跳过桌面及自碰撞计算。活动范围使用 S1 校准关节限位，左臂各端留 3° 余量。首条在已经确认有净空的区域内空载小幅操作，保持物理急停可及。

S1 根据新的 GP001 输入和七轴反馈生成 50 ms 短段，参考速度上限为 1.5 rad/s，加减速上限为 1.5 rad/s²。保留实测超速、跟随偏差、输入与反馈时效及其余关节运动监控。按操作者要求，遥操作过程中底盘速度超限不再触发停机；底盘移动时手臂仍可能继续运动。启动静止预检和停机确认仍检查底盘速度。终端的“左已受理”列显示 SDK 最近受理的短段终点。每个动作的请求、回执时刻写入 `telemetry/control.jsonl`。会话结束时，`result.json` 的 `g1_timing` 汇总同一次连续跟随中的回执间隔，含保持静止后再次移动的间隔。

头左 RGB、左腕 RGB、左腕深度和遥测均按下文“录制与结果”保存。试采后检查 `capture.json` 中的 `episode_progress.ended_with_actions` 为 1，同时核对 `result.json` 的停止结果。可在本机用 `bash s1_live_teleop/run.sh check --tracking g1-50ms` 离线检查校准文件、映射和启动包。

## 原版 50 ms 自适应左臂数采

GP001 接本机 USB，S1 接有线网。先退出占用 GP001 的 RViz 预演。在本机终端运行

```bash
bash '/home/lsy03/文档/ChatGPT/读取额外的硬盘/s1_live_teleop/run_capture_left_adaptive.sh' \
  --execute \
  --target-episodes 40 \
  --seconds 3600
```

启动时自动检查相机和真机反馈，看到 `PAUSED` 后可以操作按键。终端每秒以 G1 带边框表格显示左侧 J1～J7 的 GP001 实测、映射目标、短段有效目标、S1 实测、差值和检查结果，单位为度。被拦截的整帧在「左有效」列显示空值，触发轴列出当前允许范围。表底同时显示两侧夹爪开度。**左固定键**接合或暂停左臂，**左记录键**开始或结束一条，**左取消键**取消当前条，**GP001 STOP** 停止并结束会话。默认使用 50 ms 自适应跟随，目标按 S1 校准关节的绝对限位和碰撞检查放行。只将正常结束且有 SDK 受理动作的窗口计入目标，空窗口、取消和中断分别保留。这个带碰撞检查的入口达标后仍可继续操作，急停或到时会结束会话并收尾。

头左 RGB、左腕 RGB 和左腕深度在整个会话持续落盘。录制键标记每条样本的起止时间。按 1280×720、16 位深度、约 15 Hz 估算，一小时深度原始数据约 **100 GB**，另有 RGB 与遥测。终端启动时显示 S1 采集盘可用空间。保存路径和 `RUN_ID` 也会在终端打印。达到预留空间下限时程序结束跟随并收尾。

## 启动命令

以下命令均在连接 GP001 的电脑上执行。

```bash
S1_LIVE='/home/lsy03/文档/ChatGPT/读取额外的硬盘/s1_live_teleop/run.sh'

# 离线检查映射、模型和碰撞，无需设备
bash "$S1_LIVE" check

# 本机验证 GP001 固定键和 STOP
bash "$S1_LIVE" buttons --seconds 60

# 验证真实反馈、GP001 按键和三路原始数据，无运动
bash "$S1_LIVE" preflight --with-capture --seconds 30

# 首轮真机左臂低速遥操
bash "$S1_LIVE" run --execute --seconds 45

# 真机左臂遥操与录制
bash "$S1_LIVE" capture --execute --seconds 120
```

`run` 和 `capture` 启动时是 `PAUSED`。左固定键短按接合或手动暂停，接合时记录真实左臂和 GP001 的当前位置。握持稳定后小幅操作。目标按角度增量 1:1 计算，J6 反向。默认按 S1 校准关节的绝对限位检查，各端留 3° 余量。显式传入 `--range-deg` 时，可另外把每轴活动限制在接合起点的 0.5～10° 范围内。控制提交为按位置和时间生成的 0.30 秒轨迹，参考峰值 0.025 rad/s。每次只允许一条在途轨迹，下一条从新的实测起点和通过检查的主臂目标生成。

超限或检测到自碰撞、桌面风险时跳过整帧，终端显示原因和相关部件。已有在途轨迹时调用软件停止并检查停稳。下一帧的目标和从实测姿态出发的路径均通过后，使用接合时的原锚点继续跟随。主动暂停后需按左固定键重新接合。模型中普通间隙 20 mm，躯干与第二肩壳采用预演的 5 mm。主臂失联、反馈陈旧和命令异常会结束本次会话。

本机 `buttons` 检查出现 `BUTTONS_READY` 后，短按左固定键并松开，终端应显示一次 `FIXED_KEY FOLLOWING`。再按 GP001 急停键，终端应显示 `GP001_STOP` 并结束。这验证 USB 按键到本机程序的链路。调试左右两个急停键时分别运行一次检查。

待机时夹爪变化会继续显示。跟随中检测到夹爪移动或开度突变时，程序进入 `GRIPPER-HOLD` 并停止提交左臂目标。夹爪反馈重新稳定且当前开度下的碰撞检查通过后，沿原接合锚点恢复。报警包含夹爪侧别、实测开度、参考开度、速度和移动标志。

待接合时可以调整主臂姿态。按左固定键会用当时的两侧实测姿态建立相对映射。跟随中相邻控制采样出现超过约 11.46° 的跳变时，会停机并记录 `gp001_joint_jump` 以及发生跳变的关节和角度。

GP001 STOP 或 Ctrl+C 结束会话。有在途轨迹时程序调用 SDK 的 `stop_trajectory_execution()`，其作用范围是各关节组的在途轨迹。终端和 `result.json` 报告停止回执和实测停稳情况。按 GP001 急停时，`reason=gp001_stop` 表示会话收到按钮事件。`stop_outcome=confirmed` 表示 SDK 接受停止请求且实测停稳，`no_inflight_trajectory` 表示触发时没有在途轨迹，`unconfirmed` 表示停稳尚未确认。出现异常运动时使用物理急停。厂商校准模型、连接座盒体和桌面平面决定几何检查的覆盖范围。线缆、人员和现场工件由操作者确认。真实控制器的跟随与停止效果需要现场验证。 [S1 SDK 1.10.0 轨迹与停止接口](https://developer.galbot.com/docs/SDK/1.10.0/s1/en/api_python_reference/#stop_trajectory_execution)

如果会话在显示 `PAUSED` 前结束，查看结果中的 `phase`。在 `stationary_preflight` 阶段，`stillness.blocking_check` 会指出具体没通过的检查，`stillness` 同时保存各组轨迹状态、底盘和关节速度，以及两侧夹爪状态。可用 `preflight --with-capture --seconds 10` 在无运动模式复查。

## 50 ms 自适应左臂跟随

可加 `--tracking adaptive-50ms`。该模式从 G1 面包数采的领先量、增长趋势和反馈年龄限速逻辑移植，生成带离散加减速限制的相邻短轨迹。S1 使用 **50 ms 线性覆盖段**和 WBC `request_target` 回执。上一段成功受理满 50 ms 后，S1 才读取下一轮送交 PC 做碰撞检查的第一份反馈。PC 放行后，S1 再读一次反馈，复核通过才下发。实际间隔受 SDK 应答和碰撞计算耗时影响，需要用采集日志核对。参考速度和加减速分别对齐 G1 面包版的 **1.5 rad/s** 和 **1.5 rad/s²**。参考下一段端点相对实测最多领先 12°，参考偏差超过 15° 时停机。逐轴实测瞬时超速阈值取校准 URDF 上限与 1.80 rad/s 的较低值，持续超速阈值为 1.65 rad/s（150 ms）。 [S1 SDK WBC 请求接口](https://developer.galbot.com/docs/SDK/1.10.0/s1/en/api_python_reference/#request_target)

每帧检查相对映射的完整目标路径和实际短轨迹。后者包含平滑参考起点、终点及下发前实测复核允许的姿态变化。超限或碰撞时停止产生新段并向 WBC 清除左臂目标，确认停稳后沿原接合锚点恢复。GP001 STOP、断流和控制异常走原来的会话停止流程。STOP 清除在途目标后结束会话，重新运动需要现场确认 S1 控制器恢复。采集的 `accepted_action` 只在 WBC 返回无错误时写入，字段包含参考速度、提前限速指标、反馈年龄及请求回执耗时。

```bash
# 无运动预检，可按左固定键核对候选轨迹和碰撞报警
bash "$S1_LIVE" preflight --tracking adaptive-50ms --with-capture --seconds 30

# 预检通过后，由现场操作者空载验证跟随与 STOP
bash "$S1_LIVE" run --execute --tracking adaptive-50ms --seconds 45

# 确认跟随方向及停稳回执后，试采一条
bash "$S1_LIVE" capture --execute --tracking adaptive-50ms --seconds 60
```

如需使用 300 ms 到位跟随，可显式指定 `--tracking settled-300ms`。

关节表里的“PC预检通过”表示该帧候选路径通过了电脑端检查。S1 在提交前会再次采样。如果复核时实测关节离开已检查区间，程序结束会话并执行停止流程。新版 `result.json` 和终端结果中的 `halt_detail` 会列出输入帧序号、两次读取相隔的毫秒数，以及每个越界关节的前后实测角度、允许区间和超出量。

## 录制与结果

短按左记录键开始一条，再按结束。左取消键取消当前条。已取消或退出时仍未结束的条目保留状态。原始流持续落盘，按键建立 episode 时间窗口。数据保存于 S1 本机 `/home/galbot/ie_lab/data/s1_live_teleop/<RUN_ID>/`。启动终端会打印 `RUN_ID` 和目录。

- `sensors/` 保存头部左 RGB H.264、左腕 RGB H.264、左腕原始 16UC1 深度，以及可用的原始相机标定消息。每个源保留源时间戳、接收时间和原始包哈希。
- `telemetry/` 保存机器人反馈、采样到的 GP001 输入与按键、目标、报警和 episode。只有 SDK 返回成功的真实提交才写入 `accepted_action`。字段表示 SDK 受理，实际姿态使用反馈核对。
- `capture.json` 和 `result.json` 保存文件与会话状态、动作计数和停止结果。采集格式为原始会话，曝光同步与训练转换待验收。

原件拷到本机后可离线校验。

```bash
bash "$S1_LIVE" audit /绝对路径/已关闭的采集目录
```

启动器使用先前部署的固定 SDK 1.10.0 数采镜像，在独立容器加载本项目的会话脚本。现有有线 shadow 发布的镜像 ID 来自其 `DEPLOYED.json`。凭据由本机 GP001 读取器和有线 SSH 使用。一个会话持有 S1 的控制锁。

## 本机 G1 节拍预演

`g1_follow_preview.py` 在电脑上按 50 ms 周期运行关节仿真，使用 S1 的七轴映射、关节限位和自适应加减速，复用 G1 的新输入判定。手臂反馈由理想线性插值生成，全程无碰撞几何计算。固定键接合或暂停，记录键标记模拟样本窗口，取消键取消当前窗口，GP001 STOP 退出。所有输出标记为 `joint_simulation`。

```bash
cd '/home/lsy03/文档/ChatGPT/读取额外的硬盘/s1_live_teleop'
/usr/bin/python3 -B g1_follow_preview.py --gp001 --seconds 60
/usr/bin/python3 -B g1_follow_preview.py --demo --seconds 3
```

用 `--session 本地S1会话目录` 可从已保存的第一帧反馈初始化虚拟左臂，重放该目录的主臂输入。加 `--output 新文件.jsonl` 可保存模拟位置、目标和 episode 标记。回放结果中的段间隔使用虚拟时钟，USB 模式使用本机单调时钟。S1 电机、相机和 SDK 的运行数据只在真机会话中产生。