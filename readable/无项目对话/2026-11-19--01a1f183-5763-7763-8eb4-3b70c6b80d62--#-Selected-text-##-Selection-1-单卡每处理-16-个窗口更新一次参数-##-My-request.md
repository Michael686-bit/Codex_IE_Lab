# # Selected text: ## Selection 1 单卡每处理 16 个窗口更新一次参数 ## My request: 这个流程是什么样的？为什么？

- 归档编号：`01a1f183-5763-7763-8eb4-3b70c6b80d62`
- 项目：无项目对话
- 创建时间：2026-11-19T09:54:39.080000+08:00
- 更新时间：2026-11-19T09:56:22.515000+08:00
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

Parent chat: {"threadId":"01a1edee-73dc-7c23-b5c0-5b67b2377a52","hostId":"local"}
Use this reference with read_thread, send_message_to_thread, or wait_threads when those tools are available. Sending a message requires explicit user authorization in this side conversation.

## 2. 用户

# Selected text:

## Selection 1
单卡每处理 16 个窗口更新一次参数

## My request:
这个流程是什么样的？为什么？

## 3. 助手（进展）

我会用我们这次的双教师单卡配置，把一个训练窗口、4 次梯度累积和 1 次参数更新连起来说明，也会核对代码里梯度和 FP32 主权重的处理顺序。

## 4. 助手

以我们这次的**单卡双教师训练**为例，`4 × 4 × 1` 的意思是：

- **第一个 4**：每次同时送进 GPU **4 个训练窗口**，称为 micro batch。
- **第二个 4**：连续做 **4 次前向和反向计算**，把得到的梯度累积起来。
- **最后的 1**：使用 **1 张 GPU**。

所以，模型每次更新参数之前，会先处理 `4 × 4 = 16` 个窗口。**处理完前 4 个窗口时，模型已经算出了梯度，但还没有更新参数。**

可以把一次完整的参数更新看成下面这个流程：

```text
先抽取 16 个训练窗口，分成 4 组

第 1 组：4 个窗口 → 前向 → 计算损失 → 反向 → 保存梯度
第 2 组：4 个窗口 → 前向 → 计算损失 → 反向 → 累加梯度
第 3 组：4 个窗口 → 前向 → 计算损失 → 反向 → 累加梯度
第 4 组：4 个窗口 → 前向 → 计算损失 → 反向 → 累加梯度
                                                    ↓
                                         整理并裁剪累计梯度
                                                    ↓
                                         优化器更新一次参数
                                                    ↓
                                         清空梯度，开始下一步
```

这四次计算使用的是**同一版模型参数**。第四次反向完成后，优化器才根据累积的梯度更新模型。代码也是这样安排的：先循环 4 次调用 `backward()`，然后调用一次 `opt.step()`。[训练循环](</home/lsy03/文档/ChatGPT/VLA G1 项目/bread_full_aux/train.py:248>)

这里的**一个训练窗口**，可以理解成从一条示教轨迹中取出的一个训练样本。对我们的面包任务，它包含当前时刻的四路相机图像、左臂和夹爪状态、任务文本，以及与该时刻对应的 **50 步动作目标**。代码会先抽轨迹，再从轨迹中抽有效窗口，因此不同窗口可能来自同一条示教，也可能相互重叠。[数据读取](</home/lsy03/文档/ChatGPT/VLA G1 项目/bread_full_aux/data.py:25>)、[采样方式](</home/lsy03/文档/ChatGPT/VLA G1 项目/bread_full_aux/sampler.py:4>)

每组 4 个窗口进入模型后，会发生三件事：

1. **前向计算**：模型读取当前图像、状态和任务文本。在 FM 训练中，还会根据动作目标构造带噪动作和时间输入，模型预测相应的流。
2. **计算损失**：计算动作 FM loss，并加入当前／未来深度和视频教师的辅助损失。教师特征提前离线算好，训练时从缓存读取。
3. **反向传播**：计算各参数对损失的梯度。梯度描述的是，模型参数朝哪个方向、变化多少，会影响当前损失。

每次 `backward()` 会把新梯度累加到参数的梯度中。完成一次参数更新后，代码会清空梯度，避免把下一步的数据继续加进来。[PyTorch 梯度累积说明](https://docs.pytorch.org/docs/2.8/generated/torch.autograd.backward.html)

拿**一个参数的动作 FM 梯度**举个简化例子。假设四组数据分别得到：

| 组别 | 4 个窗口算出的梯度 |
|---|---:|
| 第 1 组 | `0.2` |
| 第 2 组 | `-0.1` |
| 第 3 组 | `0.3` |
| 第 4 组 | `0.0` |

代码在每次反向前将损失除以 4，因此四组累计后的梯度可以理解为：

\[
(0.2-0.1+0.3+0.0)\div 4=0.1
\]

实际模型有几十亿个参数，每个参与计算的参数都有自己的梯度。教师损失还会根据这 16 个窗口中教师目标是否有效进行归一化。[损失实现](</home/lsy03/文档/ChatGPT/VLA G1 项目/bread_full_aux/loss.py:86>)

**为什么要分四次算？主要是为了控制显存，同时让一次更新参考 16 个窗口。** 每次前向和反向只需容纳 4 个窗口对应的中间计算结果。该组反向完成后，训练保留累积梯度，再处理下一组。这通常比一次同时处理 16 个窗口更省激活显存，代价是要执行 4 次前向和反向。

四组完成后，代码先对累计梯度做裁剪，再执行一次 AdamW8bit 更新。对于 BF16 计算参数，你的实现会把 CPU 中保存的 **FP32 Master** 逐张量搬到 GPU，结合梯度和优化器状态更新，再写回 CPU Master，同时同步 BF16 计算权重。已经保持 FP32 的 router 参数直接更新。[FP32 Master 优化器](</home/lsy03/文档/ChatGPT/VLA G1 项目/bread_full_aux/optimizer.py:17>)

所以，日志里的 **step 1** 是“完成 4 组、共 16 个窗口的计算，并更新了一次参数”。训练到 **16K step**，就是完成了 16,000 次这样的参数更新，名义累计处理 `16,000 × 16 = 256,000` 个窗口。保存 checkpoint 是另一个动作，你的配置每 500 步进行验证和保存候选。
