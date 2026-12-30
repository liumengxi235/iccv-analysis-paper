# ICCV Analysis Paper

一个面向计算机视觉分析型论文的 Codex Skill。适合从实验表中提炼发现、检查论点与证据、设计对照实验，以及撰写英文结果段落。默认用中文讨论，稿件沿用原文语言。

A Codex skill for empirical computer vision papers. It links claims to evidence, identifies competing explanations, and helps design experiments that distinguish them.

独立社区项目，与 ICCV 或 CVF 无官方关联。

## 安装

在 Codex 中发送以下请求。

> 请从 https://github.com/liumengxi235/iccv-analysis-paper 安装仓库根目录的 Skill，名称为 iccv-analysis-paper。

也可以在 macOS 或 Linux 终端运行以下命令。目标目录已有同名技能时，请先检查现有版本。

```sh
git clone https://github.com/liumengxi235/iccv-analysis-paper.git "${CODEX_HOME:-$HOME/.codex}/skills/iccv-analysis-paper"
```

重启 Codex 后，在论文项目中输入以下指令。

```text
$iccv-analysis-paper 请读我的实验表，给出当前数据支持的最强结论。
列出一个竞争解释。如果只能补一组实验，哪一组最能区分它们？
```

## 示例

假设在同一批样本上，遮挡背景前 A 的准确率为 84%，B 为 80%。遮挡后分别为 69% 和 73%。

- **可以报告** 原先领先 4 个百分点的 A 在遮挡后落后 4 个百分点。
- **仍需区分** A 对背景语境更敏感，或对遮挡产生的图像伪影更敏感。
- **下一步** 固定前景和合成流程，比较语境匹配和不匹配的背景，检查两个模型的准确率差距如何变化。

以上为虚构教学数据。请对照原始实验记录核实数字、引文和统计结论。

## 文件导航

- [核心技能指令](SKILL.md)
- [写作示例与调用方式](references/workbench.md)
- [ICCV 2023、2025 论文和七个 GitHub 项目来源](references/sources.md)
