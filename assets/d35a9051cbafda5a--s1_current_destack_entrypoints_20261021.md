# S1 当前拆垛入口只读核查 — 2026-10-21

检查时间：北京时间约16:11–16:14；主机 `galbot-echo` (`10.34.216.17`)。
用户要求查找当前机器人最新拆垛脚本及使用方法，授权本次文件只读SSH检查。
未运行启动器、SDK、健康检查、规划或运动程序；未修改远端文件、服务或容器。
使用短时SSH，禁用ControlMaster/ControlPersist，无本任务持久连接。

## 当前入口与历史目录

本次确认最新持续更新的工程为：
`/home/galbot/ie_lab/projects/s1_sdk110_navigation_experiment_20260928`。
目录日期不是最终修改日期；`deploy/run.sh` 修改于2026-10-21 14:37:45 +08:00。
统一启动器为 `deploy/run.sh`；全头部执行模块为
`src/s1_destack/continuous_full_head.py`。

已核对的SAM三侧入口：
`bash deploy/run.sh dev-full-head-three-side-run RUN_ID [--max-cycles N]`。
它选择 `config/missions/continuous_full_head_three_side.yaml`，引用
`s1_full_head.yaml`、`sjtu_20261018.yaml`、`orin_local.yaml`、4317及00/10/01策略，
通过冻结开发快照、统一控制锁调用 `s1_destack.continuous_full_head --execute`。
命令不需另外加 `--execute`，源码使用 `OperatorGate("none")`，不能期待逐步交互确认。
未指定箱数上限时是连续任务；`--max-cycles 1`在一个完整循环后停止。

今天新增的 `dev-full-head-three-side-yolol-run RUN_ID [--max-cycles N|--stop-after-fdp]`
切换为 `continuous_full_head_three_side_yolol.yaml` / `orin_yolo26l.yaml`。
本次只确认源码入口存在；未确认YOLO26L服务就绪或该分支完成真机闭环。
`dev-full-head-run`保留原正反路线；`dev-full-head-side90-run`为侧向入口。
`dev-head-station-observe`虽不抓取，仍会准备姿态和导航，不能归类为完全只读。

`/home/galbot/ie_lab/projects/s1_continuous_destack`和
`s1_continuous_destack_run_20260923`仍在；更早的
`dual_arm_v5/workspace/s1_sjtu_0806/scripts/run_s1_mode00_one_click.py`也仍在。
它们的存在不能证明其为现役最新入口。

## 今日实际产物证据

数据根为 `/home/galbot/ie_lab/data/s1_continuous_destack/runs/`，与工程目录名不同。

- `sam_single_box_20261021_01/mission_result.json`：cycle_count=1、
  state=STOPPED_LIMIT、carried_state=none，route_trace包含mode10抓取、后退、
  运输、释放、复位和return_front。`full_head_runtime.json`记录
  requested_max_cycles=1、requested_stop_after_fdp=false；resolved_config来源为三侧SAM配置。
  结果文件success=false；不能擅自改写为success=true。模块源码将达到指定箱数的
  STOPPED_LIMIT视为预期正常退出条件；上述结论为软件产物报告，非本次视觉验收。
- `full_head_14_20261021_04`：cycle_count=3、BLOCKED、carried_state=none。
  下一次survey_front因HTTP422 RAW_SURFACE_GEOMETRY_INSUFFICIENT停止，不能标为完整任务成功。
- 单箱run binding：snapshot_sha256=
  `8ff1e22aacbc02cf24cf5b8ada8760482f7a275df77e0727fb591f4f0e4f034a`；
  application_revision=`c203f9a09a47`。
- 工程Git HEAD=`c203f9a09a473502cac0b7ce360491ceb0074ab6`（2026-09-28），
  启动器对HEAD有大量工作树修改；HEAD不能单独代表10月21日现场源码。
- 本次启动器SHA256：`fbafe60d0550cabd932d4fb752265bcc9cd1be82ed2eef4b263d47376fce9609`。
- 查询窗口docker ps列出Orin workbin、sam3、fdp、yolo及s1-yolo26s-seg，
  未列出名称含yolol的模型/Workbin容器；这只是该时间窗口的容器快照，不是服务健康验收。

## 使用与运动边界

进入上述最新工程；`bash deploy/run.sh health`为被动镜像健康检查；
`bash deploy/run.sh status RUN_ID`读取既有任务状态。
`dry-run`当前源码校验的是镜像内continuous.yaml，不能说它完整验收了最新全头部三侧开发快照。
不直接运行模块或裸docker命令绕过启动器。

三侧入口会使双臂、双爪、升降、头部和底盘参与观察、抓取、运输、卸货及返回。
当前配置：升降范围0.11–0.57m；夹爪配置速度0.100m/s；升降请求速度0.500m/s；
机械臂平均关节速度门限0.60rad/s；导航max_vel和carried_max_vel均为[1,1,1]，
其每维接口单位需按实际SDK合同解释。观察导航碰撞检查true，带载导航碰撞检查false。
85cm是FDP站距，不是环境净空保证。运行前需现场确认空载、定位、货垛/卸货区净空、
人员撤出和物理急停可用；不能依赖软件中断替代物理急停。
本次仅给出用法，未申请或执行真实运动。后续代执行仍须新鲜的逐步运动确认。

## 机器人端文档

以下文件本次均确认存在：
- 工程根 `README.md`：开头为10月20日三侧与卸货变更记录；下方旧记录保留历史日期边界。
- `docs/中文工程手册.md`（10月16日更新）。
- `docs/常用操作指令表.md`（10月12日更新，不能据此假定包含10月21日新分支）。
- `docs/commissioning/three-side-grasp-20261020.md`。

检查命令包括hostname/date、限定目录find/ls、git log/status/diff --numstat、
只读sed/grep/cat、sha256sum及docker ps。未读取.env、.secrets.env或凭据内容。