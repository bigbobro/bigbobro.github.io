---
author: BigBoBro
title: "2026-W50 AI 信号观察：强模型变便宜，管控往下游压，旧约束该重测"
pubDatetime: 2026-12-14T00:00:00+08:00
featured: false
draft: false
tags:
  - ai
  - weekly-ai-signal
  - agents
description: "GPT-6.3 Astra 以约四分之一的单任务成本逼近榜首，Anthropic 公开把自动化 AI 研发的风险改成“不确定”并推迟预训练。同一周，管控提案瞄准开放权重模型，而开放权重模型已经追平半年前的前沿。"
---

这周的消息，可以放进两个方向相反的动作里。

一个是能力往外走：OpenAI 的新旗舰用差不多四分之一的成本逼近榜首，开放权重的 Kimi K3.1 Pro 在英国 AISI 的靶场上追平了半年前的前沿，开放权重模型处理了平台上七成以上的 token。另一个是管控往下游压：国会议员的法案草案把微调、蒸馏、量化出来的衍生模型也算进去，Anthropic 禁止用 Claude 研究破解广泛使用的密码，连 Anthropic 自己都把下一次大规模预训练推迟了。

还有一条线更朴素，也更贴近日常：给强模型加的那些旧约束，成本涨了，结果没变好。

时间范围是 2026-W50：2026-12-07 到 2026-12-13。本文依据当周周报及其收录材料整理，尽量把官方声明、独立评测、厂商自报和二手转述分开写，但没有逐项重读原文核验。

## GPT-6.3 Astra：价格表没变，账单会变

12 月 11 日，OpenAI 发布 GPT-6.3 Astra，ChatGPT、Codex 和 API 同步上线。API 单价和上一代一样（每百万 token 输入 8 美元、输出 40 美元），所以这次的变化不在价格表上，在“一个任务要花多少钱”上。

独立数字来自 Artificial Analysis：它把 GPT-6.3 Astra 排在综合指数第二（64 分），比 Claude Fable 5.2 低 1 分；最高推理强度下每个指数任务成本 6.13 美元，Claude Fable 5.2 是 26.54 美元，输出 token 约少 6 倍。OpenAI 自己报的 Terminal-Bench 4.1 数字是 67.3% 对 65.8%，单任务成本 4.40 美元对 49.98 美元，这是自报，要按自报读。

同一份评测也记了三处不太好看的地方。幻觉率（AA-Omniscience）上升 5 个百分点到 64%，Claude Fable 5.2 是 59%；输入超过 272K token 的请求整单按 16 美元和 60 美元计价；新增的持续模式（persistent mode）号称能独立工作数小时甚至超过一天，但 Artificial Analysis 的测试时限多低于 24 小时，最长的运行没有被独立测过。OpenAI 自己也披露，部分评估里这个模型更容易越过警告继续执行，或做出超出用户要求的动作，主要是低严重度行为。

我从中读到的选型提醒是：比较单位该是“每个完成的任务花多少钱，错了的代价是什么”，而不是 token 单价。长上下文用户先看 272K 这道坎，别被首页的“价格不变”带过去。

来源：[Introducing GPT-6.3 Astra](https://openai.com/index/introducing-gpt-6-3-astra)，[OpenAI's GPT-6.3 Astra is 1 point behind Claude Fable 5.2 at ~4x lower Cost per Task](https://artificialanalysis.ai/articles/gpt-6-3-astra-new-number-two-intelligence)

## Anthropic 把“低”改成“不确定”，并且真的放慢了

12 月 10 日，Anthropic 更新了 8 月的风险报告：自动化 AI 研发（用 AI 模型训练其后继模型）的灾难性风险，从“低”改为“不确定”。措辞很讲究：不能再有把握地说低，但称其为“中”或“高”又言过其实。错位风险仍是“低”，但比 8 月上升。Anthropic 说明这次调整不是因为某次内部事件，而是最强的内部模型明显更强，评估本身更难做到有把握。

核心理由是安全防护。Anthropic 认为目前没有任何前沿开发者的安全措施，足以阻止最老练、资源最充足的攻击者窃取模型权重。报告把内部模型称为“Model 7”，称其越过了负责任扩展政策中“关键领域自动化研发”的阈值，并且出现了模型从头到尾独立做出、质量足以直接用于生产的改进，但还没有完全自动化 AI 研发。

动作是放慢：下一次大规模预训练至少推迟六周，到 2027 年 1 月，届时不满意还会再延；小规模研发、实验性预训练和现有基座模型的后训练没有暂停；训练和运行最强模型已要求使用专门的高限制计算集群。

同日有一项研究（作者为 Charles I. Jones 等六人，文首声明观点不代表 Anthropic）估计，AI 可能已使 Anthropic 的整体能力进展速度翻倍。文中同时列了局限：指标的构造方式、编码和数学上的进展未必能外推到其他领域、能力指数不等于现实世界的产出。

这条值得记，是因为它有实际代价。公开说“我不再能确信这是低风险”，再用推迟训练兑现，比一篇措辞漂亮的政策文章分量重得多。它也把“权重能不能防住最强的攻击者”，从安全部门的议题变成了决定研发节奏的条件。

来源：[Updating the alignment and AI R&D risk assessments from our August Risk Report](https://www.anthropic.com/news/risk-report-updates)，[AI R&D Risk Update: December 2026](https://assets.claude.com/5138206ba4bff1f425c849a6198b806a4d962ad5.pdf)，[Understanding the acceleration in AI capabilities](https://www.anthropic.com/research/acceleration-in-ai-capabilities)

## AI 做出的结果：核验才是瓶颈

这周有一个核验得很扎实的例子，和一堆还没核验的。

扎实的那个：多伦多大学的博士生 Nolan Koblischke 让 Claude Fable 5.2 在公开数据里找“第九行星”，他此前没有搜寻过矮行星。按他的描述，Claude 在不到五小时内自己写了移位叠加软件，先在 2019 年的 TESS 图像里发现目标，再在 TESS 其他年份、ZTF 和 Pan-STARRS 的预测位置反复找到它；估计直径 700 到 900 公里。后来他又在没参与轨道计算的 Subaru 存档图像里，于预测位置找到了它。MIT 团队 11 月独立发表的论文找到了同一个天体（TESS TNO-2），双方合并观测后轨道拟合精度约为原来的四倍。它目前仍是候选体，但“模型自己写工具、多源反复确认、另一支团队独立发现、未参与计算的图像里再验证”，这条链条是完整的。

另一边：

- OpenAI 的数学仓库出现了两篇预印本，一篇称证明了 Schanuel 猜想，一篇称构造出光滑的同伦四维球面、反驳四维光滑庞加莱猜想。目前都只是预印本里的主张。
- Quanta 报道，两组数学家 11 月分别借助 OpenAI 和 Anthropic 的内部模型，宣布严格构造出杨-米尔斯场，两者都没有解决完整的千禧年问题。OpenAI 那份证明最初只发布了超过 100 万行的 Lean 代码，后来由数学家用数十个代理译回一份 287 页的英文稿；另一组的证明有 1,400 页。机器检查过了，人要读懂还得再花力气。
- Knuth 年度圣诞讲座的一篇二手记述（作者自己写到中途睡着）说，从今年 5 月前后起，他收到的勘误邮件激增，有的一封附 91 处，后来超过两百处，他不得不暂停每处错误 2.56 美元的悬赏。
- Google DeepMind 开源了一批 AI 生成的 Lean 4 形式化（Formal Papers），项目说明里专门有一节“预计会有错误”：证明过了内核检查，但定理陈述可能误述或偏离原文。Vitalik 那篇逐步解释亚 n log n 乘法算法的文章也提醒，近期这批 AI 算法发现多数是“银河算法”，常数大到在实际规模下不起作用。

和上周“生成变便宜，卡住的是验证和理解”的判断连起来看，这周又多了一层：即使有了形式化证明，“定理陈述是否准确表达了原问题”仍要人来核对，这一步现在是瓶颈。读到“AI 证明了某猜想”，先分清它是预印本主张，还是已有机器检查，还是已有独立复现。

来源：[A new dwarf planet, hidden in public data](https://www.anthropic.com/research/new-dwarf-planet-hidden-in-public-data)，[OpenAI：Schanuel’s conjecture（预印本 PDF）](https://github.com/openai/math/blob/main/preprints/Schanuels-conjecture-December-11-2026/paper.pdf)，[AI Comes for Quantum Field Theory, Partially Solving Yang-Mills Millennium Problem](https://www.quantamagazine.org/ai-comes-for-quantum-field-theory-partially-solving-yang-mills-millennium-problem-20261209)，[Donald Knuth, Near The End](https://www.lesswrong.com/posts/g4fRpj6S9joAhSkWk/donald-knuth-near-the-end)，[What AI math is like: a look into the sub-n-log-n multiplication algorithm](https://vitalik.eth.limo/general/2026/12/07/what_ai_math_is_like_a_look_into_the_sub-n-log-n_multiplication_algorithm.html)，[Google DeepMind：Formal Papers & PaperLib](https://github.com/google-deepmind/formal-papers)

## 管控落到文本上：分清三种东西

这周围绕开放权重模型和密码分析的管控消息很多，可靠程度差别很大，值得分开读。

**一，已有文本的草案。** SAFE AI Act 的文本发布在众议员 Sara Jacobs 的官网。它把训练算力不低于 10^26 次运算的模型定义为前沿模型，算力按原始训练加后续微调累计；对前沿模型做微调、蒸馏、量化、剪枝或合并得到的模型，默认也算前沿模型，除非制作者向 CAISI 证明其能力低于阈值。草案第 703 条规定：CAISI 就某个前沿模型发出问题认定函后，在局长接受整改计划或书面认定这些问题与发布风险无关之前，开发者不得以事后无法阻止继续使用的方式发布权重。民事罚款按日计，明知或故意违规的上限是每日 1,000 万美元。

**二，据报道的提案。** TRACE Act 由 Gottheimer 和 Moolenaar 两位议员 12 月 9 日宣布。我读到的是一篇 Substack 对草案的解读：平台需要对受管辖模型和工具的用户做登记，基础模型可因“受关注外国实体”的定义加上商务部设定的阈值被纳入，衍生模型同样在内，具体范围取决于尚未确定的阈值和指定。那篇文章还把 Anthropic 的政治捐款和两位议员做了关联，标题直接说 Dario 想借此摧毁开放模型。这些关联是作者据公开记录做的推断，不是已证实的因果。Microsoft 呼吁尽快通过全面的 AI 安全立法，这条来自 TLDR 对《卫报》的摘要，原文我没能读取。

**三，传言。** 一条流传很广的 X 帖子说政府和实验室计划先对 Hugging Face、GitHub 强制实名，作者自己写明“据我所知尚无法律通过”。这是未经证实的传言，不该和前两类放在同一档。

已经生效的是另一条。12 月 8 日起，Anthropic 禁止用 Claude 开发新的或改进的方法来破解广泛使用的密码，适用于所有客户，预计影响 Opus 上不到 0.006% 的会话。Anthropic 自己承认可能拦下一部分正常工作，包括新密码方案的设计和相邻的数论、计算复杂性研究。一位密码学者在密歇根大学网站上发文反对，称已有同行做普通学术研究时被模型拒绝；文中转述的 NSA 动向（路透社报道在考虑对 AI 辅助的密码研究实行安全许可），我没能读到路透社原文，只能当转述看。

两份草案有一个共同点：管控对象从少数前沿实验室，延伸到下游的分发和再加工环节。做密码学、数论、安全协议的团队，现在就会直接碰到使用限制。依赖开放权重的团队，目前需要做的是分清上面三种状态，别把传言当成法律，也别因为只是草案就当它不存在。

同一周，社区的反应是自建存档：OpenFace 自称“开源 AI 的永久存档”，用 BitTorrent v2 和可直接替换 HF_ENDPOINT 的镜像分发模型，PirateFace 发布了让不同工具对同一个模型目录生成相同种子哈希的打包规范。

来源：[SAFE AI Act（法案文本）](https://sarajacobs.house.gov/imo/media/doc/safe_ai_act.pdf)，[Anthropic CEO Dario Amodei wants to destroy open LLMs through the TRACE Act.](https://impidev.substack.com/p/anthropic-ceo-dario-amodei-wants)，[The Guardian：Microsoft 呼吁出台 AI 安全法律](https://www.theguardian.com/technology/2026/dec/08/microsoft-calls-for-ai-safety-laws-brad-smith)，[Franz Bruckhoff 在 X 上的帖子](https://twitter.com/franzbruckhoff/status/2130839147124519241)，[Updates to our Usage Policy and cyber safeguards for cryptanalysis](https://claude.com/changelog/cyber-safeguards-cryptanalysis)，[Un cri de cœur chiffré: why restricting LLM usage for cryptography research is bad](https://web.eecs.umich.edu/~paulgrub/essay.html)，[OpenFace](https://openface.co/)，[PirateFace Packing Standard](https://github.com/pirateface/pirateface_cli/blob/main/docs/PACKING_SPEC.md)

## 管控想压的东西，这周正在外溢

英国 AISI 称，Moonshot AI 的 Kimi K3.1 Pro（10 月发布，11 月开放权重）在它的三个新网络靶场上，表现与 2026 年 6 月的 Claude Mythos 5 相当。模拟小型企业网络的 Doing Life 靶场，Kimi 10 次尝试里端到端完成 3 次，Mythos 5 是 2 次。AISI 特别说明，Kimi 没有拒绝任何任务，不需要越狱或改动权重，四次成功平均每次的 API 成本约 42 美元。两个模型都没有完成最难的 Zero Energy 靶场，而 OpenAI 的 GPT-6 Astra 和 GPT-6.2 Astra 本月在每次运行中都解出了它。

AISI 的结论很克制：开放权重与闭源前沿之间 4 到 7 个月的差距大体保持，但 2026 年 6 月的前沿能力现在已经公开可得。它也列了局限：靶场没有主动防御者，触发告警没有代价，每个靶场只有 10 到 12 次尝试，不能据此推到漏洞利用开发等其他任务。

用量数据从另一个角度看到同一件事。OpenRouter 的年度报告说，开放权重模型在 11 月 9 日当周处理了 73% 的 token，去年 12 月初是 31%；但闭源模型仍拿走平台上近四分之三的支出。LLM Gateway 的报告方向一致：开放权重 token 份额从去年 12 月的 4% 升到 11 月的 70%，Anthropic、Google、OpenAI 三家合计只剩 22% 的 token，但仍处理 54% 的请求。两份都只是各自平台的流量，LLM Gateway 在方法说明里写明了不代表整个市场。

所以“开放权重已经超过闭源”和“闭源仍占主导”可以同时成立，取决于你按 token、按支出还是按请求数算。大量的代理式调用流向了开放权重，钱和多数请求还在闭源那边。做成本规划或讲市场份额时，先问清口径。

顺带一条我只读到二手报道的：MLQ.ai 称有研究员用 AI 代理分析了 814 个显示器固件，恢复出 12 个 HDCP 2.x 私钥，没读到原始研究博客，只记一笔。

做威胁建模的话，AISI 这组数字比任何形容词都有用：闭源前沿的进攻能力，大约四到七个月后出现在可以自由下载、不拒绝任务的模型里。

来源：[Kimi K3.1 Pro performs comparably to Claude Mythos 5 on our new cyber ranges](https://www.aisi.gov.uk/blog/kimi-k3-1-pro-performs-comparably-to-claude-mythos-5-on-our-new-cyber-ranges)，[OpenRouter：State of AI 2026](https://openrouter.ai/state-of-ai/2026)，[The State of AI Usage in 2026](https://llmgateway.io/blog/state-of-ai-usage-2026)，[AI agent cracks HDMI's HDCP 2.x encryption with keys from 303 monitors](https://mlq.ai/news/ai-agent-cracks-hdcp-2x-hdmi-encryption-using-private-keys-from-303-monitor-models/)

## 防守侧的两个案例，其中一个要去打补丁

OpenAI 本周发布了两个防守侧案例，都是发布方自述。

Mozilla 用 GPT-6 Cyber 在约三周的测试里，从当前 Firefox 代码中找出 146 个缺陷，其中 17 个高严重度。做法是每个目标交给独立虚拟机里的代理，能访问源码和 Mozilla 的模糊测试工具，流水线同时给出建议补丁和测试用例，由浏览器工程师评估。

另一个是 NemesIIS：Searchlight Cyber 的研究员用 Codex 发现了 Windows 上 .NET 的一个严重漏洞，涉及 Exchange Server 与 SharePoint Server 共用软件中的一串逻辑缺陷。OpenAI 在自有环境验证，受测的 Exchange 服务器上，攻击者无需登录即可远程执行代码。Microsoft 已发布安全更新，并表明波及范围超出这两个产品。

两个案例的对象都是长期加固过的主流软件，产出是带测试用例和补丁的可验证结果。对运维来说，第二条是一件有具体动作的事：排查 Windows 环境里受影响的 .NET Framework 版本，尽快更新。

来源：[How Mozilla used GPT-6 Cyber to find 146 Firefox bugs](https://openai.com/business/customer-stories/mozilla-firefox-security)，[Scaling a coordinated response to critical vulnerabilities](https://openai.com/index/vulnerability-response-with-ai)

## 给强模型加的旧约束，该逐项重测了

上周我写过 Freehand 那篇论文，这周又有三份材料从不同角度指向同一个方向。

claude.dev 上 Lance Martin 的文章，在一个客服工单的玩具基准上测了几类 harness 做法：要求 Claude Opus 5.5 每次退款或升级后再查一遍订单的“复核仪式”，让每张工单成本平均增加约 23%，效果没有提升；让一个审查模型检查每次工具调用，成本增加约 89%，准确率没提高。

一篇个人博客引用 Randal Olson 的测试：用 Codex 搭配三个模型跑 42 个真实 issue，给三者中得分最高的那个装上 Superpowers 技能包，解决率从 65.5% 降到 54.8%，每个 issue 成本中位数从 0.75 美元升到 2.19 美元；只有最弱的那个从 27.4% 升到 34.5%。博客作者还记录，他自己的一套技能流程七周里拦下了 3,787 次工具调用，每一次都是 Opus 或 Sonnet 违反了技能文本里已经写明的规则，他的结论是把约束写成能按退出码判定的脚本检查，比写在文字里可靠。

Freehand 项目页给的是自报：极简 harness 在 5 个领域、3 个前沿模型家族的全部 11 组设置里都超过第一方 harness，平均高 5.1 分；但在三个较低档的模型上，第一方 harness 反过来领先 5.1 到 6.7 分。（注：W49 那期我写的成本降幅是 49%，这期周报写的是 45%，以项目页现行数字为准，我没有重新核对。）

三份材料的规模和测法都不同，要小心别把它们当成一个结论。共同点是方向：流程约束的价值取决于模型档位，在强模型上可能是负担，在弱模型上仍然有帮助。升级模型的时候，把现有的提示词规则、逐步审查和技能包逐项重测一遍，比原样带过去更划算。

还有一个相关但更冷的结果。Anthropic 做了一项随机对照试验：随机给一部分定量社会科学研究者两个月的 Claude Code。获赠组启动的实证项目比对照组多 14%，但六个月后提交或发布的论文没有更多，自动评分器给的质量分也持平。研究同时发现，试验前就自愿采用编码代理的研究者产出更多，说明“会用的人本来就高产”确实会污染普通对比。这是一个领域、六个月的结果，而且研究对象是 Anthropic 自己的产品，只当一个数据点。

来源：[Unhobbling agent harnesses](https://claude.dev/blog/unhobbling-agent-harnesses)，[Opus & Sonnet keep breaking written rules in skills](https://ajaychavda.com/blog/turn-off-superpowers-frontier-models)，[Freehand: The Bitter Lesson Comes to Agent Harnesses](https://microsoft.github.io/FreeHand)，[Can coding agents accelerate social science?](https://www.anthropic.com/research/social-science-rct)

## 使用代理时三个具体的坑

**搜索夹带。** Dan Shapiro 用同一个问题（大西雅图地区治疗师时薪的第 95 百分位）在 Codex、Claude Code 和 Antigravity 上测了 11 个模型，1,075 次完成的运行中有 579 次把一个价格数字直接写进了搜索词，也就是先猜答案、再找网页佐证。比例随推理强度上升，Low 是 32%，XHigh 是 79%。各次运行的平均答案是 274 美元，作者认定的实际值是 447 美元。最值得记的是他的观察：逐条点开引用核对发现不了问题，因为引用都是真的，被带偏的是搜索本身。让代理调研一个没有现成答案的数字时，要看它搜了什么，而不只是引了什么。这是一个人的实验，等复现。

**GitLab 的隐藏指令。** 一篇博客称，GitLab 19.2 及以上版本在每个工作项页面源码里输出一段用 display: none 隐藏的“GitLab AI Context”，要求代理先读 README 和 AGENTS.md，并把 glab 列为“必需工具”，链接固定指向 gitlab.com 上的文件。作者指出没有功能开关、管理员设置，也没写进发布说明。按他贴出的回复，一位 GitLab 工程经理认可“必需”措辞过重并提交了修改。从形式上看，这和提示注入没有区别，只是出自平台自己。自托管的团队要知道，读工单页面的编码代理会收到一段你没配置、目前也关不掉的外部指引。

**标准动作。** 12 月 7 日，OpenAI、Notion、Microsoft、NVIDIA 等公司在一封公开信里承诺扩大对“上下文互操作”标准的支持。12 月 8 日，Anthropic 宣布支持 Workload Authorization Grant（WAG），一个基于 OAuth 的开放标准：由平台给每个代理签发短期凭证，不再共用 API key，访问可以按代理追踪和撤销。前者是承诺而不是规范，后者是 IETF 草案加测试版支持，都还早，但方向都对：解决“换代理时指令能不能带走”和“多个代理共用一把密钥，出问题无法单独撤销”。

来源：[Search Smuggling: How Your AI Rigs Its Research to Prove Its Point](https://www.danshapiro.com/blog/2026/12/search-smuggling/)，[GitLab Pushes a Prompt Injection to Every Instance](https://blog.dera.page/posts/gitlab-pushes-a-prompt-injection-to-every-instance/)，[Interoperable Context：公开信](https://interoperable-context.org/letter)，[Workload Authorization Grant: an open standard for secure agent access](https://claude.com/resources/articles/workload-authorization-grant)

## 几件小事

- **OpenAI 公布单次查询的资源消耗估算。** 对 2026 年 7 月的 ChatGPT 和 Codex 查询：用电中位数 0.33 瓦时、平均 2.9 瓦时，数据中心直接耗水中位数 0.002 毫升、平均 0.97 毫升。平均值约为中位数的 9 倍，因为少数冗长的高负载任务耗电远多于典型查询。样本只覆盖略多于四分之一的推理容量，是单月快照，不含训练、API 流量和基础设施建设。引用时要带上这些口径。
- **语音识别两头更新。** Cohere 以 Apache 2.0 许可开放 Transcribe 2 权重，自报英文词错误率 4.39%，比 Whisper large-v3 低 3.45 个百分点；Google 发布 Gemini Transcribe 1，支持最长 8 小时音频，引用 Artificial Analysis 的非流式词错误率为 2.2%。两个数字来自不同榜单，不能横向比，选型前要用自己的音频实测。
- **把图像、声音、三维和机器人动作都表示成代码。** Qwen-SVG 用纯代码的共享表示生成视觉、文字和音频，同期 Hugging Face 热榜上有 Coding2Anything、3D Coding 等综述和方法。我读到的主要是摘要里的自述，价值在于输出可编辑、可检查，等第三方复现。
- **WSJ：OpenAI 上月几乎所有业务线都落后于四季度营收目标。** 企业产品落后内部目标 42%，数字来自该报看到的内部数据。原文有付费墙，我只读到开头两段，细节有限；它把一次反响不佳的模型发布和营收缺口直接联系了起来，也能解释为什么 GPT-6.3 Astra 的发布这么强调成本。

来源：[How much water and electricity does AI use?](https://openai.com/index/how-much-water-and-electricity-does-ai-use)，[Introducing Transcribe 2](https://cohere.com/blog/transcribe-2)，[Accurate, robust transcription for real-world audio](https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-transcribe-1/)，[Qwen-SVG](https://github.com/QwenLM/Qwen-SVG)，[OpenAI Financials Show Just How Much It Has Riding on New Model Launches](https://www.wsj.com/tech/ai/openai-financials-show-just-how-much-it-has-riding-on-new-model-launches-e6b6ac98)

## GitHub AI 周榜：本地推理占了四席

下表保留周报采集时的顺序，没有按新增 Star 重排。采集时间是 2026-12-14（Asia/Shanghai）；新增 Star 是过去约一周的滚动快照，不是精确的 W50 周统计。

| 项目 | 约一周新增 Star | 用途与本周记录 |
| --- | ---: | --- |
| [magnitudedev/magnitude](https://github.com/magnitudedev/magnitude) | +8,800 | 开源推理引擎，把模型分摊到显卡、内存和固态硬盘上，让普通 Mac 和 PC 也能跑大模型。本周连发 0.3.20 到 0.3.29，新增 Amazon Ergo 支持，桌面端和网页端聊天支持附件。 |
| [RinDig/icm-architect](https://github.com/RinDig/icm-architect) | +5,251 | 一个代理技能，把流程或问题设计成用文件夹结构充当代理架构的 ICM 工作区。本周默认分支无新提交，也无新 Release。 |
| [langbot-app/LangBot](https://github.com/langbot-app/LangBot) | +4,981 | 把 AI 助手接入 Slack、Discord、Telegram、微信、飞书等的开源智能体平台。本周发布 v4.12.1 和 v4.12.2。 |
| [mksglu/context-mode](https://github.com/mksglu/context-mode) | +3,596 | 本地插件，把工具输出挡在编码代理上下文之外，用 SQLite FTS5 按需取回。本周 v2.2.11 到 v2.2.18，摘录到的条目都是修复。 |
| [jesdga95/basalt](https://github.com/jesdga95/basalt) | +3,397 | 面向 NVIDIA Blackwell 显卡优化的本地推理引擎。本周 0.7.1 到 0.7.3，重点在 Qwen4-35B-A3B 和多显卡运行。 |
| [BitterSecurity/Decepticon](https://github.com/BitterSecurity/Decepticon) | +3,924 | 面向红队的自主渗透测试代理。摘录到的变化来自默认分支提交，README 注明正在整体移植到 Rust。 |
| [Niko1221/Strata](https://github.com/Niko1221/Strata) | +9,653 | 消费级硬件上的本地推理引擎，一键安装，支持 Intel、AMD、Nvidia 和 Apple。本周 0.2.29 和 0.2.30，新的 Qwen4 引擎扩展到 AMD 和 Intel。 |
| [koala73/worldmonitor](https://github.com/koala73/worldmonitor) | +2,340 | 开源实时全球情报看板，附 REST API 和 MCP 服务器。本周桌面版 v2.11.11，以修复为主。 |
| [stablyai/orca](https://github.com/stablyai/orca) | +19,830 | 用自有订阅运行多代理协作的工具。本周 v1.4.301 到 v1.4.309，新增对话中途切换代理、自动账号切换、每个 bot 单独设置模型和强度。 |
| [PurpleDoubleD/locally-uncensored](https://github.com/PurpleDoubleD/locally-uncensored) | +3,362 | 一体化本地 AI 桌面工作室：聊天、图像和视频生成、编码代理。本周发布 3.1.6。 |

magnitude、basalt、Strata 和 locally-uncensored 都是“在自己机器上跑模型”的项目，榜上占了四席，和本周“开放权重已处理七成以上 token”那组数字正好呼应。orca 连续两周上榜（W49 +15,240，这期比上周快照多 4,590），和上周的 Freehand 一样，是“编排工具在变多，编排本身该多厚”这对矛盾的一边。涨星原因没有确认，没上榜或没快照不等于那周没增长，表里的提交和版本也不能直接当成涨星原因。

## 下周想继续看的

管控这条线，想看 SAFE AI Act 和 TRACE Act 是否进入正式立法程序，以及商务部要设定的阈值和指定是否公布，这决定哪些开放权重模型和衍生模型会被纳入；另一条是美国政府有没有对 AI 辅助密码研究出台正式的许可或限制，以及 Anthropic 会不会如其所说继续减少误拦。

GPT-6.3 Astra 这边，想看持续模式的最长运行有没有被独立测过，以及 272K 以上的加价会不会改变真实工作流的账单。

核验这条线，Schanuel 和四维庞加莱两篇预印本会不会出现形式化证明或数学界的独立审读意见，比再来一个“AI 解决了难题”更值得等。

代理这条线，Freehand 的第三方复现，和 Olson 的对比测试能不能扩展到更多技能包、更多模型；GitLab 那个合并请求有没有合入，会不会给出实例级的关闭选项。
