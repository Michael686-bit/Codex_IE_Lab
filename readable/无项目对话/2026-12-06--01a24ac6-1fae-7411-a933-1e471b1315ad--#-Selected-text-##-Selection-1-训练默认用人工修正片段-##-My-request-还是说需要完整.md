# # Selected text: ## Selection 1 训练默认用人工修正片段 ## My request: 还是说需要完整一段的数据？

- 归档编号：`01a24ac6-1fae-7411-a933-1e471b1315ad`
- 项目：无项目对话
- 创建时间：2026-12-06T17:53:47.954000+08:00
- 更新时间：2026-12-06T17:59:17.161000+08:00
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

Parent chat: {"threadId":"01a24ab9-1ca4-7111-87b0-c4706452f415","hostId":"local"}
Use this reference with read_thread, send_message_to_thread, or wait_threads when those tools are available. Sending a message requires explicit user authorization in this side conversation.

## 2. 用户

# Selected text:

## Selection 1
训练默认用人工修正片段

## My request:
还是说需要完整一段的数据？

## 3. 助手（进展）

我先对照一下现有 20K 模型的训练数据格式，看看一整条轨迹和接管片段各自能怎样用于训练。

## 4. 助手

我建议**每次都完整保存一条数据**，从按录制键开始，到再次按录制键结束。训练时再根据控制来源，选择其中哪些动作参与监督。

例如一条 30 秒的录制可能是这样：

| 时间 | 控制来源 | 保存和训练用途 |
|---|---|---|
| 0～10 秒 | 模型控制 | 保存完整画面、状态和模型动作，用于查看模型怎样走到需要接管的位置 |
| 10～14 秒 | 人工接管并修正 | 保存人工动作，作为 DAgger 的重点训练数据 |
| 14～30 秒 | 模型继续控制 | 保存后续表现，用于判断修正之后任务能否继续完成 |

同一条里可以多次接管。每次都记录按键时间、真正交权的时间和交还模型的时间，也记录最终是否完成任务。这样以后可以回看**模型哪里开始偏离、你怎样纠正、纠正后模型能否继续**。

训练 20K 模型时，我建议先把**新的人工修正片段**和**已有的完整人工示教数据**混合微调。已有示教覆盖抓取任务的完整过程，新数据补充模型容易出错的位置。模型自主运行的部分也保留，之后可以经过人工筛选，尝试加入训练，并标明动作来源。已有研究也采用了将人工干预片段加入原示教数据的方式。[AutoIntervene 论文](https://arxiv.org/html/2608.07065)

还有一个与你的模型有关的细节。它一次预测 **50 步动作**，在 30 Hz 下约为 **1.67 秒**。准备训练样本时，要检查这 50 步是否跨过接管或交还的边界，确保动作来源明确。接管片段不足 50 步时怎样处理，需要先确认现有训练程序是否支持有效掩码。[S1 20K 模型配置](</home/lsy03/文档/ChatGPT/S1  VLA 控制/s1_model_control/s1_native_contract.py:4>)

所以，上一句“训练默认用人工修正片段”说的是**新采数据的训练选取方式**。采集方案仍然按你说的，完整记录每一条。

## 5. 用户

模型控制  和 模型继续控制 片段是否需要参与训练？

## 6. 助手（进展）

我再核对一下干预式训练中模型自主动作的使用方式，给你一个适合这套 20K 模型的选择。

## 7. 助手

**不一定需要参与训练。** 对这套 S1 20K，我建议首轮先用**已有的完整人工示教数据，加上新采集的人工修正片段**来微调。模型控制的两段完整保存，供复盘和后续筛选。

模型动作也可以成为训练数据，但需要先判断动作质量。例如：

| 片段 | 首轮建议 |
|---|---|
| 模型正常接近面包 | 保存；经检查动作合理后，可以用于后续混合训练 |
| 模型偏离目标，你准备接管 | 保存用于分析，暂不作为模仿目标 |
| 人工接管并修正 | 确认修正有效后，作为重点训练数据 |
| 交还后模型继续完成任务 | 保存；经检查动作合理后，可以用于后续混合训练 |

这样安排是因为模仿训练会学习提供给它的动作。模型接管前的一段可能包含你正要纠正的偏差，而最终完成任务也需要结合过程判断，才能确定哪些模型动作值得学习。

后续可以做一个对照，将**筛选合格的模型片段**也加入训练，同时提高人工修正片段的采样权重，避免较长的模型运行时间淹没短暂的人工干预。有研究采用了模型动作和人工干预混合采样的方式，这套 S1 模型上的效果需要通过对照验证。[IWR 研究](https://sites.google.com/stanford.edu/iwr)

采集时我建议给每帧保留控制来源，并分别记录模型原始预测、经过平滑后受理的目标和真机反馈。这样以后能按训练数据的动作定义进行筛选和时间对齐。

## 8. 用户

| 时间      | 控制来源    | 保存和训练用途                          |
| ------- | ------- | -------------------------------- |
| 0～10 秒  | 模型控制    | 保存完整画面、状态和模型动作，用于查看模型怎样走到需要接管的位置 |
| 10～14 秒 | 人工接管并修正 | 保存人工动作，作为 DAgger 的重点训练数据         |
| 14～30 秒 | 模型继续控制  | 保存后续表现，用于判断修正之后任务能否继续完成          |

**新采集的人工修正片段 是哪一段？指出来**

## 9. 助手

**新采集的人工修正片段是 10～14 秒这一段**，也就是你接管真机、用遥操臂进行修正的时间。

| 时间 | 控制来源 | 是否属于人工修正片段 |
|---|---|---|
| 0～10 秒 | 模型控制 | 否 |
| **10～14 秒** | **人工接管并修正** | **是** |
| 14～30 秒 | 模型继续控制 | 否 |

实际采集时，人工修正片段从真机**真正交给人工控制**开始，到你再次按接管键、结束人工控制时为止。

## 10. 用户

难道不是需要接管前的一小段数据也是需要进入训练的吗

## 11. 助手（进展）

你提到的接管前片段确实需要考虑。我核对一下 20K 模型的动作窗口和干预数据的训练方式，看看怎样使用这部分数据更合适。

## 12. 助手

对，**接管前的一小段值得纳入训练候选**。我前面只指出 10～14 秒，容易让人以为训练时应从接管点直接截断，这个说法不够完整。

按你的例子，可以先这样准备一段干预数据：

| 时间 | 数据内容 | 训练中的作用 |
|---|---|---|
| **8～10 秒** | 模型控制，接管前的画面、状态和动作 | 提供模型即将进入问题位置时的观测，以及与后续修正相连的动作窗口 |
| **10～14 秒** | 人工接管并修正 | 提供人工纠正动作 |
| 14～30 秒 | 模型继续控制 | 完整保存，供评估和后续筛选 |

这里的 **8～14 秒是一个初步示例**。20K 模型每次预测 50 步，训练动作按 30 Hz 采样，约覆盖 **1.67 秒**，所以接管前先保留约 2 秒作为训练候选比较合适。实际模型轨迹经过重定时，执行时间可能更长，后续可以结合接管延迟和实际偏离发生的时间调整范围。[S1 20K 模型说明](<../../assets/3c7365c660803f9e--s1_native_20k_control.md#L5>)

例如，训练样本从 **9.5 秒**的画面和机器人状态开始，它后面的 50 步会同时覆盖接管前的模型动作和接管后的人工动作。这样模型有机会从接管前的状态学习后续修正。已有动作块策略的干预实验也提出保留接管前一个动作块长度的数据，同时指出效果需要实际对照验证。[人工干预训练实验](https://anrrobot.com/robots/experiments/dagger.html)

准备这些样本时，需要逐步保留“模型动作、交接过程、人工动作”的来源。接管前的模型动作经过筛选后可以参与训练，人工修正动作给予更高的训练权重。**现有 S1 训练程序是否支持逐步权重或掩码，还需要核实**，因此具体怎样处理跨接管点的 50 步窗口，要在训练方案里验证。

整条 **0～30 秒仍然完整保存**。首轮训练可以对比“仅人工修正”和“接管前约 2 秒加人工修正”两种取样方式，看哪种更能提升接管位置的表现。

[附件：3c7365c660803f9e--s1_native_20k_control.md](../../assets/3c7365c660803f9e--s1_native_20k_control.md)
