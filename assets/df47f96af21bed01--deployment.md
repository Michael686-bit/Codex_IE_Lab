# S1 独立容器部署

用户要求保护现有S1程序，复用已跑通G1流程。本实现不修改原G1项目，也不覆盖S1现有服务、源码、镜像标签或系统Python环境。

## 部署位置与镜像

- S1项目：`/home/galbot/ie_lab/projects/s1_left_teleop_20261106/releases/<内容版本>`。
- S1独立输出：`/home/galbot/ie_lab/data/s1_left_teleop/<RUN_ID>`，每次拒绝覆盖。
- 新镜像标签：`s1-left-teleop:20261106_<内容摘要>`；运行时从release的`IMAGE.json`读取完整image ID。
- 固定S1基础镜像：`sha256:94d47b24356b99137159b2a131847c103f7eb209c46bcd218b1d75d9527ac3d7`，arm64、Python3.8、SDK1.10.0。只新增COPY层，不修改旧image。
- 电脑复用已有G1镜像完整ID：`sha256:fe3f46c4d664f8cb45b428274a4cbc6945aa498b2681e3b724a056baec107922`，amd64。GP输入和S1 SDK分处两台机器，不能把amd64镜像复制到S1运行。

`RELEASE.json`记录源文件哈希，`IMAGE.json`记录构建结果。部署器不修改系统服务，不设置自动启动，不运行现役工程启动器。

## 可运行入口

在对应S1 release目录：

```bash
bash deploy/run.sh test test_001
bash deploy/run.sh import-check import_001
bash deploy/run.sh demo demo_001 --tracking predictive
bash deploy/run.sh benchmark bench_001
bash deploy/run.sh observe observe_001 --seconds 3
bash deploy/run.sh local-shadow local_shadow_001 --seconds 10 --tracking predictive
```

`test/import-check/demo/benchmark`无网络、私有IPC，没有机器人配置挂载。`import-check`只导入SDK不init。`observe`取得现有`/home/galbot/ie_lab/control.lock`后，host网络/IPC、只读挂载SDK配置，仅初始化显式HEAD_IMU被动订阅并读取左臂状态。空传感器set会启用厂商默认传感器，因此不使用空set。不会acquire/start/switch/stop任何控制器，也不会发送目标。

SDK导入可能输出NvRmMem/nvmap警告：该镜像未暴露GPU设备，首轮只读关节测试仍成功。这不证明相机/GPU能力，也不为解决警告而扩大设备挂载。

3秒首次真实读取：298次轮询、151个各轴源时间戳，源数据约50Hz；数据年龄1.75–21.93ms，最大实测关节速度0.00070rad/s。`get_active_controller('left_arm')`返回`left_arm_pvt_ctrl`，但SDK说明这是本实例缓存，并非实际独占控制权证明。源状态新鲜不表示运动已经验收。

## 两端容器与SSH链路

宿主运行桥接器。它读取现有凭据文件供sshpass使用，凭据不进任何镜像或输入容器，不输出凭据值。协议stdin/stdout双向传输，诊断走stderr。

```bash
python3 -B scripts/ssh_bridge.py \
  --release /home/galbot/ie_lab/projects/s1_left_teleop_20261106/releases/实际版本 \
  --source synthetic --backend simulated --tracking predictive \
  --seconds 10 --run-id pipe_001 --output reports/pipe_001
```

`--source gp001`改用真实主臂，需连接串口和已有SynthNova认证环境，见`docs/pc_environment.md`。`--backend sdk-shadow`读取真实S1左臂反馈并计算would_send，**仍不提交运动命令**。不得把would_send或虚拟反馈误写成真实执行动作。

当前现场发现：操作者电脑未发现`/dev/ttyACM*`、`/dev/ttyUSB*`或`/dev/serial/by-id`。合成输入链路验证不能替代实际GP001接入验收。

## 隔离与退出

所有新容器均非root、rootfs只读、cap-drop ALL、no-new-privileges，默认2CPU/2GiB/256进程，无Docker socket，无privileged，没有继承旧healthcheck。只有本项目的独立输出目录可写；SDK日志在容器私有tmpfs。SDK模式在宿主shell整个运行/清理期间持有原控制锁，锁被占用立即退出，不结束原任务。

清理仅根据**本次创建**的cidfile中的完整容器ID，不根据名称删除，避免同名冲突误删其他容器。不开长期后台服务。SDK操作有容器内外部超时，Python getter50ms检测只是返回后的诊断，不冒充能中断native阻塞。

传输通过接收端随机nonce和150ms短租约限制旧包；发送前样本年龄≤50ms，接收年龄上界≤200ms，valid_until不随迟到收包延长。不相减两台机器的绝对monotonic时钟。保存点击边沿，位置只取最新，不排队追赶历史位置。

## 真实运动仍需完成的项目

本release没有execute入口。尚缺：实际GP001方向/比例标定、可信控制权管理、流式停止和独立看门狗的真机验证、当前姿态/工作台碰撞范围验证。`stop_trajectory_execution()`是全局接口；不能将其当左臂独立急停。只有这些条件具体落实并取得本次动作确认，才能加入/启用真机执行入口。图像数采和VLA模型控制不属于此阶段。

## 当前网络验收记录

实测到10.34.216.17的出口为本机wlp8s0（Wi-Fi），不是G1历史有线链路。10次ping RTT 5.883–9.402ms不能排除控制流的尾部延迟。默认SSH会话两次出现过期帧；第二次诊断显示接收间隔204.3ms而发送间隔10.0ms，挑战年龄331.4ms。只对新SSH会话设置IPQoS=none后，10秒及30秒跨机模拟测试通过；30秒gate接受帧最大保守年龄142.5ms。但随后真实SDK影子测试仍因184.0ms挑战年龄超限而退出，因此**Wi-Fi稳定性未通过**，不把短测成功或QoS设置当作根因解决。没有放宽150ms有效期。

SSH bridge默认IPQoS=none，可以显式--ssh-ipqos default做对照；这不改全局SSH或网络设置。网络断言只基于实测，未将原因直接归为Nagle。[OpenSSH8.9原始packet.c](https://raw.githubusercontent.com/openssh/openssh-portable/V_8_9_P1/packet.c)也显示交互设置会调用set_nodelay，不能仅从非TTY模式推断启用了Nagle。

local-shadow在S1同一隔离容器内通过OS管道连接合成主臂和真实SDK影子接收端，专门区分网络与SDK/控制计算问题；它不证明真实GP001输入、硬件跟随或网络已验收。