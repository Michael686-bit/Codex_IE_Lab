# S1 左臂模型平滑控制

默认模型为 G1 面包双教师 13K。工作站负责推理与规划，S1 设备端负责读取现场观测、执行已核准的 S1 原生模型轨迹、监控反馈和确认停稳。这次已在工作站用真实权重和 S1 录像验证推理、规划与影子执行，设备端仍待现场验收。

## 运行和复查

在本机项目目录运行。第一个示例用已保存的 13K 原始预测，可离线复现夹爪闭合阶段，耗时通常比重新加载权重短。

```bash
cd '/home/lsy03/文档/ChatGPT/S1  VLA 控制'
bash run_s1_smooth.sh simulate \
  --prediction reports/s1_transfer_13k_20261204/run/frame-120/prediction.json \
  --controller spline-capture-comparison --backend shadow --episode 0 --frame 120 --plot
```

重新用 GPU 推理时选模型名，同一个命令可以将 `g1-13k` 改成 `g1-15k`，也可以换成其他模型的 JSON 配置。一次命令里的多帧共用一个模型进程，进程退出时释放显存。输入录像为本机九号位的完整八维数据，可用 `--dataset` 更换。

```bash
bash run_s1_smooth.sh check --model g1-13k --controller spline --episode 0 --frame 120 --plot
bash run_s1_smooth.sh simulate --model demonstration --backend shadow --episode 0 --frame 120 --plot
```

每次运行写入一个新目录。通过 `--output` 可以指定尚不存在的目录。成功的推理会保存 `prediction.json`，规划会保存 `trajectory.json` 和 `report.json`。`--plot` 输出七轴和夹爪曲线，图里的灰线是原示教后续的实测值。候选轨迹超出拟合判据时仍可查看曲线，退出码为 2。影子后端只执行通过检查的候选。批量查看使用重复的 `--frame`，每个窗口独立，目录下的 `index.json` 给出所有判据。

工作站需要 Python、NumPy、SciPy、PyArrow、OpenCV，画图还需要 Matplotlib。启动脚本优先使用当前解释器，也可用 `S1_SMOOTH_PYTHON` 指定现成环境。本机自动兼容 G1 项目的 LeRobot 环境和系统 SciPy。G1 插件使用本地已有的固定镜像、权重和 Qwen 处理器，挑选至少有 21000 MiB 空闲显存的 GPU，推理容器使用 `--network=none`。这套脚本无需常驻的 G1 服务。

## 快插拔接口 v1

```text
观测 Observation → 模型 predict → ActionChunk
                                  ↓
                            控制器 plan → Trajectory → 后端 preview / execute / stop
```

| 选择项 | 提供的方法 | 已有实现 |
|---|---|---|
| `--model` | `predict(observation) -> dict`，回传与该观测绑定的动作段；可选 `start()/close()` 管理权重 | G1 13K、15K、S1 示教、标准 HTTP 模型 |
| `--controller` | `plan(observation, chunk) -> dict`，在 S1 坐标中生成轨迹 | 保守五次 B 样条、S1 采集参数离线对照 |
| `--backend` | `preview(observation, trajectory)`、`execute(observation, trajectory)`、`stop()`；设备后端另提供 `observe()` | 数值检查、影子伺服、S1 设备客户端 |

公共定义在 [contracts.py](../s1_model_control/contracts.py)。模型、控制器和后端各有自己的 [配置目录](../s1_model_control/profiles/)。新插件实现相应方法、声明 `api_version = 1`，配置中填写可信模块的 `module:Class` 和构造参数。把模块安装在本地环境或放入 `PYTHONPATH`，直接用 `--model /绝对路径/model.json` 或 `--controller /绝对路径/controller.json` 即可加载。

- **观测**使用 `s1.observation/1`，携带唯一 `id`、八维实测状态、七轴实测速度、任务文本、带名称的 JPEG（Base64）和来源信息。录像读取绑定到具体数据集、帧和输入摘要，避免跨号位误用缓存。当前录像提供 `head_left` 和 `left_wrist`，腕图已随导出旋转 180°。
- **动作**使用 `s1.action-chunk/1`，`space` 为 `galbot_s1.left.absolute`。轴顺序是 `left_arm_joint1…7`、`left_gripper_width_m`，单位为七个 rad 和一个 m。模型适配器负责反归一化、增量还原和坐标转换。每段带 `model_id`、原 `observation_id`、`period_s`、`first_offset_s` 及 N×8 的 `targets`。第 i 个请求的生效时间为 `first_offset_s + i × period_s`，末请求保持至 `first_offset_s + N × period_s`。控制器直接使用这些时间。
- **轨迹**使用 `s1.trajectory/1`，沿用相同坐标、单位和身份信息。主要字段为 `time_s`、`positions`、`duration_s`、`accepted`、`rejections`。核心在调用后端前独立复核时间轴、实测起点、数值、限位、速度和拟合误差等。源预测不可用、时间轴变化或观测编号错误会拒绝该次调度。

采用标准 HTTP 接口的模型，只需接收观测 JSON，返回动作 JSON。以下是一个最小 Python 模型插件的输出示例，展示一个持续一秒的保持动作。

```python
from s1_model_control.contracts import API, CHUNK, header

class HoldPolicy:
    api_version = API

    def __init__(self, model_id):
        self.model_id = model_id

    def predict(self, obs):
        return {
            **header(CHUNK),
            "observation_id": obs.id,
            "model_id": self.model_id,
            "period_s": 1 / 30,
            "first_offset_s": 0,
            "targets": [list(obs.state) for _ in range(30)],
        }
```

```json
{
  "api_version": 1,
  "role": "model",
  "factory": "my_policy:HoldPolicy",
  "options": {"model_id": "hold-v1"}
}
```

HTTP 插件核对服务返回的 `model_id`。[HTTP 配置样例](../s1_model_control/profiles/model/http.example.json) 演示服务地址和版本如何独立指定。需要另一组关节、末端位姿或不同动作定义的模型，应由专属适配器先转换到这一版左臂八维接口。

## G1 权重怎样用于 S1

13K 和 15K 都在原训练变换下使用 10 Hz、50 个动作，时长 5 秒。13K 仍是默认版本。适配器校验导出权重和处理器，保留训练的归一化、固定噪声以及反归一化选项。头左、左腕对接原模型的头视角、左腕视角，右前和左前环视在模型原生图像掩码中标为缺失，顺序为 `[true, true, false, false]`。读取 LeRobot 录像时沿用已导出的腕图朝向，读取 S1 原始快照时旋转一次。归一化动作以本次观测为基准还原为绝对关节目标，夹爪按绝对开度解码。

G1 适配器在输入与输出两端反转 J6，并用 G1 的 100 mm 和当前 S1 移装夹爪的 120 mm 行程按开口比例换算。它们是跨机型预演的近似映射，G1 和 S1 的连杆长度、视角及末端几何仍有差异。预测文件另存原模型坐标中的八维结果和相机掩码，便于重做映射。G1 替代插件支持离线、现场只读预演和影子执行。实现见 [g1.py](../s1_model_control/g1.py) 与 [推理进程](../s1_model_control/lingbot_worker.py)；轴向及机械尺寸依据见 [URDF 对照](../single_joint_trial_20261118/URDF_COMPARISON.md)。

## 平滑、节拍与判据

关节参考采用起止速度和加速度为零的五次 B 样条。优化覆盖整段目标，样条导数的控制点界限用于检查整条连续参考。控制器保留固定段时长，默认以 100 Hz 导出参考。夹爪在同一时间线上按每个模型请求的实际生效时刻、物理行程和 60 mm/s 限速生成参考。输出的 `jaw_saturated_action_indices` 标出触及行程限幅的原始动作。单独统计各轴拟合误差，首版选用 0.10 rad 作为软件拟合判据。离线参考按静止起点拟合，并在轨迹文件中保留当帧真实速度。设备端另查新鲜反馈、跟踪、SDK 回执和连续停稳。

| 控制器 | 速度 / 加速度 / jerk 参考上限 | 用途 |
|---|---|---|
| `spline` | 0.15 rad/s、0.30 rad/s²、2 rad/s³ | 复用本项目 S1 保守预演设置，作为初次单段执行上限 |
| `spline-capture-comparison` | 1.5 rad/s、1.5 rad/s²、2 rad/s³ | 复用 S1 采集 C 配置各轴共同覆盖的速度和加速度，保留同一 jerk 和拟合判据，仅做离线比较或只读预演 |

两者都应用 S1 标定关节范围和 3°余量，J6 目标限制到 ±39°。[S1 基础配置](../s1_teleop/config.py) · [S1 数采 C 参数](</home/lsy03/文档/ChatGPT/读取额外的硬盘/s1_live_teleop_j6_39/adaptive.py>) · [规划实现](../s1_model_control/planner.py)

## 现场接口

`preview --reader 读数命令.json` 先加载模型，再运行配置中的可信 argv，读取一次现场观测，只计算和记录。随附的 [S1 只读快照工具](../s1_model_control/live_snapshot.py) 在已有 SDK 环境中运行，按名称获取七轴、夹爪、头左和左腕画面，核对各路源时间戳。该工具也可以单独输出观测 JSON，供工作站通过 `--snapshot 文件` 读入；保存过的快照按历史输入处理。 **2026-12-04 现场复核：**这台 S1 上通过该工具的 SDK 相机初始化返回失败，故这一快照入口暂不能视为已现场验证。实时 RViz 使用现有 H.264 发布流和独立只读状态反馈，详情见 [S1 实时预测显示](s1_rviz_live_prediction.md)。

设备端使用现有 S1 SDK 1.10.0 运行环境和最新 30 Hz C 数采代码。工作站与设备进程之间使用 `s1.control-rpc/1` 的 Unix 套接字，可通过已有的有线 SSH 将本机套接字转发到 S1。仓库中的服务端和客户端分别是 [s1_edge.py](../s1_model_control/s1_edge.py) 和 [gateway.py](../s1_model_control/gateway.py)。`--session` 与两端配置匹配；套接字放在当前用户所有、权限 0700 的目录中。

```bash
# 在已配置本项目 PYTHONPATH 的 S1 SDK 环境中查看设备侧选项
python3 -B -m s1_model_control.s1_edge --help
```

现场默认只读。针对经过配准及验收的 **S1 原生模型**，设备端通过 `--allow-model` 登记该模型版本，`--capture-dir` 指向包含原数采代码及 `s1_trial` 依赖的已核对发布目录。`PYTHONPATH` 应包含本项目根目录及已有 `s1_teleop`、`s1_trial`、`galbot_sdk` 包所在目录，SDK 的既有配置和主机控制锁须可访问。设备端检查数采后端文件哈希并复用它的受限 SDK 子进程、30 Hz 受理节拍、反馈监控和夹爪行程保护。首版沿用参考起点 ±10° 的单次活动范围，尚未加入新的桌面或障碍物碰撞规划。

[设备配置样例](../s1_model_control/profiles/backend/device.example.json) 对应一次现场会话。工作站的 `execute --model 模型.json --backend 设备.json` 每次只提交一段。设备端只接受自己签发的一次性观测凭据，并在提交前重读当前状态。终端中断或 SDK 拒绝时走停止收尾；独立终端可以使用 `stop --backend 设备.json` 请求同一会话停止。目标清除、夹爪保持和实测停稳分别记录。原 SDK 的故障回退可能停止全部关节轨迹，实机运动会话持有机器人原有的独占控制锁。实际受理轨迹、反馈和停稳结果由设备侧记录在套接字目录下的 `runs/`。

## 这次验证

使用九号位完整八维示教的 episode 0，第 0、120、165、285、350 帧分别送入原 13K 权重。每次输入两路 S1 图像和八维状态。五段在默认配置下均超出 0.10 rad 的输入轨迹拟合判据；同一批保存的预测切换到采集参数离线对照后，五段均通过。对照中的最大关节拟合误差分别为 0.0664、0.0577、0.0487、0.0768、0.0676 rad。15K 在相同的第 120 帧也实际推理成功，默认配置下 J4 拟合偏差约 0.1311 rad。

S1 示教模型在第 120 帧读取 50 个 30 Hz 目标，覆盖闭爪时刻。同一默认控制器得到 1.67 秒轨迹，最大关节拟合误差 0.0194 rad，影子后端通过。不同源之间的这些数值描述轨迹拟合，采集中的抓放结果和新策略的真机成功率需要分别统计。测试使用了本机 GPU、录像和模拟设备。S1 设备侧的现场时延、物理跟踪及停稳尚待在场验收。

[13K 保守配置](../reports/s1_transfer_13k_20261204/run/index.json) · [相同预测的控制器对照](../reports/s1_transfer_13k_20261204/comparison/index.json) · [夹爪与关节对照曲线](../reports/s1_transfer_13k_20261204/comparison/frame-120/trajectory.png) · [S1 示教影子结果](../reports/s1_transfer_13k_20261204/s1_demo/report.json)