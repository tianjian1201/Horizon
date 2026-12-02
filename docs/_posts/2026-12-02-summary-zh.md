---
layout: default
title: "Horizon Summary: 2026-12-02 (ZH)"
date: 2026-12-02
lang: zh
---

> 从 163 条内容中筛选出 17 条重要资讯。

---

**科技新闻**
1. [亚马逊发布首个开放权重模型 Ergo，1.1 万亿参数](#item-tech-news-1) ⭐️ 8.0/10
2. [Astral 发布 Ty 1.0：快速 Python 类型检查器与语言服务器](#item-tech-news-2) ⭐️ 8.0/10
3. [AT Protocol 推出 Spaces 公测，支持私密与分组共享数据](#item-tech-news-3) ⭐️ 8.0/10
4. [Anthropic 称 Claude 在格基后量子算法中发现理论弱点](#item-tech-news-4) ⭐️ 8.0/10
5. [微软发布 .NET 11：C\# 15 联合类型、原生 AOT CLI 宿主与 MAUI 默认 CoreCLR](#item-tech-news-5) ⭐️ 8.0/10
6. [Linux 7.5 将引入内核内 QUIC 实现](#item-tech-news-6) ⭐️ 8.0/10
7. [英伟达发布太空数据中心平台，与 SpaceX 合作设计轨道计算系统](#item-tech-news-7) ⭐️ 8.0/10
8. [谷歌 DeepMind 发布开放模型 CellGemma，预测细胞对药物的反应](#item-tech-news-8) ⭐️ 8.0/10
9. [亚马逊公布 AI 办公应用 Quick Docs 与 Quick Sheets，挑战微软 Office](#item-tech-news-9) ⭐️ 7.0/10
10. [Discord 采用 Zed 的 GPU 渲染框架，用 Rust 重写桌面与移动客户端](#item-tech-news-10) ⭐️ 7.0/10
11. [DR Tulu 2：在多样模拟环境中训练的开源深度研究智能体](#item-tech-news-11) ⭐️ 7.0/10
12. [NVIDIA CUDA-Oxide 0.5 预览支持可证明安全的 GPU 内核](#item-tech-news-12) ⭐️ 7.0/10
13. [韩国“全民 AI”服务将于 12 月 15 日上线，由三大财团承建](#item-tech-news-13) ⭐️ 7.0/10

**财经新闻**
1. [伯克希尔宣布沃伦·巴菲特去世，享年 96 岁](#item-finance-news-1) ⭐️ 9.0/10
2. [黄仁勋在国会听证中为婚外情致歉，并否认芯片转运中国](#item-finance-news-2) ⭐️ 7.0/10
3. [腾讯拟将至多一半英伟达芯片预算转向国产芯片](#item-finance-news-3) ⭐️ 7.0/10
4. [微软称 11 月 Outlook 中断近一天，或致营收损失近 5 亿美元](#item-finance-news-4) ⭐️ 7.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [亚马逊发布首个开放权重模型 Ergo，1.1 万亿参数](https://www.aboutamazon.com/amazon-ergo) ⭐️ 8.0/10

亚马逊于 12 月 1 日在 re:Invent 大会上发布其首个自研开放权重模型 Ergo，总参数 1.1 万亿，采用 MoE 架构，每个 token 激活 550 亿参数，已上线 Amazon Bedrock，定价为每百万 token 输入 1 美元、输出 3 美元。亚马逊称其在开放权重模型中跑分排第一或第二，仅次于月之暗面的 Kimi，仍落后于 OpenAI 和 Anthropic 的闭源模型；在 Trainium3 芯片上经 Bedrock 服务时每秒输出逾 400 个 token，加速模式可提升至每秒 2000 至 2200 个 token。其许可证禁止为绕过拒绝响应机制而修改模型权重，社区因此质疑其“开放”成色。上述性能与跑分均为亚马逊及第三方自述，所给材料中未见独立验证。

hackernews · mtw14 · 12月1日 17:52 · [社区讨论](https://news.ycombinator.com/item?id=50718402)

**「背景」** Ergo 是亚马逊首个自研开放权重模型，采用 1.1 万亿参数的 MoE 架构，每个 token 激活 550 亿参数，已上线 Amazon Bedrock，定价为每百万输入 token 1 美元、每百万输出 token 3 美元。亚马逊称其在开放权重模型中跑分排第一或第二，仅次于月之暗面的 Kimi，但仍落后于 OpenAI 和 Anthropic 的闭源模型。该模型针对亚马逊自研芯片深度优化，在 Trainium3 上每秒输出逾 400 个 token，加速模式（turbo mode）下可提升至 2000 至 2200 个 token。

**「实际影响」** 对希望以低成本运行长时程智能体任务的开发者而言，Ergo 的定价和吞吐数据提供了 Claude、GPT 之外的候选，但最佳性能依赖 AWS 的 Trainium3 与 Bedrock，迁移到其他推理环境能否保持同样速度尚不明确。使用前需注意许可证限制：不得修改权重以关闭安全对齐或拒绝响应，这与可自由改动的开放权重惯例不同。

**「社区讨论」** 有评论者指出该许可证禁止修改权重以绕过拒绝机制，认为按任何宽松定义都不算开放权重；也有人认为其架构相当常规（8192 隐藏维度、262k 词表、标准 MoE 与注意力），性能提升应归功于预训练与后训练强化学习。另有开发者报告其在数据分析测试中表现优于多个西方开放权重模型，并称推理强度档位与实际耗时、token 用量并不完全对应。

**标签**: `#open-weight models`, `#Amazon`, `#model licensing`, `#LLM benchmarks`, `#AI infrastructure`

---

<a id="item-tech-news-2"></a>
### [Astral 发布 Ty 1.0：快速 Python 类型检查器与语言服务器](https://astral.sh/blog/ty-1.0) ⭐️ 8.0/10

Astral 宣布其 Python 类型检查器 ty 达到 1.0 版本，并表示现在“推荐用于生产环境”。据公告，ty 已成为 OpenAI 默认且部署最广的类型检查器，覆盖数百万行关键 Python 代码；OpenAI 内部迁移后中位速度提升 24 倍，峰值内存占用下降 73%。ty 还内置对 Django 的支持，但需同时安装 django-types 包。上述性能数据来自 Astral 转述的 OpenAI 内部结果，并非独立测量。

hackernews · Lobsters · 12月1日 16:55 · [社区讨论](https://news.ycombinator.com/item?id=50717444)

**「背景」** ty 是 Astral 开发的 Python 类型检查器与语言服务器，此前长期处于预览阶段。社区评论提到，2026 年 3 月时 ty 在 Python 官方类型规范一致性测试套件中的通过率仅为 53%，而 pyright 为 98%；外部评测也记录了 ty 速度更快但一致性明显落后的状况（tool-2-2）。此次 1.0 发布意味着 ty 从早期预览转为官方推荐生产使用，一致性通过率也提升到 97%。

**「对开发者的影响」** 对正在选型或迁移类型检查器的团队而言，ty 的 1.0 意味着它从实验性工具转为可生产使用的候选；使用 Django 的项目需要额外安装 django-types 才能获得内置支持。社区评论提到，从 pyright 切换到 ty 后，跳转到定义等语言服务器操作明显更快，但类型检查的准确性仍需按项目实际评估。

**「社区讨论」** 有评论者引用 Python typing 仓库的一致性测试结果称，pyrefly 和 zuban 通过率为 100%，ty 为 97%，pyright 为 96%，并指出 ty 在今年 3 月时仅为 53%，因此认为值得重新评估。也有人批评公告本身：基准图表缺少清晰标注，链接不足以呈现完整信息，同比增长的图表令人费解。另有开发者表示，Django 和 SQLAlchemy 的类型检查没有免费午餐，需要改变代码写法才能对类型友好。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.danilchenko.dev/posts/ty-vs-mypy-vs-pyright/">mypy vs Pyright vs ty: Python Type Checker Comparison (2026)</a></li>

</ul>
</details>

**标签**: `#python`, `#type-checking`, `#developer-tools`, `#language-server`, `#static-analysis`

---

<a id="item-tech-news-3"></a>
### [AT Protocol 推出 Spaces 公测，支持私密与分组共享数据](https://simonwillison.net/2026/Dec/1/at-protocol-spaces/) ⭐️ 8.0/10

AT Protocol 于 2026 年 12 月 1 日开放 Spaces 公测，为这个由 Bluesky 使用的开放协议引入私密和选择性共享的数据模型。此前在 AT Protocol 上发布的内容全部公开，并会在公共网络中被广泛镜像；现在用户可以在自己的 PDS（个人数据服务器，最流行的是 Bluesky 免费托管的 bsky.social）中存放与某个“space”绑定的私密数据，其他用户加入该 space 成为成员后即获得读取权限。官方将其定位为可供开发者构建应用的平台，而非面向终端用户的功能，space 的规模可以从个人日志到数千乃至数百万人的社区。

rss · Simon Willison · 12月1日 20:48

**「背景」** AT Protocol 此前只支持完全公开的数据模型：用户发布的内容会存放在个人数据服务器（PDS）上，并在公共网络中广泛镜像。据 AT Protocol 官方博客，名为 Spaces 的功能（前身是“permissioned data protocol”）已于 2026 年 8 月开放 alpha 测试，当时定位为面向开发者的非公开数据扩展；此次公开 beta 则是在同一功能上从 alpha 阶段推进到更广泛的可用阶段。

**「对开发者的影响」** 对在 AT Protocol 上构建应用的开发者而言，这是首次可以在不把数据推送到公共网络的前提下实现分组可见的共享，因此需要理解 space 成员权限与 PDS 数据读取之间的关系。该能力目前处于公测阶段，来源未说明稳定性承诺或与现有客户端的兼容细节。

**「社区讨论」** 有 Hacker News 评论者认为这是 AT Protocol 释放全部潜力的关键一步，并称自己在 alpha 阶段已用 Spaces 与朋友搭建小型应用；也有人指出官方 Spaces 指南是一份很好的可视化入门材料。另有评论者提出，若代码托管平台 tangled.org 能支持私有仓库，将消除其采用的一大障碍；还有人建议改用加密数据再存放到任意服务器的方式来实现私密性。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://atproto.com/blog/atproto-spaces-alpha">The Atproto Spaces Alpha is Live - AT Protocol</a></li>
<li><a href="https://atproto.com/guides/the-at-stack">The AT Stack - AT Protocol</a></li>

</ul>
</details>

**标签**: `#at-protocol`, `#bluesky`, `#decentralized-social`, `#privacy`, `#open-protocol`

---

<a id="item-tech-news-4"></a>
### [Anthropic 称 Claude 在格基后量子算法中发现理论弱点](https://www.solidot.org/story?sid=86040) ⭐️ 8.0/10

Anthropic 表示，其最新 Claude 模型在 NIST 批准的两项格基后量子算法 ML-KEM 和 ML-DSA 中发现了缺陷。该公司称，这些发现对现有安全系统不构成实际威胁，但会动摇对格基算法的长期信心。Claude 使用的一种算法在理论上能解决这两项算法的部分数学问题，但实际运行速度远慢于现有的密码破解方法。

rss · 奇客 Solidot · 12月1日 09:58

**「背景」** ML-KEM 和 ML-DSA 是 NIST 于 2024 年敲定的首批后量子标准中的两种，分别用于密钥封装和数字签名，其安全性建立在格上最短向量等被认为极难求解的数学问题之上。Anthropic 在公布这一发现时也指出，NIST 在标准化过程中，若干竞争方案就曾被证明存在不安全之处，说明标准算法在定稿后仍可能被进一步审视。

**「影响与限制」** 对使用 ML-KEM 和 ML-DSA 的开发者与机构而言，这一结果目前不构成需要立即更换算法或调整部署的依据，因为 Anthropic 明确表示没有实际威胁，且该理论攻击比现有方法慢得多。更直接的影响在于长期评估：它提示格基算法的安全假设值得持续审视，而非已被攻破。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.anthropic.com/research/discovering-cryptographic-weaknesses">Discovering cryptographic weaknesses with Claude \ Anthropic</a></li>
<li><a href="https://logicity.in/en/blog/anthropic-claims-claude-found-weaknesses-in-crypto-algorithms">Anthropic claims Claude found weaknesses in crypto... | Logicity</a></li>

</ul>
</details>

**标签**: `#post-quantum cryptography`, `#lattice-based cryptography`, `#AI-assisted research`, `#Anthropic`, `#security`

---

<a id="item-tech-news-5"></a>
### [微软发布 .NET 11：C\# 15 联合类型、原生 AOT CLI 宿主与 MAUI 默认 CoreCLR](https://www.infoq.cn/article/vPghRai4omGroxscZtx4?utm_source=rss&amp;utm_medium=article) ⭐️ 8.0/10

InfoQ 报道称，微软发布了 .NET 11，其中包含 C\# 15 的联合类型、原生 AOT 的 CLI 宿主，以及在 MAUI 中默认启用 CoreCLR。由于提供的正文仅为指向原文的链接，缺少版本号、发布时间、平台支持范围与兼容性条件等具体细节，上述特性目前只能依据标题确认，尚无法核实其实现程度或是否已正式可用。

rss · InfoQ 中文 · 12月2日 12:00

**「背景」** C\# 的联合类型此前长期依赖社区库或手写模式匹配来模拟，编译器无法对可能的状态做穷尽性检查；.NET 11 将联合类型与封闭层次结构纳入 C\# 15，使这类状态表达获得编译期校验。MAUI 此前并非默认运行在 CoreCLR 之上，本次改为默认启用，属于运行时层面的切换。

**「对开发者的影响」** 对 .NET 11 项目而言，C\# 15 成为默认语言版本，现有代码在升级后需按新版本编译；采用联合类型等新语法会提高对工具链和团队技能的要求。MAUI 默认切换到 CoreCLR 后，移动端应用的运行时行为与调试方式可能随之变化，升级前应验证现有 MAUI 项目。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://devblogs.microsoft.com/dotnet/announcing-dotnet-11/">Announcing . NET 11 - . NET Blog</a></li>
<li><a href="https://imasters.com/news/net-11-union-types-c-15-native-aot-cli-coreclr-maui">NET 11 : Union Types in C# 15 and CoreCLR in MAUI | iMasters</a></li>
<li><a href="https://codingislove.com/dotnet-11-release/">NET 11 released with C# 15 union types and Runtime Async preview</a></li>

</ul>
</details>

**标签**: `#.NET`, `#C\#`, `#AOT compilation`, `#MAUI`, `#platform release`

---

<a id="item-tech-news-6"></a>
### [Linux 7.5 将引入内核内 QUIC 实现](https://www.phoronix.com/news/Linux-7.5-Networking-QUIC) ⭐️ 8.0/10

Phoronix 报道称，即将到来的 Linux 7.5 内核周期预计将加入 QUIC 传输协议的内核实现。QUIC 是面向低延迟、较传统 TCP 更高性能而设计的现代传输层协议，并默认加密。不过，所提供的报道摘录仅属简短预告，未给出具体技术细节、基准测试结果或实现范围的确认，因此该功能目前仍属预期中的计划，而非已交付的能力。

rss · Phoronix · 12月1日 14:16

**「背景」** QUIC 是由 IETF 标准化的传输层协议，运行在 UDP 之上，内置 TLS 加密，旨在降低连接建立延迟并改善多路复用性能。此前 Linux 上的 QUIC 主要依赖用户态实现（如 quiche、ngtcp2 等库），内核本身并不提供该协议栈。Phoronix 的报道称，Linux 7.5 内核周期预计将加入内核态 QUIC 实现，但现有摘要未披露具体实现方案、维护者或合并状态。

**标签**: `#linux-kernel`, `#networking`, `#quic`, `#transport-protocol`, `#open-source`

---

<a id="item-tech-news-7"></a>
### [英伟达发布太空数据中心平台，与 SpaceX 合作设计轨道计算系统](https://nvidianews.nvidia.com/news/nvidia-launches-vera-rubin-nvl72-space-computing-platform-in-partnership-with-spacex) ⭐️ 8.0/10

英伟达发布面向太空数据中心的计算平台，核心是与 SpaceX 共同设计的 Kyber Galaxy 系统，基于 Vera Rubin NVL72，体积为地面版本的三分之一。英伟达称，该系统计划搭载 SpaceX 的太阳能卫星进入近地轨道，用于处理卫星观测数据，并承接来自地面的 AI 推理任务。上述内容来自英伟达的发布声明，属于计划与厂商说法，目前尚无实际部署或独立测试结果。

telegram · zaihuapd · 12月1日 13:46

**「背景」** Horizon 11 月 26 日的日报曾报道，美国联邦通信委员会（FCC）批准 SpaceX 在 500 至 1002 公里高度部署最多 100 万颗卫星，用于构建 Starmind 在轨数据处理网络，并要求首颗卫星不晚于 2033 年投入运行。此次英伟达公布的 Kyber Galaxy 正是面向这类在轨数据中心场景的算力平台，其体积为地面版本的三分之一，计划随 SpaceX 的太阳能卫星进入近地轨道。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.geekwire.com/2026/fcc-clears-spacex-million-satellites-starmind-data-center/">2026-11-26 — FCC 批准 SpaceX 部署最多 100 万颗 Starmind 数据中心卫星</a></li>

</ul>
</details>

**标签**: `#NVIDIA`, `#SpaceX`, `#space computing`, `#AI inference`, `#hardware`

---

<a id="item-tech-news-8"></a>
### [谷歌 DeepMind 发布开放模型 CellGemma，预测细胞对药物的反应](https://x.com/GoogleDeepMind/status/2127810443485851867) ⭐️ 8.0/10

谷歌 DeepMind 于 12 月 1 日发布开放模型 CellGemma，该模型基于 Gemma 4 构建，用于预测人体细胞对药物的反应。DeepMind 表示，研究人员可在开展实验前用它对数以千计的候选疗法进行虚拟筛选。目前公开信息仅为一条简短的社交媒体公告，未披露模型规模、训练数据、基准测试结果或独立验证情况，因此其实际预测能力尚待评估。

telegram · zaihuapd · 12月2日 01:19

**「背景」** CellGemma 是 Google DeepMind 推出的开放生物基础模型，官方定位是预测人体细胞对候选疗法的反应，以加速癌症研究，并帮助研究人员在实验前虚拟筛选数千种药物和基因靶点（tool-2-2、tool-2-3）。该模型基于 Gemma 4 构建，延续了 Gemma 系列开放模型的路线。

**「影响」** 若该模型可用，药物研发团队可在进入湿实验前先对大批候选化合物做低成本初筛，从而减少需要实际测试的样本量。但公告未说明模型权重、许可证条款或输入输出格式，开发者能否直接部署、以及预测结果能否作为实验决策依据，目前都无法确认。

**「社区讨论」** 有评论者认为这是 AI 在科研与寻找新疗法上的真正价值所在，也有人质疑这个模型规模很小、不清楚其训练上的突破点在哪里。另有评论指出，该模型超越的基线只是“预测平均反应”，而更早的模型连这一点都做不到，这一点本身值得关注。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://deepmind.google/models/gemma/cellgemma/">CellGemma — Google DeepMind</a></li>
<li><a href="https://blog.google/innovation-and-ai/models-and-research/google-deepmind/cellgemma/">CellGemma: Predicting cell responses to help accelerate ...</a></li>

</ul>
</details>

**标签**: `#AI for science`, `#drug discovery`, `#open models`, `#Google DeepMind`, `#Gemma`

---

<a id="item-tech-news-9"></a>
### [亚马逊公布 AI 办公应用 Quick Docs 与 Quick Sheets，挑战微软 Office](https://www.solidot.org/story?sid=86038) ⭐️ 7.0/10

亚马逊公布了字处理软件 Quick Docs 和电子表格 Quick Sheets，直接对标微软的 Word、Excel 和 PowerPoint。AWS 副总裁 Swami Sivasubramanian 表示，这些应用是在 AI 智能体辅助下开发的，将提供在线版本，并计划推出惠普设备原生版本；亚马逊与惠普合作，让低需求任务在 AI PC 上本地运行，复杂请求则发送至云端以降低运营成本。企业可为员工部署这些应用而无需额外付费，但员工须订阅 AWS Quick 才能使用；用户可导入微软 Office 文件，也能导出为微软格式。Quick Docs 将于 12 月开启预览，Quick Sheets 和 Quick Slides 计划于 2027 年 1 月开启预览。

rss · 奇客 Solidot · 12月1日 08:58

**「背景」** 亚马逊此次推出的 Quick Docs、Quick Sheets 和 Quick Slides 属于 AWS 的 Quick 办公工作区，官方将其定位为面向“人与 AI 智能体在云端协作”的 AI 原生应用，而非在传统办公软件上附加 AI 功能。此前办公套件市场已有其他挑战者，例如 Horizon 2026 年 11 月 27 日的日报曾报道 Nextcloud 推出基于 ONLYOFFICE 分叉的 Euro-Office 桌面应用，但该报道未给出正式可用状态等细节。

**「影响与限制」** 对已订阅 AWS Quick 的企业而言，这些应用无需额外付费即可部署，但未订阅的员工无法使用，因此实际推广取决于现有订阅覆盖范围。文件可导入导出微软格式，降低了迁移时的格式障碍，不过产品目前仅公布预览时间表，实际能力尚未经过验证。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://nextcloud.com/blog/euro-office-comes-to-your-desktop-with-the-nextcloud-office-desktop-app/">2026-11-27 — Nextcloud 推出 Euro-Office 桌面应用</a></li>
<li><a href="https://www.aboutamazon.com/news/aws/aws-quick-ai-for-work">AWS Quick : One AI workspace for work, starting on your PC</a></li>
<li><a href="https://www.theverge.com/tech/1046293/amazon-aws-quick-workspace-apps-docs-sheets-slides">Amazon launches AI office apps to challenge Microsoft... | The Verge</a></li>

</ul>
</details>

**标签**: `#AI 应用`, `#办公软件`, `#亚马逊 AWS`, `#微软 Office`, `#行业竞争`

---

<a id="item-tech-news-10"></a>
### [Discord 采用 Zed 的 GPU 渲染框架，用 Rust 重写桌面与移动客户端](https://www.infoq.cn/article/9uzbbB9UVpvkRs5wgKXc?utm_source=rss&amp;utm_medium=article) ⭐️ 7.0/10

据 InfoQ 报道，Discord 正在采用 Zed 的 GPU 加速渲染框架，并用 Rust 重写其桌面端与移动端客户端。该报道目前仅提供了文章链接，未给出具体版本号、性能数据、发布时间表或迁移范围等细节，因此这一架构调整的实际进展与效果尚无法核实。

rss · InfoQ 中文 · 12月2日 14:00

**「背景」** Discord 此前的桌面客户端基于 Electron，移动端则使用 React Native。据 InfoQ 报道，代号 Phoenix 的新桌面客户端改用 Zed 编辑器团队开发的 GPUI——一个采用混合即时与保留渲染模型的开源 Rust GPU 加速 UI 框架；移动端则放弃 React Native，改为直接使用原生 iOS 与 Android 视图，并复用共享的 Rust 核心。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.infoq.com/news/2026/11/discord-rust-rewrite-gpui-zed/">Discord Rewrites Desktop and Mobile Clients in Rust Using... - InfoQ</a></li>
<li><a href="https://daily.dev/posts/discord-ditches-electron-for-gpui-cargo-cooldowns-land-with-the-default-off-fkhod4ei9">Discord ditches Electron for GPUI, Cargo cooldowns land...</a></li>
<li><a href="https://dev.to/jamilxt/electron-vs-gpui-what-discords-290-mb-rust-rewrite-can-and-cannot-prove-34b6">Electron vs GPUI: What Discord &#x27;s 290 MB Rust Rewrite Can and...</a></li>

</ul>
</details>

**标签**: `#rust`, `#gpu-rendering`, `#software-architecture`, `#desktop-clients`, `#performance`

---

<a id="item-tech-news-11"></a>
### [DR Tulu 2：在多样模拟环境中训练的开源深度研究智能体](https://huggingface.co/blog/allenai/dr-tulu2) ⭐️ 7.0/10

Hugging Face 博客发布了 Allen Institute for AI 的 DR Tulu 2，将其描述为一个开源的深度研究智能体，训练覆盖多种模拟环境。现有材料未给出模型规模、基准测试分数或评测细节，因此无法判断其相对前代或其他研究智能体的实际提升。该发布目前属于厂商公告性质，尚缺少可独立核验的性能数据。

rss · Hugging Face Blog · 12月1日 15:56

**「背景」** DR Tulu 2 是 Allen Institute for AI 推出的开放深度研究（deep research）智能体。据其博客介绍，此前的 DR Tulu 等多数开放 DR 智能体主要通过强化学习训练，在反复搜索、阅读与综合信息的任务中依据答案质量获得奖励；DR Tulu 2 则改为在多样化的模拟环境中进行训练。

**「对使用者的影响」** DR Tulu 2 延续了原版 DR Tulu 的强化学习训练路线，而原版在训练中通常通过商业 API 检索实时网页。因此，关注该系列的开发者需要留意新版本是否仍依赖商业搜索接口，以及能否在自有环境中复现训练流程；在官方公布模型规模、基准分数和权重获取方式之前，尚无法评估其实际可用性。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://huggingface.co/blog/allenai/dr-tulu2">Introducing DR Tulu 2 : An open deep research agent trained in...</a></li>
<li><a href="https://huggingface.co/blog/allenai/dr-tulu2">Introducing DR Tulu 2 : An open deep research agent trained in...</a></li>
<li><a href="https://www.emergentmind.com/papers/2511.19399">DR Tulu : RL with Evolving Rubrics</a></li>

</ul>
</details>

**标签**: `#ai-agents`, `#open-source`, `#research-agents`, `#llm-training`, `#reinforcement-learning`

---

<a id="item-tech-news-12"></a>
### [NVIDIA CUDA-Oxide 0.5 预览支持可证明安全的 GPU 内核](https://www.phoronix.com/news/NVIDIA-CUDA-Oxide-0.5) ⭐️ 7.0/10

NVIDIA 发布了实验性 Rust 到 CUDA 编译器 CUDA-Oxide 的 0.5 版本，新增对“可证明安全的 GPU 内核”的预览支持。该版本仍属实验性项目，来源仅给出简短预告，未披露安全保证的具体范围、实现方式或性能数据，因此这些安全承诺目前是厂商的预览性声明，而非经过独立验证的能力。

rss · Phoronix · 12月1日 13:09

**「背景」** CUDA-Oxide 是 NVIDIA 推出的实验性 Rust 到 CUDA 编译器，它作为自定义 rustc 后端，把纯 Rust 编写的 SIMT GPU 内核直接编译为 PTX，无需 DSL 或外部语言绑定。NVIDIA 开发者页面将其与面向分块内核的 cutile-rs 并列，作为在 Rust 中原生构建 CUDA 加速应用的两条路径。此前该项目的定位是“safe\(ish\)”的惯用 Rust 内核编写方式，0.5 版则把“可证明安全”的 GPU 内核列为预览特性。

**「对开发者的影响」** CUDA-Oxide 0.5 的“可证明安全 GPU 内核”目前仅为预览支持，且项目仍属实验性质，因此尚不能视为可用于生产环境的稳定保证。对使用 Rust 编写 GPU 内核的开发者而言，其潜在价值在于借助 Rust 的所有权规则在编译期拒绝别名等内存错误；但该版本未提供安全保证的具体范围、性能数据或兼容性说明，实际采用前需自行验证。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://nvidia.github.io/cuda-rust/cuda-oxide/index.html">The cuda-oxide Book — cuda-oxide - nvidia.github.io</a></li>
<li><a href="https://developer.nvidia.com/cuda/rust">CUDA Rust | NVIDIA Developer</a></li>
<li><a href="https://github.com/NVIDIA/cuda-rust/tree/main/cuda-oxide">cuda-rust/cuda-oxide at main · NVIDIA/cuda-rust · GitHub</a></li>
<li><a href="https://www.linkedin.com/posts/asifrazzaq_nvidia-announces-cuda-rust-with-cuda-oxide-activity-7503184157544583168-moHf">NVIDIA Announces CUDA Rust with cuda - oxide and cutile-rs for GPU ...</a></li>

</ul>
</details>

**标签**: `#rust`, `#gpu-computing`, `#cuda`, `#compilers`, `#memory-safety`

---

<a id="item-tech-news-13"></a>
### [韩国“全民 AI”服务将于 12 月 15 日上线，由三大财团承建](https://www.yna.co.kr/view/AKR20261201099700017) ⭐️ 7.0/10

韩国科技部宣布，国家级人工智能普惠项目“全民 AI”（모두의 AI）将于 12 月 15 日上线，面向全体国民免费、无限量开放。服务基于韩国本土大模型，由 SK 电讯、KT 和 Kakao 三大财团承建，覆盖 46 项课题：SK 电讯提供免 App 的语音和短信接入，Kakao 接入 KakaoTalk，KT 联动 Daum 门户的搜索、比价、电商和房产服务。科技部称其综合性能达到海外主流付费 AI 的 90%，但该说法来自发布方，尚无独立验证。政府还计划引入“AI 消费券”和“AI 数据红利”，按用户选择量向企业分配收益，并奖励优质内容创作者。

telegram · zaihuapd · 12月2日 00:31

**「背景」** Horizon 2026 年 11 月 4 日的日报曾报道，韩国总统李在明宣布拨款 4.7 万亿韩元开发力争达到全球最高性能的主权 AI 模型，并将其纳入韩国史上规模最大的政府预算案。此次“全民 AI”服务正是这一主权 AI 投入面向公众的落地形态，由本土模型承载全国性免费服务。据韩国媒体报道，该项目此前以竞赛方式征集方案，SK 电讯、KT、Kakao 等企业组成联盟参与，Naver 未参加。

**「影响与关注点」** 对韩国用户而言，这项服务把 AI 入口嵌入短信、KakaoTalk 和 Daum 等既有渠道，老年人等不熟悉独立 App 的群体可直接通过语音和短信使用。由于性能对比数据仅由科技部给出，实际体验是否接近海外付费产品仍需上线后检验；同时，“AI 数据红利”如何按用户选择量分配收益，目前只有计划层面的描述。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://mp.weixin.qq.com/s/EldaEmYwi1eXuqkR2il-2A">2026-11-04 — 韩国拟拨款 4.7 万亿韩元开发主权 AI 模型</a></li>
<li><a href="https://korinform.com/technology/2026-08-19/six-teams-enter-koreas-everyones-ai-race-as-telecom-and-platform-groups-form-alliances">Six teams enter Korea &#x27;s &#x27;Everyone&#x27;s AI &#x27; race as telecom and ...</a></li>

</ul>
</details>

**标签**: `#AI policy`, `#South Korea`, `#large language models`, `#consumer AI`, `#telecom`

---

## 财经新闻

<a id="item-finance-news-1"></a>
### [伯克希尔宣布沃伦·巴菲特去世，享年 96 岁](https://www.businesswire.com/news/home/20261201817704/en/Berkshire-Hathaway-Announces-the-Passing-of-Warren-E.-Buffett-its-Chairman-Emeritus) ⭐️ 9.0/10

伯克希尔·哈撒韦公司 12 月 1 日发布讣告称，名誉董事长沃伦·巴菲特当日去世，享年 96 岁；公司称 1965 年至 2025 年其每股市值年化复合增长率为 19.7%，同期标普 500 指数含股息年化收益率为 10.5%。

telegram · zaihuapd · 12月1日 23:16

**「背景」** 巴菲特 1965 年接管伯克希尔，今年 9 月 18 日卸任董事长、转任名誉董事长，由他的儿子霍华德·巴菲特接任；公司及巴菲特家族表示将在下一届年度股东大会上纪念他。

**标签**: `#Warren Buffett`, `#Berkshire Hathaway`, `#executive succession`, `#obituary`, `#markets`

---

<a id="item-finance-news-2"></a>
### [黄仁勋在国会听证中为婚外情致歉，并否认芯片转运中国](https://www.politico.com/f/?id=000001a2-31e1-dd77-a5eb-f1e545860000) ⭐️ 7.0/10

英伟达 CEO 黄仁勋在美国国会听证会的开场陈述中，为婚外情这一“严重错误”向家人道歉；他同时表示，据他所知，Megaspeed 没有向中国转运芯片，他也不认为自己曾向该公司前高管 Alice Huang 提供敏感或机密信息。

telegram · zaihuapd · 12月1日 15:53

**「背景」** 美国司法部和商务部正在调查总部位于新加坡的 Megaspeed 涉嫌将英伟达芯片走私至中国，民主党议员另已就英伟达是否影响商务部对该公司的调查启动国会调查。黄仁勋此次是在美国国会就出口管制监督举行的听证会上作开场陈述。

**「影响」** 听证会聚焦英伟达芯片是否经第三方流入中国，相关指控已引发市场波动；若国会据此收紧出口管制或加强芯片流向追踪，英伟达及其供应链伙伴的对华销售与合规成本将直接受到影响。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://economictimes.indiatimes.com/news/international/world-news/how-did-china-munch-on-nvidia-chips-illegally-democrats-probe/articleshow/136037492.cms">How did China munch on Nvidia chips illegally? Democrats ...</a></li>
<li><a href="https://thehill.com/policy/technology/6224649-us-investigates-megaspeed-nvidia-chips/">Megaspeed hit with dual agency investigation amid Nvidia scandal</a></li>
<li><a href="https://www.banking.senate.gov/hearings/protecting-americas-ai-advantage-oversight-of-us-export-controls">hearing | Hearings | United States Committee on Banking ...</a></li>
<li><a href="https://www.theguardian.com/world/2026/dec/02/how-china-smuggles-in-banned-ai-chips-nvidia-us-export-controls">Smuggling, leasing and stockpiling: how China sneaks in banned AI ...</a></li>
<li><a href="https://www.cnbc.com/2026/11/30/nvidia-ai-chip-export-controls-jensen-huang.html">Nvidia expands export controls and chip tracking with Huang in DC</a></li>

</ul>
</details>

**标签**: `#Nvidia`, `#export controls`, `#US-China tech`, `#AI policy`, `#corporate governance`

---

<a id="item-finance-news-3"></a>
### [腾讯拟将至多一半英伟达芯片预算转向国产芯片](https://www.reuters.com/business/retail-consumer/tencent-alibaba-bytedance-shift-nvidia-budgets-domestic-chips-after-us-curbs-2026-12-02/) ⭐️ 7.0/10

据路透社报道，因美国收紧高端算力租用限制，腾讯计划把原定明年至少 300 亿元人民币英伟达芯片采购预算中的至多一半转向国产芯片，阿里巴巴和字节跳动也在同步调整 2027 年预算。

telegram · zaihuapd · 12月2日 05:34

**「背景」** 美国近年持续收紧对华高端 AI 芯片出口，并将监管延伸至海外数据中心对外出租的英伟达算力（tool-1-3）。在此背景下，中国科技企业一方面通过非正规渠道获取受限芯片（tool-1-1），另一方面加速转向寒武纪、燧原科技等国产 GPU 供应商（tool-2-2）。

**「影响」** 若预算转移落地，华为、燧原科技、寒武纪等国产芯片供应商将获得更多订单，但受先进制程代工和封装产能制约，短期内难以完全承接这部分需求。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.theguardian.com/world/2026/dec/02/how-china-smuggles-in-banned-ai-chips-nvidia-us-export-controls">Smuggling, leasing and stockpiling: how China sneaks... | The Guardian</a></li>
<li><a href="https://www.cnbc.com/2026/11/30/nvidia-ai-chip-export-controls-jensen-huang.html">Nvidia expands export controls and chip tracking with Huang in DC</a></li>
<li><a href="https://wallstreetcn.com/articles/3785781">创业板冲高回落跌超2%， 算 力 硬件龙 头 午后下跌，GPU...</a></li>
<li><a href="https://apick.net/articles/china-ai-compute-65-percent-us-chips/">China &#x27;s AI Compute Doubles by 2027 — 65% Still American Chips</a></li>
<li><a href="https://www.tomshardware.com/tech-industry/semiconductors/cambricon-targets-500000-ai-chips-in-2026-as-china-accelerates-domestic-hardware-push">Cambricon targets 500,000 AI chips in 2026 as China accelerates...</a></li>

</ul>
</details>

**标签**: `#semiconductors`, `#US export controls`, `#China tech`, `#AI infrastructure`, `#corporate capex`

---

<a id="item-finance-news-4"></a>
### [微软称 11 月 Outlook 中断近一天，或致营收损失近 5 亿美元](https://www.cnbc.com/2026/12/01/microsoft-outlook-outage-revenue-impact.html) ⭐️ 7.0/10

微软商业业务 CEO 阿尔托夫 12 月 1 日表示，11 月 Outlook 服务中断近一天，预计拖累 Microsoft 365 商业云业务营收同比增速 1 至 2 个百分点；CNBC 报道称损失可能近 5 亿美元，微软股价当天下跌 2%。

telegram · zaihuapd · 12月2日 07:30

**「背景」** 阿尔托夫称欧洲和亚洲用户受影响更重，微软将按服务级别协议（即对服务可用性的承诺条款）承担相应代价。

**「影响」** 这一事件直接影响使用 Microsoft 365 商业云服务的企业客户，并可能通过赔偿和增速放缓影响微软该业务的营收表现。

**标签**: `#Microsoft`, `#cloud services`, `#outage`, `#revenue impact`, `#technology sector`

---