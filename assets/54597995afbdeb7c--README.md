# ACT 17.5K：人工示教与 RViz 预测显示

沿用之前的示教布局，在同一个 RViz 窗口显示三维末端轨迹和左夹爪曲线。使用本机 ACT 20K 训练轮次的最佳 17,500 步检查点，原生输出为 10×8（左臂七关节 rad＋左夹爪 m），训练采样为 10 Hz，覆盖约 1 秒。

## 启动

在本机终端 1 启动 ACT 模型服务（默认物理 GPU1、127.0.0.1:8127），等待 `ready=true`。如果该服务已就绪，直接复用：

```bash
bash '/home/lsy03/文档/ChatGPT/VLA G1 项目/g1_act_20k_control/run.sh' serve
```

`serve` 仅启动 ACT 推理服务，不连接或控制机器人。以上及下面的绝对路径命令可直接从 `~/下载` 等任意目录执行。

保持终端 1 运行，在终端 2 启动示教观察和 RViz：

```bash
bash '/home/lsy03/文档/ChatGPT/VLA G1 项目/g1_act_teach/run_teach_view.sh'
```

若提示无法连接 `127.0.0.1:8127`，说明该地址的 ACT 推理服务当前不可用；先检查终端 1 是否已出现 `ready=true` 且仍在运行。显示脚本和服务统一使用当前配置的 8127 端口。

看到“示教观察就绪”后，由你按原有方式进行人工示教或遥操作。程序读取 G1 有线地址 192.168.1.88 的关节、夹爪和三路 RGB，默认最多每秒发起 10 次推理，RViz 以 10 FPS 在物理 GPU1 渲染；实际推理刷新率取决于相机、采集和 GPU 负载。

本入口仅建立一个 observe 角色 SDK 客户端，不切换示教模式，不发送手臂、夹爪、停止或控制器切换命令。它与 ACT 控制共享模型会话互斥锁，防止推理会话 reset 干扰正在运行的策略控制；不占用人工遥操作的两把运动锁，不停止其他训练/模型任务。已存在策略控制或模型管理会话时会明确拒绝启动。

## 画面

| 显示 | 含义 |
|---|---|
| 绿色三维路径 | 示教过程中已经测得的左臂末端安装点历史路径 |
| 蓝色三维路径和点 | 当前观测对应的 ACT 原始 10 步末端预测 |
| 粉色箭头 | 当前实测末端指向预测第 0 步 |
| 右上角粉色曲线 | 原始 10 步左夹爪开度预测，单位 mm |
| 夹爪图绿色虚线 | 最新实测左夹爪开度 |
| 灰色预测 | 输入年龄超过 1 秒、反馈失效、推理失败或会话结束后的参考 |

夹爪横轴为预测步序 0–9，训练相邻步间隔 0.1 秒；它不是已执行的真机时间。预测路径使用采集该观测时的全身姿态做正向运动学计算，绿色路径和机器人模型跟随最新实测。绿色路径是历史运动，蓝色是模型预测，两者不是逐点配对的未来误差。

ACT 原始预测完整保留，夹爪越界会在图上标记，不裁成合法命令。此入口不添加原 LingBot 的 50 步/5 秒平滑线；没有橙色执行曲线。末端位置采用项目现有 URDF 的安装点，不是另行标定的工具 TCP。

## 退出与选项

Ctrl+C 或关闭本次 RViz 窗口结束观察，终端 1 的模型继续运行。另一个终端也可关闭该观察：

```bash
bash '/home/lsy03/文档/ChatGPT/VLA G1 项目/g1_act_teach/run_teach_view.sh' stop
```

在模型服务终端按 Ctrl+C 才会结束模型服务。

```bash
# 观察 60 秒后退出
bash '/home/lsy03/文档/ChatGPT/VLA G1 项目/g1_act_teach/run_teach_view.sh' --seconds 60
# 降低模型请求频率
bash '/home/lsy03/文档/ChatGPT/VLA G1 项目/g1_act_teach/run_teach_view.sh' --prediction-hz 5
# 仅打印配置
bash '/home/lsy03/文档/ChatGPT/VLA G1 项目/g1_act_teach/run_teach_view.sh' --dry-run
# 网络关闭的 GPU1 离线真实模型测试，无需先启动模型服务
bash '/home/lsy03/文档/ChatGPT/VLA G1 项目/g1_act_teach/run_teach_view.sh' --model-only-check
```

## 记录与验证

每轮生成 `lerobot_runs/act_teach_时间_PID/`：`events.jsonl` 保存实测状态和原始预测；实时观察生成 `teaching_report.json`；离线检查生成 `smoke_result.json`；`launcher_result.json` 保存进程退出和清理状态。

2026-11-06 已使用保存的三路真实相机画面，在网络关闭的容器里加载 17.5K 权重，通过认证 HTTP 连续推理三次，输出均为 10×8、逐元素相同。这次模型计算约 40–44 ms，不含现场采集延迟，不能当作真人示教的端到端延迟。示教后端及原 RViz 回归、10 步夹爪端点渲染和实际 RViz 录制画面回放已验证。该阶段为离线验证；后续现场只读验证见下节。

已验证的真实模型输出可按如下命令回放：

```bash
bash '/home/lsy03/文档/ChatGPT/VLA G1 项目/g1_rviz_sim/run_action_view.sh' replay \
  --events '/home/lsy03/文档/ChatGPT/VLA G1 项目/lerobot_runs/act_teach_20261106_151203_1205600/events.jsonl' \
  --light-meshes --frame-rate 10 --render-gpu 1 --domain-id 94 --speed 0.001
```

该离线例子只有一组历史画面和姿态，不能据此展示真实示教历史；速度缺失，回放明确标记为零速度假设。现场日志回放请替换事件路径并省略 `--speed 0.001`。

## 2026-11-06 现场修复：有关节反馈但没有预测曲线

若显示 `LIVE / FRESH`，却是 `Chunk: 0 points` 和 `Waiting for predictions`，说明机器人反馈已到达，但还没有有效预测。此前 ACT 示教入口误用了控制配置的 220 ms 推理预留时间，使 600 ms RGB 门限实际缩成 380 ms；现场右前环视相机约 460 ms，观测因此持续拒收。

已仅对本只读入口移除运动控制的推理时间预留。RGB 采集仍检查 600 ms、实测反馈仍检查 300 ms，时间戳未来、冻结、倒退检查保留；推理后仍计算完整输入年龄，超过 1 秒显示灰色。ACT 运动控制配置保持原值。

已重启现场只读观察并验证连续输出 10×8 预测；实际 RViz 状态话题显示 10 个轨迹点、10 个夹爪开度、prediction_fresh=true、invalid_records=0。新 RViz 也会显示观测/推理等待的具体原因。证据在 `reports/g1_act_teach_camera_fix_20261106/`，现场日志为 `lerobot_runs/act_teach_20261106_171243_1282859/`。本次只读取机器人状态和相机，没有下发运动命令。