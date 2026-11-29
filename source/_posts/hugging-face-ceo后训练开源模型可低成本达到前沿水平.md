---
title: "Hugging Face CEO：后训练开源模型可低成本达到前沿水平"
date: "2026-11-29 01:02:47"
updated: "2026-11-29 01:22:23"
permalink: "posts/2026/11/29/hugging-face-ceo后训练开源模型可低成本达到前沿水平/"
canonical_url: "https://tobemagic.github.io/ai-magician-blog/posts/2026/11/29/hugging-face-ceo后训练开源模型可低成本达到前沿水平/"
article_id: "61423d4d-accf-4bb4-85b0-6b6b360ffe8a"
description: "Hugging Face CEO Clément Delangue 发文称后训练正在兴起，人们开始意识到可以在自己的任务和约束下，以远低于通用黑盒 API 的成本将开源模型后训练到前沿水平。他引用了 Hugging Face 加入的 WhiteCircle Halo 后训练比赛，比赛设有 13 家 AI 公司的赛道、150 万美元算力和 20 万美元以上现金奖励，12 月 1–10 日线上举行，报名入口为 https://whitecircle.com/halo/competition。"
cover: "https://modelscope-studios.oss-cn-zhangjiakou.aliyuncs.com/aigc/text-to-image/e828fd46-13bf-4072-8fd2-790c40a35d69.png"
imgTop: false
---

月调用量过了五百万次，API 账单跳到四位数美元。CTO 没换供应商，把开源基座模型后训练一次、部署到自家 GPU，成本砍到六分之一。Clément Delangue 管这个现象叫「后训练拐点」；WhiteCircle 干脆把它变成了一场比赛——13 家公司、150 万美元算力、20 万美元以上奖金，12 月 1 号开打。

这类成本反转的情景正在行业里反复出现。Delangue 近期的系列表态，加上 WhiteCircle 的后训练比赛，把「后训练」这件事推到了行业讨论的中心。开头的数字是业内典型情景，它背后的判断有公开研究支撑。

## 后训练拐点：从「调 API」到「训一次」的成本断崖

### Delangue 的判断：调用量过临界点，API 账单是后训练的触发器

Delangue 对企业采用路径的看法很直接：公司用大模型当第一个实验，先用前沿 API 跑通概念验证；等业务规模化，想要在自己的任务上更快、更省、更准，就切到更小、更可控的模型。切换发生的那一刻，成本曲线反转。之前付的是按 token 的溢价，之后付的是一次性后训练成本。

用 API 当第一个实验，规模化之后切到更小的定制模型，成本曲线在那一刻反转，这就是后训练拐点。

这个判断不是价值立场，是成本账。TechCrunch 的播客摘要讲的是同一个故事：公司从前沿 API 起步，规模做大之后，成本把它们推向开源模型。Hugging Face 的年化经常性收入已经过 1 亿美元（a16z 播客提及），成本切换的商业基础已经存在。

### 中国开源基座（DeepSeek / Qwen / Kimi）把后训练的起点门槛降了一半

判断的后半段依赖基座供给。过去两年，中国流出的开放权重模型数量很大，DeepSeek、Qwen、Kimi 成了后训练任务上最常见的起点。Observer 的报道说得直接：中国涌出的开放模型就是 Delangue 能点名说出的那波浪潮，未来的工作流会跑在开源模型上，而不是付费墙后面租来的智能。

TechCrunch 还提到一个更具体的现象：美国下载的开放模型里，中国实验室产出占大多数。对一个做后训练的团队来说，这意味着基座免费、数据自有，缺的只是训练链路。



![后训练成本曲线反转](https://iili.io/oBEJX4I.png)
> 后训练成本曲线反转



## WhiteCircle Halo：把分布式训练「塞进」Hugging Face 模型的最小框架

### 设计哲学：deliberately minimal，不造轮子，直接加到 HF 模型上

WhiteCircle 本月开源了自研训练框架 Halo。定位是反框架的：没有移植步骤，没有新 checkpoint 格式，把分布式训练直接加到 Hugging Face 的模型定义上。团队称同硬件下吞吐达原生 TRL 的 2.3 到 2.8 倍，峰值内存更低；新增一个模型家族大约 100 行代码，不需要整套重写。

Halo 的组件清单很短：融合 kernel、bf16 优化器、packing、异步 RL 循环。官方文档的描述是刻意保持极简，不发明新算法，只是把大框架的并行策略装进 Hugging Face 已经定义的模型里。许可证 Apache 2.0，仓库在 GitHub 的 whitecircle/halo。

### 两个赛道：Halo × HF 生态整合 vs. 纯后训练效果比拼

框架本身只是第一步，全部是它被做成了比赛。Hugging Face 把两个赛道带进比赛：一个改善 Halo 与 Hugging Face 生态的整合，一个比拼纯后训练效果。前者打生态位，后者打效果账。



![Halo把分布式塞进HF模型](https://iili.io/oBEJkTG.png)
> Halo把分布式塞进HF模型



## 150 万美元算力、20 万美元奖金：13 家公司在比什么

### 赛制拆解：12 月 1–10 日线上，算力池怎么分、评分标准是什么

比赛 12 月 1 日到 10 日线上进行，13 家 AI 公司进赛道，WhiteCircle 开放 150 万美元算力池，现金奖励 20 万美元以上。报名入口在 WhiteCircle 官网的 competition 页。

坦白讲，截至发稿，官方页面没有详细拆算力池按队伍怎么分、评分标准是什么。已确认的信息是两个赛道和奖金结构，其余不猜。比赛真正比的是后训练的性价比：谁用更少的算力和更短的时间，把开源基座推到可用的效果。

### 参赛动机：谁在赌「后训练性价比」，谁在赌「生态位」

动机分两类。第一类是纯成本账：月调用量过了临界点，API 按 token 计费变成固定支出，后训练一次开源基座、部署到自家 GPU，成本曲线在那一刻反转。这类团队今年把账打下来就够了，发论文不在目标里。

第二类是生态位。Hugging Face 把两个赛道写进比赛，是在把「Halo + HF 生态」绑成默认训练链路；WhiteCircle 开放 150 万美元算力，等于用真金白银把 Halo 从一个 GitHub 仓库推到一套基础设施。Delangue 说过开源的逻辑：开源不是慈善，是对垄断的结构性制衡，你不想 AI 只握在几家公司手里。

开源数据也在给这个判断背书：Hugging Face 已被大约一半的财富 500 强使用，Delangue 在 WIRED World Fair 说平台现在有超过 2000 万 AI builders。公司近三年没再融资，去年拒绝了 Nvidia 的 5 亿美元投资；2026 年 9 月 Nvidia 以 129.3 亿美元完成对 Hugging Face 的收购，Delangue 在交易完成后保持开源立场。



![13家队伍两个赛道开跑](https://iili.io/oBEJ637.png)
> 13家队伍两个赛道开跑



## 后训练到「前沿水平」的边界：能补多少、补不了多少

### 基座能力天花板：数据质量和模型架构决定后训练的上限

后训练能把基座模型对齐到你的任务，但抬不升基座模型的一般能力上限。Turing Post 转述 Delangue 的原话：未来帮你在竞争里拿分数的，是离前沿更近的能力，自己训模型、优化、微调、在自有数据上后训练；这件事只在开源里真正做得到，API 做不了。但能近多少，由两样东西决定：基座的架构，和你自己的数据质量。

### 对「开源模型 = 前沿」这个等号的追问

把「开放模型」直接划等号到「前沿」，下得太快。Delangue 更稳的说法是：大多数专用场景里，开源模型已经比专有模型好；搜索、对话这类通用场景，大模型仍是首选。真正的边界问题不是「后训练能不能到前沿」，而是「你要的是哪种前沿」。任务在基座能力范围内，一次后训练就够；要一般能力，后训练替不了基座升级。

安全场景里，开源一方同样有动作。Delangue 说过 95% 的 AI 相关风险来自封闭的开发实践，开放模型提供的防御比专有系统更扎实。这个说法不必全盘接受，但它指向一个事实：开放权重可以被审计，闭源 API 不能。

## 落点：你的团队该不该现在把后训练排进 Roadmap

### 三个判断数：调用量、自有数据量、GPU 预算

别被比赛带节奏，先看三个数。第一，月调用量：离 API 账单疼的临界点还远，就继续付按 token 的账单，不必急着自建训练链路。第二，自有数据量：后训练吃的是干净的任务数据，演示数据集撑不起来；团队产不出对齐数据，结论就是继续调 API。第三，GPU 预算：一次后训练的算力开销是一次性的，部署到自家 GPU 持续运行是经常性支出，两笔要放一起算。

### 一条可执行的最小路径：选基座 → Halo 接 HF → 后训练 → 本地部署

三个数都过了，最小可执行路径是四步。第一步，在 Hugging Face 上选一个与任务对齐的开源基座，DeepSeek、Qwen、Kimi 是最常见的选项。第二步，接 Halo 的分布式训练，不重造训练框架的轮子，团队只写数据和评测。第三步，用自有数据后训练，拿同一套评测集比前后提升；提升测不出来，不进入部署讨论。第四步，本地部署，和旧 API 链路并行跑几周，账单和效果都过了再切。12 月 1 到 10 日的比赛是一个观察点，13 支队伍怎么花掉 150 万美元算力池，比自己做一套方案更有参考价值。

## 参考文献
[1] Halo: Frontier-Lab Training for Everyone. https://whitecircle.com/research/halo
[2] The $4.5B Platform Driving the Open Source AI Revolution | Clem Delangue, CEO, Hugging Face. https://www.youtube.com/watch?v=c7Maiq84GVQ
[3] Hugging Face’s Clément Delangue on the A.I. Bubble & Nvidia | Observer. https://observer.com/list/clement-delangue-hugging-face-ai-power-list-interview-2026
[4] Clem Delangue: Open Source AI & the Future of Builders. https://www.turingpost.com/p/clem-delangue-hugging-face-ai-builders
[5] Open source AI matters more than ever, according to Hugging Face's Clem Delangue | TechCrunch. https://techcrunch.com/podcast/open-source-ai-matters-more-than-ever-according-to-hugging-faces-clem-delangue
[6] Clément Delangue 的 Halo 比赛帖（HF 两个赛道）. https://x.com/ClementDelangue/status/2126329405093867686
[7] Hugging Face’s CEO Says His P(Doom) Is ‘Close to Zero’ | WIRED. https://www.wired.com/story/wired-world-fair-2026-clement-delangue-hugging-face
[8] Hugging Face CEO Clément Delangue on the AI agent attack and the case for open models. https://cryptobriefing.com/hugging-face-ceo-ai-attack-open-source
[9] Hugging Face's CEO on Open Source AI, Model Routing, and the Future of Competition | a16z. https://a16z.com/podcast/hugging-faces-ceo-on-open-source-ai-model-routing-and-the-future-of-competition
[10] WhiteCircle Halo Competition. https://whitecircle.com/halo/competition

<div class="hexo-wechat-follow-card" style="margin:28px 0 0;padding:16px 18px;border:1px solid #dbe7f3;border-radius:14px;background:#f8fbff;"><a href="weixin://profile/gh_1ab72c968bef" style="font-weight:700;color:#0f5b9f;text-decoration:none;">点这里一键关注『计算机魔术师』</a><p style="margin:8px 0 0;font-size:13px;color:#6f8299;line-height:1.7;">如果浏览器无法直接唤起微信，可在微信内打开公众号主页：<a href="https://mp.weixin.qq.com/mp/profile_ext?action=home&amp;__biz=MzkwNjQyOTUwOA==#wechat_redirect" style="color:#0f5b9f;text-decoration:none;">计算机魔术师</a></p></div>
