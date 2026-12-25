---
layout: default
title: "Horizon Summary: 2026-12-25 (ZH)"
date: 2026-12-25
lang: zh
---

{% raw %}
> 从 89 条内容中筛选出 9 条重要资讯。

---

**科技新闻**
1. [vLLM v0.36.0 发布，扩展模型、注意力与硬件后端](#item-tech-news-1) ⭐️ 8.0/10
2. [Anacron 2.3-46 至 2.3-53 被植入后门](#item-tech-news-2) ⭐️ 8.0/10
3. [AirDrop 零点击攻击链源自 TLS 漏洞与 PDF 查看器问题](#item-tech-news-3) ⭐️ 8.0/10
4. [《The Grug Brained Developer》：管理软件复杂度的实用讽刺](#item-tech-news-4) ⭐️ 7.0/10
5. [ZeroTier 披露未授权访问，建议重建网络并迁移设备](#item-tech-news-5) ⭐️ 7.0/10
6. [日本数字厅系统遭非法访问，约 30 万人信息或外泄](#item-tech-news-6) ⭐️ 7.0/10

**财经新闻**
1. [证监会与央行、国资委、金融监管总局交流资本市场稳市机制](#item-finance-news-1) ⭐️ 7.0/10
2. [西安奕材拟投约 97 亿元建合肥硅材料基地、约 60 亿元扩产武汉](#item-finance-news-2) ⭐️ 7.0/10
3. [高盛预计 AI 热潮将推高电脑和手机价格至 2027 年底](#item-finance-news-3) ⭐️ 7.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [vLLM v0.36.0 发布，扩展模型、注意力与硬件后端](https://github.com/vllm-project/vllm/releases/tag/v0.36.0) ⭐️ 8.0/10

vLLM 发布 v0.36.0，包含 1,055 个提交、来自 427 名贡献者，新增 Qwen4 MoE（覆盖 NVIDIA、AMD ROCm 与 Intel XPU）以及 Molmo3、Cohere Transcribe 2.0、SigLIP2 NaFlex 等模型、语音和嵌入支持。该版本在引擎核心加入 Hopper SM90 上基于 FlashAttention 4 的原生 FP8-KV 注意力、NVFP4 KV cache、\`--attention-backend CAKE\` 与 Intel XPU 的 \`XPU\_ATTN\` 后端，并扩充 ROCm 和 XPU 适配。发布说明还列出 NVIDIA 性能改进，包括 GLM-5.3-Flash 专用解码在 Hopper 上提升 11.8–12.0% 端到端吞吐、约 3 倍快的 Triton top-k/top-p 采样器；这些数字来自发布说明，未附独立复现信息。Rust 前端新增 Anthropic \`/v1/messages\` 与 \`/v1/responses/render\` 等接口，打包方面默认 CUDA Docker 镜像使用 CUDA 13.2 和 Python 3.14，并另提供 ROCm 10.1、CPU、XPU 镜像。

github · khluu · 12月25日 10:21

**「背景」** vLLM 是开源大模型推理引擎。它通过注意力后端和 KV cache 管理推理过程中的键值状态，不同的数据类型、后端实现与硬件平台会影响显存占用、模型兼容性和吞吐，这也是理解本次版本变更的基础。

**「影响」** 升级到 v0.36.0 时需按平台调整安装来源：默认 CUDA Docker 镜像为 CUDA 13.2/Python 3.14，ROCm 10.1、XPU 和 CPU 使用各自镜像或索引；使用 Rust 前端的部署还需注意 \`oss-harmony\` 已被原生 gpt-oss Harmony 渲染器和统一解析器取代。

**标签**: `#LLM inference`, `#vLLM`, `#release notes`, `#kv cache`, `#multimodal`

---

<a id="item-tech-news-2"></a>
### [Anacron 2.3-46 至 2.3-53 被植入后门](https://codon.org.uk/~mjg59/blog/p/anacron-was-backdoored-what-now/) ⭐️ 8.0/10

谷歌安全团队在审计 Debian 软件包时发现，anacron 2.3-46 至 2.3-53 被植入后门，攻击者可借此以 root 权限运行一个特定的 4 KB 载荷。后门自 2025 年 12 月起藏在错误修复代码中，载荷内容尚不明确，推测用于加载更多代码；团队称已在本地验证其可用，并于 12 月 23 日通报 Debian。

hackernews · todsacerdoti · 12月25日 03:05 · [社区讨论](https://news.ycombinator.com/item?id=51045657)

**「背景」** Anacron 是 Debian 等发行版的基础周期性任务组件，其上游改动会进入多个下游发行版仓库。该后门自 2025 年 12 月进入上游，直到谷歌在审计 Debian 包时才发现；相关漏洞被追踪为 CVE-2026-159651。

**「影响与处置」** 对该后门而言，本地攻击者需要提供与内嵌指纹匹配的文件，才能借载荷提升至 root 权限。Debian 稳定版和 Ubuntu LTS 不受影响；披露时 Debian testing 带有受影响的 2.3-53，而标准 Debian 13 稳定版不在范围内。运行 Debian testing/sid 或基于这些分支的发行版的管理员应核对 anacron 版本，并切换到不受影响的构建。

**「社区讨论」** 评论主要围绕人工评审容量与自动化检测：有人报告把补丁交给中档 LLM 即可标出异常，最低档模型甚至在未看源码时从二进制发现后门，并指出提交里的高熵字符串本应被简单静态分析或密钥泄露扫描器捕获；另有人引用评审代理平均只读约 8% 代码的数据，主张在合并前加入带安全评分的自动阻断。还有评论补充，2.3-46 至 2.3-53 比 Debian 稳定版更新，非 testing/sid 的 Debian 用户不受影响，但 Ubuntu 26.10 和 Kali Linux 确实发布过受影响包。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://thehackernews.com/2026/12/google-uncovers-linux-backdoor-hidden.html">Google Uncovers Linux Backdoor Hidden in Anacron Package...</a></li>
<li><a href="https://www.bleepingcomputer.com/news/security/google-finds-year-old-anacron-backdoor-affecting-debian-ubuntu-kali-linux/">Google finds year-old Anacron backdoor affecting Debian , Ubuntu...</a></li>
<li><a href="https://seclists.org/oss-sec/2026/q4/1312">oss-sec: backdoor in upstream anacron since Dec 2025</a></li>
<li><a href="https://www.tenable.com/blog/cve-2026-159651-frequently-asked-questions-about-the-anacron-supply-chain-backdoor">CVE-2026-159651: anacron backdoor FAQ (Debian, Kali, Ubuntu ...</a></li>
<li><a href="https://cybersecuritynews.com/debian-anacron-backdoor/">Google Uncovers Year-Old Backdoor in Debian’s Anacron That ...</a></li>

</ul>
</details>

**标签**: `#supply chain security`, `#open source security`, `#backdoors`, `#vulnerability analysis`, `#software maintenance`

---

<a id="item-tech-news-3"></a>
### [AirDrop 零点击攻击链源自 TLS 漏洞与 PDF 查看器问题](https://calif.io/research/airdrop) ⭐️ 8.0/10

一项安全研究披露了针对 iOS AirDrop 的完整零点击攻击链，该链将一个 TLS 漏洞与 PDF 查看器问题串联起来。评论者称相关漏洞已在 iOS 27.3.1 中修复。由于条目未附完整研究内容，具体攻击前提和修复细节仍不明确。

hackernews · tech234a · 12月24日 21:42 · [社区讨论](https://news.ycombinator.com/item?id=51043148)

**「背景」** Calif 的研究页面称，即使 AirDrop 的安全设置设为“仅限联系人”，也可能被滥用于零点击攻击，并且其展示的完整零点击链面向 iOS 27.3。该页面还列出 PDF 查看器漏洞之后独立的沙箱逃逸与内核利用阶段，说明利用链并非只依赖单一 PDF 解析缺陷。

**「影响」** 苹果已在 iOS 27.3.1 中修复编号为 CVE-2026-114015 的证书缺陷，但随附公告只把风险描述为流量拦截；据 Calif 的研究，该缺陷可让设为“仅限联系人”的 iPhone 在无点击情况下通过 AirDrop 打开 PDF。尚未升级到 iOS 27.3.1 的设备仍应优先安装该更新，公告的风险描述也可能让用户低估实际攻击面。

**「社区讨论」** 有评论者质疑 iOS 27.3.1 的补丁是否彻底，称其似乎只在 i == 0 时将畸形证书视为致命错误，而在 i &gt; 0 时仍会静默跳过。另有评论者追问关闭 AirDrop 接收是否仍会被攻击，以及 PDF 查看器为何缺少足够的沙箱隔离。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://calif.io/research/airdrop">A full 0 - click AirDrop chain from a TLS bug , plus a second attack...</a></li>
<li><a href="https://news.ycombinator.com/item?id=51043148">A full 0 - click AirDrop chain from a TLS bug | Hacker News</a></li>
<li><a href="https://thehackernews.com/2026/12/researchers-exploit-ios-certificate.html">iOS Certificate Flaw Could Let Nearby Attackers Force iPhones to...</a></li>

</ul>
</details>

**标签**: `#security`, `#iOS`, `#AirDrop`, `#vulnerability research`, `#exploit chain`

---

<a id="item-tech-news-4"></a>
### [《The Grug Brained Developer》：管理软件复杂度的实用讽刺](https://grugbrain.dev/) ⭐️ 7.0/10

黑客新闻上出现的是对 2022 年文章《The Grug Brained Developer》的重新讨论，而不是新的软件发布或技术变更。这篇幽默而内容扎实的文章面向关心软件设计与开发实践的读者，讨论如何管理软件复杂度并做出务实的工程决策。

hackernews · tosh · 12月25日 13:35 · [社区讨论](https://news.ycombinator.com/item?id=51049398)

**「背景」** 文章把复杂度描述成会经由善意但缺乏警惕的开发者和管理者渗入代码库的“精神恶魔”，并主张在系统形态尚未稳定时推迟抽象、偏好能交付大部分价值的简单方案，同时重视可调试性、日志和集成测试。它因此常被概括为一种以控制复杂度为核心的讽刺式工程哲学。

**「社区讨论」** vanyle 认为它可能是初级程序员入职时最该先读的文章，而 vnorilo 提出另一种看法：许多“意大利面条式”代码库往往源于过多直截了当的简单增量改动，以及抽象和架构不足，而非抽象过度。joshwarwick15 还提到自己曾写过一篇 AI 附录，作为当时 LLM 编程状况的记录。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://grugbrain.dev/">The Grug Brained Developer</a></li>
<li><a href="https://tldr.tech/story/33bad2fd-6b49-42c5-a1e8-f07d8cac7603">The Grug Brained Developer - TLDR</a></li>
<li><a href="https://bytesprint.io/blog/grug-brained-developer">Grug Brained Developer Explained: Why Simple Code Wins</a></li>

</ul>
</details>

**标签**: `#software-engineering`, `#complexity`, `#software-design`, `#programming-culture`, `#satire`

---

<a id="item-tech-news-5"></a>
### [ZeroTier 披露未授权访问，建议重建网络并迁移设备](https://status.zerotier.com/posts/details/PEAUZTB) ⭐️ 7.0/10

ZeroTier 在状态页披露，公司于 2026 年 12 月 21 日发现系统遭未授权访问，初步认定访问发生在 12 月 18 日至 22 日，涉及内部网络、数据库、有限账单数据，代码仓库也可能受影响。公司称攻击者可能接触托管控制器密钥，从而篡改用户网络配置，但尚无法确认密钥是否被访问，也没有证据显示已发生篡改。ZeroTier 建议用户新建网络并迁移全部设备、重置多因素认证，并留意账户异常。

hackernews · deepspace · 12月25日 02:49 · [社区讨论](https://news.ycombinator.com/item?id=51045551)

**「背景」** ZeroTier 通过托管控制器为用户网络下发配置和策略；如果控制器密钥被非法获取，攻击者就可能改动网络设置，这也是官方建议重建网络的原因之一。

**「影响」** 对使用 ZeroTier 托管控制器的用户而言，按官方建议需要新建网络并迁移所有设备、重置多因素认证；由于托管控制器密钥是否被访问仍无法确认，继续使用旧网络配置存在潜在风险。

**「社区讨论」** 有评论者建议借重建网络之机改用自建控制器（如自托管 ZeroTier 控制器或 ztnet），理由是控制器与 rendezvous 系统分离、客户端无需自定义控制器端点；同时有人指出免费套餐只允许一个网络，重建前需先删除旧网络，并询问 ZeroTier 能否放宽限制。另有评论者询问 ZeroTier 是否缺少类似 Tailscale Tailnet Lock、需由已有设备批准新设备的机制。

**标签**: `#security-incident`, `#zerotier`, `#networking`, `#self-hosting`, `#sd-wan`

---

<a id="item-tech-news-6"></a>
### [日本数字厅系统遭非法访问，约 30 万人信息或外泄](https://www.digital.go.jp/press/20261225_01) ⭐️ 7.0/10

日本数字厅 12 月 25 日公布，其运营的 Mynaportal 电子申请系统和法人设立一站式服务遭到外部非法访问，约 30 万人的姓名、住址等个人信息可能外泄，其中包括约 9000 人的个人编号和 1.1 万人的账户号码。数字厅在 12 月 19 日检测到异常并于当天停用相关服务，目前尚未确认二次损害，正争取明年 1 月尽早恢复，并称上述人数可能随调查变化。

telegram · zaihuapd · 12月25日 09:10

**「背景」** 据 MBC 南日本放送报道，日本政府基干网络系统今年 9 月也曾遭非法访问，约 24 万件政府职员个人信息可能流出。另有报道称，数字厅此次公布是今年第三次此类公布。

**「影响」** 对依赖这些系统办理电子申请或法人设立手续的用户而言，相关服务自 12 月 19 日起停用，恢复仍以明年 1 月尽早为目标；同时，约 9000 人的个人编号和 1.1 万人的账户号码被列入可能外泄范围，受影响者需关注数字厅后续通知，并对借个人信息进行冒名联系或钓鱼的行为保持警惕。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://news.yahoo.co.jp/articles/d08f8b216f1c53f2441b8d93b0a7fdb8da499cf7">30 ... - Yahoo!ニュー ス</a></li>
<li><a href="http://blog.esuteru.com/archives/10597221.html">【悲 报 】 マ イ ナ ポ ー タ ル に 不 正 ア ク セ ス ！ マ イ ナ ンバー含む 30 ...</a></li>

</ul>
</details>

**标签**: `#cybersecurity`, `#data breach`, `#government IT`, `#privacy`, `#Japan`

---

## 财经新闻

<a id="item-finance-news-1"></a>
### [证监会与央行、国资委、金融监管总局交流资本市场稳市机制](https://api3.cls.cn/share/article/2573220?os=web&amp;sv=8.7.9&amp;app=) ⭐️ 7.0/10

中国证监会主席吴清近日带队分别与中国人民银行、国务院国资委、金融监管总局交流，各方表示将进一步完善资本市场稳市机制，并谋划出台更多增量政策。会谈提出优化中央汇金公司类“平准基金”功能、完善保险资金和年金基金入市政策，但报道未公布具体措施、规模或时间表。

rss · 财联社-电报-加红 · 12月25日 11:27

**「背景」** 中央汇金公司在 2025 年 4 月首次明确其类“平准基金”定位，用来指其在市场波动时稳定股市的角色；此前中国人民银行于 2024 年 10 月推出首期操作规模 5000 亿元的证券、基金、保险公司互换便利，作为支持资本市场的结构性货币政策工具。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://m.163.com/dy/article/JT53MQH105568W0A.html">m.163.com/dy/article/JT53MQH105568W0A.html</a></li>
<li><a href="https://baike.baidu.com/item/%E8%AF%81%E5%88%B8%E3%80%81%E5%9F%BA%E9%87%91%E3%80%81%E4%BF%9D%E9%99%A9%E5%85%AC%E5%8F%B8%E4%BA%92%E6%8D%A2%E4%BE%BF%E5%88%A9/64984310">证券、基金、保险公司互换便利 - 百度百科</a></li>

</ul>
</details>

**标签**: `#capital-market policy`, `#China securities regulation`, `#central bank coordination`, `#market stabilization fund`, `#institutional investors`

---

<a id="item-finance-news-2"></a>
### [西安奕材拟投约 97 亿元建合肥硅材料基地、约 60 亿元扩产武汉](https://api3.cls.cn/share/article/2573198?os=web&amp;sv=8.7.9&amp;app=) ⭐️ 7.0/10

西安奕材\(688783.SH\)公告称，拟与合肥经开区管委会及相关投资方共同投资约 97 亿元建设合肥硅材料基地，规划产能约 50 万片/月，生产集成电路用 12 英寸硅单晶抛光片及外延片。公司同日公告，拟追加约 60 亿元扩产武汉基地，实施后武汉地区同类硅片产能合计将超过 100 万片/月。

rss · 财联社-电报-加红 · 12月25日 10:55

**「背景」** 12 英寸硅片是目前业界最主流的规格，据 SEMI 统计，其贡献了 2024 年全球所有规格硅片出货面积的 75%以上。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://data.eastmoney.com/notices/detail/688783/AN202510211766370152.html">data.eastmoney.com/notices/detail/ 688783 /AN202510211766370152....</a></li>

</ul>
</details>

**标签**: `#semiconductor materials`, `#silicon wafers`, `#capital expenditure`, `#capacity expansion`, `#China`

---

<a id="item-finance-news-3"></a>
### [高盛预计 AI 热潮将推高电脑和手机价格至 2027 年底](https://www.businessinsider.com/goldman-sachs-ai-inflation-computers-smartphones-prices-2026-12) ⭐️ 7.0/10

高盛首席美国经济学家戴维·梅里克（David Mericle）预测，AI 数据中心对内存芯片的需求将在 2027 年底前把个人电脑价格推高约 10%、智能手机价格推高约 5%。他同时预计，AI 相关成本将在未来一年使美国个人消费支出（PCE）通胀率额外上升约 0.15 个百分点。

telegram · zaihuapd · 12月25日 06:03

**「背景」** 内存芯片是电脑和手机的关键部件；据彭博行业研究数据，2025 年数据中心对动态随机存取存储器（DRAM）的需求已占全球消费量约 50%，高于五年前的 32%，AI 基础设施扩张因此挤占了消费电子可用的芯片供应。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.bloomberg.com/graphics/2026-ai-boom-memory-chip-shortage/">Why AI -Driven Memory Chip Shortage is Making Technology More...</a></li>

</ul>
</details>

**标签**: `#AI hardware demand`, `#memory chips`, `#consumer electronics prices`, `#US inflation`, `#Goldman Sachs forecast`

---
{% endraw %}
