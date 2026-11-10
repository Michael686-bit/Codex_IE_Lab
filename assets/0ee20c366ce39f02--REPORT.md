# S1左臂遥操隔离部署与无运动验收（2026-11-06）

本轮已将新程序部署到17号S1的独立目录和arm64容器镜像，并完成真实关节读取、本机影子链路、跨机合成链路和106项测试。**尚不能宣称真实GP001遥操作可用**：主臂未接入，Wi-Fi仍有超期尾部延迟，真实控制/停止/工作区验收未做；本版没有运动执行入口。

## 最终部署

- 镜像：`s1-left-teleop:20261106_d2ef3ebe08c2`
- Image ID：`sha256:daa85c2a3b2d921fd0c297108a345ca44b1335e18ba2e76b397e2f33d6322634`
- release：`/home/galbot/ie_lab/projects/s1_left_teleop_20261106/releases/20261106_d2ef3ebe08c2`
- 当前版本记录：`/home/galbot/ie_lab/projects/s1_left_teleop_20261106/CURRENT.json`
- 独立数据：`/home/galbot/ie_lab/data/s1_left_teleop/`
- 本地/远端发布文件核对：38项哈希一致。
- 镜像继承固定SDK1.10.0基础层，未升级S1宿主Python或SDK。PC复用G1原有镜像，不重建59GB环境。

## 原程序保护

前后对比的386个原工程/SDK/模型文件哈希全部一致；原4个服务容器ID、镜像、启动时间及restart_count全部一致。没有新增残留运行容器，没有停止或重启原服务。检查范围与原始结果见`originals_before.json`、`originals_after.json`、`preservation_check.json`。

新容器非root、rootfs/config只读、capabilities全删除、无privileged/自动healthcheck；可写区域仅独立输出和私有tmpfs。SDK只读模式在宿主持有原control.lock。退出只按本次私有cidfile清理，不按名称删除其他容器。SSH均为独立短会话，已结束。

## 验证结果

| 项目 | 结果 | 边界 |
|---|---|---|
| 本地回归 | 106/106通过 | fake SDK/协议/数学/生命周期/launcher |
| S1容器回归 | 106/106通过 | 无网络、无真实SDK初始化 |
| S1真实反馈3秒 | 298次轮询，各轴151个不同源时间戳；年龄1.75–21.93ms | 约50Hz源反馈；轮询约99Hz，不是100Hz真实执行 |
| S1本地真实SDK影子10秒 | 1000tick，最大周期10.41ms，两次跟随/制动/暂停，最终PAUSED | 合成主臂+真实反馈，只计算would_send |
| 跨机合成链路30秒 | 3000tick、2991个接受帧，最大保守年龄142.48ms，最终PAUSED | 本地PC容器→SSH→S1模拟反馈；不是实机跟随 |
| 跨机真实SDK影子 | 未通过网络稳定性 | 挑战年龄184.02ms超过150ms，拒绝继续；硬件命令0 |

新平滑器保持0.15rad/s、0.3rad/s²、2rad/s³限制。S1上小幅0.02rad/0.25Hz正弦稳定相位滞后613.8→31.7ms；原完整七轴演示J1峰差610→260ms。新重规划计算P95约6.3–6.6ms（20Hz重规划，100Hz采样），不能推广为所有输入≤100ms或物理运动性能。详见`s1_tracking_benchmark.json`。

## 网络发现与失败保留

当前路由：`10.34.216.17 dev wlp8s0 src 10.34.216.132`，使用Wi-Fi。10次ping RTT5.883–9.402ms无丢包，仍不排除控制数据尾部延迟。默认SSH两次失败，其中一次接收间隔204.3ms、发送间隔10.0ms、挑战年龄331.4ms；并非仅CPU主循环过慢，故障前最大tick约10.7ms。

本次独立会话使用IPQoS=none后10秒和30秒合成链路通过，但后续真实SDK影子仍发生117.7ms接收间隙、184.0ms挑战年龄；不能把QoS当成已证明根因或完整修复。没有放宽150ms租约或将迟到数据伪装成新鲜。各次失败/成功summary与stderr均保留。

首轮容器测试的7个launcher mock测试因/tmp noexec失败，已改为仅test模式使用独立/output临时目录，生产/tmp权限未放宽；随后完整106项通过。

## 当前操作入口

在上面的release目录执行：

```bash
bash deploy/run.sh test NEW_TEST_ID
bash deploy/run.sh demo NEW_DEMO_ID --tracking predictive
bash deploy/run.sh observe NEW_OBSERVE_ID --seconds 3
bash deploy/run.sh local-shadow NEW_SHADOW_ID --seconds 10 --tracking predictive
```

observe/local-shadow初始化真实SDK只读会话并持有公共锁；没有空set默认相机初始化，仅显式HEAD_IMU。所有入口均不发送运动命令。启动器拒绝覆盖已存在的RUN_ID。

跨机命令与GP环境见本地`docs/deployment.md`和`docs/pc_environment.md`。GP001真实输入需要串口及原有SynthNova环境，目前电脑未发现ttyACM/ttyUSB/by-id设备。

下一步需接入GP001，优先用稳定有线链路重测，然后验证关节方向/比例、控制权、流式停止/独立watchdog及工作区，准备具体小范围动作再取得当步确认。数采、模型控制未在本阶段实现。