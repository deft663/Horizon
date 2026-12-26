---
layout: default
title: "Horizon Summary: 2026-12-26 (ZH)"
date: 2026-12-26
lang: zh
---

{% raw %}
> 从 67 条内容中筛选出 5 条重要资讯。

---

**科技新闻**
1. [Freenet 1.0 发布：Rust 重写去中心化匿名平台](#item-tech-news-1) ⭐️ 7.0/10
2. [John Baez 提出“后千禧年问题”框架](#item-tech-news-2) ⭐️ 7.0/10
3. [朝鲜黑客借美国 AI 窃取逾 1,400 人文件](#item-tech-news-3) ⭐️ 7.0/10

**财经新闻**
1. [工信部部署 2027 年行业治理：整治无序竞争、调控光伏与锂电池产能](#item-finance-news-1) ⭐️ 7.0/10
2. [北京印发“十五五”金融业发展规划](#item-finance-news-2) ⭐️ 7.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [Freenet 1.0 发布：Rust 重写去中心化匿名平台](https://freenet.org/about/news/freenet-1-0/) ⭐️ 7.0/10

Freenet 项目发布 1.0 版本，这是该去中心化匿名平台的 Rust 重写。新版以 Rust 重新实现，而非对旧 Java 代码库的增量更新；现有材料未说明其实际采用规模、升级兼容性，或匿名性保证是否发生变化。

hackernews · theanonymousone · 12月25日 18:01 · [社区讨论](https://news.ycombinator.com/item?id=51052051)

**「背景」** Freenet 1.0 并非 2000 年代初的同名网络：外部报道称，两者都追溯到创始人 Ian Clarke，但旧系统自 2023 年起改称 Hyphanet。当前 1.0 版本多年以 Locutus 为工作名开发，核心 freenet-core 由 Rust 实现。

**「影响」** 对打算长期运行节点或基于其开发应用的团队，外部报道把路由、滥用抵抗和开发者体验在大量陌生节点加入后的表现列为待观察问题，部署前需要独立验证。

**「社区讨论」** 评论区对匿名性的价值有分歧：有人强调若 Freenet 不能提供强匿名性，它就相对现有互联网缺少独特卖点，也有人主张应区分内容消费者与创作者的匿名需求、隐私与匿名，以及持久假名身份。另有用户报告停止服务和卸载并不彻底，需手动移除 root 拥有的符号链接，认为当前版本过于侵入。

<details><summary>参考链接</summary>
<ul>
<li>Freenet reaches 1.0 after a year live, promising app compatibility | Global Eye 24</li>
<li>Freenet 1.0 Isn&#x27;t the Freenet You Remember — And That&#x27;s the Interesting Part - DEV Community</li>
<li>Freenet 1.0 Is Out, but It Is Not the Old Anonymous Network — Geeky Nigeria</li>
<li>Freenet 1.0 Isn&#x27;t the Freenet You Remember — And That&#x27;s the Interesting Part - DEV Community</li>

</ul>
</details>

**标签**: `#Freenet`, `#decentralized web`, `#peer-to-peer`, `#anonymity`, `#Rust`

---

<a id="item-tech-news-2"></a>
### [John Baez 提出“后千禧年问题”框架](https://johncarlosbaez.wordpress.com/2026/12/25/post-millennium-problem-1/) ⭐️ 7.0/10

John Baez 在博客文章《Post-Millennium Problem 1》中提出“后千禧年问题”框架，作为该系列的首篇，讨论近期 AI 辅助数学进展之后数学界应提出哪些新问题。该文在 Hacker News 上引发讨论，但材料未提供文章正文或具体技术结果，因此目前能确认的是问题框架提议，而非已完成的证明、工具或版本。这一框架面向数学研究者，核心是重新设定公开问题，而不是交付某个软件产品。

hackernews · lokicik · 12月25日 14:11 · [社区讨论](https://news.ycombinator.com/item?id=51049767)

**「背景」** 这一提议出现在 AI 已开始对长期数学问题产生进展的讨论背景中：Hacker News 上有评论以“AI 解决了黎曼假设”的说法表达惊讶，但该说法在文章材料中并未得到证实。Baez 用“后千禧年问题”的标题，把新框架接在原有千禧年数学难题传统之后，重点从已解决问题转向下一批值得提出的问题。

**「社区讨论」** 评论区的主要分歧在于 Baez 的选题是否切中 AI 时代：一位评论者认为千禧年问题的价值正在于“多年攻不动”，后继清单应保留 AI 仍难解的问题，而不是沿着近期已被推进的问题延伸；另一位则赞赏 Baez 用新问题回应前沿实验室的大量产出。也有读者认为文章把黎曼假设从终点变成起点，并把它与超对称 4D N=4 TQFT 等方向联系起来，同时有人怀疑所提问题难度不足以支撑到 2027 年之后。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://news.ycombinator.com/item?id=51049767">Post - Millennium Problem 1 | Hacker News</a></li>

</ul>
</details>

**标签**: `#mathematics`, `#AI-assisted research`, `#research problems`, `#Hacker News discussion`

---

<a id="item-tech-news-3"></a>
### [朝鲜黑客借美国 AI 窃取逾 1,400 人文件](https://www.wsj.com/tech/cybersecurity/north-koreas-hackers-used-american-ai-to-steal-faces-files-and-crypto-64824c5b?st=6SzTEH) ⭐️ 7.0/10

据《华尔街日报》调查，朝鲜黑客利用美国 AI 工具开发恶意软件，相关服务器存有从逾 1,400 名受害者处窃取的文件。在 10 月币安 60 亿美元失窃案发生前，该团伙已入侵至少 5 名币安员工的电脑，其中包括 2 名高管。报道称，黑客的 Claude 聊天标题显示他们试图窃取密码和键盘输入；其常见手法包括用虚假视频通话偷录受害者、诱导对方“更新”应用以植入恶意软件并盗取加密货币，再用录像诱骗下一名目标。

telegram · zaihuapd · 12月26日 05:56

**「背景」** 《华尔街日报》此前报道称，专家将今年 10 月币安约 63 亿美元的加密资产失窃归因于朝鲜，FBI 随后认定朝鲜对逾 60 亿美元虚拟资产失窃负责。同一调查还称，这并非朝鲜人员首次入侵这家全球最大加密货币交易所。

**「影响」** 报道中的攻击链把虚假视频通话、应用“更新”和受害者录像连成链条，意味着一台员工设备失陷后，其录像还可能被用来诱骗联系人中的下一人。对交易所员工和需要处理加密资产的人员而言，通话中要求安装或更新应用应被当作高风险请求，并通过独立渠道核验。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.wsj.com/tech/cybersecurity/north-koreas-hackers-used-american-ai-to-steal-faces-files-and-crypto-64824c5b">North Korea’s Hackers Used American AI to Steal Faces, Files ...</a></li>
<li><a href="https://www.wsj.com/finance/clues-point-to-familiar-culprit-in-massive-binance-crypto-heist-north-korea-d1fd887d">Clues Point to North Korea in $6.3 Billion Binance Crypto ...</a></li>
<li><a href="https://www.fbi.gov/investigate/cyber/alerts/2026/north-korea-responsible-for-6-billion-binance-attack">North Korea Responsible for $6 Billion+ Binance Attack — FBI</a></li>

</ul>
</details>

**标签**: `#网络安全`, `#AI 滥用`, `#朝鲜黑客`, `#恶意软件`, `#加密货币`

---

## 财经新闻

<a id="item-finance-news-1"></a>
### [工信部部署 2027 年行业治理：整治无序竞争、调控光伏与锂电池产能](https://api3.cls.cn/share/article/2573425?os=web&amp;sv=8.7.9&amp;app=) ⭐️ 7.0/10

12 月 25 日至 26 日在北京召开的全国工业和信息化工作会议部署，2027 年要综合整治无序非理性竞争，做好光伏、锂电池等的产能调控。会议未公布具体措施或量化目标。

rss · 财联社-电报-加红 · 12月26日 03:03

**「背景」** 此前，2025 年 12 月公布的一份方案已提出依法治理光伏等产品的低价竞争，并引导地方有序布局光伏、锂电池产业、指导地方梳理产能情况（tool-1-3）。此次会议表述将相关工作纳入 2027 年行业治理部署。

<details><summary>参考链接</summary>
<ul>
<li>工信部发声 光伏行业再迎产能调控强信号</li>

</ul>
</details>

**标签**: `#industrial policy`, `#China`, `#solar PV`, `#lithium batteries`, `#capacity regulation`

---

<a id="item-finance-news-2"></a>
### [北京印发“十五五”金融业发展规划](https://api3.cls.cn/share/article/2573398?os=web&amp;sv=8.7.9&amp;app=) ⭐️ 7.0/10

北京市近日印发《北京市“十五五”时期金融业发展规划》，聚焦八个方面部署了 30 项重点任务。规划提出积极发展多层次股权市场，加强北股交与新三板、新三板与北交所的衔接，并推动北京证券交易所深化改革，包括优化发行上市制度、丰富产品体系等。

rss · 财联社-电报-加红 · 12月26日 00:48

**「背景」** “十五五”规划覆盖 2026 年至 2030 年，是中国的五年期发展蓝图；北京这份规划是面向金融业的系统性部署，属于方向性框架，未公布量化目标或资金安排。

**标签**: `#中国政策`, `#十五五规划`, `#资本市场`, `#北京证券交易所`, `#金融业发展`

---
{% endraw %}
