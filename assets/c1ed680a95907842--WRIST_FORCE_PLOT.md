# G1 腕部六维力实时曲线

在本机桌面终端运行：

```bash
bash "/home/lsy03/文档/ChatGPT/VLA G1 项目/robot_g1/run_wrist_force_plot.sh"
```

默认同时显示左右腕：上排为 `Fx/Fy/Fz`（N），下排为 `Tx/Ty/Tz`（N·m），每条曲线的图例显示当前数值。横轴显示最近 15 秒，绘图刷新上限 20 FPS，机器人 SDK 轮询上限 200 Hz。显示的 Hz 依据取得的独立传感器时间戳计算，不是硬件采样率承诺。

只看左腕、加长时间窗、保存原始值：

```bash
bash "/home/lsy03/文档/ChatGPT/VLA G1 项目/robot_g1/run_wrist_force_plot.sh" --arm left --window 30 --csv /tmp/g1_left_wrench.csv
```

`--arm right` 只看右腕；`--arm both` 同时显示。也可直接运行独立 Python 脚本：

```bash
python3 "/home/lsy03/文档/ChatGPT/VLA G1 项目/robot_g1/wrist_force_plot.py" --arm left
```

窗口快捷键（先点选曲线窗口）：

- `z`：以当前一帧为显示基线，各轴减去该常数；仅影响图表。
- `r`：恢复 SDK 原始值。
- 空格：暂停/恢复绘图；读取与 CSV 保存继续。
- `q`、Esc、关闭窗口或终端 Ctrl+C：停止采样并退出本次 SDK 客户端。

静止时原始值可以非零，包含零偏以及夹爪/工具的自重等影响。当前设备接口没有提供已验证的坐标系、去偏或重力补偿标记；不要把软件显示归零当成硬件标定或重力补偿。坐标轴保持 SDK 原样，不转换到基座或世界坐标系。CSV 始终保存原始六轴数值，不受 `z`、`r` 或暂停显示影响。

`LIVE` 表示最近一秒内收到过新时间戳，`STALE` 表示超过一秒没有新样本。时间表示本机距上次收到独立样本的间隔，不是跨机测量延迟。横轴使用机器人读取时的单调时间；CSV 另外保留精确整数纳秒传感器时间戳和 PC 接收时间。SDK 返回重复时间戳时不新增点，超过 0.5 秒的采集间隔用断线表示。

无窗口验证并保存一张图：

```bash
bash "/home/lsy03/文档/ChatGPT/VLA G1 项目/robot_g1/run_wrist_force_plot.sh" --headless --seconds 10 --csv /tmp/g1_wrench_check.csv --snapshot /tmp/g1_wrench_check.png
```

`--seconds` 从所有选定腕部至少收到两帧有效数据后计时；默认持续运行。输出文件不覆盖，重复运行请换文件名。`--headless` 必须指定有限时长。缺失数据会在默认 30 秒启动超时后报错；连接失败和时间戳倒退也会报错。

默认通过 `galbot@192.168.1.88` 读取本机已保存的有线 SSH 凭据，严格校验已有主机密钥。可通过 `--host` 和 `--password-file` 明确指定其他连接；密码文件不存在时只尝试 SSH 密钥认证。不会自动切换机器人地址。

PC 需要 Python 3、matplotlib、图形后端（例如 Tk）、ssh 和 sshpass；当前电脑已具备这些依赖。机器人使用现有 `/opt/galbot/galbot_sdk/linux-aarch64-gcc940/setup.sh`。读取代码通过 SSH 在内存中运行，不复制文件或安装依赖到机器人。脚本只使用 `GalbotRobot.init(set())`、`get_force_sensor_data` 及本次 SDK 客户端的退出清理接口。

接口来源：本机项目及真机 SDK 类型定义；[银河 G1 官方规格](https://developer.galbot.com/docs/g1/2.2.4/en/g1/)；[G1 Python 腕力接口](https://developer.galbot.com/docs/SDK/1.8.0/g1/en/api_python_reference/#get_force_sensor_data)。当前真机将左右腕定义在 `GalbotOneFoxtrotSensor` 中，不能将其混入 `init()` 的 `SensorType` 集合。

## 2026-11-03 本机和真机验证

双腕 10 秒运行：左腕 1183 条、右腕 1181 条，按源时间戳跨度统计分别为 112.6 Hz、112.4 Hz；六轴数据均为有限值，源时间戳严格递增。CSV 包含启动和退出过程收到的有效样本，因此样本跨度会略长于指定运行时间。另通过了 3 秒左腕桌面窗口运行；两次 SDK 客户端退出均收到清理完成确认。

已检查重复时间戳去重、时间戳倒退/NaN 拒绝、显示归零不改原始值、暂停时停更状态继续更新、恢复原值与退出。实测曲线及 CSV 位于项目 `reports/g1_wrist_force_20261103/`。这些结果验证本次读取和显示，不代表无损获取了全部硬件采样。