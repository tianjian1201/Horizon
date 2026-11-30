---
layout: default
title: "Horizon Summary: 2026-11-30 (ZH)"
date: 2026-11-30
lang: zh
---

> 从 136 条内容中筛选出 15 条重要资讯。

---

**科技新闻**
1. [蚂蚁集团以 MIT 许可证开源 60 亿参数设计模型 Ming-Image-0.2-Design](#item-tech-news-1) ⭐️ 8.0/10
2. [UT Dallas 团队将加密数据写入活体人体细胞并稳定读取](#item-tech-news-2) ⭐️ 8.0/10
3. [阿斯麦与台积电拟将 EUV 光掩模扩至 6×12 英寸](#item-tech-news-3) ⭐️ 8.0/10
4. [为何我无法向你出售 1 欧元的电子邮箱](#item-tech-news-4) ⭐️ 7.0/10
5. [故障切换要常用，才能在需要时可靠生效](#item-tech-news-5) ⭐️ 7.0/10
6. [ExpressVPN 报告公开数据库泄露近 20 亿条凭据](#item-tech-news-6) ⭐️ 7.0/10
7. [研究提出权重空间编程，一次性植入 VLM 后门](#item-tech-news-7) ⭐️ 7.0/10
8. [Borland DOS 编译器从其自身二进制文件重建](#item-tech-news-8) ⭐️ 7.0/10
9. [OpenSSH 漏洞据报已遭实际利用，细节尚不明确](#item-tech-news-9) ⭐️ 7.0/10
10. [Slipwing：让 Claude Code 与 Codex 在 Windows 后台操作软件和网页](#item-tech-news-10) ⭐️ 7.0/10
11. [AI 辅助逆向的 Rust 版 NVIDIA Linux 驱动 NVDRIVER v0.1 发布](#item-tech-news-11) ⭐️ 7.0/10
12. [谷歌承认误封开发者账号，承诺 AI 违规不牵连主账号](#item-tech-news-12) ⭐️ 7.0/10

**财经新闻**
1. [英国拟将 BBC 牌照费扩展至流媒体用户，最早 2028 年生效](#item-finance-news-1) ⭐️ 7.0/10
2. [百度拟首次派发现金股息，董事会 12 月 10 日审议](#item-finance-news-2) ⭐️ 7.0/10
3. [亚马逊拟对外出售自研 AI 芯片，贾西称潜在年规模达 500 亿美元](#item-finance-news-3) ⭐️ 7.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [蚂蚁集团以 MIT 许可证开源 60 亿参数设计模型 Ming-Image-0.2-Design](https://huggingface.co/inclusionAI/Ming-Image-0.2-Design) ⭐️ 8.0/10

蚂蚁集团旗下 inclusionAI 以 MIT 许可证开源了 60 亿参数的视觉设计模型 Ming-Image-0.2-Design。该版本称改进了复杂构图、光照和文字渲染，可用于生成电商主图、UI 设计稿和空间效果图。在 Artificial Analysis 文生图榜单的初步评测中，该模型以 1095 Elo 位列开放权重模型首位，但这一排名属于初步结果，尚非独立复现的结论。配套的分层模型计划于下周开源，可将人物图像按部件拆分为独立图层。

telegram · zaihuapd · 11月29日 13:08

**「背景」** Ming-Image-0.2-Design 是蚂蚁集团 inclusionAI 此前发布的 Ming-Image-0.1-Design 的后续版本。据外部评测与模型目录信息，0.1 版同样是 60 亿参数级、采用 MIT 许可证的文生图模型，面向 UI 界面、信息图、海报和包装等文字密集的设计场景，权重于 2026 年 9 月发布。此次 0.2 版延续了相同的参数规模与许可证，主要变化在于复杂构图、光照和文字渲染的改进。

**「对使用者的影响」** MIT 许可证允许商业使用和修改，因此开发者可直接将 Ming-Image-0.2-Design 集成到电商主图、UI 设计稿等生成流程中，无需承担开源权重模型常见的授权限制。Artificial Analysis 榜单显示其以 1095 Elo 领先开放权重模型，但该排名来自初步评测，实际设计任务中的表现仍需自行验证。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://imagebench.ai/imagebench-v1/local--ming-image-0.1-design-6b">Ming Image 0.1 Design 6b Ultimate Review — 65/100 Score, 192...</a></li>
<li><a href="https://www.orcarouter.ai/blog/ming-image-0-1-design-tops-open-weights-ui-design">Ming - Image -0.1-Design Tops Open-Weights UI Design Board</a></li>
<li><a href="https://artificialanalysis.ai/image/leaderboard/text-to-image">AA- Image -T2I v2.1 Leaderboard - Top AI Image ... | Artificial Analysis</a></li>

</ul>
</details>

**标签**: `#open-source`, `#text-to-image`, `#generative-ai`, `#model-release`, `#design-tools`

---

<a id="item-tech-news-2"></a>
### [UT Dallas 团队将加密数据写入活体人体细胞并稳定读取](https://news.utdallas.edu/science-technology/data-storage-in-living-cells-2026/) ⭐️ 8.0/10

美国得克萨斯大学达拉斯分校团队开发出细胞内压缩混淆 DNA 编码技术（DNA CODEC），将数字信息编码为 DNA 序列嵌入活体人体细胞基因组，并把存储与加密结合起来，相关论文发表于《自然·通讯》。团队把一首歌曲的 272 个字符写入人体肾细胞，细胞连续分裂 10 轮、历时约一个月，每轮分裂后都能准确读取。读取必须配合单独保存的遮蔽序列作为密钥；没有密钥时，信息可能存在超过 10 的 179 次方种还原结果。团队估算，不足一滴雨滴大小的细胞群体可存数百兆字节，多位点写入可达数吉字节，但这一容量属于团队估算，尚未见独立验证。

telegram · zaihuapd · 11月30日 02:05

**「背景」** 此前多数 DNA 存储方案依赖试管中的合成 DNA，而非活细胞。据 Phys.org 报道，UT Dallas 团队此次把数据写入活体人体细胞，并将其隐藏在携带相似信息的细胞群中，相关论文发表于《自然·通讯》。

**「潜在用途与限制」** 该团队提出，这一方法有望用于建立基因工程细胞的可追溯遗传档案。不过，目前公开的演示规模仅为 272 个字符，容量数字来自团队估算，实际写入与读取的工程可行性仍需进一步验证；此外，读取依赖单独保存的遮蔽序列密钥，密钥一旦丢失，数据将无法还原。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://phys.org/news/2026-11-dna-storage-human-cells-access.html">DNA storage system holds data in living human cells and protects...</a></li>

</ul>
</details>

**标签**: `#DNA storage`, `#biotechnology`, `#encryption`, `#data storage`, `#research`

---

<a id="item-tech-news-3"></a>
### [阿斯麦与台积电拟将 EUV 光掩模扩至 6×12 英寸](https://cn.nikkei.com/industry/itelectric-appliance/64910-2026-11-30-11-13-41.html) ⭐️ 8.0/10

阿斯麦与台积电正推动把极紫外（EUV）光刻所用的光掩模从 6 英寸见方扩大到 6 英寸 × 12 英寸，这将是该规格 30 多年来的首次更新。按尺寸简单推算，曝光工序的生产效率可达到原来的 2 倍，新规格预计用于 2 纳米之后的制程。两家公司计划在 2031 年前设立大型光掩模试制线，并在 2033 年前实现新型曝光设备实用化；上述效率提升与时间表目前均为报道中的规划，尚无实测数据或已交付设备佐证。

telegram · zaihuapd · 11月30日 06:42

**「背景」** 光掩模是光刻时承载电路图形的母版，其尺寸规格长期停留在 6 英寸见方。据 2026 年 9 月的报道，台积电、三星、英特尔与阿斯麦已组成大型光掩模联盟，推动向 12 英寸规格过渡，以缓解 High-NA EUV 的产能损失；本次报道则给出了 2031 年试制线、2033 年设备实用化的时间表。

**「影响」** 若按计划推进，先进制程的曝光环节有望减少单位晶圆的曝光次数，从而提升产能；但光掩模、曝光设备与相关检测、搬运环节都需适配新尺寸，产业链的配套改造将决定 2031 年试制线和 2033 年实用化目标能否落地。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.techtimes.com/articles/326972/20260908/tsmc-samsung-intel-back-12-inch-photomask-standard-end-30-high-na-euv-throughput-loss.htm">TSMC, Samsung, and Intel Back 12-Inch Photomask Standard to ...</a></li>
<li><a href="https://tbreak.com/tsmc-asml-12-inch-photomasks-euv/">TSMC and ASML target 12-inch photomasks for High NA EUV</a></li>

</ul>
</details>

**标签**: `#EUV lithography`, `#semiconductor manufacturing`, `#ASML`, `#TSMC`, `#hardware`

---

<a id="item-tech-news-4"></a>
### [为何我无法向你出售 1 欧元的电子邮箱](https://www.jannis.io/why-i-cant-sell-you-a-eur1-email-inbox/) ⭐️ 7.0/10

作者以第一人称解释，欧盟的网络安全与电信监管要求使小型运营者无法以 1 欧元的价格提供电子邮箱服务。文章具体涉及 NIS2 指令和电信规则带来的合规负担，并将其作为这一低价产品在商业上不可行的原因。该文是作者基于自身经验的观点性案例，而非已发布的产品或经独立测量的结果。

hackernews · Lobsters · 11月29日 18:35 · [社区讨论](https://news.ycombinator.com/item?id=50690685)

**「背景」** NIS2 是欧盟的网络安全指令，对达到规模门槛的实体施加风险管理、事件报告和供应链安全等义务，违规可能面临罚款。该指令与 GDPR、DORA 等法规并行适用，因此运营邮件服务的小型提供商需要同时应对多套合规要求。

**「对小型运营者的影响」** 对考虑在欧洲提供邮箱或类似通信服务的小型团队而言，这篇文章提示：定价不能只算基础设施成本，还须把 NIS2 等合规义务计入。评论中提到的德国 TKÜV 要求也说明，用户规模达到一定门槛后可能触发额外的监控接入义务。

**「社区讨论」** 有评论者认为文中列出的 NIS2 前五项要求“合理且平衡”，并赞同小公司只需在母国注册的设想；也有人指出，在德国用户达到 1 万个账户时须购置 SINA Box 以满足 TKÜV 的监控接入要求，低于该门槛则需按请求人工处理。另有评论者以电子硬件销售需在各国注册电子废弃物处理作类比，认为这类合规对小玩家同样不划算。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.legiscope.com/blog/nis2-compliance-guide.html">NIS2 Directive: Complete Compliance Guide (2026)</a></li>
<li><a href="https://www.adaptivesecurity.com/blog/nis2-dora-email-requirements">NIS2 and DORA Email Requirements: A Complete Guide to ...</a></li>

</ul>
</details>

**标签**: `#regulation`, `#email`, `#NIS2`, `#EU policy`, `#small business`

---

<a id="item-tech-news-5"></a>
### [故障切换要常用，才能在需要时可靠生效](https://bencane.com/posts/2026-11-25-failover-often/) ⭐️ 7.0/10

bencane.com 的一篇文章主张，故障切换机制应当被频繁演练，这样在真正需要时才能正常工作。文章结合运维实践讨论，强调高可用路径不能只在事故中被动触发。Hacker News 的讨论进一步延伸到混沌工程、滚动重启和把故障注入纳入发布流程等做法。

hackernews · Lobsters · 11月29日 17:02 · [社区讨论](https://news.ycombinator.com/item?id=50689816)

**「背景」** 故障切换（failover）指主节点或服务失效时自动切换到备用路径，其可靠性取决于切换流程是否被反复验证。长期不演练的切换路径容易积累配置漂移和未测试的依赖，因此运维社区常把定期演练与混沌工程作为验证高可用性的手段。

**「对运维实践的影响」** 对运维团队而言，这意味着应把故障切换演练纳入日常维护和发布流程，而不是等到事故时才第一次执行。评论者提到，在信任高可用机制后，可以放心地对服务器或服务做滚动重启和补丁更新，并保留“随时能重建新服务器”的备用方案。

**「社区讨论」** 有评论者认为这一原则可推广到任何能力：很少被执行的代码更容易藏 bug，因此应尽量把罕见的“可怕事件”处理引入常用路径。另一位评论者分享了在 PagerDuty 参与“Failure Fridays”的经历，通过受控地注入延迟、断连和可用区故障来验证系统可靠性；也有人用“你信任你的 RAID 吗”并当场拔盘的方式检验团队信心。

**标签**: `#high-availability`, `#chaos-engineering`, `#reliability`, `#devops`, `#site-reliability-engineering`

---

<a id="item-tech-news-6"></a>
### [ExpressVPN 报告公开数据库泄露近 20 亿条凭据](https://www.expressvpn.com/research/2billion-credentials-exposed) ⭐️ 7.0/10

ExpressVPN 研究团队发布报告称，一个可公开访问的数据库暴露了近 20 亿条凭据。该报告由 ExpressVPN 发布，属于厂商研究结论，目前公开信息未说明数据集的构成、泄露来源或是否已通知受影响方。报告在 Hacker News 上引发讨论，但尚无独立验证或官方处置进展的报道。

hackernews · basilgohar · 11月29日 17:26 · [社区讨论](https://news.ycombinator.com/item?id=50690043)

**「背景」** 据 ExpressVPN 研究页面和 Cybernews 报道，这起事件由安全研究员 Jeremiah Fowler 发现，是一个未设访问控制的数据库，其中包含密码、邮箱登录信息、Cookie、会话令牌、设备信息和已保存的应用凭据；Gmail 与 Google 账户占比最大，但记录中存在大量重复，实际受影响人数可能少于 20 亿。Digital Journal 的报道将这类数据集的来源与信息窃取类恶意软件和被盗数字身份联系起来。

**「实际影响」** 对普通用户而言，这类大规模凭据集合意味着已有账号密码可能被用于撞库攻击，应优先为重要账户启用多因素认证并更换重复使用的密码。对开发者而言，可考虑将自有服务的登录接口接入泄露密码检测，在用户注册或改密时拒绝已出现在泄露库中的密码。

**「社区讨论」** 有评论者询问该数据集是否已被或可以被 Have I Been Pwned（HIBP）收录，也有人追问如何把这份数据加入自己的数据库。另有评论提到 Wired 关于 30 亿用户名和密码的报道以及 UpGuard 披露的另一起暴露事件，并推荐用 Syncthing 配合 KeePass 管理密码。这些均为个人观点与经验分享，不构成对报告内容的独立核实。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.expressvpn.com/research/2billion-credentials-exposed">2 Billion Credentials Exposed in Massive Database Leak</a></li>
<li><a href="https://cybernews.com/security/supersized-dataset-2-billion-records-exposed/">2 Billion Records Exposed in Massive Credential Leak | Cybernews</a></li>
<li><a href="https://www.digitaljournal.com/article/nearly-two-billion-login-credentials-exposed-in-unsecured-database-raising-new-cybersecurity-concerns/">Nearly two billion login credentials exposed in unsecured ...</a></li>

</ul>
</details>

**标签**: `#security`, `#data-breach`, `#credentials`, `#privacy`, `#vpn`

---

<a id="item-tech-news-7"></a>
### [研究提出权重空间编程，一次性植入 VLM 后门](https://arxiv.org/abs/2611.27425) ⭐️ 7.0/10

一篇 arXiv 论文（编号 2611.27425）提出用“权重空间编程”一次性向视觉语言模型（VLM）植入后门，作者称无需常规的多轮训练流程即可完成。目前公开信息仅有标题和摘要层面的描述，没有给出基准测试数据、方法细节或独立验证结果，因此该能力仍属论文主张，而非已复现的实测结论。讨论者指出，这类攻击需要接触模型权重，并非对托管模型的远程入侵。

hackernews · hvp1621 · 11月29日 17:12 · [社区讨论](https://news.ycombinator.com/item?id=50689903)

**「背景」** 该论文将“权重空间编程”（weight-space programming, WSP）作为方法基础：这一能力此前已被用于提升模型在数学推理、医疗问答等基准上的表现，即直接编辑模型权重而非依赖训练。TrojanMaxxing 的做法是把植入 VLM 后门重新表述为一项 WSP 任务，从而无需训练即可插入后门。Horizon 2026 年 11 月 4 日的日报曾报道，有研究者把小型策略网络的原始浮点权重直接作为提示词输入，让模型判断网络训练的是哪个游戏，属于同一“权重空间编程”概念的早期演示。

**「实际影响」** 若该结论成立，最直接的影响落在模型分发环节：下载来源不明的权重后，仅靠常规行为测试难以发现后门，因为评论者 sentinal09 指出，微小权重改动可保持模型正常表现，只在特定触发条件下失效。对使用开源权重的团队而言，这意味着需要加强下载后的模型校验与来源审查。

**「社区讨论」** 评论者对“后门”这一定义存在分歧：jameshart 认为，这更像操纵模型对特定输入产生攻击者选定的输出，而商品化 VLM 对攻击者可控输入的响应本就不应被信任，与传统后门不同。meindnoch 则主张，应把 AI 模型等同于程序二进制，不运行不可信模型；sentinal09 强调，该攻击需要内部访问权限，但模型下载后的验证比以往更关键。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://arxiv.org/abs/2611.27425v1">TrojanMaxxing: One-shotting VLM Backdoors with Weight-Space ...</a></li>
<li><a href="https://arxivtldr.org/abs/2611.27425">TrojanMaxxing: One-shotting VLM Backdoors with Weight-Space ...</a></li>
<li><a href="https://simonwillison.net/2026/Nov/3/qwen-can-interpret-model-weights/">2026-11-04 — Qwen 3.8 27B 在笔记本上也能解读模型权重</a></li>

</ul>
</details>

**标签**: `#AI security`, `#vision-language models`, `#backdoors`, `#model supply chain`, `#adversarial machine learning`

---

<a id="item-tech-news-8"></a>
### [Borland DOS 编译器从其自身二进制文件重建](https://github.com/abedegno/borland-reborn) ⭐️ 7.0/10

GitHub 项目 borland-reborn 尝试从 Borland DOS 编译器自身的二进制文件中重建这些编译器，项目在 Hacker News 上引发关注。由于没有可用的源内容，目前无法确认重建的具体版本、产物形态、完成度或发布方式，也无法判断这是已可用的成果还是进行中的工作。

hackernews · frostbyte7 · 11月29日 12:51 · [社区讨论](https://news.ycombinator.com/item?id=50687448)

**「背景」** Borland 的 Turbo Pascal 是 1983 年 11 月以 49.95 美元邮购价推出的 Pascal 编译器与集成开发环境，运行于 CP/M、CP/M-86 和 MS-DOS，价格远低于当时同类产品。此次项目针对的正是这批 DOS 时代的编译器二进制文件，社区评论还指向 Turbo Pascal 3.01A for DOS 与 CP/M Z80 版的带注释反汇编，以及 TP6 的 TURBO.EXE 反汇编。

**「社区讨论」** 评论者 elvis70 补充了相关资源：Turbo Pascal 3.01A for DOS 的带注释反汇编、Turbo Pascal 3 for CP/M Z80 的带注释反汇编，以及 TP6 中 TURBO.EXE（IDE 加编译器）的无注释反汇编/泄露版本。noahbp 认为该项目对反编译由这些编译器生成的二进制文件很有帮助，并提到自己在做类似的 MSVC 方向工作 c2scope；humblefly 则质疑这类接近反编译器输出的源码在当下还有什么实际用途。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Turbo_Pascal">Turbo Pascal - Wikipedia</a></li>
<li><a href="https://www.youtube.com/watch?v=UwaWSOBiSpc">Borland : The $49.95 Turbo Pascal Disk That Built a Giant... - YouTube</a></li>

</ul>
</details>

**标签**: `#reverse-engineering`, `#compilers`, `#retrocomputing`, `#binary-analysis`, `#open-source`

---

<a id="item-tech-news-9"></a>
### [OpenSSH 漏洞据报已遭实际利用，细节尚不明确](https://www.infoq.cn/article/b0LGQxtxjwT0PQ2ETaCu?utm_source=rss&amp;utm_medium=article) ⭐️ 7.0/10

InfoQ 的一篇简讯称，OpenSSH 存在一个漏洞，且该漏洞已被实际利用。但该条目目前只提供标题和原文链接，未给出 CVE 编号、受影响版本、攻击条件或修复方案等关键技术细节，因此无法从现有材料核实漏洞的具体范围与严重程度。标题暗示即使禁用密码登录也未必能规避风险，但这一说法同样缺少证据支撑。

rss · InfoQ 中文 · 11月30日 12:00

**「背景」** 该漏洞被追踪为 CVE-2026-123158，影响基于 musl libc 且未使用 PAM 的 OpenSSH 部署，可绕过已禁用密码登录的账户认证，在受影响系统上可能导致 root 级访问。OpenSSH 与 Alpine Linux 已于 2026 年 11 月 5 日发布修复，但外部报道称公开披露后数小时内即出现实际利用。

**「受影响系统的排查与处置」** 据外部报道，该漏洞编号为 CVE-2026-123158，代号“SSHole”，影响使用 musl libc 且未启用 PAM 的 Linux 系统上的 sshd：部分账户会接受长度为 257 至 1024 个字符的任意密码，从而绕过密码认证。因此，使用此类发行版和配置的运维方应核对 OpenSSH 版本与 PAM 配置，并尽快应用厂商补丁；启用 PAM 或使用其他 libc 的环境是否同样受影响，现有证据未作说明。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.hispion.com/en/news/2026/11/07/openssh-vulnerability-exploited-in-the-wild-hours-after-patch-release/">OpenSSH Flaw Exploited in Wild on Alpine Linux | Hispion News</a></li>
<li><a href="https://junglewise.ai/threats/technologies/openssh-openssh">OpenSSH vulnerabilities : latest CVEs , November 2026 | Junglewise</a></li>
<li><a href="https://www.ox.security/blog/openssh-authentication-bypass-cve-2026-123158/">OpenSSH Bypass: CVE - 2026 -123158 | OX Security</a></li>
<li><a href="https://www.securityweek.com/openssh-rushes-patches-for-sshole-authentication-bypass/">OpenSSH Rushes Patches for ‘SSHole’ Authentication Bypass</a></li>
<li><a href="https://www.wiz.io/vulnerability-database/cve/cve-2026-123158">CVE-2026-123158 Impact, Exploitability, and Mitigation Steps ...</a></li>
<li><a href="https://www.runzero.com/blog/openssh-servers/">OpenSSH Password Auth Bypass: CVE-2026-123158 - runZero</a></li>

</ul>
</details>

**标签**: `#security`, `#open-source`, `#ssh`, `#vulnerability`

---

<a id="item-tech-news-10"></a>
### [Slipwing：让 Claude Code 与 Codex 在 Windows 后台操作软件和网页](https://www.v2ex.com/t/1260955#reply0) ⭐️ 7.0/10

开发者 159357yangyu 开源了 Windows 工具 Slipwing，让多个 Claude Code / Codex 代理在后台操作桌面软件和浏览器，而不抢占用户的鼠标和窗口焦点。它基于 Vercel Labs 的 agent-desktop 与 agent-browser 合并改造，针对 Windows 修复了窗口被拉到前台、微软拼音输入丢字等问题；作者称用 80 段文字测试，修复后全部输入正确，此前仅 44 段正确。安装命令为 npm install -g slipwing --allow-scripts=slipwing，要求 Windows 10/11 与 Node.js 22 以上，Claude Code 和 Codex 重启后即可使用，其他支持 MCP 的工具通过 slipwing mcp 接入。这是个人项目，作者自述使用约一周，尚无独立验证或基准测试。

rss · V2EX · 11月30日 07:07

**「背景」** Slipwing 建立在 Vercel Labs 开源的 agent-desktop 与 agent-browser 之上：前者通过操作系统无障碍树读取桌面应用的真实控件结构，后者走浏览器调试协议，两者都不依赖截图猜坐标。据 2026 年 10 月 31 日的报道，agent-desktop 是一个用 Rust 编写的 CLI，目标是让任意 agent 获得可靠的桌面 computer use 能力。作者称这两个上游项目在 Windows 上仍会偶发把窗口拉到前台，并在微软拼音输入下丢字，Slipwing 正是针对这些 Windows 问题做了合并与强化。

**「使用限制」** 工具对发送、提交、付款、删除等不可撤销操作设置了强制确认，需要真实鼠标时也会先询问，使用期间光标变为琥珀色且用户一碰鼠标即停止，验证码和登录不在其处理范围内。作者目前只针对 Windows 优化，Mac 用户仍建议使用官方的 agent-desktop 加 agent-browser。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://freellmarena.com/blog/news-2026-10-31-vercel-labs-open-sources-agent-desktop-a-rust-cli-for-ai-agents-to-con">Vercel Labs Open ‑ Sources agent ‑ desktop , a Rust CLI for AI agents ...</a></li>

</ul>
</details>

**标签**: `#agent-tooling`, `#computer-use`, `#windows-automation`, `#open-source`, `#browser-automation`

---

<a id="item-tech-news-11"></a>
### [AI 辅助逆向的 Rust 版 NVIDIA Linux 驱动 NVDRIVER v0.1 发布](https://www.phoronix.com/news/NVDRIVER-0.1) ⭐️ 7.0/10

Phoronix 报道称，NVDRIVER v0.1 已发布，这是一个借助 AI 逆向工程、用 Rust 编写的 NVIDIA Linux 驱动。项目宣称可与 NVIDIA 用户态库直接兼容（drop-in），支持从最新 GPU 一直回溯到 GSP 之前的显卡，并在部分场景下性能优于官方驱动。不过报道仅转述了这些目标，未给出实现细节、基准测试或独立验证结果，因此这些性能与兼容性说法目前仍属项目方声明。

rss · Phoronix · 11月29日 17:58

**「背景」** 在 NVDRIVER 出现之前，NVIDIA 的 Linux 图形驱动生态已有多条并行路线：官方驱动采用现代开源内核模块、用户态仍为专有；上游 Nouveau 内核驱动功能有限；基于 Rust 的 Nova 驱动仍在开发中。Horizon 2026 年 11 月 14 日的日报曾报道，NVIDIA 在 KVM Forum 上介绍了构建于 Nova 之上的上游 vGPU 工作，并将 Nova 定位为未来官方 Linux 驱动栈的重要组成部分，目标是达到并超越现有树外驱动与功能不完整的 Nouveau，但当时未给出具体版本号、合并时间表或实测性能数据。NVDRIVER 则走另一条路径：据其 GitHub 项目描述，它是面向 NVIDIA GPU 的 clean-room、\#\!\[no\_std\] Rust Linux 内核驱动，目标是作为 NVIDIA 专有内核驱动的直接替代品。

**「影响与限制」** 对 Linux 用户而言，NVDRIVER 若兑现承诺，将成为官方驱动、Nouveau 和仍在开发中的 Rust 版 Nova 之外的又一选择，尤其可能覆盖官方开源内核模块不再支持的老旧 GPU。但在 v0.1 阶段，缺少可验证的代码质量、性能数据和兼容性测试，实际部署前需谨慎评估。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.phoronix.com/news/NVIDIA-Upstream-vGPU-Nova">2026-11-14 — NVIDIA 在 KVM Forum 介绍基于 Nova 的上游 vGPU 工作</a></li>
<li><a href="https://github.com/QuixiAI/nvdriver">GitHub - QuixiAI/ nvdriver · GitHub</a></li>

</ul>
</details>

**标签**: `#nvidia`, `#linux-drivers`, `#rust`, `#open-source`, `#reverse-engineering`

---

<a id="item-tech-news-12"></a>
### [谷歌承认误封开发者账号，承诺 AI 违规不牵连主账号](https://x.com/NewsFromGoogle/status/2127222026578563134) ⭐️ 7.0/10

谷歌官方账号就开发者 Noah 使用编程工具 Antigravity 时遭整号封禁一事公开认错，称封禁源于自动化反劫持系统误报——长期休眠账号激活试用触发了风控，与 Gemini 或 Antigravity 本身无关。谷歌同时承诺，即使用户违反 AI 政策，常规做法也只是在警告后停用对应的 AI 服务，不会连带封禁主账号，并表示将逐步扩大短信自助解封的适用范围。此前 Noah 上周末发帖称账号被封，因 Gmail、网盘与支付均绑定同一账号，引发开发者社区对 AI 工具风控波及个人数据的担忧，Epic CEO 与马斯克也接连发文批评。

telegram · zaihuapd · 11月30日 03:48

**「背景」** Antigravity 是谷歌面向“智能体优先”时代的开发平台，此前已推出 /teamwork 多智能体协作能力，Horizon 2026 年 11 月 15 日的日报曾报道谷歌研究团队展示该功能的示例并称正逐步向外部用户推送。据 Android Authority 报道，Antigravity 的服务条款本就允许谷歌在用户将 Antigravity 登录接入第三方编程工具等情况下暂停其 Antigravity 与 Gemini CLI 访问权限，因此不少开发者把 Noah 的遭遇理解为 Gemini 订阅可能导致整个谷歌账号被封。

**「对开发者的影响」** 对依赖同一谷歌账号使用 Gmail、云盘和支付服务的开发者而言，谷歌的承诺意味着 AI 工具层面的违规处理与主账号封禁被明确区分，降低了试用 AI 编程工具时的账号风险。谷歌称将逐步扩大短信自助解封范围，但未给出具体时间表，目前受影响用户能否快速恢复账号仍取决于该机制的覆盖进度。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://research.google/blog/advancing-science-engineering-with-antigravitys-teamwork-feature/">2026-11-15 — Google 介绍 Antigravity 的 /teamwork 多智能体功能</a></li>
<li><a href="https://www.androidauthority.com/google-account-suspension-mistake-antigravity-gemini-3741096/">Google responds to viral account ban with a promise to make...</a></li>

</ul>
</details>

**标签**: `#google`, `#developer-accounts`, `#ai-policy`, `#platform-governance`, `#antigravity`

---

## 财经新闻

<a id="item-finance-news-1"></a>
### [英国拟将 BBC 牌照费扩展至流媒体用户，最早 2028 年生效](https://www.thetimes.com/uk/media/article/netflix-viewers-pay-bbc-licence-fee-8jzj0ql68) ⭐️ 7.0/10

英国文化大臣 Lisa Nandy 计划在圣诞节前公布改革方案，要求 Netflix、Amazon Prime Video、Disney+等流媒体用户除订阅费外另缴 BBC 牌照费，最早 2028 年生效；牌照费现为每年 180 英镑，而 Netflix 和 Amazon Prime 的入门年费为 95 英镑。

telegram · zaihuapd · 11月29日 09:06

**「背景」** BBC 牌照费目前由收看电视的家庭缴纳，缴纳家庭占比约 80%，公共政策机构 Reset Tech 预测到 2038 年将降至 40%；部长们称这是 80 年来最大的一次牌照费改革，目的是保障 BBC 长期财务，但数字、文化、媒体和体育部表示尚未作出最终决定。

**「影响」** 若方案落地，英国流媒体订阅家庭将面临订阅费之外的额外年度支出；保守党批评此举等于给家庭再加一笔账单，流媒体高管则警告可能引发用户退订并促使企业削减在英投资。

**标签**: `#UK media policy`, `#BBC licence fee`, `#streaming`, `#regulation`, `#media industry`

---

<a id="item-finance-news-2"></a>
### [百度拟首次派发现金股息，董事会 12 月 10 日审议](https://finance.eastmoney.com/a/202611303942607580.html) ⭐️ 7.0/10

百度 11 月 30 日在港交所公告，董事会将于 12 月 10 日开会审议公司上市以来首次现金股息，具体金额尚未披露。

telegram · zaihuapd · 11月30日 02:25

**「背景」** 截至三季度末，百度持有净现金约 1330 亿元人民币；当季收入 308 亿元，同比减少 1%，归属净利润 14 亿元。

**「影响」** 若董事会批准，百度股东将首次获得现金分红，但派息金额和比例要等 12 月 10 日审议结果才能确定。

**标签**: `#Baidu`, `#dividend`, `#capital return`, `#corporate earnings`, `#China tech`

---

<a id="item-finance-news-3"></a>
### [亚马逊拟对外出售自研 AI 芯片，贾西称潜在年规模达 500 亿美元](https://www.ithome.com/1/034/264.htm) ⭐️ 7.0/10

据彭博社 11 月 30 日报道，亚马逊 CEO 安迪·贾西在上月财报电话会议上表示，公司将向其他企业出售自研 AI 芯片；他称若改为直接出售，该芯片业务可能对应每年 500 亿美元的业务规模，这一数字属于管理层预测。

telegram · zaihuapd · 11月30日 05:55

**「背景」** 亚马逊此前主要通过 AWS 出租自研芯片（如用于训练 AI 模型的 Trainium）的使用权，而非直接对外销售；据 TechCrunch 报道，该公司近期以约 75 亿美元收购 Decart 的 AI 优化技术及研究团队，为对外销售 Trainium 芯片做准备。

**「潜在影响」** 若亚马逊真的对外直销自研 AI 芯片，其直接客户将是希望降低对英伟达 GPU 依赖的云服务与企业 AI 买家，芯片采购选择可能因此增加；但 500 亿美元年规模和 2027 年 1000 亿美元均为管理层预测，尚未兑现。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.fool.com/earnings/call-transcripts/2026/10/30/amazon-amzn-q3-2026-earnings-call-transcript/">Amazon (AMZN) Q3 2026 Earnings Call Transcript | The Motley Fool</a></li>
<li><a href="https://techcrunch.com/2026/11/23/amazon-snaps-up-decarts-ai-optimization-tech-for-7-5b-as-it-prepares-to-sell-trainium-chips/">Amazon snaps up Decart&#x27;s AI optimization tech for... | TechCrunch</a></li>

</ul>
</details>

**标签**: `#AI chips`, `#Amazon`, `#semiconductors`, `#cloud computing`, `#corporate strategy`

---