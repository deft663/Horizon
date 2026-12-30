---
layout: default
title: "Horizon Summary: 2026-12-30 (ZH)"
date: 2026-12-30
lang: zh
---

{% raw %}
> 从 94 条内容中筛选出 13 条重要资讯。

---

**科技新闻**
1. [Ladybird 独立浏览器引擎推出 Windows Alpha 版](#item-tech-news-1) ⭐️ 7.0/10
2. [USB-C 供电与线缆兼容性解析](#item-tech-news-2) ⭐️ 7.0/10
3. [40C3：用转义序列指纹识别终端模拟器](#item-tech-news-3) ⭐️ 7.0/10
4. [26 年 glibc 漏洞可改语言设置提权至 root，已修复](#item-tech-news-4) ⭐️ 7.0/10
5. [Qwen 发布 Qwen-Image-3.5 图像生成与编辑模型](#item-tech-news-5) ⭐️ 7.0/10
6. [小米发布 Xiaomi-Robotics-2，称可连续作业 20 小时](#item-tech-news-6) ⭐️ 7.0/10
7. [L2 组合驾驶辅助强制国标 2027 年实施](#item-tech-news-7) ⭐️ 7.0/10
8. [SpaceX 被指用 Anthropic 模型训练 Grok，访问被切断](#item-tech-news-8) ⭐️ 7.0/10

**财经新闻**
1. [美联储会议纪要显示全体官员支持 12 月加息](#item-finance-news-1) ⭐️ 9.0/10
2. [外卖平台补贴“十条”发布：不得强制商家骑手承担补贴成本](#item-finance-news-2) ⭐️ 8.0/10
3. [永泰能源将股份回购金额上调至 5 亿—10 亿元](#item-finance-news-3) ⭐️ 7.0/10
4. [甲骨文拟向博通借款至多 157 亿美元购买 OpenAI 定制芯片，并转租给 OpenAI](#item-finance-news-4) ⭐️ 7.0/10
5. [工信部、市场监管总局赴比亚迪等企业现场督导优化供应商账期](#item-finance-news-5) ⭐️ 7.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [Ladybird 独立浏览器引擎推出 Windows Alpha 版](https://ladybird.org/posts/windows-alpha/) ⭐️ 7.0/10

独立开源浏览器引擎 Ladybird 现已在 Windows 上提供。当前版本仍处于早期 alpha 阶段，面向愿意尝鲜、测试并反馈问题的用户，尚不适合作为日常生产浏览器。此次发布属于平台覆盖扩展，而非成熟度上的跃升。

hackernews · frabjoused · 12月30日 16:50 · [社区讨论](https://news.ycombinator.com/item?id=51120999)

**「背景」** Ladybird 是一个独立浏览器引擎；其 alpha 构建于 2026 年 11 月 23 日面向 macOS 和 Linux 提供。Windows alpha 现以 2026.53.0 版本提供下载，目前仅支持 x64 PC。

**「影响」** 对 Windows 试用者而言，官方明确该软件仍为 alpha：部分网站可能无法使用，且可能偶发崩溃，用户可通过浏览器内渠道报告损坏的网站。

**「社区讨论」** 有评论者认为 Ladybird 是首个真正适合嵌入的非 Chromium 引擎，并预计未来会出现基于它的 Electron/Tauri 类方案；另一位在 macOS 上测试的用户报告，重度 canvas 网站略慢，某个 WASM 乐器比 Chrome 多约 50–100 毫秒延迟，但仍称从零实现的表现令人印象深刻。另有用户报告其启动时未立即发出外部请求，并询问是否提供 uBlock Origin 等价扩展，随后称已找到可用版本。

<details><summary>参考链接</summary>
<ul>
<li>Ladybird is now in alpha</li>
<li>Ladybird is now available for Windows</li>
<li><a href="https://github.com/LadybirdBrowser/ladybird">GitHub - LadybirdBrowser/ ladybird : Truly independent web browser</a></li>

</ul>
</details>

**标签**: `#Ladybird`, `#browser engines`, `#open source`, `#Windows`, `#web platform`

---

<a id="item-tech-news-2"></a>
### [USB-C 供电与线缆兼容性解析](https://chuck.is/usb-c/) ⭐️ 7.0/10

这篇文章梳理 USB-C 供电与线缆的兼容性问题，重点包括不合规充电器导致的充电失败，以及识别线缆能力的工具。评论将这类问题归结为 CC 引脚上的两个电阻：不少廉价 USB-C 设备可能从未用合规 PD 充电器测试，因而无法从这类充电器取电；常见变通是带一根 USB-A 转 USB-C 短线，从 USB-A 口充电。另有读者补充 whatcable（macOS）和 usbeehive/usbee（Linux）等工具，用于查看已插入线缆的能力。

hackernews · speckx · 12月30日 17:21 · [社区讨论](https://news.ycombinator.com/item?id=51121362)

**「背景」** USB-C 规范要求受电端（UFP）在 CC 引脚上连接下拉电阻，供电端通过 CC 引脚上的电阻/分压关系识别连接状态。受电端未按规范配置时，合规 PD 充电器可能不完成正常供电，接口形状本身不能保证充电兼容；这也解释了评论为何把问题归结为 CC 引脚上的电阻配置。

**「影响」** 欧盟通用充电器规则要求多类设备采用 USB-C 并支持 USB PD 快充，但硬件层面的 CC 电阻不合规仍会让部分 USB-C 设备无法从合规 PD 充电器取电；用户若想统一线缆，可能仍需保留 USB-A 转 USB-C 线或带 USB-A 口的充电器。

**「社区讨论」** 有评论者报告，廉价 USB-C 设备无法用合规 PD 充电器充电，变通方案是随身携带 USB-A 转 USB-C 短线并从 USB-A 口取电；另一位读者补充了 whatcable（macOS）与 usbeehive/usbee（Linux）等线缆能力查看工具，还有人用 USB-C 转 DC 圆口适配器给 12V 路由器和外置硬盘供电。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.totalphase.com/blog/2016/08/can-view-resistor-values-usb-type-c-cable-usb-power-delivery-analyzer/">Read USB Power Delivery Analyzer Data and resistor ... - Total Phase</a></li>
<li><a href="https://github.com/ide/usb-c-to-c-power-mod/blob/main/README.md">usb - c -to-c- power -mod/README.md at main · ide/ usb - c -to-c- power ...</a></li>
<li><a href="https://www.theverge.com/24330106/usb-c-common-charger-directive-explained-europe">The USB - C charging mandate arrives in the EU ... | The Verge</a></li>

</ul>
</details>

**标签**: `#USB-C`, `#power delivery`, `#hardware compatibility`, `#standards compliance`, `#technical deep-dive`

---

<a id="item-tech-news-3"></a>
### [40C3：用转义序列指纹识别终端模拟器](https://media.ccc.de/v/40c3-3767-fingerprinting-the-terminally-online-lies-damned-lies-and-term-xterm-256color) ⭐️ 7.0/10

在 40C3 的一场技术演讲中，演讲者展示了终端模拟器如何因对精心构造的转义序列作出不同回应而泄露可用于指纹识别的信息，并讨论了相应的检测方法和隐私风险。视频和讨论提到的识别信号包括终端的 Unicode 字符宽度测量结果，以及自动响应光标位置报告（CPR）的延迟。讨论还涉及是否应通过启发式自动探测终端能力，以及这种探测在可靠性和隐私上的代价。

hackernews · ryan-c · 12月30日 13:37 · [社区讨论](https://news.ycombinator.com/item?id=51118740)

**「背景」** 根据 40C3 活动页面，现代终端模拟器叠加了半个世纪以来的兼容层，并加入超链接、通知和图像渲染等功能；terminfo 文件原本用于查询功能支持，但几乎所有终端都自称 xterm。页面还指出，2003 年 HD Moore 的《Terminal Emulator Security Issues》主要关注窗口标题应答导致的命令注入，而这场演讲把重点从代码执行转向了信息泄露。

**「影响」** 对依赖转义序列探测终端能力的应用和 SSH 服务而言，探测响应会成为可用来区分客户端软件的特征，可能使用户环境被识别；而仅凭这类启发式判断 256 色或 24 位色支持也并不可靠。开发者若不希望承担这种隐私成本，可让用户明确指定终端能力，而不是完全依赖自动探测。

**「社区讨论」** jquast 表示，他多年来用 Unicode 宽度测量和 CPR 自动响应延迟来识别不自报身份的终端，并称这些特征很有区分度。nuc1e0n 则认为，用不可靠的启发式自动探测 256 色或 24 位色支持本身就是隐私侵犯，建议展示输出让用户确认想要的效果；Bender 还询问演示中的指纹代码是否会公开。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://events.ccc.de/congress/2026/hub/en/event/fingerprinting-the-terminally-online-lies-damned-l/">[40c3] Fingerprinting the Terminally Online: Lies, Damned ...</a></li>
<li><a href="https://events.ccc.de/congress/2026/hub/event/40c3-3767-fingerprinting-the-terminally-online-lies-damned-lies-and-term-xterm-256color/">[40c3] Fingerprinting the Terminally Online: Lies, Damned ...</a></li>

</ul>
</details>

**标签**: `#terminal emulators`, `#fingerprinting`, `#privacy`, `#ANSI escape sequences`, `#security`

---

<a id="item-tech-news-4"></a>
### [26 年 glibc 漏洞可改语言设置提权至 root，已修复](https://x.com/sysxplore/status/2138055330793693479) ⭐️ 7.0/10

社交平台账号 sysxplore 称，glibc 中存在一个潜伏 26 年的漏洞：普通本地用户只需更改语言字符集，令错误信息以 UTF-7 处理，就可能在 root 权限下写入内存，并在密码提示前取得 root 权限。帖文称，发现者 Wakefield 的 AI 智能体在测试德语错误信息时发现了该问题，并在 Ubuntu、Debian、Fedora 等发行版上均成功提权，编写利用程序的花费为“几分钱”。帖文还称漏洞已于 12 月 8 日修复，但未给出 CVE 编号、受影响版本或补丁公告链接，因此上述说法仍应以发行版和 glibc 的正式公告为准。

telegram · zaihuapd · 12月30日 05:37

**「背景」** 在多数 Linux 系统中，su 以 setuid root 运行，并会在验证密码前由 glibc 按用户指定的字符集生成本地化报错信息，这使得报错格式化成为在 root 进程中写内存的入口。Wakefield 称，其 AI 智能体正是在测试 su 如何以 UTF-7 报告无效选项时取得 root 权限；该漏洞编号为 CVE-2026-136270。

**「影响」** 据报道，上游 glibc 2.2 至 2.44 均受影响，Ubuntu 和 Debian 已发布修复，Fedora 与 Arch 的相关构建也已修复；其中 Ubuntu 的 USN-9730-1 与 Debian 更新同时包含多个 glibc 漏洞修复，因此常规系统更新带来的修复范围会超过这一漏洞。仍在使用未更新系统的管理员应尽快应用发行版更新，具体版本和操作应以各发行版公告为准。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://wakefield.co/research/glibc-local-privilege-escalation">glibc local root bug, CVE - 2026 -136270 · Wakefield</a></li>
<li><a href="https://glibchit.com/">glib*hit: A 26 - year - old glibc bug gives you root without a password</a></li>
<li><a href="https://thehackernews.com/2026/12/26-year-old-glibc-flaw-could-let-local.html">26-Year-Old glibc Flaw Could Let Local Attackers Escalate ...</a></li>
<li><a href="https://protect.computer/news/2026-12-09-glibc-output-charset-setuid-cve-2026-136270/">26-Year-Old glibc Flaw CVE-2026-136270 Fixed in Ubuntu, Debian</a></li>
<li><a href="https://linuxvox.com/news/cve-2026-136270-check-linux-affected-update-glibc/">CVE-2026-136270: Check Your Linux PC and Update glibc</a></li>

</ul>
</details>

**标签**: `#glibc`, `#Linux security`, `#privilege escalation`, `#AI-assisted discovery`, `#UTF-7`

---

<a id="item-tech-news-5"></a>
### [Qwen 发布 Qwen-Image-3.5 图像生成与编辑模型](https://x.com/Alibaba_Qwen/status/2138184689110405281) ⭐️ 7.0/10

12 月 30 日，Qwen 发布图像生成与编辑模型 Qwen-Image-3.5，支持文生图、图生图和多轮编辑，并公布了按张计费的价格。官方称其经过 100 轮以上编辑仍保持像素级一致，可参考最多 10 张图片，原生输出 RGBA 透明图像，并支持数十种语言渲染；这些能力目前均来自厂商表述，尚无公开基准验证。按张计费的价格为：输入每张 0.008 美元（1K 与 2K 同价），输出 1K 每张 0.012 美元、2K 每张 0.024 美元。

telegram · zaihuapd · 12月30日 09:56

**「背景」** Alibaba Cloud 文档将 Qwen-Image-3.5 描述为统一承担图像生成与编辑的模型，覆盖文生图、图生图等工作流。第三方报道将其 1K 输出定价描述为下降 70%，即每 1000 张 12 美元，并另收每 1000 张输入参考图 8 美元，这与官方公布的每张 0.012 美元输出和 0.008 美元输入一致。

**「影响」** 有第三方报道称其图像编辑排名升至第五，但评测提醒，100 轮编辑一致性依赖厂商挑选的演示，而非公开基准。计划将多轮编辑用于生产流程的团队应先用自有素材验证长链编辑的一致性和稳定性，再决定是否投入实际使用。

<details><summary>参考链接</summary>
<ul>
<li>Qwen-Image-3.5 Jumps to No. 5 in Image Editing Rankings - AlphaSignal</li>
<li>qwen-image-3.5 - Alibaba Cloud Documentation Center</li>
<li>Qwen-Image-3.5 Ranks #5 for Image Editing: Price &amp; Specs - OrcaRouter</li>
<li>Qwen-Image-3.5 Jumps to No. 5 in Image Editing Rankings - AlphaSignal</li>

</ul>
</details>

**标签**: `#AI image generation`, `#model release`, `#Qwen`, `#multimodal AI`, `#API pricing`

---

<a id="item-tech-news-6"></a>
### [小米发布 Xiaomi-Robotics-2，称可连续作业 20 小时](https://t.cj.sina.com.cn/articles/view/5953466493/162dab07d06101j00g) ⭐️ 7.0/10

小米发布具身模型 Xiaomi-Robotics-2，称其是国内首个“真实场景开箱即用”的具身模型，并在 48 项开放任务评测中取得 78.1% 的平均任务进度和 54.2% 的成功率。小米还称，该模型在小米汽车工厂拆料箱工位驱动两台机器人连续自主作业 20 小时，折叠 3,294 个料箱；使用五分之一微调数据即可达到上一代使用全量数据的表现。这些结果均为小米自报、尚无第三方验证，且开源模型与 API 服务目前仅为计划，未公布时间、许可或接入条件。

telegram · zaihuapd · 12月30日 11:40

**「背景」** 小米机器人官网对 Xiaomi-Robotics-1 的说明显示，其预训练使用 10 万小时、覆盖 1,700 多个场景的无本体（UMI）轨迹数据，这为理解 Robotic-2 所称“用五分之一微调数据达到上一代全量数据表现”提供了上一代基准。

**「影响」** 对考虑基于该模型做二次开发的团队来说，开源许可证、模型权重发布时间及 API 的计费与兼容条件都尚未明确，当前只能将评测和 20 小时作业数据视为厂商自报结果，不宜据此作出部署承诺。

<details><summary>参考链接</summary>
<ul>
<li><a href="http://robotics.xiaomi.com/xiaomi-robotics-1.html">Robotics @ XIAOMI</a></li>

</ul>
</details>

**标签**: `#embodied AI`, `#robotics`, `#Xiaomi`, `#industrial automation`, `#open-source AI`

---

<a id="item-tech-news-7"></a>
### [L2 组合驾驶辅助强制国标 2027 年实施](https://www.cs.com.cn/ssgs/cj2020/2026/12/30/detail_2026123010062992.html) ⭐️ 7.0/10

市场监管总局 12 月 30 日宣布，《智能网联汽车 组合驾驶辅助系统安全要求》（GB 47955—2026）作为我国 L2 级组合驾驶辅助首个强制性国家标准，将于 2027 年 1 月 1 日起实施。标准按功能分为基础单车道、基础多车道和领航驾驶辅助三类。它还规定驾驶员状态检测、人机交互、驾驶员与系统责任边界及数据记录要求，并将施工区域识别与响应、环岛通行等国内典型道路场景纳入试验。

telegram · zaihuapd · 12月30日 13:38

**「背景」** L2 级组合驾驶辅助通常需要系统持续控制车辆，同时由驾驶员保持监督并随时准备接管，因此驾驶员状态监测和人机交互成为安全要求的重要组成部分。此次发布的标准是该领域首个强制性国标，将这些要求与试验场景、数据记录一并纳入统一规范。

**「影响」** 车企和 ADAS 供应商需要在 2027 年 1 月 1 日标准实施前，按三类功能完成对标，重点验证驾驶员监测、人机交互、施工区域与环岛等典型场景，以及数据记录能力。

**标签**: `#自动驾驶`, `#ADAS`, `#国家标准`, `#汽车安全`, `#中国监管`

---

<a id="item-tech-news-8"></a>
### [SpaceX 被指用 Anthropic 模型训练 Grok，访问被切断](https://www.nytimes.com/2026/12/30/technology/ai-elon-musk-spacex-anthropic-openai.html) ⭐️ 7.0/10

根据 Telegram 上转述《纽约时报》的报道，SpaceX 工程师被指秘密使用 Anthropic 的 AI 模型训练 Grok 聊天机器人。Anthropic 高管提出异议后，SpaceX 关闭了员工对 Anthropic 模型的访问，并叫停涉及数百名员工的 Grok 训练项目；特斯拉工程师的访问也在同期被切断。报道称，几天后特斯拉和部分 SpaceX 工程师恢复访问，但参与 Grok 训练者被永久切断。该摘要未披露所用模型版本或训练细节，相关指控也尚未获独立核实。

telegram · zaihuapd · 12月30日 15:59

**「背景」** 用一家模型的输出训练另一家模型的做法通常被称为蒸馏，是模型供应商密切关注的用途。据《纽约时报》报道，Anthropic 在发现相关使用情况后，取得了对 SpaceX 使用其模型进行审计的权利。

**「影响」** Anthropic 的服务条款明确禁止使用 Claude 的输出训练竞争模型，OpenAI 和 Google 的 API 条款也有类似限制。对使用这些模型的企业而言，把输出用于训练竞品前需要核对合同与授权，否则可能构成条款违规并引发合同争议。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://finance.yahoo.com/technology/article/spacex-stopped-using-anthropics-ai-to-train-grok-after-getting-caught-nyt-reports-164029343.html">SpaceX stopped using Anthropic &#x27;s AI to train Grok after getting...</a></li>
<li><a href="https://medium.com/@Reiki32/anthropic-paid-1-5b-e96edc4f9538">Anthropic Paid $1.5B for Stealing Books. Now They’re... | Medium</a></li>
<li><a href="https://roundup.cc/blog/claude-terms-silent-degradation-moat/">AI Now Solves Math and Designs Drugs. Who Do Closed Terms and...</a></li>

</ul>
</details>

**标签**: `#AI industry`, `#Anthropic`, `#Grok`, `#SpaceX`, `#model access`

---

## 财经新闻

<a id="item-finance-news-1"></a>
### [美联储会议纪要显示全体官员支持 12 月加息](https://www.bloomberg.com/news/videos/2026-12-30/all-fed-officials-supported-rate-hike-fomc-minutes-show-video) ⭐️ 9.0/10

美联储 12 月 8 日至 9 日会议纪要显示，所有与会者都支持将联邦基金利率目标区间上调 25 个基点至 4%-4.25%，几乎所有与会者认为，按照自己的基准情景，进一步加息可能是合适的。部分与会者表示，如果通胀没有显示出向 2%目标回落的令人信服的进展，加息 50 个基点也可能变得合适。

rss · Bloomberg Markets · 12月30日 19:30

**「背景」** 纪要指出，多数与会者认为，通胀向 2%目标回落的进展已经停滞，而通胀已近六年高于该目标；尽管金融条件自 10 月会议以来有所收紧，但一些官员并不认为整体金融条件具有限制性。

**标签**: `#Federal Reserve`, `#monetary policy`, `#interest rates`, `#FOMC minutes`, `#central banking`

---

<a id="item-finance-news-2"></a>
### [外卖平台补贴“十条”发布：不得强制商家骑手承担补贴成本](https://api3.cls.cn/share/article/2577548?os=web&amp;sv=8.7.9&amp;app=) ⭐️ 8.0/10

市场监管总局 12 月 30 日发布《外卖平台补贴行为规范十条》，明确平台不得强制或变相强制商家参加补贴，也不得要求商家、骑手承担补贴成本，并须至少提前 7 日公开补贴交易规则的主要信息。

rss · 财联社-电报-加红 · 12月30日 12:01

**「背景」** 2025 年 5 月，市场监管总局联合五部门约谈美团、饿了么、京东等头部平台，要求避免以补贴扭曲竞争秩序、自查价格是否低于合理成本，并在同年 7 月再次约谈京东、美团、阿里等平台。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.163.com/dy/article/K3LC45HL0511TE3C.html">163.com/dy/article/K3LC45HL0511TE3C.html</a></li>
<li><a href="https://finance.sina.cn/2025-07-21/detail-infheqcx3562939.d.html?vt=4">finance.sina.cn/ 2025 -07-21/detail-infheqcx3562939.d.html?vt=4</a></li>
<li><a href="https://news.qq.com/rain/a/20250801A087AL00">news.qq.com/rain/a/20250801A087AL00</a></li>

</ul>
</details>

**标签**: `#外卖平台`, `#平台监管`, `#补贴规范`, `#市场监管总局`, `#餐饮外卖`

---

<a id="item-finance-news-3"></a>
### [永泰能源将股份回购金额上调至 5 亿—10 亿元](https://api3.cls.cn/share/article/2577719?os=web&amp;sv=8.7.9&amp;app=) ⭐️ 7.0/10

永泰能源 12 月 30 日公告称，因公司股价近期出现非理性波动，拟将股份回购资金总额由不低于 5000 万元、不超过 1 亿元，增加至不低于 5 亿元、不超过 10 亿元，增加金额为不低于 4.5 亿元、不超过 9 亿元。公告还称，地方政府已多次组织相关部门和金融机构召开专题协调会议，统筹推进支持工作。

rss · 财联社-电报-加红 · 12月30日 14:38

**「背景」** 永泰能源此前曾发生债务问题；公司 2025 年半年度报告显示，自发生债务问题至 2025 年 6 月末，公司累计以现金偿付本息 393.84 亿元。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://vip.stock.finance.sina.com.cn/corp/view/vCB_AllBulletinDetail.php?CompanyCode=10000121&amp;gather=1&amp;id=11368857">永泰能源 (600157)_公司公告_永泰能源：2025年半年度报告新浪财经_新...</a></li>

</ul>
</details>

**标签**: `#股票回购`, `#永泰能源`, `#公司公告`, `#股价维稳`, `#地方政府支持`

---

<a id="item-finance-news-4"></a>
### [甲骨文拟向博通借款至多 157 亿美元购买 OpenAI 定制芯片，并转租给 OpenAI](https://www.cnbc.com/2026/12/30/oracle-broadcom-financing-openai-chips.html) ⭐️ 7.0/10

据 The Information 援引两名知情人士消息，甲骨文（Oracle）已安排向博通（Broadcom）借款至多 157 亿美元，用于购买 OpenAI 的 Jalapeño 定制芯片，并可将这些芯片租给 OpenAI（该中文帖标题称约百亿美元，与正文数字不一致）。报道称，两家公司在监管文件中各自披露了相符的融资条款，但均未点名交易对方或具体芯片型号。

telegram · zaihuapd · 12月30日 07:31

**「背景」** Jalapeño 是 OpenAI 与博通合作设计的首款自研 AI 芯片，专门用于“推理”，也就是模型训练完成后每次回答用户提问、运行编程助手等所进行的计算，按此前报道其目标是把这类推理成本降低约一半。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://futuredge.live/article/openai-broadcom-jalapeno-custom-ai-chip-2026">OpenAI &#x27;s Jalapeño Chip and Broadcom Deal | FuturEdge</a></li>
<li><a href="https://www.techtimes.com/articles/319012/20260624/openais-first-custom-ai-chip-targets-50-cheaper-inference-jalapeno-unveiled.htm">OpenAI &#x27;s First Custom AI Chip Targets 50% Cheaper Inference...</a></li>

</ul>
</details>

**标签**: `#AI infrastructure`, `#corporate financing`, `#Oracle`, `#Broadcom`, `#OpenAI`, `#semiconductors`

---

<a id="item-finance-news-5"></a>
### [工信部、市场监管总局赴比亚迪等企业现场督导优化供应商账期](https://www.cls.cn/detail/2577259) ⭐️ 7.0/10

工业和信息化部会同市场监管总局近期组织第三方机构专家，赴比亚迪、赛力斯、上汽集团、欣旺达、中创新航等企业开展现场督导调研，了解这些企业的货款支付方式、管理机制和实际付款周期，督促其落实《保障中小企业款项支付条例》、及时支付供应商账款。工信部表示，下一步将会同有关部门建立监督检查机制，按“企业报送、专班核查、专家评议、公开发布”的思路，常态化开展汽车、动力电池企业账款支付情况调研评估。

telegram · zaihuapd · 12月30日 10:01

**「背景」** 《保障中小企业款项支付条例》规定，大型企业向中小企业采购的付款期限最长不超过 60 日，且不得以收到第三方付款作为向中小企业付款的条件；据媒体报道，该条例施行后已有 17 家重点车企承诺执行 60 天账期。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.guancha.cn/qiche/2026_07_01_822241.shtml?s=zwyxgtjbt">60 天 供 应 商 账 期 治理，由整 车 企 业 延伸至 电 池 行 业</a></li>
<li><a href="https://www.gov.cn/zhengce/zhengceku/202503/content_7015405.htm">保 障 中 小 企 业 款 项 支 付 条 例 _国务院文件_ 中 国政府网</a></li>

</ul>
</details>

**标签**: `#China regulation`, `#automotive`, `#battery supply chain`, `#payment terms`, `#SME suppliers`

---
{% endraw %}
