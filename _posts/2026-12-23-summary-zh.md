---
layout: default
title: "Horizon Summary: 2026-12-23 (ZH)"
date: 2026-12-23
lang: zh
---

{% raw %}
> 从 103 条内容中筛选出 16 条重要资讯。

---

**科技新闻**
1. [Samba 修复未认证内存泄露漏洞，匿名攻击者可窃取密码哈希](#item-tech-news-1) ⭐️ 8.0/10
2. [OpenWrt 25.12.7 修复 uhttpd 未登录 root 命令执行漏洞](#item-tech-news-2) ⭐️ 8.0/10
3. [SGLang v1.0.1 发布：免训练中间层循环、在线 NVFP4](#item-tech-news-3) ⭐️ 7.0/10
4. [Mistral 推出 Discovery 科学计划，携手 CERN 等机构](#item-tech-news-4) ⭐️ 7.0/10
5. [Anthropic 公开 crypto-notes：用 Claude 探索密码学可验证下界](#item-tech-news-5) ⭐️ 7.0/10
6. [Aurora Silicon 发布适用于 M1 至 M6 Mac 的 Linux 公测版](#item-tech-news-6) ⭐️ 7.0/10
7. [西湖大学与阿里 AI 帕金森干细胞药获 FDA 临床试验许可](#item-tech-news-7) ⭐️ 7.0/10
8. [MiniMax 联手四家国产 EDA，M4 跑通百万门级设计流程](#item-tech-news-8) ⭐️ 7.0/10
9. [堪萨斯州因失业保险系统遭 AI 攻击宣布进入紧急状态](#item-tech-news-9) ⭐️ 7.0/10
10. [SemiAnalysis 估算内蒙古数据中心承诺容量约 34GW，已交付约 4GW](#item-tech-news-10) ⭐️ 7.0/10
11. [SpaceX 星舰第 16 次试飞首次回收整箭](#item-tech-news-11) ⭐️ 7.0/10

**财经新闻**
1. [京东决定向追觅注资；东京房价创 21 年最大跌幅；字节 23.32 亿元上海拿地](#item-finance-news-1) ⭐️ 8.0/10
2. [商务部：1—11 月以旧换新带动相关商品销售超 2.2 万亿元](#item-finance-news-2) ⭐️ 8.0/10
3. [标普将英伟达长期信用评级下调至 AA-，展望负面](#item-finance-news-3) ⭐️ 7.0/10
4. [日本央行会议纪要警示 AI 投资热潮或引发金融市场回调](#item-finance-news-4) ⭐️ 7.0/10
5. [韩国拟将央行总部迁至世宗市](#item-finance-news-5) ⭐️ 7.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [Samba 修复未认证内存泄露漏洞，匿名攻击者可窃取密码哈希](https://www.samba.org/samba/security/CVE-2026-125632.html) ⭐️ 8.0/10

Samba 发布 4.25.4、4.24.11 和 4.23.15 三个修复版本，解决影响 3.4.0 以来所有版本的漏洞 CVE-2026-125632（报道给出的 CVSS 评分为 9.8）。未认证的攻击者每次向 svcctl RPC 服务发送请求，最多可读取 8 KiB 服务器内存，从而窃取密码哈希，甚至接管域控制器。公告强调已泄露的密码在升级补丁后依然有效，怀疑遭攻击的管理员需要更换相关密码。把 smb.conf 设置为“restrict anonymous = 2”只能阻止匿名攻击，不能替代升级。

telegram · zaihuapd · 12月22日 06:31

**「技术背景」** 该漏洞位于 svcctl RPC 服务中，属于未认证的堆内存泄露（unauthenticated heap disclosure）。除升级到修复版本外，可用的缓解措施是将 SMB 端口 139/445 的网络访问限制在可信客户端，或在 smb.conf 的 \[global\] 段中设置 restrict anonymous = 2。需要注意评分标准存在差异：本条目报道为 CVSS 9.8，而 OpenCVE 记录的 CVSS 3.1 评分为 7.5（High），安排修复优先级时应以 Samba 官方公告为准。

**「实际影响」** 由于已泄露的密码哈希在打完补丁后仍然有效，受影响的部署必须把“升级 + 更换相关凭据”作为一组动作来做，否则补丁只能阻止新的泄露，不能消除已泄露的凭据。此外，设置该配置项只能阻止匿名攻击；在无法立即升级的环境中，配合网络层访问限制才更稳妥。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://app.opencve.io/cve/CVE-2026-125632">CVE-2026-125632 - Vulnerability Details - OpenCVE</a></li>
<li><a href="https://www.samba.org/samba/security/CVE-2026-125632.html">Samba - Security Announcement Archive</a></li>
<li><a href="https://cve.now/CVE-2026-125632">CVE-2026-125632: Samba unauthenticated memory leak in…</a></li>

</ul>
</details>

**标签**: `#security`, `#vulnerability`, `#samba`, `#open source`, `#CVE`

---

<a id="item-tech-news-2"></a>
### [OpenWrt 25.12.7 修复 uhttpd 未登录 root 命令执行漏洞](https://thehackernews.com/2026/12/openwrt-patches-13-year-old-router-web.html) ⭐️ 8.0/10

OpenWrt 发布 25.12.7，修复 uhttpd 中一个可追溯至 2013 年的未认证 root 命令执行漏洞（CVSS 9.8）。项目称，所有包含 uhttpd-mod-ubus 的版本均受影响，能访问路由器网页界面的攻击者无需登录即可执行命令，用户应升级至该版本。默认防火墙不允许从互联网访问该服务，利用需处于可访问网页界面的网络；目前仅在一个构建上演示了 root 执行，24.10 已停止支持且没有专门修复。

telegram · zaihuapd · 12月22日 11:40

**「背景」** uhttpd 是 OpenWrt 网页管理界面的 Web 服务器，uhttpd-mod-ubus 则让管理界面通过 UBUS 调用系统服务。针对该漏洞，报告者的利用代码在 25.12.6 的 armsr/armv8 构建上以 root 身份执行任意命令；OpenWrt 表示该利用依赖此构建的堆布局，但建议将其他构建和架构也视为可被利用。

**「影响」** 使用 OpenWrt 的管理员应尽快升级至 25.12.7；仅依赖默认防火墙隔离并不足以消除风险，因为来自可访问网页界面的局域网或管理网络的请求仍可能触发漏洞。24.10 已终止支持且没有专门修复，继续使用该分支的设备没有官方补丁可用。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://computingforgeeks.com/openwrt-25-12-7-uhttpd-vulnerability/">OpenWrt 25.12.7 Fixes Critical uhttpd Flaw: Check and Update</a></li>

</ul>
</details>

**标签**: `#OpenWrt`, `#security vulnerability`, `#router firmware`, `#uhttpd`, `#critical patch`

---

<a id="item-tech-news-3"></a>
### [SGLang v1.0.1 发布：免训练中间层循环、在线 NVFP4](https://github.com/sgl-project/sglang/releases/tag/v1.0.1) ⭐️ 7.0/10

面向推理部署者，SGLang v1.0.1 已发布，发布说明称该版本汇总 2256 个 PR、来自 485 名贡献者，并新增 Qwen4-35B-A3B、Mistral-Large-4 等一批 LLM/VLM、重排、扩散及 VLA 模型支持。运行时新增 \`--training-free-loop\`，可在不重新训练的情况下于推理时重复执行模型中间层；\`--quantization nvfp4\_online\` 则扩展到稠密模型，可直接把 BF16/FP8 checkpoint 以 NVFP4 服务而无需预先转换。发布说明给出的数据是：gpt-oss-20b 在低推理强度下启用前者的 AIME 2025 得分提高 7.6 分、推理 token 增加约 40%，Qwen3.6-27B 在单张 B300 上使用后者解码快 1.8 倍、占用从 51 GB 降至 19 GB。本版同时把运行环境提升至 PyTorch 2.15（CUDA 13.4），让图像和视频模型可直接加载社区 GGUF 与 ComfyUI FP8 文件，并继续将带硬件检测和 Cookbook 启动命令推荐的 \`sglang serve\` 标为 alpha。

github · Fridge003 · 12月22日 05:08

**「背景」** SGLang 是面向大语言模型、视觉语言模型等负载的开源推理服务框架，本版优化覆盖 speculative decoding、量化、内核与多硬件后端。\`--training-free-loop\` 在推理阶段重复执行中间层而不更新模型权重，\`nvfp4\_online\` 则把量化放到服务加载阶段，使 BF16/FP8 checkpoint 无需先离线转换。

**「影响」** 对已部署 SGLang 的团队，升级前需要核对 PyTorch/CUDA 版本与镜像拉取路径：安装 1.0.1 须使用 PyTorch 2.15/CUDA 13.4 并显式加入 \`https://download.pytorch.org/whl/cu134\` 额外索引，Docker Hub 已按平台拆分仓库，AMD 镜像改用 \`lmsysorg/sglang-rocm\`，nightly 独立到 \`lmsysorg/sglang-nightly\` 和 \`lmsysorg/sglang-rocm-nightly\`，相关自动化脚本需要同步更新。

**标签**: `#open-source`, `#LLM inference`, `#model serving`, `#release notes`, `#SGLang`

---

<a id="item-tech-news-4"></a>
### [Mistral 推出 Discovery 科学计划，携手 CERN 等机构](https://mistral.ai/news/mistral-discovery/) ⭐️ 7.0/10

Mistral AI 宣布推出 Discovery 计划，目标是让科研人员获得前沿 AI，并已与 CNRS、INRIA、多所大学、CERN、ASML 和 Samsung 建立合作。公告将合作描述为开发面向科学与工业的新研究工具，同时让这些机构最难的问题反哺 Mistral 的研究。当前公开信息仍只是合作框架，未披露具体模型、工具、开放许可、时间表或参与条件，因此不能视为已交付的技术能力或经独立验证的成果。

hackernews · notfried · 12月22日 15:58 · [社区讨论](https://news.ycombinator.com/item?id=51008586)

**「背景」** Mistral 将 Discovery 介绍为面向科学的新研究团队，计划与物理、化学和数学领域的科学家共同构建开放模型、数据集和工具（tool-1-1）。其公告进一步称，将通过 CNRS、INRIA、大学、CERN、ASML 和 Samsung 等合作奠定新研究工具的基础（tool-1-2）。

**「社区讨论」** 在 Hacker News 讨论中，有评论者认为该计划与 OpenAI 的 Voyager 项目相似，主要差别可能在于公众认知和信任，最终效果仍待观察。另有评论者把 Mistral 视为介于美国和中国两大阵营之外的替代选择，并称其开放程度较高的权重和模型阵容具有价值。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://mistral.ai/news/mistral-discovery/">Mistral Discovery : Open Science Research Team | Mistral</a></li>
<li><a href="https://news.ycombinator.com/item?id=51008586">Mistral Discovery : Frontier AI in the hands of scientists | Hacker News</a></li>

</ul>
</details>

**标签**: `#Mistral AI`, `#AI for science`, `#research partnerships`, `#frontier AI`, `#open-weight models`

---

<a id="item-tech-news-5"></a>
### [Anthropic 公开 crypto-notes：用 Claude 探索密码学可验证下界](https://github.com/anthropics/crypto-notes) ⭐️ 7.0/10

Anthropic 在 GitHub 上公开了 crypto-notes 仓库，收录一组研究笔记，记录用 Claude 探索为密码学函数寻找可验证下界的工作。笔记中的一则定理称，对某个 c&gt;0 和所有足够大的 n，存在一种公钥加密方案，使用它需要 n 个门，而破解它需要超过 n\(log n\)^c 个门。相关说明同时指出，这一差距对实用密码学仍然太弱。

hackernews · madars · 12月22日 19:56 · [社区讨论](https://news.ycombinator.com/item?id=51012335)

**「背景」** 可验证下界试图在门数等明确的计算模型中，证明破解某个密码学函数至少需要多少资源；若使用成本与破解成本只相差一个很小的因子，这样的下界就无法为实际安全参数提供有意义保障。现代密码学目前缺少这类已验证下界，安全性论证往往依赖尚未证明的困难性假设，crypto-notes 正是在这一背景下尝试让 Claude 参与寻找下界。

**「影响」** 对密码学研究者而言，这些笔记目前更适合作为开放问题和探索记录，而不是可部署方案或安全证明；它们能帮助提出和检验下界问题，但尚不足以替代现有的密码分析与安全性论证。

**「社区讨论」** 评论中的主要反馈是仓库自带索引不够用：madars 因此用 Gemini 制作了含全文检索的索引，alexcarterhq 用 6.3 Astra 为 221 篇笔记中的 187 篇生成摘要。另有评论者追问 Claude 是否会拒绝为这份材料生成摘要。

**标签**: `#cryptography`, `#AI-assisted research`, `#complexity theory`, `#LLM reasoning`, `#open research notes`

---

<a id="item-tech-news-6"></a>
### [Aurora Silicon 发布适用于 M1 至 M6 Mac 的 Linux 公测版](https://aurorasilicon.org/) ⭐️ 7.0/10

Aurora Silicon 宣布推出面向 M1 至 M6 Apple Silicon Mac 的 Linux 发行版 beta，让这些机型的用户可以在 Apple 硬件上试装 Linux。该公告在 Hacker News 上获得关注，评论中已有 M1 Air、M4 Air、M5 Max MacBook Pro 和 M6 Mac Mini 的试用反馈。项目仍处于早期阶段，用户报告的使用体验并不完全一致。

hackernews · jgoyvaerts · 12月22日 13:38 · [社区讨论](https://news.ycombinator.com/item?id=51006486)

**「背景」** 在 Aurora Silicon 之前，Asahi Linux 已率先为 Apple Silicon Mac 移植 Linux，承担了大量早期驱动与内核适配工作。Aurora Silicon 则称自己为多种 Linux 发行版提供安装器，并适配 Mac 的显示、扬声器和 Wi‑Fi 硬件；据 AppleInsider 报道，此次公开 beta 适用于大多数 M1 至 M6 Mac。

**「影响」** 希望在这些 Mac 上使用 Linux 的用户现在多了一个 beta 安装选择，但应预期硬件支持仍不均衡：有用户报告 M3 机型的游戏表现尚不理想，而 M6 Mac Mini 的初期安装也需要调试。

**「社区讨论」** 有用户称在 M1 Air、M4 Air 和 M5 Max MacBook Pro 上运行 alpha 数月后已可日常使用，另一位 M6 Mac Mini 用户表示过程不算轻松但修复推进很快。也有评论者称该项目以 Omarchy 为基础并因此拒绝尝试；另一位评论者则认为 Asahi Linux 禁止 LLM 生成代码的立场会使其落后。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://aurorasilicon.org/">Aurora Silicon | Linux and Windows on Apple Silicon</a></li>
<li><a href="https://appleinsider.com/articles/26/12/22/aurora-silicon-beta-brings-linux-to-every-apple-silicon-generation">Aurora Silicon beta brings Linux to all Apple Silicon variants</a></li>

</ul>
</details>

**标签**: `#Apple Silicon`, `#Linux`, `#ARM`, `#Omarchy`, `#M6`

---

<a id="item-tech-news-7"></a>
### [西湖大学与阿里 AI 帕金森干细胞药获 FDA 临床试验许可](https://36kr.com/newsflashes/4124214236008712?f=rss) ⭐️ 7.0/10

据 12 月 23 日消息，西湖大学刘晓东团队基于与阿里达摩院共同开发的虚拟干细胞 AI 模型，研制出帕金森病干细胞新药，并获美国食品药品监督管理局（FDA）的新药临床试验许可（IND）。该药物的方案由 AI 进行全流程模拟和筛选，因此获准进入人体试验阶段。此次消息为简讯，未披露模型架构、临床试验设计或同行评议验证结果。

rss · 36氪 · 12月23日 02:47

**「背景」** 据公开报道，阿里达摩院与西湖大学于 7 月 14 日联合发布 ReproPerturb（归元）AI 模型，用于预测小分子药物与生长因子的组合如何将细胞重编程为特定干细胞状态。该模型涉及的干细胞重编程包含 25 个谱系调控因子，理论上可形成近 400 万种组合。

**「影响」** 该许可使这款由 AI 筛选的帕金森病干细胞候选药可进入人体试验，但 IND 许可并非上市批准，后续仍需通过临床试验验证安全性和疗效；现有简讯也未说明试验启动时间、规模或设计。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://yangtzeer.com/news/research/alibaba-westlake-ai-model-stem-cell/">Alibaba , Westlake University unveil AI model to spur stem cell ...</a></li>
<li><a href="https://www.aibase.com/news/29579">Westlake University Collaborates with Alibaba Damo Academy to...</a></li>

</ul>
</details>

**标签**: `#AI drug discovery`, `#stem cell therapy`, `#FDA IND`, `#Parkinson&\#x27;s disease`, `#Alibaba DAMO Academy`

---

<a id="item-tech-news-8"></a>
### [MiniMax 联手四家国产 EDA，M4 跑通百万门级设计流程](https://mp.weixin.qq.com/s/L3OVsCe4ocYAH7yqVM5isg) ⭐️ 7.0/10

12 月 22 日，MiniMax 宣布与华大九天、概伦电子、鸿芯微纳和芯和半导体四家国产 EDA 企业达成战略合作，分别围绕芯片设计智能体、模拟芯片设计、数字芯片设计和封装方案展开。MiniMax 同时宣称，其 M4 模型已调用七款国产 EDA 工具，完成百万门级加速器从 RTL 到 55 nm 版图的全流程设计，并通过 FPGA 验证。该设计尚未流片或签核，相关结果目前由公司单方面披露，未见独立验证。

telegram · zaihuapd · 12月22日 10:15

**「背景」** EDA 是覆盖 RTL 设计、综合、布局布线和签核等环节的芯片设计软件链，数字、模拟和封装等环节通常由不同厂商的工具承担。此次合作试图把大模型智能体接入国产 EDA 工具链，由模型调用多款工具串联芯片设计流程。

**「影响与限制」** 若该流程可复现，芯片设计团队或可用模型智能体编排多款国产工具，减少跨工具脚本和人工衔接成本；但在完成流片与签核前，这一结果还不能作为 55 nm 设计可直接投产的依据。

**标签**: `#AI for EDA`, `#LLM agents`, `#chip design`, `#China semiconductor`, `#MiniMax`

---

<a id="item-tech-news-9"></a>
### [堪萨斯州因失业保险系统遭 AI 攻击宣布进入紧急状态](https://content.govdelivery.com/attachments/KSOG/2026/12/21/file_attachments/3905562/EO%2026-08%20KDOL%20Cyberattack%20Response%20Executed.pdf) ⭐️ 7.0/10

美国堪萨斯州州长劳拉·凯利 12 月 21 日宣布该州进入灾难紧急状态并签署行政令，以应对迫使失业保险系统下线的 AI 网络攻击。州劳工部称，2018 年 7 月 1 日至 2026 年 12 月 9 日期间申领者的社会安全号码、银行账户等信息可能外泄；攻击已得到控制，但系统全面恢复时间尚未确定。行政令还称，30 多个州的失业保险系统受到此类攻击影响。

telegram · zaihuapd · 12月22日 12:01

**「背景」** 堪萨斯州失业金申领通常只有两周的补报窗口；据 WIBW 报道，此次行政令允许申领人回溯到该窗口之外提交申请。据 KCUR 报道，这项措施是在本月初州劳工部系统遭网络攻击后推出的。

**「影响」** 从影响范围看，Stateline 12 月 10 日报道当时至少 17 个州的失业系统遭 AI 驱动的网络攻击，CNBC 同日称至少 8 个州的失业福利系统不可用；堪萨斯州行政令则称 30 多个州受到此类攻击影响。对受影响的申领人而言，社会安全号码和银行账户信息可能外泄，需警惕身份盗用和账户被冒用；在系统全面恢复时间未定的情况下，放宽补报期限只是临时缓解措施。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.kcur.org/2026-12-21/gov-kelly-declares-state-of-emergency-in-response-to-kansas-unemployment-system-cyberattack">Kansas Gov. Kelly declares state of emergency in response to ...</a></li>
<li><a href="https://www.wibw.com/2026/12/21/gov-kelly-issues-disaster-declaration-executive-order-response-kdol-ai-cyberattack/">Gov. Kelly issues disaster declaration, executive order after ...</a></li>
<li><a href="https://www.cnbc.com/2026/12/10/unemployment-insurance-websites-down-in-several-us-states-after-suspected-cyberattack.html">Unemployment insurance websites down in several U.S. states ...</a></li>
<li><a href="https://stateline.org/2026/12/10/at-least-17-state-unemployment-systems-hit-by-ai-cyberattacks/">At least 17 state unemployment systems hit by AI cyberattacks</a></li>
<li><a href="https://www.insurancejournal.com/news/national/2026/12/10/895307.htm">Unemployment Insurance Sites Down in Several States After ...</a></li>

</ul>
</details>

**标签**: `#cybersecurity`, `#AI`, `#government systems`, `#data breach`, `#unemployment insurance`

---

<a id="item-tech-news-10"></a>
### [SemiAnalysis 估算内蒙古数据中心承诺容量约 34GW，已交付约 4GW](https://newsletter.semianalysis.com/p/chinas-west-texas-inside-inner-mongolias) ⭐️ 7.0/10

SemiAnalysis 报告估算，截至 11 月，内蒙古数据中心承诺容量约 34GW，其中乌兰察布约占 25GW；全区已交付和在运容量各约 4GW，并预计在运容量将在 2026 年至 2028 年间增至三倍。报告将电力输送而非本地发电列为扩张的主要瓶颈：当地电力供应充足，但难以送到园区，预计 2027 年供电偏紧；在建专用电力设施按规划可支撑 7.6GW 负载，仍不足以覆盖全部承诺容量。上述数字均为该机构的估算与规划预期，不属于已投运能力。

telegram · zaihuapd · 12月22日 13:43

**「背景」** “承诺容量”指已签约或已规划的数据中心负载规模，与实际交付、通电投运的容量并不相同，两者差额取决于园区建设进度和配套输电设施。内蒙古（尤其是乌兰察布）之所以成为算力基地，依托的是本地发电资源；这份报告指出，限制因素已经从发电能力转向将电力送入园区的输送环节。

**「影响」** 对计划在这些园区部署算力的运营方而言，约 34GW 承诺容量在 2027 年前难以全部转化为可用电力，在建专用电力设施规划的 7.6GW 供电能力与承诺容量之间存在明显缺口。这意味着项目实际通电时间将取决于输电设施的建设进度，而非数据中心土建完工时间；有部署计划的一方需要把供电周期纳入排期，并核实具体园区的供电条件。

**标签**: `#AI infrastructure`, `#data centers`, `#power grid`, `#China`, `#SemiAnalysis`

---

<a id="item-tech-news-11"></a>
### [SpaceX 星舰第 16 次试飞首次回收整箭](https://www.spacex.com/launches/starship-flight-16) ⭐️ 7.0/10

SpaceX 星舰第 16 次试飞于 12 月 21 日从得克萨斯州 Starbase 的 2 号发射台升空，12 月 22 日上面级返回，实现轨道发射系统首次完整回收。超级重型助推器在 33 台猛禽发动机推动下升空，完成热分离和返航流程，并被 2 号塔的机械臂捕获，成为首枚完成发射与返回的 V3 助推器。星舰在轨部署 24 颗 Starlink V3 卫星，在太空飞行约 22 小时后点火再入，最终同样被发射塔机械臂捕获。

telegram · zaihuapd · 12月23日 00:58

**「背景」** 截至 2026 年 12 月 22 日，星舰累计发射 16 次，其中 11 次成功、5 次失败；第 16 次飞行是助推器与上面级首次在同一架次中均被捕获，且捕获均在同一个发射台完成。外部报道还称，助推器 23 是首枚被捕获的 Block 3 超级重型助推器，升空约 6 分半钟后在 Starbase 2 号台被捕获；上面级 Ship 43 则进入轨道并开始部署 24 颗 Starlink V3 卫星。

**「影响」** 对 Starlink 部署任务而言，本次飞行在同一架次中验证了 24 颗 V3 卫星入轨部署与上面级返回发射场捕获，SpaceX 在飞行前也把这两项列为上面级主要目标。来源内容表明整箭回收已在本次试飞中实现，但这仍是试飞结果，尚不能据此认定相关回收流程已进入常态化运营。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/List_of_Starship_launches">List of Starship launches - Wikipedia</a></li>
<li><a href="https://www.youtube.com/watch?v=j-ktWgZ9iFA">Starship Flight 16 : Booster Caught , Ship 43 in Orbit - YouTube</a></li>
<li><a href="https://en.wikipedia.org/wiki/List_of_Starship_launches">List of Starship launches - Wikipedia</a></li>
<li><a href="https://www.spacex.com/launches/starship-flight-16">SpaceX - Starship Flight 16</a></li>

</ul>
</details>

**标签**: `#SpaceX`, `#星舰`, `#可重复使用火箭`, `#航天工程`, `#硬件`

---

## 财经新闻

<a id="item-finance-news-1"></a>
### [京东决定向追觅注资；东京房价创 21 年最大跌幅；字节 23.32 亿元上海拿地](https://36kr.com/p/4124060129824775?f=rss) ⭐️ 8.0/10

12 月 22 日，36 氪获悉京东集团决定向追觅科技注资，帮助其恢复经营连续性；追觅 CEO 俞浩随后发文致谢，称将聚焦主业并完善公司治理。该要闻汇总还提到，11 月东京中心六区公寓挂牌价平均降幅扩大至 8.5%，超过 2008 年 12 月的 8.1%，创 21 年最大跌幅；字节跳动旗下汇智观云以 23.32 亿元竞得上海徐汇商办地块。

rss · 36氪 · 12月23日 00:11

**「背景」** 此前有报道称，追觅创始人俞浩曾赴北京寻求融资并与京东接洽；东京中心六区指千代田、中央、港区、新宿、文京和涩谷，相关数据来自房地产研究机构东京 Kantei。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://3g.china.com/act/news/10000169/20261222/50074131.html">京东向追觅科技注资 助力走出困境恢复经营_中华网</a></li>
<li><a href="https://news.bjd.com.cn/2026/12/21/12075674.shtml">东京房价崩了，中心二手房挂牌价创21年最大跌幅，六成房子降价</a></li>
<li><a href="https://www.163.com/dy/article/LEP9UEC20519QIKK.html">东京中心六区公寓挂牌价11月平均降幅扩至8.5%，日本央行12月加息至1.5...</a></li>

</ul>
</details>

**标签**: `#京东注资追觅`, `#东京楼市`, `#字节跳动拿地`, `#英伟达评级`, `#日本央行加息`

---

<a id="item-finance-news-2"></a>
### [商务部：1—11 月以旧换新带动相关商品销售超 2.2 万亿元](https://36kr.com/newsflashes/4124142546505732?f=rss) ⭐️ 8.0/10

商务部消费促进司负责人谈 2026 年 1—11 月消费市场情况称，消费品以旧换新带动相关商品销售超 2.2 万亿元，惠及超 2.8 亿人次；同期社会消费品零售总额 46.1 万亿元，同比增长 1.0%，其中除汽车以外的消费品零售额增长 2.8%。

rss · 36氪 · 12月23日 01:34

**「背景」** 据商务部等七部门于 2025 年 12 月联合印发的通知，2026 年将继续实施消费品以旧换新政策，并要求提质增效（此前自 2024 年以来，商务部会同各地推进实施）。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.gov.cn/zhengce/zhengceku/202512/content_7053397.htm">商务部等7部门关于提质增效实施2026年消费品以旧换新政策的通知_国务...</a></li>
<li><a href="https://www.gov.cn/zhengce/202512/content_7053399.htm">商务部消费促进司负责人解读《关于提质增效实施2026年消费品以旧换新...</a></li>

</ul>
</details>

**标签**: `#中国消费`, `#社会消费品零售总额`, `#以旧换新政策`, `#新能源汽车`, `#宏观经济数据`

---

<a id="item-finance-news-3"></a>
### [标普将英伟达长期信用评级下调至 AA-，展望负面](https://api3.cls.cn/share/article/2569519?os=web&amp;sv=8.7.9&amp;app=) ⭐️ 7.0/10

标普将英伟达的长期信用评级从 AA 下调一档至 AA-，展望为负面。标普称，下调依据是近期披露的内部控制重大缺陷、高管监督不足以及正在进行的调查，同时表示公司业务与财务基本面依然强劲。

rss · 财联社-电报-加红 · 12月22日 17:06

**「背景」** 此前在 11 月 25 日，标普已将英伟达的 AA 评级列入负面观察名单，理由是按当时情况看，董事会尚未针对可能存在的管理与治理缺陷采取补救行动。

**「影响」** 标普表示，潜在出口管制违规与持续调查对英伟达构成信用下行风险；这意味着持有其债券的投资者面临略高的信用风险。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.spglobal.com/ratings/en/regulatory/article/-/view/type/HTML/id/3667832">NVIDIA Corp. &#x27;AA&#x27; Ratings Placed On CreditWatch N | S&amp;P ...</a></li>
<li><a href="https://www.cnbc.com/2026/12/22/nvidia-nvda-downgrade.html">Nvidia credit rating cut by S&amp;P due to ‘potential export ...</a></li>

</ul>
</details>

**标签**: `#英伟达`, `#标普`, `#信用评级`, `#公司治理`, `#出口管制风险`

---

<a id="item-finance-news-4"></a>
### [日本央行会议纪要警示 AI 投资热潮或引发金融市场回调](https://36kr.com/newsflashes/4124195295760640?f=rss) ⭐️ 7.0/10

日本央行会议纪要警告，AI 相关投资虽在提振经济增长，但若利润跟不上大规模支出，金融市场可能显著回调，并提示 AI 投资融资、海外非银行金融机构及网络攻击等风险。

rss · 36氪 · 12月23日 02:28

**「背景」** 日本央行定期发布《金融系统报告》评估金融体系风险；第一生命经济研究所依据该报告的分析指出，AI 相关投资近年大幅增加，海外非银行金融机构在资金供给中的作用上升。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.dlri.co.jp/report/asset/672206.html">AI関连投资の失速は日本にどう波及するか ～日银の金融システムレポー...</a></li>
<li><a href="https://www.boj.or.jp/en/research/brp/fsr/index.htm">Financial System Report : 日本银行 Bank of Japan</a></li>

</ul>
</details>

**标签**: `#日本央行`, `#金融稳定`, `#AI投资`, `#市场风险`, `#非银金融`

---

<a id="item-finance-news-5"></a>
### [韩国拟将央行总部迁至世宗市](https://36kr.com/newsflashes/4124146808213513?f=rss) ⭐️ 7.0/10

韩国政府宣布将把韩国央行总部从首尔迁至首尔以南约 120 公里的行政首都世宗市，称此举旨在加强经济与金融政策协调并提高危机应对能力；央行估计搬迁至少需要八年，耗资超过 1 万亿韩元（约 7.5 亿美元）。

rss · 36氪 · 12月23日 01:50

**「背景」** 由于现行央行法要求总部必须设在首尔，该计划须先经国会修法。央行内部反对搬迁，员工正就是否发起总罢工进行投票；若实施，将是该行 1950 年成立以来的首次罢工。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.guancha.cn/GuoJi%C2%B7ZhanLue/2026_12_21_913367.shtml">韩 国 央 行 与李在明政府正面交锋：酝酿76年来首次大罢工</a></li>

</ul>
</details>

**标签**: `#韩国央行`, `#机构搬迁`, `#央行独立性`, `#金融政策`, `#世宗市`

---
{% endraw %}
