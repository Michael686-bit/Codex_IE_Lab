# # Selected text: ## Selection 1 DINO-Video ## My request: 这个输入和输出分别是啥

- 归档编号：`01a211d5-63bb-7743-83a8-5adadb6195ee`
- 项目：无项目对话
- 创建时间：2026-11-25T16:32:07.102000+08:00
- 更新时间：2026-11-25T16:49:29.581000+08:00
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

Parent chat: {"threadId":"01a1d263-5b1b-7351-9eac-b152ea031d2b","hostId":"local"}
Use this reference with read_thread, send_message_to_thread, or wait_threads when those tools are available. Sending a message requires explicit user authorization in this side conversation.

## 2. 用户

# Selected text:

## Selection 1
DINO-Video

## My request:
这个输入和输出分别是啥

## 3. 助手（进展）

我查一下论文和官方实现里 DINO-Video 接收哪些画面、输出什么特征，以及这些特征在 VLA 训练中怎么用。

## 4. 助手

在 LingBot-VLA 2.0 里，**DINO-Video 教师的输入是视频帧，输出是描述这些画面的视觉特征**。它主要负责把训练录像转换成 VLA 可以学习的目标。

可以先这样理解：

```text
输入：当前画面 + 真实的未来画面
                 ↓
          DINO-Video 教师
                 ↓
输出：当前画面特征 + 未来画面特征
```

### 输入是什么？

输入是按时间排列的 **RGB 图像帧**。在 VLA 训练中，通常包含：

- **当前帧**：比如夹爪正靠近杯子。
- **未来帧**：比如一段动作之后，杯子已经被拿起来。

这两帧都来自已经录好的机器人示范数据。DINO-Video 教师的输入不包括任务指令、机器人关节位置或动作；这些信息由 VLA 的其他部分使用。

更具体一点，官方提供的一套配置会把当前帧复制一次作为预热帧，实际送入的序列是：

```text
[当前帧的副本，当前帧，未来帧]
```

复制出来的预热帧不包含额外的历史信息。官方配置也允许调整相关设置。[官方训练配置](https://github.com/Robbyant/lingbot-vla-v2/blob/main/configs/vla/Training_Config.md)、[LeRobot 教师调用实现](https://raw.githubusercontent.com/huggingface/lerobot/main/src/lerobot/policies/lingbot_vla_v2/modeling_lingbot_vla_v2.py)

### 输出是什么？

输出是一组**视觉特征向量**，也就是模型内部的一串串数字。它不是一句“机械手拿起了杯子”，也不是直接输出一张未来图片或机器人动作。

DINO-Video 会把画面划分成很多小区域，称为 **patch**，并为这些区域产生特征。由于模型有时间注意力，某一时刻的特征还可以结合它之前输入的画面。论文中，VLA 训练主要用到：

- **当前帧特征**：作为当前查询表征的学习目标。
- **未来帧特征**：作为未来查询表征的学习目标，包含未来画面及其之前输入画面的上下文。

这些特征可能携带物体、位置、场景变化等信息，但不会以人类直接可读的标签形式整齐地列出来。[LingBot-VLA 2.0 论文 §4.2](https://arxiv.org/html/2607.06403v1#S4.SS2)

如果看张量形状，官方一套配置中的图像大小是 `256×256`，patch 大小是 `16×16`，因此每帧有 `16×16＝256` 个 patch；对应的特征维度是 `1024`。一张图的 patch 特征可以理解为：

```text
256 个 patch × 每个 patch 1024 个数字
```

带上批次维度后，当前和未来各是一组形如 `[B, 256, 1024]` 的特征；具体大小取决于模型与配置。[教师权重配置](https://huggingface.co/robbyant/lingbot-vla-v2-6b/blob/main/dino_video/config.yaml)、[官方训练配置](https://github.com/Robbyant/lingbot-vla-v2/blob/main/configs/vla/Training_Config.md)

### 这些输出怎么教 VLA？

以抓杯子为例：

```text
训练录像的真实未来帧 ──→ DINO-Video ──→ 未来特征：作为“参考答案”
                                              ↑ 对齐
当前观测 + 任务指令 ──→ VLA 的未来查询 ──→ 预测的未来特征
                              │
                              └──→ 动作模块生成动作
```

最关键的是：**DINO-Video 教师在训练时看到了真实未来帧，然后提取特征；它不是只看当前帧就凭空生成了未来画面。** 学生 VLA 则学习根据当前可用信息，让自己的未来表征接近教师给出的目标。

实际部署时，DINO-Video 教师和真实未来帧都不参与推理；VLA 保留学到的查询表征，并用它们辅助动作预测。[LeRobot 集成说明](https://huggingface.co/docs/lerobot/main/en/lingbot_vla_v2#dual-query-distillation)

## 5. 用户

# Selected text:

## Selection 1
从内部的当前、未来查询表征经过投影头，生成几何特征预测和视频特征预测。

## My request:
这一块内容在模型的什么地方进行实现？我理解的是lingbotVLA2.0 由 VLM和动作专家构成。
然而”内部的当前、未来查询表征经过投影头，生成几何特征预测和视频特征预测”这一块的内容我不知道在模型架构中的哪个地方，我怎么感觉既不是VLM也不是动作专家的部分？给我讲讲

## 6. 助手（进展）

我会沿着官方代码跟一下这几组查询：它们在哪里进入 VLM、投影头读取哪一层，以及动作专家实际读到什么。

## 7. 助手（进展）

源码里能看到明确的分叉：几何和视频预测头读取 VLM 的前缀输出，动作输出层读取动作专家的输出。推理时，动作专家还能通过每层注意力访问前缀里的查询位置。

## 8. 助手

你的“**VLM + 动作专家**”理解是对的。你圈出的那句话跨了两个位置：**当前、未来查询的表征由 VLM 计算，几何和视频特征则由接在 VLM 输出侧的辅助预测头读出来。** 从代码归属看，你对投影头的直觉也对。顶层策略 `FlowMatchingV2` 先创建包含 VLM 和动作专家的 `qwenvl_with_expert`，随后在同一级调用 `init_depth_heads()` 和 `init_video_heads()` 创建这些头。[官方模型初始化代码](https://github.com/Robbyant/lingbot-vla-v2/blob/be969b8fd117fb70550c5d4bf4bc328211b5b1b6/lingbotvla/models/vla/lingbot_vla/modeling_lingbot_vla_v2.py#L468-L485)

```mermaid
flowchart TD
    I["当前图像 + 语言指令 + 当前查询、未来查询"] --> V["VLM（Qwen3-VL）"]
    V -->|"各层前缀的注意力键值，包含查询位置"| A["动作专家"]
    S["机器人状态、带噪动作"] --> A
    A --> O["逐步生成动作序列"]
    V -->|"末层的图像和查询表征"| H["几何、视频辅助预测头"]
    H --> P["当前与未来的几何、视频特征预测"]
    P --> L["训练时计算特征对齐损失"]
    T["冻结教师从示范画面提取的目标特征"] --> L
```

**查询首先是 VLM 输入序列中的一组位置。** 以官方真机配置为例，`embed_prefix()` 把当前图像 token、指令 token、8 个当前查询 token、8 个未来查询 token 依次放进 VLM。输入时，这些查询是可学习向量。经过 VLM 后，这 16 个位置的隐藏状态已经包含这一次观测和指令的信息。“未来”指那一组查询要学习的目标时刻，也就是这一段动作结束时的场景。[查询构造代码](https://github.com/Robbyant/lingbot-vla-v2/blob/be969b8fd117fb70550c5d4bf4bc328211b5b1b6/lingbotvla/models/vla/lingbot_vla/modeling_lingbot_vla_v2.py#L580-L701) · [真机配置](https://github.com/Robbyant/lingbot-vla-v2/blob/be969b8fd117fb70550c5d4bf4bc328211b5b1b6/configs/vla/real_robot/real_robot.yaml#L83-L141)

**投影头在 VLM 末层取数。** 拿你前面问的 DINO-Video 举例，`future_video_align_head` 同时读取**当前图像 token 的隐藏状态**和**那 8 个未来查询的隐藏状态**，通过交叉注意力得到每个样本 `256 × 1024` 的视频特征预测。训练时拿它和 DINO-Video 从真实示范片段提取的未来特征算误差。未来几何头读取同一组未来查询，对齐 LingBot-Depth 的几何特征。这样，两个教师的监督都能通过各自的头回传到 VLM 的查询表征。[几何和视频预测头的实际调用](https://github.com/Robbyant/lingbot-vla-v2/blob/be969b8fd117fb70550c5d4bf4bc328211b5b1b6/lingbotvla/models/vla/lingbot_vla/modeling_lingbot_vla.py#L1418-L1535)

**动作专家读取的是投影之前的 VLM 信息。** 真机推理的 `sample_actions()` 先算一次包含查询 token 的 VLM 前缀，缓存每一层注意力的键和值（K/V）。动作专家随后读取这些缓存，结合机器人状态，逐步生成动作。所以你前面看到的 `256 × 1024` 位于图里的**训练辅助分支**。真正连接 VLM 和动作专家的，是各层注意力里可读取的前缀信息，其中已经包含经过几何、视频监督训练的查询位置。[训练时两条输出如何分开](https://github.com/Robbyant/lingbot-vla-v2/blob/be969b8fd117fb70550c5d4bf4bc328211b5b1b6/lingbotvla/models/vla/lingbot_vla/modeling_lingbot_vla_v2.py#L833-L906) · [推理时如何使用前缀缓存](https://github.com/Robbyant/lingbot-vla-v2/blob/be969b8fd117fb70550c5d4bf4bc328211b5b1b6/lingbotvla/models/vla/lingbot_vla/modeling_lingbot_vla_v2.py#L943-L999)
