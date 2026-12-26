---
layout: default
title: "Horizon Summary: 2026-12-26 (ZH)"
date: 2026-12-26
lang: zh
---

{% raw %}
> 从 82 条内容中筛选出 7 条重要资讯。

---

**科技新闻**
1. [vLLM v0.36.0 发布：新增 FP8 与 NVFP4 KV 缓存及多种量化注意力后端](#item-tech-news-1) ⭐️ 8.0/10
2. [Freenet 1.0 发布：Rust 重写并采用 WebAssembly](#item-tech-news-2) ⭐️ 8.0/10
3. [谷歌发现 Debian anacron 包被植入后门，可 root 执行载荷](#item-tech-news-3) ⭐️ 8.0/10
4. [Grug Brained Developer：用原始人幽默谈软件复杂度](#item-tech-news-4) ⭐️ 7.0/10
5. [日本数字厅系统遭非法访问，约 30 万人个人信息或外泄](#item-tech-news-5) ⭐️ 7.0/10

**财经新闻**
1. [商务部回应美方拟签署出口管制现代化法案：坚决反对并将反制](#item-finance-news-1) ⭐️ 7.0/10
2. [西安奕材拟投约 97 亿元建合肥 12 英寸硅片基地，并追加约 60 亿元扩产武汉](#item-finance-news-2) ⭐️ 7.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [vLLM v0.36.0 发布：新增 FP8 与 NVFP4 KV 缓存及多种量化注意力后端](https://github.com/vllm-project/vllm/releases/tag/v0.36.0) ⭐️ 8.0/10

vLLM 发布 v0.36.0，本次发布包含 1,055 个提交与 427 名贡献者（其中 107 名为新贡献者）。在注意力与 KV 缓存方面，该版本通过 FlashAttention 4 在 Hopper SM90 上实现原生 FP8-KV 注意力，新增用于全注意力层的 NVFP4 KV 缓存并与滑动窗口层的 FP8 搭配，还增加 \`--attention-backend CAKE\`（FlashInfer Cake FMHA）选项以及 Intel XPU 的 \`XPU\_ATTN\` 后端与可扩展 KV 缓存。模型支持覆盖 Qwen4 MoE（CUDA、ROCm、XPU，含 RedHat NVFP4 与 DGX Spark 配置）、Amazon-FMR Ergo、Molmo3 多模态、Cohere Transcribe 2.0 与 SigLIP2 NaFlex 嵌入模型等；规格化解码方面新增 ZAYA1.5-8B-Diffusion 自投机解码、独立 Cohere DSpark draft 与分层 LM head。发布还给出 ROCm 10.1 镜像的升级内容（包括 PyTorch 2.14、AITER v0.1.31.post1 与 \`amd-kernels v20261201.00\`）、DeepEP 的进程内通信死锁修复，以及 Rust 前端对 Anthropic \`/v1/messages\` 与 \`/v1/responses/render\` 的支持。默认的 PyPI wheel 与 Docker 镜像基于 CUDA 13.2，同时提供 ROCm 10.1、CPU 和 XPU 镜像。

github · khluu · 12月25日 10:21

**「背景」** vLLM 是广泛使用的开源大语言模型推理引擎，核心优化之一是分页 KV 缓存，因此 KV 缓存的量化精度与注意力后端可直接决定长上下文场景的显存占用与吞吐。此前 vLLM 对 KV 缓存的支持以 FP8 和按硬件区分的注意力内核为主；本次发布把 NVFP4（仅用于全注意力层）与 FP8（滑动窗口层）组合起来，并为 Hopper SM90 提供原生 FP8-KV 的 FlashAttention 4 路径。

**「影响与升级注意」** 对部署方而言，SM90（Hopper）用户现在可以选择原生 FP8-KV 的 FlashAttention 4 路径，也可对全注意力层启用 NVFP4 KV 缓存来进一步压缩显存；使用 CAKE 需要改用 \`--attention-backend CAKE\` 显式指定，并按发布说明从 FlashInfer 取用对应内核。升级时需注意发行形态的变化：默认 pip 与 Docker 已切换到 CUDA 13.2，wheel 采用 \`cp311-abi3\` 标记；ROCm 版本需通过 0.36.0 对应的 rocm101 索引或镜像获取，XPU 应用 uv 的索引配置说明来安装。

**标签**: `#vLLM`, `#LLM inference`, `#KV cache`, `#quantization`, `#release`

---

<a id="item-tech-news-2"></a>
### [Freenet 1.0 发布：Rust 重写并采用 WebAssembly](https://freenet.org/about/news/freenet-1-0/) ⭐️ 8.0/10

Freenet 1.0 已发布，这是 Ian Clarke 的去中心化网络平台的新版本。评论者指出，当前项目与 2000 年代初的同名项目并非同一实现：原项目已更名为 Hyphanet，仍以 Java 实现；新版则用 Rust 重写，并采用基于 WebAssembly 的设计。现有材料未提供官方功能清单或兼容性说明。

hackernews · theanonymousone · 12月25日 18:01 · [社区讨论](https://news.ycombinator.com/item?id=51052051)

**「背景」** Freenet 是 Ian Clarke 主导、面向无服务器应用的去中心化平台。其官方发布页将 1.0 的发布日期标为 2026 年 12 月 25 日；外部报道称，该项目已实际运行一年，并从实验阶段转入稳定状态。

**「影响」** 对考虑试用的 macOS 用户而言，现有用户报告提示清理流程可能不完整：运行 \`freenet service uninstall\` 并关闭应用后服务仍在运行，且会留下 root 所有的符号链接，需要手动移除。

**「社区讨论」** 有评论认为，如果 Freenet 不能提供强匿名性，它就缺乏相对于现有互联网的独特卖点。另有评论肯定其 WebAssembly 路线，但批评各平台各自定义 ABI，增加了工具链的适配难度。

<details><summary>参考链接</summary>
<ul>
<li>Freenet 1.0 | Freenet</li>
<li>Freenet reaches 1.0 after a year live, promising app compatibility | Global Eye 24</li>
<li>Ian Clarke Releases Freenet 1.0 as Decentralized Web Alternative — TechNewsReel</li>

</ul>
</details>

**标签**: `#Freenet`, `#decentralized networking`, `#peer-to-peer`, `#Rust`, `#WebAssembly`

---

<a id="item-tech-news-3"></a>
### [谷歌发现 Debian anacron 包被植入后门，可 root 执行载荷](https://www.openwall.com/lists/oss-security/2026/12/24/12) ⭐️ 8.0/10

谷歌安全团队称在审计 Debian 软件包时发现 anacron 被植入后门，影响 2.3-46 至 2.3-53 版本，攻击者可借此让一段 4 KB 的载荷以 root 权限运行。该后门自 2025 年 12 月起存在，藏在一段错误修复代码中，载荷内容未知，团队推测其用途是加载更多代码。团队表示已在本地验证该后门可用，并于 12 月 23 日通报 Debian。

telegram · zaihuapd · 12月25日 04:40

**「背景」** anacron 是 Linux 上的按时间周期执行任务的调度工具，类似 cron，但面向并非持续开机的系统。据 The Hacker News 与 Tenable 引述的公开信息，该后门被编号为 CVE-2026-159651，除 Debian 外还涉及 Ubuntu 26.10（Stonking）中的 2.3-50ubuntu1，触发条件包括用户能够在 /tmp 创建匹配特定 SHA-256 哈希的内容（tool-2-1、tool-2-2）。MalwareTips 的报道称，这项改动于 2025 年 12 月引入，谷歌安全研究员 Charlie Schaezlein 在 oss-security 邮件列表上公布了此事（tool-2-3）。

**「影响」** 使用 Debian unstable、testing 或 experimental 分支以及 Ubuntu 26.10 中 anacron 的用户应尽快升级：The Hacker News 报道称，Ubuntu 在 12 月 25 日发布的公告中表示已在 2.3-50ubuntu1.1 中修复 CVE-2026-159651（tool-3-1），BleepingComputer 则指出受影响版本通过 Debian 的 unstable、testing 和 experimental 分支分发（tool-3-3）。谷歌在 oss-security 的原始描述提到，利用前提是攻击者能在 /tmp 创建匹配特定 SHA-256 哈希的内容（tool-3-2）。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://thehackernews.com/2026/12/google-uncovers-linux-backdoor-hidden.html">Google Uncovers Linux Backdoor Hidden in Anacron Package...</a></li>
<li><a href="https://www.tenable.com/blog/cve-2026-159651-frequently-asked-questions-about-the-anacron-supply-chain-backdoor">CVE-2026-159651: anacron backdoor FAQ ( Debian , Kali...) | Tenable</a></li>
<li><a href="https://malwaretips.com/">MalwareTips Forums — Security Advice &amp; Malware Help</a></li>
<li><a href="https://thehackernews.com/2026/12/google-uncovers-linux-backdoor-hidden.html">Google Uncovers Linux Backdoor Hidden in Anacron Package...</a></li>
<li><a href="https://www.openwall.com/lists/oss-security/2026/12/24/12">oss-security - backdoor in upstream anacron since Dec 2025</a></li>
<li><a href="https://www.bleepingcomputer.com/news/security/google-finds-year-old-anacron-backdoor-affecting-debian-ubuntu-kali-linux/">Google finds year-old Anacron backdoor affecting Debian , Ubuntu...</a></li>

</ul>
</details>

**标签**: `#software supply chain`, `#Debian`, `#Linux security`, `#backdoor`, `#open source`

---

<a id="item-tech-news-4"></a>
### [Grug Brained Developer：用原始人幽默谈软件复杂度](https://grugbrain.dev/) ⭐️ 7.0/10

一篇 2022 年发表的编程随笔《The Grug Brained Developer》在 Hacker News 上被重新分享，获得 587 分和 192 条评论；它没有推出新版本、工具或功能，而是作为旧文再次引发讨论。文章用原始人式幽默向软件开发者传达严肃主张：复杂度是软件开发的大敌，应通过简单、显式的代码和克制使用抽象来控制它。它更适合作为团队讨论和代码评审的提醒，而非可直接部署的技术方案。

hackernews · tosh · 12月25日 13:35 · [社区讨论](https://news.ycombinator.com/item?id=51049398)

**「背景」** 按 grugbrain.dev 页面自述，“grug brain developer”是一个自称并不聪明、写了多年程序却仍常感困惑的角色，他把经验整理成短小、易读且幽默的页面。Raph Levien 曾发布一版将该文转写成清晰英文的译本；据该译本说明，原文作者以化名“grug brain developer”写作。

**「社区讨论」** 评论区对复杂度的来源存在分歧：vnorilo 认为，许多“意大利面代码”恰恰源于太多简单、增量式的改动叠加，是抽象和架构不足，而非过度抽象。sean\_the\_geek 则赞同“复杂度非常非常坏”的原则，并称自己会要求初级工程师设想五年后由他人调试和维护代码的情形。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://grugbrain.dev/">The Grug Brained Developer</a></li>
<li><a href="https://gist.github.com/raphlinus/f6b34f85d63c4b73a0242481ed66ad82">Translation of grugbrain . dev into English · GitHub</a></li>

</ul>
</details>

**标签**: `#software-engineering`, `#complexity`, `#simplicity`, `#programming-culture`, `#essay`

---

<a id="item-tech-news-5"></a>
### [日本数字厅系统遭非法访问，约 30 万人个人信息或外泄](https://www.digital.go.jp/press/20261225_01) ⭐️ 7.0/10

日本数字厅 12 月 25 日表示，其运营的 Mynaportal 电子申请系统和法人设立一站式服务遭到外部非法访问，约 30 万人的姓名、住址等信息可能外泄，其中约 9000 人的个人编号、1.1 万人的账户号码被波及。该厅 12 月 19 日检测到异常并于当天停用相关服务，目前尚未确认出现二次损害，目标是明年 1 月尽早恢复服务。数字厅同时说明上述数字可能随调查进展而变动。

telegram · zaihuapd · 12月25日 09:10

**「背景」** Mynaportal 是日本数字厅面向个人的在线申请门户，个人编号（My Number）在其中作为办理手续时的个人识别号码使用；法人设立一站式服务则面向开办公司的申请人集中办理登记手续。两套系统都需要留存申请人的姓名、住址等身份信息，这也正是此次可能被访问的数据范围。

**「影响」** 在服务停用至恢复期间，使用 Mynaportal 的个人用户和通过一站式服务办理公司设立的申请人无法在线提交相关手续。约 9000 名个人编号和 1.1 万个账户号码被列入可能的泄露范围，其风险高于仅涉及姓名、住址的用户；但数字厅表示尚未确认二次损害，且人数可能随调查修正。

**标签**: `#cybersecurity`, `#data breach`, `#digital government`, `#privacy`, `#Japan`

---

## 财经新闻

<a id="item-finance-news-1"></a>
### [商务部回应美方拟签署出口管制现代化法案：坚决反对并将反制](https://api3.cls.cn/share/article/2573242?os=web&amp;sv=8.7.9&amp;app=) ⭐️ 7.0/10

商务部新闻发言人 12 月 25 日就美方拟签署《2026 年出口管制现代化法案》答记者问时表示，中方坚决反对并将坚决反制，警告该立法若实施将严重冲击全球产供链稳定。美国总统特朗普 12 月 24 日称，尽管担忧该法案可能引发诸多问题，仍将签署。

rss · 财联社-电报-加红 · 12月25日 11:52

**「背景」** 该法案此前已获美国国会通过；出口管制是指政府要求特定技术或产品在出口前须获得许可。

**「影响」** 据报道，该法案将收紧人工智能芯片的许可要求并限制半导体制造设备出口，使依赖全球半导体供应链的企业面临更严合规和供货限制。

<details><summary>参考链接</summary>
<ul>
<li>Export Controls Modernization Act of 2026 - Wikipedia</li>
<li>US Congress Passes Sweeping Export Controls Modernization Act of 2026 Targeting AI, Chips, and Compute, but Impacting All Exporters - Lexology</li>
<li>Congress passes bill that tightens chip export controls | Manufacturing Dive</li>

</ul>
</details>

**标签**: `#export controls`, `#US-China trade`, `#trade policy`, `#supply chains`, `#technology regulation`

---

<a id="item-finance-news-2"></a>
### [西安奕材拟投约 97 亿元建合肥 12 英寸硅片基地，并追加约 60 亿元扩产武汉](https://api3.cls.cn/share/article/2573198?os=web&amp;sv=8.7.9&amp;app=) ⭐️ 7.0/10

西安奕材（688783.SH）12 月 25 日公告，拟与合肥经开区管委会及相关投资方签署合作协议，共同投资建设合肥硅材料基地项目，项目总投资约 97 亿元，规划产能约 50 万片/月；公司同日公告拟追加投资约 60 亿元扩建武汉基地，扩产完成后武汉地区产能合计将达 100 万片/月以上。两项目均生产集成电路用的 12 英寸硅单晶抛光片及外延片。

rss · 财联社-电报-加红 · 12月25日 10:55

**「背景」** 西安奕材主营 12 英寸硅片的研发、制造与生产，于 2025 年 10 月 28 日在上交所科创板挂牌上市。

**「影响」** 根据行业梳理，本土厂商规划的 12 英寸硅片产能合计在 700 万片/月以上，计划在 2026 至 2027 年集中释放；此类扩产将增加国内芯片制造企业的本土硅片供应来源。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://finance.sina.com.cn/stock/wbstock/2025-10-28/doc-infvmrrr1217159.shtml">西 安 奕 材 （SH. 688783 ）成功登陆科创板 开启 公 司 发展新篇章！</a></li>
<li>半导体硅片：国产替代加速，产能快速扩张 半导体硅片行业发展情况（2025–2026）1. 全球行业：周期触底复苏，结构性分化明显市场规模与增速：2025 年全球... - 雪球</li>

</ul>
</details>

**标签**: `#semiconductors`, `#silicon wafers`, `#capital expenditure`, `#China manufacturing`, `#corporate investment`

---
{% endraw %}
