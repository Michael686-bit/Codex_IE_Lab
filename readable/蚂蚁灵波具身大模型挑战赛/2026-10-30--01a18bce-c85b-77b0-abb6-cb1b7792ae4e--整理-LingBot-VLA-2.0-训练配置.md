# 整理 LingBot-VLA 2.0 训练配置

- 归档编号：`01a18bce-c85b-77b0-abb6-cb1b7792ae4e`
- 项目：蚂蚁灵波具身大模型挑战赛
- 创建时间：2026-10-30T15:55:47.168000+08:00
- 更新时间：2026-11-02T19:31:40.751000+08:00
- 状态：活动
- 导出范围：用户可见消息与助手可见回复；不含隐藏推理和工具原始输出

## 1. 用户

<external_codex_apps_open_page>{"page_id":null}</external_codex_apps_open_page>

## 2. 用户

查到了。\*\*按我们正在讨论的 LingBot-VLA 2.0，官方公开的 RoboTwin 后训练采用的是全模型、全参数的有监督微调，默认选择 Muon 优化器。\*\*VLM 的视觉、语言主干与动作专家一起参与训练，没有使用 LoRA，也没有把训练范围限制在动作专家。[官方 RoboTwin 配置](https://github.com/Robbyant/lingbot-vla-v2/blob/main/configs/vla/robotwin/robotwin.yaml)、[模型冻结逻辑](https://github.com/Robbyant/lingbot-vla-v2/blob/main/lingbotvla/models/vla/lingbot_vla/modeling_lingbot_vla_v2.py#L184-L192)

**还有一个与你前面的问题直接相关的发现：官方这套 RoboTwin 配方，除了动作 FM loss，还保留了深度、视频特征蒸馏和 MoE 路由辅助损失。**

我核对了官方训练 YAML、训练入口和模型实现，具体是：

| 项目      | 官方公开配置与实现                                       | 怎么理解                               |
| ------- | ----------------------------------------------- | ---------------------------------- |
| 视觉主干    | `freeze_vision_encoder: false`                  | 视觉编码器参与微调                          |
| VLM 整体  | `train_expert_only` 默认 `false`，RoboTwin 配置没有覆盖它 | 语言与视觉主干没有被整体冻结                     |
| 参数更新方式  | 直接优化模型原始参数，没有注入 LoRA 的步骤                        | 属于全参数微调                            |
| 优化器     | `optimizer: muon`                               | 用 Muon 配方进行权重更新                    |
| 动作损失    | `loss_type: L1_fm`                              | 用 **L1 误差**匹配流场，而我们当前脚本使用的是 MSE 版本 |
| 感知与预测监督 | 深度、未来深度、当前及未来视频特征对齐                             | 除了学动作，也学习场景几何和视觉动态表征               |
| MoE 辅助项 | 序列级负载均衡损失、router z-loss                         | 约束专家路由，改善训练稳定性和专家使用情况              |

这些信息分别来自[官方训练配置](https://github.com/Robbyant/lingbot-vla-v2/blob/main/configs/vla/robotwin/robotwin.yaml)、[训练入口中的默认参数](https://github.com/Robbyant/lingbot-vla-v2/blob/main/tasks/vla/train_lingbotvla.py#L109-L129)和[模型的 L1/MSE 损失实现](https://github.com/Robbyant/lingbot-vla-v2/blob/main/lingbotvla/models/vla/lingbot_vla/modeling_lingbot_vla_v2.py#L843-L859)。

你可以把它的训练目标概括成下面这样，公式里的辅助项都带有各自的权重：

\\[ L\_{\mathrm{总}} = L\_{\mathrm{动作\\,L1\text{-}FM}} + L\_{\mathrm{深度与未来深度}} + L\_{\mathrm{视频特征对齐}} + L\_{\mathrm{MoE路由约束}} \\]

深度监督使用 LingBot-Depth/MoGe 相关教师，视频特征监督使用 DINO-Video 教师。训练入口在 `torch.no_grad()` 下获取教师目标，再用这些目标监督 VLA；教师用于提供学习目标。[官方教师目标生成代码](https://github.com/Robbyant/lingbot-vla-v2/blob/main/tasks/vla/train_lingbotvla.py#L727-L765)

这里有两个概念值得分清。

\*\*第一，Muon 不属于 LoRA 那样的“参数微调方式”。\*\*全参数微调和 LoRA 决定“允许改哪些参数、如何表示改动”；Muon 和 AdamW 决定“根据梯度怎样更新参数”。所以“全参数微调 + Muon”是一个完整且正常的组合。官方 README 还明确说明，可以改用 AdamW，后来也增加了 Distributed Muon 方案。[官方后训练说明](https://github.com/Robbyant/lingbot-vla-v2#training)

\*\*第二，这些深度、视频辅助损失，确实为模型增加了动作之外的表征监督，但它们不等于语言问答的交叉熵损失。\*\*因此，官方方案可以概括为“全参数动作学习，同时保留感知和动态预测监督”，不能据此认定它对 VLM 的所有语言理解能力都提供了直接约束。

官方 RoboTwin 示例是在 **50 个任务的 clean 与 randomized 数据上联合后训练**；当前正式 YAML 设置为 **50,000 步、global batch 1024**。官方 README 报告 Muon 对应的成功率为 clean **93.52%**、randomized **92.80%**。[官方实验说明与结果](https://github.com/Robbyant/lingbot-vla-v2#training)

所以，对我们实验最有用的对照是：\*\*我们的全量分支在“更新 VLM 和动作专家原始权重”这个范围上与官方一致；但优化器、FM 的 L1/MSE 选择，以及保留哪些辅助监督，属于不同的训练配方。\*\*尤其在讨论“VLM 是否得到足够约束”时，需要把官方保留的深度、视频蒸馏也算进去。

以上结论针对官方目前公开的 **v2 RoboTwin 配置和代码**；发布检查点的完整历史训练配置没有成功读取，因此我没有把当前仓库中的每一个细节都当作该检查点历史运行的逐项记录。

给我检查一下我们之前参赛使用的损失函数是什么是否是上文中所示的这个，给我对比一下之间的差别使用表格或者别的什么图表也行

## 3. 助手（进展）

我会先查找之前参赛实际使用的训练脚本、配置和运行记录，确认损失是怎样计算和加权的，再与官方 RoboTwin 配方逐项对照。

## 4. 助手（进展）

已经定位到提交包所用的 BF16 30K 检查点，以及它的训练配置。初步结果显示，这一阶段只启用了动作流匹配损失；我正在核对模型内部的具体公式、掩码和父 LoRA 训练链，避免把“训练配置”和实际计算混为一谈。

## 5. 助手（进展）

核对中发现一个容易遗漏的细节：参赛的“全参数 30K”是在先前的动作 LoRA 模型上继续训练，父 LoRA 保留但冻结；提交镜像还专门加了补丁，使深度和视频辅助损失开关确实生效。我会把这些和官方配方的差别一起说明。

## 6. 助手

检查过了：**我们提交参赛的模型使用的是「仅动作的 MSE Flow Matching 损失」；它与上文的官方 RoboTwin 配方不相同。**两者都用 Flow Matching 学习动作，但我们的动作误差使用 MSE，并且关闭了官方配置中的深度、视频蒸馏和 MoE 路由辅助损失。

我核对的对象是初赛提交包中的 **BF16 全参数阶段 30K 检查点 `step_030000`**。提交说明明确记录了该模型及训练链；我也将本地训练脚本的 SHA256 与当时的启动记录核对，二者一致。[参赛复现说明](</home/lsy03/文档/ChatGPT/蚂蚁灵波具身大模型挑战赛/deliverables/CATL_IE_LAB_10G以内提交材料/04_复现与调优说明/reproduction_report.md:9>)、[训练启动记录](</home/lsy03/文档/ChatGPT/蚂蚁灵波具身大模型挑战赛/reports/pro5000-fullbf16-20261020/launch-manifest.json:84>)

| 损失项目 | 我们参赛的 BF16 30K | 官方公开的 RoboTwin 配方 |
|---|---|---|
| **动作 Flow Matching** | **MSE**：流场预测值与目标的平方误差；`loss_type="fm"` | **L1**：流场预测值与目标的绝对误差；`loss_type="L1_fm"` |
| 当前深度特征监督 | 未启用 | 启用；外层权重 `0.004` |
| 未来深度特征监督 | 未启用 | 启用；外层权重 `0.004` |
| 当前及未来视频特征监督 | 未启用 | 启用 DINO-Video 特征对齐；视频损失外层权重 `0.004` |
| MoE 序列级负载均衡损失 | 系数为 `0` | 启用；系数 `0.001` |
| MoE router z-loss | 系数为 `0` | 启用；系数 `0.0001` |
| 语言问答交叉熵 | 未使用 | 该 RoboTwin 配置也未提供这类直接语言问答监督 |

表中的官方权重来自[官方 RoboTwin 配置](https://github.com/Robbyant/lingbot-vla-v2/blob/main/configs/vla/robotwin/robotwin.yaml)。官方视频对齐内部还组合了 MSE 和余弦损失；这与“**动作**损失使用 L1”并不矛盾，它们作用于不同的目标。[官方模型损失实现](https://github.com/Robbyant/lingbot-vla-v2/blob/main/lingbotvla/models/vla/lingbot_vla/modeling_lingbot_vla_v2.py)

我们的设置可以在[训练模型代码](</home/lsy03/文档/ChatGPT/蚂蚁灵波具身大模型挑战赛/scripts/fullbf16_pro5000/model.py:61>)中直接看到：`loss_type="fm"`、`compute_auxiliary_losses=False`，两个 MoE 辅助损失系数也都设为零。提交镜像的[补丁](</home/lsy03/文档/ChatGPT/蚂蚁灵波具身大模型挑战赛/deliverables/CATL_IE_LAB_10G以内提交材料/02_代码材料/environment/model.patch:7>)使这个辅助损失开关真正控制深度和视频分支；数据处理也关闭了深度对齐和未来图像输入。[数据处理代码](</home/lsy03/文档/ChatGPT/蚂蚁灵波具身大模型挑战赛/scripts/fullbf16_pro5000/data.py:15>)

从公式看，我们每个训练微批次反向传播的目标可写成：

\[
L_{\text{我们}}
=
\frac{\sum_{i,j}m_{ij}\left(v_{\theta,ij}-(\epsilon-a)_{ij}\right)^2}
{\max\left(1,\sum_{i,j}m_{ij}\right)}
\]

这里 \(a\) 是归一化后的示范动作，\(\epsilon\) 是采样噪声，模型预测 \(v_\theta\) 来匹配目标流场 \(\epsilon-a\)。\(m\) 是有效动作掩码：例如片段末尾补齐出来的动作不会计入损失。训练时对 16 个微批次做梯度累积。[动作流场与 MSE 实现](</home/lsy03/文档/ChatGPT/蚂蚁灵波具身大模型挑战赛/deliverables/CATL_IE_LAB_10G以内提交材料/02_代码材料/upstream/lingbot-vla-v2/lingbotvla/models/vla/lingbot_vla/modeling_lingbot_vla_v2.py:787>)、[掩码计算](</home/lsy03/文档/ChatGPT/蚂蚁灵波具身大模型挑战赛/deliverables/CATL_IE_LAB_10G以内提交材料/02_代码材料/upstream/lingbot-vla-v2/lingbotvla/models/vla/lingbot_vla/modeling_lingbot_vla_v2.py:1290>)

直观地说，MSE 会更重视较大的流场误差，L1 对大误差的放大较少。例如单个误差为 `0.2` 时，MSE 是 `0.04`、L1 是 `0.2`；误差为 `2` 时，MSE 是 `4`、L1 是 `2`。**不能直接拿两种损失的数值大小判断模型谁更好**，因为计算尺度和包含的辅助项都不同。

还有几项会影响实验结果的差别，它们属于训练配方，**不是损失函数本身**：

| 训练设置 | 我们提交的模型 | 官方公开示例 |
|---|---|---|
| 初始化与训练范围 | 先训练动作 LoRA 至 30K；随后保留并冻结父 LoRA，将 VLM、动作专家等非 LoRA 原始参数设为可训练，再训练 30K | 示例配置从预训练模型进行全参数后训练，未使用 LoRA |
| 优化器 | `bitsandbytes.AdamW8bit` | 默认示例使用 Muon |
| 数据 | 50 个任务的 **clean** 数据；每任务 45 条训练、5 条验证 | 50 个任务的 **clean 与 randomized** 数据联合训练 |
| 本阶段训练规模 | 全参数阶段 30K 次更新，有效 batch 16 | 公开配置 50K 次更新，global batch 1024 |

我们此前把这个阶段称为“全参数微调”是有依据的，但要补充一个细节：**模型里仍然带着之前训练好的、被冻结的父 LoRA**；并且参数被设为可训练，不代表关闭的辅助分支中的每个参数都会获得梯度。[训练范围代码](</home/lsy03/文档/ChatGPT/蚂蚁灵波具身大模型挑战赛/scripts/fullbf16_pro5000/model.py:73>)、[官方训练说明](https://github.com/Robbyant/lingbot-vla-v2#training)

这也回答了之前关于 VLM 约束的问题：我们的视觉和语言主干会通过**动作损失的梯度**参与训练，但没有额外的深度、视频或语言问答损失直接监督它们；MoE 路由器同样可以通过动作目标更新，只是没有启用上述路由辅助约束。这说明监督来源比官方配方少，**但单凭配置不能断定语言能力一定退化，或断定它造成了多少成功率差距**。

已有记录中，我们的固定留出动作窗口 MSE-FM 验证损失从全参数阶段开始前的 **0.04202** 降至 30K 时的 **0.02872**，约下降 **31.7%**。这是离线动作损失，不能直接等同于闭环成功率或语言理解能力。[参赛复现说明](</home/lsy03/文档/ChatGPT/蚂蚁灵波具身大模型挑战赛/deliverables/CATL_IE_LAB_10G以内提交材料/04_复现与调优说明/reproduction_report.md:51>)

如果下一步要弄清**究竟是哪项差别有帮助**，建议固定初始化、数据、优化器、batch 和训练步数，依次对比：

1. MSE-FM；
2. L1-FM；
3. L1-FM + 深度及视频监督；
4. 在第 3 组上再加入 MoE 辅助损失。

这样相邻组分别检验动作误差形式、感知监督和路由约束。评测时同时看闭环成功率与独立的视觉语言任务；而且启用深度、视频监督需要接入教师目标和未来帧数据，不能只改一个损失名称。官方侧的结论仍以**目前公开的 RoboTwin 配置**为准，不等同于已确认发布检查点的全部历史训练细节。

## 此前归档的附件补充

以下资源在此前归档中与此对话关联，原始引用现已不可读取：

[a5638514ce9beb14--launch-manifest.json](../../assets/a5638514ce9beb14--launch-manifest.json)

[cf828b592dc48716--reproduction_report.md](../../assets/cf828b592dc48716--reproduction_report.md)
