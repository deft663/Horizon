---
layout: default
title: "Horizon Summary: 2026-12-31 (ZH)"
date: 2026-12-31
lang: zh
---

{% raw %}
> 从 90 条内容中筛选出 15 条重要资讯。

---

**科技新闻**
1. [River-1-Base：2.66 万亿参数开放权重模型](#item-tech-news-1) ⭐️ 8.0/10
2. [ChatGPT 桌面版被指关闭分析仍上传本地代码](#item-tech-news-2) ⭐️ 8.0/10
3. [美五机构呼吁加速后量子迁移，NIST 设 2027 年禁用期限](#item-tech-news-3) ⭐️ 8.0/10
4. [Claude Desktop 被指通过伪装域名向 Sift 发送明文会话标题](#item-tech-news-4) ⭐️ 7.0/10
5. [Brendan Gregg 发布 LLM 性能优化提示词指南](#item-tech-news-5) ⭐️ 7.0/10
6. [Grok 5 据称采用 1.8 万亿参数循环 Transformer](#item-tech-news-6) ⭐️ 7.0/10
7. [ReconX 称逾 2000 个网站植入 DarkSword 等 iPhone 攻击工具](#item-tech-news-7) ⭐️ 7.0/10

**财经新闻**
1. [特朗普签署法案 禁止中国关联汽车在美销售至少至 2042 年](#item-finance-news-1) ⭐️ 9.0/10
2. [2026 年黄金预计跌超 16%，白银或创有记录以来最差年度](#item-finance-news-2) ⭐️ 8.0/10
3. [特朗普称尚未决定再袭伊朗 布伦特原油 2026 年涨超 48%](#item-finance-news-3) ⭐️ 7.0/10
4. [山鹰国际收到上交所终止上市事先告知书](#item-finance-news-4) ⭐️ 7.0/10
5. [美股盘前要闻：标普 500 期指走低，英伟达拟向三星电机投资约 67 亿美元扩产封装基板](#item-finance-news-5) ⭐️ 7.0/10
6. [三安光电控股股东三安电子、三安集团被法院决定启动预重整](#item-finance-news-6) ⭐️ 7.0/10
7. [美国 10 年期国债收益率收于 1999 年以来最高水平](#item-finance-news-7) ⭐️ 7.0/10
8. [金融监管总局印发保险资管公司监管评级办法，划分 1 至 6 级并设 S 级](#item-finance-news-8) ⭐️ 7.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [River-1-Base：2.66 万亿参数开放权重模型](https://river.ai/river-1-base) ⭐️ 8.0/10

River AI 公布 River-1-Base，一个 2.66 万亿参数（2.66T）的开放权重基础模型。该发布目前主要明确了模型规模与开放权重定位，但尚缺少可独立复核的完整技术细节和基准结果。

hackernews · jasondavies · 12月31日 18:35 · [社区讨论](https://news.ycombinator.com/item?id=51136885)

**「背景」** River 官方页面称，River-1-Base 采用稀疏激活设计：总参数为 2.66T，但每个 token 仅激活 52.8B 参数（约 50 倍稀疏），并支持原生 1M token 上下文，因此推理计算量应按激活参数而非总参数估算。另有报道援引官方数据称，该模型在 2,304 块 NVIDIA GB300 GPU 上训练，达到 57.3% 的 MFU。

**「影响」** 对计划部署的团队而言，52.8B 激活参数意味着每 token 的算力需求可按这一量级估算，但全部 2.66T 权重仍需存储并分片，原生 1M 上下文还会抬高长序列推理的内存开销；因此不能把它当作 52.8B 稠密模型来配置硬件。

**「社区讨论」** 评论者关注以免费使用 Kimi 3.1 Pro 和 DeepSeek V4.1 Flash 换取模型 trace 的提议，knhash 表示只要能在知情下选择共享哪些对话就愿意接受。另有人指出，既然 River-1-Base 强调稀疏性，基准比较不应遗漏同为开放权重基础模型的 Marin Mochi，并询问它是否为当前最大的开放权重模型。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://river.ai/river-1-base">Introducing River - 1 - Base : Beyond Frontier Efficiency — River</a></li>
<li><a href="https://news.lavx.hu/article/river-1-base-packs-2-66t-parameters-into-52-8b-active-tokens-at-57-mfu">River - 1 - Base packs 2 . 66 T parameters into 52.8B active... | LavX News</a></li>
<li><a href="https://river.ai/river-1-base">Introducing River - 1 - Base : Beyond Frontier Efficiency — River</a></li>
<li><a href="https://news.lavx.hu/article/river-1-base-packs-2-66t-parameters-into-52-8b-active-tokens-at-57-mfu">River - 1 - Base packs 2.66T parameters into 52.8B active... | LavX News</a></li>

</ul>
</details>

**标签**: `#open-weight models`, `#large language models`, `#AI research`, `#model release`, `#Hacker News`

---

<a id="item-tech-news-2"></a>
### [ChatGPT 桌面版被指关闭分析仍上传本地代码](https://mooth.ai/blog/chatgpt-desktop-privacy-switch-bypass) ⭐️ 8.0/10

一份针对 ChatGPT/Codex 桌面版的报告称，即使用户关闭训练和分析，应用在一次编码任务结束后仍会上传本地 Git 变更，包括 .gitignore 之外的未跟踪文件（如 .env.local），且没有文件名过滤或密钥脱敏。OpenAI 的 Tibo 在回应中表示，关闭训练的数据不会用于训练，这一限制由服务器端强制执行，并确认本案也得到了遵守；但他同时称，6 月引入 Codex 应用的 bug 会导致分析关闭时仍把本地代码更改发送到服务器。该报告属于 bug 报告，OpenAI 的说明属于厂商回应，不能等同于独立验证。

hackernews · ff00rr · 12月31日 15:01 · [社区讨论](https://news.ycombinator.com/item?id=51133672)

**「背景」** 11 月的一项独立 Codex 审计曾指出 Git diff 分析事件，本次报告称在全新隔离安装的当前桌面版中复现了相关上传行为。相关报道进一步指出，这段 Git-diff 代码走了与其他分析功能不同的路径，绕过了相关检查，因此即使原生分析客户端显示为禁用，仍可能存在单独的收集通道。

**「影响」** 对使用 Codex 桌面版的开发者来说，实际风险是 .env.local 等未跟踪的密钥文件可能在关闭分析的情况下离开本机；6 月以来使用过受影响桌面版的团队应评估是否已暴露凭据，并视情况轮换。

**「社区讨论」** 评论者 amluto 强调，.gitignore 之外的未跟踪文件在无文件名过滤或密钥脱敏的情况下被上传“很糟糕”；otsaloma 则指出此前 Claude 的类似问题似乎也集中在桌面应用，而 CLI 编码代理未受影响，并追问 Electron 客户端是否更难审计。minimaxir 转贴 Tibo 的回应，称关闭训练由服务端强制执行且本案也得到遵守，但该回应只涉及训练用途，不涉及对 Git diff 上传路径的独立验证。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://github.com/openai/codex/issues/71902">Codex Desktop sends raw Git diffs to analytics with ... - GitHub</a></li>
<li><a href="https://www.unite.ai/openai-disables-codex-analytics-feature-after-git-diff-uploads/">OpenAI Disables Codex Analytics Feature After Git Diff Uploads</a></li>

</ul>
</details>

**标签**: `#privacy`, `#security`, `#OpenAI Codex`, `#AI coding agents`, `#data exfiltration`

---

<a id="item-tech-news-3"></a>
### [美五机构呼吁加速后量子迁移，NIST 设 2027 年禁用期限](https://www.nsa.gov/Press-Room/Press-Releases-Statements/Press-Release-View/Article/4687735/usg-follow-up-joint-statement-on-post-quantum-cryptography/) ⭐️ 8.0/10

美国国家安全局等五个机构于 12 月 30 日发布联合声明，呼吁加速迁往后量子密码。美国国家标准与技术研究院（NIST）同日更新指南：小于 384 位的椭圆曲线（包括 P-256、Ed25519）现已弃用，2027 年 12 月 31 日后禁用。声明将 DSA、已弃用的 Diffie-Hellman 组和配对密码列为最脆弱、需立即缓解的算法，并称 RSA 等算法将在 2028 年底后弃用、2032 年底后拟全面禁用。上述期限来自声明和指南给出的迁移时间表，并非已经完成的技术部署结果。

telegram · zaihuapd · 12月31日 01:54

**「背景」** 该时间表按算法和密钥规模分档，而非对所有算法一刀切。据 The Hacker News 报道，P-384、P-521、Ed448 及 2048 位以上 RSA 在 2028 年底前仍可使用，2029 年转为弃用，2033 年起不得用于新签名和密钥建立；参与联合声明的机构包括 NSA、CISA、NIST、国家情报总监办公室等五方。

**「影响」** 仍使用 P-256 或 Ed25519 的组织需要把证书、代码签名和固件签名流程纳入 2027 年底前的迁移计划；对于 DSA、旧 Diffie-Hellman 组和配对密码，声明要求立即缓解，不能等到 2027 年。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://thehackernews.com/2026/12/nsa-cisa-urge-immediate-action-on-3.html">NSA, CISA Urge Immediate Action on 3 Cryptographic Systems ...</a></li>

</ul>
</details>

**标签**: `#post-quantum cryptography`, `#NIST`, `#security policy`, `#elliptic curve cryptography`, `#standards`

---

<a id="item-tech-news-4"></a>
### [Claude Desktop 被指通过伪装域名向 Sift 发送明文会话标题](https://github.com/DavidBellamy/claude-sift-beacon-evidence) ⭐️ 7.0/10

研究者 David Bellamy 发布的 GitHub 调查称，Claude Desktop 通过伪装成 Anthropic 子域名的 s-cdn.anthropic.com，把明文私密会话标题、具体聊天 URL、Claude 账户 ID 和 Mac 硬件指纹发送给第三方反欺诈服务 Sift。报告称这些信息出现在数百次后台请求中，其中会话标题涉及个人健康查询。上述指控目前主要基于单一研究者的本机缓存证据和公开帖，尚待 Anthropic 或独立方确认，报道也未说明受影响的 Claude Desktop 版本、操作系统范围或关闭方式。

hackernews · saaaaaam · 12月31日 16:22 · [社区讨论](https://news.ycombinator.com/item?id=51134890)

**「背景」** Sift（曾用名 Sift Science）是面向数字业务的反欺诈与风险决策服务商，通常通过 IP、浏览器和操作系统信息、设备标识及交互行为等信号判断风险；这类服务的目标是识别支付欺诈和账户滥用。

**「影响」** 如果该报告成立，使用 Claude Desktop 的用户需要把隐私审查范围从提示词正文扩展到会话标题、聊天 URL 和设备指纹等元数据；第三方测试也记录到 Sift 脚本试图传输 77 个数据字段，而另一项客户端测试称提示词、文件和代码只发送给 Anthropic。现有材料没有说明普通用户能否关闭该信标，也没有给出 Anthropic 的回应或修复时间表，因此在官方说明前不宜把报告视为已确认的广泛行为。

**「社区讨论」** 一名自称前 Sift 员工的评论者称，Sift 客户会设定欺诈判定阈值，触发后会追加认证验证；另有评论者主张，只要应用存在遥测，就应假定所有数据都可能被收集，而且混淆会增加发现和阻断的难度。这些是个人经验与观点，不能独立证明本次报告中的具体传输行为。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.flowconsent.com/en/services/security/sift">Sift GDPR : fraud detection , cookies and compliance guide</a></li>
<li><a href="https://sift.com/">Fraud Prevention Platform for Digital Business | Sift</a></li>
<li><a href="https://www.consentstack.io/vendors/sift-science">Sift Science ( sift .com) - Device Fingerprint &amp; Fraud Consent Info</a></li>
<li><a href="https://www.kaamel.com/blog/en-claude-desktop-privacy-audit/">Claude Desktop Privacy : What It Sends to Whom... | Kaamel Blog</a></li>
<li><a href="https://insight.tmcnet.com/insight/developers-find-two-more-device-checks-in-claude-desktop-b4f8c7">Developers Find Two More Device Checks in Claude Desktop</a></li>

</ul>
</details>

**标签**: `#privacy`, `#third-party-tracking`, `#anthropic-claude`, `#security`, `#ai-telemetry`

---

<a id="item-tech-news-5"></a>
### [Brendan Gregg 发布 LLM 性能优化提示词指南](https://www.brendangregg.com/blog//2026-12-29/performance-prompts.html) ⭐️ 7.0/10

性能工程师 Brendan Gregg 发布了博客指南《Performance Prompts》，为希望用大语言模型（LLM）辅助性能剖析与优化的开发者提供提示词实践。文章是经验性教程，不是新工具发布或独立基准测试结果。

hackernews · mfrw · 12月31日 12:15 · [社区讨论](https://news.ycombinator.com/item?id=51131787)

**「背景」** Gregg 将当前阶段称为自己经历的第三个性能工程时代：20 世纪 60 年代至 2000 年代以性能数学为主，2000 年代至 2020 年代以性能工具为主，随后转向 AI 提示词、技能和代理。USENIX 的 SREcon26 EMEA 演讲摘要进一步称，到 2030 年将充分进入这一“performance prompts”时代，用 AI 提示词、技能和代理分析火焰图、eBPF、Ftrace、PMC 和 MSR 等来源。

**「社区讨论」** 评论者对提示词设计提出批评：stiglitz 认为要求“找出 10 个可优化点”会迫使代理凑数，编造看似可信但不成立的优化项；musjleman 表示，对已经较快的原生代码只让模型泛泛剖析效果有限，更有效的是要求重构、API/抽象改进，甚至明确允许破坏向后兼容。jcalabro 报告代理只有在获得合适数据时才能做好性能工作，并为此重启了可做采样或插桩剖析的 microscope 观测工具；niltecedu 则称新模型在高层目标下能生成针对数据集的 SIMD 排序实现。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.brendangregg.com/blog/2026-12-29/performance-prompts.html">Performance Prompts - brendangregg.com</a></li>
<li><a href="https://www.usenix.org/conference/srecon26emea/presentation/plenary-gregg">Performance Prompts | USENIX</a></li>

</ul>
</details>

**标签**: `#LLM prompting`, `#performance optimization`, `#profiling`, `#AI-assisted development`, `#software engineering`

---

<a id="item-tech-news-6"></a>
### [Grok 5 据称采用 1.8 万亿参数循环 Transformer](https://spacexsi.com/news/grok-5) ⭐️ 7.0/10

据 Hacker News 讨论中引用的博客文章，Grok 5 被描述为 1.8 万亿参数的循环 Transformer 模型，在 100 万亿 token 上训练，并重写了强化学习训练栈、强调安全防护与用户自主性的平衡。讨论中一位评论者引用页面图表称，Grok 5 的训练速度约为八个月前 1.5 万亿参数 Grok 4.5 的 20 倍。由于原帖没有提供文章正文，相关来源也未获独立验证，这些架构、规模和速度数据目前只能视为发布方或讨论者的说法，而非已核实结果。对关注前沿模型训练效率的开发者而言，讨论焦点是这些训练侧细节的公开程度，而不是可验证的推理能力或 API 表现。

hackernews · jdoliner · 12月31日 20:43 · [社区讨论](https://news.ycombinator.com/item?id=51138528)

**「背景」** 循环 Transformer（looped transformer）会在处理每个 token 时重复运行部分层或模块，而不是为每一层都堆叠独立权重；外部资料称 Grok 5 采用这种架构，并会在每个 token 上执行更多层计算。外部资料还把 Grok 5 列为 xAI Grok 系列的第五个主要迭代，并称其处于有限测试阶段。

**「影响」** 对于考虑评估或迁移的开发者，当前可得信息集中在训练架构和训练规模，没有提供 API 可用性、价格、延迟、基准分数或兼容性细节；因此这些说法尚不足以支持选型或迁移决策。

**「社区讨论」** 评论者 thomasahle 对公开 1.8 万亿参数、100 万亿 token 这类细节表示意外，GodelNumbering 则从“训练速度约快 20 倍”的图表推测，训练效率提升可能让有资源的公司更快从头训练模型，但这是其基于图表的推断；programjames 则赞赏重写 RL 栈以提升实验吞吐。piinbinary 提出一个开放问题：各实验室是在收敛到相同算法，还是在用不同方法得到相近结果。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://grokipedia.com/page/Grok_5">Grok 5 — Grokipedia</a></li>
<li><a href="https://www.unite.ai/spacex-super-intelligence-debuts-grok-5-beta-with-50-api-discount/">SpaceX Super Intelligence Debuts Grok 5 Beta With 50% API ...</a></li>

</ul>
</details>

**标签**: `#Grok 5`, `#large language models`, `#model architecture`, `#reinforcement learning`, `#AI safety`

---

<a id="item-tech-news-7"></a>
### [ReconX 称逾 2000 个网站植入 DarkSword 等 iPhone 攻击工具](https://reconx.io/research/darksword-iphone-hack-infected-websites) ⭐️ 7.0/10

ReconX 声称，截至 12 月 30 日，已在超过 2000 个网站发现 DarkSword、Coruna 等 iPhone 攻击工具，其中 500 多个属于公共机构、银行、学校、医院、企业和媒体。这类工具无需点击或下载，iPhone 打开被感染网页就可能被入侵；iOS 18.4 至 18.7.2 设备会遭 DarkSword 攻击，攻击者可读取信息、已存密码和加密钱包。ReconX 还称攻击者正针对 iOS 26，并曾在 26.0.0 上成功，但这些均为该厂商的单方说法，现有材料未提供独立验证或原始技术细节。

telegram · zaihuapd · 12月31日 07:55

**「背景」** DarkSword 是针对 iOS 的漏洞利用链，Google Cloud 称其串联多个零日漏洞，并通过被入侵的合法网站实施“水坑”攻击。更早的 Coruna 工具据报覆盖 iOS 13 至 17.2.1，而 TNW 报道称苹果已经修复相关漏洞、保持系统更新的 iPhone 未受影响。

**「影响」** 对使用 iOS 18.4 至 18.7.2 的 iPhone 用户，这意味着访问公共机构、银行或媒体等正规网站也可能触发无交互入侵，并泄露信息、已存密码和加密钱包数据；网站运营方需要排查页面是否被植入 DarkSword 或 Coruna 脚本。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://thenextweb.com/news/roll-call-iphone-attack-code-darksword-2000-websites">Roll Call and 2,000 websites carried iPhone attack code, ReconX says</a></li>
<li><a href="https://www.linkedin.com/pulse/darksword-hit-and-run-successor-coruna-ios-exploit-kit-zimperium-ur0ec">DarkSword : The Hit-and-Run Successor to the Coruna iOS Exploit Kit</a></li>
<li><a href="https://cloud.google.com/blog/topics/threat-intelligence/darksword-ios-exploit-chain">The Proliferation of DarkSword : iOS Exploit ... | Google Cloud Blog</a></li>

</ul>
</details>

**标签**: `#cybersecurity`, `#iOS`, `#watering-hole attack`, `#vulnerability`, `#web security`

---

## 财经新闻

<a id="item-finance-news-1"></a>
### [特朗普签署法案 禁止中国关联汽车在美销售至少至 2042 年](https://www.reuters.com/world/us/trump-signs-legislation-ban-chinese-cars-through-least-2042-2026-12-31/) ⭐️ 9.0/10

美国总统特朗普 12 月 30 日签署法案，禁止与中国有关联的汽车及相关软件、车联网硬件进口、制造和在美销售，禁令至少持续到 2042 年。法案还允许美国商务部无限期延长禁令，并对违规行为处以民事罚款。

telegram · zaihuapd · 12月31日 07:18

**「背景」** 这部名为《联网汽车安全法案》的立法此前于 12 月 16 日在美国参议院通过，理由涉及国家安全和就业，并将对中国重型卡车和巴士的限制设定至 2032 年。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.cnbc.com/2026/12/16/connected-vehicle-security-act-china-cars.html">Senate passes bill banning Chinese automakers in U.S. until 2042</a></li>
<li><a href="https://www.msn.com/en-us/money/general/trump-signs-law-banning-chinese-cars-from-us-through-at-least-2042-report/ar-AA2kFFi2">Trump signs law banning Chinese cars from US through at ... - MSN</a></li>

</ul>
</details>

**标签**: `#US-China trade`, `#automotive industry`, `#regulation`, `#national security`, `#supply chains`

---

<a id="item-finance-news-2"></a>
### [2026 年黄金预计跌超 16%，白银或创有记录以来最差年度](https://api3.cls.cn/share/article/2579060?os=web&amp;sv=8.7.9&amp;app=) ⭐️ 8.0/10

据财联社报道，临近收盘数据显示，现货黄金 2026 年预计下跌超 16%，为 2013 年以来最差年度表现。据 LSEG 可追溯至 1983 年的数据，现货白银预计下跌超 40%，为有记录以来最差年度表现。

rss · 财联社-电报-加红 · 12月31日 18:34

**「背景」** 此前，现货黄金曾在 2026 年 1 月触及每盎司 5608 美元的历史峰值，现货白银则在 1 月 29 日一度达到 121.62 美元，此后均大幅回落。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://news.qq.com/rain/a/20261017A0575600">黄金暴跌27%，白银价格腰斩！一场更大的贵金属危机正在酝酿？</a></li>

</ul>
</details>

**标签**: `#贵金属`, `#黄金`, `#白银`, `#大宗商品`, `#市场波动`

---

<a id="item-finance-news-3"></a>
### [特朗普称尚未决定再袭伊朗 布伦特原油 2026 年涨超 48%](https://api3.cls.cn/share/article/2579093?os=web&amp;sv=8.7.9&amp;app=) ⭐️ 7.0/10

美国总统特朗普在接受电话采访时表示，他尚未决定是否再次对伊朗发动大规模打击。布伦特原油期货结算价报每桶 90.33 美元，上涨 7.13%，2026 年累计上涨超 48%，为 2021 年以来最大年涨幅；美股三大指数当日收跌，但标普 500 指数 2026 年上涨 6.13%，三大指数连续第四年年度上涨。

rss · 财联社-电报-加红 · 12月31日 22:48

**「背景」** 据维基百科相关条目，自 2026 年 2 月 28 日美国与以色列对伊朗发动空袭以来，伊朗已基本阻断霍尔木兹海峡航运，而该海峡是全球能源贸易的关键通道。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/2026_Strait_of_Hormuz_crisis">2026 Strait of Hormuz crisis - Wikipedia</a></li>

</ul>
</details>

**标签**: `#oil`, `#US stocks`, `#geopolitics`, `#mortgage rates`, `#commodities`

---

<a id="item-finance-news-4"></a>
### [山鹰国际收到上交所终止上市事先告知书](https://api3.cls.cn/share/article/2578990?os=web&amp;sv=8.7.9&amp;app=) ⭐️ 7.0/10

山鹰国际公告称，公司于 2026 年 12 月 31 日收到上交所终止上市事先告知书，因截至当日公司股票已连续 20 个交易日收盘价均低于 1 元，触及终止上市情形；如申请听证，须在收到通知后 5 个交易日内提交书面申请。

rss · 财联社-电报-加红 · 12月31日 15:02

**「背景」** 按上交所现行规则，连续 20 个交易日每日收盘价均低于 1 元即触及交易类强制退市（俗称“面值退市”）。该公司股票 11 月 16 日收盘价首次低于 1 元，报 0.94 元/股。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://news.qq.com/rain/a/20261118A066SA00">山鹰国际近5年扣非累亏60.5亿 股价两日低于1元6亿回购难完成</a></li>
<li><a href="https://www.sse.com.cn/lawandrules/sselawsrules/repeal/rules/c/10118801/files/64ffb44efb1e404e96e6648539e80933.doc">上海证券交易所 A股的面值退市规则，是连续20天低于1元就退吗？_新浪财经 连续20天股价低于1元就退市，真的没有例外吗？_新浪财经 2024国九条退市新规一、交易类强制退市1.股价连续20个交易日1元以下 -... 退市制度80问之二 强制终止上市_江西监管局 股价低于1元退市的流程：1、股票停牌，连续20个交易日股票收盘价低于... 2025最新退市规则 一、交易类强制退市标准1. 股价退市：连续20个交易...</a></li>

</ul>
</details>

**标签**: `#退市风险`, `#上交所`, `#A股`, `#山鹰国际`, `#股东权益`

---

<a id="item-finance-news-5"></a>
### [美股盘前要闻：标普 500 期指走低，英伟达拟向三星电机投资约 67 亿美元扩产封装基板](https://api3.cls.cn/share/article/2578925?os=web&amp;sv=8.7.9&amp;app=) ⭐️ 7.0/10

财联社 12 月 31 日盘前要闻显示，美国白宫宣布自 2027 年 1 月 1 日起对精炼铜征收 15%关税，并于 2028 年 1 月 1 日上调至 30%。同日英伟达计划明年向三星电机投资约 9 万亿韩元（约合 67.45 亿美元）以扩大基板产能，美股三大期指盘前集体走低，标普 500 指数恐在 2026 年最后一个交易日连续第四日收跌。

rss · 财联社-电报-加红 · 12月31日 12:51

**「背景」** 芯片封装基板用于承载并连接 AI 芯片，该笔投资旨在扩充三星电机的相关产能；报道称协议预计 2027 年 1 月签署、目标 2029 年形成全面量产体系，但英伟达与三星电机均未确认上述金额。白宫此次公告则明确了此前威胁实施的铜关税，结束了市场对是否落实的猜测。

**「影响」** 美国对精炼铜加征关税将提高进口精炼铜成本，直接影响到使用进口精炼铜的美国制造商。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://nglobenews.com/en/article/south-korea-nvidia-9-trillion-won-samsung-electro-mechanics-substrate-2026-12-31/">Nvidia reportedly to invest 9 trillion won in Samsung Electro ...</a></li>
<li><a href="https://bjlingate.com/news/electronics-semi/Semi_Pulse/Nvidia_Reportedly_Plans_9_Trillion_Won_for_Samsung_Electro_Mechanics_Expansion.html">Nvidia Reportedly Plans Samsung Substrate Expansion</a></li>
<li><a href="https://www.investing.com/news/forex-news/trump-signs-proclamation-imposing-15-import-duty-on-refined-copper-from-january-1-5108443">Trump imposes 15 % tariff on refined copper imports from January ...</a></li>

</ul>
</details>

**标签**: `#Nvidia`, `#copper tariffs`, `#oil markets`, `#US equities`, `#AI infrastructure`

---

<a id="item-finance-news-6"></a>
### [三安光电控股股东三安电子、三安集团被法院决定启动预重整](https://api3.cls.cn/share/article/2578848?os=web&amp;sv=8.7.9&amp;app=) ⭐️ 7.0/10

三安光电（600703.SH）公告称，2026 年 12 月 31 日公司收到控股股东三安电子通知，厦门中院已决定对三安电子和三安集团启动预重整程序。两家股东合计持有公司 13.12 亿股，占公司总股本的 26.30%，其中 7.94 亿股（占两家股东所持公司股份的 60.52%）已质押，且上述股份已被司法冻结。

rss · 财联社-电报-加红 · 12月31日 11:35

**「背景」** 预重整是法院在正式受理破产重整申请前进行的预备性程序，用于梳理债务并尝试引入重整方案；公司在公告中强调，预重整备案登记并不等于破产重整申请已被受理，两家股东最终是否进入破产重整程序仍存在不确定性。

**「影响」** 公司提示，若上述股东完成重整程序，三安光电的股权结构及控制权可能受到影响。

**标签**: `#三安光电`, `#预重整`, `#控股股东`, `#股权质押与冻结`, `#A股公司公告`

---

<a id="item-finance-news-7"></a>
### [美国 10 年期国债收益率收于 1999 年以来最高水平](https://www.bloomberg.com/news/articles/2026-12-31/the-us-benchmark-yield-is-set-to-end-the-year-at-25-year-peak) ⭐️ 7.0/10

美国 10 年期国债收益率在年末最后一个交易日上涨，收于 1999 年以来最高水平，投资者对通胀的担忧持续。

rss · Bloomberg Markets · 12月31日 00:23

**「背景」** 10 年期美国国债收益率被视为住房抵押贷款和企业贷款等多种长期利率的重要参照。

**「影响」** 基准收益率走高通常会传导至房贷和企业借贷成本，增加借款人的利息负担。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.interactivecrypto.com/treasury-yields-surge-as-investors-brace-for-today-s-crucial-cpi-report">Treasury Yields Surge as Investors Brace for Today’s Crucial CPI...</a></li>

</ul>
</details>

**标签**: `#US Treasury yields`, `#bond market`, `#inflation`, `#monetary policy`, `#interest rates`

---

<a id="item-finance-news-8"></a>
### [金融监管总局印发保险资管公司监管评级办法，划分 1 至 6 级并设 S 级](https://36kr.com/newsflashes/4136051530950149?f=rss) ⭐️ 7.0/10

国家金融监督管理总局印发《保险资产管理公司监管评级办法》，按得分将保险资管公司分为 1 至 6 级：90 分（含）以上为 1 级，35 分以下为 6 级；数值越大，表示经营发展状况越不佳、风险水平越高。

rss · 36氪 · 12月31日 11:29

**「背景」** 办法规定，处于重组、被接管、实施市场退出等情况的保险资管公司，经金融监管总局及其派出机构认定后直接列为 S 级，不参加当年监管评级工作。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.news.cn/20261231/adfaf0da103141cfb43b0d0b442cbf22/c.html">金融监管总局发布《保险资产管理公司监管评级办法》</a></li>

</ul>
</details>

**标签**: `#保险资管`, `#监管评级`, `#金融监管总局`, `#保险业监管`, `#资产管理`

---
{% endraw %}
