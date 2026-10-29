# 2K / 20K 同观测双卡示教显示

在一个 RViz 窗口中，观察同一份三路 RGB、左臂关节和夹爪状态对应的两组原始预测。机器人侧只有一个 `observe` SDK 客户端；人工示教由操作者完成。

## 启动与退出

```bash
bash '/home/lsy03/文档/ChatGPT/VLA G1 项目/g1_milk_joint_deploy/run_dual_teach_view.sh'
```

默认持续观察。关闭本次 RViz 窗口、在启动终端按 Ctrl+C，或从另一终端执行：

```bash
bash '/home/lsy03/文档/ChatGPT/VLA G1 项目/g1_milk_joint_deploy/run_dual_teach_view.sh' stop
```

限定时长和不打开窗口的测试方式：

```bash
bash '/home/lsy03/文档/ChatGPT/VLA G1 项目/g1_milk_joint_deploy/run_dual_teach_view.sh' --seconds 60
bash '/home/lsy03/文档/ChatGPT/VLA G1 项目/g1_milk_joint_deploy/run_dual_teach_view.sh' --seconds 15 --no-rviz
```

入口没有 `execute` 模式。它不启动手动示教模式、不切换控制器、不发送手臂、夹爪或停止命令；退出时仅清理观察客户端和本次显示进程。运行期间保留现有模型会话与机器人互斥锁，不能与其他持锁控制/示教入口同时运行。

## 图例与比较口径

| 颜色 | 末端路径 | 夹爪开度图 |
|---|---|---|
| 蓝色 | 20K 原始完整 50 步预测 | 20K 原始 50 步左夹爪开度 |
| 橙色 | 2K 原始完整 50 步预测 | 2K 原始 50 步左夹爪开度 |
| 绿色 | 人工示教的实测路径 | 当前实测开度虚线 |
| 灰色 | 过期或会话已结束的预测 | 过期或会话已结束的预测 |

夹爪横轴为预测下标 0–49，纵轴为毫米；两个模型共用纵轴。原始超出 0–100 mm 的预测保留并标记 `RAW OUTSIDE`，不裁剪或平滑。路径使用部署 URDF 的正向运动学，表示 base_link 下末端安装点，未做夹爪 TCP 标定。

夹爪图默认固定在 RViz 三维视窗右上角，旋转、平移和缩放相机时保持正对屏幕，尺寸不随三维距离改变。鼠标可穿过面板继续操作三维视角。蓝色实线为 20K，橙色虚线为 2K，绿色虚线为实测开度。

可在 RViz 左侧 `Gripper predictions (screen fixed)` 中调整 `Corner`（四角）、`Width`、`Height` 和 `Margin`。拖动窗口边界时面板会继续贴住选定角落；很小的视窗会自动缩小面板。原来的三维面板仍可通过启动参数 `--gripper-panel world` 选择。

屏幕面板通过项目内的 RViz 显示组件读取原有 `/g1_view/status`，不增加模型调用或 SDK 客户端。首次运行或组件源代码改变时会自动在 `g1_rviz_sim/cache/gripper_hud/` 编译，不向系统目录安装。显示端失去状态消息后也会按输入年龄将曲线变灰。

一次 SDK 采样产生不可变观测快照，向两个模型并发发送独立副本。每对日志保存共同的 observation_id、输入 SHA256、源图像时间戳、采样时全身姿态，以及各模型的 request_id / profile_id / instance_id。仅在两路都成功后发布完整的一对；任一路失败时清除预测并显示错误，不把旧结果补成新的一对。最多一对请求在途，不积压旧输入。连续三对推理失败时退出并清理观察客户端。

两组 FK 使用同一份采样时全身姿态；实测机器人继续随最新反馈刷新。共用观测不意味着三路相机物理曝光同步。输入映射、归一化、50 步长度和随机种子 165 均在启动时检查一致；每个检查点仍保留其独立模型身份验证。

反馈超过 300 ms、输入年龄超过 1000 ms 或会话结束时预测变灰。输入年龄包括相机数据在采样前已有的延迟、推理/等待时间以及显示时继续经过的时间，因此两次新预测之间也可能短暂变灰；不会通过刷新图形重新计时。

## 资源分配

| 用途 | GPU / 端口 / 容器 |
|---|---|
| 20K 推理 | GPU0，127.0.0.1:8093，`g1-milk-joint-validation` |
| 2K 推理 | GPU1，127.0.0.1:8094，`g1-milk-joint-teach-2k` |
| 本次 RViz | 默认 GPU0，10 FPS，独立 ROS domain 83 |

RViz 使用 GPU0 是本机实测后的默认值：GPU1 上已有其他回放窗口，新增渲染会拖慢 2K 推理。可用 `--render-gpu 1` 修改本次窗口，`--frame-rate 5` 至 `30` 调节显示帧率；模型位置不随之改变。旧的单模型入口仍保持原先的 GPU1 渲染设置。

新窗口使用 `g1_rviz_sim/cache/dual_display_meshes/` 的独立显示网格缓存，并检查原始网格 SHA；关节定义、FK 和源模型不变。图形使用稳定 namespace/id 更新，仅启动时清空一次，消失的图元单独删除。

停止观察后，两份模型保持预热驻留。需要释放新增 2K 模型显存时，先结束观察，再执行：

```bash
cd '/home/lsy03/文档/ChatGPT/VLA G1 项目'
python3 -B -m g1_milk_joint_deploy.manage stop --step 2000 --dual-peer
```

## 日志与回放

每轮日志在 `lerobot_runs/dual_teach_日期_时间_PID/events.jsonl`，结果在同目录 `dual_teaching_report.json`。当前会话索引为 `reports/g1_dual_teach_live/session.json`。

已保存双模型日志可完全离线回放：

```bash
bash '/home/lsy03/文档/ChatGPT/VLA G1 项目/g1_rviz_sim/run_action_view.sh' replay \
  --dual-models --events '/本轮绝对路径/events.jsonl'
```

## 验证记录

验收证据位于 `reports/g1_dual_teach_20261028/`：

- `unit_tests.json` / `unit_tests.log`：并发同输入、请求身份、错误配对拒绝、过期、夹爪越界、只读接口和原有显示回归测试。
- `http.json`：12 对双 GPU 真实推理；各模型并行输出与单独调用逐元素相同，输入哈希一致。
- `ros_synthetic.json`：ROS 消息中两组末端路径与两条夹爪曲线均为 50 点。
- `live_ros_final.json`、`acceptance.json`：最终真实传感器观察、同屏图形话题和清理记录。

最终测试桌面处于锁屏状态，截图未取得有效窗口画面，因此未将截图列为视觉验收证据。ROS 消息检查确认同一显示节点同时发布两组 50 点轨迹、两条 50 点夹爪曲线以及配对身份和新鲜度状态。

测试只读取真实传感器并显示预测，不代表抓取成功或运动控制验收。

屏幕固定面板的新增验收位于 `reports/g1_gripper_hud_20261028/`：实际 RViz 相机 7 组方位/俯仰/距离变化中，面板屏幕矩形保持不变；窗口缩放、显示关闭再启用、话题订阅及两条 50 点曲线通过检查。47 项 RViz Python 回归测试和独立 Qt 绘制测试通过。`rviz_camera_verified.png` 是测试中使用已记录数据渲染的面板图片；该轮测试不连接机器人。