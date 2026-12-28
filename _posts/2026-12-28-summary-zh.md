---
layout: default
title: "Horizon Summary: 2026-12-28 (ZH)"
date: 2026-12-28
lang: zh
---

> 从 30 条内容中筛选出 6 条重要资讯。

---

**签证与移民**
1. [新一年、新护照：数代美国人或可在 2027 年底前取得加拿大公民身份](#item-visa-policy-1) ⭐️ 6.0/10

**科技新闻**
1. [Asahi Linux 7.4 进展报告详解触控板机制](#item-tech-news-1) ⭐️ 8.0/10
2. [新研究将缩减轮数 SHA-512 碰撞攻击推进至 38 步](#item-tech-news-2) ⭐️ 7.0/10
3. [GPU 上解析 JSON 的算法介绍](#item-tech-news-3) ⭐️ 7.0/10
4. [评论文章：先进 AI 访问正被集中与锁定](#item-tech-news-4) ⭐️ 6.0/10
5. [Nvidia AI 芯片占全球 EUV 产能升至 6–9%](#item-tech-news-5) ⭐️ 6.0/10

---

## 签证与移民

<a id="item-visa-policy-1"></a>
### [新一年、新护照：数代美国人或可在 2027 年底前取得加拿大公民身份](https://www.cicnews.com/2026/12/new-year-new-passport-generations-of-americans-could-claim-canadian-citizenship-by-the-end-of-2027-1283913.html) ⭐️ 6.0/10

rss · CIC News \(加拿大工签与移民\) · 12月27日 11:00

**「背景」** 加拿大《C-3 号法案》（Bill C-3）于 2025 年 12 月 15 日生效，取消了此前的&quot;第一代限制&quot;——该限制一般阻止在国外出生的加拿大人将公民身份传给同样在海外出生的子女。法规松动后，大量有加拿大祖先的美国人发现自己可能早已是加拿大公民，申请量随之激增，IRCC 的处理周期被显著拉长。这一变化也折射出跨境血缘移民路径的吸引力：据文中引用的 2025 年哈里斯民调，近半数美国人表示希望拥有双重国籍。

**「方案」** 按该法规定，2025 年 12 月 15 日之前出生、并能证明与加拿大籍祖父母、曾祖父母或更早祖先之间存在不间断血统线的人，可能已自动具备加拿大公民身份，即使从未踏足加拿大。该日或之后在海外出生的子女则需通过额外检验：若其加拿大籍父母同样在海外出生，父母须在子女出生前在加拿大累计居住至少 1,095 天。取得加拿大护照分两步：先向 IRCC 提交公民身份证明（proof of citizenship）申请，获批取得公民证书，再凭证书申办护照。IRCC 的预估处理时间已从法案生效时的 9 个月升至 35 个月；首代申请人（父母出生于加拿大，或在自己出生前已入籍）及补换证书者约需 5 个月，IRCC 自 2026 年 12 月 7 日起单独公布该预估。紧急处理不额外收费，适用于开始或保住工作、在加就学、因家人死亡或重病出行，以及因种族、宗教、性别认同等面临伤害或困境等情形，须附雇主信或医生证明，由官员逐案裁定，且即便获批也不保证按时拿到证书。等待队列已从法案生效时约 40,400 人增至 2026 年 12 月 7 日约 145,000 人；2026 年 1 月 1 日至 10 月 31 日 IRCC 审结 48,660 份申请，2026 年 1 月单月有近 2,500 名美国人申请，居各国之首。

**「启示」** 对拥有加拿大祖先的申请人来说，资格确认只是起点：资料齐全后仍需为审批预留数年时间，仅在符合条件时方可申请紧急处理。对计划赴加的建筑、BIM/AEC 等专业人士而言，这条血缘路径提供的是长期身份保障，而非快速取得赴加工作身份的捷径；文中含大量律所咨询推广内容，事实性数据仍应回到 IRCC 官方渠道核对。

雅思高频词汇
\1. ancestry（n.）血统、祖先渊源；同义：lineage, descent, heritage
\2. eligible（adj.）有资格的、符合条件的；同义：qualified, entitled
\3. estimate（n./v.）预估、估算；同义：projection, approximation
\4. expedite（v.）加急处理、加快；同义：speed up, fast-track
\5. queue（n.）队列、等候名单；同义：line, backlog, waitlist

**标签**: `#Canada citizenship by descent`, `#Bill C-3`, `#IRCC processing times`, `#dual citizenship`, `#ancestry-based immigration`

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [Asahi Linux 7.4 进展报告详解触控板机制](https://asahilinux.org/2026/12/progress-report-7-4/) ⭐️ 8.0/10

Asahi Linux 发布第 7.4 期进展报告，面向在 Apple Silicon Mac 上运行和使用 Linux 的用户及开发者，介绍该平台的硬件支持进展。报告包含对 Apple 触控板与 Taptic Engine 工作机制的深入技术拆解，社区评论特别提及其对振动波前干涉如何产生触控板反馈的解释。所给材料未提供具体新增功能、兼容设备列表或发布时间表，因此这些细节尚不能从现有信息确认。

hackernews · hjun1052 · 12月27日 10:13 · [社区讨论](https://news.ycombinator.com/item?id=51072336)

**「背景」** Asahi Linux 是由 Hector Martin 发起的开源项目，目标是把 Linux 内核及相关软件移植到搭载 Apple Silicon 芯片的 Mac 上（tool-2-1）。由于苹果并未公开这些硬件的详细文档，该项目需要依靠逆向工程逐步补齐对各部件的支持，并定期以进展报告的形式公布这些工作。

**「影响」** 对考虑在 Apple Silicon Mac 上安装 Asahi Linux 的用户而言，硬件支持缺口仍是实际门槛：一名评论者表示，由于 Touch ID 尚未支持，他仍选择暂缓安装。

**「社区讨论」** 多名评论者称赞报告信息量大、逆向工程细节深入，尤其认可其对 Taptic Engine 驱动触控板反馈原理的讲解。另有评论者将 Asahi 与其他 Linux-on-ARM-Mac 项目比较，质疑其对较新硬件的支持速度，并提出 Touch ID 缺失是个人采用障碍；这些属于个人观点，讨论中未形成共识。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Asahi_Linux">Asahi Linux - Wikipedia</a></li>

</ul>
</details>

**标签**: `#Asahi Linux`, `#Apple Silicon`, `#Linux`, `#hardware reverse engineering`, `#open source`

---

<a id="item-tech-news-2"></a>
### [新研究将缩减轮数 SHA-512 碰撞攻击推进至 38 步](https://eprint.iacr.org/2026/3595) ⭐️ 7.0/10

一篇新论文报告了针对缩减轮数 SHA-512 的改进碰撞攻击，可达到 38 步，并显著降低攻击成本；论文还称该方法适用于缩减轮数的 SHA-256。完整 80 步 SHA-512 仍未被攻破，因此这一结果目前针对的是削弱变体，而非标准算法本身。

hackernews · quantumauditlab · 12月27日 11:10 · [社区讨论](https://news.ycombinator.com/item?id=51072633)

**「背景」** SHA-512 的压缩函数共有 80 步，学界通常以缩减步数的变体来衡量密码分析进展；能在多少步内、以多高成本找到碰撞，以及是否针对标准初始值（standard-IV），都不能直接等同于完整 SHA-512 被攻破。相关报道将 37 步和 38 步的标准初始值碰撞列为该论文的核心结果，说明其讨论范围仍限于缩减步数版本。

**「实际影响」** 对使用标准完整 SHA-512 的部署而言，目前没有证据表明需要更换算法或调整参数；这项结果的实际影响集中在缩减轮数变体的研究，以及评估这类变体安全裕度的密码学设计者。

**「社区讨论」** 评论区普遍强调完整 80 步算法尚未被攻破。一名评论者称 38 步碰撞成本已降至约 2^53.58（约 1,479 V100 小时）并认为进展值得关注，另有评论者声称已有针对 57 轮的已知攻击、认为 38 步距实用尚远，并有人询问为何这里使用“steps”而非“rounds”。

<details><summary>参考链接</summary>
<ul>
<li>New Collision Attacks on SHA-512</li>
<li>Tsinghua Researchers Report First Practical 37- and 38-Step SHA-512 Collisions | LavX News</li>

</ul>
</details>

**标签**: `#cryptography`, `#SHA-512`, `#collision attacks`, `#cryptanalysis`, `#security`

---

<a id="item-tech-news-3"></a>
### [GPU 上解析 JSON 的算法介绍](http://chunkofcoal.com/posts/gpu-json/) ⭐️ 7.0/10

一篇技术文章介绍了在 GPU 上解析 JSON 的算法，重点在于算法本身而非已发布的性能结果。现有材料未提供基准测试，因此尚不清楚它在实际负载下能否胜过 CPU 解析器。评论者指出，评估这类方案必须把数据传输开销计算在内，小文档很可能无法从中获益。

hackernews · matthewmatthew · 12月27日 16:51 · [社区讨论](https://news.ycombinator.com/item?id=51075712)

**「背景」** 此前已有面向 GPU 的高并行 JSON 解析器 cuJSON，其论文发表于 ASPLOS，代码也已开源，因此 GPU 上解析 JSON 并非全新问题。JSON 解析本身依赖按字符顺序推进的状态机，要让 GPU 的并行能力派上用场，通常需要把顺序依赖改写为前缀和等可并行扫描原语。

**「采用前的性能核实」** 对准备采用 GPU 解析 JSON 的开发者而言，需要先确认数据规模是否足够大且结果能否留在显存中：评论区指出小型文档的传输开销可能抵消收益，实际收益取决于大文件或批处理的阈值。若要与现有实现对比，cuJSON 的论文和项目说明报告其在大规模 JSON 数据集上优于 simdjson、Pison 以及 cuDF、GPJSON 等 GPU 解析器，因此新方案应使用计入数据传输成本的基准来验证自身位置。

**「社区讨论」** 有评论者提到 ASPLOS 上已有 cuJSON 相关工作并已开源，另有人报告其 StringZilla v6 候选版本已提供面向 NVIDIA、AMD 和 Apple GPU 的后端。针对实用性，评论认为小文档的传输开销会抵消 GPU 收益，真正的分界点需要在包含数据搬运的大文件或批量测试中确定；作者则回应称正在本地优化 \`pleasant\`，希望吞吐量和能效超过 simdjson，但尚未给出结果。

<details><summary>参考链接</summary>
<ul>
<li>GitHub - AutomataLab/cuJSON: cuJSON: A Highly Parallel JSON Parser for GPUs · GitHub</li>
<li>Rust crates, CLI and Python wheels with a cargo-driven CUDA build by lmmx · Pull Request #1 · lmmx/cuJSON-rs · GitHub</li>
<li><a href="https://github.com/AutomataLab/cuJSON">cuJSON: A Highly Parallel JSON Parser for GPUs - GitHub</a></li>
<li><a href="https://dl.acm.org/doi/10.1145/3760250.3762222">cuJSON: A Highly Parallel JSON Parser for GPUs</a></li>
<li><a href="https://dl.acm.org/doi/epdf/10.1145/3760250.3762222">cuJSON: A Highly Parallel JSON Parser for GPUs</a></li>

</ul>
</details>

**标签**: `#GPU computing`, `#JSON parsing`, `#algorithms`, `#performance engineering`, `#data serialization`

---

<a id="item-tech-news-4"></a>
### [评论文章：先进 AI 访问正被集中与锁定](https://joshstrange.com/2026/12/27/pulling-up-the-ladder-locking-down-the-future/) ⭐️ 6.0/10

Josh Strange 在个人博客发表评论文章《Pulling up the ladder, locking down the future》，认为先进 AI 的访问权限正被少数机构集中并受到锁定，文章据此讨论研究访问、企业权力以及对大型平台的依赖。该文属于观点评论，未提出新的技术发布或可验证的性能数据，核心主张是这一访问格局值得警惕。

hackernews · joshstrange · 12月27日 15:02 · [社区讨论](https://news.ycombinator.com/item?id=51074546)

**「背景」** 这篇评论文章未附原始正文，其主题是前沿 AI 能力是否正被少数公司集中控制，以及开放模型在其中的位置。有评论者引用数学家 Terence Tao 用开放模型讨论数学问题的帖子作为研究访问受限的例证；公开资料显示，Tao 的 Open Math Model 计划侧重理解论证、核查参考文献、探索示例、编写代码和形式化证明等数学研究环节。

**「社区讨论」** 在 Hacker News 讨论中，有评论者担心，未来若不在少数美国企业的相关部门任职，研究者可能无法使用先进 AI 开展研究；另一位评论者则主张，与其追求与 AI 实验室平等，不如通过保留切换其他模型的能力来获得独立性。作者本人补充说，文章删去了关于前沿模型为何应进入公共领域的论证，可能会另文展开。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.youtube.com/watch?v=ohQNXCLuABo">AI Proofs Are Getting Harder for Humans to Understand — Terence Tao</a></li>

</ul>
</details>

**标签**: `#AI access`, `#open models`, `#corporate control`, `#tech industry`, `#opinion`

---

<a id="item-tech-news-5"></a>
### [Nvidia AI 芯片占全球 EUV 产能升至 6–9%](https://epoch.ai/data-insights/nvidia-euv-capacity-share) ⭐️ 6.0/10

据 Epoch AI 的数据分析，Nvidia 的 AI 芯片目前占用全球 EUV 光刻产能的 6–9%，高于 2023 年的约 1%。这一估算将 AI 加速器需求与先进制程的关键产能瓶颈直接联系起来，显示其占比相较 2023 年显著上升。该数字属于第三方测算，并非 Nvidia 或晶圆代工厂披露的产能数据，具体统计口径需参考原分析。

hackernews · acossta · 12月27日 13:29 · [社区讨论](https://news.ycombinator.com/item?id=51073598)

**「背景」** EUV（极紫外）光刻是量产最先进制程芯片的关键工序，可用产能受到设备和产线限制，因此用“占用全球 EUV 产能的比例”比用芯片出货量更能反映对稀缺制造资源的竞争。这一指标统计的是生产环节的产能占用，不等同于 Nvidia 在 AI 芯片市场的营收份额或最终算力份额。

**「影响」** 由于 EUV 光刻机目前主要由 ASML 一家供应（tool-3-2），英伟达 AI 芯片占用的 EUV 产能份额从 2023 年的 1% 升至 6–9%，意味着 AI 加速器的扩产会更多地挤占同一批光刻机工时，从而与 CPU、通用 GPU 及存储等其他先进制程产品形成产能竞争；评论中也有观点指出，HBM 制造已占用约一半的 EUV 产能。对依赖 AI 算力采购的开发者与云厂商而言，这一份额变化提示交付周期与成本更可能受制于 ASML 的设备产出节奏，而非仅为晶圆厂自身的扩产意愿。

**「社区讨论」** 评论者关注产能集中问题：一人称约一半 EUV 产能用于 HBM，并认为这种高度资本密集、主要服务 AI 数据中心的路线可能压缩初创企业依托通用硬件进行创新的空间；另一人则质疑除 Nvidia 芯片外其余产能用于何处，并认为 EUV 设备仅由一家荷兰公司供应是供应链脆弱点。这些说法均为评论者观点，相关比例未在给定材料中得到独立核实。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.linkedin.com/posts/techi_asml-aistocks-semiconductors-activity-7422347011506720768-RRmC">ASML Reports Record Q4 Bookings, Fueling AI Boom | LinkedIn</a></li>
<li><a href="https://thefrontrunners.io/video/the-real-ai-bottleneck-isn-t-chips-it-s-the-tool-that-makes-">[Tutorial] The Real AI Bottleneck Isn&#x27;t Chips —It&#x27;s the Tool That Makes...</a></li>

</ul>
</details>

**标签**: `#AI hardware`, `#semiconductor supply chain`, `#EUV lithography`, `#Nvidia`, `#HBM`

---