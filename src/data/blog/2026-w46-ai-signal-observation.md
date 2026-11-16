---
author: BigBoBro
title: "2026-W46 AI 信号观察：代理付款要逐笔批准，美联航限制订票，研究任务设停止开关"
pubDatetime: 2026-11-16T00:00:00+08:00
featured: false
draft: false
tags:
  - ai
  - weekly-ai-signal
  - agents
description: "ChatGPT 开始让代理代付，但每笔都要用户确认；美联航限制未经授权的个人代理订票。OpenAI 给研究任务加了停止机制，Anthropic 和 Google 则展示了代理在电路设计、代码验证和记忆维护上的进展。"
---

这周，AI 代理离买东西近了一步，也遇到了一道门。

OpenAI 开始让部分美国用户在 dots 里用 ChatGPT Wallet 付款，每笔都要人确认。商家可以在 ChatGPT 里维护资料，也可以给用户提供商家代理。另一边，美联航说要限制未经授权的个人 AI 代理代订机票。能替用户付款，和商家愿不愿意让代理进来，是两回事。

实验室内部也在做边界。OpenAI 描述了一个集中登记和停止研究工作负载的系统，收到停止指令后，最长 35 秒停止模型输出。Google DeepMind 用代理辅助验证 Signal 协议代码；Anthropic 用 Claude 设计了三个电子设备原型。一个检查代码是否满足事先写明的安全性质，一个做出了能工作的实物，能说明的事情不一样。

还有一个上期问题有了回答：Gemini 4 Carbon 已从受限试用扩大到付费开发者和企业。Anthropic 的拟议 IPO 也公布了发行数量和价格区间。

时间范围是 2026-W46：2026-11-09 到 2026-11-15。本文依据当周周报及部分原始公告、论文摘要和报道整理；厂商测量、研究结果与新闻转述各自标明，未逐项重新核验所有材料。

## 代理能付款，商家也能决定让不让它进门

### 先把商家资料和对话接进 ChatGPT

OpenAI 推出测试版 Businesses in ChatGPT。符合条件的商家可以通过 Business Hub 认领资料，更新介绍、产品价格和库存，也能看到被提及次数、网站点击等汇总数据。

符合条件的美国电商和线上服务商还能创建 Business Agent。用户看到商家资料后，可以选择进入商家代理的对话，询问产品差异或服务细节。这个对话会标明商家身份，与用户原来的 ChatGPT 对话分开。OpenAI 说，商家拿不到用户原对话或商家代理的聊天记录；汇总数据也要达到一定互动量才会显示。

这是让商家维护信息和回应问题的入口。代理可以由商家赞助，赞助位置会被标明。如何排序、商家资料是否准确，仍然会影响用户看到什么。

来源：[Introducing Businesses in ChatGPT](https://openai.com/index/introducing-businesses-chatgpt)

### 付款仍然一笔一批

ChatGPT Wallet 起初通过 dots 向美国的 ChatGPT Pro 用户开放，用户需年满 18 岁，并持符合条件的美国发行银行卡。下单前，用户要核对商品、总价和所选卡，再通过 Face ID、指纹等安全验证。

确认后，支付网络提供一组替代真实卡信息的支付 token。OpenAI 说，商家和代理都不会拿到真实卡号，符合条件的交易仍保有原来的银行卡奖励和争议保障。

OpenAI 也写了以后想做的事：用户设定金额、商品类别或时间范围，预先授权代理在范围内购买。那是未来方向，当前仍是逐笔确认。用户能核对付款，不代表代理选的商品一定正确，或者每个网站都会接受它的访问。

来源：[Introducing ChatGPT Wallet](https://openai.com/index/introducing-chatgpt-wallet)

### 美联航要限制未经授权的个人代理订票

CBS 报道，美联航正在更新订票和出票政策，限制未经授权的第三方个人 AI 代理通过航空公司自己的数字平台，以及旅行代理和聚合渠道代订机票。

美联航提到的理由包括账户凭证和付款信息的安全，以及代理可能造成意外购买、账户变更或使用里程；它还提到值机时旅客须确认某些行李安全事项。CBS 引述的分析人士认为，航司也希望保留对订票流程的控制。传统航班聚合渠道仍可展示美联航票价，这不是说所有旅行中介或所有自动化都被禁止。

把这几条放在一起看，代理买东西需要用户授权、支付网络和商家各自放行。Wallet 解决的是付款时的一部分问题，能不能进入具体服务，还要看对方的规则。美联航会如何执行，以及是否出现授权合作渠道，报道里还没有说清楚。

来源：[United Airlines bans AI agents from booking flights on behalf of travelers (CBS)](https://www.cbsnews.com/news/united-airlines-bans-ai-agents-booking-flights/)，[United moves to block AI agents (CNBC)](https://www.cnbc.com/2026/11/11/united-airlines-ai-agents.html)

## OpenAI 给研究任务装了一个停止开关

上期写过 OpenAI 扩展内部模型失准监控。这周它介绍了 Control Room：一个在研究基础设施中登记工作负载、并在需要时停止模型输出的集中系统。

研究任务启动时登记 `job_id`，后续推理请求带上这个编号。推理引擎在提供模型输出之前，向 Control Room 检查任务是否仍获准运行。人或监控系统决定停止任务后，Control Room 把对应编号标为停止；下一次授权检查被拒绝，引擎不再提供输出。

OpenAI 说，从 Control Room 收到停止指令到模型无法继续产生输出，最长是 35 秒。延迟来自推理授权的缓存层。Control Room 自身故障时，推理请求会被拒绝；公告说这一故障关闭机制已覆盖全部前沿模型研究任务，其余研究任务正在推广。研究任务的进程本身可能仍在运行，其他获准任务可以继续使用同一个推理引擎。

35 秒是**决定停止之后**的时间，不包括发现问题和作出决定所用的时间，也不是说所有进程、工具或外部操作都会在 35 秒内回滚。这套描述针对 OpenAI 的研究基础设施；公司说面向外部的模型服务有自己的停用能力。

这比一句“我们可以关掉模型”具体得多。接下来值得看的是，监控什么时候发出警报、谁决定停，以及停止输出之后，已经发出的工具调用如何处理。

来源：[Control Room: A central system to track and stop model workloads](https://openai.com/index/control-room)

## 代理记忆：能整理，也会记错

Anthropic 11 月 6 日的一篇文章这周再次被几份简报引用。它把会话之间整理记忆的过程叫作 dreaming：代理回看记录，修正笔记、合并重复信息，也可以建立带链接的 wiki，供以后的任务查找。

一个例子来自 Claude 玩 Pokémon。代理之前把位置记错，之后沿着错误记忆反复往回走。Anthropic 让它在会话间拿笔记对照原始记录，修正位置后，另一次运行通过了原来的障碍。这是一个具体例子，不能单独证明所有记忆系统都能自行纠错。

另一个实验用了一份约 35 万个文件的内部文档集合和 25 个问题。随着建立 wiki 的会话从 2 次增加到 128 次，只使用 wiki 的评分从 13% 升到 48%；同时使用 wiki 和搜索时从 54% 升到 61%，只用搜索的结果是 53%。这些都是 Anthropic 在该数据集上的测量。它也发现，另一个任务里的 wiki 比原始文档还大，未起到摘要的作用。

这周的一篇论文 WikiTrace 试图处理类似问题：给提炼出来的经验保留原始任务轨迹和结果说明。新任务遇到信息不全或互相冲突的经验时，代理可以回去看依据。作者说，它在五个代理基准上减少了错误记忆带来的性能退化；我目前读到的是论文摘要，还没有独立复现。

两者的共同点是给记忆留一条回到原文的路。笔记写得顺，不代表它今天仍然成立；维护记忆本身也要花算力，什么时候重查、哪些内容值得重查，仍是个实际问题。

来源：[The components of agent memory](https://www.anthropic.com/research/components-of-agent-memory)，[Don't Just Trust Your Memory: Evidence-Linked Memory Reduces Memory-Induced Degradation in LLM Agents](https://huggingface.co/papers/2611.14320)

## 一个验证代码，一个做出电路板

### AlphaProof Code：先写清要证明什么

Google DeepMind 介绍了 AlphaProof Code，一个用于形式化验证的多模型代理框架。研究人员和模型一起把 Signal 协议的安全目标写成形式化规格，由人类专家审核；代理生成证明，再由 Lean 进行机器检查。

DeepMind 说，这次检查的是 Signal 协议核心密码代码的实现，包括编译后的代码是否满足选定的安全性质，而不只是检查协议设计。作为测试，团队把两个已经修复过的真实缺陷重新放进隔离版本，系统分别生成了该版本不安全的机器检查证明。DeepMind 称整个验证用了四周，并公开了验证材料和技术论文。

证明有边界：它针对的是专家选定的性质和所覆盖的代码，不能直接推成 Signal 的所有代码都没有漏洞。四周也是团队自己报告的结果，换一个项目需要多少人工和算力，还得看后续复现。

来源：[Introducing AlphaProof Code](https://deepmind.google/blog/introducing-alphaproof-code/)

### Claude 做了三个原型，另一篇论文只测布线

Anthropic 和电路板公司 Diode 让 Claude Fable 5.2 设计了 USB 扬声电话、语音助手中枢和掌上虚拟宠物。按 Anthropic 的描述，Claude 从需求出发设计电路、布线、外壳和固件，再由 Diode 工程师制造和测试；三个原型都在没有修正电路的情况下工作。

它们仍是早期原型，没有完成电气验证、天线调试、散热测试或商业认证，也没有为量产设计。Claude 没有直接连接制造设备和测试仪器，实物由工程师完成。

另一篇 PCBRouteAgent 论文做的是更窄的事：根据电路板图像和结构化电气、几何信息规划布线，再让 KiCad 的原生路由引擎执行。作者用 Claude Opus 5.5 在 247 块合成及真实电路板的四个测试子集上评估，完整接通全部线路且没有错误级设计规则违例的通过率分别为 100%、94.9%、100% 和 40%。40% 的子集包含 10 块大板，6 块没有完全布通。这是论文作者报告的结果，不能拿来当作完整设备设计的成功率。

前者给出了能拿在手里的原型，后者把一个工程环节拆出来测。40% 的那个子集也提醒我，看到“能布好板”之后，还得问是哪种板、哪些约束，以及失败后人要接手多少。

来源：[Testing Claude on real-world electronics design](https://www.anthropic.com/research/claude-electronics-design)，[PCBRouteAgent: How Close Are LLM Agents to Becoming PCB Routing Engineers?](https://arxiv.org/html/2611.08175)

## 新模型和工作界面，先看谁能用

### Fable 和 Mythos 5.2：同一个底层模型，不同访问条件

Anthropic 发布 Claude Fable 5.2 和 Mythos 5.2。公司说两者底层是同一个模型，Fable 带有网络安全和生物安全防护，面向所有用户；从事有益网络安全或生物医学研究的机构可以申请验证后使用 Mythos。

两者常规 API 标价均为每百万输入 token 8 美元、输出 40 美元。可选快速模式分别为 16 美元和 80 美元，Anthropic 称生成速度最多提高到 2.5 倍。公司还称新版本在编码、推理和视觉任务上有提升；效果仍要按自己的工作负载看。

来源：[Introducing Claude Fable 5.2 and Claude Mythos 5.2](https://www.anthropic.com/claude-fable-and-mythos-5-2)

### Carbon 开放，Hydrogen 和它在任务中交接

W44 写过，Gemini 4 Carbon 刚发布时只先给 Fairwind 计划里的部分网络安全防御者。这周 Google 宣布，Carbon 已通过 Google AI Studio API 和 Gemini for business 面向付费开发者及企业开放，并开始向 Google AI Ultra 用户推出。公告里的 API 初始价格是每百万输入 token 2 美元、输出 10 美元。

Google 同时推出面向快速编码和代理任务的 Gemini 4 Hydrogen，以及 Antigravity 的 Orchestrator。Google 举的例子是：Carbon 先只读检查依赖、处理歧义和做计划，Hydrogen 接手编辑和测试；碰到困难后再交回 Carbon 调整计划。

Google 称，在一项 Terminal-Bench 测试中，这种协作的任务成功率接近 Carbon，平均少用 24% 的额度，完成速度快 19%。数字来自 Google 自己的测试，而且两篇官方文章对基准版本的写法不一致：Google 模型公告写 4.0，Antigravity 的文章写 4.1。暂时还不能确定具体是哪一版。

使用范围也要分开看：Antigravity 中 Orchestrator 的 Carbon 和 Argon 选项向 Ultra 用户推出，付费 Pro 用户先得到 Argon 选项；企业可通过 Gemini for business 使用。动态交接有意思，但实际能省多少，要用自己的任务、额度和失败率比较。

来源：[Gemini 4 Carbon is now available](https://blog.google/innovation-and-ai/models-and-research/gemini-models/gemini-4-carbon-now-available)，[Introducing Gemini 4 Hydrogen](https://blog.google/innovation-and-ai/models-and-research/gemini-models/introducing-gemini-4-hydrogen/)，[Gemini 4 Hydrogen and Orchestrator](https://antigravity.google/blog/gemini-4-hydrogen-in-google-antigravity/)

### Gemini Decisions API：让模型给选项打分

Google 还推出 Gemini Decisions API，由 Gemini Decision 1 处理有限选项判断。同一份多模态输入最长 256K token，一次最多可以带 1,000 个是非、选择或评分问题，返回概率或置信度，供模型路由、内容评分和策略检查等任务使用。

Google 说，它不逐 token 生成文字，而是在一次前向计算中给候选项打分；公告价格是每百万输入 token 0.10 美元，不收输出 token 费用。延迟、价格和效果都是公告口径。返回了置信度，也还要在自己的数据上检查校准和误判，不能把分数直接当成事实。

来源：[Gemini Decisions API](https://blog.google/innovation-and-ai/technology/developers-tools/gemini-decisions-api/)

### Claude 的表格、白板和看板

Anthropic 推出 Claude Sheets、Whiteboards 和 Data，让团队与 Claude 协作制作表格、白板和数据看板；交互式连接器也可以把 Adobe、Atlassian 等合作应用嵌入 Claude。Salesforce 和 Workday 插件标为 beta。

Claude Meetings 在公告里是“即将推出”，不在这次已经上线的项目里。看起来各家都在把产物和外部应用接进对话，真正省不省事，还要看具体数据连接、权限和协作方式。

来源：[More ways to work with Claude: Sheets, Whiteboards, and Interactive Connectors](https://claude.com/resources/articles/more-ways-to-work-with-claude-sheets-whiteboards-and-interactive-connectors)

## IPO 路演开始，高盛收紧编码代理的使用岗位

上期写 Anthropic 的修订版 S-1，当时收录的材料还没有发行股数和价格区间。11 月 10 日，Anthropic 宣布启动拟议 IPO 路演，计划发行及出售合计 8.25 亿股 A 类普通股，拟议价格为每股 70 至 78 美元，并申请以 ANT 在纳斯达克上市。

其中约 8.01 亿股由公司发行，约 2,365 万股由现有股东出售；公司不会收到现有股东出售部分的款项。公告当时说注册声明尚未生效，因此这些是拟议安排，不能当作已经完成的发行或最终定价。

另一边，The State of AI 转述彭博报道说，高盛更新内部指引，把 Claude Code 和 GitHub 等编码工具主要留给工程师，以及部分横跨交易、量化研究和工程的 strats；多数交易员和银行业务人员失去权限。报道称调整与生产力及风险审查有关，高盛内部的多模型 AI 助手仍可使用。

这不是说高盛停用了所有 AI。对组织来说，让员工能写出一个工具和让这个工具能安全处理客户数据，是两个不同的决定。报道没有给出完整的内部规则或受影响岗位的替代流程。

来源：[Anthropic launches roadshow for proposed initial public offering](https://www.anthropic.com/news/roadshow-launch)，[Goldman Sachs Is Pulling Claude Code From Its Bankers and Traders (The State of AI)](https://www.thestateofai.com/news/goldman-sachs-claude-code-traders-bankers)

## 一次玛雅遗址的重新发现

一名个人研究者说，他用多个 AI 代理分析公开激光雷达数据，找到了墨西哥官方登记中没有的一处玛雅遗址。11 月 11 日他补充：这处遗址已经在 2025 年的论文中被考古学家绘制过，所以是重新发现。

代理帮他筛查资料，文献检索也漏掉了关键的一篇。这个例子值得记下来，尤其是看到“AI 发现了什么”时，先看看别人是不是已经发现过。

来源：[My AI Agents (Re)discovered a Maya Site in 72 Hours](https://pietromiotti.com/latest/maya-site)

## GitHub AI 周榜：本期材料列出 8 个项目

下表保留周报采集时的顺序，没有按新增 Star 重新排序。采集时间是 2026-11-16（Asia/Shanghai）；新增 Star 是过去约一周的滚动快照，不是精确的 W46 周统计。本期周报的栏目名写着 Top 10，但实际列出 8 个项目，原始榜单上下文也只有这 8 个。

| 项目 | 约一周新增 Star | 用途与本周记录 |
| --- | ---: | --- |
| [meta/astryx](https://github.com/meta/astryx) | +13,501 | 面向人与代理协作的开源设计系统。[v0.7.16](https://github.com/meta/astryx/releases/tag/v0.7.16) 为实验性媒体播放器补充控件名称和时间提示的英文文案。本周提交只核对了一页，Release 列表未翻完。 |
| [anthropics/skills](https://github.com/anthropics/skills) | +6,077 | Anthropic 的 Agent Skills 仓库。[提交 1780c5e](https://github.com/anthropics/skills/commit/1780c5e5a552fd4d1c9d6a7b0cab26b0c2bef064) 更新了文档、演示文稿、电子表格和 PDF 技能。 |
| [backnotprop/plannotator](https://github.com/backnotprop/plannotator) | +1,719 | 与编码代理协作计划、批注和审查代码。[v0.28.64](https://github.com/backnotprop/plannotator/releases/tag/v0.28.64) 和 [v0.28.65](https://github.com/backnotprop/plannotator/releases/tag/v0.28.65) 等版本调整了安装包和代理协作界面。本周提交只核对了一页，Release 列表未翻完。 |
| [vercel-labs/agent-browser](https://github.com/vercel-labs/agent-browser) | +4,217 | 供代理调用的浏览器自动化工具。[v0.42.0](https://github.com/vercel-labs/agent-browser/releases/tag/v0.42.0) 和 [v0.43.0](https://github.com/vercel-labs/agent-browser/releases/tag/v0.43.0) 增加实验性的任务录制与重放等功能；Release 列表未翻完。 |
| [ZhuLinsen/daily_stock_analysis](https://github.com/ZhuLinsen/daily_stock_analysis) | +4,548 | 多市场股票分析与信息看板。[v3.34.0](https://github.com/ZhuLinsen/daily_stock_analysis/releases/tag/v3.34.0) 增加可选 API 安全中间件和轨迹评估诊断，也修复了若干问题；Release 列表未翻完。 |
| [milind-soni/OpenMausBot](https://github.com/milind-soni/OpenMausBot) | +5,463 | 可供机器人使用虚拟机的代理工具。[v0.1.153](https://github.com/milind-soni/OpenMausBot/releases/tag/v0.1.153) 增加可拆分并行任务的 Burst 模式，[v0.1.158](https://github.com/milind-soni/OpenMausBot/releases/tag/v0.1.158) 支持撤销机器人修改的设置。本周提交只核对了一页，Release 列表未翻完。 |
| [google/elephant-goldfish-model](https://github.com/google/elephant-goldfish-model) | +5,060 | 代理辅助软件设计与审查插件。[提交 964a4f1](https://github.com/google/elephant-goldfish-model/commit/964a4f1ecd333961375c35cb37ed09364dab5e4e) 增加实验性的 Windsurf 适配器；本周提交只核对了一页。 |
| [addyosmani/agent-skills](https://github.com/addyosmani/agent-skills) | +3,889 | AI 编码代理的工程实践技能集合。[0.6.16](https://github.com/addyosmani/agent-skills/releases/tag/0.6.16) 支持已交付规格通过增量规格继续演进；Release 列表未翻完。 |

有可比快照的项目里，anthropics/skills 上周为 +3,169，本期多 2,908；agent-browser 上周为 +2,190，本期多 2,027；OpenMausBot 上周为 +7,621，本期少 2,158。没有上榜或没有快照，不等于那周没有增长。表里列出的提交和版本，也不能直接当作涨星原因。

## 下周想继续看的

ChatGPT Wallet 会接入哪些商家，美联航如何执行个人代理限制；Control Room 停止模型输出之后，已有工具调用怎么处理。Gemini Orchestrator 的两篇公告会不会统一基准版本，有没有人按实际项目比较交接成本。AlphaProof Code 的证明材料和 PCBRouteAgent 的布线结果能否独立复现，电子原型是否会继续做电气和认证测试。

Anthropic 的路演最终如何定价，高盛是否会公布更多岗位和替代流程。还有代理记忆：哪些笔记应该定期回看原文，哪些留给搜索就够了，这周的材料给了几种做法，还没有给出通用答案。
