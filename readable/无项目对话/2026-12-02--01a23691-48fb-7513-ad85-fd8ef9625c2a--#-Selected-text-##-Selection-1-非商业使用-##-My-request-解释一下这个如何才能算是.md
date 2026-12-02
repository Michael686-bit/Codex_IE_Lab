# # Selected text: ## Selection 1 非商业使用 ## My request: 解释一下这个如何才能算是

- 归档编号：`01a23691-48fb-7513-ad85-fd8ef9625c2a`
- 项目：无项目对话
- 创建时间：2026-12-02T19:43:40.798000+08:00
- 更新时间：2026-12-02T19:46:15.182000+08:00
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

Parent chat: {"threadId":"01a22b8c-95f1-7c63-a11a-a05c30564e92","hostId":"local"}
Use this reference with read_thread, send_message_to_thread, or wait_threads when those tools are available. Sending a message requires explicit user authorization in this side conversation.

## 2. 用户

# Selected text:

## Selection 1
非商业使用

## My request:
解释一下这个如何才能算是

## 3. 助手（进展）

我会核对 CC BY-NC 4.0 对“非商业”的定义，再用你在 4090 和 S1 上跑实验的几种情形来说明。

## 4. 助手

如果你在 **4090 上回放一段 S1 录像，测帧率、看地图有没有漂移，目的是自己学习或做独立研究**，通常属于非商业使用。如果你做同一个实验，是为了决定公司要不要把模型装进准备销售的机器人，或者给客户验证方案，就已经有了具体的商业目的。**即使测试免费、只在公司内网运行，也不能据此认定为非商业。** CC BY-NC 4.0 判断的是这次使用是否主要为了取得商业利益或金钱报酬，个人或公司的身份本身不能决定结论。[CC 官方中文许可](https://creativecommons.org/licenses/by-nc/4.0/legalcode.zh-hans) · [CC 对非商业用途的解释](https://creativecommons.org/faq/#does-my-use-violate-the-noncommercial-clause-of-the-licenses)

放到你的机器人项目里，可以这样判断：

| 你用 LingBot-Map 做什么 | 按上述原则判断 |
|---|---|
| 自己复现论文，用 S1 录像比较重建效果，记录显存、帧率和误差 | **通常属于非商业研究。** |
| 公司实验室做开放性研究，暂时没有对应产品或客户 | **要看研究的实际目的。** 团队在研究什么问题、结果将用于什么决定，比“内部预研”这个名称更有判断价值。 |
| 为准备销售的机器人选型，或给潜在客户免费演示建图效果以争取订单 | **通常带有商业目的。** 在选型或售前阶段就应确认授权，不必等到收款。 |
| 把模型部署到自家生产线，用于导航、拆垛或降低运营成本 | **通常属于商业使用。** 即使模型从未对外出售，实际部署也在直接支持生产经营。 |

LingBot-Map 2.0 还有一项与你有关的限制。官方列出的部分编码器代码适用 **FAIR 非商业研究许可**，其中明确把相关研究材料的**输出和结果**也纳入用途限制。因此，如果计划只把生成的地图交给客户、模型留在自己的 4090 上，也应在交付前向相关权利方确认授权是否覆盖这种用途。[项目第三方许可清单](https://github.com/Robbyant/lingbot-map-v2/blob/main/LICENSES/THIRD_PARTY.md) · [FAIR 许可第 1.b.i 条](https://github.com/Robbyant/lingbot-map-v2/blob/main/LICENSES/FAIR-Noncommercial-Research-License-v1.txt#L435)
