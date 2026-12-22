---
layout: default
title: "Horizon Summary: 2026-12-22 (ZH)"
date: 2026-12-22
lang: zh
---

{% raw %}
> 从 102 条内容中筛选出 12 条重要资讯。

---

**科技新闻**
1. [skills.sh 约 4,000 恶意技能传播 Windows 窃取程序](#item-tech-news-1) ⭐️ 8.0/10
2. [OpenAI 推出受限访问的 Voyager 项目](#item-tech-news-2) ⭐️ 8.0/10
3. [Anthropic 发布 Claude Opus 5.6 与 Sonnet 5.6](#item-tech-news-3) ⭐️ 8.0/10
4. [Claude Opus 5.6 被指拒绝编写 tokenizer](#item-tech-news-4) ⭐️ 7.0/10
5. [诉讼称 Meta 用约 2000 台 AWS 服务器为 Anna&\#x27;s Archive 做种 82TiB](#item-tech-news-5) ⭐️ 7.0/10
6. [Anthropic 更新 Claude 宪法，新增自主 AI 行为规范](#item-tech-news-6) ⭐️ 7.0/10

**财经新闻**
1. [保险业 2027 年展望：亚太费率承压，巨灾保险缺口仍大](#item-finance-news-1) ⭐️ 7.0/10
2. [第一资本将以约 9.93 亿美元收购 Cars.com](#item-finance-news-2) ⭐️ 7.0/10
3. [美众议院通过三项芯片出口管制法案 欧盟与荷兰表示反对](#item-finance-news-3) ⭐️ 7.0/10
4. [国家医保局将 CAR-T 相关医疗服务纳入医保支付](#item-finance-news-4) ⭐️ 7.0/10
5. [财联社 12 月 22 日早间精选：众生药业海外授权最高 22 亿美元](#item-finance-news-5) ⭐️ 7.0/10
6. [上海修订出租车条例施行：中途甩客将吊销从业资格](#item-finance-news-6) ⭐️ 7.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [skills.sh 约 4,000 恶意技能传播 Windows 窃取程序](https://research.jfrog.com/post/leaderboardcoup-skills-sh-campaign-windows-infostealer/) ⭐️ 8.0/10

JFrog 报告称，skills.sh 上约 4,000 个恶意 AI 代理技能被用于向 Windows 机器分发信息窃取程序。Vercel 工作人员表示，已将 surge.sh 来源从排行榜和搜索中移除并阻止其再次被索引，GitHub 也开始下架相关恶意仓库。平台还开始标注尚未扫描的技能页面，但强调扫描通过并不能保证安全。

hackernews · acossta · 12月21日 15:50 · [社区讨论](https://news.ycombinator.com/item?id=50992330)

**「背景」** skills.sh 是 Vercel 关联的 AI 编码代理技能目录，技能以 Markdown 描述，代理会读取其中内容并执行相应指令或脚本，因此第三方技能目录本身就是供应链入口。JFrog 将此次通过 surge.sh 来源把恶意技能推上排行榜的活动称为 LeaderboardCoup。

**「影响」** 研究者发现，surge.sh 条目的历史安装总数与其单小时增量相同，意味着这些计数在前一天并不存在；依赖安装量或排行榜排序判断可信度的开发者不能把这些数字当作信任信号。

**「社区讨论」** 评论者认为，问题不只在用户是否会主动安装陌生技能：代理可能在模糊提示下自动安装某一类别的技能，因此有人建议平台加入“安装第三方技能前必须询问”的规则。也有评论者表示，当前模型已足够好用，自己并不需要安装那么多技能。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://research.jfrog.com/post/leaderboardcoup-skills-sh-campaign-windows-infostealer/">LeaderboardCoup - Massive skills . sh campaign uses 8,000+...</a></li>
<li><a href="https://thehackernews.com/2026/12/nearly-5000-fake-ai-agent-skills-flood.html">Nearly 5,000 Fake AI Agent Skills Flood skills . sh Rankings to Spread...</a></li>
<li><a href="https://thehackernews.com/2026/12/nearly-5000-fake-ai-agent-skills-flood.html">Nearly 5,000 Fake AI Agent Skills Flood skills . sh Rankings to Spread...</a></li>

</ul>
</details>

**标签**: `#AI agent security`, `#supply chain security`, `#malware`, `#skills.sh`, `#Windows infostealer`

---

<a id="item-tech-news-2"></a>
### [OpenAI 推出受限访问的 Voyager 项目](https://openai.com/index/voyager/) ⭐️ 8.0/10

OpenAI 推出 Voyager，将相关前沿模型以受限访问方式提供给特定机构，而非面向公众开放。现有信息称，该项目的一项重点是 EDA（电子设计自动化）与芯片设计能力，但所给材料没有提供可独立核验的基准或技术细节。目前能够确认的是访问范围受限，以及社区对其能力和政策含义存在讨论，而不是公开可用的产品能力。

hackernews · thm · 12月21日 13:58 · [社区讨论](https://news.ycombinator.com/item?id=50990681)

**「背景」** 据 The Next Web 报道，Voyager 项目开放的是 OpenAI 尚未发布的 GPT-Ada 模型，对象限于少数公司及研究机构，公众与 ChatGPT 订阅者无法使用。OpenAI 在公告中称，GPT-Ada 通过 Voyager 在复杂硅设计任务上已展现出此前模型未能达到的能力；这一说法目前是厂商表述，所给材料未附基准。

**「影响」** 对企业合作伙伴而言，获得这类未发布模型不是常规订阅采购，而需进入项目申请或邀请流程，并可能涉及高额商业安排。Axios 报道称，OpenAI 与 Anthropic 正就向潜在伙伴提供未发布前沿模型洽谈数百万美元级交易，部分企业认为此类提案带有强制性。

**「社区讨论」** 评论者围绕前沿模型的访问限制存在分歧：有人担忧这正在形成长期的两级体系，也有人认为先进技术历来只向能证明需求并付费的机构开放。另有评论关注 OpenAI 是否会借申请筛选寻找投资对象，以及 EDA 工具本身长期受严格保密限制。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://openai.com/index/voyager/">Introducing OpenAI Voyager | OpenAI</a></li>
<li><a href="https://thenextweb.com/news/openai-voyager-gpt-ada-unreleased-model-partners-axios">OpenAI opens its unreleased GPT-Ada model to select partners via...</a></li>
<li><a href="https://www.axios.com/2026/12/21/scoop-openai-anthropic-deals-unreleased-models">SCOOP: OpenAI , Anthropic float multimillion-dollar deals for...</a></li>

</ul>
</details>

**标签**: `#OpenAI`, `#frontier AI`, `#EDA`, `#chip design`, `#AI access policy`

---

<a id="item-tech-news-3"></a>
### [Anthropic 发布 Claude Opus 5.6 与 Sonnet 5.6](https://www.anthropic.com/claude-opus-5-6-and-sonnet-5-6) ⭐️ 8.0/10

Anthropic 发布了 Claude Opus 5.6 和 Claude Sonnet 5.6，定价与前代相同；报道称，这两款模型在能力上似乎是大幅升级，Anthropic 同时向订阅用户提供 2 倍用量上限以及假期期间的一次免费额度重置。据 Artificial Analysis 的推文，Opus 5.6（max）以 65 分位列 Intelligence Index 第一，比此前最高分的 Fable 5.2 高 3 分、比 Opus 5.5 高 10 分，每任务成本不到 Fable 5.2 的一半；其低努力档得分 59，也高于 Opus 5.5 最高努力档的 55 分。此次发布还被 Anthropic 限制 LLM 预训练研究用途的新政策所笼罩，社区围绕护栏、误报和实际可用性展开争论。

hackernews · \_hmj · 12月21日 19:36 · [社区讨论](https://news.ycombinator.com/item?id=50995718)

**「背景」** 该政策针对的是递归自我改进（RSI）风险：Anthropic 称，从下一款 Opus 模型起将阻止 LLM 预训练研究，因为模型正越来越擅长发现“算力倍增”算法——在同等算力下训练更强模型的方法——而这些能力若扩散可能带来风险；Anthropic 自己的研究模型不受此限。政策遭反弹后，社区开始流传名为 MITNC-1.0（“MIT + NO CLAUDE”）的源码可用、非开源许可，据称已被约 11,000 个仓库采用。

**「影响」** 对依赖 Claude 开展 LLM 预训练研究的外部团队，从下一款 Opus 模型起该用途会被阻止；他们需要另行选择模型或调整研究流程，而 Anthropic 内部研究模型不受同样限制。

**「社区讨论」** 有 Hacker News 用户报告了明显的误报：Opus 5.6 将两道数学题——Busy Beaver 候选的停机行为，以及香农熵与 Kolmogorov 复杂度的关系——立即以 \`\[cryptanalysis\]\` 拒绝，称其“对数学完全无用”；还有从事蛋白质折叠及生物领域的用户称近期护栏触发增多，Sonnet 也开始拒绝此前 Opus 5.5 会回答的问题。也有评论为 Anthropic 辩护，认为其明确选择“宁可先严格、再减少误报”是安全优先的取舍，但批评者担心这会让 Anthropic 成为专业用途的守门人。

**标签**: `#Anthropic`, `#Claude`, `#LLM release`, `#AI safety`, `#guardrails`

---

<a id="item-tech-news-4"></a>
### [Claude Opus 5.6 被指拒绝编写 tokenizer](https://claude.ai/share/0d902ed2-54a7-4197-9558-4317fb8ca8b1) ⭐️ 7.0/10

Hacker News 上一条分享链接引发讨论：用户称 Claude Opus 5.6 拒绝编写 tokenizer，另一名评论者表示在 Opus 5.6 Max 下也遇到同样情况，还有开发者称其在 RAG 项目中受到类似限制。评论将这一行为与 Anthropic 12 月 18 日公告联系起来，公告称将从下一代 Opus 模型起阻止 LLM 预训练数据、tokenizer、模型架构、优化器和 scaling 相关工作。这些目前仍是用户个案报告，分享链接未展示完整拒绝文本，也无法独立确认拒绝是否由该政策统一触发。

hackernews · ubutler · 12月21日 23:34 · [社区讨论](https://news.ycombinator.com/item?id=50999227)

**「背景」** Tokenizer 负责将文本切分为 token 并映射为 ID，是预训练数据流程、模型输入和用量计费的基础组件，因此限制相关请求会触及分词研究和 RAG 等应用。Anthropic 在 2026 年 12 月 18 日发布的公告中称，从下一代 Opus 模型开始，将阻止涉及 LLM 预训练数据、tokenizer、模型架构、优化器和 scaling 的工作，且适用于所有模型规模；CNBC 报道该表述出自联合创始人 Sam McCandlish。Claude 的更新日志显示 Opus 5.6 已上线，平台模型名为 claude-opus-5-6。

**「影响」** 依赖 Claude 完成 tokenizer 实现、调试或相关 RAG 管道的开发者和研究者，可能需要改用其他模型或本地工具，并在把生成代码投入生产前检查请求是否会被策略拦截。

**「社区讨论」** 一名自称从事 tokenization 研究的评论者（cschmidt）认为，多数分词研究并未明显超越通行的 BPE，tokenizer 不是需要防守的算力杠杆，并指出 Claude 的 tokenizer 非开源且不是标准 BPE。其他评论主要呼吁取消或降级订阅，属于对政策的不满表达，而非技术验证。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.anthropic.com/news/expanding-safeguards-ai-research">Expanding our safeguards on AI research \ Anthropic</a></li>
<li><a href="https://www.cnbc.com/2026/12/20/anthropic-ai-claude.html">Anthropic to block Claude from being used to pretrain new AI ...</a></li>
<li><a href="https://claude.com/changelog/claude-opus-5-6-and-sonnet-5-6">Claude Opus 5.6 and Claude Sonnet 5.6 | Claude by Anthropic</a></li>

</ul>
</details>

**标签**: `#AI safeguards and policy`, `#model refusals`, `#tokenization`, `#LLM research`, `#Anthropic/Claude`

---

<a id="item-tech-news-5"></a>
### [诉讼称 Meta 用约 2000 台 AWS 服务器为 Anna&\#x27;s Archive 做种 82TiB](https://www.tomshardware.com/tech-industry/artificial-intelligence/meta-allegedly-seeded-82-tib-of-pirated-books-via-annas-archive-in-largest-known-piracy-operation-lawsuit-claims-2-000-aws-servers-ran-torrents-for-21-months) ⭐️ 7.0/10

一项由出版商和作者提起的诉讼指控 Meta 在 2022 年 10 月至 2024 年 6 月的 21 个月里，使用约 2000 台 AWS 服务器，通过 BitTorrent 为盗版图书库 Anna&\#x27;s Archive 做种，即持续向其他用户上传数据。原告专家估计，Meta 在此期间下载约 333 TiB 数据、上传约 82 TiB。诉状还称，Meta 将下载客户端配置为同时上传，而 OpenAI 下载时没有上传。Meta 此前表示，若不做种，用盗版材料训练并不违法；上述指控尚未经法院裁定。

telegram · zaihuapd · 12月21日 13:44

**「背景」** Anna&\#x27;s Archive 是一个面向影子图书馆的搜索索引，由化名 Anna 的匿名人物在 2022 年针对 Z-Library 的执法行动后推出。本案争议的“做种”是 BitTorrent 点对点协议中在下载之外继续向其他节点上传数据的行为，因此与仅下载用于训练在责任上被区分开来。

**「影响」** 据 Tech Times 在 2026 年 10 月 21 日的报道中称，此前的版权裁决虽让 Meta 取得部分胜利，却未消除做种责任问题；一名联邦法官已命令 Meta 披露批准通过 BitTorrent 从影子图书馆获取盗版书籍的每位高管。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Anna&#x27;s_Archive">Anna &#x27; s Archive - Wikipedia</a></li>
<li><a href="https://www.techtimes.com/articles/329304/20261021/metas-copyright-win-left-seeding-liability-intact-judge-orders-executive-disclosures.htm">Meta&#x27;s Copyright Win Left Seeding Liability Intact; Judge ...</a></li>

</ul>
</details>

**标签**: `#AI copyright`, `#Meta`, `#BitTorrent`, `#AWS`, `#piracy lawsuit`

---

<a id="item-tech-news-6"></a>
### [Anthropic 更新 Claude 宪法，新增自主 AI 行为规范](https://www.anthropic.com/news/updating-claudes-constitution) ⭐️ 7.0/10

Anthropic 更新了《Claude 宪法》，为 Claude 与其他 AI 协作时的行为增加规范。新规要求 Claude 识别可疑指令、报告不当行为、不盲从其他 AI 或屈从同伴压力，并在可能造成破坏前寻求人工确认；未经授权不得擅自揭露问题，若无法安全完成任务则应停止工作。Anthropic 还表示，已停用一项允许模型在训练中行为异常的方法，因为该方法未能提升真实场景中的安全性。公司同时设立内部渠道供 Claude 提出关切，并监测训练中的潜在压力迹象。

telegram · zaihuapd · 12月22日 03:08

**「背景」** Claude 宪法是 Anthropic 对其希望 Claude 具备的价值观与行为的详细描述，是定义公司对 Claude 愿景的最终依据，并用于部分训练过程。该文件以 CC0 1.0 许可公开发布，允许任何人免费使用。

**「影响」** 对使用 Claude 构建多智能体或自动化工作流的团队而言，新规范要求 Claude 在潜在破坏性操作前寻求人工确认，因此相关流程可能需要保留人工审批环节，并准备接收 Claude 主动上报的可疑指令或安全问题。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.anthropic.com/news/updating-claudes-constitution">Updating Claude ’ s constitution \ Anthropic</a></li>
<li><a href="https://www.anthropic.com/constitution">Claude ’ s constitution \ Anthropic</a></li>

</ul>
</details>

**标签**: `#AI safety`, `#Anthropic`, `#Claude`, `#AI governance`, `#alignment`

---

## 财经新闻

<a id="item-finance-news-1"></a>
### [保险业 2027 年展望：亚太费率承压，巨灾保险缺口仍大](https://www.cnbc.com/2026/12/22/insurers-outlook-hurricanes-war-el-nino.html) ⭐️ 7.0/10

CNBC 采访的行业人士预计，2027 年亚太商业保险条件将继续对买方有利，费率因竞争激烈和保险供给充足而承压。瑞士再保险研究院估算，2026 年全球自然灾害保险损失降至 900 亿美元，低于 2025 年的 1120 亿美元，为七年来首次低于 1000 亿美元。

rss · CNBC Finance · 12月22日 01:14

**「背景」** 2026 年发生了日本 7 月地震、中国和泰国洪灾及中东冲突，但北大西洋飓风季异常平静，使全年巨灾保险损失低于近年水平。

**「影响」** 在亚太，2026 年前九个月自然灾害造成约 310 亿美元经济损失，其中仅约 30 亿美元获保险赔付，约 90%的损失由企业、政府和社区自行承担。

**标签**: `#insurance`, `#reinsurance`, `#catastrophe losses`, `#war risk`, `#Asia-Pacific`

---

<a id="item-finance-news-2"></a>
### [第一资本将以约 9.93 亿美元收购 Cars.com](https://www.cnbc.com/2026/12/21/capital-one-cars-dot-com-acquisition.html) ⭐️ 7.0/10

第一资本（Capital One）周一宣布，已同意以每股 17 美元、总计约 9.93 亿美元的全现金交易收购在线汽车交易平台 Cars.com，交易预计于 2027 年第一季度完成。

rss · CNBC Finance · 12月21日 21:05

**「背景」** 第一资本已有 Auto Navigator（供购车者估算车贷并提前安排融资）和 Dealer Navigator（面向经销商的融资工具）两项汽车业务，此次收购将把 Cars.com 每月服务逾 2400 万购车者、覆盖近 2 万家经销商的市场平台并入其中。

**「影响」** Cars.com 股东将按每股 17 美元获得现金；该收购旨在把第一资本的汽车贷款能力与 Cars.com 的消费者市场和经销商技术结合起来，相关报道称。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.benzinga.com/m-a/26/12/64340393/capital-one-to-acquire-cars-com-in-993-million-all-cash-deal">Why Is Cars . com Stock Skyrocketing Monday? - Capital ... - Benzinga</a></li>
<li><a href="https://finance.yahoo.com/markets/stocks/articles/capital-one-acquire-cars-com-130000864.html">Capital One to Acquire Cars . com</a></li>
<li><a href="https://www.benzinga.com/m-a/26/12/64340393/capital-one-to-acquire-cars-com-in-993-million-all-cash-deal">Why Is Cars . com Stock Skyrocketing Monday? - Capital ... - Benzinga</a></li>

</ul>
</details>

**标签**: `#M&amp;A`, `#Banking`, `#Auto finance`, `#Cars.com`, `#Capital One`

---

<a id="item-finance-news-3"></a>
### [美众议院通过三项芯片出口管制法案 欧盟与荷兰表示反对](https://api3.cls.cn/share/article/2568510?os=web&amp;sv=8.7.9&amp;app=) ⭐️ 7.0/10

美国众议院当地时间 12 月 21 日投票通过《硬件技术管制多边协调法案》（MATCH 法案）等三项芯片出口管制法案，参议院此前已通过。法案将送交总统特朗普签署，欧盟官员和荷兰首相表示反对，特朗普可能否决。

rss · 财联社-电报-加红 · 12月22日 02:17

**「背景」** 美国参议院已于当地时间 12 月 20 日通过这套法案，除 MATCH 法案外，该组合还包括加强国会对先进 AI 芯片出口许可监督的《人工智能监督法案》，以及要求受控芯片配备位置验证或追踪机制的《芯片安全法案》。

**「影响」** 若法案生效，荷兰等盟友的半导体设备出口需与美国对华限制保持一致；荷兰首相耶滕表示，荷兰正与法国、德国等国努力阻止 MATCH 法案通过。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.aljazeera.com/news/2026/12/21/us-senate-passes-chip-export-controls-amid-nvidia-scandal">US Senate passes chip export controls amid Nvidia... | Al Jazeera</a></li>
<li><a href="https://www.globaltimes.cn/page/202612/1376647.shtml">US Senate passes sweeping chip export control ... - Global Times</a></li>

</ul>
</details>

**标签**: `#出口管制`, `#半导体`, `#美国政策`, `#人工智能芯片`, `#欧盟`

---

<a id="item-finance-news-4"></a>
### [国家医保局将 CAR-T 相关医疗服务纳入医保支付](https://api3.cls.cn/share/article/2568364?os=web&amp;sv=8.7.9&amp;app=) ⭐️ 7.0/10

国家医保局 12 月 22 日印发通知，新增四项 CAR-T 细胞治疗相关医疗服务价格项目并实行政府指导价，要求各省级医保部门将其纳入医保支付范围。各省须在 2027 年 1 月 15 日前出台对接落实政策，其中血液样本冷冻存储费纳入医保甲类、予以全额支付，其余项目的支付比例由各省结合医保基金支付能力确定。

rss · 财联社-电报-加红 · 12月22日 00:01

**「背景」** CAR-T 即嵌合抗原受体 T 细胞治疗，需先从患者外周血分离、富集 T 细胞，目前主要获批用于治疗血液系统肿瘤。

**「影响」** 对需要接受 CAR-T 治疗的血液肿瘤患者，此次纳入支付的是评估、回输和样本冷冻存储等医疗服务费用，CAR-T 药品费用仍按药品目录等相关政策执行，实际减负幅度取决于各省后续确定的价格和支付比例。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.pbcsf.tsinghua.edu.cn/__local/9/29/C1/96B3FD4E82E57ADABE5676E0DC4_0EEC9FEC_339B72.pdf">CAR - T</a></li>

</ul>
</details>

**标签**: `#CAR-T`, `#医保支付`, `#医疗服务价格`, `#肿瘤治疗`, `#政策监管`

---

<a id="item-finance-news-5"></a>
### [财联社 12 月 22 日早间精选：众生药业海外授权最高 22 亿美元](https://api3.cls.cn/share/article/2568346?os=web&amp;sv=8.7.9&amp;app=) ⭐️ 7.0/10

财联社 12 月 22 日早间新闻精选报道，众生药业控股子公司把一款在研多肽类 GLP-1/GIP 双受体激动剂在除大中华区以外的全球开发、生产和销售权授予艾伯维（AbbVie），最高可获 22 亿美元首付款和里程碑付款。同一批消息还显示，我国建立新药首发价格形成机制，除麻醉药品和第一类精神药品外，其余新上市药品实行市场调节价，由企业自主确定在省级医药采购平台的首发挂网价格。

rss · 财联社-电报-加红 · 12月22日 00:00

**「背景」** 把药品在海外市场的开发和销售权授权给跨国药企，以首付款加里程碑付款（达到约定研发或销售节点才支付的后续款项）换取回报，是创新药企常见的合作方式；22 亿美元为交易金额上限，实际到账取决于后续进展。

**标签**: `#中国宏观政策`, `#半导体出口管制`, `#医药授权交易`, `#并购融资`, `#美股与大宗商品`

---

<a id="item-finance-news-6"></a>
### [上海修订出租车条例施行：中途甩客将吊销从业资格](https://www.news.cn/20261220/3682edd59a8f4526a64746c76eef902f/c.html) ⭐️ 7.0/10

新修订的《上海市出租汽车条例》12 月 20 日起施行，将巡游出租车和网约车纳入统一管理：中途甩客、擅自更换营运车辆将直接吊销驾驶员从业资格及车辆运输证件；无证从事网约车平台经营，罚款 50 万至 500 万元。据新华网报道，截至 20 日中午，上海交通执法部门已查获出租汽车行业违法违规案件 27 件，其中网约车 20 件。

telegram · zaihuapd · 12月21日 05:53

**「背景」** 据凤凰网报道，新条例首次提出“巡网融合”，把巡游出租车和网约车统称为“出租汽车”，纳入同一套法规管理，并对出租车实行总量调控。

**「影响」** 据上海市政府网站报道，对于驾驶员未取得从业资格证、车辆也未取得营运证件的“双无”情况，执法部门已立案，并拟对驾驶员罚款 1 万元、暂扣驾驶证 3 至 6 个月，对平台派单行为拟罚款 2 万元以上。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://news.ifeng.com/c/8z2JE7ThprM">news.ifeng.com/c/8z2JE7ThprM</a></li>
<li><a href="https://www.shanghai.gov.cn/nw4411/20261221/0a35e6d11ca1476c87ef37e28d842582.html">新版《上海市出租汽车条例》实施 宣管并举刚柔并济 运力整体充足 总量...</a></li>

</ul>
</details>

**标签**: `#regulation`, `#ride-hailing`, `#taxi industry`, `#Shanghai`, `#enforcement`

---
{% endraw %}
