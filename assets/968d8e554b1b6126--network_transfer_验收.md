# BF16 16.5K 与 20K 网络传输验收

两份原始小包已在本机，大小和 SHA-256 均与 Pro 5000 原包一致：

- 16.5K：`/home/lsy03/文档/ChatGPT/VLA G1 项目/g1_bf16_teach/usb_packages/network_20261103_102453_3887453/BF16_16500_lossless_usb.tar`
- 20K：`/home/lsy03/文档/ChatGPT/VLA G1 项目/g1_bf16_teach/usb_packages/network_20261103_102453_3887453/BF16_20000_lossless_usb.tar`

16.5K 通过 robot Wi-Fi 直接传输；20K 通过已验证的 200,110,080 字节无损差分传输后，在本机重新构造原始 tar。重建后 20K tar SHA-256 与原始文件完全一致。

两份完整权重也已分别还原到：

- `/home/lsy03/文档/ChatGPT/VLA G1 项目/g1_bf16_teach/checkpoints/step_016500`，权重 SHA-256 `3cfcad3181a0eddf69f8dbf54281b01efe9490c7179b4b12f549891c187b1f6f`。
- `/home/lsy03/文档/ChatGPT/VLA G1 项目/g1_bf16_teach/checkpoints/step_020000`，权重 SHA-256 `1b441a0ebf204b46068bdbae077b6bae3c3692379c7e2821ce17c1f80ac684f3`。

两个安装器均在还原过程中验证完整权重 SHA-256；各权重文件为 12,753,838,934 字节。原始 Pro 5000 文件未修改。

本机 GPU1 当时由另一套模型服务占用约 14 GB，BF16 GPU1 推理尚未实际测试；没有停止其他服务，也没有连接或控制机器人。16.5K 与 20K 的模型观察入口默认选用本机 GPU1；真机控制入口目前固定 16.5K。