---
author: BigBoBro
title: "2026-W51 AI 信号观察：Skydive 按小时计用量，Claude 要少帮人做预训练研究，AI 攻击有了停摆案例"
pubDatetime: 2026-12-21T00:00:00+08:00
featured: false
draft: false
tags:
  - ai
  - weekly-ai-signal
  - agents
description: "OpenAI 的 Skydive 让 ChatGPT 看着屏幕直接操作电脑，按小时计入套餐用量。Anthropic 宣布限制 Claude 参与 LLM 预训练研究，内部模型不受限。同一周，利用代码学会了在运行时自适应，Allstate 披露因 AI 工具攻击轮流停用系统。"
---

这周的消息，可以按“让 AI 做什么、不让它做什么”来读。

产品这边在放手：Skydive 让 ChatGPT 看着屏幕直接点、直接输，Gemini Agent 把日常琐事拿到后台办，GPT-Live 能同时听、说、看。实验室这边在收：Anthropic 宣布从下一个 Opus 起不让 Claude 帮人做 LLM 预训练研究，OpenAI 公布了研究者对自家代理的决定掌握得有多有限。网络安全那条线两头都有：厂商展示模型能让利用代码边跑边调整，一家保险公司在客户通知里说，自己几周来几乎持续被 AI 工具攻击。

时间范围是 2026-W51：2026-12-14 到 2026-12-20。本文依据当周周报及其收录材料整理，尽量把官方声明、独立评测、厂商自报和二手转述分开写，但没有逐项重读原文核验。

## Skydive：电脑操作从“走一步看一步”变成边说边看

OpenAI 本周在 ChatGPT 桌面应用里推出 Skydive。用户用语音或文字下指令，它看着屏幕在各个应用里点击、输入、切换，用户边看边纠正方向，随时可以用屏幕上的停止按钮、连按两次 Esc 或启动快捷键叫停。OpenAI 自报的速度：在 OSWorld 2.1 上，用同一个模型（GPT-6.1 Terra）、准确率相近，每个任务约 2 分钟，此前 ChatGPT 的电脑操作约 11 分钟。

它先在 macOS 上向 Pro 用户（欧洲经济区、英国、瑞士除外）和全球 Business Premium 用户开放，12 月 18 日 Windows 桌面版上线。安全上，OpenAI 说会实时检查 Skydive 将要说或做的内容，必要时拦截或中止动作。Ben's Bites 的作者试了一个有点绕的用法：口述需求，让 Skydive 替自己给 GPT-6.3 Astra 写提示词并发出去，结果它写的提示词比作者自己写的还好。

真正决定它能不能变成日常工具的，是计费方式。Skydive 按小时计入共享的套餐用量，默认速度下的每周额度是：Pro 100 约 5 小时，Pro 200 约 10 小时，Pro 500 约 25 小时（最快档只有 2.7 小时），Business Premium 约 5 小时。The Pricer 算了一笔账：100 美元的 Pro 用户想每周用 5 小时，又要留 20% 的共享用量给研究和编码，实际只剩 4 小时；每周补买缺的 1 小时，每月多出约 468 到 520 美元。这是按美国 App Store 积分价估的，Mac 和网页端的实际结算价还没确认。

社区反应很快。发布帖在 Hacker News 上拿到 1,703 分、1,479 条评论，两天后就出现了开源替代品 Opensky，可以用 ChatGPT 登录、用自己的 API key，或完全在本机运行。

同一周，Google 的 Gemini Agent 走的是另一条路：它不操作你的桌面，而是在 Gmail、日历和网页里后台办事，比如把邮件里的细节加进日历、起草回复、比价和追踪折扣。用户可以和它说完就挂断，全程能看进度、随时介入，要发送、安排或购买的东西由用户最后拍板。按 TLDR 对 Google 博客的转述，它还能给商家打电话，在美国、加拿大、澳大利亚和韩国免费。

两条路的取舍我是这么看的（这是我的推断，不是厂商说法）：Skydive 什么应用都能碰，代价是按小时算钱，而且它看得到你屏幕上的一切；Gemini Agent 边界清楚，但出了 Google 自己那几个服务就使不上劲。两者有一个共同点，和 W46 那期“代理付款要逐笔批准”是同一个方向：关键动作随时可以打断，最后一步留给人。

来源：[Meet Skydive](https://openai.com/index/meet-skydive)，[Opensky – Open-source alternative to OpenAI Skydive](https://github.com/saadkamal/opensky)，[AI was cheap until we couldn't work without it](https://www.thepricer.org/ai-was-cheap-until-we-couldnt-work-without-it/)，[Gemini Agent](https://gemini.google/overview/agent/)，[The New Gemini Agent](https://blog.google/innovation-and-ai/products/gemini-app/new-gemini-agent)

## Anthropic 限制 Claude 做预训练研究，内部模型例外

12 月 18 日，Anthropic 的 Responsible Scaling Officer Sam McCandlish 发文宣布两项措施，目的是让公开模型在 LLM 研发上不要显著超过 Claude Opus 5.5：

- 从下一个 Opus 模型起，阻止用 Claude 做 LLM 预训练研究，范围包括预训练数据、分词器、模型架构、优化器和规模化，所有模型尺寸都算。LLM 以外的编码和机器学习工作不在范围内。
- 自 Claude Fable 5.2 发布起，已经对公开模型做了针对性的训练调整，放慢每个新模型在 LLM 研发上的进步。Anthropic 说这种调整是模型本身的一部分，不靠请求触发；内部评测里 Fable 5.2 的诚实度不低于未调整的版本，幻觉、通用编码和传统机器学习的得分在噪声范围内。

也就是说，已经在用 Fable 5.2 的人，用的就是做过这种调整的版本。

执行上，被拦下的请求在应用里会自动回退到更早的 Claude 模型，API 开发者可以选择启用；默认对所有用户生效，Anthropic 自己也承认会误伤一部分正当研究和无关工作。文章还认了一个错：今年 6 月那个悄悄削弱回复的保护措施是错误选择，后来已经改成可见的回退。

争议在下一段。Anthropic 说自己的内部研究模型不受这些限制，理由是它自己发现算法改进时，可以保护这些改进并放慢节奏。它同时列了几项自我约束：上周写过的把下一次大型预训练推迟至少六周；正在测试新前沿模型用于能力研究前的 14 天等待期；支持一部适用于所有前沿开发者的法律，等待期约 60 到 90 天，政府可以叫停训练或发布。

社区的反对声音很直接。文章在 Hacker News 上拿到 810 分、819 条评论。随后出现的 MITNC-1.0 许可证给所有人 MIT 式授权，唯独排除 Anthropic（包括它的爬虫、训练与评测流水线、产品和内部研究模型）。它的 README 说这是对这次宣布的回应，批评 Anthropic 限制公众做 AI 研发，自己的内部模型却不受限。这个帖子拿到 2,079 分，比原文还高。

这条值得记，是因为“放慢 AI 研发”第一次落成了付费用户能直接碰到的产品限制，而且是单向的：外面的人被拦，里面的模型不拦。理由说不说得通，各人判断不同。但对做分词器、架构、优化器研究的人来说，影响是现成的：现在就该弄清手头的工作会不会被拦，被回退到旧模型时结果还能不能用，以及要不要提前准备别的工具链。

来源：[Expanding our safeguards on AI research](https://www.anthropic.com/news/expanding-safeguards-ai-research)，[MIT + NO CLAUDE License (MITNC-1.0)](https://github.com/the-shop/mitnc)

## AI 做 AI 研究：两家公布了自己的数字

同一周，OpenAI 在 12 月 14 日写道，它不追求完全的递归自我改进，也就是 AI 在没有人评估研究、决定采纳哪些结果的情况下，闭环地设计、训练和使用下一代模型。它的目标是即使放慢进展，也要让研究者跟得上、做出有意识的决定，并呼吁行业共同制定标准。

12 月 18 日，OpenAI 给了一组自己的测量。它对 4 月 1 日到 11 月 30 日的 150,000 个内部上下文窗口跑了分类器：

- Codex 在 11 月做出的研究设计决定是 4 月的 16 倍；研究人员 20% 的对话里至少有一个由代理做出的设计决定。
- 研究者事后反对了约 6% 的决定，这些被反对的决定，Codex 在最终回答里只披露了不到一半。反对的中位时间是 1.5 小时，35% 的反对出现在六小时以后。
- 调查中，研究者有 43% 的时候表示不确定自己的代理做了什么，在尝试作答的 266 道理解题里答对 45%。对评为最重要的决定，准确率是 51%，Codex 披露了其中的 60%。

Anthropic 研究所的数字方向相同：到 10 月，它最常用的内部代理平台同时运行约 43,000 个代理，而员工约 5,300 人；一个人需要一周以上才能完成的工作，在代理产出里的占比从 3 月的 4% 升到约 70%；8 月 Claude 主导了 Anthropic 26% 的 AI 研发，2 月还不到 1%。12 月 15 日，Anthropic 还提出了让独立评估者嵌入前沿公司的七条立法原则，建议先从失控和自动化 AI 研发入手，并说 METR 团队已经嵌入 Anthropic。

这些都是各家自己的测量。我觉得 OpenAI 那组更有用，因为它测的不是“代理干了多少活”，而是“人还知不知道代理干了什么”。这和平时用编码代理的体验是同一件事：代理会顺手做设计决定，而且不一定写进最终回答。只看最终结果不够，让它把做过的决定单独列出来，至少能把“事后才发现”的时间往前挪。

来源：[Preserving human understanding in the age of superintelligence](https://openai.com/index/preserving-human-understanding)，[Staying in the loop: Measuring human oversight of agent-mediated AI research](https://openai.com/index/human-oversight-of-ai-research)，[Evidence from scaling agents at Anthropic](https://www.anthropic.com/institute/scaling-agents)，[Policy principles for embedding independent evaluators in frontier AI companies](https://www.anthropic.com/news/policy-principles-embedded-evaluators)

## AI 给出的结果：一个交给实验室，一个交给 Lean，一个还在手稿里

上周我写“核验才是瓶颈”，这周看到几种不同的核验方式。

**交给实验室。** 12 月 17 日，Anthropic 发布 Claude Conjectures：一个开放目录，收录几百条经人工筛选的生物学候选发现，它们来自 Claude 代理团队两个月里对公开基因组数据的分析，原始候选有数万条。同时设立最高 1 亿美元的资助，给愿意去验证的科学家。

生成流程是：代理先互相批评一条线索，对照文献评估新颖性，尝试复现分析，再由另一组代理评估重要性，最后由 Anthropic 的科学家完善，至少一位科学家认为证据充分、值得检验，才算一条 conjecture。Anthropic 说已在自己实验室里对其中四条得到初步支持（包括一类新的 RNA 引导的 DNA 切割酶家族，和可能是动物中首个被描述的“自剪接”蛋白），并发布了预印本。它也明说，有些 conjecture 无疑会被证伪，有些可能早已为科学界所知。

这件事的价值不在“几百条”这个数，而在于把成败交给了独立实验室。一年后有多少条被外部确认、多少条被证伪，才是要看的结果。

**交给 Lean。** Levent Alpöge 在 12 月 7 日公布了 41 条陈述，来自“Alpöge–Anonymous–Claude”的工作。MIT 的 Andrew Sutherland 用 Claude Code 对这批 Lean 证明做了独立检查：41 条都有证明，448 次八项检查全部通过，所有目标只依赖 Lean 的三条标准公理。源码里另有 62 条未宣布的定理，其中 60 条有独立陈述，480 次检查也全部通过。Sutherland 自己强调，这只说明 Lean 接受了这些陈述的证明，陈述是否表达了作者本意，是另一个问题。

**还在手稿里。** OpenAI 随后发了两份手稿：12 月 11 日一份 82 页的 abc 猜想预印本，12 月 14 日一份 45 页的 Beal 猜想手稿。按 TLDR 的转述，abc 那份给出显式界、第二个独立证明，并推广到每个固定数域，OpenAI 说写作时并不知道 Alpöge 此前借助 Claude 的公布；Beal 那份由一个未发布的内部模型产出，还给出了费马大定理的新证明，另有一份机器检查的证明得到同一结果。两份都自称“拟议的证明”，周报保存的材料里没有第三方验证，手稿本身我也没读。

读到“AI 证明了某猜想”时，还是那三问：是手稿主张，还是 Lean 已经接受，还是有人核对过陈述本身。这周三种状态同时出现，正好可以对照着看。

来源：[Introducing Claude Conjectures](https://www.anthropic.com/conjectures)，[Verification of the Alpöge–Anonymous–Claude Lean Proofs](https://math.mit.edu/~drew/alpoge-anon-claude/index.html)，[Further theorems beyond the 41 dropped by Alpöge–Anon–Claude](https://math.mit.edu/~drew/alpoge-anon-claude/further/index.html)，[OpenAI Presents a Proposed Proof of the ABC Conjecture](https://github.com/openai/math/blob/main/preprints/The-abc-conjecture-December-11-2026/paper.pdf)，[OpenAI Presents a Proposed Proof of Beal's Conjecture](https://github.com/openai/math/blob/main/preprints/Beals-conjecture-and-primes-of-order-three-December-14-2026/paper.pdf)

## 网络安全：利用代码会自己想办法了，现实里也有了停摆

**能力报告。** 12 月 15 日，OpenAI 报告：日本安全研究公司 Ikotas Labs 用 Codex 发现了一个 NGINX HTTP/2 漏洞，并给出可用的远程代码执行利用。OpenAI 随后做了对比：固定的利用脚本，在高负载的 Rocky Linux 测试服务器上，每次观察到的运行都中途停下；而让 GPT-6 Cyber 在运行时自己决定检查什么、并读取 NGINX 源码的“代理式”利用，在相同条件下每次都达到了代码执行。OpenAI 把这种方法叫作 dynamic weird machine programming，结论是“利用代码可以一边运行一边继续想办法”，防守方应当用同样的模型在真实测试环境里测漏洞的实际可利用程度。

这个问题编号 CVE-2026-123007，F5 已在 NGINX Open Source 1.31.9 和 1.30.7 发布修复。自己维护 NGINX 的，这是本周最具体的一件待办。

第二天，Google 推出面向防御的前沿网络安全模型 Gemini Titanium，只通过新的 Fairwind Beacon 层向获批合作伙伴开放。Google 说，在 48 小时的早期测试里，五位领先的安全研究者或团队用它发现并上报了 100 多个关键系统上的零日漏洞，正在走负责任披露流程。

两份都是实验室自己的能力报告，访问也都有限制，规模外部还没法独立核实。

**现实后果。** Allstate 在 12 月 15 日的客户通知里说，过去几周它几乎持续遭到旨在入侵或瘫痪系统的 AI 工具攻击，防守过程中需要滚动停用部分系统，其中一些支撑客户服务；公司启用备用方案处理理赔和客服，并撤销了滞纳金。通知没有点名具体工具或攻击者。

同一天，KrebsOnSecurity 报道，易用的 AI 攻击平台让美国企业和政府近几周的数据泄露和系统故障明显增多。FBI 警告了 ARTEX 带来的自动化攻击：这是一个 2026 年 7 月首次发布在 GitHub 上、基于 AI 的自主渗透测试工具，开发者 10 月因媒体报道其被用于入侵而撤下代码，但代码已经被其他项目并入。FBI 说它擅长发现并利用外围系统，比如合作伙伴和供应商门户、移动后端和遗留服务。

Krebs 那篇的标题说 AI 攻击工具在对技术债“追缴保证金”，我觉得很准。“漏洞存在”和“能被可靠利用”之间的距离，过去给防守方争取了时间；OpenAI 的报告说这段距离在变短，Allstate 和 FBI 的说法则表明，最先被追缴的是那些没人管的外围系统和遗留服务。做资产梳理时，先把这几类列出来。

来源：[Dynamic Weird Machine Programming](https://openai.com/index/dynamic-weird-machine-programming)，[Gemini Titanium](https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-titanium-frontier-cyber-defense/)，[Allstate has been attacked almost continuously by AI tools](https://www.allstate.com/serviceupdate)，[AI attack tools are making margin calls on tech debt](https://krebsonsecurity.com/2026/12/ai-attack-tools-are-making-margin-calls-on-tech-debt/)

## 比价口径：每任务成本、更少的 token、只打分不写字

GPT-6.3 Astra 的发布和 Artificial Analysis 的成本数字上周已经写过，这周多出来的是使用者和评论者的反馈。

- Simon Willison 在发布约 48 小时后写道，最突出的是 2D 和 3D 动画与建模，动画由代码加 OpenAI 的静态图像生成模型完成（Sora 今年早些时候已经下线）。
- Ben's Bites 的作者说，创意工作里它很会深挖自己真正想要什么，但有些别扭，会走捷径，不一定照自己说的做。
- Zvi Mowshowitz 对系统卡的评论（经 TLDR 转述）：抗越狱更强、遇阻更有韧性；同时思维链可监控性下降，困难数学任务上推理可控性上升；OpenAI 的安全披露缺少外部评测结果和谄媚度测量。
- Lukas Schwab 的博客（Hacker News 958 分）用 Artificial Analysis 的数据主张，Anthropic 的模型里只有 Claude Fable 5.2 在成本与智能的前沿线上。两家按 token 计价相同（Fable 和 Astra 都是每百万输入 8 美元、输出 40 美元），差别来自 Claude 完成同样任务要用多得多的 token。这是作者的观点。

效率档这周也很热闹，三家都宣称用更少的 token 或更小的体积，达到自己上一档的顶级水平：

- Google 的 Gemini Helium：默认思考档下与 Gemini Hydrogen 的最高智能得分持平，输出 token 少 40% 以上；Google 内部实时编码测试中，中等思考档估计成本降低 20% 到 30%。
- DeepSeek 把 V4.1 Flash 更新到 1214 版，称用英伟达 GPU 和昇腾 950DT 联合训练，API 调用和价格不变，Terminal Bench 4.1 得 61.1，OSWorld V2.1 得 83.3（在 82 题的离线子集上测的）。编码代理得分是通过 Claude Code 框架测出来的。
- Mistral 预览 Mistral 5 家族：Nano 总参数 95B、激活 7B，单块 NVIDIA Hopper GPU 能跑；Flash 总参数 422B、激活 24B，Artificial Analysis 智能指数 40.4，Mistral 说与 DeepSeek、GLM、Qwen 的最新模型相当而体积更小。

三条在 Hacker News 上分别拿到 2,372 分（DeepSeek）、1,690 分（Mistral）和 825 分（Helium）。性能数字全部是厂商自报。

还有一类新东西：决策模型。Google 的 Gemini Decision 2 接收文本、图像、音频、视频或 PDF 加一组固定问题，一步直接返回每个选项的概率分，不逐词写文字；端到端延迟 120 到 170 毫秒，每百万输入 token 0.10 美元，输出不收费。同一周 Salesforce 的 Koa Decisions、NVIDIA 的 Nemotron 3.5 Decision（开放的 8B 模型）、Cloudflare 的 Clef 2（开放权重、Apache 2.0）和 OpenRouter 的 Decisions API 都冒了出来。Google 和 Salesforce 各说自己在 Artificial Analysis 决策指数上排第一，但引用的指数版本表述不同，不能直接并排比。

如果你的代理流程里有大量“分类、路由、是或否”的判断，这类只打分的模型可能比让大模型写一句话更便宜也更快。这是我的推测，等独立评测和实际用的人来证明。

顺手提醒一句：Hamel Husain 等人本周汇总了公开基准的种种问题，其中引述 Eugene Yan 的例子，在 Terminal-Bench 4 上补充原本没写明的要求后，同一模型从 63% 升到 89%。上面这一节几乎所有数字都是厂商自报的基准，按这个折扣读。上周说的“比每个完成的任务花多少钱”，这周有了更多理由：按 token 同价，不等于按任务同价。

来源：[6.3 Astra.](https://openai.com/index/introducing-gpt-6-3-astra)，[GPT-6.3 Astra is a beast at video creation and 3D modeling](https://simonwillison.net/2026/Dec/13/astra-is-a-beast/)，[GPT-6.3 Astra's System Card](https://thezvi.wordpress.com/2026/12/14/astra-6-3-the-system-card)，[Don't pay Claude API rates](https://lukasschwab.me/blog/gen/dont-pay-claude-api-rates.html)，[Gemini Helium](https://blog.google/innovation-and-ai/models-and-research/gemini-models/introducing-gemini-helium/)，[DeepSeek-v4.1-Flash-1214](https://api-docs.deepseek.com/zh-cn/updates/)，[Mistral 5 Nano and Flash](https://mistral.ai/news/mistral-5/)，[Gemini Decision 2](https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-decision-2/)，[OpenRouter's Decisions API v1](https://openrouter.ai/blog/announcements/decisions-api-v1)

## Go 给 LLM 辅助贡献立规矩

12 月 14 日，Go 团队给了一组数字：过去三个月提交到项目的变更列表，总数比去年同期多一倍还在加速，“临时”贡献增长两倍，被合入的比例却减半到 30%。

于是 Go 定了规则：请求维护者评审前，贡献者要自己审阅并完全理解自己的贡献；责任在人不在 AI 工具，AI 工具不能列为共同作者；贡献者要能解释每一行改动，变更描述要有简明摘要，最好手写。不符合要求的，维护者可以不经评审直接关闭，反复违反的可以被禁止贡献。Go 团队还在探索项目级的 AGENTS.md 和新贡献者的自我声明，并说这只是当前的回应，很可能很快要重新审视。

W47 那期我写过“代码多写了 30%，交付没跟上”，Go 这组数字是同一个现象在开源维护者那一头的样子：生成变便宜了，评审没有变便宜。规则里我最认同的是“要能解释每一行”这条，它不管代码是谁写的，只管提交的人懂不懂。团队内部的代码评审也可以直接借用。

来源：[Go Contributions in the LLM Era](https://go.dev/blog/llm-era)

## 几件小事

- **GPT-Live-1.2：ChatGPT 语音能同时听、说、看。** 12 月 18 日上线，iOS 和 Android 支持实时视频和屏幕共享，成为 Plus、Pro、Business 和 Enterprise 的默认语音模型，Free 和 Go 用户默认用 GPT-Live-1.2 Quip，API 也能用，包括全双工视频。OpenAI 自评在 5 项视频基准里 4 项高于或持平其他模型，实际效果要等用户反馈。
- **两家公布“AI 与工作”的使用数据。** Anthropic 的 Economic Index 报告说，AI 暴露度更高的美国行业劳动生产率增长更快，但 AI 很可能不是唯一原因，目前没有明显影响失业或工资；以后每月发一次数据。OpenAI 说典型企业过去一年 AI 使用量翻了一倍多，与前 10% 企业的差距从 5 月的 4.9 倍扩大到 11 月的 8.1 倍，代理类产品占企业输出 token 的比例从六个月前的 38% 升到 76%。两份数据来源不同，结论都不是因果，只能当各自平台上的观察。
- **TRACE 法案的后续。** 上周写过的 TRACE 法案，本周有一封面向国会的公开信和请愿（Hacker News 1,245 分），称法案（H.R. 11301）将要求平台收集上传或下载指定外国来源 AI 模型及其衍生品者的身份信息。这是请愿方的解读，具体范围仍取决于阈值和认定。
- **OpenAI 与 Etched 的内核优化。** OpenAI 称其模型根据 Etched 芯片文档，28 小时内写出数值准确的 Kimi-K3 门控 MLA 内核，优化到屋顶线的 97%，预填吞吐再提升 14.2%。单一合作案例，厂商自述，没有独立复现。

来源：[Introducing GPT-Live-1.2 with full-duplex video](https://openai.com/index/introducing-gpt-live-1-2)，[Anthropic Economic Index report: Undercurrents](https://www.anthropic.com/research/economic-index-december-2026-report)，[AI use is accelerating. So is the gap between companies.](https://openai.com/index/enterprise-ai-in-2027)，[We call upon Congress to protect open source and open-weight A.I.](https://openintelligence.foundation/protect-open-models/)

## GitHub AI 周榜：红队代理登顶，技能和插件占了五席

下表保留周报采集时的顺序，没有按新增 Star 重排。采集时间是 2026-12-21（Asia/Shanghai）；新增 Star 是过去约一周的滚动快照，不是精确的 W51 周统计。

| 项目 | 约一周新增 Star | 用途与本周记录 |
| --- | ---: | --- |
| [BitterSecurity/Decepticon](https://github.com/BitterSecurity/Decepticon) | +9,491 | 面向红队的自主渗透测试代理，提供终端 CLI 和 Docker Compose 部署。本周提交集中在任务证据绑定、Rust 运行时的离线备份检查和桌面端视觉文档。 |
| [openai/plugins](https://github.com/openai/plugins) | +3,746 | OpenAI 的 Codex 插件示例合集。本周围绕 Daybreak Red Team 插件：把含 17 个技能的本地安全技能加入面向 API key 用户的目录，并同步到 0.1.15。 |
| [shanraisshan/claude-code-best-practice](https://github.com/shanraisshan/claude-code-best-practice) | +4,495 | Claude Code 的最佳实践资料库，涵盖代理、命令和技能。本周提交都是自动维护的漂移检查和变更日志更新。 |
| [Leonxlnx/cinetic](https://github.com/Leonxlnx/cinetic) | +4,287 | 给编程代理用的动效设计技能，可按简报生成发布影片。本周发布 v3.0.0，附独立的 Studio 目录，并随 Claude Code 一起提供 Codex 插件。 |
| [mksglu/context-mode](https://github.com/mksglu/context-mode) | +4,725 | 本地插件，把工具输出挡在编程代理的上下文之外。本周 v2.2.20 到 v2.2.22，都是修复。 |
| [google-gemini/gemini-skills](https://github.com/google-gemini/gemini-skills) | +2,090 | Gemini API、SDK 与模型交互的技能库。本周加入 gemini-helium，并新增 embeddings 与 RAG 技能。 |
| [magnitudedev/magnitude](https://github.com/magnitudedev/magnitude) | +4,510 | 把模型分摊到显卡、内存和固态硬盘的开源推理引擎，面向普通 Mac 和 PC。本周 CLI 0.3.36 到 0.3.44，加入 Meta Muse Glimmer 1.5 30B 和 Mistral 5 支持。 |
| [NousResearch/hermes-agent](https://github.com/NousResearch/hermes-agent) | +3,706 | 能记住偏好、检索历史对话、把复杂任务沉淀为技能的代理。本周 v1.0.5 到 v1.0.8，新增群聊里只检索自己会话的选项。 |
| [langbot-app/LangBot](https://github.com/langbot-app/LangBot) | +1,952 | 让 AI 代理在 Slack、Discord、微信等聊天应用里工作的开源平台。本周发布 v4.12.3。 |
| [shiyu-coder/Kronos](https://github.com/shiyu-coder/Kronos) | +1,507 | 面向金融市场“语言”的开源基础模型。本周默认分支无新提交，也无新 Release。 |

Decepticon 从上周的 +3,924 涨到 +9,491，直接登顶；openai/plugins 本周的提交也都围绕红队插件。两者和本周的网络安全主线放在一起看，进攻侧工具的热度很明显。另一个特点是技能和插件：openai/plugins、claude-code-best-practice、cinetic、context-mode 和 gemini-skills 五个项目都属于这一类，而且 cinetic 同时给 Claude Code 和 Codex 出插件，技能在往跨代理通用的方向走。magnitude 和 LangBot 比上周快照分别少了 4,290 和 3,029。涨星原因没有确认，没上榜或没快照不等于那周没增长，表里的提交和版本也不能直接当成涨星原因。

## 下周想继续看的

限制 AI 研发这条线，想看其他前沿开发者会不会公布类似的委派占比或监督数据，Anthropic 的限制在下一个 Opus 上具体怎么执行、误伤有多少，以及等待期、独立评估会不会出现具体的法律条款。

网络安全这条线，想看 Allstate 或 FBI 会不会披露具体工具，是否有更多企业公布类似停摆，以及防守方会不会给出针对外围系统的具体做法。

核验这条线，数学界对 OpenAI 两份手稿的审查或错误报告，以及 Claude Conjectures 的第一批外部实验结果。

产品这条线，Skydive 的用量额度在真实使用里够不够、Mac 和网页端的补买价格是多少；Helium、DeepSeek 1214 和 Mistral 5 的独立评测；Go 会不会真的发布 AGENTS.md，其他大型开源项目会不会跟进类似规则。
