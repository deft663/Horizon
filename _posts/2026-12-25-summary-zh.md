---
layout: default
title: "Horizon Summary: 2026-12-25 (ZH)"
date: 2026-12-25
lang: zh
---

{% raw %}
> 从 88 条内容中筛选出 10 条重要资讯。

---

**科技新闻**
1. [anacron 上游被植入后门，影响 2.3-46 至 2.3-53](#item-tech-news-1) ⭐️ 8.0/10
2. [完整零点击 AirDrop 攻击链源自 TLS 漏洞](#item-tech-news-2) ⭐️ 8.0/10
3. [Arm Hackintosh 为 AMD RDNA3 显卡实现定制 Metal 驱动](#item-tech-news-3) ⭐️ 7.0/10
4. [美国收紧对华芯片出口限制，二手英伟达 AI 芯片出现积压](#item-tech-news-4) ⭐️ 7.0/10

**财经新闻**
1. [特朗普表示不会否决芯片出口管制法案](#item-finance-news-1) ⭐️ 7.0/10
2. [央行与证监会讨论完善资本市场稳市机制](#item-finance-news-2) ⭐️ 7.0/10
3. [LME 第四次干预铝交易以缓解持续挤仓](#item-finance-news-3) ⭐️ 7.0/10
4. [凯雷投资的 Quest Global 申请上市，拟在印度募资 12 亿美元](#item-finance-news-4) ⭐️ 7.0/10
5. [京东拟按 50 亿元投前估值向追觅投资 20 亿元](#item-finance-news-5) ⭐️ 7.0/10
6. [软银暂缓 SB Energy 上市，俄亥俄州 5000 亿美元数据中心项目融资存不确定性](#item-finance-news-6) ⭐️ 7.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [anacron 上游被植入后门，影响 2.3-46 至 2.3-53](https://www.openwall.com/lists/oss-security/2026/12/24/12) ⭐️ 8.0/10

一项针对 anacron 上游代码的安全报告称，2.3-46 至 2.3-53 版本中存在后门，其设计目标是实现本地权限提升。该问题影响范围限于这些版本；安全社区围绕各发行版的受影响情况、打包审核过程以及后门的本地提权机制展开了讨论。

hackernews · amlweems · 12月24日 19:48 · [社区讨论](https://news.ycombinator.com/item?id=51041924)

**「背景」** anacron 是 cron 的补充工具，用于处理主机休眠或未持续运行期间错过的周期性任务，常见于桌面和笔记本安装。oss-security 的披露称，该后门是在审计 Debian 软件包时发现的，攻击者可以以 root 身份运行一个与特定 SHA-256 哈希匹配的 4KB 载荷。

**「影响」** Debian 稳定版用户不受影响，因为 trixie 仍为 2.3-43，而 Debian testing/sid、Ubuntu 26.10 与 Kali Linux 的管理员需要核对 anacron 版本。仅按 4096 字节搜索 /tmp 可能漏检，因为后门运行后的文件会因加入邮件头而改变大小。

**「社区讨论」** 评论中，dathery 指出受影响版本高于 Debian 稳定版，但 Ubuntu 26.10 和 Kali Linux 曾发布受影响包；eikenberry 质疑如此大的改动为何会被合并，担心审核只是走形式。mzajc 与 aphysically 讨论攻击者的目标为何限于本地提权，shmulc 则报告其虚拟机测试显示后门运行后 /tmp 文件会因邮件头增至约 4300 字节，并给出了基于 Message-ID 的检测命令。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.openwall.com/lists/oss-security/2026/12/24/12">oss-security - backdoor in upstream anacron since Dec 2025</a></li>

</ul>
</details>

**标签**: `#supply-chain security`, `#backdoor`, `#anacron`, `#Linux packaging`, `#privilege escalation`

---

<a id="item-tech-news-2"></a>
### [完整零点击 AirDrop 攻击链源自 TLS 漏洞](https://calif.io/research/airdrop) ⭐️ 8.0/10

一项安全研究公布了一条从 TLS 漏洞出发的完整零点击 AirDrop 攻击链，针对 iOS 的 AirDrop 功能。现有材料将其描述为研究者展示的利用链，未显示已在真实攻击中使用；该链的关键是从 TLS 缺陷起步，串联成无需用户点击即可推进的攻击路径。

hackernews · tech234a · 12月24日 21:42 · [社区讨论](https://news.ycombinator.com/item?id=51043148)

**「背景」** 此前 Apple 已在 iOS 27.3 中修复编号为 CVE-2026-114015 的 TLS 漏洞。现有报道指出，Calif 研究者正是利用这个已修复的缺陷构建了完整的五步零点击 AirDrop 攻击链。

**「社区讨论」** 评论者质疑 iOS 的 PDF 查看器为何反复成为此类攻击面，并认为 AirDrop 攻击链与 PDF 利用组合起来尤其危险。另有评论称，Lockdown Mode 会要求用户先确认才接收文件，但仍不能阻止攻击者伪造请求来源，使其看起来来自本机或联系人；也有人追问所称的三个关键 iOS 漏洞（包括沙箱逃逸）是否已向 Apple 披露。

<details><summary>参考链接</summary>
<ul>
<li>Apple fixes CVE-2026-114015 linked to 0-click AirDrop chain on iOS 27.3 — The Factum</li>
<li>Calif researchers chain Apple TLS flaw CVE-2026-114015 into 0-click AirDrop iOS exploit - GoKawiil</li>

</ul>
</details>

**标签**: `#iOS security`, `#AirDrop`, `#zero-click exploit`, `#TLS`, `#vulnerability research`

---

<a id="item-tech-news-3"></a>
### [Arm Hackintosh 为 AMD RDNA3 显卡实现定制 Metal 驱动](https://www.jeffgeerling.com/blog/2026/thelio-astra-hackintosh-with-amd-gpu/) ⭐️ 7.0/10

Jeff Geerling 发布文章，记录在一套 Arm 架构的非 Apple 硬件上运行 macOS，并用定制 Metal 驱动支持 AMD RDNA3 显卡的项目。该项目的重点是让这套 Hackintosh 能够通过独立 AMD GPU 使用 Metal，面向能够自行处理驱动适配和调试的爱好者。这不是 Apple 官方支持的配置，实际使用仍依赖具体硬件适配和定制驱动，不能按标准 Mac 的兼容性预期看待。

hackernews · trollied · 12月24日 15:42 · [社区讨论](https://news.ycombinator.com/item?id=51039008)

**「背景」** Jeff Geerling 的演示平台是 System76 Thelio Astra，搭载 Ampere Altra Max Arm 处理器，并使用 AMD RX 6700 XT 显卡。据 AppleInsider 报道，该定制 Metal 驱动并非只支持 RDNA3，还可用于 Polaris、RDNA2 和 RDNA3 的独立 AMD 显卡。

**「影响」** 对需要在非 Apple Arm 工作站上使用 macOS 和 AMD 独立显卡的用户，这一项目提供了可验证的 Metal 驱动实现思路，但采用者必须自行承担硬件适配、驱动维护和系统兼容性风险。

**「社区讨论」** 评论者 steelbrain 指出 Metal 缺少面向 GPU 驱动作者的公开规范，并建议用其 metal2vulkan 一致性测试套件检验该驱动；georgeburdell 则认为 Apple 硬件更优、受限的是操作系统。也有曾关注 Hackintosh 的评论者表示，在 M1 Mac 和 Intel 支持终止之后，这类方案即便继续存在，成本也可能高于以往。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.jeffgeerling.com/blog/2026/thelio-astra-hackintosh-with-amd-gpu/">An Arm Hackintosh with a Metal driver for AMD ... - Jeff Geerling</a></li>
<li><a href="https://appleinsider.com/articles/26/12/24/arm-hackintosh-with-128-cores-hints-at-what-mac-pro-could-have-been">ARM Hackintosh with 128 cores shows Mac Pro&#x27;s lost potential</a></li>

</ul>
</details>

**标签**: `#Hackintosh`, `#ARM`, `#AMD RDNA3`, `#Metal`, `#GPU drivers`

---

<a id="item-tech-news-4"></a>
### [美国收紧对华芯片出口限制，二手英伟达 AI 芯片出现积压](https://www.tomshardware.com/pc-components/gpus/nvidia-ai-chips-hit-glut-in-the-wake-of-fresh-us-government-restrictions-used-market-shocked-with-fewer-customers-to-buy-servers) ⭐️ 7.0/10

美国收紧对华 AI 芯片出口限制，国会本周通过新的管制法案后，二手英伟达芯片出现积压，部分转售商手中的芯片已无法合法出口。转售平台 GPU Mart 创始人 Jack Duhamel 称，市场遭遇“供应冲击”。风险还涉及金融层面：机构投资者和养老基金持有以这些 GPU 为抵押的数十亿美元债务。据报道，分析人士认为影响不会外溢，二手市场年交易额估计仅约 10 亿美元。

telegram · zaihuapd · 12月25日 02:17

**「背景」** 今年 11 月下旬，据 CNBC 报道，在美国收紧针对先进计算远程访问的规定后，英伟达芯片卖家便开始为手中硬件寻找新买家，GPU Mart 的 Duhamel 也提到，有一家寻求出售英伟达芯片的公司称，这笔交易与新规有关（tool-2-2）。据《卫报》报道，英伟达订单被取消已导致二手 GPU 供应过剩（tool-2-1）。

**「影响」** 对持有大量二手 GPU 的转售商和租赁商来说，问题在于这些芯片能否可靠地找到买家；据 SSBCrack News 报道，这一变化引发了对以芯片价值为担保的债务的疑问（tool-3-3），BigGo Finance 则称，规模达数十亿美元的芯片抵押债券已处于警戒状态（tool-3-2）。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.theguardian.com/technology/2026/dec/23/cancelled-nvidia-orders-spark-glut-in-secondhand-ai-chip-market">Cancelled Nvidia orders spark glut in secondhand AI chip market</a></li>
<li><a href="https://www.cnbc.com/2026/11/25/nvidia-china-ai-chip-remote-access.html">Nvidia sellers seek buyers after U.S. China AI rule: Sources</a></li>
<li>U.S. Export Controls Trigger Wave of Cancellations: Nvidia High-End GPUs Flood Secondary Market, Billions in Chip-Collateralized Bonds on Alert — BigGo Finance</li>
<li>US export controls fuel a glut of secondhand Nvidia GPUs, raising concerns over AI debt risks - SSBCrack News</li>

</ul>
</details>

**标签**: `#export controls`, `#Nvidia`, `#AI hardware`, `#GPU market`, `#US-China technology`

---

## 财经新闻

<a id="item-finance-news-1"></a>
### [特朗普表示不会否决芯片出口管制法案](https://api3.cls.cn/share/article/2572451?os=web&amp;sv=8.7.9&amp;app=) ⭐️ 7.0/10

美国总统特朗普 12 月 24 日表示，尽管担心该法案“可能引发诸多问题”，他仍将签署国会本周一致通过的全面出口管制法案，使其成为法律，并称“我不会否决”。

rss · 财联社-电报-加红 · 12月25日 01:30

**「背景」** 该法案在国会获得一致通过，而特朗普此前批评更严格的规定会损害美国经济，并指出近期美国经济增长很大程度上依赖科技产业。

**「影响」** 据 CNN 和 Report.az 报道，该法案将限制先进人工智能芯片出口，并扩大美国芯片及芯片制造设备的出口限制，涉及芯片制造商和半导体设备供应商。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://edition.cnn.com/2026/12/24/politics/trump-chip-bill">Trump says he’ll sign bill restricting export of advanced chips</a></li>
<li><a href="https://report.az/en/other-countries/trump-says-he-will-sign-bill-tightening-us-chip-export-controls">Trump says he will sign bill tightening US chip export controls</a></li>

</ul>
</details>

**标签**: `#芯片出口管制`, `#美国政策`, `#特朗普`, `#科技产业`, `#国会立法`

---

<a id="item-finance-news-2"></a>
### [央行与证监会讨论完善资本市场稳市机制](https://api3.cls.cn/share/article/2572319?os=web&amp;sv=8.7.9&amp;app=) ⭐️ 7.0/10

中国人民银行行长潘功胜与证监会主席吴清举行会谈，讨论进一步优化中央汇金公司类“平准基金”功能、提供充足流动性保障、完善资本市场稳市机制等议题；央行公告称 12 月 25 日开展 2000 亿元 1 年期中期借贷便利（MLF，向银行提供中期资金的工具）操作。

rss · 财联社-电报-加红 · 12月25日 00:05

**「背景」** 国务院常务会议此前已提出“持续完善资本市场稳市机制”，而中央汇金公司作为国有独资机构承担类“平准基金”角色，曾通过增持 ETF（交易型开放式指数基金）等方式稳定市场。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://finance.sina.com.cn/roll/2026-11-27/doc-inkaczqf1141839.shtml">finance.sina.com.cn/roll/2026-11-27/doc-inkaczqf1141839.shtml</a></li>
<li><a href="https://www.sac.net.cn/tzzzj/zxsd/xscyw/202611/t20261110_82702.html">常态化 稳 市 机 制 持续完善-投 资 者之家</a></li>
<li><a href="https://news.10jqka.com.cn/20261202/c682428610.shtml">稳 市 机 制 再升级，把 稳 预期做成一件长期且系统的事 | 同花顺财经</a></li>

</ul>
</details>

**标签**: `#中国货币政策`, `#资本市场`, `#中美经贸`, `#能源价格`, `#公司公告`

---

<a id="item-finance-news-3"></a>
### [LME 第四次干预铝交易以缓解持续挤仓](https://www.bloomberg.com/news/articles/2026-12-24/lme-caps-key-aluminum-spread-further-to-ease-historic-squeeze) ⭐️ 7.0/10

伦敦金属交易所（LME）对铝交易实施第四次干预，以缓解持续的市场挤压；该局面使铝生产商和交易商面临潜在损失。

rss · Bloomberg Markets · 12月24日 15:18

**「背景」** 此前 LME 已于 12 月 14 日进行第三次干预；11 月 23 日，现货铝相对三个月期货的溢价一度达到约 405 美元/吨，为 1988 年以来最大，交易所铝库存则处于约 1990 年以来最低水平。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://discoveryalert.com/analysis/aluminium-squeeze-lme-lending-rules-spread-november-2026/">Aluminium Squeeze: How LME Rules Cut the Spread to $67/t</a></li>
<li><a href="https://www.bloomberg.com/news/articles/2026-12-14/lme-makes-third-market-intervention-to-rein-in-aluminum-squeeze">LME Makes Third Market Intervention to Rein In Aluminum Squeeze</a></li>

</ul>
</details>

**标签**: `#aluminum`, `#LME`, `#commodities markets`, `#exchange intervention`, `#market squeeze`

---

<a id="item-finance-news-4"></a>
### [凯雷投资的 Quest Global 申请上市，拟在印度募资 12 亿美元](https://www.bloomberg.com/news/articles/2026-12-24/carlyle-backed-quest-global-files-for-1-2-billion-india-ipo) ⭐️ 7.0/10

由凯雷集团（Carlyle Group）持股的 Quest Global Ltd.已提交文件，计划在印度首次公开募股（IPO）中最多募集 1,076.6 亿卢比（约合 12 亿美元）。

rss · Bloomberg Markets · 12月24日 15:28

**「背景」** 据《商业时报》报道，凯雷在 2023 年收购该公司股份时，其估值为 18 亿美元；该公司正筹备在印度上市，加入一批利用印度资本市场融资的企业行列。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.businesstimes.com.sg/companies-markets/temasek-eyes-stake-quest-global-us4-6-billion-pre-ipo-price">Temasek eyes stake in Quest Global at US$4.6 billion pre- IPO price</a></li>

</ul>
</details>

**标签**: `#IPO`, `#India`, `#private equity`, `#capital markets`, `#Carlyle Group`

---

<a id="item-finance-news-5"></a>
### [京东拟按 50 亿元投前估值向追觅投资 20 亿元](https://36kr.com/p/4124877276877568?f=rss) ⭐️ 7.0/10

据 36 氪援引接近交易人士的消息，京东拟按 50 亿元投前估值向追觅科技投资 20 亿元，以缓解其短期现金流压力，其中 5 亿元为可转债、会较快到账，其余 15 亿元须在追觅另获 10 亿元投资后才会注入。

rss · 36氪 · 12月24日 10:11

**「背景」** 追觅今年上半年对外提出的估值曾达 700 亿元，四年前为 200 亿元；其此前通过高杠杆扩张，此后因供应商追债和融资收紧陷入现金流困境。

**「影响」** 若交易落地，追觅可先用 5 亿元可转债获得周转资金，其供应商欠款和欧洲渠道断供压力有望短期缓解，但剩余资金到位仍取决于追觅能否获得额外融资。

**标签**: `#京东`, `#追觅科技`, `#私募融资`, `#估值下调`, `#现金流危机`

---

<a id="item-finance-news-6"></a>
### [软银暂缓 SB Energy 上市，俄亥俄州 5000 亿美元数据中心项目融资存不确定性](https://36kr.com/newsflashes/4127016549604105?f=rss) ⭐️ 7.0/10

据报道，软银集团已暂缓旗下数据中心开发商 SB Energy 的上市计划，这可能影响其在美国俄亥俄州总投资 5000 亿美元的数据中心项目融资进度。英伟达承诺提供的最高 1050 亿美元信贷担保以 SB Energy 完成项目融资及基础设施建设为前提。

rss · 36氪 · 12月25日 02:18

**「背景」** SB Energy 负责在俄亥俄州建设、拥有并运营一座数据中心，该中心将租给 OpenAI 使用，并获得英伟达的支持\[citation:tool-1-1\]。

**「影响」** 有报道称，上市计划推迟叠加借贷成本上升，正加大软银为该项目筹措资金的难度\[citation:tool-2-3\]。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.nytimes.com/2026/09/21/business/ai-data-center-ipos.html">Wall Street Is Growing Skeptical of the Data Center Boom</a></li>
<li><a href="https://tradersunion.com/news/companies/show/4860905-softbank-sb-energy-ipo-ohio-data-center/">SoftBank pauses SB Energy IPO, complicating financing for ...</a></li>

</ul>
</details>

**标签**: `#软银`, `#SB Energy`, `#数据中心`, `#IPO融资`, `#人工智能基础设施`

---
{% endraw %}
