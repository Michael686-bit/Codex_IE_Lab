# 牛奶任务等价指令审阅表

本包由 Codex 按既有总任务指令生成并检查文字含义。目标仍为：拿起桌上的牛奶瓶，放入蓝色料箱。

原始指令是 train_00。另有 7 条训练表达、2 条开发评测表达、2 条最终评测表达。中文释义仅用于审阅。

| ID | 用途 | 英文指令 | 中文释义 |
|---|---|---|---|
| train_00 | 训练 | Pick up the milk bottle from the table and place it into the blue bin. | 把桌上的牛奶瓶拿起来，放入蓝色料箱。 |
| train_01 | 训练 | Pick up the milk bottle from the table and put it in the blue bin. | 把桌上的牛奶瓶拿起来，放进蓝色料箱。 |
| train_02 | 训练 | Take the milk bottle off the table and place it inside the blue bin. | 把牛奶瓶从桌上拿起，放到蓝色料箱里面。 |
| train_03 | 训练 | Lift the milk bottle from the table, then put it into the blue bin. | 将牛奶瓶从桌上提起，然后放入蓝色料箱。 |
| train_04 | 训练 | Grasp the milk bottle on the table and place it in the blue bin. | 抓起桌上的牛奶瓶，放进蓝色料箱。 |
| train_05 | 训练 | Pick the milk bottle up off the table and set it down in the blue bin. | 从桌上拿起牛奶瓶，将它放在蓝色料箱内。 |
| train_06 | 训练 | Lift the milk bottle off the table and place it inside the blue bin. | 把牛奶瓶从桌上提起来，放入蓝色料箱。 |
| train_07 | 训练 | Take the milk bottle from the table and put it inside the blue bin. | 从桌上拿起牛奶瓶，放到蓝色料箱里面。 |
| validation_00 | 开发评测保留 | Put the milk bottle in the blue bin by picking it up from the table. | 拿起桌上的牛奶瓶，把它放进蓝色料箱。 |
| validation_01 | 开发评测保留 | Pick up the milk bottle that is on the table, then place it inside the blue bin. | 拿起位于桌上的牛奶瓶，然后放进蓝色料箱。 |
| test_00 | 最终评测保留 | Place the milk bottle inside the blue bin after lifting it from the table. | 将牛奶瓶从桌上提起后，放进蓝色料箱。 |
| test_01 | 最终评测保留 | Pick the milk bottle up from the table and put it down inside the blue bin. | 从桌上拿起牛奶瓶，再把它放到蓝色料箱里面。 |

## 已验证的绑定

- Episode 划分：{'train': 40, 'validation': 9, 'excluded': 1, 'test': 9}。
- 原有有效窗口数量：{'train': 4431, 'validation': 948, 'test': 1008}。
- 40 条训练示教均绑定同一个含 8 条指令的训练候选池；没有复制视频，也没有把它们计作 320 条独立示教。
- 验证与测试示教分别绑定其保留表达，同时保留标准指令作为配对基线；排除的 1 条没有候选表达。
- 对象、来源、目的地与操作目标保持一致；未添加朝向、速度、手臂选择、倒液体、开盖或额外撤手要求。

## 如何使用和修改

- 直接审阅本表即可，无需对 59 条示教分别输入同一句改写。修改上级目录 variants.json 后，用 build.py 生成一个新的输出目录。
- 自动检查覆盖重复、关键词、部分额外约束、数据哈希与划分；任意新句子的语义仍需审阅。
- heldout 仅指本次增强训练候选池不包含这些文本，不证明基础模型预训练从未见过这些句子。
- 当前训练器仍使用原来的总指令。本包尚未接入训练器，也未启动训练或真机运行。
- 后续读取器应先照常验证原始 task 和质量，再仅对训练样本的内存副本替换 task，最后调用 FeatureTransform。
- select_training_variant 是确定性的接入辅助函数：seed + round_id + batch + episode 决定选择；它拒绝验证、测试及排除示教。
- 表达等价不代表原始视频全部成功；原有质量标记、裁切记录与物理同步限制继续适用。