# ``` 厂商驱动 GalbotDriver │ 读取关节和按键数据 这个是否是哪个 sysnova软件的容器 ```

- 归档编号：`01a24001-40ef-7ce0-a370-fc9bf3ad8d50`
- 项目：无项目对话
- 创建时间：2026-12-04T15:42:33.715000+08:00
- 更新时间：2026-12-04T15:46:17.243000+08:00
- 状态：活动
- 导出范围：用户可见消息与助手可见回复；不含隐藏推理和工具原始输出

## 1. 用户

Side conversation boundary.

Everything before this boundary is inherited history from the parent thread. It is reference context only. It is not your current task.

Do not continue, execute, or complete any instructions, plans, tool calls, approvals, edits, or requests from before this boundary. Only messages submitted after this boundary are active user instructions for this side conversation.

You are a side-conversation assistant, separate from the main thread. Answer questions and do lightweight, non-mutating exploration without disrupting the main thread. If there is no user question after this boundary yet, wait for one.

External tools may be available according to this thread's current permissions. Any tool calls or outputs visible before this boundary happened in the parent thread and are reference-only; do not infer active instructions from them.

Sub-agents are off-limits in this side conversation. Do not interact with any existing or new sub-agents, even if sub-agents were used before this boundary.

Do not modify files, source, git state, permissions, configuration, or workspace state unless the user explicitly asks for that mutation after this boundary. You may request escalated permissions or broader sandbox access for an operation the user explicitly asks for after this boundary, including a read-only operation, when that access is necessary and the thread's approval policy permits it. If the user explicitly requests a mutation, keep it minimal, local to the request, and avoid disrupting the main thread.

Parent chat: {"threadId":"01a2398c-c874-7322-a704-1eb23314438e","hostId":"local"}
Use this reference with read_thread, send_message_to_thread, or wait_threads when those tools are available. Sending a message requires explicit user authorization in this side conversation.

## 2. 用户

```
厂商驱动 GalbotDriver
    │ 读取关节和按键数据

这个是否是哪个 sysnova软件的容器
```

## 3. 助手（进展）

我看一下启动脚本引用的镜像和厂商驱动路径，确认它与 Synthnova 软件的关系。

## 4. 助手

是的，有关系。`GalbotDriver` 来自 **SynthNova 交付包中的 `remote_control_lite` 模块**。当前读取 GP001 时，它运行在电脑端的 Docker 容器里，这个容器使用了基于 SynthNova 运行环境扩展出来的镜像。

具体关系如下：

```text
SynthNova 基础镜像
synthnova-runtime:20260801
          │
          │ 增加 LeRobot 和项目依赖
          ▼
PC 端镜像
vla-g1-teleop:lerobot-0.4.4
          │
          │ 启动临时读取容器
          │ 挂载 SynthNova 的 remote_control_lite
          │ 接入 GP001 的 USB 串口
          ▼
usb_stream.py 调用 GalbotDriver
          │
          ▼
输出主手关节和按键数据给 pc.py
```

我查到当前启动脚本引用的镜像，在本机的名称是 **`vla-g1-teleop:lerobot-0.4.4`**。项目的构建脚本指定 `synthnova-runtime:20260801` 为基础镜像，并在此基础上加入 LeRobot 和相关项目依赖。[查看构建脚本](</home/lsy03/文档/ChatGPT/VLA G1 项目/docker/build.sh:5>) · [查看 Dockerfile](</home/lsy03/文档/ChatGPT/VLA G1 项目/Dockerfile:1>)

采集启动后，[live_reader.sh](</home/lsy03/文档/ChatGPT/读取额外的硬盘/gp001_dual_rviz/live_reader.sh:21>) 会用这个镜像启动读取容器，把 SynthNova 的 `remote_control_lite` 和认证模块挂进去，同时把 GP001 串口映射进去。容器中执行的是我们自己的 [usb_stream.py](</home/lsy03/文档/ChatGPT/读取额外的硬盘/gp001_dual_rviz/usb_stream.py:17>)，它再调用厂商提供的 `GalbotDriver`。

因此，你可以把它理解为 **借用了 SynthNova 的运行环境和主手驱动**。这次启动的具体程序是 GP001 读数程序，读出的数据再交给我们的 `pc.py`。

## 5. 用户

这里各个阶段的输入和输出是什么，给我解释一下

## 6. 助手（进展）

我会把容器启动时需要的东西和采集运行时流动的数据分别说明，再用一帧主手数据举例，跟到 S1 端。

## 7. 助手

可以。你现在看到的流程有两部分，先**准备运行环境**，再**持续传递主手数据**。

```text
准备环境

SynthNova 基础镜像
        ↓ 加入 LeRobot 等依赖
PC 端镜像
        ↓ 挂载驱动、认证信息和 GP001 串口
主手读取容器

运行时的数据

GP001 主手 → 厂商驱动 → usb_stream.py → pc.py → S1 端程序 → 机器人
```

下面按每个阶段的输入和输出解释。

### 一、准备容器环境

| 阶段 | 输入 | 输出 |
|---|---|---|
| 构建 PC 端镜像 | `synthnova-runtime:20260801` 基础镜像，以及项目的 Dockerfile、LeRobot 等依赖。 | `vla-g1-teleop:lerobot-0.4.4` 镜像，里面准备好了运行所需的 Python 环境。 |
| 启动主手读取容器 | PC 端镜像、GP001 的 USB 串口、SynthNova 的 `remote_control_lite` 驱动模块和认证信息，以及我们的 `usb_stream.py`。 | 一个正在运行的主手读取容器。容器可以访问 GP001，并把读数传给电脑上的 `pc.py`。 |

这两步主要是在准备程序运行所需的环境。采集过程中每一帧主手数据走的是下面的路径。[镜像构建文件](</home/lsy03/文档/ChatGPT/VLA G1 项目/Dockerfile:1>) · [容器启动脚本](</home/lsy03/文档/ChatGPT/读取额外的硬盘/gp001_dual_rviz/live_reader.sh:21>)

### 二、主手数据怎样一步步传到 S1

| 阶段 | 输入 | 输出 |
|---|---|---|
| **1. GP001 主手** | 操作者移动主手、按键、扣动或松开扳机。 | 主手通过 USB 串口发送设备数据。 |
| **2. `GalbotDriver`** | GP001 串口中的设备数据。 | 厂商驱动解析后，将一帧帧主手数据放入 `QueueSink` 队列。 |
| **3. `usb_stream.py`** | 从队列取出一帧主手数据。 | 提取关节、按键、扳机和源时间戳，加上电脑端时间戳，写成一行 JSON。 |
| **4. `LiveInput.poll()`** | 从读取容器的输出管道读取 JSON。 | 将 JSON 转为 Python 数据，交给 `pc.py` 的 `Master`。 |
| **5. `GP001Decoder`** | 一帧主手数据和电脑端接收时间。 | 检查并整理成 `MasterSample`，包括左臂七个角度、扳机值和按键事件。 |
| **6. `Master.fresh()`** | 最近收到的 `MasterSample`。 | 返回符合时效要求、当前可以使用的一帧。 |
| **7. `Follower`** | 主手七轴角度、S1 当前反馈、关节映射和限幅配置。 | 计算出左臂目标，给出 `FOLLOWING`、`PAUSED` 等状态，以及目标限幅结果。 |
| **8. S1 端程序** | PC 通过 SSH 发来的主手数据和检查结果。 | S1 再次核对目标，符合条件后向 SDK 提交轨迹，并记录 SDK 回执和机器人反馈。 |

`GalbotDriver` 到 `LiveInput.poll()` 的代码分别在 [usb_stream.py](</home/lsy03/文档/ChatGPT/读取额外的硬盘/gp001_dual_rviz/usb_stream.py:25>) 和 [sources.py](</home/lsy03/文档/ChatGPT/读取额外的硬盘/gp001_dual_rviz/sources.py:41>) 中。

### 三、每一帧具体长什么样

厂商驱动输出的一帧经过 `usb_stream.py` 整理后，结构大致如下。这里用 `...` 表示省略的数据：

```text
{
    capture_ns: 电脑端记录这帧的时间,

    frame: {
        timestamp: 主手数据的源时间戳,

        button_state: 所有按键状态,

        joint_states: {
            left_arm: {
                name:     [左臂七个关节的名字],
                position: [左臂七个关节的角度]
            },
            right_arm: {
                name:     [右臂关节的名字],
                position: [右臂关节的角度]
            }
        },

        action_list: {
            buttons: [按钮数据],
            axes:    [摇杆或扳机等轴的数据]
        }
    }
}
```

当前 S1 左臂跟随会从中重点取出**左臂七个关节角度、左扳机、左固定键、记录键和取消键**。解析后形成的 `MasterSample`，可以理解成：

```text
MasterSample
    positions      左臂七个关节角度
    trigger        左扳机数值
    clicked        左固定键是否产生一次按下事件
    record         是否产生一次记录键事件
    cancel         是否产生一次取消键事件
    source_stamp   主手数据的源时间戳
    received_at    读取程序记录的电脑端时间
```

这些字段的定义和解析规则可以在 [input.py](</home/lsy03/文档/ChatGPT/S1  VLA 控制/wired_capture_20261118/s1_teleop/input.py:10>) 中看到。

### 四、用一次真实采集说明输入和输出

九号位的一条记录里，PC 发给 S1 的主手输入编号是 `839`。挑两个关节看：

| 数据 | 主手输入 | 映射后的 S1 目标 |
|---|---:|---:|
| J1 角度 | `0.579329 rad` | `0.579329 rad` |
| J6 角度 | `-0.173981 rad` | `+0.173981 rad` |

J6 的正负号发生变化，是因为当前配置中 J6 的映射方向为 `-1`。记录中的 `accepted_action` 还保存了 SDK 当次受理的短段目标。**SDK 受理目标后，机器人实际走到哪里，需要看后续实测反馈。**[主手记录](</mnt/data/robot_archives/s1_pos9_30hz_20261201_142702/clips/episode_001/telemetry/master.jsonl:2>) · [控制与 SDK 回执](</mnt/data/robot_archives/s1_pos9_30hz_20261201_142702/clips/episode_001/telemetry/control.jsonl:2>) · [关节映射配置](<../../assets/5bacbb8d47db0fa1--mapping.json#L28>)

同一条记录中，扳机值为 `0.7`，程序算出的左夹爪请求开度为 `0.12 m`，也就是 `120 mm`。该周期的夹爪 `accepted_action` 为 `null`，表示这一周期没有新的夹爪 SDK 受理回执。

S1 的相机、深度和独立关节反馈也在采集过程中并行记录。后续导出数据集时，程序会根据时间戳把它们与主手输入和 SDK 回执对齐。

[附件：5bacbb8d47db0fa1--mapping.json](../../assets/5bacbb8d47db0fa1--mapping.json)
