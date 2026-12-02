# 2026-11-18 S1 有线遥操与数采：无运动联调记录

## 范围

用户授权独立容器适配、保护原工程、先无运动影子联调，真实动作另行确认。本版无 execute 入口；SDK会话只初始化显式HEAD_IMU和读取状态，原始相机/标定通过被动EmbOSA订阅。没有acquire/start/switch/stop控制器或发送机械臂/夹爪命令。

本地独立目录：/home/lsy03/文档/ChatGPT/S1  VLA 控制/wired_capture_20261118。
远端独立项目：/home/galbot/ie_lab/projects/s1_wired_capture_20261118。
镜像为s1-wired-capture系列，当前发布见本地DEPLOYED.json；每个版本有源文件SHA清单、固定image ID及PC侧源码快照。
原有S1遥操、joint_tools与G1项目不改写。操作说明见USAGE.md。

## 实测通过

- GP001初始10秒：940帧，原监视器0无效；新decoder接受939帧、过滤1重复，平均约95.81Hz。
- 单元/进程/生命周期测试：117项本机通过；首版独立arm64镜像117项通过。最终镜像测试日志另存reports。
- 有线复核：本机eno1，链路本地IPv6到S1 eth0，SSH_CONNECTION核对两端接口；最初eno1 NO-CARRIER，用户重新插线后恢复。前期上传构建显式用了Wi-Fi管理通道，不计作有线联调。
- S1本机30秒联合影子capture_local_02：3000周期、两次接合/制动/暂停，最大周期17.23ms；三路视频/深度各451包；7349条原始记录逐条哈希通过；两端进程退出0。
- wired_gp001_01：真实GP001→有线SSH→S1实际反馈和相机，60秒6000周期，全程PAUSED，最大周期14.88ms，保守输入年龄最大72.45ms/P95约59.99ms。桥两端退出0，采集complete。
- wired_buttons_02：用户实际按键3分钟，18000周期；左记录3次、左取消1次、左固定2次；状态PAUSED→FOLLOWING→BRAKING→PAUSED，最终PAUSED。第一条ended、第二条cancelled。机器人服务退出0，运动命令0。51196条记录完整性通过，原始文件另存FILES.sha256.json。
- 上述最终按键采集包括头左RGB2702包、左腕RGB/深度各2699包，三路camera_info分别同数量；写盘队列dropped=0、pending=0，无重复传感器源时间戳。
- PC外层shell在该3分钟结束时退出2，输入Python报告receiver_eof且cleanup_errors=[]；原因是本次开发在shell运行期间修改其文件。已增加每次发布的PC源码快照，并在冻结版本短测验证退出；不抹除原退出异常，不将当轮桥整体记为退出0。

## 失败证据

- capture_local_01：1000周期影子计算通过，厂商库覆盖SIGTERM处理导致正常收尾误判传感器停更；修复后capture_local_02通过。
- wired_buttons_01：用户接合后候选参考与静止实机差达到0.100635rad，超过既有0.10rad限制，FAULT退出；活动episode标interrupted。保留保护值，不放宽。影子模式真实机器人不跟随候选参考，因此主臂变化会触发该路径。随后按键测试先在PAUSED中完成录制/取消，再短暂接合暂停通过。
- 所有失败记录保留在远端同名RUN_ID目录和本机reports，未覆盖。

## 原始图像与时间边界

30秒批次H264解码实际得到头左896×672、腕部1280×720图像；深度为原始16UC1、scale=1000（每米1000单位），示例有效像素约82%，仅代表当时场景。头部与腕部实时视频源均约15Hz。头部原seq步长2与厂商日志中30Hz时间源/15Hz视频相符，不能将每个序号缺口简单计为录制丢帧。

H264包数与可解码帧数不同：30秒批次451包分别解出446/448图像，原始包完整保留；后续训练须处理开头关键帧依赖及逐帧PTS映射。camera_info现已采到完整原消息，但没有在本轮认证RGB-D配准/标定精度。
原始header、源时间、接收epoch/monotonic、序号和完整消息均保存；GP001源时钟语义仍标unverified，不用跨机monotonic直接相减。传感器物理曝光同步仍未验收。

## 数据与动作标签

影子会话全程记录原件，episode按键标接收单调时钟窗口；暂停录制也只用于诊断。实际S1反馈、候选参考和GP001原始输入分别保存；accepted_action=null、accepted_actions=0、training_ready=false。不能把这些影子会话当真实示教或直接生成有效训练action。

下一阶段需要另行完成真实执行/停止看门狗与控制权验收、GP001→S1关节方向比例标定和夹爪动作合同，再取得具体动作确认。当前保留S1保守平滑配置，没有把G1的1.5rad/s参数推广到S1。