# S1 头部 RGB/LiDAR 单次采集

2026-10-22：按机器人当前源码编写；离线测试通过，尚未执行实机采集。

## 现役流程确认

工程：`/home/galbot/ie_lab/projects/s1_sdk110_navigation_experiment_20260928`。
`dev-full-head-three-side-run` / `continuous_full_head.py` 的 Survey 与 FDP
均使用头部左 RGB + HEAD_LIDAR。HeadReader拒绝腕部RGB/深度读取；头部右RGB
仅用于旁路照片归档，未参与位姿输入。不能把此结论推广到旧入口或其他实验。
本次读取源文件确认，未启动状态机或传感器。

头部深度来源为 `head_lidar_projected_v1`，不是原生双目深度。
当前配置累计10个不同时间戳的LiDAR包，最大跨度1500ms，RGB/LiDAR差≤100ms；
保留reflectivity≤40的点、0.15–4m深度范围，使用标定修正、鱼眼去畸变及裁剪。
裁剪去上部1/3、左侧1/6，其余两侧不裁；所有参数直接复用当次冻结工程配置。
图像最后一帧是累积区间参考，不能把10帧说成同一瞬间严格同步测量。

实测投影保留空洞为0。生产FDP随后另用最近实测点在3像素半径内补洞；
本脚本保存补洞前的测量，不调用该诊断补洞或SAM/YOLO/FDP/LingBot推理。

## 机器人使用

部署后在机器人终端执行：

```bash
cd /home/galbot/ie_lab/projects/s1_sdk110_navigation_experiment_20260928
bash deploy/run.sh dev-capture-head-rgbd head_capture_20261022_01
```

每次换一个新RUN_ID，不覆盖成功或失败记录。一次命令保存一组RGB与10帧LiDAR
融合的测量数据；不进入连续拆垛，不自动摆头、抬腰、移动手臂、开关爪或导航。
采集前需机器人已静止；如果采集中发生关节/里程计漂移则失败并保留诊断。
共享控制锁被占用时不争抢；原拆垛启动器的容器身份、地图及环境检查仍可能拒绝启动。
程序需要现有SDK1.10容器环境，不能用旧`/home/galbot/ie_lab/bin/s1-python`直接运行。

新模块仅复用现有唯一RobotSession、静止检查和capture client；限定初始化传感器为
HEAD_LEFT_CAMERA与HEAD_LIDAR，采集对象只暴露头部RGB/LiDAR/K/TF getter。
初始化与状态检查会读取机器人遥测，但不会请求运动、重定位或规划执行。
额外新鲜度门限：包时间戳相对主机Unix时间最多旧1000ms、未来最多100ms；
旧/未来包跳过并受采集超时约束。若SDK时钟合同不匹配会拒绝，不能忽略错误伪造时间戳。

默认静止等待前settle为1秒，传感器循环超时15秒；SDK初始化/单次调用的阻塞
由现有SDK/启动器管理，15秒不是整个进程的严格墙钟上限。

## 输出

```text
/home/galbot/ie_lab/data/s1_continuous_destack/runs/<RUN_ID>/head_capture/
  rgb.png                         去畸变、裁剪后的无损PNG（与深度同像素平面）
  rgb_full_rectified.png           裁剪前完整去畸变图；不与裁剪深度直接逐像素配对
  depth_raw_m.npy                  float32米，实测LiDAR相机Z，空洞0
  depth_measured_u16_mm.png        uint16毫米，实测投影深度
  intrinsics.npy                  裁剪及投影修正后的有效K
  base_from_camera.npy            与有效K配套的投影相机到base_link变换
  base_from_camera_nominal.npy    SDK标称相机到base_link变换
  head_capture_config.json        配置摘要与配置哈希
  capture_meta.json               上游完整标定/时间戳/静止状态/累积与来源元数据
  capture_result.json             ok、错误、关闭状态、SDK读取计数、所有产物SHA256
  source/                         现役采集器原始制品：RGB原始包、10个LiDAR原始包、标定、时戳
```

`depth_raw_m.npy`沿用腕部工具文件名方便读取，但明确是LiDAR投影测量。
反投影使用`intrinsics.npy`与`base_from_camera.npy`，不要混用标称TF。
状态快照在采集前后读取，不是与每张图严格硬件同步的关节样本。

检查结果：

```bash
python3 -m json.tool /home/galbot/ie_lab/data/s1_continuous_destack/runs/head_capture_20261022_01/head_capture/capture_result.json
```

成功须`ok=true`且`sdk_closed=true`；失败退出2并保留partial文件和错误。
正常信号中断会关闭本次SDK会话并留档；SIGKILL/掉电不保证finally执行。

## 源码和测试边界

- `capture_head_rgbd_once.py`：新增采集模块，部署为`src/s1_destack/capture_head_rgbd_once.py`。
- `prepare_launcher.py`：只增加帮助文本和一个case分支，调用现有锁/冻结快照/采集容器路径。
- `source_snapshot/`：机器人当时的上游源码副本，仅作证据和测试依赖，不修改、不回传。
- `test_capture_head_rgbd_once.py`：合成SDK包驱动真实`S1RgbdCaptureClient`和投影代码；
  覆盖3帧累积、PNG/米/毫米一致性、裁剪K、全幅图、原包/哈希、无控制锁、
  非法/重复RUN_ID、旧帧/重复帧、TF错时、运动漂移、关闭失败、信号中断及启动器补丁范围。

```bash
PYTHONDONTWRITEBYTECODE=1 python3 -m pytest -q -p no:cacheprovider experiments/20261022_head_rgbd_capture/test_capture_head_rgbd_once.py
```

当前17项通过，Shell语法检查通过。真实机器人采集可用性、现场时钟、图像质量及
现有标定精度仍待首次实测；不会因离线测试通过而标记真机验收。