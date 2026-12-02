# lsy03@lsy03-System-Product-Name:\~$ nvidia-smi\ Wed Dec 2 20:13:36 2026 \ +-----------------------------------------------------------------------------------------+\ \| NVIDIA-SMI 595.99.02 Driver Version: 595.99.02 CUDA Version: 13.2 |\ +-----------------------------------------+------------------------+----------------------+\ \| GPU Name Persistence-M | Bus-Id Disp.A | Volatile Uncorr. ECC |\ \| Fan Temp Perf Pwr:Usage/Cap | Memory-Usage | GPU-Util Compute M. |\ \| | | MIG M. |\ |=========================================+========================+======================|\ \| 0 NVIDIA GeForce RTX 4090 Off | 00000000:01:00.0 On | Off |\ \| 30% 37C P5 44W / 450W | 15305MiB / 24564MiB | 26% Default |\ \| | | N/A |\ +-----------------------------------------+------------------------+----------------------+\ \| 1 NVIDIA GeForce RTX 4090 Off | 00000000:05:00.0 Off | Off |\ \| 30% 33C P8 15W / 450W | 12892MiB / 24564MiB | 0% Default |\ \| | | N/A |\ +-----------------------------------------+------------------------+----------------------+\ \ +-----------------------------------------------------------------------------------------+\ \| Processes: |\ \| GPU GI CI PID Type Process name GPU Memory |\ \| ID ID Usage |\ |=========================================================================================|\ \| 0 N/A N/A 3700 G /usr/lib/xorg/Xorg 743MiB |\ \| 0 N/A N/A 3847 G /usr/bin/gnome-shell 78MiB |\ \| 0 N/A N/A 5046 G ...rack-uuid=3190708988185955192 237MiB |\ \| 0 N/A N/A 6265 G ...rack-uuid=3190708988185955192 59MiB |\ \| 0 N/A N/A 2293929 C python 13854MiB |\ \| 0 N/A N/A 2498131 G /opt/WorkBuddy/workbuddy 72MiB |\ \| 0 N/A N/A 2922587 G ...ns-seed-version --log-level=2 7MiB |\ \| 0 N/A N/A 3009203 G gnome-control-center 6MiB |\ \| 0 N/A N/A 3009470 G ...rack-uuid=3190708988185955192 144MiB |\ \| 1 N/A N/A 3700 G /usr/lib/xorg/Xorg 4MiB |\ \| 1 N/A N/A 2866221 C python 12868MiB |\ +-----------------------------------------------------------------------------------------+\ lsy03@lsy03-System-Product-Name:\~$&#x20; 目前我们正在占用显卡的程序有什么

- 归档编号：`01a236b0-0013-7483-8ca1-aa39c2687809`
- 项目：无项目对话
- 创建时间：2026-12-02T20:17:13.750000+08:00
- 更新时间：2026-12-02T20:20:16.050000+08:00
- 状态：活动
- 导出范围：用户可见消息与助手可见回复；不含隐藏推理和工具原始输出

## 1. 用户

lsy03@lsy03-System-Product-Name:\~$ nvidia-smi\
Wed Dec  2 20:13:36 2026       \
+-----------------------------------------------------------------------------------------+\
\| NVIDIA-SMI 595.99.02              Driver Version: 595.99.02      CUDA Version: 13.2     |\
+-----------------------------------------+------------------------+----------------------+\
\| GPU  Name                 Persistence-M | Bus-Id          Disp.A | Volatile Uncorr. ECC |\
\| Fan  Temp   Perf          Pwr:Usage/Cap |           Memory-Usage | GPU-Util  Compute M. |\
\|                                         |                        |               MIG M. |\
|=========================================+========================+======================|\
\|   0  NVIDIA GeForce RTX 4090        Off |   00000000:01:00.0  On |                  Off |\
\| 30%   37C    P5             44W /  450W |   15305MiB /  24564MiB |     26%      Default |\
\|                                         |                        |                  N/A |\
+-----------------------------------------+------------------------+----------------------+\
\|   1  NVIDIA GeForce RTX 4090        Off |   00000000:05:00.0 Off |                  Off |\
\| 30%   33C    P8             15W /  450W |   12892MiB /  24564MiB |      0%      Default |\
\|                                         |                        |                  N/A |\
+-----------------------------------------+------------------------+----------------------+\
\
+-----------------------------------------------------------------------------------------+\
\| Processes:                                                                              |\
\|  GPU   GI   CI              PID   Type   Process name                        GPU Memory |\
\|        ID   ID                                                               Usage      |\
|=========================================================================================|\
\|    0   N/A  N/A            3700      G   /usr/lib/xorg/Xorg                      743MiB |\
\|    0   N/A  N/A            3847      G   /usr/bin/gnome-shell                     78MiB |\
\|    0   N/A  N/A            5046      G   ...rack-uuid=3190708988185955192        237MiB |\
\|    0   N/A  N/A            6265      G   ...rack-uuid=3190708988185955192         59MiB |\
\|    0   N/A  N/A         2293929      C   python                                13854MiB |\
\|    0   N/A  N/A         2498131      G   /opt/WorkBuddy/workbuddy                 72MiB |\
\|    0   N/A  N/A         2922587      G   ...ns-seed-version --log-level=2          7MiB |\
\|    0   N/A  N/A         3009203      G   gnome-control-center                      6MiB |\
\|    0   N/A  N/A         3009470      G   ...rack-uuid=3190708988185955192        144MiB |\
\|    1   N/A  N/A            3700      G   /usr/lib/xorg/Xorg                        4MiB |\
\|    1   N/A  N/A         2866221      C   python                                12868MiB |\
+-----------------------------------------------------------------------------------------+\
lsy03@lsy03-System-Product-Name:\~$&#x20;

目前我们正在占用显卡的程序有什么

## 2. 助手（进展）

我会查看这台机器当前的 GPU 进程，并把 Python 和图形界面进程对应到具体程序；运行状态可能与截图时有所变化。

## 3. 助手（进展）

当前执行环境看不到宿主机的 NVIDIA 驱动和进程列表。我会尝试直接读取宿主机的进程信息，以确认两个 Python 程序的具体用途。

## 4. 助手

当前占用显存最多的是两个运行在 Docker 容器里的 G1 bread Python 服务。我在 **12 月 2 日 20:17** 查询到：

| 显卡 | 程序 | 容器 | 显存 | PID |
|---|---|---|---:|---:|
| GPU 0 | `g1_bread_full_aux_control.server` | `g1-bread-full-aux14500-resident` | 13,854 MiB，约 13.5 GiB | 2293929 |
| GPU 1 | `g1_bread_dualteacher1315.server` | `g1-bread-dualteacher13000-resident` | 12,868 MiB，约 12.6 GiB | 2866221 |

GPU 0 同时连接桌面，还有一些图形程序占用显存：Xorg 显示服务约 745 MiB、Chrome 约 243 MiB、GNOME 桌面约 78 MiB、WorkBuddy 约 72 MiB、Codex 桌面应用约 72 MiB、VS Code 约 59 MiB，以及少量微信和系统设置进程。GPU 1 上 Xorg 也占用约 4 MiB。

查询时，**GPU 0 总共使用 15,240 MiB，利用率为 23%；GPU 1 总共使用 12,892 MiB，利用率为 0%**。GPU 1 利用率为 0% 只说明查询瞬间没有检测到计算负载，它的 Python 服务仍在运行并占用显存。

## 5. 用户

| 显卡    | 程序                                 | 容器                                   | 显存                    | PID     |
| ----- | ---------------------------------- | ------------------------------------ | --------------------- | ------- |
| GPU 0 | `g1_bread_full_aux_control.server` | `g1-bread-full-aux14500-resident`    | 13,854 MiB，约 13.5 GiB | 2293929 |
| GPU 1 | `g1_bread_dualteacher1315.server`  | `g1-bread-dualteacher13000-resident` | 12,868 MiB，约 12.6 GiB | 2866221 |

给我清理脚本，我要清理显存

## 6. 助手

下面的脚本会停止这两个 Docker 容器，从而释放它们的 GPU 显存。**正在运行的推理任务或连接会被中断**；容器和模型文件会保留。

在终端执行：

```bash
#!/usr/bin/env bash
set -euo pipefail

containers=(
  g1-bread-full-aux14500-resident
  g1-bread-dualteacher13000-resident
)

for container in "${containers[@]}"; do
  if ! docker inspect "$container" >/dev/null 2>&1; then
    echo "未找到容器：$container，跳过"
    continue
  fi

  if [[ "$(docker inspect -f '{{.State.Running}}' "$container")" == "true" ]]; then
    echo "正在停止容器：$container"
    docker stop -t 30 "$container"
  else
    echo "容器已停止：$container"
  fi
done

echo
echo "当前显存占用："
nvidia-smi
```

停止后，预计会释放 GPU 0 上约 **13.5 GiB** 和 GPU 1 上约 **12.6 GiB** 的显存；桌面和其他应用仍会占用一部分。

如果以后需要恢复这两个服务，可以运行：

```bash
docker start g1-bread-full-aux14500-resident g1-bread-dualteacher13000-resident
```
