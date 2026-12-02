# Galbot S1 GP001 遥操

该 Demo 使用 Remote Control Lite 将 GP001 映射到 Galbot S1：

- 左右遥操臂分别控制 S1 左右 7 自由度机械臂；
- S1 左右臂从末端数第二个关节（`left/right_arm_joint6`）对遥操输入取反；
- 右摇杆控制 S1 全向底盘；
- 左摇杆前后控制 `torso_lift_joint1` 升降；
- LT/RT 分别控制左右夹爪；
- Physics Simulator 实时显示头部、左腕、右腕三个 OpenCV 相机窗口；
- 从启动开始自动录制 Physics Snapshot。

场景使用
`sythnova_assets/scene/04_teleoperation/gp001_s1_teleoperation_scene.json`，
包含 S1、两张静态桌子和一只动态箱子。初始时箱子放在右侧桌面，
左侧桌面为空，可通过遥操将箱子从右侧桌子搬到左侧桌子。左右腕部相机
挂在末端法兰后上方，画面同时包含夹爪和夹爪前方的抓取区域。
合成数据独立保存在：

```text
synthetic_data/04_gp001_s1_remote_control/
├── snapshot/physics_snapshots.h5
├── head_camera/
├── left_wrist_camera/
├── right_wrist_camera/
├── head_camera.mp4
├── left_wrist_camera.mp4
└── right_wrist_camera.mp4
```

## 运行

```bash
python 00_generate_scene.py
python 01_gp001_s1_remote_control.py
```

按 `q` 或 `Ctrl+C` 结束并保存 Snapshot。之后执行：

```bash
python 02_render_snapshots.py
python 03_images_to_video.py
```

`02_render_snapshots.py --headless --no-realtime` 可以无窗口快速渲染。
生成的视频为浏览器可直接播放的 H.264 MP4。