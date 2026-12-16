# CatChess V6 Flash Preview 运行教程

## 下载与解压

从 [Windows 预览版发布页](https://github.com/kevion2026/CatChess-V6-flash-preview/releases/tag/v6-flash-preview) 下载 `CatChess-V6-flash-preview-windows-x64.zip`，然后完整解压。运行环境为 64 位 Windows 和支持 AVX2、FMA 的 x86-64 CPU。引擎已经嵌入权重，解压后无需另行下载模型。

## 用 PowerShell 试跑

在解压目录打开 PowerShell，执行以下命令：

```powershell
'uci','isready','position startpos','go movetime 300','quit' | & '.\CatChess-V6-flash-preview.exe'
```

看到 `uciok` 和 `readyok` 表示引擎已启动。搜索完成后，`bestmove` 后面会跟一手坐标着法，比如 `b0c2`。当前构建在 UCI 握手中显示 `CatChess-V6-flash`。

## 调整棋路推演

将推演设为 6 手：

```powershell
'uci','isready','setoption name TraceMode value Neural','setoption name TracePlies value 6','position startpos','go movetime 300','quit' | & '.\CatChess-V6-flash-preview.exe'
```

`TracePlies` 支持 1–8 手。输出里的 `info string v51trace` 包含 `neural`（神经预测棋路）和 `search`（搜索主变化）。将命令中的 `setoption name TraceMode value Neural` 改为 `setoption name TraceMode value Off` 即可关闭推演。

## 在象棋 GUI 中使用

如果你的界面支持**中国象棋和 UCI 引擎**，在引擎管理中添加解压后的 `CatChess-V6-flash-preview.exe`，然后在中国象棋棋盘中选择该引擎。推演数据通过 UCI 的 `info string` 输出，可在支持协议日志的界面中查看。

## 校验文件

在解压目录执行 `Get-FileHash .\CatChess-V6-flash-preview.exe -Algorithm SHA256`。程序预期 SHA-256 为：

```text
1d57df288081d123b81b869f90fd45e5811fc05cb6ab126014f512e0bfbd45af
```

[价值权重授权与训练数据来源说明](https://github.com/kevion2026/CatChess-V6-flash-preview)
