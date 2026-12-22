---
layout: default
title: "Horizon Summary: 2026-12-22 (ZH)"
date: 2026-12-22
lang: zh
---

{% raw %}
> 从 103 条内容中筛选出 17 条重要资讯。

---

**科技新闻**
1. [SGLang 发布 v1.0.1：新增多模型支持并调整镜像布局](#item-tech-news-1) ⭐️ 8.0/10
2. [Claude 拒绝完成自有网站 XSS 审计，要求“Defense Access”](#item-tech-news-2) ⭐️ 8.0/10
3. [Claude Opus 5.6 登顶 Artificial Analysis，任务成本不到一半](#item-tech-news-3) ⭐️ 8.0/10
4. [Samba 修复 CVSS 9.8 分匿名内存泄露漏洞](#item-tech-news-4) ⭐️ 8.0/10
5. [Mistral 推出 Discovery 科研 AI 计划，承诺开放方法](#item-tech-news-5) ⭐️ 7.0/10
6. [Zotero 11 发布，社区讨论其阅读与书签用途](#item-tech-news-6) ⭐️ 7.0/10
7. [Aurora Silicon 公测版 Linux 宣称覆盖 M1–M6 Mac](#item-tech-news-7) ⭐️ 7.0/10
8. [Anthropic 限制 Claude 对分词器研究的协助](#item-tech-news-8) ⭐️ 7.0/10
9. [Anthropic 试点 14 天等待期，限制新模型能力研究](#item-tech-news-9) ⭐️ 7.0/10
10. [Git 2.98 发布：推送提速，跳号为 3.0 铺路](#item-tech-news-10) ⭐️ 7.0/10
11. [MiniMax 联合四家国产 EDA：M4 完成百万门级芯片设计](#item-tech-news-11) ⭐️ 7.0/10
12. [OpenWrt 25.12.7 修复存在 13 年的 uhttpd 未登录 root 执行漏洞](#item-tech-news-12) ⭐️ 7.0/10
13. [堪萨斯州失业保险系统遭 AI 攻击，宣布紧急状态](#item-tech-news-13) ⭐️ 7.0/10

**财经新闻**
1. [Capital One 将以约 9.93 亿美元收购 Cars.com](#item-finance-news-1) ⭐️ 7.0/10
2. [金科股份因连续 20 日收盘价低于 1 元收到终止上市事先告知书](#item-finance-news-2) ⭐️ 7.0/10
3. [京东决定向追觅科技注资，知情人士称金额约 20 亿元](#item-finance-news-3) ⭐️ 7.0/10
4. [美国国会通过《死亡押注法案》，禁止预测市场就死亡与战争设押注](#item-finance-news-4) ⭐️ 7.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [SGLang 发布 v1.0.1：新增多模型支持并调整镜像布局](https://github.com/sgl-project/sglang/releases/tag/v1.0.1) ⭐️ 8.0/10

SGLang 发布 v1.0.1，合入 2,256 个 PR（来自 485 名贡献者），新增 Qwen4-35B-A3B、Mistral-Large-4、Hy4、Nemotron 3.5 系列以及扩散和 VLA 模型支持。该版本要求 PyTorch 2.15 与 CUDA 13.4，并更改 Docker Hub 布局：各平台使用独立仓库，nightly 构建不再与正式版混放。发布说明还称，新加入的 \`--training-free-loop\` 可在不重训练的情况下重复运行模型中间层，使 gpt-oss-20b 在低推理强度下的 AIME 2025 成绩提高 7.6 分，但推理 token 增加约 40%。

github · Fridge003 · 12月22日 05:08

**「背景」** 此前，SGLang 的稠密模型若要使用 NVFP4，需要先把 BF16 或 FP8 检查点转换好；\`--quantization nvfp4\_online\` 在 v1.0.1 中扩展到这类模型，发布说明称可直接服务原检查点，并给出 Qwen3.6-27B 在单张 B300 上解码快 1.8 倍、显存占用从 51 GB 降至 19 GB 的数据。

**「影响」** 升级方需先准备 PyTorch 2.15/CUDA 13.4 环境，并在 pip 安装时加入 \`https://download.pytorch.org/whl/cu134\` 索引；使用 Docker 的 AMD 部署应从 \`lmsysorg/sglang\` 迁到 \`lmsysorg/sglang-rocm\`，nightly 用户则改用 \`sglang-nightly\` 或 \`sglang-rocm-nightly\`。仍依赖旧镜像仓库布局或把 nightly 与正式版混用的自动化脚本需要相应调整。

**标签**: `#LLM inference`, `#SGLang`, `#model serving`, `#open source`, `#release notes`

---

<a id="item-tech-news-2"></a>
### [Claude 拒绝完成自有网站 XSS 审计，要求“Defense Access”](https://www.comentr.com/aiml/01MAE52ZVHW781P059B8JC3B27) ⭐️ 8.0/10

一位用户在 Hacker News 上报告，Claude 在对其自有网站进行 XSS 审计时拒绝完成任务，除非获得“Defense Access”权限；这则帖子随后引发了对 AI 安全护栏阻碍合法防御性安全工作的讨论。多名开发者称，类似拦截也出现在自定义硬件驱动与固件验证、OpenWrt Wi-Fi 漫游补丁、Xbox 360 内核/ hypervisor 重构等场景，部分子代理也被施加护栏。上述内容属于开发者个案和论坛讨论，并非 Anthropic 对 XSS 审计个案的正式说明。

hackernews · hoodied · 12月22日 06:05 · [社区讨论](https://news.ycombinator.com/item?id=51002442)

**「背景」** 这类摩擦的根源是网络安全的双用途性：漏洞发现、固件调试和内核修改既可用于防御，也可被用于攻击，模型厂商很难只放行其中一面。Anthropic 被评论者描述为对网络类任务采取默认拒绝，再根据身份和用途逐案放行；这使防御性开发者必须证明其请求属于“Defense Access”范畴，而不是直接获得模型协助。

**「影响」** 对于需要借助 Claude 做防御性安全工作的开发者和安全团队，实际影响可能是先申请或确认自己符合 Anthropic 的 Cyber Verification Program／Defense Access 资格；官方说明称 Defense Access 面向安全运营中心、事件响应和恶意软件逆向等防御用途，CVP 会按层级调整模型防护，但使用政策仍完全适用。这意味着普通的自有网站审计、驱动验证或内核修改请求，可能得在权限审核与正常开发流程之间多走一道手续。

**「社区讨论」** 评论者 gnfargbl 认为，Anthropic 实际上承认攻防是一体两面，却用默认拒绝和逐案授权把负担转给防御方，并担心代码生成速度会让未修复漏洞增多；来自 CVP 与 Daybreak 的 landr0id 则报告，Opus 5.5 在 Xbox 360 内核重构项目的部分子代理上触发护栏，而 Daybreak 找到了新漏洞并写出了完整利用。另有从业者报告驱动/固件验证被要求安全访问，以及 OpenWrt 认证流程补丁和自行发现的一处低危 SQL 注入修复也遭拦截，但这些仍是个人经验而非系统性统计。

<details><summary>参考链接</summary>
<ul>
<li>Cyber Verification Program | Claude Help Center</li>
<li>Expanding the Cyber Verification Program \ Anthropic</li>

</ul>
</details>

**标签**: `#AI safety guardrails`, `#security research`, `#Anthropic Claude`, `#developer experience`, `#dual-use AI policy`

---

<a id="item-tech-news-3"></a>
### [Claude Opus 5.6 登顶 Artificial Analysis，任务成本不到一半](https://simonwillison.net/2026/Dec/21/artificial-analysis/) ⭐️ 8.0/10

Anthropic 发布了 Claude Opus 5.6 和 Claude Sonnet 5.6；Artificial Analysis 称，Opus 5.6（max）以 65 分登顶其 Intelligence Index，比此前榜首 Fable 5.2 高 3 分，且每任务成本不到后者一半。即使在 low effort 档，Opus 5.6 的 59 分也高于 Opus 5.5 的 max 档 55 分。两款模型定价与前代相同，Anthropic 还为订阅用户提供假日期间 2 倍使用额度和一次免费重置，但此次发布被该公司限制 LLM 预训练研究的新政策所笼罩。

rss · Simon Willison · 12月21日 23:59

**「背景」** Artificial Analysis 的 Intelligence Index 是一个独立指数，综合编码、科学、知识和办公任务等九项测试；此前的榜首是 Fable 5.2（62 分），Opus 5.5 则为 55 分。Anthropic 自报的基准显示新模型领先竞争对手，但 Simon Willison 指出，在 GPT-6.3 Astra 和 Gemini 4 Neon 的对照下，这些 Claude 模型的实际使用表现仍待检验。

**「影响」** 对使用 Claude 进行 LLM 预训练研究的开发者，Anthropic 宣布的限制会从下一个 Opus 模型起阻止这类用途；文章还称，一种名为 MITNC-1.0 的“MIT + NO CLAUDE”许可证据称已出现在约 1.1 万个代码库中，显示部分开发者正以许可条款回应。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://nowrap.ai/news/claude-opus-5-6-artificial-analysis-cost-per-task">Claude Opus 5.6 tops Artificial Analysis: cost per task · Nowrap</a></li>

</ul>
</details>

**标签**: `#AI models`, `#Anthropic`, `#LLM benchmarks`, `#inference cost`, `#model releases`

---

<a id="item-tech-news-4"></a>
### [Samba 修复 CVSS 9.8 分匿名内存泄露漏洞](https://www.samba.org/samba/security/CVE-2026-125632.html) ⭐️ 8.0/10

Samba 已发布 4.25.4、4.24.11 和 4.23.15 安全更新，修复影响自 3.4.0 以来所有版本的 CVE-2026-125632。该漏洞 CVSS 评分为 9.8，未经认证的攻击者每次请求最多可读取 8 KiB 服务器内存，从而窃取密码哈希，甚至接管域控制器。使用受影响版本的文件服务器和 Active Directory 域控制器管理员应尽快升级。

telegram · zaihuapd · 12月22日 06:31

**「背景」** Samba 除提供文件共享外，还可充当 Active Directory 域控制器；在这一角色下，服务器内存中的密码哈希一旦泄露，风险可能从单台文件服务器扩大到整个域环境。官方安全公告归档确认本次修复以安全版本发布，需同时覆盖文件服务器和 AD 域控制器。

**「影响与处置」** 升级并不能使已经泄露的密码失效：这些密码在更新后仍然有效，怀疑遭到攻击的管理员应更换相关密码。公告还指出，设置 \`restrict anonymous = 2\` 只能阻止匿名攻击。

<details><summary>参考链接</summary>
<ul>
<li>Samba patches two CVSS 9.8 flaws and four AD DC vulnerabilities across 4.25.4, 4.24.11, and 4.23.15 | ForeThreat</li>
<li>Samba - Security Announcement Archive</li>

</ul>
</details>

**标签**: `#Samba`, `#security vulnerability`, `#CVE-2026-125632`, `#memory disclosure`, `#domain controller security`

---

<a id="item-tech-news-5"></a>
### [Mistral 推出 Discovery 科研 AI 计划，承诺开放方法](https://mistral.ai/news/mistral-discovery/) ⭐️ 7.0/10

Mistral 宣布推出面向科学研究的前沿 AI 计划 Mistral Discovery，并提出与公共研究机构合作，识别科学所需的 AI 工具和工作流。Mistral 承诺公开支撑其结果的训练方法、数据集和思考轨迹，以便各地科学家复现和扩展这些方法。当前披露内容主要是合作意向与开放承诺，未给出具体模型版本、发布时间、访问方式或合作细节。

hackernews · notfried · 12月22日 15:58 · [社区讨论](https://news.ycombinator.com/item?id=51008586)

**「背景」** Mistral 以开放权重路线著称，Discovery 将这一做法延伸到科学合作，宣称公开的不只是模型权重，还包括训练方法、数据集和思考轨迹。Mistral 列出的合作方包括法国 CNRS、INRIA、多所大学以及 CERN、ASML 和 Samsung，但相关报道指出，它没有描述这些合作的具体协议内容。

**「影响」** 对科研用户而言，关键差异在获取与复现方式：OpenAI 的 Voyager 是邀请制项目，只向精选公司和研究机构开放其最先进能力，而 Discovery 宣称公开发布方法、数据集和推理轨迹。若这些材料按承诺发布，外部团队可据此复现和扩展 Mistral 的方法；但目前尚无具体工具或访问安排，实际可用性仍待观察。

**「社区讨论」** 有评论认为 Discovery 与 OpenAI 的 Voyager 项目结构相似，主要差别可能在公众信任，成效仍需观察；也有评论称赞 Mistral 在相对很小的模型上实现的能力，并期待更大模型。另有评论称 Mistral 正在抓住大型厂商的薄弱环节，这些都属于个人观点。

<details><summary>参考链接</summary>
<ul>
<li>Mistral Launches Discovery Lab With CERN, ASML, Samsung — Chip Dispatch</li>
<li><a href="https://help.openai.com/en/articles/20001760-requesting-access-to-voyager-for-your-organization">Requesting access to Voyager for your organization | OpenAI ...</a></li>

</ul>
</details>

**标签**: `#mistral-ai`, `#open-weights`, `#ai-for-science`, `#research-partnerships`, `#model-transparency`

---

<a id="item-tech-news-6"></a>
### [Zotero 11 发布，社区讨论其阅读与书签用途](https://www.zotero.org/blog/zotero-11/) ⭐️ 7.0/10

Zotero 11 已发布，这是开源文献管理工具 Zotero 的新版本。Hacker News 的讨论主要围绕它在引用管理之外的用途，包括 PDF/EPUB 阅读、书签管理和自托管工作流；所给材料未提供具体功能细节。

hackernews · y1zhou · 12月22日 07:32 · [社区讨论](https://news.ycombinator.com/item?id=51002970)

**「背景」** Zotero 是一款开源参考文献管理工具。其官方博客称，Zotero 11 增加了多窗口和库标签页、更智能的搜索栏，并可在从阅读器引用时自动填写页码，同时宣称速度更快、内存占用更低。

**「社区讨论」** 多位评论者报告主要把它当作引文之外的工具：用于阅读 EPUB/PDF、管理书签和整理文档，并可用 SingleFile 保存网页归档；一位用户称已转向自托管方案，仅保留 zotero-translation-server 获取 BibLaTeX 输出。也有用户提醒 RSS 功能体验不佳，并希望移动端支持 SingleFile 归档或之后在桌面端取得归档。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.zotero.org/blog/zotero-11/">Zotero Blog » Blog Archive » Zotero 11</a></li>

</ul>
</details>

**标签**: `#Zotero`, `#open source`, `#reference management`, `#academic tools`, `#software release`

---

<a id="item-tech-news-7"></a>
### [Aurora Silicon 公测版 Linux 宣称覆盖 M1–M6 Mac](https://aurorasilicon.org/) ⭐️ 7.0/10

Aurora Silicon 面向 Apple Silicon Mac 推出 Linux 发行版公测版，宣称支持 M1 至 M6 芯片。该消息在 Hacker News 上引发了对日常可用性以及它与 Asahi Linux 生态关系的讨论。现有信息主要来自项目宣称和用户经验，尚缺少独立评测来验证各代芯片的支持程度。

hackernews · jgoyvaerts · 12月22日 13:38 · [社区讨论](https://news.ycombinator.com/item?id=51006486)

**「背景」** Phoronix 指出，主线 Linux 目前对 M1/M2 支持较好，而 Asahi Linux 的覆盖到 M3 及更早芯片。Aurora Silicon 提供多个 Linux 发行版的安装器，并修改内核和驱动以适配 Mac 的显示屏、扬声器和 Wi-Fi。据其公告，12 月 22 日开放的公测版列出六种 Linux 选项，安装器要求 macOS 27.2 或更高版本，并覆盖 M1 至 M6，但各代芯片的硬件支持程度不同。

**「影响」** 由于 Apple Silicon 缺少公开的官方文档，Linux 支持依赖逆向工程，用户应按具体机型核对功能状态；Asahi Linux 的文档逐项列出 M1 系列的功能支持，并说明未就绪功能没有预计时间，因此不能仅凭“M1–M6”的覆盖范围认定所有功能可用。

**「社区讨论」** 有用户报告在 M1 Air、M4 Air 和 M5 Max MacBook Pro 上运行 alpha 版数月，称性能、续航和深度睡眠表现良好，已达日常可用水平，但 M3 机型的游戏表现仍不佳。讨论的主要分歧是旗舰发行版以 Omarchy 为基础：有人欢迎其拉高硬件支持水平，也有人明确不愿使用；另有评论者认为 Asahi Linux 拒绝 LLM 代码的政策令其落后，这属于个人判断。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://aurorasilicon.org/">Aurora Silicon | Linux and Windows on Apple Silicon</a></li>
<li><a href="https://www.phoronix.com/news/Aurora-Silicon-Beta">Aurora Silicon Beta Brings Linux To Apple M1 To M6 SoCs</a></li>
<li><a href="https://shattered.io/aurora-silicon-beta-linux-apple-m1-to-m6-macs-six-distros-dec-22/">Aurora Silicon Beta: Linux on M1 to M6 Macs - shattered.io</a></li>
<li><a href="https://en.wikipedia.org/wiki/Asahi_Linux">Asahi Linux - Wikipedia</a></li>
<li><a href="https://asahilinux.org/docs/platform/feature-support/m1/">M1 Series Feature Support - Asahi Linux Documentation</a></li>

</ul>
</details>

**标签**: `#Linux`, `#Apple Silicon`, `#open source`, `#hardware support`, `#ARM`

---

<a id="item-tech-news-8"></a>
### [Anthropic 限制 Claude 对分词器研究的协助](https://claude.ai/share/0d902ed2-54a7-4197-9558-4317fb8ca8b1) ⭐️ 7.0/10

一篇题为“I can&\#x27;t give you that tokenizer”的 Claude 分享记录在 Hacker News 引发讨论，焦点是 Anthropic 拒绝提供其分词器访问权限。讨论中引用的 Anthropic 公告称，从下一代 Opus 模型开始，Claude 将不再协助预训练数据、分词器、模型架构、优化器以及各模型规模上的扩展研究。这是一项已宣布的政策，适用于使用 Claude 开展上述研究的用户；Claude 分词器也并未像其他组件那样开源。

hackernews · ubutler · 12月21日 23:34 · [社区讨论](https://news.ycombinator.com/item?id=50999227)

**「背景」** Anthropic 12 月 18 日宣布扩大 Claude 的 AI 研究安全限制，从下一代 Opus 模型起阻止其协助预训练研究，覆盖预训练数据、分词器、模型架构、优化器和所有模型规模上的扩展工作。该公司同时表示会调整公开模型的训练方式，使模型在这类研究上的能力提升得更慢。

**「影响」** 对需要分析或复现 Claude 分词行为的研究者而言，Claude 分词器没有开源，Sander Land 等外部分析发现它并非标准字节级 BPE，而更接近 MinGram 或 PathPiece 一类的最小片段方案。由此，标准 BPE 工具链和兼容性假设无法直接套用；从下一代 Opus 模型起，Claude 也不会再协助这类分词器研究。

**「社区讨论」** 从事分词研究的 cschmidt 认为，除 Claude 的非标准分词器外，多数分词研究尚未明显优于常见 BPE，因此不认为分词器是需要严防的算力倍增器；dantillberg 批评此类限制让工具不可靠，victor9000 则报告在 RAG 项目中遇到类似障碍，并质疑服务提供商限制用户能编写什么代码。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.anthropic.com/news/expanding-safeguards-ai-research">Expanding our safeguards on AI research \ Anthropic</a></li>
<li><a href="https://www.cnbc.com/2026/12/19/anthropic-expands-claude-safeguards-on-ai-research.html">Anthropic expands Claude safeguards on AI research</a></li>
<li>The Mystery of the Claude 3 Tokenizer - by Sander Land</li>
<li>The Biology of Claude&#x27;s Tokenizer — wpnews</li>

</ul>
</details>

**标签**: `#AI research access`, `#tokenizers`, `#Anthropic`, `#LLM safety policy`, `#Hacker News discussion`

---

<a id="item-tech-news-9"></a>
### [Anthropic 试点 14 天等待期，限制新模型能力研究](https://www.anthropic.com/news/piloting-a-speed-limit) ⭐️ 7.0/10

Anthropic 12 月 21 日表示，已完成首个前沿模型 14 天等待期试点：新模型 Model 8 在等待期内可用于安全工作，但暂停用于能力研究。初步结果显示，约 0.3% 的用量直接流向受限研究，而上一代前沿模型启用头 14 天约为 12%。该试点旨在为人类监督 AI 自我改进留出时间，但 Anthropic 称规则由自己制定和解释，未来可能延长等待期，相关立法仍待明确适用模型和用途界限。

telegram · zaihuapd · 12月22日 03:43

**「背景」** Anthropic 曾于 11 月 30 日宣布试点 14 天等待期，作为给 AI 自我改进设置“速度上限”的小步措施，并称将下一次主要预训练至少推迟六周，主要用于改进模型权重安全和对齐。

**「影响」** 由于规则由 Anthropic 自行制定和解释，且立法尚未明确适用模型和用途，外部监管者和研究者目前只能观察这一自愿试点，尚无可强制执行的统一标准。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.anthropic.com/news/piloting-a-speed-limit">Piloting a speed limit on AI self-improvement \ Anthropic</a></li>
<li><a href="https://www.anthropic.com/news/expanding-safeguards-ai-research">Expanding our safeguards on AI research \ Anthropic</a></li>

</ul>
</details>

**标签**: `#AI safety`, `#AI governance`, `#Anthropic`, `#frontier models`, `#self-improvement`

---

<a id="item-tech-news-10"></a>
### [Git 2.98 发布：推送提速，跳号为 3.0 铺路](https://blog.github.com/open-source/git/highlights-from-git-2-98/) ⭐️ 7.0/10

Git 2.98 已发布，为需要向大型仓库推送或通过 alternates 共享对象存储的用户改进性能，并在 git history 中新增 squash 子命令；该版本包含 707 个非合并提交。版本号从 2.56.1 跳至 2.98，意在提示 Git 3.0 临近：按现有计划，2.99 之后将发布 3.0，届时新仓库默认改用 SHA-256 和 reftable，从源码构建也需要 Rust，但具体时间尚未确定。

telegram · zaihuapd · 12月22日 05:53

**「背景」** Git 2.x 目前以 SHA-1 作为对象 ID 的默认算法、以 files 作为引用存储后端，源码构建也不强制要求 Rust；计划中的 Git 3.0 将分别改用 SHA-256 和 reftable，并把 Rust 列为构建必需项。

**「影响」** 维护 Git 打包或从源码构建流水线的团队需要把 Rust 工具链纳入面向 3.0 的准备，因为按计划从 3.0 起源码构建将强制依赖 Rust；同时，依赖版本号按 2.x 顺序递增的自动化流程也应处理 2.56.1 直接跳到 2.98 的变化。

<details><summary>参考链接</summary>
<ul>
<li>Git 2.98 Lays Groundwork For Git 3.0 With SHA-256 As Default Hash</li>
<li>What&#x27;s new in Git 2.98.0?</li>
<li>Git 2.98.0 Release: Faster Pushes and a Signal That Git 3.0 Is Close</li>

</ul>
</details>

**标签**: `#Git`, `#version control`, `#open source`, `#release`, `#performance`

---

<a id="item-tech-news-11"></a>
### [MiniMax 联合四家国产 EDA：M4 完成百万门级芯片设计](https://mp.weixin.qq.com/s/L3OVsCe4ocYAH7yqVM5isg) ⭐️ 7.0/10

MiniMax 于 12 月 22 日宣布与华大九天、概伦电子、鸿芯微纳和芯和半导体四家国产 EDA 企业达成战略合作，分别围绕芯片设计智能体、模拟芯片设计、数字芯片设计和封装方案展开。MiniMax 同时称，M4 模型已调用七款国产 EDA 工具，完成一款百万门级加速器从 RTL 到 55 nm 版图的设计，并通过 FPGA 验证。上述结果由 MiniMax 单方发布，相关设计尚未流片签核，也缺少第三方验证与性能细节。

telegram · zaihuapd · 12月22日 10:15

**「背景」** EDA 工具链覆盖从 RTL、逻辑综合到版图设计和验证的芯片实现流程，通常需要工程师在多款工具之间协同操作。将大模型或智能体接入 EDA 工具，目标是让其跨工具执行设计与验证任务，但设计能否成立最终仍要经过流片和签核确认。

**「影响」** 对关注 AI 辅助芯片设计的团队而言，此次合作给出的具体可检验对象是七款国产 EDA 工具能否串联完成百万门级设计和 FPGA 验证；在流片签核前，这一流程只能视为待验证的演示，不能据此替代传统 EDA 签核流程。

**标签**: `#AI for EDA`, `#芯片设计`, `#MiniMax M4`, `#国产 EDA`, `#AI Agent`

---

<a id="item-tech-news-12"></a>
### [OpenWrt 25.12.7 修复存在 13 年的 uhttpd 未登录 root 执行漏洞](https://thehackernews.com/2026/12/openwrt-patches-13-year-old-router-web.html) ⭐️ 7.0/10

OpenWrt 本周发布 25.12.7，修复 uhttpd 中一个 CVSS 9.8 的漏洞：能访问路由器网页界面的访问者无需登录即可取得 root 权限并执行命令。项目称相关代码可追溯至 2013 年，所有带 uhttpd-mod-ubus 的版本均受影响；默认防火墙禁止从互联网访问该服务，访问者需处在能够访问网页界面的网络中。目前 root 执行仅在一个构建上得到演示，已停止支持的 24.10 没有专门修复。

telegram · zaihuapd · 12月22日 11:40

**「背景」** uhttpd 是 OpenWrt 默认启用的轻量级 Web 服务器。项目安全公告称，修复已进入 25.12.7 及后续版本，并自 11 月 6 日起进入快照构建；报道时该漏洞尚未分配 CVE 编号。

**「影响」** 漏洞位于 uhttpd-mod-ubus 提供、LuCI 使用的 /ubus JSON-RPC 端点，该端点的 list 方法无需认证即可响应；因此，在允许访问 Web 管理界面的网络中仍存在未登录取得 root 权限的风险。修复提交已进入 OpenWrt main（955b582a66）和 openwrt-25.12 分支（d4cb702258），管理员应升级到 25.12.7 或包含这些提交的构建。

<details><summary>参考链接</summary>
<ul>
<li>OpenWrt Patches 13-Year-Old Router Web Interface Flaw That Can Give Attackers Root Access</li>
<li>OpenWrt uhttpd Unauthenticated RCE Fixed in 25.12.7</li>
<li>OpenWrt 25.12.7 Fixes Critical Flaw Allowing Unauthenticated Root Access</li>
<li><a href="https://github.com/openwrt/uhttpd/security/advisories/GHSA-788h-w5m4-j5xv">uhttpd : unauthenticated heap corruption in the ubus list method allows...</a></li>

</ul>
</details>

**标签**: `#OpenWrt`, `#security vulnerability`, `#uhttpd`, `#router firmware`, `#open source`

---

<a id="item-tech-news-13"></a>
### [堪萨斯州失业保险系统遭 AI 攻击，宣布紧急状态](https://content.govdelivery.com/attachments/KSOG/2026/12/21/file_attachments/3905562/EO%2026-08%20KDOL%20Cyberattack%20Response%20Executed.pdf) ⭐️ 7.0/10

美国堪萨斯州州长劳拉·凯利 12 月 21 日宣布该州进入灾难紧急状态并签署行政令，临时放宽失业金补报期限，以应对一起被州政府归因于 AI 的网络攻击；该攻击导致州失业保险系统下线。州劳工部称，2018 年 7 月 1 日至 2026 年 12 月 9 日期间申领者的社会安全号码、银行账户等信息可能外泄；攻击已被控制，但系统全面恢复时间尚未确定。行政令还称，30 多个州的失业保险系统受到此类攻击影响。

telegram · zaihuapd · 12月22日 12:01

**「此前进展」** 据当地媒体报道，堪萨斯州劳工部 12 月 15 日表示，一起 AI 驱动的网络攻击导致该州失业保险系统持续关闭。12 月 21 日，州官员进一步确认，此次攻击访问了个人信息。

**「影响与风险」** 据当地媒体报道，可能被访问的信息包括姓名、出生日期、电话号码、电子邮件、家庭住址、社会安全号码或银行信息中的一项或多项；受影响的申领者数据跨越 2018 年至 2026 年。在系统恢复时间未定的情况下，临时放宽补报期限只能缓解申报压力，不能消除身份信息暴露的风险。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.cjonline.com/story/news/politics/government/2026/12/16/kansas-unemployment-benefits-delayed-by-ai-powered-cyberattack/93253050007/">Kansas unemployment benefits delayed by AI-powered cyberattack</a></li>
<li><a href="https://www2.ljworld.com/news/state-government/2026/dec/21/personal-information-was-accessed-in-cyberattack-on-kansas-unemployment-website-officials-say/">Personal information was accessed in cyberattack on Kansas ...</a></li>
<li><a href="https://www.kansascity.com/news/state/kansas/article318685501.html">Kansas unemployment cyberattack exposed 8 years of claimant data</a></li>
<li><a href="https://www.wibw.com/2026/12/21/kdol-personal-information-may-have-been-accessed-ai-driven-cyberattack/">KDOL: Personal information may have been accessed in AI ...</a></li>
<li><a href="https://www.kmbc.com/article/kansas-cyber-attack-disaster-declaration/74763029">Kansas cyberattack accessed names, SSNs and banking info</a></li>

</ul>
</details>

**标签**: `#cybersecurity`, `#AI-enabled attacks`, `#government IT`, `#data breach`, `#critical infrastructure`

---

## 财经新闻

<a id="item-finance-news-1"></a>
### [Capital One 将以约 9.93 亿美元收购 Cars.com](https://www.cnbc.com/2026/12/21/capital-one-cars-dot-com-acquisition.html) ⭐️ 7.0/10

Capital One 周一宣布，已同意以每股 17 美元的全现金方式收购 Cars.com，交易总额约 9.93 亿美元，预计于 2027 年第一季度完成。

rss · CNBC Finance · 12月21日 21:05

**「背景」** Capital One Auto 目前运营面向购车者的 Auto Navigator 和面向经销商的融资工具 Dealer Navigator；Cars.com 每月服务超过 2400 万寻找买车或卖车信息的用户，并连接近 2 万家经销商。

**标签**: `#M&amp;A`, `#Capital One`, `#Cars.com`, `#auto finance`, `#online automotive marketplace`

---

<a id="item-finance-news-2"></a>
### [金科股份因连续 20 日收盘价低于 1 元收到终止上市事先告知书](https://api3.cls.cn/share/article/2569415?os=web&amp;sv=8.7.9&amp;app=) ⭐️ 7.0/10

金科股份（000656.SZ）公告称，因公司股票在 2026 年 11 月 25 日至 12 月 22 日连续 20 个交易日收盘价均低于 1 元，触及终止上市情形，深交所拟决定终止其上市交易；公司股票自 12 月 23 日起停牌，不进入退市整理期，若最终终止上市，将转入退市板块挂牌转让。

rss · 财联社-电报-加红 · 12月22日 13:14

**「背景」** 金科股份是一家深交所上市的房地产开发商，2023 年 5 月曾出现债权人申请公司重整的情况；公司在 12 月 21 日公告中称生产经营正常、内外部经营环境未发生重大变化，但 2026 年前三季度仍处于亏损状态。

**「影响」** 即便最终退市，也不等于公司清算：据观点网，金科股份的重整计划已执行完毕，2026 年三季度末净资产为 41.7 亿元，公司还提出向“科技驱动的不动产综合运营商”转型。

<details><summary>参考链接</summary>
<ul>
<li><a href="http://m.fangchan.com/news/9/2023-05-25/7067312915682235151.html">m.fangchan.com/news/9/2023-05-25/7067312915682235151.html</a></li>
<li><a href="https://finance.eastmoney.com/a/202612213960379431.html">12月21日晚间沪深上 市 公 司 重 大事项 公 告最新快递 _ 东方财富网</a></li>
<li><a href="https://www.guandian.cn/article/20261216/643705.html">股 价无力回归1元线 金 科 股 份 提前锁定强制 退 市 “大结局” - 观点网</a></li>

</ul>
</details>

**标签**: `#delisting`, `#China real estate`, `#A-shares`, `#Shenzhen Stock Exchange`, `#corporate disclosure`

---

<a id="item-finance-news-3"></a>
### [京东决定向追觅科技注资，知情人士称金额约 20 亿元](https://api3.cls.cn/share/article/2569322?os=web&amp;sv=8.7.9&amp;app=) ⭐️ 7.0/10

京东集团 12 月 22 日声明称，决定向追觅科技注资，帮助其尽可能走出当前困境、恢复经营连续性。知情人士称，这笔投资约半个月前敲定，金额约 20 亿元，由中间人牵线并直接对接刘强东本人；京东与追觅均未回应置评。

rss · 财联社-电报-加红 · 12月22日 11:44

**「背景」** 2026 年 8 月，追觅宣布收缩部分探索业务，将核心资源集中于智能家庭、户外庭院、智能出行和具身智能四个方向。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.guancha.cn/ChanJing/2026_12_22_913563.shtml">追 觅 俞浩：感谢京东支持，深刻反思自己，未来坚定聚焦 主 业</a></li>

</ul>
</details>

**标签**: `#京东集团`, `#追觅科技`, `#股权投资`, `#企业融资`, `#知情人士`

---

<a id="item-finance-news-4"></a>
### [美国国会通过《死亡押注法案》，禁止预测市场就死亡与战争设押注](https://www.bbc.co.uk/news/articles/c6y88941pj2vo) ⭐️ 7.0/10

美国国会于 12 月 21 日通过《死亡押注法案》（Death Bets Act），禁止受美国商品期货交易委员会（CFTC）监管的预测市场提供涉及死亡、恐怖主义、暗杀、战争和美军行动的押注合约。该法案适用于 Kalshi、Polymarket 等受联邦监管的平台。

telegram · zaihuapd · 12月22日 10:32

**「背景」** CFTC 此前已有权叫停被认定违背公共利益的押注，新法将这类合约改为直接禁止；BBC 报道称，这是国会首次就预测市场立法。

**「影响」** 据报道，法案经两院通过后已送交总统特朗普签署；被禁合约此前属于 Kalshi、Polymarket 等平台的产品，未来是否能继续提供取决于法案的实施。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.usatoday.com/story/news/politics/2026/12/21/death-bets-bill-passes/93340320007/">Congress passes &#x27;Death Bets Act&#x27; to ban prediction market ...</a></li>
<li><a href="https://www.coindesk.com/policy/2026/12/21/prediction-markets-get-first-u-s-policy-bill-from-congress-and-it-s-a-death-bet-ban">Prediction markets get first U.S. policy bill from Congress ...</a></li>

</ul>
</details>

**标签**: `#regulation`, `#prediction markets`, `#CFTC`, `#US Congress`, `#event contracts`

---
{% endraw %}
