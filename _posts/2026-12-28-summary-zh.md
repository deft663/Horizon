---
layout: default
title: "Horizon Summary: 2026-12-28 (ZH)"
date: 2026-12-28
lang: zh
---

{% raw %}
> 从 100 条内容中筛选出 16 条重要资讯。

---

**科技新闻**
1. [Ansible Galaxy 官方注册表被报告遭入侵](#item-tech-news-1) ⭐️ 8.0/10
2. [Linux man-pages 项目因缺乏资金停止维护](#item-tech-news-2) ⭐️ 8.0/10
3. [OpenSSH 10.7 发布：修复数量空前，回应经典密码学不确定性](#item-tech-news-3) ⭐️ 8.0/10
4. [Claude Desktop 被指内置加密模块 Umber Finch](#item-tech-news-4) ⭐️ 8.0/10
5. [CCC 演讲：Starlink 用户终端攻破与厂商快速修补](#item-tech-news-5) ⭐️ 8.0/10
6. [中国首部人工智能法草案提请全国人大常委会初次审议](#item-tech-news-6) ⭐️ 8.0/10
7. [FastAPI 官方支持 MCP，基于 FastMCP](#item-tech-news-7) ⭐️ 7.0/10
8. [特朗普拒签但不否决芯片出口管制法案，法案将自动生效](#item-tech-news-8) ⭐️ 7.0/10
9. [Claude 桌面版 Umber Finch 检查模块曝光后关闭](#item-tech-news-9) ⭐️ 7.0/10
10. [中国发现针对 Windows AI 开发环境的窃密挖矿木马](#item-tech-news-10) ⭐️ 7.0/10
11. [Cacti 曝严重漏洞：特定 nginx 配置可免登录建管理员](#item-tech-news-11) ⭐️ 7.0/10

**科技博客**
1. [MAGI-2 在 vLLM-Omni 上的首日支持](#item-tech-blog-1) ⭐️ 8.0/10
2. [vLLM Ascend 插件架构：从厂商分支到原生插件](#item-tech-blog-2) ⭐️ 8.0/10

**财经新闻**
1. [巴西财政部预计卢拉第四任期结束时公共债务达 GDP 的 92%](#item-finance-news-1) ⭐️ 7.0/10
2. [美国市政债市创 1981 年以来最差 12 月表现，投资者撤出现金](#item-finance-news-2) ⭐️ 7.0/10
3. [金价较 1 月高点跌逾三分之一，印度千亿美元黄金抵押贷款市场承压](#item-finance-news-3) ⭐️ 7.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [Ansible Galaxy 官方注册表被报告遭入侵](https://lava.security/blog/ansible-galaxy-compromise) ⭐️ 8.0/10

Lava Security 的博客报告 Ansible 官方 Galaxy 注册表遭重大入侵，用户下载的 collection 可能成为软件供应链攻击载体。现有材料未给出攻击向量、受影响 collection 清单或 Ansible 官方确认，因此完整严重性尚不明确；评论中引用的通知称，自 12 月 7 日起直接或经镜像、缓存下载 collection 的组织应验证完整性。

hackernews · geerlingguy · 12月28日 17:00 · [社区讨论](https://news.ycombinator.com/item?id=51090466)

**「背景」** Ansible Galaxy 是供 IT 团队获取 Ansible collection 的公共库，这些 collection 常用于配置和管理服务器。安全公司 Lava 表示，攻击者利用了官方注册表中的一个关键零日漏洞，从而可能通过受信任 collection 的恶意更新实施供应链攻击；据其说法，相关网站在攻击发生近三周后才下线。

**「影响」** 按照 Lava 给出的建议，自 12 月 7 日以来直接或经镜像、缓存下载过 collection 的组织应验证其完整性；实际操作还需盘点已安装 collection 与 role 的版本、来源和路径，因为受信任注册表中的恶意更新不能仅凭来源判断。

**「社区讨论」** 评论者 andreashaerter 指出，原先关于如何检查本机已安装 collection 与 role 的版本、来源和日期的评论已不可见，因此在 Ansible 论坛交叉发布同一内容；frostbyte64 则认为包管理器仓库目前风险最高。两人都没有给出本次入侵的独立技术证据，相关判断应视为社区意见。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://lava.security/blog/ansible-galaxy-compromise">Lava Uncovers Breach of Ansible’s Official Registry | LAVA</a></li>
<li><a href="https://thenextweb.com/news/ansible-galaxy-breach-lava-security-red-hat-offline">Ansible Galaxy was breached weeks ago, security firm Lava says</a></li>
<li><a href="https://threatcluster.io/cluster/ansible-galaxy-offline-after-security-incident-lava-says-bre-3e60db68">Ansible Galaxy offline after security incident; Lava says ...</a></li>
<li><a href="https://lava.security/blog/ansible-galaxy-compromise">Lava Uncovers Breach of Ansible ’s Official Registry | LAVA</a></li>

</ul>
</details>

**标签**: `#supply-chain security`, `#Ansible Galaxy`, `#package registry`, `#open source security`, `#incident response`

---

<a id="item-tech-news-2"></a>
### [Linux man-pages 项目因缺乏资金停止维护](https://lwn.net/ml/all/ay2sbs7hA4yy04_x@devuan/) ⭐️ 8.0/10

据项目方通过邮件列表发布、链接指向 LWN 邮件列表存档的消息，Linux man-pages 项目因缺乏资金已不再有人维护。该项目维护的手册页是 Linux 系统接口文档的主要来源之一，其维护中断引发了对其可持续性的担忧。提供的材料不包含公告原文，因此作出这一决定的维护者是谁、该项目是否仍接受补丁、现有页面是否会继续保留，均未得到确认。

hackernews · LawnGnome · 12月28日 20:16 · [社区讨论](https://news.ycombinator.com/item?id=51093501)

**「背景」** Linux man-pages 项目维护的页面与 man7.org 上的 HTML 渲染版本相对应，该站点提供的正是该项目的手册页，并另收有若干其他自由软件项目的页面。近年来，这项工作依赖赞助维持：Linux 基金会曾宣传由 Alejandro Colomar 领导、Google、Meta 与 Hudson River Trading 等提供赞助的维护工作，并报道过相关资金得到续期。

**「影响」** 若维护确实中断，新增或变更的系统调用、ioctl 与 procfs 接口将缺少对应的权威手册页更新，依赖 man 2/man 7 查询接口语义的开发者可能需要转而参考内核文档或发行版自行维护的页面，发行版与相关项目的维护者也可能被迫接手这些页面。

**「社区讨论」** 评论者 SEJeff 回顾称，Michael Kerrisk 在 2004 年至 2021 年间维护该项目，之后完成交接，继而出现继任者也退出，并称这是巨大损失；另有评论者（avalys）质疑该项目究竟覆盖哪些页面，并认为多数 man 手册页由各软件包维护者自行提供。评论者 wqtz 认为，技术写作是受 AI 冲击最严重的岗位之一，并以业内同行被裁为例，提出企业削减文档人员后由谁承担维护责任的问题。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://man7.org/linux/man-pages/">Linux man pages online</a></li>
<li><a href="https://www.linkedin.com/posts/the-linux-foundation_linuxfoundation-lfcommunity-linuxmanpages-activity-7419380461648490496-TTAU">Linux Man - Pages Project Celebrates 2 Years of Support | LinkedIn</a></li>
<li><a href="https://kingliber.com/securing-the-bedrock-of-open-source-linux-foundation-and-tech-giants-renew-vital-funding-for-linux-man-pages-project/">Securing the Bedrock of Open Source: Linux Foundation and Tech...</a></li>

</ul>
</details>

**标签**: `#open source`, `#Linux`, `#documentation`, `#software maintenance`, `#funding`

---

<a id="item-tech-news-3"></a>
### [OpenSSH 10.7 发布：修复数量空前，回应经典密码学不确定性](https://www.openssh.org/releasenotes.html) ⭐️ 8.0/10

OpenSSH 10.7 已发布。项目称，从 10.6 到 10.7 的 2.5 个月里提交的改动数量超过 2025 年全年，并包含数量空前的缺陷修复，其中部分具有安全影响。该版本也被定位为项目应对经典密码学不确定性的初步回应，尤其涉及有限域密码学和 256 位素数域椭圆曲线密码学。

hackernews · hellcow · 12月28日 13:41 · [社区讨论](https://news.ycombinator.com/item?id=51087429)

**「背景」** OpenSSH 10.7 紧接 10.6 版本，间隔约 2.5 个月。Phoronix 报道称，这一版本发布前出现了与 AI 相关的安全漏洞报告激增。LWN 的记录显示，该版本于 2026 年 12 月 28 日发布。

**「影响」** 对运维方而言，10.7 修复了客户端、服务端和文件传输工具中的一批安全缺陷，因此应尽快评估升级；同时 ssh-keygen 的默认密钥类型改为 P-384，并新增一种后量子签名类型，生成新密钥的团队需要检查这些变化对现有认证配置和密钥流程的影响。Phoronix 还指出，近期安全漏洞报告激增预计会促使 OpenSSH 在短期内更频繁地发布版本。

**「社区讨论」** 评论者欢迎在 SSH 层移除压缩，认为这更符合关注点分离，也能减少密码学风险；同时有人担心升级传播缓慢，因为客户端和服务端都需要更新。另有评论追问，若转回 ECDSA，是否需要再次防范 nonce 复用，以及是否应提供虚拟机随机源等运维指引。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://lwn.net/Articles/1116736/">OpenSSH 10 . 7 released [LWN.net]</a></li>
<li><a href="https://www.phoronix.com/news/OpenSSH-10.7-Released">OpenSSH 10 . 7 Released , More Frequent Releases ... - Phoronix</a></li>
<li><a href="https://www.phoronix.com/news/OpenSSH-10.7-Released">OpenSSH 10.7 Released, More Frequent Releases ... - Phoronix</a></li>
<li><a href="https://vinish.dev/openssh-10-7-released-post-quantum-p384">OpenSSH 10.7 Released With P-384 Default Keys and Many ...</a></li>

</ul>
</details>

**标签**: `#OpenSSH`, `#security`, `#cryptography`, `#post-quantum`, `#open source`

---

<a id="item-tech-news-4"></a>
### [Claude Desktop 被指内置加密模块 Umber Finch](https://twitter.com/addyosmani/status/2137276318526148657) ⭐️ 8.0/10

Hacker News 上的一则帖子声称 Anthropic 工程师确认 Claude Desktop 内置“木马”，讨论焦点是应用附带的 255 KB 加密二进制 resources/umber-finch.bin：本地没有解密密钥，服务端启用后通过 /device\_check\_token 下发密钥，随后将加密报告回传 Anthropic，使网络抓包也无法查看内容。相关说法主要来自帖子和评论，尚无公开可独立核验的完整分析，因此“木马”定性仍有争议；直接受影响的是使用 Claude Desktop 且需要审计其网络行为的用户。

hackernews · stefan\_ · 12月28日 02:32 · [社区讨论](https://news.ycombinator.com/item?id=51080837)

**「背景」** 外部报道称，一名开发者在逆向 Claude Desktop 时发现约 256 KB 的加密二进制“Umber Finch”，其行为是等待指令、扫描设备并向 Anthropic 回传报告。随后有报道指出 Anthropic 已禁用该组件，并在 Windows 和 macOS 版 20.3155.2 中移除 umber-finch.bin 及相关代码；Addy Osmani 称这是一项用于识别账户农场和转售者的测试，但公司未说明实际收集了哪些数据。

**「影响」** Anthropic 在官方说明中称，其反蒸馏防御已将蒸馏率降低 90% 以上；在此背景下，处理高敏感数据的组织需要把无法本地审计、依赖服务端下发密钥的客户端组件纳入供应链风险评估，而不能只依赖网络抓包确认其行为。

**「社区讨论」** 评论者 tekacs 认为，无论回传数据是否恶意，以无本地密钥的加密二进制加服务端门控方式交付都是不可接受的供应链做法；AlexErrant 质疑 Anthropic 以“好人”立场要求用户信任不可检查的代码，nperez 则表示在高敏感数据场景下已难以信任该公司。Humans 进一步把风险扩大到 Claude Code 等可执行工具调用的代理，认为第三方推理提供方一旦被攻破，本机 shell 权限会放大后果。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://cybernews.com/security/anthropic-claude-desktop-umber-finch-tracking/">Claude Desktop device-scanning module sparks spyware claims ...</a></li>
<li><a href="https://tech.yahoo.com/ai/claude/articles/anthropic-disables-hidden-claude-desktop-150500060.html">Anthropic disables hidden Claude Desktop device-inspection ...</a></li>
<li><a href="https://gizmodo.com/anthropic-pulls-hidden-spyware-module-from-claude-desktop-after-backlash-2000857174">Anthropic Pulls Hidden Spyware-Like Module From Claude ...</a></li>
<li><a href="https://www.anthropic.com/news/distillation-defenses">Strengthening our defenses against distillation attacks \ Anthropic</a></li>

</ul>
</details>

**标签**: `#AI security`, `#Anthropic`, `#privacy`, `#supply-chain trust`, `#anti-distillation`

---

<a id="item-tech-news-5"></a>
### [CCC 演讲：Starlink 用户终端攻破与厂商快速修补](https://events.ccc.de/congress/2026/hub/en/event/40c3-3336-a-spacex-odyssey-hacking-the-starlink-user-terminal/) ⭐️ 8.0/10

在 2026 年混沌通信大会上，一场演讲展示了对 Starlink 用户终端的安全研究，内容涉及攻破这一嵌入式设备。讨论区称 SpaceX 在收到报告当天修复了相关 TFTP 守护进程并进一步加固软件栈，但所给材料主要是演讲与录像链接，未提供受影响固件版本、漏洞编号或技术细节。

hackernews · ersinesen · 12月28日 13:07 · [社区讨论](https://news.ycombinator.com/item?id=51086990)

**「背景」** 大会页面介绍，Starlink 为偏远地区提供低成本卫星互联网，而其在军事冲突中的使用增加，使用户终端成为高级威胁行为体的目标。维也纳工业大学（TU Wien）的学生找到了攻破该终端的方法，SpaceX 随后支付赏金并邀请他们到雷德蒙德展示研究。

**「影响」** 对终端所有者和安全团队而言，仅知道漏洞已“当天修复”并不足以判断设备是否安全：材料没有给出受影响或修复后的固件版本，实际核查需依赖厂商公告或后续技术披露来确认终端运行的是已修补版本。

**「社区讨论」** 有评论称赞 SpaceX 当天修复 TFTP 守护进程、支付 10 万美元赏金、邀请两名学生到雷德蒙德，并以 PAC、MDWE 和 seccomp 加固其余软件栈，认为多数 IoT 和路由器厂商往往数月不回复；另有评论者质疑为何向 SpaceX 而非乌克兰方面披露，但未展开论证。这些说法来自讨论区转述，所给材料未独立验证。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://events.ccc.de/congress/2026/hub/en/event/40c3-3336-a-spacex-odyssey-hacking-the-starlink-user-terminal/">[40c3] A SpaceX Odyssey: Hacking the Starlink User Terminal</a></li>
<li><a href="https://informatics.tuwien.ac.at/news/3301">Starlink hacked: TU Wien Students take control of the ...</a></li>

</ul>
</details>

**标签**: `#security research`, `#Starlink`, `#embedded systems`, `#vulnerability disclosure`, `#hardware hacking`

---

<a id="item-tech-news-6"></a>
### [中国首部人工智能法草案提请全国人大常委会初次审议](https://www.news.cn/politics/20261228/cecb266678354c819fd48d442d3c0a62/c.html) ⭐️ 8.0/10

12 月 28 日，《中华人民共和国人工智能法（草案）》提请十四届全国人大常委会第二十六次会议初次审议，草案共 6 章 81 条，是中国首部人工智能法。草案从人工智能发展、治理和国际合作等方面作出规定，并为各行业应用发展预留制度空间。草案明确统筹发展和安全，要求建立人工智能协调机制、覆盖全生命周期的安全风险防治体系，以及分级分类治理机制和动态适应的监管体系，并对不履行安全义务、导致安全风险或严重后果等行为明确法律责任。草案目前仅处于初次审议阶段，尚未通过或生效。

telegram · zaihuapd · 12月28日 08:18

**「背景」** 上述报道显示，草案被定位为中国人工智能领域的基础性、综合性立法，立足人工智能发展形势、国内治理需求和全球治理能力建设，强调自主创新、应用牵引、生态协同、开放共赢。初次审议只是立法程序的开始，草案还须经全国人大常委会后续审议和表决才可能正式生效。

**「影响」** 如果草案最终获得通过，企业及开发者就需要按照分级分类治理和全生命周期安全风险防治的要求履行安全义务，不履行安全义务、导致安全风险或严重后果的，将承担法律责任；同时，草案为各行业应用发展预留制度空间，具体合规要求仍取决于最终条文和后续配套规则。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://news.cctv.cn/2026/12/28/ARTIHRWoQyO0oz5pe6TTRxUA261228.shtml">人工智能法草案提请全国人大常委会会议初次审议</a></li>
<li><a href="https://www.eol.cn/tech/dongtai/202612/t20261228_2811341.shtml">《中华人民共和国人工智能法(草案)》，提请全国人大常委会会议初次审...</a></li>

</ul>
</details>

**标签**: `#AI regulation`, `#China`, `#AI policy`, `#legislation`, `#AI governance`

---

<a id="item-tech-news-7"></a>
### [FastAPI 官方支持 MCP，基于 FastMCP](https://fastapi.tiangolo.com/tutorial/mcp/) ⭐️ 7.0/10

FastAPI 现已提供官方 MCP 支持，底层由 FastMCP 实现，官方教程给出了将 FastAPI 应用中的功能暴露为 MCP 工具的方式。文档同时提醒，FastAPI 依赖（包括全局依赖）不会自动作用于 MCP 工具；仅为 REST 路由配置的鉴权，仍可能留下可被 MCP 客户端调用的工具。如果某个依赖参数只通过 FastAPI 的 Depends\(\) 声明，FastMCP 还可能把它暴露为 MCP 客户端可传入的参数，采用者需要另行限制和校验。

hackernews · tiangolo · 12月28日 12:43 · [社区讨论](https://news.ycombinator.com/item?id=51086720)

**「背景」** MCP（Model Context Protocol）用于让模型和代理调用外部数据与 API 工具；FastMCP 则把准确 schema、调用结果校验、传输兼容性以及认证和生命周期管理视为框架职责。在此之前，第三方项目 fastapi\_mcp 已尝试把 FastAPI 应用直接扩展为 MCP 服务，并保留对 FastAPI Depends\(\) 鉴权的支持；FastAPI 此次则将 FastMCP 纳入官方支持路径。

**「影响」** 对准备复用现有 FastAPI 应用来暴露 MCP 工具的团队来说，REST 路由上的鉴权和全局依赖不能被视为 MCP 工具的保护边界，需要按 MCP 的授权流程单独实现，并在工具层校验调用者身份与参数。工具定义中也不应把当前用户等敏感信息通过 Depends\(\) 暴露为可由客户端填写的参数。

**「社区讨论」** 有评论者警告，这一差异很容易让开发者误把 REST 鉴权当成 MCP 鉴权；bognition 则报告，此次发布只是把 FastMCP 依赖打包进 FastAPI，已同时使用两者的用户无需改动，除非希望由 FastAPI 管控版本。rohinbharg 主张代理不应持有长期令牌，而应通过令牌交换获得短期、范围受限的凭据；bsenftner 则更希望浏览器端的 WebMCP 兴起，认为它已包含安全机制，而 MCP 本身没有。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://github.com/tadata-org/fastapi_mcp">GitHub - tadata-org/fastapi_mcp: Expose your FastAPI ...</a></li>
<li><a href="https://gofastmcp.com/docs/getting-started/welcome">FastMCP: The Framework for MCP - FastMCP</a></li>
<li><a href="https://modelcontextprotocol.io/docs/2026-07-28/tutorials/security/security_best_practices">Security Best Practices - Model Context Protocol</a></li>

</ul>
</details>

**标签**: `#FastAPI`, `#MCP`, `#Python`, `#API security`, `#web frameworks`

---

<a id="item-tech-news-8"></a>
### [特朗普拒签但不否决芯片出口管制法案，法案将自动生效](https://apnews.com/article/trump-china-chips-nvidia-controls-c71d4ef00d5decd2a4ab04734edd265d) ⭐️ 7.0/10

特朗普表示不会签署《2026 年出口管制现代化法案》，但也不会行使否决权；按报道，该法案将于 2027 年 1 月 1 日自动生效。法案把 AI 芯片的总处理性能（TPP）、DRAM 带宽等门槛写入联邦法律，明确禁止英伟达 Blackwell 级别等顶级芯片对华出口，使未来放松管制须经国会修法。它还要求受控芯片配备位置验证等机制，要求商务部在 60 天内就对华远程云算力租赁出台许可规则，并取消代工通用许可、要求逐笔申请，且同型号受控芯片对华及澳门累计出货不得超过美国境内交付量的 50%。此外，法案要求盟友在 150 天内（最多延长 90 天）对齐管制，将 ASML、东京威力科创等关键设备的维护服务纳入许可，并把模型蒸馏及规避访问控制行为列入打击范围，民事罚款上限从 30 万美元提高到 120 万美元或交易额的 4 倍。

telegram · zaihuapd · 12月28日 01:01

**「背景」** 此前美国对华 AI 芯片限制主要依赖商务部行政规则，总统或行政部门拥有较大裁量权。该法案将具体芯片性能门槛和全链条限制写入联邦法律，意味着放宽管制须由国会修法。

**「影响」** 对英伟达等芯片厂商和云服务商而言，向中国及澳门交付受控 AI 芯片将面临逐笔许可与 50%出货上限，远程算力租赁也需许可；使用 ASML、东京威力科创设备的晶圆厂则须为已售设备的维护和技术服务申请许可，盟友若不按期对齐，美国还可能扩大域外管辖。

**标签**: `#export controls`, `#semiconductors`, `#AI chips`, `#US-China tech policy`, `#Nvidia`

---

<a id="item-tech-news-9"></a>
### [Claude 桌面版 Umber Finch 检查模块曝光后关闭](https://x.com/WildVariable01/status/2137028909870858703) ⭐️ 7.0/10

Anthropic 已关闭 Claude Desktop 中被曝内置的 Umber Finch 设备检查模块；此前有帖文称，该模块在 Windows 版离线测试中执行 153 次系统查询并生成 136 字段报告。报告覆盖系统语言与时区、设备唯一标识、硬件信息、代理与监听端口、键鼠操作、安全启动与 TPM 状态、虚拟机特征等，还会检测 7890 端口以判断是否使用 Clash 等代理内核。帖文称 Claude Code 命令行版另有采集逻辑，包含账号 ID、工作目录和 Git 分支等信息。Anthropic 承认该测试用于识别账号农场及转售 Claude 访问权限者、未读取聊天内容，并称若未来纳入防滥用机制将另行说明工作方式。

telegram · zaihuapd · 12月28日 03:28

**「背景」** 设备指纹是账号风控的常见手段，通常通过硬件标识、系统配置、代理端口和虚拟机特征来识别批量注册或转售访问。此次风波的关键在于，相关检查被指集成在 Claude Desktop 中且未向用户披露；Tom&\#x27;s Hardware 与 Android Authority 的跟进报道也确认了 136 字段报告及其覆盖范围。

**「影响」** 对使用 Claude Code 的开发者而言，采集范围不只在桌面版：据帖文，命令行版另有账号 ID、工作目录和 Git 分支等采集逻辑，项目路径与仓库元数据因此属于采集范围；Anthropic 的回应未具体说明这部分逻辑是否同步停用。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.tomshardware.com/tech-industry/artificial-intelligence/anthropic-disables-hidden-claude-desktop-device-inspection-test-following-spyware-accusations-umber-finch-component-could-tally-keypresses-check-open-ports-and-scan-hardware-to-detect-misuse">Anthropic disables hidden Claude Desktop device - inspection test...</a></li>
<li><a href="https://www.androidauthority.com/claude-desktop-hidden-device-scanner-removed-3750308/">Anthropic removes hidden device scanner from Claude</a></li>

</ul>
</details>

**标签**: `#privacy`, `#Claude Desktop`, `#device fingerprinting`, `#anti-abuse detection`, `#AI tooling`

---

<a id="item-tech-news-10"></a>
### [中国发现针对 Windows AI 开发环境的窃密挖矿木马](https://www.chinanews.com.cn/gn/2026/12-28/10755870.shtml) ⭐️ 7.0/10

中国国家计算机病毒应急处理中心等机构近日通报，境内发现一款针对 Windows 平台人工智能开发环境的木马病毒。该病毒伪装成 Windows 系统服务，通过延时休眠、反调试等手段规避检测，可长期驻留后台并调用 CPU、GPU 算力运行 7 款挖矿程序、挖掘 30 余个币种。它还会窃取 Claude Code、Cursor IDE 等 AI 编程助手，Telegram、Discord 等即时通信软件以及 18 款浏览器中保存的登录凭据。现有披露未包含受影响范围、样本指标或处置建议。

telegram · zaihuapd · 12月28日 06:00

**「背景」** Claude Code 是可在终端、IDE 或浏览器中使用的智能体编程工具，用户需登录账号后使用；Cursor 则是面向软件开发者的 AI 编程代理。这些工具以及浏览器、即时通信软件会在本机保存登录会话或凭据，因此成为此次木马窃取的目标。

**「影响」** 对在 Windows 上使用 Claude Code、Cursor，或将登录信息保存在 Telegram、Discord 及浏览器中的开发者，相关凭据可能已经泄露，应按账号失陷处理并及时更换密码、撤销现有会话。后台挖矿还会持续占用 CPU 和 GPU 算力，导致设备负载升高、正常开发任务变慢。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://claude.ai/">Sign in or create an account | Claude .ai</a></li>
<li><a href="https://cursor.com/">AI Coding Agent for Building Ambitious Software | Cursor</a></li>

</ul>
</details>

**标签**: `#AI security`, `#malware`, `#credential theft`, `#cryptomining`, `#developer tools`

---

<a id="item-tech-news-11"></a>
### [Cacti 曝严重漏洞：特定 nginx 配置可免登录建管理员](https://thehackernews.com/2026/12/critical-cacti-flaw-lets-attackers.html) ⭐️ 7.0/10

Cacti 网络监控工具被披露存在严重漏洞：当 nginx 未先检查目标文件是否存在就把请求交给 PHP-FPM 时，攻击者无需登录即可创建永久管理员账户。受影响版本为 1.2.0 至 1.2.31，CVSS 评分为 9.8；目前尚无修复版本，概念验证代码已公开，该漏洞以 GHSA-qpc4-4j9q-wc9g 跟踪。研究人员已在实验室复现，并给出三种可阻止攻击的配置；目前没有确认的实际攻击，也尚未分配 CVE 编号。建议限制访问、为 PHP 位置增加文件存在检查或设置 cgi.fix\_pathinfo=0，并审查现有账户与 SNMP 字符串。

telegram · zaihuapd · 12月28日 13:57

**「背景」** Cacti 是开源网络监控工具，常见部署组合是 nginx 加 PHP-FPM；安全报道指出，本次绕过成立的前提是 nginx 在转交请求时未先确认所请求的 PHP 文件存在。

**「影响与处置」** 对仍运行 Cacti 1.2.0 至 1.2.31 且采用上述 nginx 配置的组织，直接风险是未认证者可能留下长期有效的管理员账户，因此公告建议限制访问、在 PHP 位置增加文件存在检查或设置 cgi.fix\_pathinfo=0，并审查现有账户与 SNMP 字符串。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://thehackernews.com/2026/12/critical-cacti-flaw-lets-attackers.html">Critical Cacti Flaw Lets Attackers Create Admin Accounts Without...</a></li>

</ul>
</details>

**标签**: `#security vulnerability`, `#Cacti`, `#nginx`, `#PHP-FPM`, `#open source monitoring`

---

## 科技博客

<a id="item-tech-blog-1"></a>
### [MAGI-2 在 vLLM-Omni 上的首日支持](https://vllm.ai/blog/2026-12-29-magi2-day0) ⭐️ 8.0/10

rss · vLLM Blog · 12月29日 00:00

**「背景」** vLLM-Omni 为 Sand.ai 的 MAGI-2 提供首日支持。这个 482.26B 参数的扩散 Transformer 同时生成视频和立体声，其中 463.86B 是路由专家参数，长视频序列带来沉重的注意力与显存压力。

**「方案」** 作者按路由头切分 36 个 MoE 层：八路 Ulysses 下每个 worker 持有两个路由头及各自的 512 个专家，在专家选择前做 all-to-all，使每 token 每头每方向只传一个 512 维向量，再由 FlashInfer 分组执行 top-8。将路由专家从 BF16 换为 NVFP4 后，最高峰值显存从 173.42 GiB 降至 89.41 GiB（48.4%），耗时仅从 113.36 秒变为 111.58 秒；作者强调各配置只计时一次，不能保证这 1.78 秒加速可复现，RGB 平均绝对误差也从 1.44 升到 7.23。面对每头 51.4B 的视频 token 对，Sol-Attn 用块摘要近似部分交互、保留音频/文本/参考块稠密，算子级加速 1.90×–3.55×；但 H100 上更快的注意力压缩了预取窗口，四秒请求有 6.25% 的预取未及时完成，作者展示了用驻留层与流式层交错的 DLO 隐藏传输。B200 上驻留层从 8 增至 22 使每步权重流量减少 43.6%，单步仅快 0.9%，初始拷贝反增 608.7 ms；优化构建在八卡和四卡上分别降低中位延迟 8.0% 和 19.8%，但解码布局与权重放置随卡数变化，不能单独归因于 GPU 翻倍。

**「启示」** 作者的经验表明，服务超大 MoE 扩散模型需要让专家并行、低精度、稀疏注意力和权重预取协同，而非只追求单点加速：注意力越快，传输越可能成为下一处瓶颈。鉴于多项测量仍属单次、未隔离变量或未评估音频质量，这些收益更适合看作初步工程信号。

**标签**: `#MoE diffusion models`, `#expert parallelism`, `#quantization`, `#inference offloading`, `#vLLM-Omni`

---

<a id="item-tech-blog-2"></a>
### [vLLM Ascend 插件架构：从厂商分支到原生插件](https://vllm.ai/blog/2026-12-28-vllm-ascend-hardware-plugin) ⭐️ 8.0/10

rss · vLLM Blog · 12月28日 00:00

**「背景」** 2025 年 5 月，vllm-ascend 已证明纯外置 Python 插件能够启动 vLLM，但团队列出四项待解问题：V1 引擎与多模态成熟、更深的算子/调度/图模式钩子、不牺牲标准体验的原生性能，以及跟上上游快速迭代的稳定性。

**「方案」** vLLM 核心保留 API 服务、调度器、KV 协调器和共享模型库，Ascend 运行时通过 entry\_points 动态加载：platform\_plugins 延迟平台发现，避免在 API 进程创建 NPU 上下文；general\_plugins 则在各工作子进程注册连接器、加载器和 Day-0 模型。为不复制上游模型或分支 runner，团队把扩展点下探到算子、复合层、Triton 核、KV 缓存与静态图回放：@CustomOp.register\_oot 在构造时替换类并重排 FRACTAL\_NZ 权重，PluggableLayer 让 MLA 等整块模块把未拆分张量交给融合核，Triton Dispatcher 按对象身份重绑 gumbel\_sample 等非模块核；KV 缓存通过可插拔 dtype、KVCacheSpec 与配置构建器描述异构页布局和放置。Day-0 前沿模型经 ModelRegistry 外置注册，临时补丁按加载时机归类并记录退役计划；上游 PR 上的静态 AST 接口检查和针对固定版本与 main 的双基线 CI 防止漂移。作者称下一步是在 Model Runner V2 用“数据就绪与同步时机”契约替代易漂移的位置回调或独立分支。

**「启示」** 这套实践表明，硬件后端应把钩子放在仍能获得完整输入的最窄边界，并以治理和双基线 CI 支撑外置插件快速交付、逐步上游化；真正困难的是把数据就绪与同步契约表达清楚。

**标签**: `#vLLM`, `#hardware plugins`, `#Ascend NPU`, `#inference infrastructure`, `#KV cache`

---

## 财经新闻

<a id="item-finance-news-1"></a>
### [巴西财政部预计卢拉第四任期结束时公共债务达 GDP 的 92%](https://www.bloomberg.com/news/articles/2026-12-28/brazil-treasury-projects-rising-gross-debt-in-lula-s-fourth-term) ⭐️ 7.0/10

巴西财政部预计，即使政府实现财政目标，到卢拉第四个总统任期结束时，公共债务总额仍将升至国内生产总值（GDP）的 92%。这凸显出新任财政部长面临的财政挑战。

rss · Bloomberg Markets · 12月28日 20:21

**「背景」** 公共债务占 GDP 的比率用于衡量政府债务相对经济规模，是评估偿债能力的关键指标；据 Trading Economics 数据，巴西 2025 年政府债务占 GDP 的 78.64%。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://tradingeconomics.com/brazil/government-debt-to-gdp">Brazil Government Gross Debt to GDP - TRADING ECONOMICS</a></li>

</ul>
</details>

**标签**: `#Brazil`, `#public debt`, `#fiscal policy`, `#sovereign debt`, `#GDP`

---

<a id="item-finance-news-2"></a>
### [美国市政债市创 1981 年以来最差 12 月表现，投资者撤出现金](https://www.bloomberg.com/news/articles/2026-12-28/worst-december-since-1981-hits-munis-as-investors-yank-cash) ⭐️ 7.0/10

据彭博报道，规模 4.6 万亿美元的美国市政债券市场正经历 1981 年以来表现最差的 12 月，投资者纷纷撤出现金。

rss · Bloomberg Markets · 12月28日 18:13

**「背景」** 彭博称，市政债指数今年 12 月的回报为 1981 年以来最差，投资者卖出已下跌的债券，以抵消其他持仓的资本利得；此外，市政债发行速度创纪录，以及美联储在通胀顽固时的鹰派态度，此前已对整个固定收益市场构成压力。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.bloomberg.com/news/articles/2026-12-28/worst-december-since-1981-hits-munis-as-investors-yank-cash">Worst December Since 1981 Hits Munis as Investors Yank Cash</a></li>
<li><a href="https://news.bloomberglaw.com/capital-markets/worst-december-since-1981-hits-munis-as-investors-yank-cash">Muni Losses Mark Worst December Since ‘81 as Investors Yank Cash</a></li>

</ul>
</details>

**标签**: `#municipal bonds`, `#fixed income`, `#market selloff`, `#investor outflows`, `#US markets`

---

<a id="item-finance-news-3"></a>
### [金价较 1 月高点跌逾三分之一，印度千亿美元黄金抵押贷款市场承压](https://36kr.com/newsflashes/4131838888126213?f=rss) ⭐️ 7.0/10

据《金融时报》报道，金价较今年 1 月的历史高点下跌逾三分之一，重创印度规模达 1000 亿美元的黄金抵押贷款市场，数百万借款人面临追加保证金压力。

rss · 36氪 · 12月28日 12:18

**「背景」** 黄金抵押贷款是印度信贷增长的最大引擎，借款人用黄金作抵押获得贷款；当金价下跌导致抵押品估值缩水时，借款人通常需要补足资金或偿还部分本金。

**「影响」** 对借款人而言，这意味着需要额外筹措现金或提前偿还部分贷款；贷款机构则担心印度消费者债务负担因此进一步加重。

**标签**: `#印度`, `#黄金抵押贷款`, `#金价波动`, `#消费信贷`, `#金融稳定`

---
{% endraw %}
