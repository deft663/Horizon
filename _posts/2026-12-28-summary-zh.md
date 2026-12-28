---
layout: default
title: "Horizon Summary: 2026-12-28 (ZH)"
date: 2026-12-28
lang: zh
---

{% raw %}
> 从 94 条内容中筛选出 16 条重要资讯。

---

**科技新闻**
1. [中国首部人工智能法草案提请全国人大常委会初次审议](#item-tech-news-1) ⭐️ 8.0/10
2. [Claude Desktop 被指内置服务端解锁的加密二进制](#item-tech-news-2) ⭐️ 7.0/10
3. [评论文章讨论 AI 访问集中化与开放模型](#item-tech-news-3) ⭐️ 7.0/10
4. [JSON Huang：GPU 上的 JSON 解析算法与 pleasant 库](#item-tech-news-4) ⭐️ 7.0/10
5. [OpenAI 称 AI 证明更强 BSD 猜想，尚待验证](#item-tech-news-5) ⭐️ 7.0/10
6. [特朗普拒签不否决《2026 年出口管制现代化法案》](#item-tech-news-6) ⭐️ 7.0/10
7. [Claude Desktop 被曝内置 Umber Finch 设备检查模块](#item-tech-news-7) ⭐️ 7.0/10
8. [中国发现针对 Windows AI 开发环境的挖矿与凭据窃取木马](#item-tech-news-8) ⭐️ 7.0/10

**科技博客**
1. [vLLM Ascend：从厂商分支到原生插件](#item-tech-blog-1) ⭐️ 8.0/10

**财经新闻**
1. [金价较 1 月高位跌逾三分之一，印度黄金抵押贷款市场承压](#item-finance-news-1) ⭐️ 8.0/10
2. [台积电确定 2027 年先进制程涨价 5-10%，美军称打击古巴港口设施](#item-finance-news-2) ⭐️ 7.0/10
3. [中公教育收盘价首次跌破 1 元 面临面值退市风险](#item-finance-news-3) ⭐️ 7.0/10
4. [天赐材料子公司与宁德时代签采购协议，预计供应电解液 225 万吨](#item-finance-news-4) ⭐️ 7.0/10
5. [福莱特拟约 31.25 亿元在阿曼建年产 125 万吨光伏玻璃基地](#item-finance-news-5) ⭐️ 7.0/10
6. [美国打击古巴并拟放行 AI 芯片限制法案，新兴市场资产走低](#item-finance-news-6) ⭐️ 7.0/10
7. [工信部印发汽车行业“十五五”技术标准体系建设方案](#item-finance-news-7) ⭐️ 7.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [中国首部人工智能法草案提请全国人大常委会初次审议](https://www.news.cn/politics/20261228/cecb266678354c819fd48d442d3c0a62/c.html) ⭐️ 8.0/10

《中华人民共和国人工智能法（草案）》于 12 月 28 日提请十四届全国人大常委会第二十六次会议初次审议，这是中国首部人工智能领域的基础性法律草案。草案共 6 章 81 条，围绕人工智能发展、治理和国际合作作出规定，并明确为各行业应用发展预留制度空间。草案要求统筹发展和安全，建立人工智能协调机制，构建覆盖全生命周期的安全风险防治体系，并确立分级分类治理机制与动态适应的监管体系。草案还针对不履行安全义务、导致安全风险或造成严重后果等行为设定了法律责任。

telegram · zaihuapd · 12月28日 08:18

**「背景」** 按照中国立法程序，法律草案提请全国人大常委会初次审议后，一般还需经过后续审议、修改和表决等阶段才能正式通过生效，因此该草案目前尚未成为法律。草案所设的“分级分类治理”和“动态适应监管”框架，意味着监管者将根据人工智能应用的风险类别安排监管，而不是对所有场景采用单一标准。

**「影响」** 若草案按现有框架通过，提供或部署人工智能系统的主体需按风险分级分类对应履行覆盖全生命周期的安全义务；若因不履行安全义务，导致安全风险或严重后果，则可能承担法律责任。由于草案仍处于初次审议阶段，具体义务清单、分类标准和罚则仍可能在后续审议中调整；相关企业不宜据此提前确定合规方案。

**标签**: `#AI regulation`, `#China`, `#AI governance`, `#policy`, `#risk management`

---

<a id="item-tech-news-2"></a>
### [Claude Desktop 被指内置服务端解锁的加密二进制](https://twitter.com/addyosmani/status/2137276318526148657) ⭐️ 7.0/10

对 Claude Desktop 用户而言，Hacker News 上的讨论指称该应用包含一个由服务端密钥解锁的加密二进制，引发了对透明度、安全和隐私的质疑。标题所称的“特洛伊木马”和“工程师确认”来自推文标题及社区重建，尚不是 Anthropic 的原始技术披露或已证实事实。讨论的核心因此是客户端分发不可审查代码的机制与反蒸馏动机，而非已被证明的恶意行为。

hackernews · stefan\_ · 12月28日 02:32 · [社区讨论](https://news.ycombinator.com/item?id=51080837)

**「背景」** 据搜索结果，逆向工程团队 LiteLoaderCC 还原了 Claude Desktop 中的加密文件 \`umber-finch.bin\`（255,597 字节），并报道 Anthropic 随后停用了这项隐藏的“设备检查”功能。另一项结果称，Anthropic 在 Claude Desktop 19.39161.8 和 20.3155.2 中移除了该文件，且没有更新日志说明。这些报道描述的是一个被隐藏、随后被撤回的设备检查组件，而不是已证实的木马。

**「影响」** 对于需要审计 Claude Desktop 部署的用户和企业，服务端下发密钥后才解密的二进制意味着在启用前无法通过检查安装包或本地文件确认其内容。在 Anthropic 给出可验证说明前，相关版本应被视为不可独立审查的组件。

**「社区讨论」** 评论者 tekacs 给出了社区重建：\`resources/umber-finch.bin\` 在未获服务端许可时只有密文，启用后服务端会在 \`/device\_check\_token\` 返回解密密钥，并回传另一段加密报告，使网络流量也无法检查；他同时强调，数据是否恶意尚未被证明，问题在于这种分发方式。另一方面，AlexErrant 批评以“反蒸馏”为由要求用户信任加密代码的逻辑，Humans 则警告，任何具备完整 shell 的编码代理一旦连接第三方推理服务，就可能收到并执行任意工具调用，风险并不只限于 Anthropic。

<details><summary>参考链接</summary>
<ul>
<li>Anthropic disables hidden Claude Desktop &#x27;umber-finch&#x27; device check | MLQ.ai</li>
<li>Claude Desktop umber-finch.bin: removed — Claw Messenger</li>

</ul>
</details>

**标签**: `#AI industry`, `#security`, `#privacy`, `#Anthropic`, `#anti-distillation`

---

<a id="item-tech-news-3"></a>
### [评论文章讨论 AI 访问集中化与开放模型](https://joshstrange.com/2026/12/27/pulling-up-the-ladder-locking-down-the-future/) ⭐️ 7.0/10

一篇题为《Pulling up the ladder, locking down the future》的评论文章在 Hacker News 引发讨论，文章探讨 AI 访问是否正通过企业与监管控制而被集中，并牵涉开放模型、研究访问和独立性。该文属于观点分析而非技术发布或独立研究；现有材料未提供全文，当前信息主要来自摘要与评论区的争论。

hackernews · joshstrange · 12月27日 15:02 · [社区讨论](https://news.ycombinator.com/item?id=51074546)

**「背景」** 这一讨论的背景是前沿 AI 模型多由少数公司控制，而开放模型和可切换的替代方案被视为降低对单一供应商依赖的路径。文章将模型获取渠道、企业控制与监管规则联系起来，因此讨论重点不是模型能力本身，而是谁能够合法或实际使用这些模型。

**「影响」** 对独立研究者而言，讨论指出的具体风险是：若模型访问依赖企业身份或监管许可，不在少数大公司任职的人可能更难使用前沿模型开展研究；评论者将此作为担忧提出，而非已核实的事实。

**「社区讨论」** 评论中，dw\_arthur 以一张 Tao 向开放模型提问的截图为例，担心未来只有少数美国公司特定部门的人才能做研究；skybrian 则质疑把“平等”当作目标，认为更现实的是保持可切换性，以独立性减少对单一 AI 实验室规则的依赖。另有评论者赞同文章关于“法律不等于正义”的论述。

**标签**: `#AI policy`, `#open models`, `#regulatory capture`, `#AI access`, `#opinion`

---

<a id="item-tech-news-4"></a>
### [JSON Huang：GPU 上的 JSON 解析算法与 pleasant 库](http://chunkofcoal.com/posts/gpu-json/) ⭐️ 7.0/10

一篇发布在 Hacker News 上的技术文章介绍了名为 JSON Huang 的 GPU JSON 解析算法，以及配套的 \`pleasant\` 库；作者称系列文章意在分享底层算法。作者表示正在本地优化该解析器，目标是在原始吞吐量和能效上超过 simdjson，并用 \`graph.profile\(\)\` 定位计算图中各阶段的 GPU 耗时。就现有讨论看，与 simdjson 的基准结果尚未公布，作者称已收到此类请求；评论则集中讨论显存带宽、PCIe 传输和 GPU 调度开销会如何限制实际收益。

hackernews · matthewmatthew · 12月27日 16:51 · [社区讨论](https://news.ycombinator.com/item?id=51075712)

**「背景」** 据文章页面信息，这是作者关于在通用 GPU 上解析 JSON 的算法系列的第 1 部分，侧重算法概览。此类方案通常把词法扫描和结构索引拆成可并行执行的操作，其中前缀扫描是常见思路；其性能首先受显存带宽约束，跨 PCIe 的数据搬运和 GPU 调度还会带来额外开销。

**「影响」** 对考虑采用 \`pleasant\` 的开发者来说，现阶段更适合把它视为待基准验证的方案：需要按自己的文档规模测量包含 PCIe 传输和调度开销的端到端延迟，才能判断是否优于 CPU 上的 simdjson 或其他 SIMD 解析器。

**「社区讨论」** torginus 回忆十多年前已有用前缀扫描解析简化类 JSON 语言的课堂尝试，并认为显存带宽与 GPU 调度延迟是主要瓶颈；ashvardanian 则表示，StringZilla v6 候选版已在主分支提供 NVIDIA、AMD 和 Apple GPU 后端，用于数据库内自由格式 JSON 的分析衔接。resarytrew 认为小文档难从 GPU 获益，更有意义的是测定大文件或批处理在计入数据传输后的收益阈值。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://chunkofcoal.com/posts/gpu-json/">JSON Huang: an algorithm for parsing JSON on GPUs Part 1: maps...</a></li>

</ul>
</details>

**标签**: `#GPU computing`, `#JSON parsing`, `#parallel algorithms`, `#performance engineering`, `#open source`

---

<a id="item-tech-news-5"></a>
### [OpenAI 称 AI 证明更强 BSD 猜想，尚待验证](https://the-decoder.com/openai-says-its-ai-has-now-solved-the-stronger-version-of-a-millennium-prize-problem/) ⭐️ 7.0/10

OpenAI 称，其内部 AI 已证明伯奇和斯温纳顿-戴尔猜想（BSD 猜想）的更强形式，并将结果发布在 GitHub；这距离其 12 月 19 日提出较弱形式的证明仅六天。该模型在过程中提出两个新数学理论，其中一个单独横跨四篇配套长文。报道明确表示，这两份证明仍需独立审查和验证。

telegram · zaihuapd · 12月27日 13:53

**「背景」** BSD 猜想刻画定义椭圆曲线的方程的有理解集合，属于七大千禧年大奖难题之一。

**「影响」** 对需要引用或复核结果的研究者而言，现有公开验证页面所检查的是较弱形式：MIT 站点上的验证页面称，相关 Lean 证明文件已在彼此隔离的机器上通过 48 项检查，每个挑战 8 项。更强形式尚未完成独立审查，在验证完成前不宜当作已证定理使用。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.datacamp.com/blog/openai-claims-proof-birch-and-swinnerton-dyer">Birch and Swinnerton-Dyer: OpenAI &#x27;s AI Proof Explained | DataCamp</a></li>
<li><a href="https://math.mit.edu/~drew/openai-bsd/">Verification files for Lean proofs of the weak Birch and ...</a></li>

</ul>
</details>

**标签**: `#AI数学`, `#BSD猜想`, `#OpenAI`, `#研究验证`, `#科学突破`

---

<a id="item-tech-news-6"></a>
### [特朗普拒签不否决《2026 年出口管制现代化法案》](https://apnews.com/article/trump-china-chips-nvidia-controls-c71d4ef00d5decd2a4ab04734edd265d) ⭐️ 7.0/10

特朗普表示不会签署《2026 年出口管制现代化法案》，称其“没有必要”、损害美中关系且对美国国家安全“极其有害”，但他不打算行使否决权，法案仍将于 2027 年 1 月 1 日自动生效。该法把此前由商务部行政规则实施的芯片限制写入联邦法律，以总处理性能（TPP）、DRAM 带宽等指标设门槛，禁止英伟达 Blackwell 级别 AI 芯片对华出口。法案还要求受控芯片配备位置验证等安全机制，对受关注国家实体远程访问美制受控 AI 芯片算力实施许可，并要求代工厂逐笔申请许可，同型号受控芯片对华及澳门累计出货量不得超过美国境内交付量的 50%。已售半导体设备的维护与技术服务、盟友 150 天内对齐管制以及“模型蒸馏”行为也被纳入限制，单次违规民事罚款上限从 30 万美元提高至 120 万美元或交易金额的 4 倍。

telegram · zaihuapd · 12月28日 01:01

**「背景」** 据 The Hill 报道，该法案整合了三项以芯片为核心的立法，扩大国会对芯片出口政策的监督并限制高端芯片制造设备销售；此前美国对华芯片限制主要依靠商务部行政规则，行政部门拥有较大裁量权。

**「影响」** 对出口商而言，即使出口的是性能较低、可申请许可的芯片，商务部在批准任何许可证前仍须提前 15 天向国会提交申请及拟核发许可证副本，审批流程因此增加一道国会审查环节。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://thehill.com/homenews/administration/6303235-trump-refuses-sign-export-controll-bill/">Trump says he will not sign AI chip export bill - The Hill</a></li>

</ul>
</details>

**标签**: `#半导体出口管制`, `#AI芯片`, `#NVIDIA`, `#云计算`, `#美中科技政策`

---

<a id="item-tech-news-7"></a>
### [Claude Desktop 被曝内置 Umber Finch 设备检查模块](https://x.com/WildVariable01/status/2137028909870858703) ⭐️ 7.0/10

Claude Desktop 被曝内置名为 Umber Finch 的设备检查模块；Windows 版离线测试中，该模块执行 136 个字段的设备报告；测试者称，这些字段涵盖硬件唯一标识、系统语言与时区、代理设置和监听端口（含检测 Clash 常用的 7890 端口）、键鼠操作、安全启动与 TPM 状态以及虚拟机特征。帖文称，Claude Code 命令行版本另有采集逻辑，涉及账号 ID、工作目录和 Git 分支。Anthropic 承认该测试存在，称其针对部分 Claude Desktop 账号，用于识别账号农场及转售 Claude 访问权限的行为，未读取聊天内容，并已关闭该测试；若未来纳入防滥用机制，将说明工作方式。上述技术细节来自测试者，未经独立验证。

telegram · zaihuapd · 12月28日 03:28

**「背景」** 设备指纹通常通过采集硬件标识、系统配置和网络端口等信息，提高判定同一台设备或同一批账号的控制精度，是账号风控和反滥用中的常见手段。此次争议的关键在于：Anthropic 将收集 136 个字段的检查模块用于识别账号农场，但此前未公开说明它会读取哪些设备信息。

**「影响」** 由于 Anthropic 只表示已关闭测试，未公布字段清单或控件，企业安全与隐私团队在受管终端上审查 Claude Desktop 时，应把该系统查询视为可能产出硬件标识及代理端口探测信号的遥测来源。同时，检测 7890 端口意味着使用本地代理内核的用户可能被标记为异常环境。

**标签**: `#Claude Desktop`, `#隐私与遥测`, `#设备指纹`, `#反滥用`, `#Anthropic`

---

<a id="item-tech-news-8"></a>
### [中国发现针对 Windows AI 开发环境的挖矿与凭据窃取木马](https://www.chinanews.com.cn/gn/2026/12-28/10755870.shtml) ⭐️ 7.0/10

中国国家计算机病毒应急处理中心等机构近日通报，境内发现一款针对 Windows 平台人工智能开发环境的木马病毒。该病毒伪装成 Windows 系统服务，通过延时休眠和反调试等手段规避检测，可长期驻留后台调用 CPU 与 GPU 算力，运行 7 款挖矿程序、挖掘 30 余个币种。它还会窃取 Claude Code、Cursor IDE 等 AI 编程助手，Telegram、Discord 等即时通信软件，以及 18 款浏览器中保存的登录凭据，可能造成敏感信息泄露和经济损失。

telegram · zaihuapd · 12月28日 06:00

**「背景」** AI 编程助手、桌面通信软件和浏览器通常需要在本地保存会话或登录凭据，以便维持免重复登录的体验，这使开发者的工作站成为凭据窃取类恶意软件的高价值目标。此次通报的特别之处在于，攻击者把算力盗用与凭据窃取结合在一起，并专门针对 AI 开发工具下手。

**「影响与应对」** 通报指出该木马可能造成敏感信息泄露与经济损失。在 Windows 上使用 AI 编程助手、Telegram、Discord 及浏览器的开发者，应当检查是否存在伪装的异常系统服务、异常的 CPU 和 GPU 占用，并考虑更换相关账号的登录凭据。

**标签**: `#AI开发环境安全`, `#恶意软件`, `#凭据窃取`, `#挖矿木马`, `#网络安全`

---

## 科技博客

<a id="item-tech-blog-1"></a>
### [vLLM Ascend：从厂商分支到原生插件](https://vllm.ai/blog/2026-12-28-vllm-ascend-hardware-plugin) ⭐️ 8.0/10

rss · vLLM Blog · 12月28日 00:00

**「背景」** 为了让升腾 NPU 原生运行 vLLM，同时避免维护滞后分支或在核心代码中散布设备判断，vLLM Ascend 采用外部 Python 插件。但随着前沿模型和生产优化深入，仅替换 Worker、AttentionBackend 等子系统已不够：复制上游模型或 runner 会重新带来维护债务。

**「方案」** 文章介绍其与社区共建的更深扩展点：通过 platform\_plugins 延迟平台发现、general\_plugins 在每个 EngineCore/Worker 子进程注册组件，并由 Platform 层接管配置、Worker、通信与调度；模型侧用 CustomOp.register\_oot 在构造时替换算子并重排权重，用 PluggableLayer 融合 MLA、MoE 等复合模块，以 Triton Dispatcher 按对象身份改写采样和语法掩码内核。KV cache 则通过可插拔 dtype、异构 KVCacheSpec 与配置构建器描述多组件页、稀疏索引和卸载布局，避免修改核心分配器；ACLGraph 封装实现免编译静态图捕获与原地参数刷新。为兼顾 Day-0 交付和上游收敛，临时补丁按加载阶段归档并设退役计划，同时用静态接口分析和双基线 CI 跟踪上游变更。

**「启示」** 插件化的关键不只是替换后端，而是把算子、层、KV cache 和图执行等扩展点放在足够窄且可组合的边界；配合补丁治理与 CI，外部后端才能在快速交付与长期上游兼容之间取得平衡。

**标签**: `#vLLM`, `#hardware plugins`, `#NPU backend`, `#KV cache`, `#upstream compatibility`

---

## 财经新闻

<a id="item-finance-news-1"></a>
### [金价较 1 月高位跌逾三分之一，印度黄金抵押贷款市场承压](https://36kr.com/newsflashes/4131838888126213?f=rss) ⭐️ 8.0/10

据英国《金融时报》12 月 28 日报道，金价较今年 1 月的历史高位下跌逾三分之一，迫使数百万印度借款人追加保证金或偿还部分贷款，冲击该国约 1000 亿美元的黄金抵押贷款市场。报道称，这引发了一些贷款机构对印度消费者债务负担加重的担忧。

rss · 36氪 · 12月28日 12:18

**「背景」** 黄金抵押贷款是以黄金首饰等作抵押的贷款，已成为印度信贷增长的最大引擎；抵押品估值随金价下跌而缩水，是借款人被要求补足资金或部分还款的原因。

**「影响」** 有分析人士预计，若金价在未来两个季度继续低迷，追加保证金和黄金拍卖将增加，放贷机构可能面临损失压力。

<details><summary>参考链接</summary>
<ul>
<li>Gold price fall puts India&#x27;s gold loan market at risk; Borrowers face margin calls, lenders brace for losses</li>

</ul>
</details>

**标签**: `#India`, `#gold prices`, `#gold-backed loans`, `#household debt`, `#credit risk`

---

<a id="item-finance-news-2"></a>
### [台积电确定 2027 年先进制程涨价 5-10%，美军称打击古巴港口设施](https://api3.cls.cn/share/article/2574869?os=web&amp;sv=8.7.9&amp;app=) ⭐️ 7.0/10

财联社 12 月 28 日美股盘前要闻中，特朗普称美军对古巴哈瓦那港的军事设施和海军造船厂实施了精确打击，据其说法行动使用 32 枚精确制导炸弹、未投入地面部队；同日台积电的 2027 年先进制程涨价方案已确定，涨幅约 5-10%，具体幅度依客户采用的制程与用量而定。

rss · 财联社-电报-加红 · 12月28日 12:58

**「背景」** 先进制程指线宽更小、性能更高的芯片制造工艺。据日经报道，台积电此轮涨价意在反映原材料等成本上升，对成熟制程的调价则相对温和（tool-2-1）。

**「影响」** 采用台积电先进制程的芯片客户将在 2027 年承担更高的代工成本。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://asia.nikkei.com/business/technology/exclusive-tsmc-to-raise-chipmaking-prices-by-up-to-10-from-2027">Exclusive: TSMC to raise chipmaking prices by up to 10 % from 2027</a></li>

</ul>
</details>

**标签**: `#Semiconductors`, `#Geopolitics`, `#AI chips`, `#Market wrap`, `#Memory/DRAM`

---

<a id="item-finance-news-3"></a>
### [中公教育收盘价首次跌破 1 元 面临面值退市风险](https://api3.cls.cn/share/article/2574746?os=web&amp;sv=8.7.9&amp;app=) ⭐️ 7.0/10

中公教育（002607.SZ）公告称，公司股票 12 月 28 日收盘价为 0.92 元，首次收盘低于 1 元；若连续 20 个交易日收盘价均低于 1 元，深交所将终止其上市，公司提示面值退市风险。

rss · 财联社-电报-加红 · 12月28日 10:41

**「背景」** 深交所规定，连续 20 个交易日收盘价低于 1 元即触及交易类强制退市；2026 年 11 月，\*ST 岭南即因这一情形被终止上市。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://static.cdsb.com/micropub/Articles/202611/91bd950780ad7d846898bbade4376507.html">连 续 20 个 交 易 日 收 盘 价 低 于 1 元 ，昔 日 文旅巨头被强制退 市</a></li>

</ul>
</details>

**标签**: `#退市风险`, `#中公教育`, `#面值退市`, `#股份回购`, `#高管增持`

---

<a id="item-finance-news-4"></a>
### [天赐材料子公司与宁德时代签采购协议，预计供应电解液 225 万吨](https://api3.cls.cn/share/article/2574673?os=web&amp;sv=8.7.9&amp;app=) ⭐️ 7.0/10

天赐材料（002709.SZ）公告称，其全资子公司天赐供应链与宁德时代签署 2027 年至 2029 年的《采购合作协议》，宁德时代预计采购电解液 225 万吨，并额外采购六氟磷酸锂。该协议为框架性协议，具体采购量以实际订单为准；天赐材料称协议将对 2027—2029 年度经营业绩产生积极影响，但具体数量和金额存在不确定性。

rss · 财联社-电报-加红 · 12月28日 10:00

**「背景」** 天赐材料 2024 年电解液销量超过 50 万吨，全球市场份额约 35.7%，在电解液行业处于领先地位。

<details><summary>参考链接</summary>
<ul>
<li>手握 159.5 万吨长单！天赐材料筑牢全球电解液龙头地位-碳索储能网</li>

</ul>
</details>

**标签**: `#天赐材料`, `#宁德时代`, `#电解液`, `#六氟磷酸锂`, `#采购协议`

---

<a id="item-finance-news-5"></a>
### [福莱特拟约 31.25 亿元在阿曼建年产 125 万吨光伏玻璃基地](https://api3.cls.cn/share/article/2574534?os=web&amp;sv=8.7.9&amp;app=) ⭐️ 7.0/10

福莱特（601865.SH）公告，拟通过间接子公司在阿曼杜库姆经济特区投资约 31.25 亿元人民币，建设年产 125 万吨光伏玻璃生产基地，预计建设期约 24 个月。该投资已获董事会审议通过，资金来源为自有资金、银行贷款及自筹资金，项目尚处前期筹备阶段，公司提示跨境投资审批及实施进度、成本存在不确定性。

rss · 财联社-电报-加红 · 12月28日 08:53

**「背景」** 福莱特主营光伏玻璃；一份券商研报显示，公司上半年光伏玻璃业务收入 58.62 亿元，约占营业收入的 88%，但受产品价格和销量下滑影响，该项收入同比下降。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://stock.finance.sina.com.cn/stock/go.php/vReport_Show/kind/search/rptid/841821551474/index.phtml">福 莱 特 ( 601865 )...</a></li>

</ul>
</details>

**标签**: `#photovoltaic glass`, `#overseas investment`, `#Oman`, `#solar supply chain`, `#capital expenditure`

---

<a id="item-finance-news-6"></a>
### [美国打击古巴并拟放行 AI 芯片限制法案，新兴市场资产走低](https://www.bloomberg.com/news/articles/2026-12-28/cuba-strike-and-ai-chip-curbs-send-emerging-market-stocks-lower) ⭐️ 7.0/10

在美国对古巴发动打击、且总统特朗普释放将允许一项限制中国获取 AI 芯片的法案生效的信号后，新兴市场资产下跌，美元走强。

rss · Bloomberg Markets · 12月28日 10:54

**「背景」** 据《卫报》报道，此次行动是周一清晨对哈瓦那港一处军事仓库的“精准打击”；据路透社报道，特朗普周日表示将允许一项旨在限制中国获取先进 AI 芯片的法案生效。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.theguardian.com/us-news/live/2026/dec/28/cuba-strike-attack-us-trump-administration-live-updates">US attack carried out under ‘false’ pretext and Cuba ... | The Guardian</a></li>
<li>Trump will not sign China AI chip bill but will let it become law | Reuters</li>

</ul>
</details>

**标签**: `#Geopolitics`, `#Emerging markets`, `#US dollar`, `#AI chip restrictions`, `#US-Cuba`

---

<a id="item-finance-news-7"></a>
### [工信部印发汽车行业“十五五”技术标准体系建设方案](https://36kr.com/newsflashes/4131851965621762?f=rss) ⭐️ 7.0/10

工信部组织全国汽车标准化技术委员会编制印发《汽车行业“十五五”技术标准体系建设方案》，提出到 2030 年建成现代化汽车标准体系。方案计划“十五五”期间制修订标准项目超过 1000 项，完成不少于 100 项强制性国家标准制修订，并将国际标准转化率提升至 90%以上。

rss · 36氪 · 12月28日 12:17

**「背景」** 工信部表示，该方案系统部署“十五五”时期汽车标准化重点任务，构建涵盖通用基础、产品与应用、管理、技术与服务四大板块的标准体系框架，为未来一段时期汽车标准化工作提供总体参考与行动指南。

**标签**: `#汽车行业`, `#技术标准`, `#工信部`, `#十五五规划`, `#产业政策`

---
{% endraw %}
