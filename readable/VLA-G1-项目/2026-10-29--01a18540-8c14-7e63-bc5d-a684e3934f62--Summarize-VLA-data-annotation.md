# Summarize VLA data annotation

- 归档编号：`01a18540-8c14-7e63-bc5d-a684e3934f62`
- 项目：VLA G1 项目
- 创建时间：2026-10-29T09:22:42.326000+08:00
- 更新时间：2026-10-29T09:41:35.170000+08:00
- 状态：活动
- 导出范围：用户可见消息与助手可见回复；不含隐藏推理和工具原始输出

## 1. 用户

<external_codex_apps_open_page>{"page_id":null}</external_codex_apps_open_page>

## 2. 用户

[https://arxiv.org/html/2607.06403v1#S3](https://arxiv.org/html/2607.06403v1#S3)

### 3.2Data Annotation

VLA pretraining benefits from manipulation videos paired with temporally aligned language supervision at both the task and subtask levels. We generate these annotations with a fully automated pipeline built on a vision–language model, and apply this pipeline across the pretraining dataset.

Specifically, we employ Qwen3.6-27B [[25](https://arxiv.org/html/2607.06403v1#bib.bib25)] to segment each manipulation video into a sequence of temporally contiguous subtasks and to generate the corresponding language instructions. For robotic platforms with multiple cameras, the overhead and wrist views are processed jointly to disambiguate gripper–object interactions. Each subtask is assigned an atomic action from a closed vocabulary of 18 categories (), together with the primary object of interaction and a concise instruction. In addition, a single video-level instruction summarizes the overall task. The annotated objects form a diverse, open vocabulary, as visualized in .

To keep the segmentation granularity consistent, the model groups the grasp, carry, and release phases of a single interaction into one subtask, and introduces a temporal boundary only when the manipulated object changes, the action type changes, or a sustained pause marks a transition to a new sub-goal. As summarized in , *move* and *transit* dominate in frequency, whereas fine-grained manipulations such as *cut*, *fold*, and *stir* are rare but have considerably longer mean durations.

Table 2: Closed vocabulary for subtask annotation. The vocabulary consists of 15 primitive manipulation actions and three auxiliary labels: transit for empty-hand motion, idle for stationary arms, and other for out-of-vocabulary actions.

| **Action**                         | **Description**                               | **Action** | **Description**                          |
| :--------------------------------- | :-------------------------------------------- | :--------- | :--------------------------------------- |
| **Primitive manipulation actions** |                                               |            |                                          |
| move                               | Relocate an object                            | fold       | Shrink flexible material                 |
| pour                               | Tilt a container to dispense contents         | unfold     | Expand flexible material                 |
| push                               | Slide an unheld object                        | wipe       | Move a tool across a surface             |
| pull                               | Draw an object closer                         | stir       | Move a tool circularly in a container    |
| rotate                             | Turn an object in place                       | cut        | Sever a target with a blade              |
| open                               | Open a hinged or articulated object           | press      | Press a button, switch, or surface       |
| close                              | Close a hinged or articulated object          | attach     | Insert or connect an object to a fitting |
| detach                             | Remove or disconnect an object from a fitting |            |                                          |
| **Auxiliary labels**               |                                               |            |                                          |
| transit                            | Move the gripper without object interaction   | idle       | Keep the arms stationary                 |
| other                              | Action outside the vocabulary                 |            |                                          |

[object](https://arxiv.org/html/2607.06403v1/subtask_duration_stats.svg)

Figure 5:Per-action statistics of the subtask annotations: duration composition, *frequency* (fraction of all subtasks), *total time* (fraction of the total annotated time), and *mean duration*. Actions are grouped as in ; *idle* is filtered out of the training data and omitted here.

[Refer to caption](https://arxiv.org/html/2607.06403v1/subtask_vocab_objects.png)

Figure 6:Word cloud of the manipulated objects in the subtask annotations, sized by frequency.

给我看下官方的标注规则是什么

给我看看我们的牛奶数据集的标注是否符合他们官方的标注要求？如果不符合，我应该怎么改？

## 3. 助手（进展）

我会先核对论文里公开的标注规则，再找到我们牛奶数据集的标注文件，检查动作类别、时间分段和语言指令是否一致，并给出具体修改建议。

## 4. 助手（进展）

论文最关键的分段规则已经确认：同一次物体交互中的“抓取、搬运、释放”应合成一个子任务。接下来我会用 G1 数据流水线技能核对本地牛奶数据的元数据和训练读取方式，区分已有标注与需要补充的内容。

## 5. 助手（进展）

已定位到当前训练使用的 5 批牛奶数据，共 59 条、10,569 帧。目前只看到统一的整段任务指令，没有子任务时间段、动作类别或交互对象字段；训练代码也只读取整段指令。

另外，官方下游微调文档与论文预训练标注流程需要分开看：现有数据可以用于当前的单任务微调，但还不能算完整复现了第 3.2 节的标注方式。我正在核对实际数据表和多视角样本，确认具体缺项。

## 6. 助手

_工具输出图片（原始工具文本未纳入归档）。_

![f8c9f85c3ccca65a--image-f8c9f85c3ccc.jpg](../../assets/f8c9f85c3ccca65a--image-f8c9f85c3ccc.jpg)

![9091480c1d3104d4--image-9091480c1d31.jpg](../../assets/9091480c1d3104d4--image-9091480c1d31.jpg)

![1765688ab702929e--image-1765688ab702.jpg](../../assets/1765688ab702929e--image-1765688ab702.jpg)

![c796cc4dd98bd296--image-c796cc4dd98b.jpg](../../assets/c796cc4dd98bd296--image-c796cc4dd98b.jpg)

![517a5af80b8b36b9--image-517a5af80b8b.jpg](../../assets/517a5af80b8b36b9--image-517a5af80b8b.jpg)

## 7. 助手（进展）

实际数据表已核对：59 条示教的所有帧都使用同一句任务指令，确实没有子任务标注。每批抽查的三视角关键帧也能看到抓瓶、移入蓝箱、松爪和撤手，整段指令与这些样本一致。

最需要补的是分段语义，以及训练时实际读取这些标注的逻辑。另有一项独立的质量问题：1,776 帧未通过现有时间配对检查；当前训练已经限制了可采样窗口，但这不等于完成了 `idle` 过滤，也不能通过补文字标注来修复。

## 8. 助手

我核对了论文、官方仓库，以及我们本地牛奶数据的实际文件。**结论是：现有整段任务指令基本合理，但缺少论文第 3.2 节要求的完整子任务标注，因此还不能算完整对齐他们的预训练标注方案。主要需要补的是“时间分段＋动作类别＋交互对象＋子任务指令”，并让训练代码真正使用这些信息。**

这里需要区分两个标准：第 3.2 节介绍的是他们的**预训练数据标注方案**；官方下游微调入口支持 LeRobot 数据，训练入口的 `prompt_type` 默认是 `global`。所以，目前只有整段任务指令的数据可以用于我们现有的单任务微调，不能仅因缺少子任务标注就判断数据不可用。[官方下游数据指南](https://github.com/Robbyant/lingbot-vla-v2/blob/be969b8fd117fb70550c5d4bf4bc328211b5b1b6/lingbotvla/data/vla_data/README.md)、[官方训练入口](https://github.com/Robbyant/lingbot-vla-v2/blob/be969b8fd117fb70550c5d4bf4bc328211b5b1b6/tasks/vla/train_lingbotvla.py)

论文明确公开的规则如下，右侧是我们当前的情况：

| 检查项 | 官方公开的标注规则 | 我们的牛奶数据 |
|---|---|---|
| 标注层级 | 每个视频有一条总任务指令，同时有与时间对应的子任务指令 | **有总任务指令，缺少子任务层** |
| 子任务时间段 | 视频划分为时间上连续的子任务序列 | 有 episode 和帧时间戳，**没有子任务起止边界** |
| 每段的语义信息 | 动作类别、主要交互对象、简短指令 | **没有单独保存这些子任务字段** |
| 动作类别 | 从固定的 18 类中选择 | 尚未标注 `move`、`transit`、`idle` 等类别 |
| 分段粒度 | 同一次交互的抓取、搬运、释放合并成一个子任务 | 目前尚未分段，需要按这个粒度补标 |
| 切分条件 | 操作对象变化、动作类型变化，或持续暂停表明转入新子目标 | 尚未记录对应的边界及依据 |
| 多视角 | 联合观察俯视和腕部视角，判断夹爪与物体交互 | 有头左、左腕、右前环视三路 RGB；**有素材，但尚未形成多视角子任务标注** |
| 静止片段 | 标为 `idle`，训练时过滤 | **没有 `idle` 标注，也没有基于它的过滤逻辑** |

上述规则来自[论文第 3.2 节、表 2 和图 5 图注](https://arxiv.org/html/2607.06403v1#S3.SS2)。

18 类动作就是：

- **15 类操作动作：**`move`、`pour`、`push`、`pull`、`rotate`、`open`、`close`、`detach`、`fold`、`unfold`、`wipe`、`stir`、`cut`、`press`、`attach`。
- **3 类辅助标签：**`transit`（无物体交互的空手移动）、`idle`（手臂静止）、`other`（词表外动作）。

对象名称是开放词汇，可以使用 `milk bottle`，不需要从固定对象清单中选择。**一个牛奶抓放数据集也不需要凑齐 18 类动作。**

论文说他们使用 Qwen3.6-27B 自动标注；这是其实现方法。在我检查的论文和公开仓库中，没有找到完整的自动标注提示词、标注 JSON 格式、暂停时长阈值或逐帧边界判定细则。因此，下面的字段设计和训练接入方式是针对我们项目的建议，不能称作官方原版标注文件格式。

我这次实际检查的是 `/mnt/data/VLA_data` 下当前训练使用的 **5 批牛奶数据**：9 月 30 日三批，10 月 9 日两批，合计 **59 条 episode、10,569 帧、10 Hz**。读取了各批的任务表、全部数据 Parquet、对齐计划和训练清单；5 份数据 Parquet 的哈希均与交付记录一致。

所有批次都只有一个任务，所有帧的 `task_index` 都是 `0`，对应：

> Pick up the milk bottle from the table and place it into the blue bin.

这句话可以继续作为总任务指令。我还分别抽查了每批一条示教的三视角关键帧，画面与抓瓶、放入蓝箱、松爪、撤手的过程一致。例如这份[牛奶示教三视角关键帧](/mnt/data/VLA_data/milk_left_20261009_103445/audit/episode_000007_contact.jpg)。

**我们现在缺的是更细的标注层，并没有发现“把抓取、搬运、释放错误地拆成三种动作标签”的现存标注——因为当前根本还没有这层标签。**

对于牛奶任务，我建议按下面的方式补标。表中的阶段仅在视频中确实存在时使用，每条示教的边界需要单独确定：

| 实际视频片段 | 建议动作类别 | 主要交互对象 | 子任务指令示例 |
|---|---|---|---|
| 开头等待、手臂静止 | `idle` | 无 | 标注保留，训练过滤 |
| 独立的空手接近或重新定位 | `transit` | 无 | Move the left gripper toward the milk bottle. |
| **抓住牛奶瓶 → 搬到蓝箱 → 放下并释放** | **`move`，整段合并** | `milk bottle` | Pick up the milk bottle from the table and place it into the blue bin. |
| 放好以后，空手离开料箱 | `transit` | 无 | Move the left gripper away from the blue bin. |
| 完成后停住、等待结束录制 | `idle` | 无 | 标注保留，训练过滤 |

其中最容易标错的地方有三个：

- **夹爪闭合不应直接标成 `close`，夹爪张开也不应直接标成 `open`。**这两个类别在论文表中指打开、关闭铰接或关节式物体；牛奶抓放中的夹爪开合应包含在这次 `move` 里。
- **把牛奶瓶放进箱子属于 `move`。**只有倾倒内容物才是 `pour`；普通入箱也不是插入配合件或连接接口意义上的 `attach`。
- **不要为了分段而机械拆开每个小动作。**抓取前的微调、搬运中的短暂停顿，应结合交互是否连续判断，不能统一按固定秒数切段。论文没有公开“暂停多少秒必须切分”的阈值。

这些是把[论文动作定义和分段原则](https://arxiv.org/html/2607.06403v1#S3.SS2)应用到我们牛奶任务上的判断。

具体修改时，我建议按这个顺序做：

1. **保留现在的总任务指令，新增独立的子任务标注文件。**
   每条记录至少保存：
   `batch_id`、`source_episode_id`、`dataset_episode_index`、`start_frame`、`end_frame_exclusive`、`atomic_action`、`primary_object`、`instruction`。
   起止帧建议统一采用左闭右开区间 `[start_frame, end_frame_exclusive)`；无交互对象可约定为 `null`。这些都是我们自己的工程约定，需要写清楚并统一使用。

   **动作类别建议叫 `atomic_action`，不要覆盖现有的 `action` 字段。**现有 `action` 是 8 维 SDK 已接受控制目标，具有不同的含义。

2. **在同一时间轴上联合查看头部和腕部视频，再确定边界。**
   使用导出数据的 episode 内帧号，并保留它与原始帧的映射。现有关键帧拼图适合抽查内容，不能直接当作精确同步后的分段依据。已有裁切的 episode 尤其要注意起点偏移。

3. **给 `idle` 加上训练过滤，并处理预测窗口跨边界的问题。**
   我们当前是 50 帧预测窗口，约 5 秒。如果某个窗口使用“撤手”的子任务指令，却把后面长时间等待也作为目标，就需要调整采样或损失掩码。对于按子任务指令训练的样本，可以在边界处截断有效目标并配套掩码。
   不建议直接删掉中间静止帧后，把前后动作拼成连续轨迹，这会改变原来的时间关系。正常操作中的短暂停顿也不能仅凭低速度就全部判成应删除的 `idle`。

4. **修改训练读取逻辑，让新增标注实际进入模型。**
   这是当前代码里一个明确需要改的地方：[训练数据读取代码](/home/lsy03/文档/ChatGPT/VLA%20G1%20项目/lingbot_joint_g1_flex/data.py:29)会检查每个样本的 `task` 是否等于固定总任务；随后也只把 `task` 送入特征转换。**仅新增一个子任务 JSON，模型不会自动用到它。**

   接入时应根据当前帧找到对应子任务，再按选定训练模式生成语言输入。考虑到我们部署时仍使用整段任务指令，我建议持续保留总任务指令样本，再实验加入子任务监督；混合比例需要验证，论文没有在这一节给出可直接照搬的数值。

5. **沿用现有 episode 级训练、验证、测试划分。**
   当前清单是 **40 条训练、9 条验证、9 条测试、1 条排除**。同一条示教拆出来的子任务应留在同一划分中，避免相近画面和轨迹同时进入训练集与测试集。[当前训练清单](<../../assets/1776d362a636b95e--manifest.json>)

另外，完整对齐官方数据处理流程，还涉及一项独立于文字标注的质量问题：**10,569 帧中，8,793 帧通过现有 `quality.temporal_match_valid` 检查，1,776 帧未通过，占 16.8%。**当前训练已经要求采样起点满足时间配对及动作有效条件，并要求后续动作窗口有效；但这不等于全部未来帧都通过时间配对，也不等于完成了 `idle` 过滤。[现有窗口筛选逻辑](</home/lsy03/文档/ChatGPT/VLA G1 项目/lingbot_joint_g1/source_audit.py:94>)

这些数据的交付记录仍保留 `training_ready=false`，训练清单也明确写着 `physical_sync_certified=false`。因此，补齐子任务文本后，视频与状态同步、跨相机配对和异常片段仍需按各自证据处理，不能靠重标注解决。[本地交付说明](/mnt/data/VLA_data/milk_left_20261009_100031/README.md)、[论文机器人数据预处理规则](https://arxiv.org/html/2607.06403v1#S3.SS1.SSS1)

本次结论覆盖了全部 59 条数据的标注结构和训练接入逻辑；视觉内容采用每批一条的关键帧抽查。具体每一段的起止帧、`idle` 总量，以及全部示教是否物理完成任务，还需要完整视频复核后才能确定。

[附件：1776d362a636b95e--manifest.json](../../assets/1776d362a636b95e--manifest.json)

## 9. 用户

给我查一下，官方论文中的标注和之前我们比赛的robotwin数据集的标注以及我现在使用的数据的标注的区别是什么我后续应该怎么做给我建议

## 10. 助手（进展）

我会把三套数据放在一起核对：论文的预训练标注、我们比赛实际使用的 RoboTwin 标注，以及当前 G1 牛奶数据。重点检查标注内容、时间粒度和训练时真正读入的指令，再据此给你后续建议。

## 11. 助手（进展）

已经确认一个关键区别：我们比赛的 RoboTwin 正式训练也使用整段任务指令，没有采用论文里的 18 类子任务时间标注。它比牛奶数据丰富的地方主要是覆盖了 50 个任务，而且每条示教会从多种语言表达中选取一句；牛奶数据目前所有示教都用同一句话。我会继续核对这些表达的来源，以及训练和评测如何区分 `seen`、`unseen` 指令。

## 12. 助手（进展）

比赛数据的全量统计已经完成：2,500 条示教中有 2,412 种不同的指令文本，但每条示教从头到尾仍使用同一句指令；正式训练的 2,250 条中有 2,178 种文本。原始指令分为 `seen` 和 `unseen`，我们转换时从 `seen` 中选一句，闭环评测使用 `unseen`。

这说明当前更值得优先补的是任务和目标选择的多样性，以及数据质量；仅给单一牛奶任务增加很多动作标签，未必能带来同样的收益。

## 13. 助手

查完后，我的建议是：**当前牛奶任务继续以“整段任务指令”训练为主，优先提高数据质量、目标选择能力和语言表达多样性；子任务标注可以逐步补充，但不应成为下一轮微调的前置条件。**

这次最关键的发现是：**我们比赛实际使用的 RoboTwin 数据，也没有采用论文第 3.2 节那套“18 类动作＋时间分段”的子任务标注。**因此，上一轮提到的“补齐子任务”，应理解为向论文预训练方案靠拢的一条升级路线，不能据此认定我们现在的微调标注方式错误。

本次比较中的“RoboTwin”指我们比赛正式训练清单里的 **50 个任务、每任务 50 条 clean 示教**；“当前数据”按前文指 G1 的五批牛奶数据。我实际读取并核对了：

- **比赛 RoboTwin：**2,500 条示教、549,787 帧；2,250 条训练、250 条验证。全体数据有 **2,412 种不同指令文本**，其中训练部分有 **2,178 种**。
- **当前 G1 牛奶：**59 条示教、10,569 帧；40 条训练、9 条验证、9 条测试、1 条排除。所有示教使用 **同一种指令文本**。

这些数量来自本地数据表和标签文件的统计，而不是官方数据集的宣传规模。[比赛训练清单](</home/lsy03/文档/ChatGPT/蚂蚁灵波具身大模型挑战赛/reports/robotwin50-data-manifest.json>)、[牛奶训练清单](<../../assets/1776d362a636b95e--manifest.json>)

三者的区别可以这样看：

| 比较项 | 论文中的预训练标注 | 我们比赛使用的 RoboTwin | 当前 G1 牛奶数据 |
|---|---|---|---|
| 服务目标 | 学习跨任务、跨物体、跨机器人的通用操作能力 | 微调并执行 50 种完整任务 | 微调“牛奶瓶放入蓝箱”这个任务 |
| 语言标注层级 | **整段任务＋带时间范围的子任务** | **整条 episode 的任务指令** | **整条 episode 的任务指令** |
| 标注生成方式 | VLM 联合观察视频，分段并生成描述 | 任务描述模板结合场景中的物体、属性、手臂等信息生成语言 | 采集入口预先固定一句英文任务指令 |
| 同一条示教内的指令 | 子任务指令随所处时间段变化，另有总任务指令 | 从头到尾使用同一句选定的总指令 | 从头到尾使用同一句总指令 |
| 动作语义类别 | 每个子任务使用固定 18 类中的一个 | 我们的训练版本没有这套逐段类别字段 | 没有这套逐段类别字段 |
| 对象描述 | 每个子任务明确主要交互对象，名称是开放词汇 | 对象类别、颜色、外形等可写进任务指令；原始场景元数据还记录对象与手臂信息 | 固定描述 `milk bottle` 和 `blue bin` |
| 语言多样性 | 任务与子任务层面都有描述 | 多任务、多对象描述、多种措辞；**同一任务可以有很多表达** | 同一任务、同一句话 |
| `idle` | 标注后从训练数据中滤除 | 我们的转换与训练没有按 `idle` 类别过滤 | 当前有质量筛选，没有语义上的 `idle` 标注过滤 |
| 实际训练读取 | 论文说明有两级语言监督，但未给出可完整照搬的混合细节 | 读取该 episode 对应的 `task` 文本 | 读取 `task`，并检查它必须等于固定牛奶任务 |

论文部分依据[第 3.2 节及表 2](https://arxiv.org/html/2607.06403v1#S3.SS2)；RoboTwin 的生成方式可在其[官方指令生成代码](https://github.com/RoboTwin-Platform/RoboTwin/blob/13c3c47ff4312dd62484bcd51be034af55c062d1/description/utils/generate_episode_instructions.py)中核实。

**这里有三个数字不能混为一谈：18 类是动作类别，50 个是完整任务，2,412 种是不同的指令文本。**一个完整任务可以包含多个动作；同一个任务也可以用很多句话表达。

例如，RoboTwin 中“拿起罐子、放进篮子、再提起篮子”的指令虽然描述了多个步骤，但我们训练时把整句话用于整个 episode，并没有给“拿罐子”和“提篮子”各自标起止帧。论文方案则会依据交互对象、动作类型或子目标的变化，形成带时间边界的子任务。这是**语言表达更丰富**和**时间标注更精细**之间的区别。

RoboTwin 的 `seen`、`unseen` 也值得借鉴，但要理解准确：

- 原始 episode 指令文件分别保存 `seen` 和 `unseen` 两组候选表达。我抽查的 4 个任务、12 条原始记录，每组各有 100 个候选。
- 我们转换时，从 `seen` 中**随机选一句并固定下来**，写入该 episode 的所有帧。当前训练没有在每次读取时重新抽取其余 99 句。[本地转换代码](</home/lsy03/文档/ChatGPT/蚂蚁灵波具身大模型挑战赛/scripts/prepare_robotwin50.py:86>)
- 比赛闭环评测配置使用 `instruction_type: unseen`。[本地评测配置](</home/lsy03/文档/ChatGPT/蚂蚁灵波具身大模型挑战赛/deployments/local-gpu1/configs/local-gpu1-full30k-500.json:19>)
- 这里的 `unseen` 主要是保留的语言模板、对象描述表达，**不等于机器人面对一种完全没训练过的新任务**。我们离线留出的 250 条验证示教仍来自 `seen` 指令池，也不能把“留出 episode”直接当作“未见语言测试”。[官方语言生成说明](https://robotwin-platform.github.io/doc/usage/description.html)

因此，对于牛奶数据，当前最明显的限制是：模型看到的训练目标始终相同，语言也始终相同。**如果只要求它完成固定的牛奶抓放，这种标注可以成立；如果希望它听懂“抓牛奶”“抓胶带”“抓面包”并选择不同目标，现有牛奶数据没有提供这种区别。**仅把一句话改写一百遍，也不会凭空产生不同目标对应不同动作的示教。

我建议后续按下面的优先级推进。

1. **先把牛奶任务作为可靠的单任务基线做好，保留总任务指令。**

   现有这句话可以继续使用：

   > Pick up the milk bottle from the table and place it into the blue bin.

   优先完整复核示教中的抓取成功、入箱、松爪和结束状态，检查任务文本是否与实际过程一致，并处理明显的等待、失败和时间配对问题。

   前一轮全量检查发现，牛奶数据有 **1,776 帧未通过现有时间配对检查**。当前训练已限制采样窗口，但物理同步仍未获得完整认证。文字补标不能解决这类问题，应继续依据视频、反馈和控制日志核对。[现有质量筛选逻辑](</home/lsy03/文档/ChatGPT/VLA G1 项目/lingbot_joint_g1/source_audit.py:94>)

   如果这个阶段的主要问题是抓不到、夹爪释放不对或入箱位置偏差，应先定位视觉、动作目标、时序和部署执行之间的问题，不能直接归因于缺少子任务标注。

2. **补充适量、准确的总任务表达，并单独检验语言泛化。**

   可以先为每种任务准备少量经过人工检查的等价表达，例如：

   - `Pick up the milk bottle and put it in the blue bin.`
   - `Move the milk bottle from the table into the blue bin.`

   每句话都必须保持目标、目的地和完成条件一致；不要随意加上数据里没有的方向、颜色或动作。将部分表达保留作语言测试，同一条轨迹的所有改写仍归入同一训练、验证或测试划分。

   这是值得借鉴 RoboTwin 的地方。但需要同步修改读取逻辑：目前牛奶训练代码要求 `task` 严格等于固定字符串，直接改数据表会触发检查失败。[当前读取逻辑](</home/lsy03/文档/ChatGPT/VLA G1 项目/lingbot_joint_g1_flex/data.py:29>)
   更合适的实现是保留原始标准指令，在训练读取时从经过审核的等价表达中选择，并记录使用的标注版本。

3. **如果目标是让 G1 根据语言选物体，优先构建多个目标的配套示教。**

   例如在相同或相似桌面布局中，同时摆放牛奶、胶带和面包，分别采集：

   - 指令要求牛奶，动作只操作牛奶；
   - 指令要求胶带，动作只操作胶带；
   - 指令要求面包，动作只操作面包。

   同时交换物体位置，避免模型用“左边那个”“离夹爪最近的那个”代替理解目标名称。这样的数据才提供了“指令改变，正确动作也应改变”的监督。

   我也检查了已有数据：本地已经有 **10 月 26 日的 20 条胶带格式数据**和 **10 月 27 日的 10 条面包格式数据**，尚未进入当前五批牛奶训练清单。可以先审查这两批，再决定补采哪些布局；两批交付记录仍为 `training_ready=false`，需要完成训练准入检查。[胶带数据]( /mnt/data/VLA_data/white_tape_left_20261026_152001/lerobot/dataset_v3/meta/info.json)、[面包数据](/mnt/data/VLA_data/bread_left_20261027_104958/lerobot/dataset_v3/meta/info.json)

4. **把论文式子任务标注作为下一步实验，先在代表性示教上验证收益。**

   对目前牛奶任务，核心操作通常只有一个：

   `move(milk bottle)：抓取 → 搬运 → 放入蓝箱 → 释放`

   可以另外标出实际存在的空手移动 `transit` 和静止等待 `idle`。不应再把抓取、搬运、释放拆成三个独立类别，也不应把夹爪张开、闭合分别当成论文中的 `open`、`close`。

   这类补标在当前任务中，最直接的用途是检查阶段边界、清理等待和定位失败。以后任务发展为“拿牛奶 → 开柜门 → 放进柜子 → 关柜门”，对象和动作类型发生多次变化，子任务标注的价值会更明显。

   如果子任务指令要参与训练，还必须决定推理时如何提供这些指令：继续支持总任务输入，或者增加阶段识别与指令切换。不能只在训练时给精细子任务，部署时却没有对应输入。论文这一节没有公开足以直接复现的全部训练混合和切换细节。

还有一个容易被“标注”这个词掩盖的区别：**语言标签和数值动作标签是两回事。**

我们的 RoboTwin 转换按源 `joint_action` 序列构造 `state=q[t]`、`action=q[t+1]`，是双臂加夹爪的 14 维数据；当前 G1 使用实测反馈作为 `state`、SDK 已接受目标作为 `action`，是左臂七关节加夹爪的 8 维数据。G1 训练时又将关节目标转成相对当前状态的增量，夹爪保持绝对宽度。不要为了模仿 RoboTwin，直接把 G1 的未来反馈替换成控制目标。[RoboTwin 转换实现](</home/lsy03/文档/ChatGPT/蚂蚁灵波具身大模型挑战赛/scripts/prepare_robotwin50.py:93>)、[G1 动作映射](</home/lsy03/文档/ChatGPT/VLA G1 项目/lingbot_joint_g1/prepared/g1_left7.yaml:8>)

两边数据的标称采样率也不同：比赛版本是 50 Hz，G1 是 10 Hz。因此同样 50 帧的预测窗口，覆盖的名义时间分别约为 1 秒和 5 秒。这需要在模型与控制适配中单独评估，不能通过换一种语言标注来弥补。

下一轮实验可以这样安排，先把每一步的作用分开验证：

| 实验 | 改动 | 主要回答的问题 |
|---|---|---|
| A：单任务基线 | 经过复核的牛奶数据，保留标准总指令 | 牛奶抓放本身能否稳定完成？ |
| B：语言表达扩展 | 同一批视频，增加准确的等价表达 | 换一种说法后，成功率是否保持？ |
| C：多个目标 | 加入合格的胶带、面包及配套布局示教 | 指令改变后，是否能选择正确物体？ |
| D：子任务监督 | 在前面方案上增加时间分段，并接入训练读取 | 分段是否改善阶段转换、完成率或等待行为？ |

A 与 B 应使用相同的轨迹划分和评测场景；D 应与使用相同数据、相同训练预算的总任务版本比较。评测分别记录**目标选对、抓取成功、放置成功、释放完成、任务结束**，并分别测试新措辞与新布局。这样才能判断后续收益来自数据质量、语言多样性、任务覆盖，还是子任务标注。

[附件：1776d362a636b95e--manifest.json](../../assets/1776d362a636b95e--manifest.json)

## 此前归档的附件补充

以下资源在此前归档中与此对话关联，原始引用现已不可读取：

[1d04e2b16fe7ee8b--robotwin50-data-manifest.json](../../assets/1d04e2b16fe7ee8b--robotwin50-data-manifest.json)

[995333dc8541285c--local-gpu1-full30k-500.json](../../assets/995333dc8541285c--local-gpu1-full30k-500.json)
