# 无运动预演升级与验收 — 2026-11-18

已部署为默认 capture-preview / sdk-preview。当前发布 20261118_99713ed87533，镜像 s1-wired-capture:20261118_99713ed87533；PC/S1均使用固定发布快照，旧版本保留。原run_shadow.sh命令不变。

## 行为与数据边界

- 虚拟跟随器使用软件内的一拍理想跟随模型，由原控制器和平滑器驱动；没有机器人引用、SDK发送方法或运动入口。
- 真实S1反馈通过独立PAUSED观测守卫检查新鲜度、时钟回退、位置/速度等，原getter身份校验也保留。虚拟反馈不替换真实测量。
- measured、measured_velocity、source_timestamps_ns仍来自实际S1；virtual_positions、virtual_velocities单独保存；reference_real_gap_rad仅为诊断，virtual_tracking_error_rad才描述虚拟跟随。
- 原sdk-shadow严格路径继续可用；0.10rad跟踪门限、控制周期、失联租约、STOP、输入突跳、速度/加速度/jerk和位置限位未放宽。
- 虚拟参考仍限制在启动姿态±10°及模型限位交集；主臂可连续移动，但参考到边界后饱和，clipped_joints按1起算显示。
- 虚拟限位端点只对≤1e-9rad浮点舍入作规范化，实质越界仍拒绝；没有改动实际反馈校验。
- 当前仍无execute，accepted_action=null、training_ready=false。虚拟模型不是动力学/碰撞仿真，不能证明真实执行和停止能力。

## 原故障数据离线对照

输入为用户run wired_20261118_143452_2121507已关闭的master/control原始日志。
旧严格模式在21.150449秒、参考/真实差0.10038042rad处FAULT。
新预演使用同一真实反馈和同一主臂输入，在相同时刻继续FOLLOWING，虚拟误差0.00137756rad。
该回放按原接收时间和记录的年龄上界重建更保守的有效期；不是逐字节协议回放。
证据：replay.json、failed_master.jsonl、failed_control.jsonl及scripts/replay_preview.py。

## 现场用户移动与按键验证

run preview_free_01，真实GP001→有线SSH→独立S1容器；三分钟18000周期。
用户连续移动主臂，七轴输入极差约61.37/31.55/58.76/91.38/91.04/75.98/66.59°。
固定键2次、记录键2次；PAUSED→FOLLOWING→BRAKING→PAUSED，记录正常结束。
参考/真实差最大0.17456888rad（约10.00°），没有触发旧的静止真机差值误判；
虚拟跟踪误差最大0.00134636rad（约0.077°），最大控制周期0.013139s。
真实关节最大极差0.00011984rad，运动命令0；两端退出码0。
图像、原始深度及camera_info持续记录，51166条原件完整性通过；capture complete。
见live_01/server.summary.json、capture.json、preview_audit.json和preview_validation.png。

## 测试与保护

本机和最终S1镜像各125项测试通过。覆盖跨门限预演、旧严格路径仍拒绝、STOP、输入失联、真实源时间过期/回退、暂停再接合和虚拟端点舍入。
7个保护核心文件在新旧发布中哈希一致：controller、config、SDK adapter/session、JSON限位配置、transport、tracking。
新发布51文件核验一致；541个原S1文件及4个原容器的身份/镜像/启动记录均一致。
测试结束，GP001串口已释放，私有测试容器退出。最终机器可读结果见FINAL.json。

## 使用

```bash
bash '/home/lsy03/文档/ChatGPT/S1  VLA 控制/wired_capture_20261118/run_shadow.sh' --seconds 180
```

等待ready显示 mode=shadow_preview 和 control_feedback=virtual，短按左固定键接合后即可平缓移动主臂；记录键开始/结束，固定键暂停。STOP和输入/反馈异常仍会锁存退出。
真实动作仍须后续完成独立执行/停止机制及映射验收，并取得具体步骤确认。