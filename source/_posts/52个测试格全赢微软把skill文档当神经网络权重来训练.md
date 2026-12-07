---
title: "52个测试格全赢，微软把Skill文档当神经网络权重来训练"
date: "2026-12-07 01:03:58"
updated: "2026-12-07 02:23:58"
permalink: "posts/2026/12/07/52个测试格全赢微软把skill文档当神经网络权重来训练/"
canonical_url: "https://tobemagic.github.io/ai-magician-blog/posts/2026/12/07/52个测试格全赢微软把skill文档当神经网络权重来训练/"
article_id: "3c5bdfe9-1e49-4ad1-8f69-d6e006ea065a"
description: "微软亚洲研究院联合上交、同济、复旦发布SkillOpt：把智能体的技能文档当作可训练的外部权重，冻结目标模型，让Claude Code、Codex或Copilot在5到25美元预算下自动优化另一份Agent的prompt、代码和skill。52个模型×环境×基准组合全部最优或并列最优，平均提升23.5分，且优化出的技能文件可跨harness迁移。你花两小时手写的那份指令，大概率不是最优解。"
cover: "https://modelscope-studios.oss-cn-zhangjiakou.aliyuncs.com/aigc/text-to-image/ed1b7749-5a8f-48f6-8f28-57a0f8420821.png"
imgTop: false
---

你大概率花过一下午打磨某份 CLAUDE.md 或 agent instruction，反复调措辞、加规则，觉得终于到位了。微软这篇论文拿数据告诉你：你手写的那份 145 到 516 token 的 Skill 文档，在 52 个测试格里被自动优化出的 920 token 版本全面碾压，SpreadsheetBench 从 41.8 直接拉到 80.7。读完这篇，你能判断一份 Skill 文档该不该推倒重来，能算出跨 harness 迁移的真实增益，还能盯住预算卡死这条边界；下面先拆核心机制，再算 52 格全赢的分量，最后落到可核验的观察点。

## 你手写的那份Skill，大概率不是最优解

### 从凭手感调prompt到像训网络一样训文档

微软亚洲研究院联合上海交大、同济、复旦，发布了 SkillOpt（arXiv:2611.31794）。它想解决的事情很具体：那些指导 Agent 行为的自然语言文档——CLAUDE.md、best_skill.md、各种 agent instruction——今天基本靠人凭手感写。你加一条规则，跑一遍，看分数涨没涨，再改两句，全凭经验，没有一套可重复的流程。

SkillOpt 把这件事搬进文本空间。它不碰模型权重，把目标模型冻住，只把那份技能文档当成可以反复读写、验证、收敛的外部权重来训练。一句话：Agent 的技能文档就是它的外部权重，既然内部权重能用梯度下降优化，外部权重也该有一套系统化的训练方法。

### 52个测试格全赢，意味着什么

主实验覆盖了 7 个目标模型、6 个基准、3 种执行环境（直接对话、Codex、Claude Code），合计 52 个组合。SkillOpt 训练出的技能文档，在这 52 格里全部达到最优或并列最优，没有一格输。平均提升 23.5 分。

### 六个基准的前后分数

具体到 6 个基准，优化前后的差距是这样的：

- SpreadsheetBench：41.8 → 80.7
- OfficeQA：33.1 → 72.1
- LiveMath：37.6 → 66.9
- DocVQA：78.8 → 91.2
- SearchQA：77.7 → 87.3
- ALFWorld：83.6 → 95.5

SpreadsheetBench 和 OfficeQA 的提升最大，都是 39.0 分，说明这类带公式、要校验的任务最吃一份写清楚的技能文档。LiveMath 涨了 29.3 分，数学推理类同样受益。按执行环境拆，Codex 环境下平均提升 24.8 分，Claude Code 环境下平均提升 19.1 分。直接用 GPT-5.5 做直接对话时，SkillOpt 技能把平均得分推到 82.3。

## 核心机制：冻结模型，只改那份md

### 前向：目标模型带当前技能跑任务、拿评分

每一轮训练，冻结的目标模型——实验里用的是 GPT-5.4-mini——带着当前那份技能文档去跑任务，得到一个带轨迹的评分。评分不只是最终数字，它保留了过程，能看出哪一步走对、哪一步跑偏，这是后面优化器做判断的依据。

### 反向：优化器读评分轨迹，提出有界编辑

优化器一侧换上现成的通用编码智能体：Claude Code 用 Opus 4.8 去优化，Codex 和 GitHub Copilot 用 GPT-5.6-Sol。它们读带评分的 rollout，对那份 md 提出有界的添加、删除、替换编辑。有界是关键约束：它只能在文档局部做改动，不能整篇推倒重写，这让每一步都可控、可验证。

### 门控：分数严格提升才接受，全程只改1到4次

留出的一块选择集充当验证门。一个候选编辑只有在分数严格提升时才会被接受、写进文件。正因为淘汰率高，整场训练真正落进文件的编辑只有 1 到 4 次。最终产物是一份 best_skill.md，中位数约 920 个 token，人类可读、可审阅、可修改，而不是无法解释的黑盒参数。



![冻结模型只改md](https://iili.io/oxcSrj1.png)
> 冻结模型只改md



## 跨harness迁移：Codex练的技能喂给Claude Code

### 通用工作流逻辑为何能跨工具链

最能说明价值的是跨 harness 迁移。在 Codex 里练出来的电子表格技能，直接搬到 Claude Code，把无技能基线从 22.1 拉到 81.8，涨了 59.7 分，还略高于 Claude Code 在自己环境里域内训练得到的 80.4。这说明它学到的是先校验公式、再写静态值、最后复查边界这类通用工作流逻辑，而不是绑死在某个框架上的命令配方。论文报告的 4 项跨模型、4 项跨工具链、3 项跨基准迁移结果，全部高于目标的无技能基线。

### 从命令配方到程序性操作策略

| 对比项 | 人类手写 Skill | SkillOpt 优化 |
| --- | --- | --- |
| 文档长度 | 145 到 516 token | 中位数 920 token |
| 产生方式 | 凭手感调措辞 | 读评分轨迹做有界编辑 |
| 接受标准 | 无门控 | 分数严格提升才写入 |
| 全程写入次数 | 不确定 | 1 到 4 次 |
| 52 格表现 | 作为基线 | 全部最优或并列最优 |

## 边界与追问：什么时候该信这个结果

### 论文规模和参与方

这篇论文编号 arXiv:2611.31794v1，2026 年 11 月 30 日挂出，正文 17 页，由微软研究院和 Meta 的 15 位作者联合完成。作者阵容横跨多家机构，说明把技能文档当作可训练权重这套思路，不是单个团队的孤立实验。方法本身对框架不敏感：同一套优化循环，喂给 Codex、Claude Code 或 GitHub Copilot 都能用，而且只需要给优化器一个评分指标，不需要额外的指引，它就能把另一份 Agent 的 prompt、代码和技能文件调得比已发表的技能优化方法更好。

### 预算卡死5到25美元，额外子Agent无稳定增益

论文把优化预算卡在 5、10、25 美元三档。一个容易被忽略的负结果：额外加优化指引或子 Agent，在 5 个有自动评分器的基准里都没有带来稳定增益。也就是说，增益来自读轨迹、做有界编辑、严格门控这个动作本身，而不是堆更多组件或花更多预算。

### 适用场景与不适用的那类任务

它在有自动评分器、任务可量化的地方见效最明显：表格操作、问答、文档理解这类能打分的环境。一旦任务没有清晰的评分信号，分数严格提升才接受这道门控就失去抓手，方法的可复现性会明显打折。

## 落点：你的Skill文档该不该推倒重来

### 一份920 token的best_skill.md长什么样

最终那份 best_skill.md 是一份体量克制的短文本，不膨胀。它沉淀出的是高度通用的程序性操作策略，例如先校验公式、再写静态值、最后复查边界，把可复用的动作固化下来，避免只针对某条样本硬套。

### 什么时候手写仍然更值

如果任务很窄、你已经有一套稳定跑通的手写指令，推倒重写未必划算——优化的收益要扣掉一次性优化的成本。但当你维护的是跨多个模型、跨多个工具链共用的同一份行为时，那份文档就是一份值得像训练权重一样系统优化的资产。更实际的做法是：先挑一个有自动评分器的窄任务，跑一轮 SkillOpt，看 best_skill.md 到底改了什么、分数涨了没；收益为正且文档没有膨胀失控，再逐步扩展到多 harness。

落到你的判断：先把有没有自动评分器当第一道筛子，再看这份 Skill 是否跨 harness 复用；两者都成立，才值得把这套训练循环搬进来。盯住 1 到 4 次编辑、920 token 的体量这两个信号，就能核验一份优化后的文档是真的收敛了，还是又膨胀回一坨手写配方。

## 参考文献
1. SkillOpt / AGL-SKILL 论文，arXiv:2611.31794。https://arxiv.org/pdf/2611.31794
2. Microsoft Research：SkillOpt，把智能体的“技能”当作可训练的外部参数。https://www.microsoft.com/en-us/research/articles/
3. microsoft/agent-lightning，skills/README。https://github.com/microsoft/agent-lightning/blob/main/skills/README.md
4. 原始热点来源。https://x.com/rohanpaul_ai/status/2126465848890269878

<div class="hexo-wechat-follow-card" style="margin:28px 0 0;padding:16px 18px;border:1px solid #dbe7f3;border-radius:14px;background:#f8fbff;"><a href="weixin://profile/gh_1ab72c968bef" style="font-weight:700;color:#0f5b9f;text-decoration:none;">点这里一键关注『计算机魔术师』</a><p style="margin:8px 0 0;font-size:13px;color:#6f8299;line-height:1.7;">如果浏览器无法直接唤起微信，可在微信内打开公众号主页：<a href="https://mp.weixin.qq.com/mp/profile_ext?action=home&amp;__biz=MzkwNjQyOTUwOA==#wechat_redirect" style="color:#0f5b9f;text-decoration:none;">计算机魔术师</a></p></div>
