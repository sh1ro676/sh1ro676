# 你好，我是佟卓阳 👋

华南理工大学未来技术学院 · 人工智能专业 · 2024 级本科生

我主要研究**大模型评测和 Agent 长期记忆**。做项目时，我习惯从具体的错误入手：一段金融分析引用了真实财报，数字就一定对吗？法律 Agent 从旧案中总结的经验，遇到关键事实不同的新案时还适用吗？

我用 Python 和 PyTorch 做模型实验，也把研究中的方法做成工具。参与开发的法律助手「律途」已用于律师日常办案。课余我也用 Unity 和深度相机探索体感交互。

- **成果与荣誉** · 1 项发明专利已授权，腾讯犀牛鸟优秀学员，连续两年获二等奖学金。

## 科研项目

### [BlindSpot-TS · 健康时序 Agent 评测](https://github.com/sh1ro676/BlindSpot-TS) · [项目仓库（私有，需访问权限）](https://github.com/sh1ro676/BlindSpot-TS)
**第一作者 · ICML 在投**

如果模型反复把同一段房颤信号判为正常，仅靠答案分歧就很难发现这类错误。我构建了面向前沿大模型的健康时序评测基准，并提出 LLM 复核方法，研究在复核名额有限时，如何优先找出被反复漏判的样本。

### [CGN · 法律 Agent 的结构化记忆](https://github.com/sh1ro676/legal-memory-verifier) · [项目仓库（私有，需访问权限）](https://github.com/sh1ro676/legal-memory-verifier)
**第一作者 · EI 核心期刊已录用**

同案被告的分工可能不同，怎样避免把一条经验套用到所有人身上？我提出 CGN，把经验写成包含适用条件和例外的记忆笔记，让 Agent 逐人核对事实。评测时同时考察整体准确率，以及模型能否区分同案中不同被告的角色。

## 精选项目

### [HyFinEval · 金融问答自动评测](https://github.com/sh1ro676/HyFinEval)

基于腾讯混元开发金融问答评测工具，设计七维评分标准，自动核对财务数字和引用出处。用 40 条分档样本检验评分能否区分回答质量，再用 28 条人工盲标样本对照人机评分。

[查看源码](https://github.com/sh1ro676/HyFinEval) · [评测报告](https://github.com/sh1ro676/HyFinEval/blob/master/src/results/eval_report.md) · [演示动图](https://github.com/sh1ro676/HyFinEval/blob/master/assets/gifs/01_main_loop.gif)

### [Counterstrike Boxing · 第一人称拳击](https://github.com/sh1ro676/counterstrike-boxing)

用 Unity 6 构建六名风格各异的对手。对手会根据玩家近期的闪避和格挡习惯调整进攻。体感模式结合拳头与头部的相对运动，减少把后仰误判为出拳的情况。

[查看源码](https://github.com/sh1ro676/counterstrike-boxing) · [Windows 键盘试玩版](https://github.com/sh1ro676/counterstrike-boxing/releases/latest) · [体感识别原理](https://github.com/sh1ro676/counterstrike-boxing/blob/main/docs/vision.md)

### [律途 · 法律 AI 助手](https://github.com/sh1ro676/ilv-evidence-workbench)

与深圳富美律师所合作开发，帮助律师整理案情时间线、检索法条和判例。系统会检查引用编号、比对引文与原文，并标出需要复核的出处。目前仍在持续完善。

[查看源码](https://github.com/sh1ro676/ilv-evidence-workbench) · [功能介绍](https://github.com/sh1ro676/ilv-evidence-workbench#已实现)

---

[浏览全部公开仓库 →](https://github.com/sh1ro676?tab=repositories)
