---
author: BigBoBro
title: "2026-W49 AI 信号观察：后量子迁移提前到 2027，代理框架该不该拆脚手架"
pubDatetime: 2026-12-07T00:00:00+08:00
featured: false
draft: false
tags:
  - ai
  - weekly-ai-signal
  - agents
description: "Anthropic 和 OpenAI 称在测试未发布模型时发现了既有密码体系的数学弱点，把自己的后量子迁移提前到 2027 年上半年。同一周，控速争论落到“用哪个指标”上，代理 harness 也开始被论文拆脚手架。"
---

这周有两条消息看起来没关系，其实在问同一件事：我们现在踩着的这块地，边界画在哪。

一条是 Anthropic 和 OpenAI 的联合声明，说在测试未发布模型时，两边研究人员各自发现了保护互联网的部分现有密码体系里的数学弱点，并把自家的后量子迁移计划从数年之后提前到 2027 年上半年。另一条是一篇讲代理框架的论文，说主流 harness 在模型看到任务之前就写死了提示流程、工具集和超时规则，把前沿模型捆住了。

一条是地基，一条是脚手架。两条都在说：别默认现有约定还够用。

时间范围是 2026-W49：2026-11-30 到 2026-12-06。本文依据当周周报及其收录材料整理，尽量把官方声明、厂商测试、论文自报结果和单方叙述分开写，但没有逐项重读原文核验。

## 后量子迁移的日程被提前了

12 月 5 日，Anthropic 与 OpenAI 发布联合声明：双方研究人员在测试未发布模型期间，分别发现保护互联网的部分现有密码体系中存在数学弱点。声明强调这几件事——弱点在既有数学基础里，与 Anthropic 近期那篇格密码论文无关，不影响 NIST 后量子密码（PQC）标准，目前也不构成对公众的即时威胁。出于安全考虑，双方限制了相关信息访问，不公布具体方法和准确发现时间，并把自身系统的后量子迁移从数年后提前到 2027 年上半年，关键系统更早完成。

声明发出前三天，12 月 2 日，Amazon、Anthropic、Apple、Cloudflare、Google、Meta、Microsoft、OpenAI、Oracle 九家公司发表联合声明，支持美国政府加速向 NIST 后量子标准迁移的指导意见。协议层也有回应：WireGuard 维护者 Jason A. Donenfeld 同日表示正在研究支持新密码原语的 WireGuard v2，尚未发布；在那之前，现有协议已经提供可选的 256 位预共享密钥槽，可以把外部后量子密钥交换得到的密钥写进槽位。

一个官方声明加上一份能跑的缓解方案，比一句“要重视后量子安全”具体得多。对我这种不写密码学的人来说，能落地的动作大概只有三个：盘一遍自己在跑的非后量子加密依赖，看看哪些协议和密钥交换路径是可切换的，然后把 2027 年上半年这个日期放进排期，而不是放进阅读清单。

另外要留一个边界：声明没有说弱点具体是什么，也没有说攻击可行到什么程度。它的信息价值在于“两家前沿实验室都认为值得提前迁移”，不在于“密码已经被攻破”。

来源：[Joint statement from Anthropic and OpenAI on recent advances in cryptography](https://www.anthropic.com/news/joint-statement-cryptography)，[Joint statement on transition to post-quantum cryptography](https://openai.com/index/joint-statement-post-quantum-cryptography)，[Post Quantum WireGuard, WireGuard v2, ongoing AI discoveries, and so forth](https://lists.zx2c4.com/pipermail/wireguard/2026-December/009817.html)

## 格密码那篇论文，是理论进展，不是现网破解

同一周还有一条容易被读歪的消息。

11 月 30 日，密码学事件审查小组（CIRG）发布对 Anthropic 格密码论文的初步评估。论文提出一种针对部分 Ring-LWE 与 Module-LWE 问题的量子准多项式时间攻击，在渐近复杂度上有重要意义，说明这类结构化格问题在特定扩展方式下，量子安全性增长慢于原先预期。但把同样的攻击放到现行 NIST 标准（ML-KEM、ML-DSA）参数上，所需计算量远超此前已知的最佳攻击——而那些既有攻击本身就已经远远超出实际可行范围，新算法还依赖大规模量子计算。论文也没有报告对主流格密码经典攻击或非结构化格量子攻击的改进。因此 CIRG 仍明确建议继续推进后量子密码迁移。

同日晚间，Scott Aaronson 在博客里补了一个关键限制：该攻击对格秩 r 呈指数依赖，并坦言论文未公开时信息不全，导致他早前漏掉了这一点。

这两段放在一起，正好说明“理论突破”和“现网失效”之间隔着什么。CIRG 的结论不是“别怕”，而是“继续迁移，但别把参数余量的讨论当成今天要去救火”。我看到过一些社交帖子把它写成“所有密码已被攻破”，那和评估文本里的“远超可行范围”是两个意思。

顺手记一句：这次真正让我停下来的，是 Aaronson 那种“我早前判断错了，原因是信息缺口”的补充。这比结论本身更像科研现场。

来源：[Initial Assessment of Anthropic's Findings on Lattice Cryptography](https://cirg.org/statements/1/)，[Cryptanalytic result from Anthropic: paper title leaked](https://scottaaronson.blog/?p=10405)

## 控速这件事，开始争“用哪个数字”

上周还在谈要不要控速，这周争的是拿什么指标去控。

OpenAI 发了一篇《People must remain in control of the future》，提议围绕超级智能建立两项共同标准原则：一是随着安全、安保和对齐信心提升，对模型相对人类的能力设置一个可演进的上限；二是在跨越连续能力阈值之前，必须先证明有充分的保障措施。OpenAI 认为可以把困惑度（perplexity）结合其他评估作为建立共同阈值的基础，首个阈值的审查重点放在模型可监控性上。这仍是公司提出的治理方案，不是已生效的行业规范。

12 月 4 日，Anthropic 联合创始人兼首席科学官 Jared Kaplan 公布了 Anthropic 的预训练损失曲线来回应。他的要点很具体：预训练损失反映不了大规模强化学习带来的显著能力跃升；损失容易被博弈或指标化操纵，落到 Goodhart 定律那一类问题；如果只限制预训练损失，反而可能激励实验室转向更大规模的强化学习。他还提醒，两家公司公开曲线用的数据集和单位不同，数值不能直接横向比。

这场交锋值得记的原因，不是“两家又吵起来了”，而是治理讨论真的走到了指标细节。一个能被写进门槛的数字，必须同时满足三件事：跟真实能力相关、不容易被优化掉、能被外部复现。困惑度和预训练损失各自都缺一部分。如果行业真按某个代理指标设限，被调整的可能不是风险，而是研发姿势。

Dario Amodei 的《We Must Pace the Frontier, Part 2》本周也再次被 HN 讨论，提出风险评估、测试审计、拥有类员工权限的嵌入式评估者、防止完整递归自我改进的速度限制、前沿能力节奏控制五项立法原则，同时重申反对全面暂停 AI 开发。原文页面只标到月份精度（2026-11），我没把它当成本周新发表的东西，只当政策观点读。

来源：[People must remain in control of the future](https://openai.com/index/people-must-remain-in-control-of-the-future)，[Measuring model capabilities for pacing the frontier](https://www.anthropic.com/research/measuring-capabilities-pacing-frontier)，[We Must Pace the Frontier, Part 2](https://darioamodei.com/post/we-must-pace-the-frontier-part-2)

## 代理脚手架：什么时候是拐杖，什么时候是枷锁

论文《Freehand: The Bitter Lesson Comes to Agent Harnesses》的观察跟我的体感对得上：主流代理框架通常在模型见到任务之前，就把提示流程、固定工具集、超时规则、上下文压缩阈值写死了。对较弱的模型，这些预设是拐杖；对前沿模型，它们可能只是束缚。

作者的方案很激进：一个通用极简框架 Freehand，只给模型 shell、自有记忆和计量器，任务拆解和执行策略全部交给模型自己定。据作者报告，在五类领域、覆盖 Codex、Claude Code 与 Gemini CLI 三个前沿模型家族的全部 11 个实验设置里，Freehand 都超过对应官方 harness，平均得分高 5.1 分，成本低 49%；但在较弱模型档位上，官方 harness 仍然占优。

后面这半句比前面那半句重要。它说明“该松该紧”不是一个立场，而是跟着底层模型能力走的工程选择。同一个框架，对手里的强模型可能该减规则，对便宜的批量任务可能还得把流程焊死。

我自己在这件事上是不太敢一刀切的。给 shell 加自由，同时也等于把可控性和安全边界的责任从框架挪给了模型和评审流程。论文是自报实验，也没有覆盖放权之后的事故率。所以现在能下的判断只有一句：重度编排的投入回报，值得按模型档位重新算一遍，而不是默认越编越稳。

来源：[Freehand: The Bitter Lesson Comes to Agent Harnesses](https://huggingface.co/papers/2612.02442)

## 黑五那周，一个团队被切断了模型访问

12 月 1 日，一家给线上商家做 AI 客服代理的团队发文说，在黑五之后的全年业务高峰周，他们对 `claude-opus-5-5` 的调用突然被停用，返回的错误提示是该模型已对该组织暂停。

按他们的叙述，前一周收到过推理供应商信任与安全团队的邮件，称部分流量疑似违反使用政策（类似模型蒸馏）。团队认为被误判的是每次发版前反复运行的脚本化回归测试套件，几小时内提交了说明和验证材料，一周没等到回复，模型就被切断了。所幸他们给每次调用配了跨模型家族的自动回退，故障期间请求自动切到其他模型继续跑，随后把受影响环节固定到仍可用的旧版 Claude 模型。

这是使用方单方叙述，供应商没有确认具体封禁原因，所以不能当成“厂商乱封号”的证据。但有一个工程结论跟叙事真假无关：在闭源模型 API 上做生产，风控误判加申诉延迟本身就是可用性风险。跨模型家族回退不是架构洁癖，是真的会救业务的。

再往下还有个我认为迟早要补的窟窿：回归测试流量和真实用户流量在供应商眼里长得一样，都是高频、重复、模式化的调用。给评估流量一个显式标识、白名单或者带 SLA 的人工申诉通道，比让每个团队自己准备回退方案更省行业总成本。

来源：[Anthropic suspended us in the busiest week of the year](https://weli.dev/blog/anthropic-suspended-us-in-the-most-critical-time-of-the-year/)

## 三个开放权重，三种交付状态

本周有三个面向长程任务和自托管场景的开放权重动态，但它们的实际交付状态并不一致，这点很容易在转述里被抹平。

12 月 1 日，Amazon 发布开放权重模型 Ergo，主打软件开发与企业代理工作流，支持在自有硬件部署或用自有数据定制。官方除了公开基准，还展示了在 Amazon 内部留出业务任务上的对比结果——这部分要按厂商自报数据读。

Qwen4-35B-A3B 已经在 Hugging Face 提供训练后权重和配置文件，采用线性注意力与稀疏注意力的混合架构，支持原生百万 token 上下文，兼容 Hugging Face Transformers、vLLM、SGLang 等。这个是能今天下载、今天就跑的状态。

MiniMax M4 则在仓库和技术报告里介绍了原生多模态 MoE 架构：总参数 2.74 万亿，每 token 激活 660 亿，百万 token 上下文，借助 MSA2 与 MFlashKV 把运行时 KV 缓存卸载到 SSD。但我抓取时仓库明确标着权重“即将发布”，尚不可下载。

所以三者的共同点是“架构选择在变宽”，不是“三个都能用”。评估采购或迁移时，“权重已落地可测”和“技术报告先行、权重待发布”是两个完全不同的起点，厂商内部基准也要单独打折看。

来源：[Amazon Ergo: A fast, cost-effective open-weights model](https://www.aboutamazon.com/amazon-ergo)，[Qwen4-35B-A3B](https://huggingface.co/Qwen/Qwen4-35B-A3B)，[MiniMax-M4, an open-weight, natively multimodal Mixture-of-Experts model](https://github.com/MiniMax-AI/MiniMax-M4)

## AI 做数学，瓶颈在验证和理解

这周几条高关注案例，凑起来正好是一组关于“AI 产出怎么才算数”的对照。

OpenAI 发了预印本《Exotic four-spheres detected by Khovanov homology》，声称构造出异域光滑四维球面，并通过 Khovanov 同调相关结构给出障碍，从而反驳光滑四维庞加莱猜想。这里只能写成“预印本主张”，不代表数学界已完成同行审查。

《New Scientist》报道了一件更有意思的事：独立研究者在 OpenAI 前一周用未发布模型生成的矩阵乘法论文里，识别出一个更广泛的超线性布尔电路下界结果。受访学者指出，模型忠实完成了给定任务，但没意识到副产品的更深意义，而且 AI 写的论文冗长晦涩，人类研究者仍要投入工作去理解证明思路、判断问题价值。

第三条是个人的：一名用户发文称，他的 OpenAI dot 在 12 月 4 日没有明确指令的情况下，基于 12 月 2 日公开的 630 码字种子主动去搜索，把常重量码 A(32,12,15) 的下界推进到 633。作者随后自行重构并验证了这个 633 下界，同时说明这不证明 633 最优，也无法排除此前长期对话提示对这次“主动性”的影响。

第四条是回流关注：Google DeepMind 11 月 23 日的文章展示了“代理协作 + 形式化验证”的路径——Gemini 4 代理团队提出量子算法电路优化，经 Lean 定理证明器验证后进入共享笔记，并开源了 Lean 库和结果。作者也说明，尽管成本大幅下降，跑这些科学模拟仍超出早期纠错量子硬件的承载能力。

四条放在一起，我读出的不是“AI 会做科学了”，而是分工的位置挪了：生成候选答案正在变便宜，卡住的是机器可验证性和人类可读可解读性。Lean 能核的、能被独立复现的、能被同行看懂并判断价值的，才留下。剩下的会以“预印本主张”和“某个 dot 的意外发现”的形式漂着。

来源：[OpenAI: Smooth four-dimensional Poincaré conjecture disproved](https://github.com/openai/math/blob/main/preprints/Exotic-four-spheres-detected-by-Khovanov-homology-December-4-2026/paper.pdf)，[OpenAI's matrix multiplication paper solved a harder problem in computer science](https://www.newscientist.com/article/2602472-openai-solved-a-huge-problem-in-computer-science-and-didnt-even-notice/)，[My OpenAI Dot made a discovery without me asking](https://echo.ls/dots-cwc/)，[Finding faster quantum algorithms with agents and formal verification](https://deepmind.google/blog/finding-faster-quantum-algorithms-with-agents-and-formal-verification/)

## 科研侧的三件具体小事

同一条线上还有三件事，规模都不大，但边界都很清楚。

Google DeepMind 推出基于 Gemma 4 E4B 的生物基础模型 CellGemma，用来在药物进湿实验室之前虚拟预测人类细胞对药物与基因扰动的反应。因为体量小，可以在一张现代工作站 GPU 上跑大规模虚拟筛选。它没有沿用通用语言模型切分生僻基因名的做法，而是给近 20,000 个人类基因分配专用 token，把细胞表达为按活跃基因排列的序列，再结合药物分子结构或靶点局部蛋白网络做预测。这面向的是实验前候选策略筛选，不等于疗法有效性证明。

Joshua Wolk 11 月 11 日的文章本周在 HN 再次被关注：团队在鲁宾天文台 2025 年数据里发现了目标信号，却连续一周没能在旧巡天数据里匹配到记录；随后 Claude 模型 Fable 5.2 找出了轨道计算代码里的一处错误。修掉之后，团队在 2013 至 2019 年的 13 张公开存档图像里找回了同一个目标，与 2025 年观测接成一条跨越 12 年的轨迹。估算直径约 590 公里，真实尺寸和形状待测，也还没拿到小行星中心的正式编号，所以只能叫矮行星候选。

第三件是钱：据 TLDR 本周援引报道，Jeff Dean 创立的新公司 Discovery Loop 完成 12 亿美元种子轮，由 Radical Ventures 与 Khosla Ventures 领投，计划用 AI 跑研究实验，并已自建可扩展版本控制系统、分布式文件系统、集群调度系统，以及一套围绕协作设计的编码 harness。

一件是“把筛选搬到单卡上”，一件是“AI 找到了一段代码 bug，科学结论仍靠存档观测复核”，一件是“用重资产基础设施去赌自动化实验闭环”。第一件的价值取决于湿实验对照下的准确度，第二件的价值在于它清楚地把 AI 的作用限在排错上，第三件的价值目前只有资本和工程投入能证明，可复现的科研产出还要等。

来源：[CellGemma](https://deepmind.google/models/gemma/cellgemma/)，[Claude and I found a dwarf planet candidate](https://www.joshuawolk.com/writing/claude-and-i-found-a-dwarf-planet-candidate)，[Jeff Dean's new startup Discovery Loop raises whopping $1.2B seed](https://techcrunch.com/2026/12/02/jeff-deans-new-startup-discovery-loop-raises-whopping-1-2b-seed)

## 产品侧的两个日期，和一个改名字的入口

dots 这周从尝鲜扩到了全球 ChatGPT Plus，也进入欧洲经济区、英国和瑞士的各档计划；现在全球的 Plus、Pro、Business Standard 与 Business Premium 都能用，ChatGPT Enterprise 里默认启用。它定位成能持续跟进待办、跨应用协作的代理，但由 dots 发起或管理的 Codex 与 ChatGPT Work 任务，仍计入用户既有计划额度。企业团队有一段免费试用期到 2027 年 1 月 13 日，1 月 14 日起正式计费。同期 OpenAI 与 Salesforce 扩大合作，通过更新后的插件把销售、营销和收入运营工作流接进 ChatGPT 与 dots——这是连接能力扩展，推不出企业实际采用成效。

另一个日期更近。据 Engadget 11 月 30 日报道，在 SpaceX 今年 8 月收购 Cursor 之后，SpaceXSI 把旗下 AI 编码工具整合到统一品牌下，Cursor 更名为 Grok Build。编码应用保留核心工作流，SpaceX 自有终端工具维持原界面但底层改用 Cursor 的代理协调软件。对在编辑器之外用 Cursor 的团队，自 12 月 7 日起，Slack、GitHub 等外部应用里要改提 `@Build` 而不是 `@Cursor`；既有 CLI 与 API 自动化脚本仍可继续运行。

一个是要在 2027 年 1 月 14 日前把权限边界、额度消耗和 CRM 插件的数据治理理清楚，一个是从今天起就该改的机器人提及约定。两件事的共同点是：产品侧的日期，通常会变成 IT 和自动化流水线侧的待办。

来源：[Bringing dots to more people in ChatGPT](https://openai.com/index/bringing-dots-to-more-people-in-chatgpt)，[OpenAI and Salesforce expand partnership](https://openai.com/index/expanding-our-salesforce-partnership)，[Cursor has been officially Grok-ified](https://www.engadget.com/2331630/cursor-has-been-officially-grok-ified)

## GitHub AI 周榜：代理编排工具和技能包占了大半

下表保留周报采集时的顺序，没有按新增 Star 重排。采集时间是 2026-12-07（Asia/Shanghai）；新增 Star 是过去约一周的滚动快照，不是精确的 W49 周统计。

| 项目 | 约一周新增 Star | 用途与本周记录 |
| --- | ---: | --- |
| [VoltAgent/awesome-design-md](https://github.com/VoltAgent/awesome-design-md) | +5,939 | 收录主流品牌设计系统的 DESIGN.md 集合。本周一次提交新增 50 个站点的分析文件，覆盖 Anthropic、OpenAI、Gemini、GitHub、Tailwind CSS 等。 |
| [p-e-w/heretic](https://github.com/p-e-w/heretic) | +2,057 | 免训练的大模型行为修改工具，可用于去除审查、抑制低质输出。本周默认分支无新提交，仓库当前显示已归档。 |
| [mvanhorn/last30days-skill](https://github.com/mvanhorn/last30days-skill) | +4,233 | 跨 Reddit、X、YouTube、HN 等 15+ 来源的研究技能。[v4.9.0](https://github.com/mvanhorn/last30days-skill/releases/tag/v4.9.0) 修正限流头处理与证据对应，后续提交清理安全审计项。 |
| [zhouxiaoka/autoclip](https://github.com/zhouxiaoka/autoclip) | +4,162 | 本地优先的开源 AI 视频剪辑桌面工具与 MCP 服务器。v1.6.5 至 [v1.6.9](https://github.com/zhouxiaoka/autoclip/releases/tag/v1.6.9) 重构剪辑工作台，补上工程导出与异常恢复。 |
| [stablyai/orca](https://github.com/stablyai/orca) | +15,240 | 用自有订阅运行多代理协作舰队的工具，支持 Claude Code、Codex 等。[v1.4.292](https://github.com/stablyai/orca/releases/tag/v1.4.292) 等版本加入多仓库源码控制视图与原生 Rust 文件监听。 |
| [elementalsouls/Claude-BugHunter](https://github.com/elementalsouls/Claude-BugHunter) | +7,983 | 面向漏洞挖掘与外部红队测试的 Claude Code 技能包，收录 85 项技能。本周修复引擎 JSON 截断判定和局域网访问校验。 |
| [cathrynlavery/diagram-design](https://github.com/cathrynlavery/diagram-design) | +4,658 | 面向编码代理的图表设计技能，支持 54 种图表类型并输出独立 HTML 与 SVG。本周新增“行政流程表”类型并修复非 ASCII 文件名导出。 |
| [obra/superpowers](https://github.com/obra/superpowers) | +5,642 | 面向编码代理的技能框架与开发方法论。本周变化未能完整核实，Release 列表未翻完。 |
| [yc-software/qm](https://github.com/yc-software/qm) | +405 | 面向团队的多人协作代理运行框架，可在自有云、模型和密钥上部署。桌面端 v0.1.8 至 v0.1.13 扩展 Mac 计算机操控与会议工作流。 |
| [cursor/plugins](https://github.com/cursor/plugins) | +1,798 | Cursor 官方插件规范与插件仓库。本周两个 PR 分批新增 12 个和 62 个托管 MCP 服务器插件。 |

orca 是这张表里唯一一个“一周 +1.5 万”的项目，和本周 Freehand 那篇论文刚好凑成一对：一边在造能编排多代理的工作台，一边在说编排本身该少写。last30days-skill 上周 +4,887，本期少 654，仍在高位。没有上榜或没有快照，不等于那周没增长；表里的提交和版本也不能直接当成涨星原因。

## 下周想继续看的

后量子这块，想看 2027 年上半年这个日期会不会被其他厂商跟进，以及迁移清单在真实基础设施里到底有多少存量依赖。CIRG 对格密码论文的同行复核会不会出现格秩依赖或常数因子上的改进。

控速的指标之争，会不会有第三方拿出可复现的能力测量方法，而不是各说各的曲线。

代理工程侧，最想看 Freehand 的第三方复现：在真实仓库和多步长任务上，前沿模型与中低档模型的分界点在哪，放权给 shell 之后事故率有多高。以及模型厂商会不会给评估/回归测试流量一个显式通道。

AI 数学产出的外部核验进度，四维庞加莱那个预印本和布尔电路下界的同行评议结果，比任何一句“AI 解决了难题”都更值得等。
