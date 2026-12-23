---
layout: default
title: "Horizon Summary: 2026-12-23 (ZH)"
date: 2026-12-23
lang: zh
---

{% raw %}
> 从 105 条内容中筛选出 15 条重要资讯。

---

**科技新闻**
1. [Shellvetica：嵌入 TrueType 字体的交互式 shell](#item-tech-news-1) ⭐️ 7.0/10
2. [UTM 5.0.8 为 Apple Virtualization 加入快照与一次性虚拟机](#item-tech-news-2) ⭐️ 7.0/10
3. [微软 14 亿栋建筑足迹数据集的质量与边界问题](#item-tech-news-3) ⭐️ 7.0/10
4. [智谱开源 GLM-5.4 权重：首个 Loop Transformer 旗舰](#item-tech-news-4) ⭐️ 7.0/10
5. [Claude Code 作者称 Anthropic 合并代码近 100% 由 Claude 编写](#item-tech-news-5) ⭐️ 7.0/10
6. [乌兰察布 AI 算力签约超 25 吉瓦，字节租用规模居首](#item-tech-news-6) ⭐️ 7.0/10
7. [美国国会正梦游般走向对华战争](#item-tech-news-7) ⭐️ 7.0/10
8. [OpenAI 筹备 ChatGPT Business 数据共享换积分，授权永久有效](#item-tech-news-8) ⭐️ 7.0/10
9. [苹果修复 boringssl 证书验证漏洞，iOS/macOS 需升级](#item-tech-news-9) ⭐️ 7.0/10

**科技博客**
1. [vLLM 首日支持循环 MoE 模型 GLM-5.4](#item-tech-blog-1) ⭐️ 8.0/10

**财经新闻**
1. [奥驰亚与日本烟草提高帝国品牌收购报价至约 300 亿英镑](#item-finance-news-1) ⭐️ 8.0/10
2. [京东决定向追觅科技注资，俞浩发文致谢](#item-finance-news-2) ⭐️ 8.0/10
3. [济高发展银行账户累计冻结 6.71 亿元 股票 12 月 25 日起变更为“ST 高发”](#item-finance-news-3) ⭐️ 7.0/10
4. [美国 11 月 PCE 同比涨 3.8%，高于预期](#item-finance-news-4) ⭐️ 7.0/10
5. [国家发改委就虚拟货币“挖矿”释义公开征求意见，拟覆盖矿机产销与矿池运营](#item-finance-news-5) ⭐️ 7.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [Shellvetica：嵌入 TrueType 字体的交互式 shell](https://eieio.games/shellvetica/) ⭐️ 7.0/10

Shellvetica 将交互式 shell/终端嵌入 TrueType 字体，并在浏览器中提供可操作的演示。评论者实测确认单行命令可以执行，但演示视频中跨行写入 example.txt 的流程在浏览器 demo 里不会保留状态；按提示改用分号连接后，\`echo hi &gt; example.txt; cat example.txt\` 可正常工作。

hackernews · samwho · 12月23日 17:13 · [社区讨论](https://news.ycombinator.com/item?id=51025885)

**「背景」** Shellvetica 的项目页面称，它利用 TrueType shaping 在字体中实现一个类 Unix 操作系统，适合 cut、grep 等基础数据处理以及 ed 文本编辑。也就是说，该项目把通常用于字形渲染的字体排印机制当成了可执行环境。

**「影响」** 在浏览器 demo 中复现时，用户需要把演示视频里的多行操作改写为分号分隔的单行；否则前一条命令写入的文件不会出现在后续命令中。

**「社区讨论」** 评论者称这个项目“离谱”且令人印象深刻，并有人表示自己实际玩过；也有人追问 TrueType 字体为何能承载脚本。pimlottc 则指出，自己一开始因多行示例失败而困惑，随后确认改为单行后即可运行。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://eieio.games/shellvetica/">The Shellvetica Font Operating System - eieio.games</a></li>

</ul>
</details>

**标签**: `#TrueType fonts`, `#shell`, `#browser demo`, `#creative coding`, `#technical hack`

---

<a id="item-tech-news-2"></a>
### [UTM 5.0.8 为 Apple Virtualization 加入快照与一次性虚拟机](https://github.com/utmapp/UTM/releases/tag/v5.0.8) ⭐️ 7.0/10

UTM 5.0.8 将快照和一次性虚拟机功能引入 Apple Virtualization 支持，并带来图形方面的改进，面向在 Mac 上运行虚拟机的用户。此次更新把这两项能力放到 Apple Virtualization 后端，而现有材料未提供性能基准或独立测试结果。对依赖回滚或临时环境的用户，实际收益仍需结合磁盘占用和兼容性自行验证。

hackernews · BOOSTERHIDROGEN · 12月23日 04:44 · [社区讨论](https://news.ycombinator.com/item?id=51018472)

**「背景」** UTM 是面向 Apple 设备的开源虚拟机应用，使用 QEMU，并在 Apple Silicon 上通过 Apple Hypervisor framework 运行 ARM64 操作系统。根据 UTM 发布页面，快照功能覆盖 macOS 和 iOS 26 上的 QEMU 虚拟机，以及 macOS 27 上的 Apple Virtualization 虚拟机。

**「影响」** 在 Apple Virtualization 上使用快照的用户应预留足够磁盘空间，因为社区报告称创建快照会生成新的 .asif 中间磁盘镜像，并可能让虚拟机占用持续增长。

**「社区讨论」** 有用户报告，UTM 5 的快照在 Mac 上“看起来可用”，但创建后会生成额外的 .asif 磁盘镜像，并可能使虚拟机占用持续增长；另有用户称，几年前遇到问题时在 Discord 求助，主要反应似乎是惊讶于其把 UTM 用于实际工作而非提供帮助，并认为该项目相较 QEMU 仍显年轻。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://github.com/utmapp/UTM/releases">Releases · utmapp/ UTM · GitHub</a></li>
<li><a href="https://getutm.app/">UTM | Virtual machines on Apple devices</a></li>
<li><a href="https://opennavo.com/apps/utm@beta">UTM Beta for Mac – Download &amp; Install · OpenNavo</a></li>

</ul>
</details>

**标签**: `#virtualization`, `#macOS`, `#open-source`, `#VM snapshots`, `#Apple Virtualization`

---

<a id="item-tech-news-3"></a>
### [微软 14 亿栋建筑足迹数据集的质量与边界问题](https://tech.marksblogg.com/ms-buildings-2026-11.html) ⭐️ 7.0/10

这篇文章对微软约 14 亿栋建筑的全球建筑足迹数据集进行了技术性考察，重点讨论的是数据集在全球尺度下出现的边界情况和数据质量问题，而非新的模型或数据发布。文章面向机器学习与地理空间从业者，分析自动检测结果在实际使用中需要留意的误差与质量风险。

hackernews · marklit · 12月23日 07:44 · [社区讨论](https://news.ycombinator.com/item?id=51019777)

**「背景」** 该数据集是微软的 GlobalMLBuildingFootprints，基于 Bing Maps 在 2014 至 2024 年间的影像（包括 Maxar、Airbus 和 IGN France 的影像）检测出约 14 亿栋建筑，并以 CDLA Permissive 2.0 许可免费提供下载和使用（tool-1-1）。较早的 Planetary Computer 版本曾报告从 2014 至 2021 年影像中检测出超过 9.99 亿栋建筑（tool-1-2），当前规模是多个发布版本持续累积和扩充的结果（tool-1-1）。

**「影响」** 对于下载并复用该数据集的开发者和地理空间团队，文章中提到的质量问题意味着不能把每个自动提取的建筑轮廓都视为准确结果，需要在入库或分析前进行质量检查，必要时进行人工复核。

**「社区讨论」** 评论区有人质疑示例图像看起来相当干净，为什么仍会出现一栋建筑被拆成两栋、或相邻建筑被合并的情况；也有人认为，这类大规模数据集的边界情况最终仍需要大量人工判断或接受妥协，并指出用 LLM 逐栋处理 14 亿栋建筑在成本和速度上仍不现实。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://github.com/microsoft/GlobalMLBuildingFootprints">GitHub - microsoft/GlobalMLBuildingFootprints: Worldwide ...</a></li>
<li><a href="https://planetarycomputer.microsoft.com/dataset/ms-buildings">Microsoft Building Footprints | Planetary Computer</a></li>

</ul>
</details>

**标签**: `#geospatial data`, `#computer vision`, `#large-scale datasets`, `#data quality`, `#building footprints`

---

<a id="item-tech-news-4"></a>
### [智谱开源 GLM-5.4 权重：首个 Loop Transformer 旗舰](https://huggingface.co/zai-org/GLM-5.4) ⭐️ 7.0/10

智谱（Z.ai）于 12 月 23 日在 Hugging Face 上线 GLM-5.4 的开放权重，这是其首个基于 Loop Transformer 架构的旗舰模型，官方称其智能水平可比肩 2 万亿至 3 万亿参数模型。模型定位为以代码为底座的“泛化编程”，本地部署支持 SGLang、vLLM、TokenSpeed 和 Transformers，也可通过 Z.ai 平台 API 调用。Hugging Face Jobs 则列出微调、批量推理、基准测试和生成 4-bit 量化版本等能力。

hackernews · leumon · 12月23日 14:42 · [社区讨论](https://news.ycombinator.com/item?id=51023701)

**「背景」** Loop Transformer 的已知设计是让部分网络层在每个 token 上重复执行；外部资料称 GLM-5.4 的 78 层中有 28 层会执行两次。当前 item 所附材料只确认它是智谱首个基于该架构的旗舰模型，并给出“对标 2 万亿至 3 万亿参数模型”的官方说法；层数细节来自第三方整理，而非模型卡原文。

**「影响」** 对考虑从 GLM-5.3 迁移或做本地评估的团队，当前材料没有给出 GLM-5.4 的许可、参数量和公开基准，选型时应先复现代码与非代码任务；OpenLM.ai 的整理显示上一代 GLM-5.3 曾在 Terminal Bench 3.0、Agents’ Last Exam 等公开基准达到开源 SOTA，但这些成绩不能直接外推到 5.4。评论还指出，较小量化版本的 README 建议 8×B300 配置（约 55 万美元），个人自托管门槛很高。

**「社区讨论」** 评论区的讨论偏分散：有人对 GLM-5.4 表示期待，也有人追问循环模型是否会在中间迭代次数上验证推理正确性，以及为何权重下载总晚于 API 发布；还有用户质疑较小量化版本对 8×B300 的硬件要求是否现实。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://huggingface.co/zai-org/GLM-5.4">zai -org/ GLM - 5 . 4 · Hugging Face</a></li>
<li><a href="https://www.youtube.com/watch?v=HVey00YZ5Xk">GLM - 5 . 4 Is Here: The First Loop Transformer , and What... - YouTube</a></li>
<li><a href="https://openlm.ai/glm-5.4/">GLM - 5 . 4 | OpenLM.ai</a></li>

</ul>
</details>

**标签**: `#open-weight-models`, `#LLM`, `#open-source-AI`, `#model-release`, `#huggingface`

---

<a id="item-tech-news-5"></a>
### [Claude Code 作者称 Anthropic 合并代码近 100% 由 Claude 编写](https://simonwillison.net/2026/Dec/23/boris-cherny/) ⭐️ 7.0/10

Simon Willison 引述 Claude Code 创建者 Boris Cherny 的说法：Claude Code 在 2025 年 2 月推出时，Claude 仅编写了 Anthropic 已合并代码中的低个位数百分比；15 个月后这一比例超过 80%，如今接近 100%，而 Cherny 称自己已一年多没有手写一行代码。Cherny 还表示，团队最初制定六个月路线图，第一期耗时 4–6 个月完成，之后分别缩短到 2–3 个月和一个月，最终放弃长期路线图，转而专注于改进迭代和决定下一步要做什么的流程。上述数字和说法均为 Cherny 自报，未提供统计方法或第三方验证，原文以“软件奇点”为论述框架。

rss · Simon Willison · 12月23日 10:29

**「背景」** “软件奇点”是 Cherny 用来概括 AI 开始主导软件开发这一转变的提法；Simon Willison 的页面只摘录了其中的关键段落，没有提供更多统计口径或技术细节。这里的“合并代码占比”指 Anthropic 内部已合并代码中由 Claude 编写的份额，并不是公开基准测试中的独立成绩。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.gzt.com/teknoloji/yapay-zeka-insanligin-onune-mi-geciyor-anthropic-yoneticisinden-carpici-aciklama-tekillik-donemi-basladi-4292501">Yapay zeka insanlığın önüne mi geçiyor? Anthropic yöneticisinden...</a></li>

</ul>
</details>

**标签**: `#AI coding agents`, `#Claude Code`, `#Anthropic`, `#software engineering`, `#developer productivity`

---

<a id="item-tech-news-6"></a>
### [乌兰察布 AI 算力签约超 25 吉瓦，字节租用规模居首](https://36kr.com/p/4124681232257033?f=rss) ⭐️ 7.0/10

乌兰察布正从承接云计算的机房基地转向大模型算力集群：截至 11 月，全市已签约 109 个算力中心项目，签约 IT 负荷超过 25 吉瓦，已投运约 1.3 吉瓦。今年前 9 个月，当地算力产业用电 55.21 亿度，已超过去年全年的 43 亿度，官方预计全年将突破 80 亿度；北京至乌兰察布的直连光缆单向时延为 2.1 毫秒，截至 2026 年上半年，近四成已投运算力服务北京需求。租赁需求高度集中于少数大厂，业内人士估算字节、阿里、腾讯、快手和小米等可占市场八成以上，其中字节租用规模居首、可能是阿里的两倍；字节旗下火山引擎的吉瓦级自建项目已动工。扩张也出现分化：DeepSeek 等推进扩租，智谱参与的合建机房因供电、制冷标准未谈拢而闲置；腾讯主要依赖租赁，核心节点分布在贵州、广东。

rss · 36氪 · 12月23日 10:43

**「背景」** 乌兰察布自 2013 年起发展云计算数据中心，华为、苹果等企业先后落地，早期机房主要为云计算和数据存储建设，单栋供电容量通常只有 10 至 20 兆瓦。2023 年大模型需求到来后，阿里三处自建机房的算力很快用满，当地项目也从通用数据中心转向 AI 数据中心：乌兰察布市大数据管理局 2025 年 1 月披露，36 个签约项目中 33 个为 AI 数据中心，已投运算力九成以上是 AI 算力。

**「影响」** 对第三方 AIDC 运营商而言，整栋出租模式让扩张更接近房地产开发：需先拿到字节、阿里等大客户租约，再凭租约融资建设下一栋楼；一座 30 兆瓦机房楼投资约 5 亿元，按每千瓦每月 230 元租金测算月收约 700 万元，计入设备折旧、人工和融资成本后，回本期要 7 至 8 年。部分运营商已清退只租几十个机柜的传统“散户”，把资源集中给能整栋承租的大客户。

**标签**: `#AI infrastructure`, `#data centers`, `#China tech`, `#compute power`, `#cloud`

---

<a id="item-tech-news-7"></a>
### [美国国会正梦游般走向对华战争](https://newsletter.semianalysis.com/p/congress-is-sleepwalking-into-war) ⭐️ 7.0/10

美国国会两院已通过并送交特朗普总统签署 S.6088，该法案将远程访问控制写入法律，并要求美国商务部工业与安全局（BIS）在 60 天内发布最终规则；法案还打包了 MATCH、BLADE、AI OVERWATCH、Chip Security 及将 ECRA 罚款提高至四倍等条款。此前，BIS 于 11 月 19 日发布远程访问临时最终规则，设定 2 月 17 日为合规截止日，并对马来西亚、新加坡、泰国、印尼和巴西的芯片出货新增许可要求；12 月 18 日又将 47 家实体列入实体清单，把 Aolani、ZData、Aperia、Novagate 及 Megaspeed 印尼分支等东南亚 GPU 云服务商列入其中。SemiAnalysis 的 Dylan Patel 认为，这轮管制升级范围过宽，可能招致中国贸易反制，并警告 BIS 缺乏执行国会新授权所需的预算和技术人员。

rss · Semianalysis · 12月23日 14:03

**「背景」** 这些措施原本被纳入 12 月 8 日公布的国防授权法案（NDAA）妥协文本。12 月 20 日，参议院以 56-42 未能通过 NDAA 的 cloture，随后将 MATCH、BLADE、Super RASA、AI OVERWATCH、Chip Security 和四倍 ECRA 处罚等条款剥离为独立法案 S.6088。

**「影响」** 对 AI 芯片供应链而言，向马来西亚、新加坡、泰国、印尼和巴西的出货现在需要申请许可，而 12 月 18 日被列入实体清单的东南亚 GPU 云服务商将被切断美国零件与支持；依赖这些服务商或经第三地远程访问美国芯片的企业，需按 2 月 17 日截止日调整合规安排。

**标签**: `#export controls`, `#semiconductors`, `#AI chips`, `#US-China policy`, `#BIS regulations`

---

<a id="item-tech-news-8"></a>
### [OpenAI 筹备 ChatGPT Business 数据共享换积分，授权永久有效](https://www.testingcatalog.com/openai-prepares-chatgpt-business-credits-for-data-sharing/) ⭐️ 7.0/10

据 TestingCatalog 报道，OpenAI 正筹备 ChatGPT Business 数据共享计划：工作区所有者可选择加入，以工作区内容换取用于模型开发的 ChatGPT 积分，积分按付费席位数、每席费率和参与周数计算，仅限 ChatGPT 使用且不可转让或兑现。只有工作区所有者能开启或退出，开启后成员会收到通知。积分奖励结束后共享仍会继续，直至主动退出；退出虽停止收集新内容，但 OpenAI 对已共享内容的开发使用授权永久有效。敏感、机密及专有信息须先脱敏，受保护健康信息或儿童个人数据不得共享。

telegram · zaihuapd · 12月23日 04:09

**「背景」** OpenAI 网站设有 ChatGPT Business 内容共享条款页面，适用于选择加入、将内容共享给 OpenAI 用于模型训练及其他开发目的的组织；其帮助文档也涵盖 ChatGPT Business 的积分、数据共享与隐私管理。

**「影响」** 若工作区所有者开启该计划，企业须在开启前完成可共享范围审查和脱敏；退出只能阻止未来收集，无法撤回对已共享内容的开发使用授权。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://openai.com/policies/chatgpt-business-content-sharing-terms/">ChatGPT Business Content Sharing Terms - OpenAI</a></li>
<li><a href="https://help.openai.com/en/articles/20001155-managing-credits-and-spend-controls-in-chatgpt-business">Managing credits and spend controls in ChatGPT Business</a></li>
<li><a href="https://help.openai.com/en/articles/8798634-managing-data-sharing-and-privacy-in-chatgpt-business">Managing data, sharing, and privacy in ChatGPT Business</a></li>

</ul>
</details>

**标签**: `#OpenAI`, `#ChatGPT Business`, `#AI training data`, `#enterprise privacy`, `#data governance`

---

<a id="item-tech-news-9"></a>
### [苹果修复 boringssl 证书验证漏洞，iOS/macOS 需升级](https://support.apple.com/en-mide/150287) ⭐️ 7.0/10

苹果于 12 月 21 日发布 macOS Sequoia 15.8.5，修复 boringssl 组件中的证书验证漏洞 CVE-2026-114015；苹果称处于特权网络位置的攻击者可能借此截获网络流量，并通过改进证书验证机制修复该问题。次日，GitHub 用户 3j27 向 mitmproxy 提交 \#8731 号拉取请求，拟加入对该漏洞的支持；相关内容称攻击者可对 27.3.1 之前版本的 iOS 和 macOS 实施中间人攻击。报道称已出现针对该漏洞的工具化利用尝试，受影响用户可升级至 27.3.1、18.7.13 等最新安全版本。

telegram · zaihuapd · 12月23日 15:58

**「背景」** HTTPS/TLS 客户端通常通过验证服务器证书链来确认对端身份；若证书验证不充分，处于网络路径中的攻击者便可使用伪造证书实施中间人攻击。Rapid7 将 CVE-2026-114015 描述为证书验证问题，并列出 iOS/iPadOS 27.3.1、iOS/iPadOS 18.7.13、Safari 27.3.1 和 HomePod 软件 27.3.1 等修复版本。OpenCVE 也将其归类为可导致中间人攻击的 Apple 证书验证缺陷。

**「影响与处置」** 尚未升级到修复版本的 iOS 和 macOS 用户，在攻击者能够占据特权网络位置时，仍可能面临流量被中间人截获的风险；设备管理员应清点终端并优先安排升级，无法立即升级时应避免在不受信任的网络中传输敏感数据。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.rapid7.com/db/vulnerabilities/cve-2026-114015/">CVE-2026-114015: Improper Certificate Validation - Rapid7</a></li>
<li><a href="https://app.opencve.io/cve/CVE-2026-114015">CVE-2026-114015 - Vulnerability Details - OpenCVE</a></li>

</ul>
</details>

**标签**: `#Apple`, `#security vulnerability`, `#iOS`, `#macOS`, `#mitmproxy`

---

## 科技博客

<a id="item-tech-blog-1"></a>
### [vLLM 首日支持循环 MoE 模型 GLM-5.4](https://vllm.ai/blog/2026-12-23-glm54-day0) ⭐️ 8.0/10

rss · vLLM Blog · 12月23日 00:00

**「背景」** GLM-5.4 是 754B 总参数、约 32B 激活、支持 1M 上下文的 MoE 模型，其中间 28 层执行两次，使每个 token 实际经过 106 层计算，却只存储 78 层权重。这给推理带来额外计算与 KV 管理难题。

**「方案」** vLLM 在构建时将 78 层展开为 106 个执行槽，第二遍槽位复用第一遍权重和 top-k 选择，仅维护自己的 KV，并在区域入口应用门控更新。后一遍的稀疏注意力分为前缀库（2048）和窗口库（128），在 512 维潜空间合并后再做 W\_UV，等价于单次 softmax，窗口层还能释放旧页。低延迟 TP8 路径用融合内核处理 all-reduce、残差、归一化、量化和循环更新，单会话解码步由 12.80 ms 降至 8.90 ms，16 并发仍快 14%。长上下文用 PCP×DCP 分片，DFlash2 按执行槽提取隐藏状态；AMD 与 Ascend 也有对应稀疏注意力实现。RL 侧，vLLM rollout 与 Megatron-LM 训练在 MXFP8 全模型上逐位一致，前 41 步的 18.6M 生成 token 无差异。

**「启示」** 作者认为，把循环层建模为共享权重的执行槽，可将模型特有逻辑与硬件内核解耦，使推理框架能快速支持此类循环 MoE，并实现训练与推理的逐位一致。

**标签**: `#LLM inference`, `#vLLM`, `#looped models`, `#sparse attention`, `#speculative decoding`

---

## 财经新闻

<a id="item-finance-news-1"></a>
### [奥驰亚与日本烟草提高帝国品牌收购报价至约 300 亿英镑](https://www.bloomberg.com/news/articles/2026-12-23/altria-japan-tobacco-raise-bid-for-imperial-say-offer-is-final) ⭐️ 8.0/10

奥驰亚集团与日本烟草已将对英国帝国品牌公司的收购报价提高至约 300 亿英镑（约 383 亿美元），并将该报价称为“最佳且最终”报价，截止日为平安夜。

rss · Bloomberg Markets · 12月23日 13:31

**「背景」** 据 Crozax 报道，帝国品牌此前曾一致否决奥驰亚与日本烟草提出的 288 亿英镑收购方案，认为该报价显著低估公司价值。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://crozax.com/blog/imperial-brands-rejects-altria-japan-tobacco-bid-december-2026">Imperial Brands Rejects £ 28.8 Billion Altria Bid</a></li>

</ul>
</details>

**标签**: `#M&amp;A`, `#tobacco`, `#Altria`, `#Japan Tobacco`, `#Imperial Brands`

---

<a id="item-finance-news-2"></a>
### [京东决定向追觅科技注资，俞浩发文致谢](https://36kr.com/p/4124060129824775?f=rss) ⭐️ 8.0/10

12 月 22 日，京东集团宣布决定向追觅科技注资，帮助其走出困境并恢复经营连续性，具体金额未公布。追觅科技 CEO 俞浩随后发文感谢京东，称将聚焦主业、完善公司治理，当前首要任务是恢复生产、稳住团队。

rss · 36氪 · 12月23日 00:11

**「背景」** 此前，追觅在 2026 年 8 月已宣布收缩部分探索业务，将核心资源集中于智能家庭、户外庭院、智能出行和具身智能四个方向。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.guancha.cn/ChanJing/2026_12_22_913563.shtml">追 觅 俞 浩 ：感谢 京 东 支持，深刻反思自己，未来坚定聚焦主业</a></li>

</ul>
</details>

**标签**: `#京东追觅注资`, `#东京房价`, `#日本央行加息`, `#字节跳动拿地`, `#英伟达评级下调`

---

<a id="item-finance-news-3"></a>
### [济高发展银行账户累计冻结 6.71 亿元 股票 12 月 25 日起变更为“ST 高发”](https://api3.cls.cn/share/article/2570864?os=web&amp;sv=8.7.9&amp;app=) ⭐️ 7.0/10

济高发展公告称，因主要银行账户仍处于冻结状态，公司股票将于 2026 年 12 月 24 日停牌一日，12 月 25 日起复牌并被实施其他风险警示，简称变更为“ST 高发”。截至目前，公司银行账户累计被冻结 67,097.89 万元（约 6.71 亿元），占最近一期经审计货币资金余额的 82.41%。

rss · 财联社-电报-加红 · 12月23日 13:44

**「背景」** 根据上交所《股票上市规则》第 9.8.1 条第一款第（五）项，主要银行账户被冻结即触及其他风险警示情形；据同花顺报道，此次冻结与公司及控股股东诉讼相关事项有关。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://stock.10jqka.com.cn/20261223/c683207010.shtml">济高发展：银行账户累计被冻结6.71亿元，股票12月25日起被实施其他风...</a></li>

</ul>
</details>

**标签**: `#银行账户冻结`, `#其他风险警示`, `#股票停牌`, `#公司公告`, `#ST高发`

---

<a id="item-finance-news-4"></a>
### [美国 11 月 PCE 同比涨 3.8%，高于预期](https://api3.cls.cn/share/article/2570853?os=web&amp;sv=8.7.9&amp;app=) ⭐️ 7.0/10

美国 11 月个人消费支出（PCE）价格指数同比上涨 3.8%，高于市场预期的 3.7%；剔除食品和能源的核心 PCE 同比上涨 3.4%，也高于预期的 3.3%。

rss · 财联社-电报-加红 · 12月23日 13:34

**「背景」** PCE 价格指数是美联储衡量通胀的首选指标，核心 PCE 则剔除波动较大的食品和能源。据雅虎财经报道，11 月整体 PCE 同比涨幅与上月持平；据 CNBC 报道，11 月核心 PCE 同比涨幅为三年来最高。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://finance.yahoo.com/economy/policy/article/pce-inflation-prices-rose-38-last-month-cementing-january-rate-hike-odds-135002930.html">PCE inflation : Prices rose 3 . 8 % last month , cementing January rate ...</a></li>
<li><a href="https://www.cnbc.com/2026/12/23/pce-inflation-november.html">PCE inflation November</a></li>

</ul>
</details>

**标签**: `#US inflation`, `#core PCE`, `#Federal Reserve policy`, `#macroeconomic data`, `#price index`

---

<a id="item-finance-news-5"></a>
### [国家发改委就虚拟货币“挖矿”释义公开征求意见，拟覆盖矿机产销与矿池运营](https://finance.sina.com.cn/jjxw/2026-12-23/doc-inkfcaxh4239217.shtml) ⭐️ 7.0/10

国家发展改革委会同有关部门起草通知，就虚拟货币“挖矿”活动释义公开征求意见，期限为 2026 年 12 月 22 日至 2027 年 1 月 21 日。草案拟将“矿机”的进口、生产、销售、使用、维修，“矿池”的搭建、运营，以及“挖矿”程序运行纳入“挖矿”活动范围。

telegram · zaihuapd · 12月23日 11:20

**「背景」** 自 2021 年 9 月起，发改委等 11 个部门联合发文将虚拟货币“挖矿”列为淘汰类产业并全面整治，2022 年 1 月该活动被正式增补进《产业结构调整指导目录（2019 年本）》的淘汰类，2024 年本延续了这一归类，此次释义即针对目录中的相关条款。

**「影响」** 若释义最终落地，矿机生产、销售企业与矿池运营方的业务边界将更清晰；有法律研究指出，被列入淘汰类后，矿机国内销售已基本断绝，其制造与出口业务也存在争议。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.jinse.com.cn/blockchain/3742722.html">国家发改委就明确虚拟货币挖矿活动释义公开征求意见</a></li>
<li><a href="https://www.junzejun.com/Publications/171418e8f774e7-b.html">中国境内加密货币“矿机” 生产、销售业务法律研究报告</a></li>

</ul>
</details>

**标签**: `#China regulation`, `#cryptocurrency mining`, `#NDRC`, `#industrial policy`, `#public consultation`

---
{% endraw %}
