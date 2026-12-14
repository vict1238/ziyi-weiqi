# 参与梓懿围棋的开发

棋谱读错了、对局走到某一步卡住了，或者想改进某个操作，都可以[开一个 Issue](https://github.com/vict1238/ziyi-weiqi/issues/new/choose)。棋谱问题最好附上能重现的那几手，注明棋盘大小、规则和贴目。联机问题请说明是哪一端、在哪一步断开，别贴房间邀请。

## 第一次构建

在 Windows x64 上安装 .NET Framework 4.8，用 Windows PowerShell 5.1 或 PowerShell 7 打开仓库根目录。

```powershell
.\build.ps1 -Checks
```

脚本直接调用系统的 64 位 `csc.exe`。CPU 版的 KataGo 和模型在 `engine-assets/` 里，构建和测试都可以离线完成。只编译程序时省略 `-Checks`，生成的文件在 `release\梓懿围棋-v2.0.0\` 下。

改界面时，可以按 `Ctrl+O` 打开[示例棋谱](examples/示例对局.sgf)，切换「显示手数」，在第 22 手点「推荐着点」。[主窗口](docs/images/example-game.png)和[整盘分析](docs/images/example-review.png)都用了这份棋谱。

## 排查测试失败

| `qa/` 下的报告 | 检查内容 | 相关代码 |
| --- | --- | --- |
| `rules-test.txt` | 棋规、SGF、手数、图片识别、设置和复盘统计 | [测试入口](src/Program.cs)、[棋局模型](src/GoGame.cs) |
| `engine-test.txt` | 内置 KataGo 的推荐、领地、局部搜索和取消 | [KataGoEngine.cs](src/KataGoEngine.cs) |
| `review-engine-test.txt` | 实战点补算、暂停续算、单手复算 | [WholeGameReview.cs](src/WholeGameReview.cs) |
| `online-test.txt` | 同机两个客户端建房、悔棋、重连和共享棋谱 | [房间逻辑](src/OnlineRoom.cs)、[连接](src/OnlineTransport.cs) |

GitHub Actions 在两种 PowerShell 下跑同一条命令。联机测试用本机回环地址，无需登录 Tailscale。两台电脑之间的连通性需要另测。[v2.0.0 测试记录](验证记录.txt)列出了发布时的测试范围。

如果要测显卡，先运行 `.\prepare-gpu.ps1` 准备 OpenCL 和共用模型。需要 CUDA 时再运行 `.\prepare-cuda.ps1`。脚本会下载并校验缺少的文件，缓存位于 `%LOCALAPPDATA%\GoDesk\downloads`。已有完整包也可以直接把 `gpu` 和 `cuda` 目录放到生成的程序旁边。

## 提交改动

修复问题时，在对应的 `*Tests.cs` 里补一个改动前能复现的用例。涉及界面的改动，请附截图和 Windows 缩放比例。提交前跑一遍 `.\build.ps1 -Checks`，检查 `git diff`，安装包和本机测试报告留在本地。
