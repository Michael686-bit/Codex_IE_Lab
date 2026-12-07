# 给我解释一下 def run(args, bounds, guard, directory):

- 归档编号：`01a24009-4f4c-78d0-a7e9-c263277eb4c1`
- 项目：无项目对话
- 创建时间：2026-12-04T15:51:21.679000+08:00
- 更新时间：2026-12-04T15:52:14.234000+08:00
- 状态：活动
- 导出范围：用户可见消息与助手可见回复；不含隐藏推理和工具原始输出

## 1. 用户

给我解释一下 def run(args, bounds, guard, directory):

## 2. 助手（进展）

我会结合 `run()` 的实际代码，按启动、会话运行和收尾三个阶段解释，并把四个参数分别对应到当前 30 Hz 采集配置。

## 3. 助手

`run()` 负责管理**一次电脑端遥操作会话的整个过程**。它先准备 GP001 主手，再启动 S1 端程序，然后进入遥操作循环，最后关闭连接和清理资源。[查看完整函数](</home/lsy03/文档/ChatGPT/读取额外的硬盘/s1_live_teleop_j6_39/pc.py:383>)

```text
准备 GP001
    ↓
等待主手数据
    ↓
生成会话编号，启动 S1 端程序
    ↓
准备跟随器、关节显示和语音
    ↓
进入 drive() 遥操作循环
    ↓
退出并清理资源
```

函数的定义是：

```python
def run(args, bounds, guard, directory):
```

这四个参数由 `main()` 准备好后传入。

| 参数 | 含义 |
|---|---|
| `args` | 启动参数对象，里面有 `args.tracking`、`args.seconds`、`args.show_joints` 等设置。 |
| `bounds` | 从 S1 校准模型中读取的关节范围等信息，后面用于创建跟随器。 |
| `guard` | 用于其他跟随模式的几何碰撞检查对象。当前 30 Hz 配置传入的是 `None`。 |
| `directory` | 电脑端创建的临时目录，GP001 读取程序会用它保存临时信息。 |

当前 30 Hz 配置在 `main()` 里实际调用的是 `run(args, bounds, None, path)`。[查看调用位置](</home/lsy03/文档/ChatGPT/读取额外的硬盘/s1_live_teleop_j6_39/pc.py:809>)

下面按代码顺序来看。

1. **找到并启动 GP001 主手读取程序**

   ```python
   device = find_device(args.device)
   master = Master(LiveInput(device, directory))
   requested_halt = False
   ```

   `find_device()` 查找 GP001 的串口设备。如果启动参数指定了 `--device`，就检查指定设备；否则自动查找。

   `LiveInput(device, directory)` 启动读取程序，获取主手数据。外面的 `Master(...)` 接收这些数据，管理最新的关节角、扳机和按键状态。

   `requested_halt` 是一个停止标记，初始值为 `False`。

2. **监听 Ctrl+C 和终止信号**

   ```python
   def interrupt(*_):
       nonlocal requested_halt
       requested_halt = True

   previous_handlers = {
       sig: signal.signal(sig, interrupt)
       for sig in (signal.SIGINT, signal.SIGTERM)
   }
   ```

   这里在 `run()` 内部定义了一个 `interrupt()` 函数。收到 `SIGINT`（通常是 Ctrl+C）或 `SIGTERM` 时，它把停止标记改成 `True`。

   `nonlocal requested_halt` 的意思是修改外层 `run()` 中的变量。`previous_handlers` 保存原来的信号处理方式，退出时会恢复。

3. **等待主手出现新鲜数据**

   ```python
   deadline = time.monotonic() + 12

   while master.fresh() is None:
       master.poll()

       if master.stopped or requested_halt:
           return 0

       if time.monotonic() > deadline:
           raise TimeoutError("GP001 未收到持续的新数据")

       time.sleep(0.005)
   ```

   `master.poll()` 尝试读取新的主手数据，`master.fresh()` 判断当前是否有可用的新数据。

   程序最多等待约 **12 秒**。循环中每次休息 `0.005` 秒，也就是 5 毫秒。如果超时还没有数据，就抛出异常。如果这时已经收到 STOP 或退出信号，就提前返回。

   这里的 5 毫秒是**启动时等待输入的检查间隔**，30 Hz 的跟随周期由后续控制流程决定。

4. **清掉启动过程中产生的按键动作**

   ```python
   master.sent(master.latest)
   ```

   这句会把当前样本标记为已处理，并清除积累的按键状态。代码注释说明了目的：等 S1 准备好后，再由操作者按键接合跟随。

5. **生成会话编号并启动 S1**

   ```python
   session = str(uuid.uuid4())
   run_id = time.strftime("s1_%Y%m%d_%H%M%S_") + session[:8]

   print(f"RUN_ID={run_id}  模式={args.mode}", flush=True)

   proc, wire = startup(args, session, run_id)
   ```

   `session` 是完整的随机 UUID，用来标识这次会话。`run_id` 把时间和 UUID 的前 8 位组合起来，形成便于查看的会话名称，例如：

   ```text
   s1_20261201_142702_232c64df
   ```

   `startup()` 会准备 S1 端需要的程序包，通过 SSH 启动远端会话，然后返回两个对象。

   - `proc` 是电脑端创建的 SSH 子进程。
   - `wire` 封装了双方通信的读写管道，后面通过它交换反馈、主手输入和状态消息。

   此时会话已经开始启动。S1 端准备就绪后的 `ready` 消息由后面的 `drive()` 处理。[查看 startup](</home/lsy03/文档/ChatGPT/读取额外的硬盘/s1_live_teleop_j6_39/pc.py:320>)

6. **创建跟随器和可选的显示、语音功能**

   ```python
   display = audio = None
   drain_audio = False

   follower = Follower(
       bounds,
       travel_range(args.range_deg),
       absolute=args.tracking in ABSOLUTE_PROFILES,
       clamp_targets=getattr(args, "joint_target_clamp", False),
       j6_target_39=getattr(args, "j6_target_39", False),
   )
   ```

   `Follower` 负责根据主手输入计算机器人左臂的目标，并检查目标范围。

   对当前 30 Hz 配置来说，`absolute`、`clamp_targets` 和 `j6_target_39` 都会启用，分别对应绝对角跟随、逐关节目标限幅和 J6 的 ±39°目标限制。

   `getattr(args, "joint_target_clamp", False)` 表示读取 `args.joint_target_clamp`。如果对象没有这个属性，就使用默认值 `False`。[查看 Follower](</home/lsy03/文档/ChatGPT/读取额外的硬盘/s1_live_teleop_j6_39/control.py:131>)

   随后程序根据参数创建显示和语音对象：

   ```python
   if args.show_joints:
       display = JointDisplay()

   if getattr(args, "audio_prompts", False):
       try:
           audio = CaptureAudio()
       except (RuntimeError, OSError) as exc:
           print(f"S1 采集语音启动失败，继续采集。{exc}")
   ```

   启用了 `--show-joints` 就显示关节信息，启用了 `--audio-prompts` 就准备语音提示。如果这里捕获到语音启动错误，程序会打印原因并继续。

7. **进入真正的遥操作循环**

   ```python
   code = drive(
       args, wire, master, follower, guard, session,
       lambda: requested_halt, display, audio
   )

   drain_audio = code == 0
   return code
   ```

   `drive()` 会持续读取主手、接收 S1 的反馈、计算目标、发送消息，并处理录制状态。它结束后，`run()` 将结果作为 `code` 返回。

   `lambda: requested_halt` 可以理解成一个随时查询停止标记的小函数。`drive()` 每次调用它，都能得到当时最新的 `requested_halt` 值。

   `code == 0` 表示 `drive()` 返回了正常结果，程序据此决定关闭语音时是否允许已排队的提示音继续播放。[查看 drive](</home/lsy03/文档/ChatGPT/读取额外的硬盘/s1_live_teleop_j6_39/pc.py:443>)

8. **退出时清理资源**

   `run()` 使用了多层 `try ... finally`。`finally` 中的代码会在 `drive()` 返回或运行中发生异常时执行。

   它依次处理语音和关节显示，关闭 `wire`，调用 `retire(proc)` 收尾 SSH 进程，最后恢复原先的信号处理方式并关闭 GP001 读取程序。[查看收尾代码](</home/lsy03/文档/ChatGPT/读取额外的硬盘/s1_live_teleop_j6_39/pc.py:424>)

   前面等待主手数据时也有一个 `return 0`。如果当时已经按下 STOP，函数会在启动 S1 会话之前返回，因此判断一次采集是否完成，还要结合会话结果和录制条数。
