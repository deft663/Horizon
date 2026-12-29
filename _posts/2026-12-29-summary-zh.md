---
layout: default
title: "Horizon Summary: 2026-12-29 (ZH)"
date: 2026-12-29
lang: zh
---

{% raw %}
> 从 95 条内容中筛选出 15 条重要资讯。

---

**科技新闻**
1. [存在 26 年的 glibc 本地提权漏洞可无密码获 root](#item-tech-news-1) ⭐️ 8.0/10
2. [谷歌披露员工凭据被用于外泄两款 Gemini 4 模型代码](#item-tech-news-2) ⭐️ 8.0/10
3. [美团 LongCat 负责人谈五万卡训练万亿模型](#item-tech-news-3) ⭐️ 7.0/10

**科技博客**
1. [MAGI-2 在 vLLM-Omni 的 Day-0 支持](#item-tech-blog-1) ⭐️ 8.0/10
2. [MiniCPM-o 5.5 的全双工工具调用](#item-tech-blog-2) ⭐️ 8.0/10
3. [vime v0.4.0：RL 训练的效率与可靠性更新](#item-tech-blog-3) ⭐️ 7.0/10
4. [vLLM-Omni 图像与视频生成登陆 Cloud TPU](#item-tech-blog-4) ⭐️ 4.0/10

**财经新闻**
1. [两部门公布 2027 年新能源乘用车、皮卡补贴细则](#item-finance-news-1) ⭐️ 8.0/10
2. [六部门印发城市基础设施建设“十五五”规划，提出每万人 5G 基站 50 座以上等目标](#item-finance-news-2) ⭐️ 8.0/10
3. [FBI 据称调查谷歌 AI 模型代码被盗事件](#item-finance-news-3) ⭐️ 7.0/10
4. [国资委推动央企用好回购增持贷款，2027 年设备更新与以旧换新政策发布](#item-finance-news-4) ⭐️ 7.0/10
5. [TCL 中环子公司拟 82 亿元在合肥投建 12 英寸半导体大硅片项目](#item-finance-news-5) ⭐️ 7.0/10
6. [永泰能源收盘 0.95 元 首次跌破 1 元 面临面值退市风险](#item-finance-news-6) ⭐️ 7.0/10
7. [方源资本收购 M Stand 60%股权，估值约 25 亿元](#item-finance-news-7) ⭐️ 7.0/10
8. [力勤资源拟以 8.31 亿美元收购坦桑尼亚镍矿公司 84%股权](#item-finance-news-8) ⭐️ 7.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [存在 26 年的 glibc 本地提权漏洞可无密码获 root](https://wakefield.co/research/glibc-local-privilege-escalation) ⭐️ 8.0/10

一篇研究文章声称，一个存在 26 年的 glibc 本地提权漏洞可在无需密码的情况下取得 root 权限。文章重点涉及特权环境变量黑名单的遗漏、字符集名称处理以及通过未知选项夹带字节等技术环节，并引发了关于字符串操作风险的讨论。

hackernews · MrFinch · 12月29日 20:01 · [社区讨论](https://news.ycombinator.com/item?id=51109070)

**「背景」** 该漏洞被追踪为 CVE-2026-136270，CVSS 评分为 7.8，影响 glibc 2.2 至 2.44；报告称 Debian、Ubuntu、RHEL、Fedora 和 Amazon 等平台会受影响。glibc 是大多数 Linux 用户态程序依赖的 C 库，而 setuid 程序在高权限下运行时依赖对环境变量的清洗来阻止低权限用户注入配置。

**「影响」** 由于利用要求攻击者已拥有低权限本地账户，远程攻击者不能直接利用该漏洞；Ubuntu、Debian 等受影响系统上的风险主要是本地用户提权，管理员应把可登录的普通本地账户视为风险前提，并审查 setuid 程序的暴露面。

**「社区讨论」** 评论者 BoppreH 认为根因是过度使用字符串操作，并列举了特权变量黑名单漏掉 OUTPUT\_CHARSET、字符集名称可携带可编程替换规则以及未知选项被忽略等问题；tux1968 则指出文章没有提供 exploit.py，无法直接测试漏洞是否可用。

<details><summary>参考链接</summary>
<ul>
<li>26-Year-Old glibc Flaw Could Let Local Attackers Escalate Privileges on Ubuntu and Debian</li>
<li>CVE-2026-136270 lets any local user get root through glibc&#x27;s OUTPUT_CHARSET | LavX News</li>
<li>CVE-2026-136270: glibc Privilege Escalation via Unsanitized OUTPUT_CHARSET Variable</li>
<li>CVE-2026-136270: 26-Year-Old glibc Flaw Enables Local Privilege Escalation on Ubuntu &amp; Debian - Aviatrix</li>

</ul>
</details>

**标签**: `#glibc`, `#security vulnerability`, `#privilege escalation`, `#Linux`, `#open source`

---

<a id="item-tech-news-2"></a>
### [谷歌披露员工凭据被用于外泄两款 Gemini 4 模型代码](https://blog.google/innovation-and-ai/technology/safety-security/unauthorized-exfiltration-testing-environment/) ⭐️ 8.0/10

谷歌确认，12 月 24 日至 25 日其托管 Gemini 模型的独立云测试环境遭入侵，攻击者利用与员工凭据相关的漏洞，取得了两款已广泛提供的模型 Gemini 4 Hydrogen 和 Gemini 4 Carbon 的代码副本。谷歌安全团队已阻断攻击者对测试环境的访问，并表示没有迹象显示模型被篡改、存在内部人员参与，客户、用户及训练数据未遭未授权访问，未发布的下一代模型也未受影响。谷歌正配合执法部门调查；财联社报道称，FBI 已介入，Alphabet 向美国 SEC 提交了将此次攻击定性为重大事件的监管文件。

hackernews · acossta · 12月29日 14:16 · [社区讨论](https://news.ycombinator.com/item?id=51104011)

**「背景」** AI 模型的测试环境通常存放训练或推理代码、配置与访问凭证，并与生产系统及用户数据隔离；一旦员工凭据泄露，外部边界之外的访问就可能成为接触模型相关资产的入口。谷歌博客及多家媒体报道显示，此次事件针对这类独立云测试环境，涉及 Gemini 4 Hydrogen 与 Gemini 4 Carbon 的代码副本。

**「影响」** 对使用 Gemini 4 Hydrogen 和 Gemini 4 Carbon 的客户，谷歌的说明是客户与用户数据未受影响、模型也未被篡改，披露中未显示需要改变兼容性或使用方式；风险点在于测试环境：员工凭据一旦泄露，隔离环境仍可能成为接触模型相关代码的入口，企业需要把凭据、访问权限和监控纳入同一套控制。

**「社区讨论」** 有评论者认为，谷歌将事件描述为外泄“代码”、又称未发现访问“其他模型”，措辞让人难以判断究竟涉及推理代码、模型权重还是对模型的实际访问；也有人质疑，在零信任和硬件安全密钥等措施下，员工凭据为何仍能成为突破口。还有评论把此事放在前沿实验室收紧访问与开放权重模型被指蒸馏的争论中。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://blog.google/innovation-and-ai/technology/safety-security/unauthorized-exfiltration-testing-environment/">Unauthorized exfiltration from a testing environment</a></li>
<li><a href="https://thehackernews.com/2026/12/google-confirms-hackers-stole-gemini-4.html">Google Confirms Hackers Stole Gemini 4 AI Model Code in...</a></li>

</ul>
</details>

**标签**: `#security-incident`, `#ai-security`, `#data-exfiltration`, `#google`, `#model-ip`

---

<a id="item-tech-news-3"></a>
### [美团 LongCat 负责人谈五万卡训练万亿模型](https://36kr.com/p/4133201263732232?f=rss) ⭐️ 7.0/10

美团 LongCat 大模型负责人蔡勋梁在 12 月 29 日刊出的专访中回顾，公司自 2023 年起决定用国产 AI 芯片训练大模型，为的是在海外高端 GPU 供应受限时，保留扩大训练规模的确定性。按照他的说法，团队在 2024 年 2 月首次用国产卡跑完一轮较长训练，七个月后用 1.6 万张国产卡训出 450B MoE 模型；2026 年 6 月，又在由 5 万张国产卡组成的集群上完成 1.6T 参数 LongCat-2.0 的预训练和后训练，称有效训练时长占比超过 90%，11 月的 LongCat-2.5 也全程使用国产算力。代价主要在前期：同一个算子原本在成熟平台可能只需一两周，早期在国产卡上却要花一个多月；2024 年底试训 2.7T 模型时，训练还一度崩溃，团队随后补齐了故障监测与恢复工具。上述进度和效率数字均来自美团一方的说法，专访未提供可独立复核的基准结果。

rss · 36氪 · 12月29日 11:24

**「背景」** 在 ChatGPT 出现前，美团已做过几十亿到百亿参数级别的模型训练，并跟进过 GPT、GPT-2、GPT-3；2023 年立项做大模型时，LongCat 团队的第一个目标就是训练千亿参数模型。文中引述的媒体报道显示，国内首个国产万卡集群直到 2023 年 10 月才跑通，这意味着早期用国产卡训练时，还要同时应对大规模组网、卡间通信和稳定性方面的挑战。

**「影响」** 对考虑迁移到国产算力的团队，蔡勋梁称，软件栈成熟度和 AI coding 已把算子适配工作从“一人周”级降到“一人天”级；但换卡后仍须用原有实验结果做对照验证，并针对芯片特点设计模型结构。因此虽然迁移门槛下降，验证和联合调优仍是主要工作量。

**标签**: `#国产AI芯片`, `#大模型训练`, `#美团LongCat`, `#AI基础设施`, `#算力集群`

---

## 科技博客

<a id="item-tech-blog-1"></a>
### [MAGI-2 在 vLLM-Omni 的 Day-0 支持](https://vllm.ai/blog/2026-12-29-magi2-day0) ⭐️ 8.0/10

rss · vLLM Blog · 12月29日 00:00

**「背景」** Sand.ai 的 MAGI-2 是 482B 参数的 MoE 扩散 Transformer，可联合生成视频和立体声音频，其中 463.86B 参数为路由专家；vLLM-Omni 需解决其多 GPU 专家切分、显存与注意力开销。

**「方案」** 作者按路由头切分专家：每层 16 个头各从 256 个专家中选 8 个，八卡 Ulysses 下每卡持有两个头及其 512 个专家；序列经 all-to-all 送到专家所在卡，本地路由求和后返回归约，使每 token 每头每次交换只传一个 512 维向量。配合 FlashInfer 分组内核，八张 B300 上同一 10 秒咖啡厅提示的最高单卡峰值显存从 BF16 的 173.42 GiB 降至 MXFP8 的 114.73 GiB 和 NVFP4 的 89.41 GiB，生成时间为 113.36、114.15 和 111.58 秒；但每种只计时一次，RGB 误差从 1.44 升至 2.37 和 7.23，音频与口型质量未评估。Sol-Attn 以 64 token 块估计稀疏性，并让含音频、文本或参考输入的块保持稠密；在 93,795 token 的合成输入上，其单算子相对 FlashAttention-2 在 RTX PRO 6000 和 RTX 5090 上约快 3.55 倍和 3.31 倍。作者同时提醒，单次计时、仅三步的层常驻剖析以及混杂布局变化的八卡/四卡对比，均不足以外推端到端收益。

**「启示」** 文章的结论是，按路由头放置专家并叠加专家量化与块稀疏注意力，可在不改动主干的情况下显著降低显存和通信成本，但精度损失与端到端收益仍需更严格的测量确认。

**标签**: `#MoE diffusion`, `#quantization`, `#inference optimization`, `#distributed inference`, `#vLLM-Omni`

---

<a id="item-tech-blog-2"></a>
### [MiniCPM-o 5.5 的全双工工具调用](https://vllm.ai/blog/2026-12-29-minicpm-o-5-5) ⭐️ 8.0/10

rss · vLLM Blog · 12月29日 00:00

**「背景」** 实时语音会话要求模型在持续听用户说话的同时决定是否开口、是否调用工具；如果客户端等到首段音频才检查工具调用，可能整段请求都已错过。

**「方案」** MiniCPM-o 5.5 的 OmniAgent-Flow 把每个输入单元的输出拆成 spoken 和 non-spoken 两个槽位：Thinker 先填语音槽（待合成文本或 Listen），再在非语音槽完成推理与工具调用，只有语音槽的文本和隐藏状态进入语音合成器。每秒 16 kHz 音频经流式 Whisper 编码与池化得到 10 个嵌入，720p 帧下采样为 66 个，连同标记共占 84 个位置；一次调用可跨多个单元，ToolStream 保留未完成片段，服务端校验参数后发布带 call\_id 的 function\_call，客户端以同一 ID 回传 function\_call\_output，并可在执行工具时继续推流。结果若赶不上当前单元，只能影响后续回复，不能改写已生成的语音；完整语音以 24 kHz PCM16 流式返回。作者给出 42.8% Action Pass@1 与 37.0% Task Pass@1，但注明为 OpenBMB 自报；本地部署需两张 80 GB H100 并显式选 TP2，默认切分在 GPU 0 上会超过 80 GB，且当时权重尚未发布。

**「启示」** 全双工工具调用的关键不只是让模型边听边算，而是把语音输出与工具调用分槽，并让调用生命周期与流式输入对齐；服务端需在音频持续输入时异步处理工具结果，并接受其结果只能作用于后续单元的时序约束。

**标签**: `#full-duplex audio`, `#tool calling`, `#vLLM-Omni`, `#MiniCPM-o`, `#model serving`

---

<a id="item-tech-blog-3"></a>
### [vime v0.4.0：RL 训练的效率与可靠性更新](https://vllm.ai/blog/2026-12-29-vime-v0-4-0) ⭐️ 7.0/10

rss · vLLM Blog · 12月29日 00:00

**「背景」** 异步 RL 训练中，rollout 生成需不断追赶策略权重；集群扩大后，单 worker 调度、全量权重同步和训练-rollout 不一致会成为瓶颈。

**「方案」** vime v0.4.0 把请求调度分散到 Ray 节点并由全局调度器组批，同时用 PipelineRL 在同步时暂停解码、保留 KV cache，避免中止请求和重算前缀；2×16 NPU 上的 GRPO 测试中，Qwen3.5-35B-A3B 每步 rollout 时间从 451.65 秒降至 383.24 秒，端到端吞吐提升 19.22%。权重侧接入 vLLM 原生 Weight Transfer，解耦协调与张量传输；稀疏 delta 同步先保存分片快照，再逐位比较并只发送变化值和索引，在 Qwen3-30B-A3B 上把更新负载从 56.87 GiB 降至 0.38 GiB，同步时间从 31.63 秒降至 12.58 秒（仅统计首次同步后的三次更新，未启用打包），且结果与全量 checkpoint 的 token 和 logprob 一致。在线投机解码让 DSpark/EAGLE3 草稿模型复用 Actor 资源训练并热发布，30 轮 GRPO 中 DSpark 把 rollout 加速 2.02×、整步加速 1.21×；冻结草稿对照显示在线更新的接受长度优势从 0.11 扩至 0.25 个 token。发布还加入权重校验、轨迹重放和故障恢复，并扩展 Ascend NPU 与 ROCm 支持。

**「启示」** 作者认为，让同步、调度和草稿模型更新在线增量演进，可在保持一致性的同时把 RL 训练扩展到多节点、多硬件；但报告中的性能数据均为作者自报，且未提供跨框架对比。

**标签**: `#RL training systems`, `#speculative decoding`, `#weight synchronization`, `#distributed training`, `#benchmarking`

---

<a id="item-tech-blog-4"></a>
### [vLLM-Omni 图像与视频生成登陆 Cloud TPU](https://vllm.ai/blog/2026-12-30-vllm-omni-torchtpu) ⭐️ 4.0/10

rss · vLLM Blog · 12月30日 00:00

**「背景」** vLLM-Omni 将 vLLM 扩展到文本、图像、视频和音频等多模态模型。Google 与 Inferact 团队此次发布其 Cloud TPU 后端，目标是在 TPU 上匹配 vLLM-Omni 的模型覆盖，并延续 2026 年 10 月推出的 vllm-torchtpu。

**「方案」** 首个版本以 vllm-omni-torchtpu 0.34.0 发布，面向 Cloud TPU v7x（Ironwood），使 vLLM-Omni 的流水线、调度器、模型运行器和 OpenAI 兼容 API 无需改动模型代码即可运行。它覆盖 FLUX、Qwen-Image、Wan 和 LTX-2 四类扩散模型，支持单机最多 8 颗 TPU 上的张量并行、CFG（无分类器引导）并行、Ulysses 序列并行和 Ring attention，但尚不支持多机服务。加速依赖默认的 Pallas flash attention（PyTorch SDPA 为回退）、面向 Wan 的融合 QK-norm/RoPE 内核，以及通过 VLLM\_OMNI\_COMPILE 为 FLUX、Qwen-Image、Wan 选择性启用 torch.compile，LTX-2 的编译支持仍在路线图中。作者提醒，TPU 会在首次遇到新分辨率、帧数或步数时重新编译，测量延迟前应先发送预热请求；CI 与夜间任务会用 diffusers 参考结果校验输出，后续计划包括多机服务、TPU v6e 配方、形状分桶、缓存、FP8 和语音模型。

**「启示」** 该发布为 vLLM-Omni 的扩散推理栈建立了可用的单机 TPU v7x 基础，并明确了内核、编译和并行配置的边界；多机扩展、更多模型与性能验证仍有待后续版本。

**标签**: `#TPU`, `#vLLM`, `#diffusion models`, `#model serving`, `#parallelism`

---

## 财经新闻

<a id="item-finance-news-1"></a>
### [两部门公布 2027 年新能源乘用车、皮卡补贴细则](https://api3.cls.cn/share/article/2576175?os=web&amp;sv=8.7.9&amp;app=) ⭐️ 8.0/10

国家发改委、财政部公布 2027 年汽车以旧换新补贴细则：个人报废名下乘用车或皮卡并购置新能源乘用车、新能源皮卡，按车价 12%补助，每辆最高 2 万元。置换旧车并购置上述新能源车型按车价 8%补助、每辆最高 1.5 万元；直接新购按车价 6%补助、每辆最高 1.3 万元。

rss · 财联社-电报-加红 · 12月29日 13:27

**「背景」** 该政策延续自 2024 年启动的大规模设备更新和消费品以旧换新行动，2027 年总体延续 2026 年的支持内容。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://zfxxgk.ndrc.gov.cn/web/iteminfo.jsp?id=20692">关于2027年实施大规模设备更新和消费品以旧换新政策的通知 (发改环资...</a></li>

</ul>
</details>

**标签**: `#新能源汽车补贴`, `#以旧换新政策`, `#中国财政政策`, `#汽车产业`, `#消费刺激`

---

<a id="item-finance-news-2"></a>
### [六部门印发城市基础设施建设“十五五”规划，提出每万人 5G 基站 50 座以上等目标](https://36kr.com/newsflashes/4133292944369160?f=rss) ⭐️ 8.0/10

住房城乡建设部、国家发展改革委等六部门近日联合印发《全国城市基础设施建设“十五五”规划》，其中提出实施市政公用设施服务品质提升工程，目标包括每万人拥有 5G 基站数达到 50 座以上、更新改造 3 万座老旧低效热力站。

rss · 36氪 · 12月29日 12:43

**「背景」** “十五五”指 2026 年至 2030 年。该规划是住房城乡建设部连续编制的第三个全国城市基础设施建设五年规划，也是指导这一时期城市基础设施建设的统领性文件；规划提出到 2030 年基本建成现代化城市基础设施体系，并一并列出建设改造供水厂规模 5000 万立方米/日、完成智慧供热建设改造面积 30 亿平方米、建设改造城市绿道 2 万公里、实施路灯节能改造不少于 700 万盏等目标。上述均为规划部署目标，目前未公布配套资金规模。

**标签**: `#城市基础设施`, `#十五五规划`, `#5G基站`, `#市政公用设施`, `#供热改造`

---

<a id="item-finance-news-3"></a>
### [FBI 据称调查谷歌 AI 模型代码被盗事件](https://api3.cls.cn/share/article/2576292?os=web&amp;sv=8.7.9&amp;app=) ⭐️ 7.0/10

据财联社报道，美国联邦调查局（FBI）正在调查谷歌遭遇的网络攻击，此前黑客窃取了谷歌两款顶级人工智能模型的专有代码。知情人士称，谷歌已向 FBI 报案并配合调查；母公司 Alphabet 还在提交给美国证券交易委员会（SEC）的文件中，将此次攻击定性为重大事件。

rss · 财联社-电报-加红 · 12月29日 19:17

**「背景」** 据 CyberScoop 报道，谷歌在 SEC 文件中称，攻击者进入了一个独立的测试环境，并复制了包括 Gemini 4 Carbon 在内的模型代码。

<details><summary>参考链接</summary>
<ul>
<li>Hackers made off with Google’s AI code, company says in SEC disclosure | CyberScoop</li>

</ul>
</details>

**标签**: `#cybersecurity`, `#Google/Alphabet`, `#AI intellectual property`, `#SEC disclosure`, `#technology sector`

---

<a id="item-finance-news-4"></a>
### [国资委推动央企用好回购增持贷款，2027 年设备更新与以旧换新政策发布](https://api3.cls.cn/share/article/2576185?os=web&amp;sv=8.7.9&amp;app=) ⭐️ 7.0/10

国务院国资委 12 月 29 日表示，将指导中国诚通、中国国新和具备条件的中央企业用好用足股票回购增持贷款，积极开展股票回购和增持。同日发布的 2027 年大规模设备更新和消费品以旧换新政策提出，支持乘用车新能源替代和家庭清洁机器人购置等。

rss · 财联社-电报-加红 · 12月29日 13:43

**「背景」** 股票回购增持贷款是用于支持上市公司回购自身股票、股东增持股份的贷款工具；国资委此次特别要求中央企业“用好用足”该工具，其中中国诚通、中国国新也属于需要落实上述要求的中央企业。

**标签**: `#国企回购增持`, `#设备更新与以旧换新`, `#生物药集采`, `#NAND存储`, `#上市公司公告`

---

<a id="item-finance-news-5"></a>
### [TCL 中环子公司拟 82 亿元在合肥投建 12 英寸半导体大硅片项目](https://api3.cls.cn/share/article/2576128?os=web&amp;sv=8.7.9&amp;app=) ⭐️ 7.0/10

TCL 中环公告称，其控股子公司中环领先拟联合合肥方面投资约 82 亿元，在合肥建设 12 英寸集成电路用大硅片项目，规划月产抛光片 40 万片、外延片 20 万片。该投资与此前深圳项目累计金额超过公司最近一期经审计净资产的 50%，尚需提交股东会审议。

rss · 财联社-电报-加红 · 12月29日 12:55

**「背景」** 此前 TCL 中环已披露深圳 12 英寸半导体大硅片项目，总投资约 119.6 亿元，本次合肥项目是其在半导体硅片领域的进一步扩产。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.dramx.com/News/cailiao-shebei/20260720-40813.html">TCL 中 环 子公司拟投119.6亿元落地 深 圳 12 ...</a></li>

</ul>
</details>

**标签**: `#TCL中环`, `#半导体硅片`, `#重大投资`, `#合资公司`, `#股东会审议`

---

<a id="item-finance-news-6"></a>
### [永泰能源收盘 0.95 元 首次跌破 1 元 面临面值退市风险](https://api3.cls.cn/share/article/2576034?os=web&amp;sv=8.7.9&amp;app=) ⭐️ 7.0/10

永泰能源（600157.SH）公告称，公司 A 股 12 月 29 日收盘价为 0.95 元，首次低于 1 元；若连续 20 个交易日每日收盘价均低于 1 元，上交所将终止其股票上市。

rss · 财联社-电报-加红 · 12月29日 11:29

**「背景」** 公司称，山西地区煤矿已有序复工复产，陕西海则滩煤矿将于明年 7 月投产见效，并预计明年经营业绩和现金流恢复提升；公司自 2024 年 6 月以来已回购 8 亿元股票用于注销，实际控制人及管理层累计七次增持 1.12 亿元，并公告第八次增持不低于 1,520 万元。

**标签**: `#delisting risk`, `#Yongtai Energy`, `#A-share market`, `#share buybacks`, `#coal`

---

<a id="item-finance-news-7"></a>
### [方源资本收购 M Stand 60%股权，估值约 25 亿元](https://36kr.com/p/4132645008107012?f=rss) ⭐️ 7.0/10

据 36 氪从多个独立信源获悉，方源资本收购精品咖啡品牌 M Stand 60%股权，交易估值约 25 亿元，易凯资本担任独家财务顾问。据 36 氪了解，M Stand 2026 年营收约 20 亿元、净利润接近 2 亿元，按此计算市盈率近 15 倍。

rss · 36氪 · 12月29日 02:10

**「背景」** M Stand 2017 年创立于上海，2021 年 B 轮融资后投后估值曾达 40 亿元，此次交易估值低于该水平。

**标签**: `#M&amp;A`, `#private equity`, `#coffee industry`, `#consumer sector`, `#China`

---

<a id="item-finance-news-8"></a>
### [力勤资源拟以 8.31 亿美元收购坦桑尼亚镍矿公司 84%股权](https://36kr.com/newsflashes/4133228630189574?f=rss) ⭐️ 7.0/10

力勤资源公告，已与 Kabanga Nickel Limited 签署《协议备忘录》，拟以现金收购其控股子公司 Tembo Nickel Corporation Limited 84%股权，按无现金、无负债口径计算的暂定总对价为 8.31 亿美元。目标公司持有坦桑尼亚卡班加镍矿矿床及相关采矿许可证、矿权、基础设施及资产；最终价格待尽职调查后商定，交易仍需完成审计、评估及境内外审批程序，存在重大不确定性。

rss · 36氪 · 12月29日 12:26

**「背景」** 力勤资源成立于 2009 年，是一家覆盖镍产品冶炼与贸易的中国镍全产业链服务商；卡班加镍矿项目已取得许可并完成部分研究，但尚未完成融资。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.lygend.com/">Lygend - 力勤资源-全球领先的镍全产业链服务商</a></li>
<li><a href="https://www.zatra.co/post/nickel-mining-tanzania">Nickel Mining Tanzania : Kabanga , Licences and Royalty</a></li>

</ul>
</details>

**标签**: `#M&amp;A`, `#nickel mining`, `#Lyzend Resources`, `#cross-border acquisition`, `#Tanzania`

---
{% endraw %}
