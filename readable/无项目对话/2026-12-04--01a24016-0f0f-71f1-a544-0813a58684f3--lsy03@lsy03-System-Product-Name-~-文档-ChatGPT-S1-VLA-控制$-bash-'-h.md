# lsy03@lsy03-System-Product-Name:\~/文档/ChatGPT/S1 VLA 控制$ bash '/home/lsy03/文档/ChatGPT/S1 VLA 控制/run_s1_lingbot_real.sh' execute\ 正在加载 G1 13K 并在工作站预热。\ Overwriting feature type 'VideoFrame' (VideoFrame -> VideoFrame)\ [INFO][lingbotvla.models.vla.lingbot_vla.qwen3vl_in_vla:114] 12/04/2026 08:21:20 >> apply Qwen3-VL Lingbot patch\ \=====Action Expert V2 init 36 Layers, hidden=768, q_heads=32, kv_heads=8, head_dim=128.=====\ You are attempting to use Flash Attention 2 without specifying a torch dtype. This might lead to unexpected behaviour\ \=====Using Eager Attn=====\ [WARNING][lingbotvla.distributed.parallel_state:130] 12/04/2026 08:21:22 >> Parallel state has not been initialized. returning default Single-process state.\ /opt/lingbot-vla-v2/lingbotvla/ops/group_gemm/kernel/moe.py:43: UserWarning: Logical operators 'and' and 'or' are deprecated for non-scalar tensors; please use '&' or '|' instead\ &#x20; data < num_bins or data == NUM_BINS_LAST_UNUSED - 1,\ UserWarning: Enable tracemalloc to get the object allocation traceback\ /opt/lingbot-vla-v2/lingbotvla/ops/group_gemm/kernel/moe.py:43: UserWarning: Logical operators 'and' and 'or' are deprecated for non-scalar tensors; please use '&' or '|' instead\ &#x20; data < num_bins or data == NUM_BINS_LAST_UNUSED - 1,\ UserWarning: Enable tracemalloc to get the object allocation traceback\ Denoise 10 steps\ 模式 execute，S1 左臂一段 2 秒，参考速度上限 0.03 rad/s，七轴参考位移合计上限 0.02 rad。\ channel 2: open failed: connect failed: open failed\ S1 设备日志 /home/galbot/ie_lab/data/s1_model_trials/d2898c39fd45480fbd4b23077dc160e1\ channel 2: open failed: connect failed: open failed\ channel 2: open failed: connect failed: open failed\ channel 2: open failed: connect failed: open failed\ channel 2: open failed: connect failed: open failed\ NvRmMemInitNvmap failed with No such file or directory\ 549: Memory Manager Not supported\ \ \ \ \*\*\*\*NvRmMemInit failed\*\*\*\* error type: 196626\ \ \ \*\*\* NvRmMemInit failed NvRmMemConstructor\ channel 2: open failed: connect failed: open failed\ channel 2: open failed: connect failed: open failed\ channel 2: open failed: connect failed: open failed\ channel 2: open failed: connect failed: open failed\ channel 2: open failed: connect failed: open failed\ channel 2: open failed: connect failed: open failed\ channel 2: open failed: connect failed: open failed\ channel 2: open failed: connect failed: open failed\ channel 2: open failed: connect failed: open failed\ channel 2: open failed: connect failed: open failed\ channel 2: open failed: connect failed: open failed\ channel 2: open failed: connect failed: open failed\ channel 2: open failed: connect failed: open failed\ channel 2: open failed: connect failed: open failed\ channel 2: open failed: connect failed: open failed\ channel 2: open failed: connect failed: open failed\ channel 2: open failed: connect failed: open failed\ channel 2: open failed: connect failed: open failed\ channel 2: open failed: connect failed: open failed\ channel 2: open failed: connect failed: open failed\ channel 2: open failed: connect failed: open failed\ channel 2: open failed: connect failed: open failed\ channel 2: open failed: connect failed: open failed\ channel 2: open failed: connect failed: open failed\ channel 2: open failed: connect failed: open failed\ channel 2: open failed: connect failed: open failed\ channel 2: open failed: connect failed: open failed\ channel 2: open failed: connect failed: open failed\ channel 2: open failed: connect failed: open failed\ channel 2: open failed: connect failed: open failed\ channel 2: open failed: connect failed: open failed\ channel 2: open failed: connect failed: open failed\ channel 2: open failed: connect failed: open failed\ channel 2: open failed: connect failed: open failed\ channel 2: open failed: connect failed: open failed\ channel 2: open failed: connect failed: open failed\ Reports: /home/lsy03/文档/ChatGPT/S1 VLA 控制/reports/s1_smooth/execute-lc4u__ll\ Denoise 10 steps\ {"frame": null, "folder": "execute-lc4u__ll", "accepted": false, "reason": "ValueError: source observation expired before execution"}\ ^C试动会话已结束，请以停稳回执和现场反馈为准。\ lsy03@lsy03-System-Product-Name:\~/文档/ChatGPT/S1 VLA 控制$ \ 这是什么情况

- 归档编号：`01a24016-0f0f-71f1-a544-0813a58684f3`
- 项目：无项目对话
- 创建时间：2026-12-04T16:05:17.210000+08:00
- 更新时间：2026-12-04T17:27:00.459000+08:00
- 状态：活动
- 导出范围：用户可见消息与助手可见回复；不含隐藏推理和工具原始输出

## 1. 用户

lsy03@lsy03-System-Product-Name:\~/文档/ChatGPT/S1  VLA 控制$ bash '/home/lsy03/文档/ChatGPT/S1  VLA  控制/run_s1_lingbot_real.sh' execute\
正在加载 G1 13K 并在工作站预热。\
Overwriting feature type 'VideoFrame' (VideoFrame -> VideoFrame)\
[INFO][lingbotvla.models.vla.lingbot_vla.qwen3vl_in_vla:114] 12/04/2026 08:21:20 >> apply Qwen3-VL Lingbot patch\
\=====Action Expert V2 init 36 Layers, hidden=768, q_heads=32, kv_heads=8, head_dim=128.=====\
You are attempting to use Flash Attention 2 without specifying a torch dtype. This might lead to unexpected behaviour\
\=====Using Eager Attn=====\
[WARNING][lingbotvla.distributed.parallel_state:130] 12/04/2026 08:21:22 >> Parallel state has not been initialized. returning default Single-process state.\
/opt/lingbot-vla-v2/lingbotvla/ops/group_gemm/kernel/moe.py:43: UserWarning: Logical operators 'and' and 'or' are deprecated for non-scalar tensors; please use '&' or '|' instead\
&#x20; data < num_bins or data == NUM_BINS_LAST_UNUSED - 1,\
UserWarning: Enable tracemalloc to get the object allocation traceback\
/opt/lingbot-vla-v2/lingbotvla/ops/group_gemm/kernel/moe.py:43: UserWarning: Logical operators 'and' and 'or' are deprecated for non-scalar tensors; please use '&' or '|' instead\
&#x20; data < num_bins or data == NUM_BINS_LAST_UNUSED - 1,\
UserWarning: Enable tracemalloc to get the object allocation traceback\
Denoise 10 steps\
模式 execute，S1 左臂一段 2 秒，参考速度上限 0.03 rad/s，七轴参考位移合计上限 0.02 rad。\
channel 2: open failed: connect failed: open failed\
S1 设备日志 /home/galbot/ie_lab/data/s1_model_trials/d2898c39fd45480fbd4b23077dc160e1\
channel 2: open failed: connect failed: open failed\
channel 2: open failed: connect failed: open failed\
channel 2: open failed: connect failed: open failed\
channel 2: open failed: connect failed: open failed\
NvRmMemInitNvmap failed with No such file or directory\
549: Memory Manager Not supported\
\
\
\
\*\*\*\*NvRmMemInit failed\*\*\*\* error type: 196626\
\
\
\*\*\* NvRmMemInit failed NvRmMemConstructor\
channel 2: open failed: connect failed: open failed\
channel 2: open failed: connect failed: open failed\
channel 2: open failed: connect failed: open failed\
channel 2: open failed: connect failed: open failed\
channel 2: open failed: connect failed: open failed\
channel 2: open failed: connect failed: open failed\
channel 2: open failed: connect failed: open failed\
channel 2: open failed: connect failed: open failed\
channel 2: open failed: connect failed: open failed\
channel 2: open failed: connect failed: open failed\
channel 2: open failed: connect failed: open failed\
channel 2: open failed: connect failed: open failed\
channel 2: open failed: connect failed: open failed\
channel 2: open failed: connect failed: open failed\
channel 2: open failed: connect failed: open failed\
channel 2: open failed: connect failed: open failed\
channel 2: open failed: connect failed: open failed\
channel 2: open failed: connect failed: open failed\
channel 2: open failed: connect failed: open failed\
channel 2: open failed: connect failed: open failed\
channel 2: open failed: connect failed: open failed\
channel 2: open failed: connect failed: open failed\
channel 2: open failed: connect failed: open failed\
channel 2: open failed: connect failed: open failed\
channel 2: open failed: connect failed: open failed\
channel 2: open failed: connect failed: open failed\
channel 2: open failed: connect failed: open failed\
channel 2: open failed: connect failed: open failed\
channel 2: open failed: connect failed: open failed\
channel 2: open failed: connect failed: open failed\
channel 2: open failed: connect failed: open failed\
channel 2: open failed: connect failed: open failed\
channel 2: open failed: connect failed: open failed\
channel 2: open failed: connect failed: open failed\
channel 2: open failed: connect failed: open failed\
channel 2: open failed: connect failed: open failed\
Reports: /home/lsy03/文档/ChatGPT/S1  VLA 控制/reports/s1_smooth/execute-lc4u__ll\
Denoise 10 steps\
{"frame": null, "folder": "execute-lc4u__ll", "accepted": false, "reason": "ValueError: source observation expired before execution"}\
^C试动会话已结束，请以停稳回执和现场反馈为准。\
lsy03@lsy03-System-Product-Name:\~/文档/ChatGPT/S1  VLA 控制$ \
这是什么情况

## 2. 助手（进展）

我先核对这次运行保存的报告和脚本中的时间判定，确认错误发生在发指令之前还是执行过程中，再看看 SSH 通道和 `NvRmMemInit` 提示分别意味着什么。

## 3. 助手（进展）

本机报告显示，错误发生在准备下发轨迹之前。模型推理完成了，但程序计算出的观测年龄超过了 1.5 秒门槛。我正在核对这个年龄的计算方式，以及启动时反复出现的 SSH 提示。

## 4. 助手（进展）

代码中确实存在一个时间计算偏保守的问题：它把等待相机帧的部分时间也计入了观测年龄。我会用这次保存的预测离线复测规划和碰撞检查耗时，进一步确认导致超时的环节。

## 5. 助手（进展）

离线复测中，规划约 4 ms、净空计算约 1 ms；这次模型调用约 450 ms。原报告没有记录相机等待和文件写入的单独耗时。我会修正观测年龄的起算点并补充分段计时，保留机器人侧的 1.5 秒时效检查。

## 6. 助手（进展）

计时修正已经写好，模拟测试确认两点：等待相机帧不会重复计入年龄，真正超过门槛的观测仍会被拒绝。机器人侧的一次性凭据和 1.5 秒检查也保留着。

## 7. 助手

这次是我写的脚本在**下发动作前触发了观测超时检查**。根据本机报告和代码流程，程序没有调用本次左臂运动下发，S1 端当前状态没有在这次排查中重新读取。[本次运行报告](<../../assets/29aab66642475cf5--report.json>)

报告里的时间是：

- S1 返回观测时，最旧数据的年龄约 **0.087 秒**。
- 模型调用耗时约 **0.450 秒**。
- 从开始等待观测到轨迹规划完成，共约 **1.751 秒**。轨迹和净空检查本身都通过了。

问题在于我原来的代码把“等待相机帧”的时间也额外计进了观测年龄。按当时的计算方式，年龄上界至少达到 **1.838 秒**，超过了设定的 **1.5 秒**门槛，所以程序中止。旧报告缺少分阶段计时，无法仅凭它确定当时真实观测是否已经超过 1.5 秒。

我已经修正计时方式：从向 S1 请求该帧观测开始，保守计入整个请求往返和后续处理时间。**S1 端原有的 1.5 秒时效检查仍然保留。** 新报告也会分别记录观测等待、推理、规划、净空检查和写盘耗时。修正后的本机模拟及完整回归共 **139 项测试通过**；还没有做现场复测。

日志里的另外两类提示分别是：

- `channel 2: open failed` 很可能发生在 S1 设备进程启动期间，本机轮询远端套接字时它还没准备好。之后程序取得了 S1 关节和两路相机数据，说明连接后来建立了。
- `NvRmMemInit failed` 是 NVIDIA 内存管理相关提示，S1 以前的日志也出现过。本轮随后仍取得观测并完成推理，不能仅凭这条提示判断是磁盘满或模型损坏；具体底层原因还没有确认。

你可以先用修正后的脚本做一次**只读预演**，查看新增的时间记录：

```bash
bash '/home/lsy03/文档/ChatGPT/S1  VLA 控制/run_s1_lingbot_real.sh' preview
```

[附件：29aab66642475cf5--report.json](../../assets/29aab66642475cf5--report.json)

## 8. 用户

直接给改好的我真机运动脚本

## 9. 助手（进展）

我核对一下修正后的执行入口、试动范围和停止命令。

## 10. 助手

改好的 **S1 真机运动脚本**，在本机终端直接运行：

```bash
bash '/home/lsy03/文档/ChatGPT/S1  VLA 控制/run_s1_lingbot_real.sh' execute
```

这会使用 **LingBot-VLA 2.0 G1 13K**，控制 S1 **左臂执行一段 2 秒的小范围平滑试动**。夹爪保持当前开度，单轴参考速度上限为 **0.03 rad/s**，七轴参考位移合计上限为 **0.02 rad**。

运行中可按 **Ctrl+C** 请求停止，也可以在另一个终端运行：

```bash
bash '/home/lsy03/文档/ChatGPT/S1  VLA 控制/run_s1_lingbot_real.sh' stop
```

上次的观测时间计算问题已修正，本机测试通过；**修正后尚未再次进行 S1 真机试动**。运行前请确认有线连接、工作区和物理急停状态。

## 11. 用户

channel 2: open failed: connect failed: open failed\
channel 2: open failed: connect failed: open failed\
channel 2: open failed: connect failed: open failed\
channel 2: open failed: connect failed: open failed\
channel 2: open failed: connect failed: open failed\
channel 2: open failed: connect failed: open failed\
channel 2: open failed: connect failed: open failed\
channel 2: open failed: connect failed: open failed\
channel 2: open failed: connect failed: open failed\
channel 2: open failed: connect failed: open failed\
channel 2: open failed: connect failed: open failed\
channel 2: open failed: connect failed: open failed\
channel 2: open failed: connect failed: open failed\
channel 2: open failed: connect failed: open failed\
channel 2: open failed: connect failed: open failed\
channel 2: open failed: connect failed: open failed\
channel 2: open failed: connect failed: open failed\
channel 2: open failed: connect failed: open failed\
channel 2: open failed: connect failed: open failed\
channel 2: open failed: connect failed: open failed\
channel 2: open failed: connect failed: open failed\
Reports: /home/lsy03/文档/ChatGPT/S1  VLA 控制/reports/s1_smooth/execute-83va5nq5\
Denoise 10 steps\
{"frame": null, "folder": "execute-83va5nq5", "accepted": false, "reason": "RuntimeError: device refused execute: TimeoutError: 首个左臂指令前观测已过期; stop/standstill unconfirmed: stop or physical standstill unconfirmed"}\
swig/python detected a memory leak of type 'galbot::embosa::Node \*', no destructor found.\
swig/python detected a memory leak of type 'std::shared_ptr< galbot::embosa::QueueReader > \*', no destructor found.\
swig/python detected a memory leak of type 'std::shared_ptr< galbot::embosa::QueueReader > \*', no destructor found.\
lsy03@lsy03-System-Product-Name:\~/文档/ChatGPT/S1  VLA 控制$ \
这是干啥 又触发什么限制了？

## 12. 助手（进展）

我先核对这次报告和设备端代码，确认“首个指令前过期”发生在哪一步，以及后面的“未确认停稳”是否代表动作曾经下发。

## 13. 助手（进展）

这次已经通过了电脑端的超时检查，报错发生在 S1 设备端准备首条左臂指令时。日志还没有给出明确的停稳回执，请先保持现场观察并确认左臂静止。我正在核对为什么首条指令没能及时受理。

## 14. 助手（进展）

电脑端这次已通过检查，报错来自 S1 端的观测有效期。我会使用 `galbot-s1-wired-ssh` 只读核对该次设备日志，确认首个目标的受理状态和停稳结果。

## 15. 助手（进展）

设备日志确认了：这次 12 个控制周期里，左臂受理数为 0、夹爪指令为 0；日志记录的 `stationary_verified` 为 `true`。后面的“停稳未确认”是程序把“未收到停止指令回执”和“未确认停稳”合并成了一条报错。我会把这两个结果分开，并修正首段起步时序。

## 16. 助手（进展）

原因已定位：设备端等待了约 0.35 秒确认静止后，轨迹前段起步很慢。12 个周期里，目标和反馈的最大差值只有 **0.000175 rad**，小于遥操后端的 **0.00025 rad 死区**，因此还没产生运动段，观测就到了 1.5 秒期限。我正在用原来的 S1 后端做离线重放，验证修正后的起步和停止流程。

## 17. 助手（进展）

已用这次的真实预测轨迹，在本机接入原 S1 控制监督代码做了模拟重放。修正方案会先受理一个“保持当前实测位置”的左臂段，再按原来的 2 秒轨迹起步；观测有效期和速度限值都不放宽。

## 18. 助手（进展）

起步时序和停稳结果的区分已修改。本机用这次保存的轨迹重放了原 S1 监督逻辑，模拟设备先受理保持段，再连续受理了后续运动段。现在做最后一轮回归检查。

## 19. 助手

这次触发的是 **S1 设备端的 1.5 秒观测有效期**。我查看了这轮设备日志，确认当时左臂运动目标**受理 0 次**，夹爪命令 **0 次**；日志记录那一轮结束时 `stationary_verified: true`。

上次修改的电脑端计时这次已经通过，提交给设备前的观测年龄上界约 **0.575 秒**。设备端随后需要确认静止，再按平滑轨迹起步。该轨迹的前段变化很小，12 个控制周期里，记录到的目标与反馈最大差值约 **0.000175 rad**，小于原 S1 遥操后端的 **0.00025 rad 死区**。结合代码看，后端因此一直没有生成非零运动段，直到观测有效期结束。[本轮报告](<../../assets/9c5a8d21edd1340a--report.json>)

后面的 `stop/standstill unconfirmed` 也是我写的结果处理不准确。这轮没有受理目标，因此没有对应的停止指令回执，`stop_ack` 为 `false`；设备日志同时记录 `stationary_verified` 为 `true`。这两项此前被合并成了一条报错。上述停稳结果是**本次运行结束时**的记录，当前状态仍以现场为准。

我已经修改脚本：

- 在观测有效期内，先向左臂发送一个**当前位置保持目标**；受理后从轨迹起点执行原来的 2 秒平滑段。**1.5 秒时效、位移和速度上限没有放宽**。
- 将“没有下发目标但已确认停稳”单独报告，避免再次显示混淆的停稳错误。
- 启动时先等待 S1 端套接字就绪，再探测连接，减少重复的 `channel 2: open failed` 提示。

我用这次保存的轨迹和原 S1 控制监督代码，在**模拟 SDK** 中重放了慢起步过程。模拟结果受理了保持段和后续运动段，并确认停稳；完整本地回归 **148 项通过**。修复后还没有在 S1 上执行真实动作。

日志末尾的 `swig/python detected a memory leak` 出现在原生相机对象退出清理时，不是这次过期中止的直接报错，是否存在持续泄漏还需要单独检查。

[附件：9c5a8d21edd1340a--report.json](../../assets/9c5a8d21edd1340a--report.json)

## 20. 用户

给我修改完bug 的脚本，并核验一下是否会有其他奇奇怪怪的限制问题可能出现，导致我没法看到机械臂正常运动

## 21. 助手（进展）

我会沿着真机脚本从取帧到停稳逐段核验，用你上一轮保存的轨迹重放，并检查哪些条件可能让左臂一直不动，或者让它动了但日志没说清楚。

## 22. 助手（进展）

又发现一个会误导现场判断的情况：旧脚本会把 SDK 受理轨迹和机械臂实际移动混在一起。上一轮保存的轨迹最大单轴变化只有约 **0.17°**，本身就不容易肉眼看清。我会补上实测位移结果，并区分“目标很小”“有受理但反馈没动”和“设备拒绝”。

## 23. 助手（进展）

用上一轮轨迹重放后，修正版在模拟的 30、60、120 Hz 反馈下都完成了单段。按当前 S1 标定估算，这段的法兰位移只有约 **1.05 mm**。我还发现旧的超时报错会把“已受理但没有实测位移”和“SDK 没有受理”混在一起，正在把两种情况分开。

## 24. 助手（进展）

最终重放结果已经出来：同一条轨迹在三种模拟反馈节拍下都完成了运动段和停稳。模拟 SDK 接单但关节反馈不动时，新版会明确报告“未确认左臂移动”；如果只受理保持段，也会单独报出。

## 25. 助手

**修好的真机脚本已经更新。** 在本机终端运行下面这条命令，会用 G1 13K 执行 **S1 左臂 2 秒单段试动**。脚本会先核对现场观测和净空，再下发目标。运行中按 `Ctrl+C` 可请求停止。[启动脚本](</home/lsy03/文档/ChatGPT/S1  VLA 控制/run_s1_lingbot_real.sh>)

```bash
bash '/home/lsy03/文档/ChatGPT/S1  VLA 控制/run_s1_lingbot_real.sh' execute
```

**有个直接影响你能不能看清的点：**上一轮轨迹的最大单轴变化只有 **0.174°**，按 S1 标定模型估算，左腕法兰离起点最远约 **1.05 mm**。即便执行成功，肉眼也可能很难看清。新版终端会显示 `measured_max_joint_deg` 和 `motion_feedback_verified`，把 **SDK 接单**和**关节反馈确认移动**分开。只接收了保持目标，或接收了运动段但反馈没动，都会明确报出。[试动说明](<../../assets/9d91d468ae08a217--s1_g1_arm_trial.md>)

我也核对了还可能挡住运动的条件：**控制锁被占用或左臂控制器未就绪、相机与关节反馈未对齐、净空不够，以及模型预测的动作太小**。原来只有设备端才会报出的最小位移限制，现在预演也会显示。运行中，控制器在死区内正常维持参考位置，也不会再被误报成 SDK 未受理。

用你上一轮保存的轨迹接入原 S1 监督器和模拟 SDK，在 **30、60、120 Hz** 三种模拟反馈下都完成了运动段和停稳；也验证了观测过期、只接收保持段、接单后反馈不动的分支。**152 项本地测试通过。** 这版的真机关节跟随还没有现场复测。

[附件：9d91d468ae08a217--s1_g1_arm_trial.md](../../assets/9d91d468ae08a217--s1_g1_arm_trial.md)

## 26. 用户

lsy03@lsy03-System-Product-Name:\~/文档/ChatGPT/S1  VLA 控制$ bash '/home/lsy03/文档/ChatGPT/S1  VLA  控制/run_s1_lingbot_real.sh' execute\
正在加载 G1 13K 并在工作站预热。\
Overwriting feature type 'VideoFrame' (VideoFrame -> VideoFrame)\
[INFO][lingbotvla.models.vla.lingbot_vla.qwen3vl_in_vla:114] 12/04/2026 09:11:57 >> apply Qwen3-VL Lingbot patch\
\=====Action Expert V2 init 36 Layers, hidden=768, q_heads=32, kv_heads=8, head_dim=128.=====\
You are attempting to use Flash Attention 2 without specifying a torch dtype. This might lead to unexpected behaviour\
\=====Using Eager Attn=====\
[WARNING][lingbotvla.distributed.parallel_state:130] 12/04/2026 09:12:00 >> Parallel state has not been initialized. returning default Single-process state.\
/opt/lingbot-vla-v2/lingbotvla/ops/group_gemm/kernel/moe.py:43: UserWarning: Logical operators 'and' and 'or' are deprecated for non-scalar tensors; please use '&' or '|' instead\
&#x20; data < num_bins or data == NUM_BINS_LAST_UNUSED - 1,\
UserWarning: Enable tracemalloc to get the object allocation traceback\
/opt/lingbot-vla-v2/lingbotvla/ops/group_gemm/kernel/moe.py:43: UserWarning: Logical operators 'and' and 'or' are deprecated for non-scalar tensors; please use '&' or '|' instead\
&#x20; data < num_bins or data == NUM_BINS_LAST_UNUSED - 1,\
UserWarning: Enable tracemalloc to get the object allocation traceback\
Denoise 10 steps\
模式 execute，S1 左臂一段 2 秒，参考速度上限 0.03 rad/s，七轴参考位移合计上限 0.02 rad。\
S1 设备日志 /home/galbot/ie_lab/data/s1_model_trials/c5a1fb3155894756a842763b59cf7123\
NvRmMemInitNvmap failed with No such file or directory\
549: Memory Manager Not supported\
\
\
\
\*\*\*\*NvRmMemInit failed\*\*\*\* error type: 196626\
\
\
\*\*\* NvRmMemInit failed NvRmMemConstructor\
Reports: /home/lsy03/文档/ChatGPT/S1  VLA 控制/reports/s1_smooth/execute-7xcvf_ng\
Denoise 10 steps\
{"frame": null, "folder": "execute-7xcvf_ng", "accepted": true, "reason": [], "planned_max_joint_deg": 0.1757, "arm_motion_receipts": 34, "measured_max_joint_deg": 0.171, "motion_feedback_verified": true}\
swig/python detected a memory leak of type 'galbot::embosa::Node \*', no destructor found.\
swig/python detected a memory leak of type 'std::shared_ptr< galbot::embosa::QueueReader > \*', no destructor found.\
swig/python detected a memory leak of type 'std::shared_ptr< galbot::embosa::QueueReader > \*', no destructor found.\
lsy03@lsy03-System-Product-Name:\~/文档/ChatGPT/S1  VLA 控制$ \
我并没有看到肉眼可见的运动，给我看下什么情况

## 27. 助手（进展）

我会核对这轮的关节反馈，并用 S1 的标定模型算一下手腕法兰实际走了多远，确认日志里的 0.171° 对应什么量级。

## 28. 助手

_工具输出图片（原始工具文本未纳入归档）。_

![3f12114d6dac97e8--image-3f12114d6dac.png](../../assets/3f12114d6dac97e8--image-3f12114d6dac.png)

## 29. 助手（进展）

这轮确实有实测运动。左臂变化最大的 J2 转了约 0.171°；按关节反馈和 S1 标定模型推算，手腕法兰离起点最远约 0.82 mm。我把规划和反馈放在同一张图上，方便对照。

## 30. 助手

_工具输出图片（原始工具文本未纳入归档）。_

![69d1c7293878947e--image-69d1c7293878.png](../../assets/69d1c7293878947e--image-69d1c7293878.png)

## 31. 助手

**这轮左臂确实动了，但手腕法兰离起点最远只有约 0.82 毫米，肉眼很难看出来。** 我核对了 60 个关节反馈采样点。变化最大的 **J2 实测转了 0.171°，规划是 0.176°**。S1 受理了 34 个运动段，结束时也确认了停稳。[本轮真机报告](<../../assets/d6ce7cb410072451--report.json>)

幅度小是因为当前入口是 **2 秒微动试验**。这次脚本把模型给出的关节位移统一缩放到了原来的约 **1.31%**。按 S1 标定模型推算，规划中的法兰最大位移也只有 **0.91 毫米**，和关节反馈推算出来的 **0.82 毫米**接近。

图里灰色虚线是规划，绿色实线来自真机关节反馈。下图的毫米数是用实测关节角和标定模型推算的。

![S1 本轮试动的 J2 角位移与手腕法兰距离对比](<../../assets/69d1c7293878947e--image-69d1c7293878.png>)

[附件：d6ce7cb410072451--report.json](../../assets/d6ce7cb410072451--report.json)

![69d1c7293878947e--image-69d1c7293878.png](../../assets/69d1c7293878947e--image-69d1c7293878.png)

## 32. 用户

给我生成不需要缩放的S1真机运动脚本

## 33. 助手（进展）

我会把“不缩放”按关节位移比例为 1.0 来做，保留原来的微动入口。先用上一轮保存的原始预测核对位移、速度和净空，再决定新的真机入口怎样执行这段轨迹。

## 34. 助手（进展）

上一轮原始预测里，光 J2 就要求走约 14.6°，超过现有入口单轴 10° 的起点范围。新版会保留原始关节目标，执行从起点起连续合规的前缀，并通过延长时间满足原有速度限制。报告会标明执行了几步、在哪里截断。

## 35. 助手（进展）

用上一轮数据离线重排后，前 12 个原始目标可以逐点保留，约 16.8 秒走完。按标定模型估算，J2 最大变化约 9.10°，法兰位移约 49 毫米。这条前缀通过了分段自碰和桌面净空检查。

## 36. 助手（进展）

已核对保留的每个目标角度，和模型原值逐点一致。较慢的反馈节拍模拟暴露了跟踪余量不足的问题，所以我会把参考轨迹再放慢。这条录像中的动作预计约 28 秒走完，法兰位移仍约 49 毫米。

## 37. 助手

**已生成 S1 左臂原幅度真机脚本**。它沿用 G1 13K，保留原始关节目标，角度增益为 **1.0**，通过延长时间来限速。夹爪保持当前开度。[原幅度脚本](</home/lsy03/文档/ChatGPT/S1  VLA 控制/run_s1_lingbot_unscaled.sh>)

接好 S1 有线连接、确认左臂活动范围清空且物理急停可用后，在现场终端运行：

```bash
bash '/home/lsy03/文档/ChatGPT/S1  VLA 控制/run_s1_lingbot_unscaled.sh' execute
```

把 `execute` 换成 `preview` 可以先查看保留步数、预计时长和首个越界目标。脚本最多取前 20 步，遇到越界目标就停在此前最后一个合规目标，已保留的角度逐点不变。运行中按 `Ctrl+C` 请求停止。[操作说明](<../../assets/9d91d468ae08a217--s1_g1_arm_trial.md>)

用上一轮保存的预测回放，**前 12 步逐点保持原角度**，第 13 步的 J2 超出参考范围。这段预计 **28.2 秒**，J2 最大变化约 **9.1°**，法兰最大位移估算约 **49 毫米**。本机自碰和桌面净空检查通过，模拟控制完成了跟踪和停稳，**155 项本地测试通过**。原幅度版本尚未在真机上执行，现场轨迹会根据最新观测重新计算。

[附件：9d91d468ae08a217--s1_g1_arm_trial.md](../../assets/9d91d468ae08a217--s1_g1_arm_trial.md)
