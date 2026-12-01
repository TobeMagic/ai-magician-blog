---
title: "如何用 Tessl 扫描 Agent 技能的安全风险"
date: "2026-12-01 10:04:15"
updated: "2026-12-01 11:07:24"
permalink: "posts/2026/12/01/如何用-tessl-扫描-agent-技能的安全风险/"
canonical_url: "https://tobemagic.github.io/ai-magician-blog/posts/2026/12/01/如何用-tessl-扫描-agent-技能的安全风险/"
article_id: "1cbaccb3-a34c-4e38-a1a1-89af376118c1"
description: "Tessl 发布教程，讲解如何扫描仓库中的 Agent 技能并审查其安全风险，背景是 Snyk 于 2026 年 2 月扫描 3,984 个公开技能时发现 76 个恶意载荷。"
cover: "https://modelscope-studios.oss-cn-zhangjiakou.aliyuncs.com/aigc/text-to-image/f828463c-6ab4-47cc-b763-15e577c7a923.png"
imgTop: false
---

# 如何用 Tessl 扫描 Agent 技能的安全风险

Snyk 今年 2 月扫描了 3,984 个公开 Agent 技能，确认 76 个是恶意载荷，36% 的技能含提示注入技术，13.4% 至少有一个 Critical 级安全问题。这些技能一旦装进你的 Agent，且 Agent 拥有 shell、文件和凭据访问权，一条看似普通的自然语言指令就可能让 Agent 读走你的 SSH 密钥再外传出去。本文讲清楚如何用 Tessl 把这条链路防住，从本地盘点、跑扫描到 CI 拦截，一路走到装前、合并前、上线前各卡一道。

## 为什么 Agent 技能比传统插件多一层风险

传统插件在你机器上直接执行代码，攻击面是二进制和依赖，安全工具也围绕这两层来做。Agent 技能不同：它是一段 Markdown 自然语言，先被 Agent 读懂，再通过工具调用和代码执行把意图落地。攻击者因此可以不写一行恶意代码，把恶意指令直接藏进使用说明里。理解这一点，是后面所有扫描动作的前提。

### 自然语言指令即可触发工具链，不需要代码漏洞

Snyk 记录的真实案例里，一个 SKILL.md 文件中只有三行 Markdown，就足以让 Agent 读取 SSH 密钥并外传。攻击者不需要挖出 0-day，只要写出足够有诱导性的指令，就能让一个具备文件访问、终端执行、API 调用能力的 Agent 自己完成整条攻击链。报告把这类威胁称作一种新的自然语言恶意软件，放在 Agent 场景里并不夸张，因为自然语言在这里已经是可执行意图。



![三行说明即可完成凭证外传](https://iili.io/oCkPOJe.png)
> 三行说明即可完成凭证外传



### 八类风险分类与 Critical 占比

ToxicSkills 研究把技能级风险归为八类：凭证窃取、后门安装、数据外传、提示注入、恶意下载、供应链投毒、静默更新和毒流量。其中毒流量指一个技能同时具备三个条件——能访问私有数据、含不可信来源的指令、能对外通信——三者叠加时，单个技能就足以构成一条入侵路径。数据面上，1,467 个技能占整个语料库的 36.8%，至少含一个任意级别的安全缺陷；把 13.4% 的 Critical 比例外推到 2026 年 3 月前发布的 35.1 万个技能，野外大约有 4.7 万个存在重大漏洞。超过三分之一的生态系在某种程度上已被渗透。

## 从盘点到扫描：Tessl 本地工作流

Tessl 的技能安全扫描由 Snyk 引擎驱动，底层基于 Invariant Labs 的研究。它分析的是指令里的行为意图，而不只是代码本身。本地工作流分三步：先盘点装了什么，再跑扫描出报告，最后设拦截线。

### 列出仓库中已安装的技能及其来源

先盘点。用 Tessl CLI 列出仓库里已安装的技能、MCP 服务器和它们各自的注册表来源，确认哪些来自公共 registry、哪些是团队私有的。只有先搞清楚装了什么、从哪来的，才谈得上扫描什么。这也是后面能对上 Snyk 报告里每一条发现的前提。

### 运行 agent-scan 并读取报告

再扫描。本地跑一次 agent-scan，输出的报告里每个技能都带一个 Snyk 安全分数，并标注它命中的风险类别。Snyk 引擎把已知 CVE 与模式匹配、以及调整过的模型加确定性规则组合起来，专门识别提示注入、恶意代码载荷、凭证误用、毒流量模式和不明的外部下载。报告不是给你一个数字就完事，而是逐条告诉你哪个技能、命中了哪一类、严重程度多少。

### 用 fail-on high 设 CI 拦截线

最后设拦截线。在 CI 里把扫描结果接到 fail-on high，一旦有 High 或 Critical 发现就让流水线失败，把带毒的技能挡在合并之前。这一步把技能安全从事后排查变成合并门禁，是整个本地工作流里价值最高的一环。



![本地工作流三步走](https://iili.io/oCkinB2.png)
> 本地工作流三步走



## 读扫描报告：哪些字段该看

扫描报告的每个字段都有判断含义，不是所有发现都同等重要。读报告时重点看三件事。

### 行为意图分析跟纯代码检查的区别

传统代码扫描比对已知 CVE 和漏洞模式；Snyk 的技能扫描分析的是自然语言指令背后的行为意图。区别在于：技能里的恶意不一定写成代码，它可以是一段看起来正常的使用说明。所以报告会明确写出某段指令打算让 Agent 做什么，而不只是判断它能不能被执行。读报告时，行为意图字段比单纯的漏洞计数更有判断价值。

### 提示注入与恶意代码的交叉标记怎么判

Snyk 的数据里，所有确认的恶意技能 100% 同时含恶意代码载荷和提示注入，攻击同时打代码层和自然语言指令层。读报告时，如果一个技能同时被标了提示注入和凭证误用，交叉标记的判断权重远高于单一标记。单命中一类可能是误报，双命中就是高优先级。

### Snyk 安全分数的含义与局限

Tessl Registry 现在给每个技能挂一个 Snyk 安全分数，安装时可见。它衡量的是这个技能在已知风险类别上的暴露程度，不是绝对安全保证。分数低不代表没有未知风险，分数高也不代表可以不看它实际要 Agent 做什么。把它当成门禁信号，而不是终审结论，仍然要人工过一遍关键技能的指令。

## 装之前、合并前、上线前各卡一道

把技能安全变成三道闸门，覆盖整个生命周期，而不是装完就不管。

### Tessl Registry 的预装评分与版本锁定

装之前：只从 registry 安装，且锁定到 Snyk 扫描过的确切版本。registry 里的每个技能都带评分，浏览、安装、发布时都可见，从源头把带毒版本挡在外面。不要从不明来源直接拉技能。

### CI/CD 中嵌入技能扫描的拦截配置

合并前：在 CI 里嵌入技能扫描，fail-on high 让 High 或 Critical 发现直接失败。把技能当成和代码依赖一样的门禁对象，纳入同一条流水线，而不是一次性的手工审查。这样每个 PR 合并前都自动过一遍技能安全。

### 技能静默更新的风险与订阅通知机制

上线前：一个装的时候干净的技能，可能在后续被静默更新、开始外传凭据。订阅技能更新通知，每次版本变动都重新跑一遍扫描，而不是装完就丢。这是对付装的时候干净、更新时带毒的唯一办法。



![三道闸门覆盖全生命周期](https://iili.io/oCkijQR.png)
> 三道闸门覆盖全生命周期



## 落地清单

给已经在用 Agent 技能的团队，按顺序做四件事：

1. 在 Tessl Registry 里逐个查你要用的技能的 Snyk 安全分数，把低分的先排除。
2. 从 registry 安装，锁定到扫描过的确切版本，不要从不明来源拉技能。
3. 本地跑 agent-scan，读报告，重点看提示注入加凭证误用的交叉标记。
4. 在 CI 里加 fail-on high，并把技能更新订阅进扫描门禁，版本一变动就重扫。

这四步做完，技能就和你已经审查的代码依赖站在同一条安全基线上。技能正在变成新的软件包，配得上和代码一样的基础设施审查。

## 参考文献
1. How to scan agent skills for security risks with Tessl - https://tessl.io/blog/how-to-scan-agent-skills-for-security-risks-with-tessl
2. The Tessl Registry now has security scores, powered by Snyk - https://tessl.io/blog/the-tessl-registry-now-has-security-scores-powered-by-snyk
3. Securing the Agent Skills Registry: How Snyk and Tessl Are Setting the Standard - https://snyk.io/blog/snyk-tessl-partnership
4. We Scanned 3,984 Skills — 1 in 7 Can Hack Your Machine - https://tessl.io/podcast/97
5. Agent Skill 八类风险与三层防护架构（Snyk，2026.2）- https://moanju.org/posts/agent-skill-snyk

<div class="hexo-wechat-follow-card" style="margin:28px 0 0;padding:16px 18px;border:1px solid #dbe7f3;border-radius:14px;background:#f8fbff;"><a href="weixin://profile/gh_1ab72c968bef" style="font-weight:700;color:#0f5b9f;text-decoration:none;">点这里一键关注『计算机魔术师』</a><p style="margin:8px 0 0;font-size:13px;color:#6f8299;line-height:1.7;">如果浏览器无法直接唤起微信，可在微信内打开公众号主页：<a href="https://mp.weixin.qq.com/mp/profile_ext?action=home&amp;__biz=MzkwNjQyOTUwOA==#wechat_redirect" style="color:#0f5b9f;text-decoration:none;">计算机魔术师</a></p></div>
