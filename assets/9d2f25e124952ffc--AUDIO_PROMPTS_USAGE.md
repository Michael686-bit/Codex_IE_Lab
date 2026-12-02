# 面包遥操：温和提速＋六段语音提示

已确认的温和提速基线存档：`releases/teleoperation/left_bread_mild_20261114_v1/`，逐文件校验和压缩包位于同目录及其旁边。基线保留速度1.5rad/s、参考加减速1.5rad/s²、100ms、smooth、tracking、左臂left8与夹爪60mm/s。

带语音的新入口：

```bash
bash '/home/lsy03/文档/ChatGPT/VLA G1 项目/teleoperation/run_capture_left_bread_mild_audio.sh' \
  --execute \
  --target-episodes 40 \
  --seconds 3600
```

原 `run_capture_left_bread_mild.sh` 仍是不启用音频的对照入口。给带语音入口添加 `--dry-run` 仅检查配置，不连接G1、不播放、不修改音量。已经运行的旧进程不会自动切换，需要结束采集、暂停并退出，再启动新入口。

| 提示音 | 触发条件 |
|---|---|
| 左臂解除锁定／右臂解除锁定 | 该侧正式跟随的首条运动指令成功下发 |
| 左臂锁定／右臂锁定 | 该侧暂停保持指令及相应夹爪保持处理成功 |
| 开始录制 | 录制连接的后台启动完成，发出 `episode_raw_ready` |
| 结束录制 | 本条录制落盘并产生 `episode_finalized`；正常结束和取消录制均播放 |

当前入口固定仅左臂，因此只会正常触发左臂两段及录制两段。右臂两段的事件映射已实现，仅在启用右臂的双臂采集使用音频功能时触发，不会因此启用右臂。开始准备、按键但条件不满足、录制启动失败不会提前播放成功提示；急停或控制异常会清除待播提示。

六段 Vivian 文件和哈希清单位于 `teleoperation/audio_assets/vivian_v1/`；机器人文件位于 `/home/galbot/vivian_prompts_20261114_n4f3fORl/`，播放通过已验证的PCM2704 USB音频输出。默认会话音量40%，与此前现场确认一致；音频后台启动时记录原音量，正常退出、连接关闭或心跳丢失时尝试恢复。启动时若扬声器静音或已有其他播放流，不会更改音量，语音功能会停用并记录原因。可在命令末尾指定 `--audio-volume-percent 30` 等1～100的整数调整。

音频由独立主机后台进程读取控制日志事件，通过独立SSH进程在机器人上播放。机械臂控制循环不等待音频连接、播放、队列或音量操作；音频失败只影响提示。相同状态的旧提示会被替换，状态反转会打断过期提示，避免延迟播报。语音提示是状态提示，不等于物理静止确认；按键、控制器和记录终端的状态仍应正常观察。

终端输出新会话目录后，音频状态和错误记录在该目录的 `audio.log`；`audio_ready`表示机器人端文件与输出已检查且音频后台就绪。每次播放会有 `playback_started`、`playback_finished` 等记录。恢复音量成功后记 `volume_restored`。新版本的真实触发与现场音量还需实机试用确认；本次开发只执行了远端只读检查，没有播放或控制机器人。

## 自适应50ms带语音入口（2026-11-14）

新增 `run_capture_left_bread_adaptive_audio.sh`，保留原温和版和本文件原带语音入口。新入口固定速度上限1.5rad/s、参考加减速1.5rad/s²、50ms轨迹段、smooth接入和adaptive反馈模式；六段音频、40%默认音量、left8、夹爪60mm/s和独立音频进程继续使用。

```bash
bash '/home/lsy03/文档/ChatGPT/VLA G1 项目/teleoperation/run_capture_left_bread_adaptive_audio.sh' \
  --execute --target-episodes 40 --seconds 3600
```

轨迹生成、SDK目标段长、下发调度及控制日志period_s均使用50ms。根据当前方向上的参考领先量、下一段位移、过滤后的领先量增长趋势以及反馈年龄留出提前降速余量；风险指标高时平滑降低请求速度，恢复后允许重新加速。风险指标6.5°开始限速、10°收速至零；这是组合指标而非单纯的实测角差，也不是正式安全证明。参考斜率每段变化不超过0.075rad/s，正常减速仍受1.5rad/s²限制。保留12°下一段窗口、15°参考偏差停止、300ms反馈/输入超时、URDF保守限位及急停；已无法满足约束时仍停止，不绕过保护。

新日志command_attempt包含governor风险指标、速度上限、提前限速关节和反馈年龄，启动参数及事件记录50ms和adaptive。当前没有使用未经校准的主臂速度前馈。启动预览应显示 `轨迹段：50ms`、`误差趋势提前限速（adaptive）` 和音量40%。

离线测试覆盖用户J3故障状态的单步、后续反馈冻结、快速反向、限位、0/50/100ms反馈延迟模型、左右输入错相、数据过期、暂停、急停和音频事件。这些模型与故障单步不能证明实际50ms SDK执行质量或真实动力学；尚未连接机器人验证。结果见 `reports/g1_adaptive_50ms_20261114/validation.json`，修改前源码位于同目录的 `source_before/`。原带语音入口 `run_capture_left_bread_mild_audio.sh` 仍默认100ms和原tracking模式，可直接作为对照。