# NCT-Guide

[English](README.md) · 简体中文

《The New Campaign Trail》的 **[31 项原生成就攻略](achievements/README_ZH.md)** 和可选的离线攻略面板。攻略含剧透，仅覆盖内置剧本。

## 从哪里开始

- **想查某个成就**，打开[成就目录](achievements/README_ZH.md)，先核对年份、候选人、搭档和难度，再看必选答案与访问顺序。直接在 GitHub 阅读即可。
- **想在游戏里看建议**，安装下面的插件。面板会比较当前选项，预测选举人票和普选票，在访问环节推荐下一站。

## 安装攻略面板

[下载双语游戏 ZIP](https://github.com/hy0713/NCT-Chinese-Version/archive/refs/heads/main.zip) · [下载攻略 ZIP](https://github.com/hy0713/NCT-Guide/archive/refs/heads/main.zip)

1. 安装 Python 3，将两个 ZIP 解压到同一父目录下。确认两个文件夹分别是含 `install.py` 的 `NCT-Guide-main` 和含 `server.py` 的 `NCT-Chinese-Version-main`。
2. 在 `NCT-Guide-main` 中打开终端，运行以下命令。目录名不同时，把引号里的路径换成实际游戏目录。

```powershell
python install.py "..\NCT-Chinese-Version-main"
```

3. 在游戏目录双击 `start.bat`，进入竞选，点击顶部的 **攻略（含剧透）**。已打开游戏时先刷新页面。

插件依赖双语版的本地化组件。升级时在新版攻略目录执行以下命令，指向原游戏目录。

```powershell
python install.py "..\NCT-Chinese-Version-main" --upgrade
```

安装器会把待替换文件备份到游戏目录下的 `.test-artifacts/guide-install-backup`。遇到无法识别的修改会停止，请先核对冲突文件。

## 选胜选建议还是成就引导？

只想赢得选举时，取消勾选 **启用成就引导**，仍可查看普通建议。追成就时，勾选后在 **本局目标** 中选择成就。列表按年份和搭档组合筛选，找不到目标时先对照目录检查开局配置。

面板会标出必选答案和漏选项。如果你偏离了实测路线，它会尝试从当前进度接入其他路线。最终是否解锁以原版存档为准。详见[面板使用说明](achievements/LIVE_COACH_ZH.md)。

## 跟着路线走能解锁吗？

[全部 31 项都有解锁记录](achievements/COVERAGE_ZH.md)，同一套选择在不同随机序列下仍可能失败。例如[路线对照测试](ACHIEVEMENT_ENSEMBLE_ZH.md)中，每条路线各用 8 组独立验证序列回放，结果如下。

| 目标 | 组合 | 旧路线 | 新路线 |
| --- | --- | ---: | ---: |
| 我依然屹立 | 2016 Clinton / Kaine | 2/8 | 3/8 |
| 殊途同归 · 2016 | Clinton / Warren | 3/8 | 5/8 |
| 殊途同归 · 2000 | Gore / Lieberman | 3/8 | 7/8 |

“殊途同归”两行只统计对应年份是否计入七年进度。同轮测试中，现有 MAGA 路线为 0/8。以上结果仅描述这些回放，不能直接当作下一局的成功概率。

[逐项测试](ALL_ACHIEVEMENTS_AUDIT_ZH.md) · [预测原理](guide/README_ZH.md) · [来源](achievements/SOURCES.md) · [权利声明](NOTICE.md)
