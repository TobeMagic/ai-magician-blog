---
title: "Antigravity 实用技巧：在 GEMINI.md 加一句话让模型边干活边汇报"
date: "2026-11-29 05:16:47"
updated: "2026-11-29 07:10:34"
permalink: "posts/2026/11/29/antigravity-实用技巧在-geminimd-加一句话让模型边干活边汇报/"
canonical_url: "https://tobemagic.github.io/ai-magician-blog/posts/2026/11/29/antigravity-实用技巧在-geminimd-加一句话让模型边干活边汇报/"
article_id: "a240ad02-f922-4acf-b091-dc3f823764dd"
description: "卡兹克分享一个 Antigravity 使用技巧，针对模型长时间闷头干活不输出信息的问题，只需在 GEMINI.md 中加一句话，要求动手前说要做什么、有发现、换方向、卡住或连干四五步时再说一句，即可获得类似 Claude 或 Codex 那种实时汇报进度的交互体验。"
cover: "https://modelscope-studios.oss-cn-zhangjiakou.aliyuncs.com/aigc/text-to-image/24365d2d-f6a4-4522-ac12-150cdd5cfcb3.png"
imgTop: false
---

## 第一幕：痛点——闷头两小时，突然给个结论

Google Antigravity 是 Google 基于 VS Code 生态推出的 agent-first IDE，官方定位是“自主编码智能体的任务控制中心”：不逐行写代码，而是编排一组智能体异步执行任务（antigravity.md）。一次请求会触发推理、工具调用、代码运行、文件管理组成的自主循环，任务越长，这个特征越明显（Google AI Studio 文档）。能力上它确实猛，但交互方式是很多人的槽点。

槽点就一句话：模型闷头干活两三个小时，一点信息不输出，最后突然给你一个结论（小黑丸·卡兹克，2026-11-27 精选）。习惯了 Claude Code 或 Codex CLI 的人，习惯了它们没事汇报一下进度的掌控感；Antigravity 默认更像后台静默 worker，干完活才吭声。

背景数据值得放一起看：Antigravity 免费层可用，模型层支持 Gemini 3 Pro/Flash，真正劝退的是网络、稳定性和账号问题，所以实践圈的主流配置是 Antigravity 当主力，CodeX 和 Claude Code 兜底（cnblogs《再见 Cursor》16 个实用技巧，necnoy 2026 对比评测）。计费上按底层 Gemini 模型 token 走 pay-as-you-go，单次请求触发的多轮自主循环 token 消耗不小，文档建议设置预算控制（AI Studio 文档）。在这样的背景下，让主力 worker“边干活边汇报”就成了高频需求。

实践圈的扩展速度也能说明问题。知识猫的万字长文（2026-11-21）把安装汉化、模型省额度、/swarm 蜂群、视频反推、深度长文写作一次跑通，主线就是洗掉“Antigravity 等于免费送 Gemini 3 Pro 的编辑器”这个旧印象。知乎的万字教程同样列了十大使用技巧，其中 Google AI Studio 已经能直接发布网页并送二级域名，Antigravity 的生态边界早就不只是写代码。

## 第二幕：一行提示词——“边做边说”

方法来自科技博主卡兹克的分享：在 GEMINI.md 里加一句话，模型就会边干活边汇报（小黑丸·卡兹克）。原文直接可抄：

干活时边做边说：动手前一句话说要做什么；之后不用每步都说，有发现、换方向、卡住或连干四五步时，再说一句。

这行字把四个汇报触发点定死了。动手前：碰任何东西之前，先用一句话说要做什么，相当于给你一份计划预告。有发现：过程中碰到新信息，比如某个文件有坑，主动提出来。换方向：原路线走不通要换路，先说明再动手。连干四五步：没有发现也没有换向，也每隔四五步给一次心跳，屏幕不会静默两小时。

效果相当于把 Claude Code 或 Codex CLI 那种“没事汇报一下”的交互感移植到 Antigravity 上（小黑丸·卡兹克）。模型没变聪明，变的是说话时机被写进了规则里，长任务从黑盒变成有里程碑。跨工具对比也支持这个写法：Claude Code 读 CLAUDE.md，Antigravity 读 AGENTS.md 或 GEMINI.md，规则是叠加生效、冲突时更具体的目录赢（agentsroom.dev）。

这行字之所以长期有效，是因为 GEMINI.md 属于“每次启动都加载”的上下文文件，写进去的内容就是模型的工作规则，对那个项目之后的每个任务都生效，不是只管当前会话（Google Antigravity CLI 最佳实践）。规则文件太旧时，还可以让 CLI 为项目自动生成，或者让 Antigravity 后台 AI 重建知识库（Google Skills codelab、Developers Forum 用户实践）。

官方的氛围编程教程把新手路径也摆出来了：建一个主项目文件夹、首次运行验证身份，然后一键为项目生成规则文件；斜杠命令里 /plan 被点名为最重要的一个，/browser 调起浏览器子代理，/quit 退出。也就是说，“在 GEMINI.md 里加一行”不是黑魔法，而是官方工作流的一等公民：CLI 最佳实践明确建议把规则文件放在工作区根目录，agent 启动时自动解析并遵守。

## 第三幕：机制——这句话写在哪一层



![GEMINI.md 加载层级](https://iili.io/oBhXNP2.png)
> GEMINI.md 加载层级



Antigravity 的指令体系由两类文件构成（官方 Rules 文档、gcpstudyhub）：目录作用域文件，即工作区根目录或任意子目录里的 AGENTS.md、GEMINI.md，模型启动时自动解析并在给建议前查阅，两条规则冲突时更具体的目录赢；全局与模块化文件，即 ~/.gemini/AGENTS.md、~/.gemini/GEMINI.md、~/.gemini/config/AGENTS.md、~/.gemini/config/GEMINI.md 四个独立全局文件，不需要 frontmatter、常驻生效，以及 ~/.gemini/config/rules/ 目录下的模块化规则，必须带 YAML frontmatter，由 frontmatter 控制激活。

“边做边说”放哪一层，取决于要它管多宽：只管当前项目，写项目根的 GEMINI.md；管所有项目，写全局 ~/.gemini/GEMINI.md。官方最佳实践就按这条原则拆：每条提示都用的指令进 GEMINI.md，需要按需激活的“超能力”写成 Skill（Google AI Developers Forum）。



![rules 三种触发](https://iili.io/oBhhszG.png)
> rules 三种触发



rules/ 目录的模块化规则支持三种激活模式（官方 Rules 文档）：always-on 常驻；glob 匹配到文件模式时自动激活；agent-requested 由智能体需要时才加载。“边做边说”属于“每条提示都适用”的指令，放进不带 frontmatter 的 GEMINI.md 最稳，不用操心激活条件。

一个容易踩的冲突点：Antigravity CLI 和 Gemini CLI 会写同一个 ~/.gemini/GEMINI.md（google-gemini/gemini-cli issue #16058）。两个 CLI 同时用，配置会互相覆盖；通行做法是全局配置保持最小化，项目级规则放仓库里。有用户把目录布局迁到 .agents/，迁移后 GEMINI.md 解析仍然生效（Medium）。AGENTS.md 可以当“通用上下文文件”：Codex、Antigravity、Claude Code 都读它，官方建议只维护一份 AGENTS.md，让其他工具引用它，规则就统一了（agentsroom.dev）。

还有一层知识库实践：Forum 用户按 Gemini 的建议把知识库里的过时信息删掉，让 Antigravity 后台 AI 按需重建，然后观察有没有差别。这和“规则文件太旧”是同一个问题：写进上下文文件的东西不是一次性的，项目结构变了要清理旧规则，不然旧规则会一直引导新任务。

## 第四幕：动手——四步验证清单

第一步：在项目根目录建或改 GEMINI.md，把“边做边说”那行贴进去。如果同时用 Gemini CLI，先看一眼 ~/.gemini/GEMINI.md 的现有内容，避免两边互相覆盖（issue #16058）。

第二步：重要任务先用 /plan 命令让模型出实现计划，看完再开工（Google Codelab）。它和汇报机制是配套的：/plan 是动手前的一次性预告，“边做边说”是过程中的心跳。

第三步：跑一个任务，按四个触发点验收——动手前是否一句话说了要做什么；连干四五步后有没有心跳；走不通时是否先说明再换方向；卡住时是否主动说卡住了，而不是静默空转。模型还是不说，先查 GEMINI.md 有没有被加载：放的对不对目录、是不是被子目录里更具体的规则压过去了（官方 Rules 文档）。

第四步：长期配置建议开 auto 模式，让 shell 命令在沙箱里跑（CLI 最佳实践），模型才敢放开手脚；涉及网页的任务加 /browser 调起浏览器子代理，它可以自己开 Chrome 调试会话（Codelab）；复杂任务用 /swarm 并行编排子智能体（antigravity.md、知识猫 2026-11-21 X 长文）。关键项目保留 CodeX 或 Claude Code 兜底，Antigravity 网络、账号抽风时接得住（cnblogs）。

预算上再补一条：官方文档明说 Antigravity 交互跑的是多轮自主循环、token 消耗大，建议设置预算控制，避免智能体跑飞；免费层项目还有速率限制和使用配额，任务中途撞上限，症状同样是“没输出”。看到长时间静默，先查预算，再查 GEMINI.md。

一句话收束：Antigravity 的沉默不是病，是可配置行为。GEMINI.md 一行字把两小时黑盒变成有里程碑的任务，配上 /plan 和 auto 模式，模型就从交活工具变成会汇报进度的队友。

## 参考文献
1. 小黑丸 AI 情报频道：《Antigravity 实用技巧：在 GEMINI.md 加一句话让模型边干活边汇报》（卡兹克），2026-11-27
2. voidlab：《Antigravity 实用技巧：在 GEMINI.md 加一句话让模型边干活边汇报》
3. cnblogs Java技术栈：《再见 Cursor！玩转 Antigravity 的 16 个实用小技巧》
4. antigravity.md：Master Google's Agentic IDE
5. Google AI Developers Forum：GEMINI.md's, Skills, /doc and what goes where
6. gcpstudyhub：Antigravity Rules, AGENTS.md, GEMINI.md
7. Google AI Studio Docs：Antigravity agent
8. Google Antigravity Docs：CLI best practices 与 Rules
9. Google Codelabs：开始使用氛围编程和 Antigravity CLI
10. google-gemini/gemini-cli issue #16058
11. agentsroom.dev：AGENTS.md: One Context File for Every Coding Agent
12. Medium：Migrating to Antigravity CLI
13. 知识猫 X 帖（2026-11-21）：别再把 Google Antigravity 当编辑器了
14. 知乎：Google Antigravity 使用入门与十大技巧

<div class="hexo-wechat-follow-card" style="margin:28px 0 0;padding:16px 18px;border:1px solid #dbe7f3;border-radius:14px;background:#f8fbff;"><a href="weixin://profile/gh_1ab72c968bef" style="font-weight:700;color:#0f5b9f;text-decoration:none;">点这里一键关注『计算机魔术师』</a><p style="margin:8px 0 0;font-size:13px;color:#6f8299;line-height:1.7;">如果浏览器无法直接唤起微信，可在微信内打开公众号主页：<a href="https://mp.weixin.qq.com/mp/profile_ext?action=home&amp;__biz=MzkwNjQyOTUwOA==#wechat_redirect" style="color:#0f5b9f;text-decoration:none;">计算机魔术师</a></p></div>
