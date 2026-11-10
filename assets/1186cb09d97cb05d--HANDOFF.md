# GP001接入检查暂停记录 — 2026-11-06（Asia/Shanghai）

用户明确要求先关闭GP001，下午再继续。已结束本次检查，不再采集或启动S1会话；没有设置定时任务或自动恢复。

## 停止状态

- 本次GP001输入容器、SSH桥接和S1影子容器均已退出。
- 最后检查 `/dev/ttyACM0` 无占用。
- S1无本次新增运行容器；原4个容器的身份/镜像/启动记录与上轮一致。
- 核对的386个原S1文件无变化。未停止原PC训练/模型服务。
- S1运动命令为0，全程PAUSED；没有执行按键测试、注入点击、标定或真机运动。
- GP001实际断电由用户操作，本记录不声称已经断电。

## 已验证

USB: 0483:5745，Galbot Remote Operate ComPort，稳定设备路径：
`/dev/serial/by-id/usb-Galbot_Galbot_Remote_Operate_ComPort_206F33685052-if00` → `/dev/ttyACM0`。

复用G1的只读 `teleoperation.gp001_input_monitor` 和现有PC镜像，认证由 synthnova-auth 的现有环境提供，未保存凭据值。

20秒记录实际19.807秒、1880帧，94.865Hz；当前S1 decoder接受1878帧、忽略2重复、0错误。间隔P95=10.386ms、max=20.446ms。左七轴名称/有限值正确。左固定键全程2、点击0、STOP0，符合用户“先只检查数据与影子链路，按键稍后测”的要求。

真实GP001→SSH→S1真实SDK影子已连通，运行604tick、接收501个合法协议帧，全程PAUSED。约6秒时挑战年龄160.451ms超过150ms租约：接收间隙117.298ms，发送间隙10.005ms，保护触发退出。不能称30秒测试通过，不放宽门限以掩盖问题。

## 继续时

1. 用户重新打开/连接GP001后，先确认串口和占用，不自动恢复旧会话。
2. 优先解决或验证PC到S1的稳定网络；上一轮出口为wlp8s0 Wi-Fi，独立会话IPQoS=none仍有尾部超时。
3. 按键测试仍未做；用户再次明确准备好后再给测试窗口。
4. 厂商S1仿真示例对J6取反：`example/04_teleoperation/s1/01_gp001_s1_remote_control.py` 的 REVERSED_ARM_JOINT_INDEX=5。仅是仿真证据，尚未改动当前映射或当作真机标定。
5. 主臂raw velocity在静止记录中有较大峰值，当前程序仅用position；后续不得未经核对直接拿raw velocity作前馈。
6. 真机执行/停止入口、控制权、工作区和具体运动确认仍待完成。现部署版本继续为无运动联调版。

当前S1 release：`/home/galbot/ie_lab/projects/s1_left_teleop_20261106/releases/20261106_d2ef3ebe08c2`。

证据：`input_summary.json`、`baseline_01/frames.jsonl`、`shadow_01/bridge.json`、`shadow_summary.json`、`preservation_check.json`。