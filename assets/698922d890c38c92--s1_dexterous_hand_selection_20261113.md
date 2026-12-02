# S1 因时与灵心巧手选型初评 — 2026-11-13

## 范围与结论

用户要求比较因时与灵心巧手，判断哪款能用于本项目的银河通用 S1。
本次只读本地项目资料、历史 SDK stub 和厂商公开资料；未 SSH、未初始化机器人、
未安装驱动、未改设备配置、未发送运动。所有“可接入”都是有条件的工程可行性判断，
不是这台 S1 已验证兼容，也不是采购确认。用途、预算、单双手和触觉需求尚未明确。

临时按“第一只五指手、先接通基础抓取”评估：因时 RH56DFX 无腕版为第一候选，
灵心 L6 为同档备选。依据是 DFX 的质量和标称最大电流更低，而两者均为六主动自由度；
不据此宣称 DFX 驱动更成熟、寿命更长、价格更低或在 S1 上即插即用。
灵心公开 Python/ROS 2 驱动是其明确的软件优势。若项目要求更多独立手指动作，
再比较 L20 Lite/L20 与因时高自由度产品；若要触觉，须单独限定传感器版本。
持续拆垛/搬箱不建议仅为增加手指数替换已建立抓取几何与流程的 GE103。

## S1 的本地证据与版本边界

- 2026-10-22 本地源码快照
  `experiments/20261022_head_rgbd_capture/source_snapshot/src/s1_destack/sdk_compat.py`
  明确使用 GE103v1 工具身份与左右安装/TCP 变换；它是历史源码证据，非今日实机状态。
- `docs/s1_sdk_python_api_1_9_1_notes.md` 记录原夹爪 API 用米制宽度。
  换五指手后需要独立手指状态/命令适配，不能只替换夹爪名称。
- 本地学习工作区的参考 stub 区分 G1 dexhand 控制器/组与 S1 gripper 控制器/组。
  该参考副本自身 SOURCE.md 对版本有历史不一致，不能当作当前实机 SDK。
- 未找到已验证的 S1 安装尺寸、腕端针脚、电源预算、两家手的集成验收。
  这些均为 **待验证**，未据 URDF 外形推断螺孔尺寸。

## 当前官方软件资料

[S1 SDK 1.10 Python 参考](https://developer.galbot.com/docs/SDK/1.10.0/s1/en/api_python_reference/)
在本次访问时有 `send_endtool_raw_frame`、`register_endtool_raw_callback`：
64 字节 S1 WBCS/TIB 原始帧，设备适配器自行编码/解码 CAN/RS485 负载。
文档提到 S1 GBS 1.18.1 的 `endtool_raw_enabled` 启动前配置条件；这不证明
本机已有匹配版本、已启用或已布线。发送 SUCCESS 仅表示本地 DDS 发布成功。
同一末端没有服务端独占写锁，不能让原控制器和透传驱动同时写入。
页面未列 G1 相同的 dexhand 高层方法，不能因此推断 S1 绝对不支持第三方手。

[G1 SDK 1.10 Python 参考](https://developer.galbot.com/docs/SDK/1.10.0/g1/en/api_python_reference/)
列出 `INSPIRE_RH56DFX`、`INSPIRE_RH56F2` 和 `LINKER_L20`；L20 为 16 关节通道。
这说明银河的公开软件资料涉及两家，不证明 S1 有相同配置或可直接迁移。
[旧 S1 1.8 页面](https://developer.galbot.com/docs/SDK/1.8.0/s1/en/api_python_reference/)
也出现 dexhand 方法，因此须按实际 SDK/GBS/工具配置核对，不能只看搜索摘要或共用类。

## 具体型号比较（厂商规格，不是本项目实测）

| 型号 | 主动自由度/关节口径 | 手本体质量 | 电源/标称最大电流 | 公开通信规格 | 初步定位 |
| --- | --- | --- | --- | --- | --- |
| 因时 RH56DFX-2L/2R 无腕 | 6 自由度、12 关节 | 540g | 中文页 24V±10%、2A | 中文产品页 RS485；其他接口配置须按报价核对 | 基础抓取第一候选 |
| 灵心 Linker Hand L6 | 6 主动+5 被动 | 607g | 24V±10%、5.6A | CAN/RS485 | 同档基础抓取，公开 SDK 优势 |
| 灵心 Linker Hand L20 Lite | 10 主动+10 被动 | 800g | 24V±10%、3A | CAN/RS485 | 较多独立控制维度；商品名与驱动枚举映射待确认 |
| 灵心 Linker Hand L20 | 16 主动+5 被动 | 约1200g | 24–48V、1.8A（官网口径） | CAN/RS485 | 更高自由度研究；不能与 Lite 混为一个型号 |
| 因时 RH56E2 | 6 自由度、12 关节 | 790±10g | 24V±10%、4A | Modbus TCP+CAN，RS485 可选 | 触觉/力反馈需求，5–17 个触觉模块按配置确认 |
| 因时 RH5DG2 | 13 自由度、18 关节 | 990±10g | 14–48V、7.5A@24V | E4: EtherCAT+CAN FD；E2: EtherCAT+RS485 | 高自由度/触觉，需单独评估电源和协议 |

参数出处：
[DFX](https://www.inspire-robots.com/dexterous%20hands/rh56dfx-series/)、
[L6](https://www.linkerhand.com/details/LinkerHandL6/)、
[L20 Lite](https://www.linkerhand.com/details/LinkerHandL20Lite/)、
[L20](https://linkerhand.cn/details/LinkerHandL20/)、
[E2](https://www.inspire-robots.com/dexterous%20hands/rh56dftp-series/)、
[DG2](https://www.inspire-robots.com/dexterous%20hands/RH5DG2/)。

注意：E2 官网页面沿用 rh56dftp-series URL，但当前标题和型号是 RH56E2；
不能把当前 E2 的配置直接套到旧 RH56DFTP。DFX 中英文页供电范围存在差异，
本表固定引用中文页，供货规格须书面确认。主动自由度不等于总关节数或商品编号。
L6 宣传最大负载 28kg、L20 Lite 25kg 未给本任务同口径测试条件，不能视为
可在 S1 上抓取同质量箱子的保证；指尖力、被动承载、整手抓握和机器人额定载荷不同。

[灵心官方 Python SDK](https://github.com/linker-bot/linkerhand-python-sdk/blob/main/README_CN.md)
明确列 L6 的 CAN/RS485 路径、六通道顺序与状态示例；
[ROS 2 SDK](https://github.com/linker-bot/linkerhand-ros2-sdk/blob/main/README_CN.md)
有 Ubuntu 22.04/Humble 使用说明、触觉话题和仿真链接。
不同 README 表格与正文环境标签存在差异，需冻结匹配版本；不能据此宣布 S1 Orin
依赖/转接器驱动已兼容。SDK 支持某个传感器不表示每个手配置都标配该传感器。
[因时开发资料入口](https://www.inspire-robots.com/e/action/ListInfo/?classid=92)
列有 SDK、手册和左右手 3D 模型；本次未取得完整匹配 ARM64 SDK 包。

## 可评估的接入结构

1. 原有 Galbot SDK 控制手臂；独立手驱动通过 USB-CAN/USB-RS485 或匹配的以太网
   接口控制手指。此方案降低与内部末端服务的耦合，但增加走线与电源设计。
2. 版本和配置匹配时，使用 S1 末端原始帧通道，经官方 TIB 布局封装手厂商协议。
   需要银河与手厂商同时确认针脚、供电、帧布局及设备配置；未在本机验证。

安装后还需修改工具 TCP、质量/质心/惯量、手和转接板碰撞几何、双臂净空、
腕部相机遮挡及视野；原 GE103 预抓取点、宽度逻辑、抓取判据和碰撞模型不能直接复用。
外接供电手的急停/停止行为也必须纳入整机设计，不能默认 S1 急停同时切断外接手。
本次不提出可直接运行的运动指令。后续按离线模型/只读检查先行，真实手指或手臂
试验仍须按 AGENTS.md 单独说明设备、运动范围、速度、碰撞区域与停止条件并取得逐步确认。

## 采购前所需的明确交付

- 与本台 S1 型号/版本匹配的安装图、转接法兰、走线及完整 BOM。
- 供电电压、连续/峰值电流、针脚及独立电源或腕端供电方案。
- Ubuntu/ARM64 可用的冻结驱动版本、实际手型号/左右手/协议/触觉配置。
- 状态回读、错误处理、时间戳与与相机/手臂采集同步的合同。
- TCP、碰撞模型、负载参数更新方案及适配责任。
- 含手、转接件、线缆、通信模块、电源、税费、安装和售后的正式报价。

本次未获得可比较的国内正式报价，不对两家价格高低、交期、保修或总集成工时作承诺。
如果某家能提供本台 S1 的完整交付和验收，优先级应高于上述基于公开规格的临时排序。