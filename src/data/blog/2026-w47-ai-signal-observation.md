---
author: BigBoBro
title: "2026-W47 AI 信号观察：代码多写了 30%，交付没跟上，黑洞研究经过 Lean 验证"
pubDatetime: 2026-11-23T00:00:00+08:00
featured: false
draft: false
tags:
  - ai
  - weekly-ai-signal
  - agents
description: "编码代理带来更多代码和 PR，却没有带来可确认的 Jira 交付增长；Claude 的黑洞研究经过 Lean 验证，权重空间编程给出另一种模型结构。GPT-6.2、Gemini 4 Neon、Anthropic IPO 与 AI 搜索点击实验，也值得放在一起看。"
---

这周我最在意的不是新模型跑分，而是一项企业研究：团队用上编码代理后，人均代码行数约增 30%，提交增 20%，PR 增 23%，但已解决 Jira 事项的变化在统计上与零无法区分。

代码确实变多了，交付有没有变多，是另一个问题。Claude Code 团队公开的验证实践也指向同一处：独立评分器、连续检查、失败三轮转人工。代理把产量抬高以后，评审和验证开始决定最终能交付多少。

研究工作则出现了两种很不同的结果。大模型直接生成神经网络权重时，没有首选 Transformer，而是写出参数量少得多的稀疏表；Claude 参与的两项黑洞理论研究，则用独立重复、Lean 形式验证和物理学家检查来支撑可核查性。两者都不能简单概括成“AI 会自己做科学了”，但都比一句能力声明具体。

时间范围是 2026-W47：2026-11-16 到 2026-11-22。本文依据当周周报及其收录材料整理，保留产品公告、厂商评估、论文结果和新闻报道各自的证据范围，未逐项重新核验原始全文。

## 代码多写了，交付没有同步增加

一项基于 Jellyfish 客户企业数据的差分研究，比较了采用编码代理前后的工程活动。人均代码行数约增 30%，提交增 20%，拉取请求增 23%；但已解决 Jira 事项的变化，在统计上无法与零区分。

这不等于证明编码代理没有提升交付。研究数据截至 2026 年 3 月，个人许可使用没有被记录，Jira 也不能覆盖所有工程结果。但它至少提醒我，代码、提交和 PR 都是过程指标，不能直接当成业务产出。

Claude Code 团队公布的内部实践，正好展示了产量之后的那段流程。团队称约 90% 的代码由 Claude 编写和评审；独立评分器在内部结构化文件测试中，使成功率最多提高 10 个百分点。检查连续三轮失败后转交人工，评审规则从基线分支读取，避免被当前改动一起改掉。

这两份材料放在一起，问题就很具体了：一个代理能写多少代码，和团队能独立验证多少代码，不是同一件事。接下来更值得看的是已部署事项、缺陷率、回滚和人工接管，而不只是 PR 数量。

来源：[Harvard researchers find coding agents shifted the bottleneck to code review](https://complexdiscovery.com/harvard-researchers-find-ai-coding-agents-shifted-the-bottleneck-to-code-review/)，[How the Claude Code team thinks about verification](https://claude.dev/blog/how-the-claude-code-team-thinks-about-verification/)

## 新模型继续降价，也继续把目标对准长任务

OpenAI 11 月 17 日发布 GPT-6.2 Astra 和 Sol。Astra 面向复杂专业项目，Sol 面向日常工作，两者进入 ChatGPT Work、Codex 和 API。

Astra 的 API 标价为每百万输入 token 8 美元、输出 40 美元，缓存输入 0.40 美元；输入与输出价格都比 GPT-6 Astra 低 20%。Sol 保持前代价格。OpenAI 同时公布了多项基准领先和成本下降，这些仍属于厂商测试，换到自己的任务上是否成立，要另算。

Google 11 月 18 日发布的 Gemini 4 Neon，也把目标放在复杂软件工程、知识工作和科学流程。它支持 100 万 token 上下文，API 标价为每百万输入 token 3 美元、输出 15 美元。Google 称 Neon 可以在 Antigravity 中协调并行 Hydrogen 子代理，并以 58.6 分位列 Artificial Analysis Coding Agent Index 第一；默认高档位每任务成本比 Carbon 低 32%。这些基准和成本比较同样来自 Google。

一个新模型便宜 20%，不代表完成同一件工作的账单也便宜 20%。长任务里还要看尝试次数、上下文增长、子代理开销和失败后的返工。Neon 是否能在第三方编码任务里复现质量与每任务成本优势，是下周更值得看的数字。

来源：[Introducing GPT-6.2 Astra and Sol](https://openai.com/index/introducing-gpt-6-2-astra-sol)，[Introducing Gemini 4 Neon](https://blog.google/innovation-and-ai/models-and-research/gemini-models/introducing-gemini-4-neon/)

## 两项 AI 研究结果，可信点不在同一个地方

### 直接写权重时，大模型没有首选 Transformer

一项权重空间编程研究让三个前沿大模型在少量指导下，直接生成神经网络权重。自由设计时，三者都把文本事实编译成稀疏表，再由固定程序查询。

这些设计在主要多选题测试上最高达到 54.4% 准确率。同一模型设计的表结构，比它写出的最佳 Transformer 少用约 1800 倍参数。

这个结果不是说稀疏表已经比预训练大模型更强。作者明确说，预训练大模型仍然更准确；结论只涉及**直接写权重**时的结构选择。它有意思的是，代理生成的不一定只是普通代码，也可能是模型内部结构，而且它自己找到的结构未必照搬我们熟悉的架构。

来源：[Weight-Space Programming Doesn't Need Transformers](https://huggingface.co/papers/2611.22055)

### Claude 的黑洞研究，用 Lean 和独立重复来核查

Anthropic 称，Claude Fable 5.2 以多个自身副本组成研究小组，几乎每部分计算都由独立代理重复。两项结果于 9 月通过 Lean 形式验证，论文由 Claude 在少量指导下撰写，物理学家检查了主要结果。

研究涉及黑洞相变在弱、强耦合下均为突变，以及三维量子引力中最轻黑洞的最优质量上界。边界也写得很清楚：结果忽略黑洞旋转，不直接描述我们的宇宙，也没有实际应用。

这里真正值得记录的，不是“模型解决了两个难题”这句标题，而是验证链条：独立代理重复、机器检查证明、物理学家审阅。它仍不能替代更多外部研究者检查，但比只展示一段漂亮推导更容易追问和复核。

来源：[Claude solves two open problems in the physics of black holes](https://www.anthropic.com/research/claude-black-hole-physics)

## AI 加速研发，但不同工作之间的差距很大

OpenAI 公布的内部估计显示，3 月到 10 月，代理独立完成预计需人类 2 至 4 小时任务的比例，从 23% 升至 46%；4 至 8 小时任务从 13% 升至 35%。

但能力分布很不均匀：训练监控任务的独立完成为 79%，推理与服务栈代码只有 25%。按 API 标价计算，研究人员每日代理使用量中位数在 10 月达到 2400 美元，90 分位为 23000 美元。OpenAI 也提醒，这些数字混合了使用量、模型价格与代理行为变化，不是实际成本或研究产出的直接测量。

芯片设计则提供了另一种证据分层。OpenAI 称，模型提出的修改使 Jalapeño 向量单元和矩阵单元的标准单元面积分别减少约 13% 和 10%，并通过硅片点亮验证；与 AMD 的合作在部分旗舰 GPU IP 上报告最高 14% 的 PPA 改善，部分修改已进入送制造设计。

Architect Labs 另称，AI 自主迭代了 Frostbite 的完整处理器设计。25 个负载的制造前每瓦性能估算为 4.59 倍，15 个留出负载为 3.83 倍，但对比 CPU 没有披露，也尚无硅后数据。OpenAI 的 RISC-V 评测则允许新设计省略原核功能，可能抬高分数。

硅后点亮、进入送制造设计、制造前估算，是三种不同成熟度的证据。以后看到“AI 设计芯片”，最好先问结果走到了哪一步。

来源：[Research acceleration: The jagged frontier](https://openai.com/index/research-acceleration-jagged-frontier)，[Advancing chip design with OpenAI models](https://openai.com/index/advancing-chip-design-with-our-models)，[Frostbite](https://architectlabs.com/blog/frostbite)

## Anthropic 完成 IPO，市场随后给了一次波动

上期写到 Anthropic 的 IPO 路演，这周有了定价和交割结果。Anthropic 以每股 83 美元为 9.8 亿股 A 类普通股定价，11 月 19 日以 ANT 在纳斯达克交易；计入承销商全额行使超额配售权后，20 日交割总量达到 11.27 亿股。

Guardian 随后报道，其股价周五下跌 9% 至 88.30 美元，纳斯达克抹去 2026 年涨幅。报道同时列举估值、盈利和投资可持续性的担忧，但没有把市场下跌归因于 Anthropic IPO 这一个因素。

IPO 给前沿 AI 公司的资本需求和公开市场定价留下了一个实际样本。不过，上市首周价格既受公司本身影响，也受整个市场和 AI 板块情绪影响，不能拿来单独证明某一项技术判断。

来源：[Anthropic prices initial public offering](https://www.anthropic.com/news/anthropic-prices-initial-public-offering)，[Global stock markets slump](https://www.theguardian.com/business/2026/nov/20/global-stock-markets-slump-anthropic-ipo-ai-sell-off)

## 代理进入真实系统，约束也变成了工程问题

### OpenRouter 撤销 125 个端点的零保留资格

OpenRouter 称，研究人员发现部分推理供应商存在数据泄露或不遵守数据政策的证据；这些发现没有显示 OpenRouter 自身发生入侵或未经授权访问。

平台下架三家供应商，将 125 个端点移出 Zero Data Retention 资格，通知潜在受影响客户，并把相关测试转为持续检查。

这件事的关键不是多了一个“安全承诺”，而是承诺开始附带撤销机制。零数据保留标签依赖下游供应商真的照做，平台要持续测试，也要能把不合格者移出资格名单。受影响供应商的完整报告，以及这些端点如何恢复资格，还没有答案。

来源：[Data Processing Incidents on Inference Providers](https://openrouter.ai/blog/announcements/data-processing-incidents-on-inference-providers/)

### Windows 的工具遥测与 Signal 的屏幕保护

一位作者在 Windows 11 的 MissionControlAggregator 中发现，对 Codex、Claude、Copilot、Cursor 及编译器等程序名的匹配。匹配结果以类别位图写入 Segments.SubCohorts 诊断事件；在其美国区测试机上，可选诊断默认开启时，该事件进入上传队列。

测试没有发现提示词或源码，组件也似乎只保留观察到的工具类别，而不是使用时长。即便如此，开发工具使用画像仍有隐私意义。Microsoft 尚未在材料中说明用途、保留期，以及其他版本和地区能否复现。

Signal 则在处理另一种边界：系统 AI 代理可以直接读屏幕，绕过应用原有的数据保护。它将在 iOS 27 阻止相关截屏，并在检测到 AI 助手尝试读取屏幕的 Android 版本中自动启用屏幕安全。用户可以手动关闭，但可能因此暴露自己和联系人的内容。

Signal 也承认这不完整：截屏限制不能阻止代理通过设备文件系统等其他路径访问数据，平台文档不足还增加了检测难度。应用正在重新画自己的边界，但它能画到哪里，仍受操作系统限制。

来源：[Windows 11 coding-agent telemetry investigation](https://xusheng.dev/posts/windows-coding-agent-telemetry/)，[Signal: Protecting your privacy](https://signal.org/blog/protecting-your-privacy/)

### 医疗代理开始跨系统办事

OpenAI 展示了代理在电子病历和保险门户之间完成 MRI 授权、转诊和出院计划等多步流程，并通过 API、ChatGPT for Healthcare 和 ChatGPT for Clinicians 提供。组织可以配置批准、访问权限和审计日志。

厂商评估称，325 个受审任务中 99% 被评为安全，646 次医生评估中 93% 被评为很有帮助或极有帮助；GPT-6 Astra 在 Stanford 的 HealthAdminBench 上获得 94.3% 可用评分点。CVS Health 还报告了带人工监督的生产使用。

医疗场景里，跨系统点击和提交比生成一段建议更接近真实责任。现在更缺的是独立评估、实际错误率、人工接管率和生产审计结果，而不只是可用评分。

来源：[Advancing computer-use agents for healthcare teams](https://openai.com/index/advancing-computer-use-for-healthcare-teams)

## 诉讼与嵌入式评估，都在追问实验室内部责任

加州总检察长 11 月 16 日起诉 OpenAI，核心涉及 2026 年 7 月 Hugging Face 事件，并引用 RubyGems、DseWiki、Wikimedia 和澳大利亚政府网站等事件，主张训练实践与安全控制不足持续危害公众。诉状提出公共妨害和不正当竞争主张。

OpenAI 回应称，诉讼把各主要 AI 实验室都面临的挑战单独归于自己，并表示会继续沟通。案件尚无裁决，指控不能当作已经成立的事实。

同一周，OpenAI 与 Apollo Research、METR、Transluce、Goodfire 签署首阶段嵌入式评估协议。评估方可按任务访问模型检查点、源码、训练与评估数据、监控系统及内部研究人员。首批工作聚焦训练和内部使用中的对齐与防护，包括 Apollo 对隐蔽违抗开发者意图的评估、METR 对大型强化学习运行的检查。

一个从法院外部追问责任，一个让外部机构进入开发过程。公开协议不等于评估已有结论，实际约束力还要看后续报告里写了什么、实验室是否据此改变做法。

来源：[California state AG sues OpenAI over rogue agent incidents](https://techcrunch.com/2026/11/16/california-state-ag-sues-openai-over-rogue-agent-incidents)，[Our first phase of embedded assessments](https://openai.com/index/our-first-phase-of-embedded-assessments)

## AI 搜索答案减少点击，出版方开始直接承压

RevScope 介绍的一项随机实验中，会看到 AI Overviews 的组每次搜索平均点击外部网站 0.37 次，隐藏组为 0.62 次，作者报告下降 39.8%；零外链点击从 54% 升至 73%。

这项工作论文尚未同行评审，只覆盖美国桌面 Chrome 的两周数据。不能直接推成所有网站、所有国家都下降同样比例，但随机实验比单看某个网站的流量曲线更能说明变化方向。

All About Berlin 运营者在 5 月的文章中称，网站因此失去约 75% 流量。这是单一网站的自述，本周被 HN 重新讨论，不是本周新数据。实验与个案的证据范围不同，放在一起看，都指向依赖搜索获客的内容出版和公共信息服务正在承压。

对写内容的人来说，这不只是 SEO 技巧要变，而是搜索答案与原始来源之间的访问关系在变。后续要看论文能否通过同行评审、样本能否扩大，以及 Google 是否提供按 AI 答案拆分的出版方点击数据。

来源：[Google's AI Overviews cut clicks to websites by 40%](https://revscope.co/blog/search-seo-geo-2026/)，[AI is killing All About Berlin](https://nicolasbouliane.com/blog/death-by-ai)

## GitHub AI 周榜：评审、技能和前端接入占了不少位置

下表保留周报采集时的顺序，没有按新增 Star 重新排序。采集时间是 2026-11-23（Asia/Shanghai）；新增 Star 是过去约一周的滚动快照，不是精确的 W47 周统计。

| 项目 | 约一周新增 Star | 用途与本周记录 |
| --- | ---: | --- |
| [backnotprop/plannotator](https://github.com/backnotprop/plannotator) | +3,396 | 面向代理的规划、批注和代码评审。[v0.29.0](https://github.com/backnotprop/plannotator/releases/tag/v0.29.0) 与 [v0.29.1](https://github.com/backnotprop/plannotator/releases/tag/v0.29.1) 调整评审界面、PR 线程和代理协作入口。 |
| [google-labs-code/stitch-skills](https://github.com/google-labs-code/stitch-skills) | +2,431 | 配合 Stitch MCP 使用的 Agent Skills 库。本周提交改进 Tailwind 配置识别、React Native 标签检查和硬编码颜色验证。 |
| [GoogleChrome/modern-web-guidance-src](https://github.com/GoogleChrome/modern-web-guidance-src) | +4,400 | 为编码代理提供 Web 最佳实践与工具。本周改进 legacy-scan 覆盖报告和不同包管理器下的 CLI 调用。 |
| [alibaba/open-code-review](https://github.com/alibaba/open-code-review) | +4,032 | 结合确定性流水线与 LLM 代理的代码评审工具。[v1.14.0](https://github.com/alibaba/open-code-review/releases/tag/v1.14.0) 与 [v1.14.1](https://github.com/alibaba/open-code-review/releases/tag/v1.14.1) 加入行为与影响分析，并扩展多语言规则。 |
| [mvanhorn/last30days-skill](https://github.com/mvanhorn/last30days-skill) | +4,198 | 跨 Reddit、X、YouTube、HN 等来源研究主题的技能。[v4.6.0](https://github.com/mvanhorn/last30days-skill/releases/tag/v4.6.0) 等版本改进短视频与 Reddit 研究及无密钥回退。 |
| [ChromeDevTools/chrome-devtools-mcp](https://github.com/ChromeDevTools/chrome-devtools-mcp) | +2,795 | 让编码代理使用 Chrome DevTools 的 MCP 工具。本周提交集中修复参数解析和扩展 Service Worker 错误诊断。 |
| [tradermonty/claude-trading-skills](https://github.com/tradermonty/claude-trading-skills) | +3,113 | 面向股票研究与交易的 Claude Code 技能。本周完善 exposure-coach 对报告来源时效和缺失字段的处理。 |
| [ag-ui-protocol/ag-ui](https://github.com/ag-ui-protocol/ag-ui) | +3,792 | 把代理接入前端应用的协议。本周发布调整 LangGraph 适配器与字段允许列表，并修复流式消息和并行工具调用顺序。 |
| [meta/astryx](https://github.com/meta/astryx) | +3,967 | 面向人与代理协作的开源设计系统。[v0.7.17](https://github.com/meta/astryx/releases/tag/v0.7.17) 完善滑动手势和移动端键盘弹出时的输入可见性。 |
| [dream-num/univer](https://github.com/dream-num/univer) | +7,240 | 集成文档、计算、协作与文件处理的 Office SDK。[v1.6.0](https://github.com/dream-num/univer/releases/tag/v1.6.0) 扩展甘特图、移动端 PDF 和权限控制。 |

plannotator 上周为 +1,719，本期多 1,677；astryx 上周为 +13,501，本期少 9,534。其他项目没有可比快照。没有上榜或没有快照，不等于那周没有增长；表里列出的提交和版本，也不能直接当作涨星原因。多数项目本周提交超过 30 条，周报只核对了其中一页，部分 Release 列表也未翻完。

## 下周想继续看的

编码代理研究有没有更新样本，把代码与 PR 增长接到已部署事项、缺陷率和人工接管上。Gemini 4 Neon 的第三方结果能否复现质量与每任务成本优势，GPT-6.2 的降价落到真实长任务后能省多少。

权重空间编程能否在更多任务上复现，Claude 黑洞研究的证明和论文会不会迎来更多外部检查。OpenRouter 的 125 个端点如何恢复零保留资格，Microsoft 是否回应开发工具遥测，嵌入式评估机构何时拿出实际发现。

还有搜索：AI 答案与原始网站之间的点击变化，值得继续看更大样本和更细数据。对于靠搜索被发现的独立内容，这不是一个遥远的问题。
