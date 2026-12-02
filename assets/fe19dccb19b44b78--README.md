# G1 面包双教师 13K / 15K：常驻推理与平滑控制

这套入口使用本机机械盘上的 13K 或 15K 模型；默认选择 13K，也可在每条命令中用 --step 15000 指定 15K。13K 是该训练区间验证分数最低的导出，15K 是最终训练步数。两个版本属于同一训练任务，但不能同时装入这张 24 GB GPU1。推理时保留导出的 BF16 权重与 FP32 路由器精度。

## 1. 启动模型

在本机终端执行：

~~~bash
cd '/home/lsy03/文档/ChatGPT/VLA G1 项目/g1_bread_dualteacher1315'
bash resident.sh verify --step 13000
bash resident.sh start --step 13000
bash resident.sh status --step 13000
~~~

verify 只校验权重文件；start 会完整校验、在 GPU1 载入并用合成输入预热模型，不连接机器人。至少需要 21,000 MiB 可用显存和本机既有的 LingBot Docker 镜像与 Qwen 处理器。服务仅监听 127.0.0.1:8113；15K 使用端口 8114。服务常驻到执行 stop 或本机重启；不会自动开机启动。

切换到 15K：

~~~bash
bash resident.sh stop --step 13000
bash resident.sh verify --step 15000
bash resident.sh start --step 15000
bash resident.sh status --step 15000
~~~

后续平滑控制命令的 --step 必须与已经启动的版本一致。

## 2. 离线检查和现场只读预演

~~~bash
bash run_smooth.sh --step 13000 --dry-run
bash run_smooth.sh check --step 13000
bash run_smooth.sh preview --step 13000 --chunks 1
~~~

--dry-run 只打印配置。check 使用项目中保存的四路画面和状态离线推理、规划，不连接机器人；可用 check --step 13000 --frames /绝对路径 指向包含 observation.json 和四张相机同名 JPEG 的目录。preview 会连接 192.168.1.88 读取 G1 实时状态和相机、验证动作与轨迹，但不下发手臂或夹爪动作。实际执行前应检查预演是否通过，确认机器人静止、左臂处于 left_arm_pvt_ctrl，现场的相机、面包、蓝色容器和训练任务一致。

## 3. 由操作人员执行

~~~bash
bash run_smooth.sh execute --step 13000 --chunks 1
~~~

execute 必须从本机交互终端手动启动，会控制 G1 左臂和左夹爪。默认一段 5 秒、50 个模型动作；--chunks 可设 1–200，总会话预算 3600 秒。每段之间需重新观测、推理并确认停稳。参考轨迹采用固定 5 秒五次 B 样条，关节速度、加速度和 jerk 上限分别为 0.5 rad/s、0.5 rad/s² 和 2 rad/s³；夹爪以 100 ms 节拍下发、限速 60 mm/s。

规划器不提供在线碰撞检测，轨迹的参考速度限制也不等于硬件实际跟踪保证。使用前清空运动范围、保持人员远离并准备物理急停；轨迹不可行、反馈异常或时序超限时应排查原因，不应直接放宽限值。

在执行终端按 Ctrl+C 或输入 STOP 回车；也可以在另一终端请求停止：

~~~bash
bash run_smooth.sh stop --step 13000
~~~

停止请求发出后，以控制报告的 stationary_verified 和现场状态判断是否停稳。需要释放 GPU 时，在控制会话结束后运行：

~~~bash
bash resident.sh stop --step 13000
~~~

每轮日志目录会在终端显示；模型服务日志在 reports/g1_bread_dualteacher13000_resident/ 或 reports/g1_bread_dualteacher15000_resident/。用户手动实机预演前，本次仅完成静态与离线测试，不声称 13K/15K 已在当前环境运行推理或实机运动。

## 200 段会话

完成单段离线检查和只读预演后，由操作人员在现场启动：

~~~bash
bash run_smooth.sh execute --step 13000 --chunks 200
~~~

每段 5 秒，200 段的轨迹合计 1000 秒（16 分 40 秒）；停稳、拍照、推理和规划会增加实际耗时。会话的总上限为 3600 秒；反馈异常、规划失败、人工停止或时间用尽会提前结束。

修改控制代码后，旧常驻模型的源码指纹不再匹配。请在控制会话结束后手动停止并重新启动对应模型，再运行检查或控制命令。