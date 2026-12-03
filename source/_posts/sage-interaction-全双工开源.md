---
title: "Sage-Interaction 全双工开源"
date: "2026-12-03 01:07:46"
updated: "2026-12-03 01:41:00"
permalink: "posts/2026/12/03/sage-interaction-全双工开源/"
canonical_url: "https://tobemagic.github.io/ai-magician-blog/posts/2026/12/03/sage-interaction-全双工开源/"
article_id: "83a79e8c-7d3f-4c30-b182-b43b6762e3f3"
description: "OpenBMB 转发并点评上海人工智能实验室 InternLM 团队发布的开源全双工语音视频模型 Sage-Interaction，该模型基于 MiniCPM-o 4.5 构建。OpenBMB 称赞其边说边听、在不打断对话的情况下把复杂任务交给后端模型，是迈向更自然 AI 交互的一步，并向 InternLM 团队致意。"
cover: "https://modelscope-studios.oss-cn-zhangjiakou.aliyuncs.com/aigc/text-to-image/b5af36f0-8933-4ef0-8f3c-3cc83f5e2447.png"
imgTop: false
---

##一、9B 全双工模型做了什么

读完这篇，你能判断 9B 全双工模型离能用还有多远，以及 OpenBMB 点赞说明了什么生态信号；下面先拆架构，再算基准分，最后落到可核验的观察点。

2026 年 11 月 23 日，上海人工智能实验室的 InternLM 团队开源了 Sage-Interaction。它是一个 9B 参数的全双工语音与视频模型：持续接收流式音频和视频，同时生成语音回应，做到边说边听。代码与权重在 GitHub、Hugging Face 和 ModelScope 上开放，采用 Apache 2.0 许可。对端侧多模态的从业者来说，这是第一次有公开权重的小模型把全双工交互做成了可复现的工程。

架构上它站在 OpenBMB 的 MiniCPM-o 4.5 底座上：SigLip2 视觉编码器看画面，Whisper-medium 音频编码器听声音，Qwen3-8B 主干负责理解与生成，基于 CosyVoice2 的语音解码器负责说，整条链路以一秒为块做流式处理。训练侧用了角色扮演智能体在真实场景里生成交互轨迹，并对较密集的音频信号和较稀疏的视频信号设置非对称的监督目标。官方列出的演示场景包括信息检索、定时提醒、旅行规划、科学计算、安全监控和实验室助手。



![9B 模型的前后台分工](https://iili.io/oncZuUJ.png)
> 9B 模型的前后台分工



这一段的关键不在参数量，而在分工：前台管现在，后台管稍后，用户不用等。

##二、边说边听：打断与背景声怎么分

半双工的语音助手像对讲机：你说完，它再答。全双工更像同屋交谈：你随时可以插话，它被打断后会先给出一个 mm-hm 式的短回应，再接着上下文继续，而不是从头再答一遍。FD-Bench 上报告的轮次切换延迟是 1.29 秒，指的就是从你打断到它接住这一段。

更难的是区分背景闲聊与对它说的话。同一个麦克风里，你和同事的闲聊、你对它的问题、环境噪音会混在一起，模型需要判断哪些声音该接、哪些该忽略。团队自己也列了短板：察觉你正在和别人交谈这一点还落后，也就是说它可能把你跟别人的对话误当成对它的提问。这一项不补上，全双工在办公室和家庭场景里就始终差一口气。



![打断时的 1.29 秒路径](https://iili.io/oncZGls.png)
> 打断时的 1.29 秒路径



对做产品的人，这是交互层的一次升级：响应单位从整轮变成半句，打断成本趋近于零。用户不再需要等它说完，也不用担心插话会把它带跑。

##三、慢任务外包：异步管线怎么设计

遇到需要长推理的问题，Sage-Interaction 不会卡住当前对话：它把任务异步发给后端模型，前台继续和你聊，等答案到达再把结果接回当前对话并说出口。模型卡文档写明，部署时后端需要支持三件事：模型列表、对话补全与结构化 JSON 输出。任何能提供这三样能力的 LLM 都可以接进来当后台，前台交互层完全不用改。

这条管线带来两个可核验的数字：Daily Delegation 任务委派 F1 为 80.47，Time Speak 定时应答 F1 为 85.96。前者衡量该发的任务发得出去、不该发的不乱发，后者衡量该说的时候说到。两个分数合起来，说明异步委派不是演示功能，而是有回归指标的工程组件。



![慢任务异步委派流程](https://iili.io/oncZjb2.png)
> 慢任务异步委派流程



设计上的取舍很清楚：前台永远保持低延迟，深度计算全部下沉。代价是答案的新鲜度：后台结果到达前的这段时间，前台只能陪着聊，不能假装知道。这也是它和直接把慢模型放前台的根本区别：宁可慢一步说结果，也不让对话卡死。

##四、FD-Bench 80.73 与 1.29 秒轮次切换

FD-Bench v1.5 是全双工语音交互专项基准。Sage-Interaction 在比较的 8 个模型中平均得分 80.73，排名第一。

三个数值得拆开看。80.73 是相对分：它只在同一批对比模型里有意义，不能直接当准确率读。1.29 秒轮次切换延迟衡量的是被打断后接住对话的速度，这是全双工体验的体感核心。80.47 的委派 F1 说明异步管线整体可用，但距离从不发错任务还有距离。读基准分要记住一点：团队自己公布的落后项（察觉第三方交谈）不在 FD-Bench 里，也就是说这张表测的是说得对不对，没测听得清不清谁在说话。把两个盲区都算上，80.73 的分要打折看。

##五、OpenBMB 点赞的生态含义

11 月 27 日至 28 日，OpenBMB 面壁智能官方账号转发并点评了这个项目。原文大意是：很高兴看到 Sage-Interaction 构建在 MiniCPM-o 4.5 之上，边说话边聆听、并在不打断对话的情况下委派复杂任务，是迈向更自然 AI 交互的一步，并向 InternLM 团队致敬。一条来自底座厂商的公开点赞，在开源社区里分量不轻。

这件事的生态含义有三层。第一层，底座厂商为应用方公开站台：MiniCPM-o 4.5 被第三方团队改造成全双工交互系统并拿到基准第一，等于给底座的能力外溢做了一次公开背书。第二层，端侧多模态的路线得到验证：9B 参数、单卡可跑的规模就能撑起全双工语音加视频交互，说明这条路线不必等超大模型。第三层，开源许可降低了试验门槛：Apache 2.0 的权重意味着任何团队都能在本地复现、魔改这条全双工管线，而不是只能调闭源 API。对想进端侧语音赛道的团队，这是目前能拿到的最好的一份参考实现。

##六、判断：全双工交互的下一步

判断这次发布的位置：全双工交互从演示期进入可用期的临界点已经出现，但还没过。依据是三条。其一，前台的实时性达标，1.29 秒的轮次切换让用户体感成立；其二，异步委派管线有可核验的 F1 数字，工程上站得住；其三，短板是明确的，第三方交谈感知落后，改进路径清晰，没有黑箱。

落到可执行的观察点，盯三个指标。一，后续版本能否把察觉你正在和别人交谈补上，这是全双工进真实办公室和家庭场景的入场券；二，委派 F1 能否从 80.47 往上走，决定后台智能体能不能真正接住长任务；三，1.29 秒的轮次切换在真实噪声环境下是否保持，决定它是实验室指标还是可用指标。若这三点在下一次迭代中都有进展，全双工语音交互应该进入产品化验证阶段，而不是继续停留在论文演示。对读者来说，现在盯住这三个数字，比盯参数规模有用得多。

## 参考文献
- OpenBMB 官方账号点评原帖：https://x.com/OpenBMB/status/2126308118741323853
- IT时代网：OpenBMB 点评 InternLM 全双工模型，底座为 MiniCPM-o 4.5：https://www.itsdw.cn/news/53726.html
- EOGEE：Sage-Interaction 开源，9B 全模态模型支持后台任务委派：https://eogee.com/article/432
- AIHOT 多模态动态：https://aihot.virxact.com/topics/multimodal
- 百度百科：Sage-Interaction 词条：https://baike.baidu.com/en/item/Sage-Interaction/8115847
- OpenBMB 官方文档 MiniCPM-o：https://openbmb.cn/docs/en/guides/minicpm-o

<div class="hexo-wechat-follow-card" style="margin:28px 0 0;padding:16px 18px;border:1px solid #dbe7f3;border-radius:14px;background:#f8fbff;"><a href="weixin://profile/gh_1ab72c968bef" style="font-weight:700;color:#0f5b9f;text-decoration:none;">点这里一键关注『计算机魔术师』</a><p style="margin:8px 0 0;font-size:13px;color:#6f8299;line-height:1.7;">如果浏览器无法直接唤起微信，可在微信内打开公众号主页：<a href="https://mp.weixin.qq.com/mp/profile_ext?action=home&amp;__biz=MzkwNjQyOTUwOA==#wechat_redirect" style="color:#0f5b9f;text-decoration:none;">计算机魔术师</a></p></div>
