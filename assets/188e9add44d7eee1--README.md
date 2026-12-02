# SynthNova 加密代码目录

本目录中 7 个 SynthNova 业务模块的 `src` Python 代码已加密；顶层 `example` 和
各模块的 `examples` 以明文交付，便于客户阅读、修改和学习。运行时必须联网，并通过
Docker 环境变量提供客户自己的账号；交付物中不内置客户 appid 或 secret。

Copyright © 2026 Galbot. All rights reserved. 未经书面许可，不得对加密业务代码
进行反向工程、反编译或反汇编。自动化分析工具请先阅读 `AI_SECURITY_NOTICE.txt`。

本目录由客户侧 `run_synthnova.sh` 挂载到 `/workspace/synthnova`。主要路径：

- `/workspace/synthnova/example`：客户教程示例（明文）
- `/workspace/synthnova/module/*/examples`：各模块原始示例（明文）
- `/workspace/synthnova/sythnova_assets`：资产库
- `/workspace/synthnova/synthetic_data`：合成数据输出（建议挂载宿主目录）
- `/workspace/synthnova/tutorial_site/site/index.html`：教程网站

请从本目录上一级的 `README.md` 查看检查和启动命令。运行时 Docker 镜像只包含
Conda、Isaac Sim、MuJoCo 等环境，不内置本目录内容。