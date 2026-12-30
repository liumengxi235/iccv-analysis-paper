# 怎样从已有研究借鉴实验设计

以下选取 ICCV 2023、2025 主会公开论文的具体实验段落。这里关注论证方式，案例也包括含方法贡献的实证论文。每项的迁移建议是本技能的归纳，不能用来推断录用原因或代替论文原文。

## 测量某种依赖，先定义何为“更依赖”

[Zhong 等，Contrastive Learning Relies More on Spatial Inductive Bias Than Supervised Learning，ICCV 2023，页 7、9](https://openaccess.thecvf.com/content/ICCV2023/papers/Zhong_Contrastive_Learning_Relies_More_on_Spatial_Inductive_Bias_Than_Supervised_ICCV_2023_paper.pdf#page=7)

论文比较了不同学习方式在局部与全局图块打乱下的表现，并考察下游语义分割。借鉴时要说清“依赖”的操作定义。若两种模型干净输入上的表现不同，报告各自原始分数和变化量，再比较下降幅度。检查扰动是否也改变了目标可辨性。对某种扰动更敏感，只直接说明在该协议下的差异。

## 分离输入模态与资源优势

[Velez 等，From Image to Video: An Empirical Study of Diffusion Representations，ICCV 2025，页 4](https://openaccess.thecvf.com/content/ICCV2025/papers/Velez_From_Image_to_Video_An_Empirical_Study_of_Diffusion_Representations_ICCV_2025_paper.pdf#page=4)

图像与视频版本使用相同来源的数据，图像训练取视频帧，并匹配相应注意力模块的参数量。迁移时把“同来源”“同样本量”“同训练预算”分别列出。研究表征时还要交代层、噪声水平和探针的选择规则。只给一方选最佳层会改变比较的含义。

## 检查模型是否能绕过待测能力

[Xie 等，Are VLMs Ready for Autonomous Driving? An Empirical Study from the Reliability, Data and Metric Perspectives，ICCV 2025，页 6](https://openaccess.thecvf.com/content/ICCV2025/papers/Xie_Are_VLMs_Ready_for_Autonomous_Driving_An_Empirical_Study_from_ICCV_2025_paper.pdf#page=6)

研究者注意到相机和位置等文字描述可能泄露线索，进一步采用视觉框指示对象。迁移时先写出一个不使用目标能力也能得分的策略，再设计尽量保留任务信息的替代提示。读数若随提示变动，仍需分离线索泄漏与提示格式本身的难度。

## 从多项任务中区分不同证据

[Rajasegaran 等，An Empirical Study of Autoregressive Pre-training from Videos，ICCV 2025，页 7–8](https://openaccess.thecvf.com/content/ICCV2025/papers/Rajasegaran_An_Empirical_Study_of_Autoregressive_Pre-training_from_Videos_ICCV_2025_paper.pdf#page=7)

文中使用标签传播、机器人学习及物体恒存性等不同测试。借鉴时为每个任务写出它具体测量什么。跨任务表现可以支撑迁移范围的判断，具体能力仍需针对性的诊断。若两个任务结论不同，先检查它们对语义、空间对应和时间信息的要求有何差异。

## GitHub 规则的取舍

以下为独立编写时参考的技能文件。运行时无需安装它们。

| 来源 | 本技能采用的做法 |
|---|---|
| [Supervisor Skills](https://github.com/HKUSTDial/Supervisor-Skills/blob/main/skills/pre-submission-reviewer/SKILL.md) | 从审稿人的角度追问实验是否验证了真正的主张 |
| [Research Paper Writing](https://github.com/Master-cai/Research-Paper-Writing-Skills/blob/main/research-paper-writing/SKILL.md) | 反向提纲检查每段只推进一个判断 |
| [ML Paper Writing](https://github.com/Orchestra-Research/AI-research-SKILLs/blob/main/20-ml-paper-writing/ml-paper-writing/SKILL.md) | 把论文贡献落实到实验与引用，按发现型论文调整章节 |
| [ARS Codex](https://github.com/Imbad0202/academic-research-skills-codex/blob/main/plugins/ars-codex/skills/academic-research-suite/SKILL.md) | 核查引文与论断的匹配，标记未核实项 |
| [Scientific Writing](https://github.com/K-Dense-AI/scientific-agent-skills/blob/main/skills/scientific-writing/SKILL.md) | 为关键结论保留证据出处和报告条件 |
| [Nature Polishing](https://github.com/Yuan1z0825/nature-skills/blob/main/skills/nature-polishing/SKILL.md) | 润色时逐项核对术语、数值和推断强度 |
| [Anti-Defensive Writing](https://github.com/Adkid-Zephyr/anti-defensive-writing-Skill/blob/main/skills/anti-defensive-writing/SKILL.md) | 直接呈现关键贡献，同时保留反例与重要限制 |
