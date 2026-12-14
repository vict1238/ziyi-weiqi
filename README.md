# 梓懿围棋

在 Windows 上和 KataGo 下棋，复盘自己的 SGF，也可以约朋友开个房间，一起摆棋。引擎和模型都在本机运行。

**[下载 v2.0.0 单文件版](https://github.com/vict1238/ziyi-weiqi/releases/download/v2.0.0/ziyi-weiqi-v2.0.0.exe)**（约 25 MiB） · [所有版本](https://github.com/vict1238/ziyi-weiqi/releases) · [更新记录](CHANGELOG.md) · [反馈问题](https://github.com/vict1238/ziyi-weiqi/issues/new/choose)

Windows 10 / 11 x64，需要 .NET Framework 4.8。单文件版内置 CPU 引擎，下载后直接运行。下棋、联机和整盘分析都能用。

## 试一盘

把[示例棋谱](examples/示例对局.sgf)下载到电脑上，按 `Ctrl+O` 打开。勾选「显示手数」，再点「推荐着点」。白 22 刚走在左下角，轮到黑棋。图中绿色的 A 是 KataGo 的首选。

![示例棋谱第 22 手后，黑棋在左下角的候选着点](docs/images/example-game.png)

黑 19 补在右边的 P6，还有更好的下法吗？点「整盘分析」，选「快速 · 256」开始分析。算完后跳到第 19 手，对照[这次的复盘结果](docs/images/example-review.png)。蓝圈是实战的 P6，KataGo 的首选在下边的 I17。

用 v2.0.0 复盘自己的棋谱时，建议另存一份。这个版本保存的是主线，逐手评注和其他变化会丢失。

- **自己下**　默认执黑，支持 9、13、19 路。贴目、规则和让子在「规则 / 设置」里改，下一局生效。
- **和朋友下**　在「联机」里选局域网或 Tailscale。切磋房会关闭 AI，想边摆边讨论可以开[研讨房](qa/online-study.png)。
- **只有棋盘照片**　按 `Ctrl+I` 导入，先对齐四角，再[校正棋子](qa/image-import-preview.png)。照片能还原局面，手顺需要另找棋谱。

[使用说明](使用说明.txt) · [好友房与整盘报告](docs/ONLINE-PLAY.md) · [v2.0.0 文件校验](SHA256SUMS.txt)

## 用显卡分析

如果程序旁边已经有 `cuda` 和 `gpu` 两个文件夹，从第 2 步开始。

1. 解压 [v1.4.0 GPU 基础包](https://github.com/vict1238/ziyi-weiqi/releases/download/v1.4.0/ziyi-weiqi-Windows-CUDA-v1.4.0.zip)（约 1.26 GiB），打开里面的 `梓懿围棋-v1.4.0` 文件夹。
2. 退出程序，把 [v2.0.0 升级包](https://github.com/vict1238/ziyi-weiqi/releases/download/v2.0.0/ziyi-weiqi-Windows-Update-v2.0.0.zip)（约 18 MiB）里的文件解压到 **原来放着 `梓懿围棋.exe` 的目录**，覆盖同名文件。保留旁边的 `cuda` 和 `gpu` 文件夹。
3. 运行更新后的程序，左下角应显示 v2.0.0。点右侧「KataGo 引擎」里的「设置」，NVIDIA 显卡可选 CUDA，其他支持 OpenCL 的显卡选 OpenCL。

基础包提供引擎、运行库和模型，所以只需下载一次。[基础包校验值](docs/releases/v1.4.0-SHA256SUMS.txt) · [CUDA 与 OpenCL 测速](qa/cuda-comparison.txt)

## 从源码构建

在仓库根目录打开 PowerShell，运行 `.\build.ps1`。加上 `-Checks` 会检查棋规、SGF、CPU 引擎、整盘分析和本机联机。详见[构建与测试](CONTRIBUTING.md)和 [Windows 检查记录](https://github.com/vict1238/ziyi-weiqi/actions/workflows/windows.yml)。

应用源码使用 [MIT 许可](LICENSE.txt)。[KataGo](https://github.com/lightvector/KataGo)、模型和其他组件的许可见[第三方说明](THIRD-PARTY.md)。早期界面布局参考 [KataGui](https://github.com/hauensteina/katagui)。

致敬六大至尊围棋王“梓”和“懿”。
