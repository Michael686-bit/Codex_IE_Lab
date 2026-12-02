# S1 RViz2 主诊断实现（离线/被动实时）

日期：2026-08-22

## 主实现决策

自 2026-08-31 起，本目录中的
`ros2_ws/src/s1_rviz_demo` 是项目唯一继续演进的导航/ESDF RViz 主实现。
它统一承载：

- S1 URDF 与离线关节显示；
- 2026-08-27 历史 1 m 预检查失败回放；
- 厂家真实 `EsdfGrid` 捕获帧、距离切片与碰撞球投影回放。
- 厂家真实 `TsdfGrid` 调试表面点的离线回放与可选 1 Hz 被动桥接；
- 三路 S1 原始 LiDAR 和实时 TF 的被动 SSH 桥接；
- `room0804` 二维占据地图与三维全局 PCD 的本机叠加显示。

外部学习仓库
`/home/lsy03/Lsy03_document/galbot_s1_SDK_learning/navigation/ros2_ws/src/s1_room0804_rviz`
只作为静态 `room0804` 地图/点云和历史场景参考，不再增加新诊断功能。
这样可以保留其历史证据价值，同时避免两套 viewer 继续分叉。

## 目的

使用本机官方 S1 URDF 和视觉 mesh，在 ROS 2 Humble / RViz2 中离线显示
完整机器人，并通过 `joint_state_publisher_gui` 调整关节。

本实现也可以离线回放已经授权捕获并在本地保存的 PNS/Motion `EsdfGrid`；
回放不会连接 S1，且不能等同于实时 PNS 碰撞计算。
`view_live_lidars.launch.py` 则通过用户已建立的 SSH ControlMaster
启动被动传感器 reader，它不导入 Galbot SDK，也不发布 S1 DDS 话题。

## 安全边界

- 离线 launch 不连接 S1；实时 LiDAR launch 仅使用已授权 SSH 被动读取；
- 不初始化 Galbot SDK；
- 不发布任何真机控制指令；
- 不修改 S1 当前地图、定位状态或融合/PNS 配置；
- 滑块值只改变 RViz2 中的几何模型；
- URDF 零位不是安全姿态或真机恢复目标。

## 本地模型

默认读取：

```text
/home/lsy03/Lsy03_document/galbot_s1_SDK_learning/third_party/galbot_s1_description/urdf/galbot_s1.urdf
```

启动文件不会修改该模型，而是在内存中把 `meshes/...` 转换为同目录下的
绝对 `file://` URI。

## 安装依赖

```bash
sudo apt install -y ros-humble-joint-state-publisher-gui
```

## 构建

```bash
cd /home/lsy03/文档/ChatGPT/S1/experiments/20260822_s1_rviz_demo/ros2_ws
source /opt/ros/humble/setup.bash
colcon build --symlink-install
```

## 启动

```bash
cd /home/lsy03/文档/ChatGPT/S1/experiments/20260822_s1_rviz_demo/ros2_ws
source /opt/ros/humble/setup.bash
source install/setup.bash
export ROS_LOCALHOST_ONLY=1
ros2 launch s1_rviz_demo view_s1.launch.py
```

回放厂家真实 ESDF 捕获帧：

```bash
ros2 launch s1_rviz_demo view_captured_esdf.launch.py
```

回放 2026-09-02 同步捕获的厂家 TSDF 调试点帧：

```bash
ros2 launch s1_rviz_demo view_captured_tsdf.launch.py
```

该离线 launch 发布 `/s1/tsdf/surface`、`/s1/tsdf/slice` 与
`/s1/tsdf/diagnostic_markers`，并在 `map` 坐标系中叠加 room0804 地图。
完整证据与参数见
`experiments/20260902_s1_tsdf_rviz/README.md`。

回放 2026-08-27 历史预检查失败：

```bash
ros2 launch s1_rviz_demo replay_1m_failure.launch.py
```

实时三路 LiDAR、S1 模型、`room0804` 二维地图与三维全局 PCD：

```bash
export ROS_DOMAIN_ID=84
export ROS_LOCALHOST_ONLY=1
ros2 launch s1_rviz_demo view_live_lidars.launch.py
```

经明确授权并上传 `/tmp/s1_tsdf_stream_20260902.py` 后，可短时开启 1 Hz TSDF：

```bash
ros2 launch s1_rviz_demo view_live_lidars.launch.py publish_live_tsdf:=true
```

此参数默认 `false`。实测厂家 Python/embosa 大消息 reader 约占一个 CPU 核的
59--64% 和 410--450 MB RSS，因此只能用于短时受监督诊断，不应常驻。

该 launch 默认发布：

- `/map`：`nav_msgs/OccupancyGrid`，reliable + transient-local；
- `/s1/map/global_cloud`：每 10 个源点取 1 个的
  `sensor_msgs/PointCloud2`，reliable + transient-local；
- 三路 `/s1/lidar/*_raw`、实时 TF 和携箱 Marker。

地图默认读取：

```text
/home/lsy03/文档/ChatGPT/S1/experiments/20260827_s1_navigation/s1_room0804/map.yaml
/home/lsy03/文档/ChatGPT/S1/experiments/20260827_s1_navigation/s1_room0804/global_cloud_cleaned.pcd
```

可用 launch 参数分别关闭或调整：

```bash
ros2 launch s1_rviz_demo view_live_lidars.launch.py \
  publish_2d_map:=true \
  publish_3d_map:=true \
  map_point_stride:=10
```

PCD 不被复制到 ROS 包或 Git；发布器使用内存映射读取二进制 PCD，
丢弃非有限 XYZ，并在资产缺失或格式不匹配时明确报错。

`ROS_LOCALHOST_ONLY=1` 将 ROS 2 发现和通信限制在本机，避免在实验室网络上
发现或被其他 ROS 2 设备发现。

默认使用 `color_mode:=clear`：左臂为蓝色、右臂为橙色、机身为浅灰色、
立柱/轮组/夹爪为深灰色，便于观察关节和左右臂。RViz2 对官方 GLB 的内嵌
PBR 纹理支持不完整，`original` 模式可能出现机身整体偏黑。

要查看 GLB 原始材质：

```bash
ros2 launch s1_rviz_demo view_s1.launch.py color_mode:=original
```

可覆盖默认 URDF：

```bash
ros2 launch s1_rviz_demo view_s1.launch.py urdf_path:=/absolute/path/to/model.urdf
```

## 预期结果

- RViz2 的 Fixed Frame 为 `base_link`；
- RobotModel 显示 S1 完整视觉模型；
- Joint State Publisher 窗口列出可动关节；
- 拖动滑块只更新 `/joint_states` 和 TF，从而改变 RViz2 模型姿态。

## 版本化边界

Git 只保存 `ros2_ws/src/`、说明文档、配置和小型证据摘要。colcon 生成的
`build/`、`install/`、`log/`，以及原始 `.pb`/`.npz` ESDF 帧均由根目录
`.gitignore` 排除；二进制证据由相邻 `ASSET_MANIFEST.sha256` 固定哈希。

## 实时腕力与姿态

```bash
bash '/home/lsy03/文档/ChatGPT/S1/experiments/20260822_s1_rviz_demo/run_wrist_force_view.sh'
```

窗口按 S1 校准 URDF 和 17 项实测关节位置显示升降、头部和双臂，底座固定在 `base_link`。两侧显示 G1 原厂二指夹爪的网格与连杆，画面使用 S1 实测开度换算夹爪角度。右侧面板显示双腕拟合六轴、重力补偿估计，以及双腕合力和力矩模长的六秒曲线。

通过有线 SSH 运行现有 SDK 1.10.0 镜像中的只读采样器。RViz 关闭后采样器退出并清理本次容器。采样进程退出时，查看器会关闭并在启动终端显示退出信息。同一个 ROS 域只运行一个查看器，重复打开时，启动命令会提示使用现有窗口。也可用 `--connection wifi` 明确选择已验证的无线地址。本机 ROS 默认使用域 86 与本地发现。原始数据见 `/s1_wrist/raw/left` 和 `/s1_wrist/raw/right`，均采用 `WrenchStamped` 并保留传感器时间戳。模型约 30 Hz 更新，腕力可从原始话题读取约 125 Hz 的独立样本。

左右腕分别使用九组静态姿态拟合得到的传感器安装旋转、正负号、零偏、工具质量与重心。右腕比例偏差 13.62%，按用户指定的 14% 检查线接受。两腕方向尚未通过已知外力独立验证，显示供观察使用。启动时校验标定 URDF 哈希。

面板中“左总/右总”是去除零偏、包含工具重力的力和力矩。“左外/右外”进一步减去静态重力和重力力矩。四行均使用底座 base_link 的轴方向，力矩绕各自传感器原点。青蓝、橙色粗箭头分别表示左、右总力，紫色粗箭头表示总力矩向量。MX/MY/MZ 为手腕模型坐标轴。

左右腕的细分量箭头采用红、绿、蓝表示底座 X、Y、Z，FX/FY/FZ 表示力分量，TX/TY/TZ 表示力矩分量。分量箭头相对手腕做了固定偏移以便辨认，长度采用与对应合向量相同的比例，接近零时箭头不显示，精确数值见右侧面板。RViz 的 Force components XYZ 和 Moment components XYZ 图层可独立开关。重力补偿适用于与标定相同的末端负载，运动加减速时仍包含惯性影响。

固定姿态且末端悬空静止时，`tare` 采一秒基线，面板和箭头显示六轴读数逐项减去基线后的变化量。转腕或载荷改变时，接触力估计需要匹配工况的无接触参考或补偿。

```bash
source /opt/ros/humble/setup.bash
export ROS_DOMAIN_ID=86 ROS_LOCALHOST_ONLY=1
ros2 service call /s1_wrist/tare std_srvs/srv/Trigger '{}'
ros2 service call /s1_wrist/reset_tare std_srvs/srv/Trigger '{}'
```