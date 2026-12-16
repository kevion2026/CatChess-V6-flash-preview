# CatChess V6 Flash Preview Weights

This repository contains the trained evaluation weights for CatChess V6 Flash Preview, exported as C++ parameter arrays in `v7full_weights.h`. The evaluation network has 490,818 parameters.

## Run on Windows

Download the Windows x64 binary ZIP from the [preview release](https://github.com/kevion2026/CatChess-V6-flash-preview/releases/tag/v6-flash-preview). See the [Windows quick-start guide](RUN-WINDOWS.md) for CPU requirements, PowerShell commands, UCI setup and trace settings.

## Training data provenance

A portion of the high-quality training data was obtained by distilling evaluations from [Pikafish](https://github.com/official-pikafish/Pikafish). Pikafish served as the teacher engine and generated position evaluation labels used to train the CatChess evaluation network.

部分优质训练数据来自对 Pikafish（皮卡鱼）的蒸馏。训练使用皮卡鱼对中国象棋局面生成的评估标签，作为 CatChess 价值网络的监督信号。

## License

The weights and the Windows package with embedded weights are available for lawful, non-commercial use under the [weight terms](LICENSE.md). The weight terms preserve applicable upstream restrictions.

SHA-256 (`v7full_weights.h`)

```text
52254d890ee3b86832587faa475ff3dc187c14281bfa7c15533eac5ba00481d3
```
