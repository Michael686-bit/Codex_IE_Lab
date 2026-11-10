# 复现与调优说明

## 1. 基础信息

团队名称与天池team_id：CATL_IE_LAB。使用模型：LingBot-VLA 2.0 6B，官方预训练revision为11c703bf6a5c1f45b3b69168482da11fdbba53d7。

LingBot源码Commit：be969b8fd117fb70550c5d4bf4bc328211b5b1b6；RoboTwin源码Commit：13c3c47ff4312dd62484bcd51be034af55c062d1；curobo版本见source-lock.json。项目根目录原本没有可解析的Git HEAD，交付以PACKAGE_MANIFEST.json逐文件SHA256标识。

提交checkpoint：clean50-parent30k-20261020/checkpoints/step_030000，原文件无损编码为03_模型权重/checkpoint/trainable.safetensors.bshuf.gz，setup恢复为原文件并核对SHA256。主权重SHA256为deb0776094b5db963cd99d89cfdad48d41561572a2b2bef05a6335c52e349174。本次已重新读文件校验。

随包提供checkpoint的无损编码、parent_lora及qwen_processor。公开基座base_model与仿真资产按固定revision和SHA256在setup时获取；Docker镜像改为原固定镜像复用或随包Dockerfile重建。依赖获取清单、锁文件与使用方法已附带。

## 2. 训练复现

训练来源：官方基座→Action LoRA 5K→续训10K→续训30K→固定父LoRA并解冻原权重继续本轮全参数30K。父模型和历史阶段metadata放入lineage目录。本次打包没有重新训练或改变权重。

训练数据为RoboTwin2.0 Aloha-AgileX 50任务clean，每任务50条，45条训练、5条验证，总计2250训练、250验证。固定revision为3dc3b798668feb99ac61cc9086d84cbcc3d79186。所用原始训练脚本均由clean清单读取，未使用项目另一个含randomized训练的targeted分支。

本轮训练入口是02_代码材料/train.sh；完整从基座复现传--from-base，若只复现全参数阶段则使用默认随包父LoRA。数据准备入口prepare_data.sh固定下载revision及归档SHA256。完整训练数据约131GB未随包复制，训练前通过脚本准备或传--data-root。

配置文件：runtime/configs/pro5000-fullbf16-adam8-30k.json；robot config为runtime/configs/robot_configs/robotwin.yaml。全参数阶段micro batch1、累积16、global batch16，30000次optimizer update；warmup500，weight decay0.01，梯度裁剪1，最低学习率比例0.1。各模块学习率见配置，未用统一学习率替代。

原始权重全部解冻为BF16，MoE router保留FP32，父LoRA固定。优化器bitsandbytes.AdamW8bit，无FP32 master weights；MSE flow matching，关闭辅助损失、深度对齐和未来图像损失。输入三路256×256 RGB，chunk50；按任务、episode、帧依次均匀有放回采样。

完整训练需要约48GB级别GPU。打包验收不包含重新执行全部训练链，不能据此声称新硬件上的完整训练结果已验证。

## 3. 评测复现

本次提交采用全参数BF16 30K已有500次真实结果，50任务×clean/randomized×5次。clean33/250（13.2%），randomized37/250（14.8%），合计70/500（14.0%）。官方公开要求每项100次，本次未达到该次数要求，是否接收以主办方审核为准。

02_代码材料/eval.sh 为一键评测入口，使用--setting both，或clean/randomized分开运行。程序读取所提交500回合对应的固定种子与指令。smoke和probe单独输出验收记录，不改写01中的已提交成绩。

seed_group4、reset seed42，两种setting均使用unseen指令；BF16原权重、FP32 router、固定父LoRA；action chunk和execution horizon均50，32 spp，无denoiser。完整参数、500条场景列表和结果证据均已随包保存。

原评测设备为RTX4090；模型PyTorch2.8.0/Transformers4.57.3，仿真PyTorch2.4.1/SAPIEN3.0.0b1。原镜像ID与完整版本清单保留在environment；镜像二进制未放入10G包。重建时记录新镜像ID，并须重新做probe/smoke，不声称与原镜像逐位相同。

500回合于2026-10-23 23:41完成，23:47完成原日志和视频哈希核验。本次重新逐项核对JSON的50任务×2setting、每项5次、成功总数70。500回合原始视频、journal与动作日志随包提供。

## 4. 代码改动说明

LingBot镜像对辅助损失开关添加条件，补丁见LingBot镜像改动.patch。训练/策略采用自定义父LoRA注入、模块学习率、混合精度、归一化与动作加载逻辑，相关源码已附带。

RoboTwin源文件envs/_base_task.py的差异见RoboTwin源码改动.patch：渲染denoiser改为可通过环境变量设置；get_cluttered_table每次调用复制xlim/ylim/zlim，避免共享默认列表在多次重置间累积偏移。

仿真镜像还包含原始Dockerfile声明的依赖修改：SAPIEN urdf_loader读取URDF/SRDF时显式UTF-8；mplib planner的一个增量终止条件去掉“or collide”。该修改属于现有仿真环境组成部分，本次如实披露，不能宣称评测依赖完全未改动或已获主办方认可。原Dockerfile与依赖修改随包披露；原镜像ID和可重建配方均保留。

评测客户端与runner增加固定种子/指令记录、逐回合journal、日志/视频校验、断点恢复和故障预算。代码中任务原生成功判据保留。原部署恢复过程见原始评测部署说明。

本次移植仅增加可指定GPU的宿主入口、相对文件布局、独立容器标签/网络，以及解除仅供复现使用的原日历截止限制。新输出写入独立目录。没有修改提交权重或500次记录，也不将验收回合并入比赛成绩。

## 5. 调优说明

在Action LoRA父模型上解冻原始参数，采用模块分组学习率、任务均匀采样、梯度检查点和8-bit优化器。固定留出动作窗口FM loss由父模型0.042018降至本轮30K的0.028717；这是离线损失，不代表闭环成功率提升。提交闭环结果仅以上述70/500为准。

不包含真机Demo或小红书活动材料。源码及依赖许可证保留在随包上游目录/镜像中。实际交付验收结果见05_交付验收。

规划器配置补充：原环境生成的6份机器人规划器YAML随resources/embodiment-generated提供，setup在资产解压后应用；其中路径指向容器固定/competition目录。


## 6. 10G精简交付

本版采用8MiB分块的可逆偶/奇字节重排加gzip压缩完整checkpoint，编码后8,970,433,573字节。压缩文件完整解码后的SHA256与原权重一致，没有修改模型参数或量化。

删除的打包内容均为可重新获取的公共依赖：官方基座、仿真资源和环境镜像。官方基座revision、资源revision、大小及哈希由fetch_dependencies.py强制校验；模型处理器、父LoRA及训练后checkpoint仍随包提供。

将用于启动自检的整任务数据替换为原参考观测的处理后batch和原始观测快照，并分别校验哈希。该替换不影响仿真每步接收和处理的实时观测。已用精简入口和恢复权重执行实际验收，结果见05_交付验收中的10G版本记录。

环境Dockerfile依据实际镜像构建步骤、固定官方基础digest和pip freeze生成。本次未从网络全新构建这些镜像，不能将已装原镜像上的运行测试等同于从零环境重建测试。