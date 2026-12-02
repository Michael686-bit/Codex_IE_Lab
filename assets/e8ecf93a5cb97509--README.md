# 本地 Qwen3-TTS 语音生成

这是 Qwen3-TTS-12Hz-1.7B-CustomVoice 的本地语音入口。下载和环境准备完成后，生成音频时容器禁用网络。脚本只将本机 GPU 1 暴露给容器；生成完成后进程退出并释放显存，不常驻 GPU。

模型和隔离环境位于 `/mnt/data/robot_archives/qwen3_tts/`，容器复用本机 `pytorch/pytorch:2.8.0-cuda12.8-cudnn9-devel` 镜像。需要本机 Docker、NVIDIA Container Toolkit 和 GPU 1；GPU 1 空闲显存须至少 8 GiB。

在本目录运行：

```bash
bash ./generate.sh --text '你好，很高兴认识你，祝你今天一切顺利。' --output hello.wav
```

生成文件保存在 `output/hello.wav`。为了防止覆盖已有文件，请为每次生成使用不同的文件名。

可以用 `--speaker Serena` 选择温和女声，或者用 `--speaker Vivian` 选择明亮女声。语气可用 `--instruct '用轻松愉快的语气说'` 调整。例如：

```bash
bash ./generate.sh --text '欢迎回来，今天也要加油。' --speaker Vivian --instruct '语气自然、活泼。' --output welcome.wav
```

这是开源 Qwen 模型，不是 MiniMax 的音色；每次生成会重新加载模型。支持的完整音色以 [Qwen 官方模型说明](https://huggingface.co/Qwen/Qwen3-TTS-12Hz-1.7B-CustomVoice) 为准。

当前镜像没有 SoX 可执行文件和 FlashAttention，启动时可能显示提示。已验证中文文本合成使用 PyTorch SDPA 可以正常输出 WAV；不需要为了上述功能修改现有系统环境。