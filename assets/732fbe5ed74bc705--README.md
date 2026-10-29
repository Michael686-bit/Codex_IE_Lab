# 牛奶任务语言表达扩展 v1

用途：为既有 G1 牛奶任务增加等价总任务指令。原始视频、数值 action/state、质量标记、训练划分与现有训练器不变。本包只完成标注准备与校验。

- `variants.json`：可编辑的 12 条表达及用途、中文释义、文字审阅记录。
- `compiled/review.md`：直接阅读的审阅表。
- `compiled/episode_bindings.jsonl`：59 条原始示教对应的训练/评测候选指令 ID。
- `compiled/validation_report.json`：数据来源哈希、原有划分与窗口数的检查结果。
- `build.py`：仅用 Python 标准库生成、复核标注；提供确定性的 `select_training_variant` 接入辅助函数。

从项目根目录检查：

```bash
python3 -B annotations/milk_language_v1/build.py check
```

修改 `variants.json` 后，生成新的可审阅版本，不覆盖已生成的包：

```bash
python3 -B annotations/milk_language_v1/build.py build --output annotations/milk_language_v1/compiled_v2
```

v1 固定 8 条训练（含原句）、2 条开发评测、2 条最终评测。评测仅保留措辞，不代表预训练模型从未见过，也不代表已完成闭环评测。中文释义不进入训练。

训练接入需在原有读取器验证 canonical task、episode 和质量之后，对训练样本的内存副本选择并替换 `task`，再执行 FeatureTransform。不能直接给原数据里的 task_index 换值。当前代码没有做这一步，辅助函数不自动挂接任何训练器。

未来接入时，保留现有有效窗口及 episode 划分；语言改写不是新轨迹，不能将同一轨迹的不同改写分到训练与测试。最终测试表达不能进入调参训练池。

自动检测能检查结构和部分显式词语，不能证明任意新改写都语义等价。当前 12 条由 Codex 对照 canonical 指令逐条检查；没有新增逐帧视频成功验收。