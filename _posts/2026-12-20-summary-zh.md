---
layout: default
title: "Horizon Summary: 2026-12-20 (ZH)"
date: 2026-12-20
lang: zh
---

{% raw %}
> 从 28 条内容中筛选出 8 条重要资讯。

---

**科技新闻**
1. [OpenAI 据称证明 BSD 秩猜想并完成 Lean 形式化](#item-tech-news-1) ⭐️ 9.0/10
2. [国安部披露 Optimizely 漏洞致 178 家机构官网被注入恶意代码](#item-tech-news-2) ⭐️ 8.0/10
3. [1Password 因假面试事件停用公司 Linux 设备](#item-tech-news-3) ⭐️ 7.0/10
4. [盲人开发者如何用屏幕阅读器和命令行读写代码](#item-tech-news-4) ⭐️ 7.0/10
5. [Diné 织锦再现 LM100 芯片](#item-tech-news-5) ⭐️ 7.0/10
6. [博客园因 170 万篇 GEO 软文被罚 100 万元](#item-tech-news-6) ⭐️ 7.0/10
7. [复旦团队研制可吞服“B-noodle”电池](#item-tech-news-7) ⭐️ 7.0/10

**财经新闻**
1. [金融监管总局新规：简单消费投诉须 10 个工作日内办结](#item-finance-news-1) ⭐️ 7.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [OpenAI 据称证明 BSD 秩猜想并完成 Lean 形式化](https://www.alphaxiv.org/pdf/2612.birch-and-swinnerton-dyer-rank-conjecture) ⭐️ 9.0/10

据一条 Telegram 帖文，OpenAI 于 12 月 19 日发布论文，声称证明了有理数域 Q 上所有椭圆曲线的 BSD 秩等式，即 E\(Q\) 的秩等于 L\(E,s\) 在 s=1 处的零点阶数，并在 GitHub 公开了配套的 Lean 形式化说明。帖文还称同批成果包括数域上阿贝尔簇的 Tate–Shafarevich 群有限、Q 上椭圆曲线 L 函数的黎曼猜想以及全局函数域上的完整 BSD 公式；高阶对称幂的推广不在形式化范围内。该消息目前只有单一社媒来源，所附链接也不明确，因此上述证明与形式化内容均未经独立核验。

telegram · zaihuapd · 12月20日 01:54

**「背景」** BSD 猜想把椭圆曲线有理点群的秩与其 L 函数在 s=1 处的零点阶数联系起来；其秩情形此前只在部分曲线族上得到证明，Bhargava、Skinner 和 Zhang 的结果覆盖按高度排序的多数椭圆曲线，下界为 66.48%。Lean 是交互式证明助手，形式化意味着把证明写成可由其内核机械检查的代码。此次帖文声称的覆盖范围则是 Q 上所有椭圆曲线，并附有 Lean 形式化。

**「影响」** 对希望复用该成果的数论与形式化验证研究者而言，帖文明确限定了 Lean 的覆盖范围：高阶对称幂的推广不在形式化范围内，且当前尚无独立复核，因此不能把这些推广或未经核验的结论当作已由 Lean 检查的定理使用。

<details><summary>参考链接</summary>
<ul>
<li>On the Birch and Swinnerton-Dyer Conjecture for elliptic curves over Q - alphaXiv</li>

</ul>
</details>

**标签**: `#AI for mathematics`, `#BSD conjecture`, `#Lean formalization`, `#formal verification`, `#OpenAI`

---

<a id="item-tech-news-2"></a>
### [国安部披露 Optimizely 漏洞致 178 家机构官网被注入恶意代码](https://mp.weixin.qq.com/s/Bmow0vF0ZcqGOUW_AewdVA) ⭐️ 8.0/10

中国国家安全部披露，攻击者利用网站优化平台 Optimizely 的漏洞向 BBC、CNN、汇丰银行、Zoom、宜家等 178 家机构的官网注入恶意代码。国安部称受害网站自身的服务器并未被攻破，恶意脚本是经 Optimizely 官方 CDN 随正常资源一起下发的，事发当日恶意载荷被改写 26 次。国安部表示，攻击者的链上钱包已收到多笔加密货币，但究竟有多少银行卡号和登录凭据被传回攻击者服务器仍不清楚。上述内容来自国安部的通报，目前缺少技术细节与一手证据。

telegram · zaihuapd · 12月20日 03:02

**「背景」** Optimizely 是广泛嵌入第三方网站页面、用于测试和实验的脚本平台，因此一旦该平台被滥用，恶意代码就会以受信任脚本的身份出现在大量站点上。据媒体报道，安全研究人员此前已发现经 Optimizely 下发的恶意 JavaScript，涉及 Zoom、BBC、CNN、汇丰银行、Salesforce、GitLab、宜家等 178 家机构；另有报道称 Optimizely 在攻击者注入恶意脚本后修补了一个注册流程漏洞，这些报道称恶意代码于 11 月 16 日开始下发。

**「影响」** 据媒体报道，访问上述 178 家机构网站的访客可能收到会替换加密货币钱包地址、窃取支付卡信息并对未更新 iOS 的 iPhone 发起攻击的代码，覆盖金融、新闻、零售和云服务等多个领域。由于受害网站服务器并未被入侵，依赖 Optimizely 这类第三方脚本的机构需要排查其 CDN 下发内容并对自身脚本依赖做审计，而不能只检查自有服务器日志。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://cryptorank.io/news/feed/a72ad-178-organizations-hit-by-optimizely-javascript-supply-chain-attack">178 Organizations Hit by Optimizely JavaScript... | CryptoRank.io</a></li>
<li><a href="https://thinkpattern.ai/story/sy_76794410ec55">Optimizely Vulnerability Exposes 178 Organizations to Malware...</a></li>
<li><a href="https://www.naturalnews.com/2026-11-19-malicious-code-served-optimizely-affected-organizations-security.html">Malicious Code Served Through Optimizely Affected 178 ...</a></li>
<li><a href="https://cybernews.com/security/178-company-websites-infected-malware/">Optimizely script attack hit 178 major websites | Cybernews</a></li>
<li><a href="https://comunica.md/en/technology/malicious-code-delivered-via-optimizely-reached-178-organizations">Malicious code delivered via Optimizely reached 178 organizations ...</a></li>
<li><a href="https://www.sify.com/security/hackers-hijack-optimizely-bbc-ikea-and-hsbc-among-178-organizations-exposed/">Hackers Hijack Optimizely : BBC , IKEA and HSBC Among 178 ... - Sify</a></li>

</ul>
</details>

**标签**: `#supply chain attack`, `#web security`, `#CDN`, `#Optimizely`, `#cyber incident`

---

<a id="item-tech-news-3"></a>
### [1Password 因假面试事件停用公司 Linux 设备](https://www.theregister.com/security/2026/12/18/1password-to-ditch-corporate-linux-devices-after-bogus-job-interview-led-to-breach/5317662) ⭐️ 7.0/10

1Password 将弃用公司配发的 Linux 设备，并把此前仅由公司政策禁止的入站远程连接改为技术性阻断。该决定是在一场假招聘面试导致公司遭入侵后作出的，旨在处理现有 Linux 终端的安全风险。这一变化针对 1Password 的内部企业设备，而非其面向客户的密码管理产品。

hackernews · taubek · 12月19日 15:15 · [社区讨论](https://news.ycombinator.com/item?id=50965782)

**「背景」** 据安全媒体报道，事件始于 11 月的一次假面试：开发者按“招聘方”要求在自己的个人电脑上运行恶意编程测试，攻击者随后利用窃取的 GitHub 认证令牌，并借标签保护规则配置不当绕过审批，将代码部署到生产环境。1Password 之后检测到入侵、回滚受影响服务并阻断后续尝试。

**「影响」** 对仍使用公司 Linux 终端的开发者和安全团队来说，原先“政策禁止但仍可连接”的远程入口现在会被直接阻断，依赖远程访问的工作流需要改用受控通道或迁移到受 MDM 支持的平台。该事件也显示，仅靠书面政策无法保证远程访问被禁止；在 Linux 车队缺乏成熟 MDM 能力时，企业需要评估网络层阻断或迁移平台。

**「社区讨论」** 多位评论者把焦点放在访问控制而非 Linux 本身：SoftTalker 认为既然政策早已禁止入站远程连接，防火墙就应从一开始阻断；mbac32768 则指出 Linux 的企业 MDM 支持薄弱，因此安全负责人可能更倾向统一用 Mac。也有评论质疑开发者为何把公司凭据放在个人电脑上，jt2190 则为停用现有 Linux 车队辩护，称已发放的同类设备风险必须先处理。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://thehackernews.com/2026/12/1password-hack-began-with-fake-job.html">1 Password Hack Began With a Fake Job Interview and Led to...</a></li>
<li><a href="https://www.bleepingcomputer.com/news/security/1password-links-november-security-breach-to-fake-job-interview/">1 Password links November security breach to fake job interview</a></li>
<li><a href="https://www.techradar.com/pro/security/1password-says-its-recent-security-breach-was-caused-by-an-employee-accepting-a-fake-job-interview">1 Password says its recent security breach was caused... | TechRadar</a></li>

</ul>
</details>

**标签**: `#security`, `#linux`, `#incident-response`, `#device-management`, `#social-engineering`

---

<a id="item-tech-news-4"></a>
### [盲人开发者如何用屏幕阅读器和命令行读写代码](https://quin.fyi/posts/what-code-looks-like.html) ⭐️ 7.0/10

一位经验丰富的盲人开发者撰文分享了自己用屏幕阅读器和命令行阅读、编写代码的实际工作流程、工具选择与取舍。现有摘要显示，文章侧重日常编码实践，而非发布新工具或版本；具体软件名称和操作步骤未在提供的正文中展开。对希望了解无障碍编程方式的人来说，这是一份第一手经验说明，但其细节仍需回看原文核实。

hackernews · mwcampbell · 12月19日 14:10 · [社区讨论](https://news.ycombinator.com/item?id=50965110)

**「背景」** 用语音界面和屏幕阅读器操作计算机已有较早的技术脉络：由 T. V. Raman 开发的 Emacspeak 于 1995 年首次发布，是一个基于 Emacs、Emacs Lisp 和 Tcl 的语音界面/音频桌面，可在 POSIX 兼容系统上运行。

**「影响」** 对开发工具维护者而言，这篇文章和讨论提供了一个具体的兼容性检查点：屏幕阅读器用户会依赖键盘快捷键、语音反馈和命令行工作流，改变工具或交互方式可能直接影响其编码效率。

**「社区讨论」** 一位自称全盲 AI 研究者的评论者表示，自己的编码实践与作者几乎相同，也偏爱 Notepad 和命令行，但因自幼熟悉 JAWS 的快捷键与功能而坚持使用它；他称换用其他屏幕阅读器会破坏效率，并提到自己启动了 JAWS 的开源重实现。其他评论则围绕 Emacspeak 的压缩语音展开讨论，并有读者请求提供更高保真的音频，称自己在低采样率下难以听清信息。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Emacspeak">Emacspeak - Wikipedia</a></li>

</ul>
</details>

**标签**: `#accessibility`, `#screen readers`, `#developer tooling`, `#programming workflow`, `#assistive technology`

---

<a id="item-tech-news-5"></a>
### [Diné 织锦再现 LM100 芯片](http://www.righto.com/2026/12/navajo-chip-weaving-lm100.html) ⭐️ 7.0/10

一篇发表在 righto.com 的博文详细介绍了以 LM100 芯片为主题的 Diné 织锦作品，将芯片细节与织造工艺结合起来。文章作者在 Hacker News 评论区回答了关于织造和芯片的问题。帖子也引发读者分享此前类似的芯片主题织锦作品。

hackernews · todsacerdoti · 12月19日 17:58 · [社区讨论](https://news.ycombinator.com/item?id=50967977)

**「背景」** 线性稳压器是许多电子设备中常见的元件，单芯片稳压器 IC 非常普遍。评论者指出，芯片主题织锦此前已有先例：Hacker News 上曾讨论过以 Pentium 和 555 timer 为主题的织锦作品。

**「社区讨论」** 作者在评论区邀请读者提问；有读者称曾在国家美术馆和 documenta 14 看过相关织锦作品，并指出此前已有 Pentium 和 555 timer 主题织锦的讨论。另有评论者以 Raspberry Pi 上的稳压器为例，说明这类小封装芯片容易损坏且更换困难。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Linear_regulator">Linear regulator - Wikipedia</a></li>

</ul>
</details>

**标签**: `#hardware`, `#chip-design`, `#textile-art`, `#technical-deep-dive`, `#cross-disciplinary`

---

<a id="item-tech-news-6"></a>
### [博客园因 170 万篇 GEO 软文被罚 100 万元](https://www.landian.news/archives/156159.html) ⭐️ 7.0/10

据蓝点网报道，博客园运营主体因放任客户批量发布虚假和违规软文，被监管机构罚款 100 万元，并被责令立即停止违法行为、停止付费发帖业务及清理软文。报道称，这些用于 GEO（生成式引擎优化）黑产的文章达 170 万篇，日均超过 4000 篇，平均每篇仅 3 元，目的是污染 AI 语料库、干扰模型输出并误导消费者。报道未点名具体监管机构或处罚日期，相关细节来自这篇二次报道。

telegram · zaihuapd · 12月19日 10:32

**「背景」** GEO（生成式引擎优化）瞄准的是生成式 AI 的推荐和回答，而非传统网页排名。此案中的操作是借博客园这类会被搜索与 AI 系统抓取的平台批量投放软文，把付费内容送入语料库和检索结果，从而影响模型输出。

**「影响」** 对博客园及类似内容平台而言，处罚直接意味着付费发帖业务被叫停，并须清理已发布的 170 万篇软文；依赖这类站点批量铺稿的 GEO 服务商也因此失去一个投放渠道。观察者网报道称，这类服务通常批量生成测评、排行榜和行业分析，甚至虚构产品功效和用户评价，再投放到具有一定搜索权重的网站以影响 AI 结果。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.guancha.cn/ChanJing/2026_12_18_913075.shtml">知名网站因 AI 投毒被 罚 100万！ 滥发170万篇 GEO 软文</a></li>

</ul>
</details>

**标签**: `#AI Search`, `#Data Poisoning`, `#Content Moderation`, `#Regulation`, `#China Tech`

---

<a id="item-tech-news-7"></a>
### [复旦团队研制可吞服“B-noodle”电池](https://www.tomshardware.com/peripherals/wearable-tech/scientists-build-edible-noodle-battery-to-power-implanted-devices-digestible-energy-source-stores-enough-power-to-run-pacemakers-nerve-stimulators-daily) ⭐️ 7.0/10

复旦大学研究人员研制出可吞服的“B-noodle”面条电池，以胃液作为电解质，为植入式设备供电。单条电池长 5 厘米、储能 11 毫瓦时，约为起搏器每日所需电量的 18 倍，但受胃肠蠕动和消化液影响，只能工作 24 小时。该电池已在啮齿动物和猪身上测试，未见不良反应，但尚不能用于人体：锌用量接近人体安全摄入上限，且测试仅持续 30 天，而植入设备通常需要运行数年至数十年。

telegram · zaihuapd · 12月19日 11:44

**「背景」** 传统植入式设备通常需要预先集成电池；据《南华早报》报道，若能取消这一部件，系统整体体积最多可缩小 90%。电池的基本原理是让两种电极材料交换电子，电子通过其所供电的器件流动。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://arstechnica.com/science/2026/12/edible-battery-noodles-used-to-power-implants/">Edible &quot; battery noodles &quot; used to power implants - Ars Technica</a></li>
<li><a href="https://www.scmp.com/news/china/science/article/3378582/chinese-scientists-create-edible-noodle-battery-power-implants">Chinese scientists create edible noodle -like battery to power implants</a></li>

</ul>
</details>

**标签**: `#ingestible batteries`, `#biomedical devices`, `#energy storage`, `#academic research`, `#implantable electronics`

---

## 财经新闻

<a id="item-finance-news-1"></a>
### [金融监管总局新规：简单消费投诉须 10 个工作日内办结](https://weibo.com/1642634100/RwGmKiR1G) ⭐️ 7.0/10

国家金融监督管理总局 12 月 18 日出台《银行保险机构金融消费投诉处理管理办法》，要求事实清楚、争议简单的金融消费投诉在 10 个工作日内处理解决，情况复杂的可延长至 30 天。

telegram · zaihuapd · 12月19日 10:20

**「背景」** 该办法出台前，银行保险消费投诉主要依据《银行业保险业消费投诉处理管理办法》处理；金融监管总局表示，此次出台办法是为了保护金融消费者合法权益、规范银行保险机构消费投诉处理工作。

**「影响」** 消费者对处理结果不满的，可在 30 天内向上一级机构申请核查，最高可至总行、总公司；对银行和保险机构来说，消费投诉的处理时限也由此有了明确的监管要求。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://qhiex.com/html/web/NewsCenter/bxhyxw/2035880823332274177.html">qhiex.com/html/web/NewsCenter/bxhyxw/2035880823332274177.html</a></li>
<li><a href="https://www.dangdailvshi.com/newsinfo/8210135.html?templateId=337156">当代商事| 金 融 消 费 者 有哪些自力救济途径？ -北京市当代律师事务所</a></li>

</ul>
</details>

**标签**: `#financial regulation`, `#consumer protection`, `#banking`, `#insurance`, `#China`

---
{% endraw %}
