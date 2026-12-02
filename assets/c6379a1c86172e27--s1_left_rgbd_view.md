# S1 左臂相机实时查看

在这台电脑的图形桌面终端运行：

```bash
cd '/home/lsy03/文档/ChatGPT/S1  VLA 控制'
python3 -B scripts/s1_left_rgbd_view.py
```

左边是 RGB，右边是深度伪彩色；黑色表示无效深度，默认色标为 0～4 米，
超过 4 米的深度显示为色标上限。下方显示深度有效像素比例、中心像素和
有效像素中位数，单位为米。画面超过 2 秒未更新会标记为 STALE。窗口中按
Q 或 Esc 退出；如果没有焦点，请先点击窗口。RGB 和深度分别取各自的最新帧，
界面不保证严格同帧或逐像素配准。

默认显示目标为每路最多 15 帧/秒；窗口显示的 fps 是电脑端近期实际接收帧率，
不一定等于相机采集帧率。可调整显示帧率和色标，例如：

```bash
python3 -B scripts/s1_left_rgbd_view.py --fps 10 --max-depth 3
```

无界面检查 15 秒：

```bash
python3 -B scripts/s1_left_rgbd_view.py --headless --seconds 15
```

按需保存一张左右并排的截图（目标文件不能已存在）：

```bash
python3 -B scripts/s1_left_rgbd_view.py --snapshot reports/left_rgbd_snapshot.png
```

电脑端需要 Python 3、OpenCV、NumPy、ssh、sshpass，以及现有的 S1 主机密钥
和 `/home/lsy03/.config/galbot-s1/ssh-password` 凭据文件。脚本不读取或
打印密码内容。S1 端使用当前系统自带的 Python 3.8、EmbOSA、OpenCV、NumPy
及 ffmpeg。

查看器通过 SSH 将同目录下的 `s1_left_rgbd_sender.py` 作为临时程序运行在
S1 上，订阅已有的 `/cam_arm_l/color/video`（H.264）和
`/left_arm_camera/depth/image_raw`（16UC1；实际深度比例来自消息）。不会
写入机器人文件、直接打开 RealSense、重启相机服务或发送运动命令。退出查看器
后订阅进程退出。

2026-11-16 实机测试：当前 S1 左腕源端约 15 fps；本机接收端 20 秒测试
为 RGB 14.93 fps、深度 15.09 fps。深度有效像素比例约 67% 仅适用于当时
场景，图像可用不等于深度精度、RGB 深度同步及配准已完成验收。

当前服务普通配置为 RGB 1280×720、15 fps 且启用深度；机器人另有数据采集
配置为 RGB 640×480、30 fps 且禁用深度。脚本当前按 1280×720、16UC1
深度消息检查长度；如果相机模式变化或深度关闭，需重新适配，不能保证继续出图。