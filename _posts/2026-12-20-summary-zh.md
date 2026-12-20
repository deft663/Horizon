---
layout: default
title: "Horizon Summary: 2026-12-20 (ZH)"
date: 2026-12-20
lang: zh
---

{% raw %}
> 从 75 条内容中筛选出 9 条重要资讯。

---

**科技新闻**
1. [内蒙古数据中心承诺容量 34GW](#item-tech-news-1) ⭐️ 8.0/10
2. [国安部披露 Optimizely 漏洞致 178 家机构官网被注入恶意代码](#item-tech-news-2) ⭐️ 8.0/10
3. [Emby 字幕转换接口曝未授权参数注入，可致远程代码执行](#item-tech-news-3) ⭐️ 8.0/10
4. [Opus 5.5 生物安全过滤被指误拦生物医学代码](#item-tech-news-4) ⭐️ 7.0/10
5. [OpenAI 论文声称证明椭圆曲线 BSD 秩猜想](#item-tech-news-5) ⭐️ 7.0/10

**财经新闻**
1. [韩文秀：地方政府隐性债务 2028 年底前清零](#item-finance-news-1) ⭐️ 8.0/10
2. [韩文秀：2027 年推动现房销售等制度落地，打通住房“卖旧买新”通道](#item-finance-news-2) ⭐️ 7.0/10
3. [韩文秀：2027 年慎出收缩性增量政策 涉企重大调整须听取地方和企业意见](#item-finance-news-3) ⭐️ 7.0/10
4. [高通确认缩减全球员工规模，知情人士称涉及约 7%员工](#item-finance-news-4) ⭐️ 7.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [内蒙古数据中心承诺容量 34GW](https://newsletter.semianalysis.com/p/chinas-west-texas-inside-inner-mongolias) ⭐️ 8.0/10

SemiAnalysis 基于实地走访和自建中国数据中心模型估计，截至 2026 年 11 月，乌兰察布的承诺容量约为 25GW，内蒙古全区约为 34GW；此前广泛引用的数字是乌兰察布截至 6 月的 12.5GW，新估计明显更高。该报告将约 4GW 列为已交付、约 4GW 在建、约 7GW 已公布建设时间表，其余仍处于早期拿地或电力指标阶段，并预计投运容量到 2028 年约为 2026 年的三倍。报告还称，乌兰察布已投运机柜利用率保持在 65% 以上，隐含负载率从 2025 年约 60% 升至 2026 年 8 月约 80%，该市自 2025 年起成为净电力输入地。

rss · Semianalysis · 12月20日 05:34

**「背景」** SemiAnalysis 在此前同一行程的报道中曾进入远景（Envision）800MW 园区；这次把观察范围扩大到内蒙古的两个最大数据中心集群乌兰察布与和林格尔。这里的“承诺容量”是项目储备口径，包含已承诺、已公布建设时间表或仍在走土地与电力指标流程的项目，并不等于已经建成可用的算力。

**「影响」** 对计划在 2027 年前后投产的运营商而言，瓶颈更可能是把电力送到园区而非发电本身：报告称，内蒙古为集群核心配套、并搭配可再生能源的专用电力设施满配仅支持 7.6GW 数据中心负载，远低于约 34GW 的承诺容量，且 2027 年预计偏紧，后续扩容是兑现全部承诺的前提。公开报道此前记录的乌兰察布 6 月 12.5GW 同样是承诺容量口径，不能当作已投运容量直接计入可用供给。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.binance.com/en/square/post/358820171811648">China’s AI computing power hubs in Inner Mongolia ! Ulanqab data ...</a></li>
<li><a href="https://www.coinlive.com/news/token-factory-on-the-grassland-how-ulanqab-became-the-heart">coinlive.com/news/token-factory-on-the-grassland-how- ulanqab ...</a></li>

</ul>
</details>

**标签**: `#AI infrastructure`, `#data centers`, `#China`, `#energy capacity`, `#industry analysis`

---

<a id="item-tech-news-2"></a>
### [国安部披露 Optimizely 漏洞致 178 家机构官网被注入恶意代码](https://mp.weixin.qq.com/s/Bmow0vF0ZcqGOUW_AewdVA) ⭐️ 8.0/10

中国国家安全部披露，攻击者利用网站优化平台 Optimizely 的漏洞，向 BBC、CNN、汇丰银行、Zoom、宜家等 178 家机构的官网注入恶意代码。国安部称，这些网站的自有服务器未被攻破，恶意脚本是经 Optimizely 的官方 CDN 随正常资源下发到访客浏览器的，且事发当日载荷被改写 26 次。链上记录显示攻击者钱包已收到多笔加密货币，但究竟有多少银行卡号和登录凭据被回传仍不清楚。该披露来自国家安全部微信公众号文章及媒体转述，未给出漏洞编号或独立验证细节。

telegram · zaihuapd · 12月20日 03:02

**「背景」** Optimizely 是网站优化平台，机构通常会把它的脚本嵌入自有页面，由访客浏览器从第三方 CDN 加载。由于这类脚本与网站页面一同在浏览器中执行，第三方资源一旦被篡改，即使机构自己的服务器没有被攻破，访客仍会收到恶意代码。

**「影响」** 外部报道指出，此次注入的恶意 JavaScript 针对加密钱包、支付卡信息和浏览器数据。对使用 Optimizely Web Experimentation 等第三方脚本的机构而言，即使自有服务器未被攻破，也需要审计第三方 CDN 脚本的加载与执行权限；受影响网站访客在泄露范围确认前应检查支付记录和登录凭据。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.livemint.com/technology/tech-news/cyberattack-hits-178-websites-including-cnn-bbc-fox-news-and-zoom-iphone-users-also-targeted-11794907274632.html">Cyberattack hits 178 websites including CNN, BBC , Fox News and...</a></li>
<li><a href="https://www.iqsource.ai/en/blog/optimizely-attack-marketing-scripts-178-sites/">Optimizely attack: a marketing script on 178 websites , IQ Source Blog</a></li>

</ul>
</details>

**标签**: `#cybersecurity`, `#supply-chain-attack`, `#Optimizely`, `#CDN`, `#web-security`

---

<a id="item-tech-news-3"></a>
### [Emby 字幕转换接口曝未授权参数注入，可致远程代码执行](http://4.10.2.0/) ⭐️ 8.0/10

GitHub 安全通告披露，Emby Server 的未授权字幕转换接口存在参数注入漏洞，特制请求可向 ffmpeg 注入参数。通告称，在 4.10.2.0 版本上已验证无需凭据的确定性利用链：通过内置 AC-4 解码器的堆越界写，实现任意文件创建或截断，并可重置配置进入启动向导、获取管理员权限，最终以服务用户身份执行代码。任何暴露 HTTP 端口的部署均受影响；通告未提供 CVE 编号或修复版本。

telegram · zaihuapd · 12月20日 11:18

**「背景」** Emby Server 的字幕转换接口需要调用 ffmpeg 处理字幕，如果请求参数未被严格限制为数据，额外选项就可能被 ffmpeg 当作命令行参数解析。这正是参数注入可使媒体处理请求影响外部组件行为的根本原因。

**「影响」** 由于利用链不需凭据且任何暴露 HTTP 端口的部署都在影响范围内，在修复版本和 CVE 信息明确前，运维人员应限制该端口的网络可达性，并将这些实例视为存在未授权入侵风险。

**标签**: `#security`, `#vulnerability`, `#remote-code-execution`, `#Emby`, `#ffmpeg`

---

<a id="item-tech-news-4"></a>
### [Opus 5.5 生物安全过滤被指误拦生物医学代码](https://news.ycombinator.com/item?id=50968353) ⭐️ 7.0/10

一名生物医学博士后报告，其团队在 Claude for Science 的折扣 Pro 订阅中使用 Opus 5.5 约两个月后，模型近日开始以“\[bio\]”安全标记拒绝处理血液细胞计算分析代码，并在协助准备一份为通用生物信息学工具申请算力的经费提案时也触发拦截。该研究者称，自己分析的只是健康供体的稳态数据，而 Fable 5.2 目前仍可使用。这是个人经历，未经独立验证，也不足以判断问题有多普遍。

hackernews · f6v · 12月19日 18:29

**「背景」** Anthropic 在 2026 年 9 月发布 Opus 5.5 时表示，该模型沿用与 Fable 5.1 相同的生物安全防护。此前于 6 月推出的科研工作台 Claude Science 面向研究人员提供分析、数据库检索和计算资源访问。

**「影响」** 对使用该订阅的生物医学研究团队而言，会话一旦被“\[bio\]”标记，相关代码分析会直接中断；评论者报告的不稳定触发还会增加依赖该工具的工作流的不确定性。在缺乏明确触发标准或有效申诉渠道的说明前，研究者需要为关键分析保留其他模型或工具的替代路径。

**「社区讨论」** 一名自称在 R1 高校负责 AI 技术支持的评论者称，Claude 自 Fable 5 起对生物和化学用户时好时坏，认证研究者的豁免机制名义上存在但实际几乎不可用；另一名评论者则推测，Anthropic 可能把生物医药模型训练等高价值能力通过安全防护保留给企业合同。这些说法属于个人经验或猜测，并非已证实的公司政策。

<details><summary>参考链接</summary>
<ul>
<li>Introducing Claude Opus 5.5 \ Anthropic</li>
<li>Anthropic launches Claude Opus 5.5 with expanded biology capabilities | MobiHealthNews</li>
<li>Claude Science, an AI workbench for scientists - Anthropic</li>

</ul>
</details>

**标签**: `#AI safety`, `#LLM guardrails`, `#biomedical research`, `#Claude/Opus`, `#developer experience`

---

<a id="item-tech-news-5"></a>
### [OpenAI 论文声称证明椭圆曲线 BSD 秩猜想](https://www.alphaxiv.org/abs/2612.birch-and-swinnerton-dyer-rank-conjecture) ⭐️ 7.0/10

OpenAI 于 12 月 19 日将一份修订版论文合并至其主代码库，篇幅由 893 页增至 896 页，声称证明了有理数域 Q 上所有椭圆曲线的 BSD 秩等式：E\(Q\) 的秩等于 L\(E,s\) 在 s=1 处的零点阶数，并称同批结果还覆盖 Tate–Shafarevich 群有限性、Q 上椭圆曲线 L 函数的黎曼猜想以及全局函数域上的完整 BSD 公式。据称配套的 Lean 形式化覆盖上述结论，但高阶对称幂的推广不在形式化范围内。该证明仍有待数学界独立审查，现有公开材料以结论性描述为主，不能据此视为已经验证的结果。

hackernews · aghuang · 12月20日 00:59 · [社区讨论](https://news.ycombinator.com/item?id=50972208)

**「背景」** 伯奇–斯温纳顿-戴尔（BSD）猜想是克雷数学研究所于 2000 年公布的七大千禧年大奖难题之一，每题奖金 100 万美元。完整 BSD 猜想不仅涉及有理点群秩与 L 函数在 s=1 处零点阶数的关系，还预测该点泰勒展开的首个非零系数；此次声称证明的是其中的秩等式部分。

**「影响与限制」** 对希望复用形式化产物的研究者而言，当前 Lean 覆盖范围以所宣称的结论为限，高阶对称幂的推广不在其中；在独立审查完成前，形式化说明也不等同于数学界的同行评议结论。

**「社区讨论」** 有评论者指出，该成果针对的是 BSD 的原始秩等式，而非还会预测 L 函数在 s=1 处泰勒展开首个系数的完整版本；其他评论主要惊叹近期数学进展的速度，并讨论 AI 辅助数学研究的前景。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.alphaxiv.org/abs/2612.birch-and-swinnerton-dyer-rank-conjecture">On the Birch and Swinnerton - Dyer Conjecture for elliptic curves ...</a></li>

</ul>
</details>

**标签**: `#mathematics`, `#AI for science`, `#elliptic curves`, `#research claims`, `#number theory`

---

## 财经新闻

<a id="item-finance-news-1"></a>
### [韩文秀：地方政府隐性债务 2028 年底前清零](https://api3.cls.cn/share/article/2566948?os=web&amp;sv=8.7.9&amp;app=) ⭐️ 8.0/10

中央财办分管日常工作的副主任韩文秀 12 月 20 日在北京表示，地方政府隐性债务须在 2028 年底前清零，地方政府融资平台须在 2027 年 6 月底前退出，并要求实施一揽子化债方案、严防新增隐性债务和虚假化债。

rss · 财联社-电报-加红 · 12月20日 03:55

**「背景」** 地方政府隐性债务通常指地方政府通过融资平台等渠道举借、未纳入法定政府债务限额管理的债务；融资平台退出后如何转型，是化债过程中的现实难点。

**「影响」** 按会议表述，相关部门将针对融资平台退出后转型难的问题完善金融支持政策，这会影响平台退出后的融资安排。

**标签**: `#China fiscal policy`, `#local government debt`, `#hidden debt`, `#LGFV reform`, `#debt resolution`

---

<a id="item-finance-news-2"></a>
### [韩文秀：2027 年推动现房销售等制度落地，打通住房“卖旧买新”通道](https://api3.cls.cn/share/article/2566951?os=web&amp;sv=8.7.9&amp;app=) ⭐️ 7.0/10

12 月 20 日，中央财办分管日常工作的副主任韩文秀在北京举行的第 18 届中国经济年会（2026—2027）上表示，2027 年要推动项目公司制、主办银行制、现房销售制等基础制度平稳落地，以稳住房地产市场。他还提出坚持供需双向发力，控增量、分类施策去库存、多措并举扩需求，打通住房“卖旧买新”通道；这些表述是方向性要求，未给出具体配套措施或量化目标。

rss · 财联社-电报-加红 · 12月20日 04:19

**「背景」** 现房销售制指住房建成后再对外销售，与开发商先收房款、后交付的期房（预售）模式相对。此前 2025 年中央经济工作会议已提出“因城施策控增量、去库存、优供给”，此次是相关思路在 2027 年制度建设层面的延续。

**「影响」** 若相关制度落地，购房者主要购买已建成的住房，而开发商需在售房前自行承担建设资金，融资安排将随之调整；具体执行方式仍待后续细则明确。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.xinhuanet.com/fortune/20251225/2a793445e02645379c13754b1c0a38c0/c.html">控增量、去库存、优供给——2026年我国房地产市场供给侧三大重点解读-新...</a></li>

</ul>
</details>

**标签**: `#房地产`, `#中国政策`, `#住房市场`, `#现房销售`, `#去库存`

---

<a id="item-finance-news-3"></a>
### [韩文秀：2027 年慎出收缩性增量政策 涉企重大调整须听取地方和企业意见](https://api3.cls.cn/share/article/2566938?os=web&amp;sv=8.7.9&amp;app=) ⭐️ 7.0/10

在 12 月 20 日举行的第 18 届中国经济年会上，中央财办分管日常工作的副主任韩文秀表示，2027 年要慎重出台有收缩效应的增量政策，并及时评估优化有明显收缩效应的存量政策；涉企重大政策调整要充分听取地方和企业意见，并留出合理过渡期。

rss · 财联社-电报-加红 · 12月20日 03:02

**「背景」** 同一场合，韩文秀还表示，2027 年中国将实施更加积极有效的财政政策，从量和质两方面发力。

**「影响」** 对地方和企业而言，宏观政策取向一致性评估自 2022 年起用于审查各部门新出台的政策文件，此后又将非经济性政策纳入评估，关注政策是否会产生收缩性抑制影响；此次提出强化该评估的约束力，意味着这类审查将更受重视。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.sohu.com/a/1117357661_120109837">韩文秀最新发声！事关财政政策、地方债、居民增收、养老金等</a></li>
<li><a href="https://baike.baidu.com/item/%E5%AE%8F%E8%A7%82%E6%94%BF%E7%AD%96%E5%8F%96%E5%90%91%E4%B8%80%E8%87%B4%E6%80%A7%E8%AF%84%E4%BC%B0/65461765">宏观政策取向一致性评估 - 百度百科</a></li>
<li><a href="http://www.cppcc.gov.cn/zxww/2025/12/10/ARTI1765329763376133.shtml">学习贯彻党的二十届四中全会精神丨强化宏观政策取向一致性评估</a></li>

</ul>
</details>

**标签**: `#China economic policy`, `#macro policy coordination`, `#business environment`, `#policy uncertainty`, `#2027 outlook`

---

<a id="item-finance-news-4"></a>
### [高通确认缩减全球员工规模，知情人士称涉及约 7%员工](https://finance.sina.com.cn/tech/roll/2026-12-18/doc-inkeqcuh5979175.shtml) ⭐️ 7.0/10

高通 12 月 18 日确认正在缩减全球员工规模，但未公布裁员人数和涉及部门；知情人士称，此轮调整将持续到 2027 年 2 月，涉及约 7%的员工。

telegram · zaihuapd · 12月20日 09:08

**「背景」** 美国媒体此前报道，高通将在加州削减 517 个岗位，其中 442 个位于圣迭戈总部；高通上一财季手机芯片收入同比下降 26%，至 51.37 亿美元。

<details><summary>参考链接</summary>
<ul>
<li>Qualcomm Confirms Global Layoffs, China Operations Also Affected as Handset Chip Business Remains Under Pressure — BigGo Finance</li>

</ul>
</details>

**标签**: `#semiconductors`, `#layoffs`, `#Qualcomm`, `#corporate restructuring`, `#mobile chips`

---
{% endraw %}
