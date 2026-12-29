---
layout: default
title: "Horizon Summary: 2026-12-29 (ZH)"
date: 2026-12-29
lang: "zh"
---

{% raw %}
> 从 171 条内容中筛选出 15 条重要资讯。

---

**财经新闻**
1. [CNBC 年终回顾：2026 年市场经历 AI 股波动、油价冲击与美联储加息](#item-finance-news-1) ⭐️ 7.0/10

**科技新闻**
1. [Ansible Galaxy 官方注册表据报遭重大入侵](#item-tech-news-1) ⭐️ 8.0/10
2. [OpenSSH 10.7 发布：大量缺陷修复并回应经典密码学不确定性](#item-tech-news-2) ⭐️ 8.0/10
3. [中国首部人工智能法草案进入初审](#item-tech-news-3) ⭐️ 8.0/10

**科技博客**
1. [MAGI-2 在 vLLM-Omni 的 Day-0 支持与 MoE 优化](#item-tech-blog-1) ⭐️ 8.0/10
2. [vime v0.4.0：分布式异步 RL 训练与稀疏权重同步](#item-tech-blog-2) ⭐️ 7.0/10

**国际新闻**
1. [美国对古巴动武引发国内反弹，民主党人质疑合法性并推动限制总统动武权](#item-world-news-1) ⭐️ 9.0/10
2. [美国对古巴发动军事袭击，多家航司取消航班或避开古巴领空](#item-world-news-2) ⭐️ 9.0/10
3. [特朗普在海湖庄园就美国对古巴军事打击举行记者会](#item-world-news-3) ⭐️ 8.0/10
4. [报道称美国对古巴动武后白宫外爆发抗议集会](#item-world-news-4) ⭐️ 7.0/10

**军事新闻**
1. [美军空袭古巴无人机设施 古巴未实施反击](#item-military-news-1) ⭐️ 9.0/10
2. [五角大楼设 30 万美元奖金征集喷气动力无人机拦截器](#item-military-news-2) ⭐️ 6.0/10

**民生新闻**
1. [超 40 亿元罚单揭“幽灵外卖”：平台审核现多重漏洞](#item-society-news-1) ⭐️ 9.0/10
2. [央视送检两款网红“作业糖” 配料表与实际成分不符](#item-society-news-2) ⭐️ 8.0/10
3. [31 日起寒潮影响中东部 新疆西藏局地有强降雪](#item-society-news-3) ⭐️ 8.0/10

---

## 财经新闻

<a id="item-finance-news-1"></a>
### [CNBC 年终回顾：2026 年市场经历 AI 股波动、油价冲击与美联储加息](https://www.cnbc.com/2026/12/28/2026-markets-in-six-charts-sp-500-nvidia-oil-and-the-fed.html) ⭐️ 7.0/10

CNBC 年终回顾称，2026 年标普 500 指数从 3 月低点一度涨超 20%，并于 10 月 6 日创下 7,818.93 点收盘纪录，随后在 11 月回调；据 CNBC 分析，从伊朗战争爆发至 12 月 20 日，霍尔木兹海峡航运量骤降近 96%，美联储则两次加息，将基准利率上调至 4.00%-4.25%。

rss · CNBC Finance · 12月28日 17:31

**「背景」** 凯文·沃什于 2026 年 5 月接任美联储主席，而在此轮加息前，美联储已约三年没有加息。

**「影响」** 对美国家庭和企业而言，两次加息意味着更高的浮动利率借贷成本；AAA 数据显示，圣诞前汽油价格仍比一年前高 50 美分。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://qz.com/fed-two-hikes-in-2026-timeline">The Fed under Kevin Warsh raised rates twice in 2026 after cuts</a></li>

</ul>
</details>

**标签**: `#US economy`, `#Federal Reserve`, `#Oil`, `#AI`, `#Stock market`

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [Ansible Galaxy 官方注册表据报遭重大入侵](https://lava.security/blog/ansible-galaxy-compromise) ⭐️ 8.0/10

据 Lava 安全博客，Ansible 官方 Galaxy 注册表发生重大入侵，相关分析摘要称，自 12 月 7 日起下载的 collection 和 role 需要进行紧急完整性检查。现有条目没有提供完整技术报告，因此受影响的具体包、攻击者进入方式及修复进度仍不明确。

hackernews · geerlingguy · 12月28日 17:00 · [社区讨论](https://news.ycombinator.com/item?id=51090466)

**「背景」** Lava 研究团队在 12 月 26 日发现攻击者利用零日漏洞入侵 Galaxy 生产环境，并于同日向 Red Hat 产品安全团队报告；Red Hat 已确认，Galaxy 此后一直离线。从 12 月 7 日攻击发生到 12 月 26 日被发现期间，攻击者可能通过可信 collection 分发恶意更新，这解释了为何校验范围覆盖整个期间。

**「影响」** 对使用 Ansible 的团队而言，最直接的后果是把 12 月 7 日以来直接或经镜像、缓存取得的 collection 和 role 视为待验证工件，核对来源与完整性后再继续部署。

**「社区讨论」** 有评论者补充了在 Ansible 论坛交叉发布的排查方法，用于列出已安装 collection 和 role 的版本、路径、来源与时间；另有评论者认为软件包仓库当前风险最高，并表示会考虑把自托管服务限制在 VPN 后访问。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://lava.security/blog/ansible-galaxy-compromise">Lava Uncovers Breach of Ansible’s Official Registry | LAVA</a></li>
<li><a href="https://securityboulevard.com/2026/12/lava-uncovers-major-breach-of-ansibles-official-registry-raising-software-supply-chain-risks/">Lava Uncovers Major Breach of Ansible’s Official Registry ...</a></li>
<li><a href="https://hol.org/blog/ansible-galaxy-compromise">Ansible Galaxy compromise on 7 December 2026, collections to ...</a></li>

</ul>
</details>

**标签**: `#Supply Chain Security`, `#Ansible Galaxy`, `#Open Source Security`, `#Package Registry Compromise`, `#DevOps`

---

<a id="item-tech-news-2"></a>
### [OpenSSH 10.7 发布：大量缺陷修复并回应经典密码学不确定性](https://www.openssh.org/releasenotes.html) ⭐️ 8.0/10

OpenSSH 10.7 已发布；对运行 SSH 服务的管理员和打包者而言，这一版本包含数量空前的缺陷修复，其中部分具有安全影响，同时也是项目对经典密码学不确定性上升的初步回应。发布说明称，在 10.6 到 10.7 之间的约 2.5 个月里提交的改动，比整个 2025 年还多。其关注点尤其包括有限域密码学以及 256 位素域上的椭圆曲线密码学。

hackernews · hellcow · 12月28日 13:41 · [社区讨论](https://news.ycombinator.com/item?id=51087429)

**「背景」** Phoronix 将此次集中修复放在近期一波 AI 安全缺陷报告的背景下，并称安全工单增加正促使 OpenSSH 至少在短期内更频繁地发布版本。

**「影响」** 打包者和使用可移植版的用户需要注意版本标识异常：由于疏漏，可移植版 OpenSSH 10.7 自报为“10.7p2”而非通常的“10.7p1”；项目已以两个名称发布相同的 tarball，且 V\_10\_7\_P1 与 V\_10\_7\_P2 标签指向同一提交。

**「社区讨论」** 评论者 OneManHorde 乐见 OpenSSH 停止在这一层做压缩，认为这既符合关注点分离，也消除了他曾担心的密码学隐患；yayachiken 则追问重新采用 ECDSA 后 nonce 重用是否再度成为问题，以及虚拟机随机数源等运维指引。throw0101c 分享了 Ubuntu 24.04 上提供 openssh-pq（10.6p2）的早期预览 PPA，rao-v 则询问是否有维护良好、去掉向后兼容的精简 OpenSSH 能力集可供迁移。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.phoronix.com/news/OpenSSH-10.7-Released">OpenSSH 10 . 7 Released , More Frequent Releases ... - Phoronix</a></li>
<li><a href="https://www.openssh.org/txt/release-10.7">openssh .org/txt/release- 10 . 7</a></li>

</ul>
</details>

**标签**: `#OpenSSH`, `#security`, `#cryptography`, `#open source`, `#post-quantum`

---

<a id="item-tech-news-3"></a>
### [中国首部人工智能法草案进入初审](https://www.news.cn/politics/20261228/cecb266678354c819fd48d442d3c0a62/c.html) ⭐️ 8.0/10

12 月 28 日，《中华人民共和国人工智能法（草案）》提请十四届全国人大常委会第二十六次会议初次审议，这是中国首部人工智能法草案。草案共 6 章 81 条，围绕人工智能发展、治理和国际合作作出规定，拟建立覆盖全生命周期的安全风险防治体系、分级分类治理机制和动态适应监管体系，并为各行业应用发展预留制度空间。草案还对不履行安全义务、导致安全风险或严重后果的行为明确了法律责任，但目前仍处初次审议阶段，尚未生效。

telegram · zaihuapd · 12月28日 08:18

**「背景」** 这是中国首部人工智能领域的专门法律草案。“初次审议”意味着草案刚进入全国人大常委会的立法程序，后续仍需经过审议和表决，当前尚不具备法律效力。

**「影响」** 若草案按现有框架通过，中国将形成覆盖人工智能开发与部署的全国性综合法律框架；相关企业需按全生命周期安全风险防治、分级分类治理和动态监管要求调整合规流程，并可能因不履行安全义务导致安全风险或严重后果而承担法律责任。草案目前仅进入初次审议，具体义务和合规安排仍可能调整。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.globaltimes.cn/page/202612/1377019.shtml">China &#x27;s draft AI Law submitted to NPC Standing Committee for 1st...</a></li>
<li><a href="https://www.aa.com.tr/en/economy/china-unveils-landmark-draft-law-on-artificial-intelligence/4173228">Anadolu Ajansı: China unveils landmark draft law on artificial...</a></li>

</ul>
</details>

**标签**: `#AI regulation`, `#China`, `#AI governance`, `#technology policy`, `#legislation`

---

## 科技博客

<a id="item-tech-blog-1"></a>
### [MAGI-2 在 vLLM-Omni 的 Day-0 支持与 MoE 优化](https://vllm.ai/blog/2026-12-29-magi2-day0) ⭐️ 8.0/10

rss · vLLM Blog · 12月29日 00:00

**「背景」** Sand.ai 的 MAGI-2 是 482B 参数、可联合生成视频和立体声的扩散 Transformer，vLLM-Omni 为其提供 Day-0 支持；其 36 层 MoE 的路由专家若以 BF16 全部常驻，每张 GPU 在 8 卡部署下需 108 GiB，显存、通信与预取成为核心约束。

**「方案」** vLLM-Omni 按路由头切分专家：8 卡 Ulysses 下每卡持有 2 个头及全部 512 个专家，通过两次 all-to-all 在专家选择前发送、归约后返回，使每 token 每个头双向各只传一个 512 维向量。将 FlashInfer 路由专家从 BF16 换成 NVFP4，峰值显存由 173.42 降至 89.41 GiB（-84.01 GiB，-48.4%），耗时仅从 113.36 变为 111.58 秒，但 RGB 误差由 1.44 升至 7.23；MXFP8 为 114.73 GiB、误差 2.37。作者提醒每种配置仅测一次，1.78 秒加速未必可复现。Profiler 还显示：4×B300 流式加载 12 层时每步拷贝 71.61 GiB，99.06% 与计算并行；H100 上 Sol-Attn 虽把 4 秒请求的服务时间从 62.16 降至 39.81 秒，却使 6.25% 预取未及时完成、平均等待 180 ms。B200 常驻层由 8 增至 22 虽减少 43.6% 权重流量，单步却仅快 0.9%，并多出 608.7 ms 初始加载。B300 端到端延迟在 8/4 卡上分别降 8.0%/19.8%，但布局同时变化。

**「启示」** 在超大 MoE 扩散模型中，精度、专家切分与预取/常驻策略必须一起权衡：更快的算子可能暴露通信和加载瓶颈，节省显存或带宽也不自动转化为端到端收益。

**标签**: `#MoE inference`, `#diffusion models`, `#quantization`, `#GPU memory`, `#vLLM`

---

<a id="item-tech-blog-2"></a>
### [vime v0.4.0：分布式异步 RL 训练与稀疏权重同步](https://vllm.ai/blog/2026-12-29-vime-v0-4-0) ⭐️ 7.0/10

rss · vLLM Blog · 12月29日 00:00

**「背景」** 在大规模强化学习训练中，rollout 调度、策略更新后的权重同步，以及训练器与推理引擎之间的概率不一致，都会随模型和集群规模扩大而成为端到端瓶颈。vime v0.4.0 针对这些环节给出了系统级改进。

**「方案」** 在 rollout 侧，vime 把请求调度、打分和样本过滤分散到 Ray 节点，由全局调度器从各节点完成的样本组组装训练批次；PipelineRL 在权重同步时暂停解码并保留请求状态与 KV cache，避免长响应重复计算前缀。作者在 2×16 NPU（16 Actor + 16 Rollout）、全局批大小 256、16K 响应上限下运行 GRPO，报告 Qwen3.5-35B-A3B 每步 rollout 时间从 451.65 秒降至 383.24 秒（−15.15%），端到端吞吐从 5,576 提升至 6,648 token/s（+19.22%）。权重更新接入 vLLM 原生 Weight Transfer，以 HTTP 协调暂停、恢复和版本管理，由传输引擎搬移张量；稀疏增量同步在首次同步后逐位比较权重分片，只发送变化值及其索引并原地应用。作者称在 Qwen3-30B-A3B 上平均载荷从 56.87 GiB 降至 0.38 GiB（−99.33%），未启用打包时同步时间从 31.63 秒降至 12.58 秒（−60.2%），并与完整 checkpoint 产生相同 token 序列、逐 token 概率和结束原因；但该机制目前仍使用未打包传输。在线投机解码让 DSpark/EAGLE3 草稿模型复用 Actor 算力，在旧 logprob 阶段收集的中间特征上以独立优化器训练，并把权重快照直接发给运行中的 vLLM 引擎；在 Qwen3-30B-A3B、8 GPU、30 轮 GRPO 中，DSpark 把平均 rollout 从 93.1 秒降至 46.0 秒（2.02×），整步从 178.3 秒降至 147.0 秒（1.21×），EAGLE3 分别为 1.83× 和 1.13×。冻结草稿与在线更新草稿的对比显示，后者的平均接受长度优势从 0.11 增至 0.25 个 token，接受率差距从 3.7 增至 8.3 个百分点，作者据此认为在线更新能帮助草稿模型跟上策略演化。可靠性方面，Weight Checker 在首次全量同步前后校验参数 checksum，并先将目标权重清零；Trace Replay 固定记录序列以定位概率分歧；Score Centering 用于缓解训练-rollout 不一致带来的策略梯度漂移，同时加入请求中止与续跑、rollout 引擎重启和检查点回滚。Accelerator 接口则统一了 CUDA、Ascend NPU 与 ROCm 的设备管理和通信，并新增原生 Ascend 支持。

**「启示」** vime v0.4.0 表明，RL 训练效率不仅取决于单点加速，还取决于 rollout 调度、增量权重同步、在线草稿模型与一致性诊断的协同设计；其跨 CUDA、Ascend 和 ROCm 的统一接口也指向更可移植的训练工作流。相关收益与正确性结论目前均来自作者报告的基准测试。

**标签**: `#reinforcement learning`, `#vLLM`, `#speculative decoding`, `#weight synchronization`, `#distributed training`

---

## 国际新闻

<a id="item-world-news-1"></a>
### [美国对古巴动武引发国内反弹，民主党人质疑合法性并推动限制总统动武权](https://www.chinanews.com.cn/gj/2026/12-29/10756360.shtml) ⭐️ 9.0/10

据中新网 12 月 29 日综合报道，美国对古巴发动军事打击后，美国国内质疑和反对声浪持续升高。多名民主党籍国会议员及地方政治人物质疑特朗普政府动武的合法性和必要性，要求政府公布行动依据，并推动国会采取措施限制总统军事行动权力。报道标题提到有民主党人表示“明年第一件事就是弹劾总统”，但正文未点名具体议员，报道也未提供可独立核实的细节。

rss · 中新网国际 · 12月29日 00:19

**标签**: `#US-Cuba relations`, `#military conflict`, `#impeachment`, `#war powers`, `#US politics`

---

<a id="item-world-news-2"></a>
### [美国对古巴发动军事袭击，多家航司取消航班或避开古巴领空](https://www.chinanews.com.cn/gj/2026/12-28/10756261.shtml) ⭐️ 9.0/10

据中新网综合路透社和法新社报道，12 月 28 日，包括德国汉莎航空和美国航空在内的多家航空公司取消了飞往古巴的航班，或宣布将避开古巴领空。报道称，当天早些时候，美国对古巴发动军事袭击，导致古巴航空运输受到干扰。报道没有进一步披露袭击的具体细节，也没有说明涉及航班的数量和受影响机场。

rss · 中新网国际 · 12月28日 15:14

**标签**: `#美国古巴冲突`, `#军事袭击`, `#国际航空`, `#航线调整`, `#加勒比局势`

---

<a id="item-world-news-3"></a>
### [特朗普在海湖庄园就美国对古巴军事打击举行记者会](https://www.chinanews.com.cn/gj/2026/12-28/10756316.shtml) ⭐️ 8.0/10

据央视记者王逢冶报道，当地时间 12 月 28 日，美国总统特朗普在佛罗里达州海湖庄园举行记者会，就美国对古巴发动军事打击一事发表讲话。现有报道未披露此次打击的具体时间、范围与伤亡情况，也未说明美方给出的法律依据，以及古巴或其他方面的回应。特朗普在记者会上的具体表态内容，该报道同样未予展开。

rss · 中新网国际 · 12月28日 14:52

**标签**: `#US-Cuba relations`, `#military strike`, `#Donald Trump`, `#press conference`, `#geopolitics`

---

<a id="item-world-news-4"></a>
### [报道称美国对古巴动武后白宫外爆发抗议集会](https://www.chinanews.com.cn/gj/2026/12-29/10756427.shtml) ⭐️ 7.0/10

据中新网综合外媒报道，当地时间 12 月 28 日晚间，在美国对古巴发动军事打击的消息传出后，抗议者聚集在白宫外的拉斐特公园，举行集会抗议美国对古巴动武。报道未说明这次军事打击的时间、规模、打击目标或人员伤亡情况，也未交代消息来源的具体身份。该报道还称超半数美国人反对对古巴动武，但未提供民调机构、样本规模或调查方法。上述内容均来自单一报道转述，尚无独立核实的信息。

rss · 中新网国际 · 12月29日 02:27

**标签**: `#US-Cuba relations`, `#military strike`, `#anti-war protests`, `#public opinion`, `#White House`

---

## 军事新闻

<a id="item-military-news-1"></a>
### [美军空袭古巴无人机设施 古巴未实施反击](https://www.defensenews.com/pentagon/2026/12/28/us-prepared-for-retaliation-by-cuba-that-never-came/) ⭐️ 9.0/10

美国参谋长联席会议主席丹·凯恩 12 月 28 日说，在特朗普总统于美东时间当天凌晨 1 时 25 分下达最终命令后，四架 F-35A 战斗机于 1 时 57 分向古巴哈瓦那的武器设施投下小直径炸弹，击中四座仓库式建筑。凯恩说，美军在行动前已准备保卫关塔那摩基地、必要时撤离美国驻哈瓦那使馆人员，并应对古巴可能的报复；但古巴没有开火，截至当日上午没有后续威胁成为现实，A-10 和 F-15E 仍在上空待命。古巴总统迪亚斯-卡内尔说袭击造成一人受伤，谴责这是非法的“侵略”，并否认古巴拥有用于攻击美国领土的进攻性武器。凯恩还敦促古巴军方不要进一步升级局势。

rss · Defense News · 12月29日 01:11

**「背景」** 此次空袭发生在美国数月威胁和施压之后，其中包括切断对古巴的能源供应；古巴数十年来一直承受美国严厉经济制裁。

**标签**: `#US-Cuba tensions`, `#military strike`, `#Pentagon`, `#Joint Chiefs of Staff`, `#Cuba`

---

<a id="item-military-news-2"></a>
### [五角大楼设 30 万美元奖金征集喷气动力无人机拦截器](https://www.defensenews.com/industry/techwatch/2026/12/28/pentagon-offers-300k-prize-for-interceptors-to-destroy-jet-powered-drones/) ⭐️ 6.0/10

美国国防创新单位（DIU）发布征询，向能够提供低成本、高速且技术成熟的拦截器方案的企业提供最高 30 万美元奖金，用于 2027 年 4 月的演示验证，截止日期为 1 月 22 日。DIU 要求在中标后两个月内达到每月 100 枚拦截器的初始产能，随后再扩产，目标是拦截飞行速度 500 至 600 公里/小时、高度 600 至 30000 英尺的第三组（Group 3，56 至 1320 磅）喷气动力无人机。该征询设想采用地面机动发射的动能反无人机系统，优先要求具备端到端机器对机器集成、自动接收外部传感器提示并完成交战的能力；最佳方案可能获得原型其他交易合同，最多涵盖 2500 发全备拦截弹。

rss · Defense News · 12月28日 21:02

**「背景」** 报道指出，俄罗斯和伊朗已在实战中使用此类喷气动力无人机，第三组类别包括伊朗制造的“沙赫德”。报道还称，俄罗斯在 10 月向乌克兰发射了 4000 架喷气动力无人机，乌克兰正研发 LITAVR 螺旋桨拦截无人机和机器人炮塔等应对手段。

**标签**: `#counter-UAS`, `#jet-powered drones`, `#Defense Innovation Unit`, `#air defense`, `#defense procurement`

---

## 民生新闻

<a id="item-society-news-1"></a>
### [超 40 亿元罚单揭“幽灵外卖”：平台审核现多重漏洞](https://www.chinanews.com.cn/sh/2026/12-29/10756351.shtml) ⭐️ 9.0/10

中新网记者调查报道显示，围绕“幽灵外卖”的乱象已累计产生超 40 亿元罚单。报道称，相关商家存在伪造证照的情况，平台实地核查时甚至“查无此店”。调查还发现，平台审核体系存在多重漏洞：审核外包、利益输送使风控防线沦为交易通道，内部人员甚至反向指导商家造假，持续冲击食品安全底线。

rss · 中新网社会 · 12月28日 23:40

**标签**: `#食品安全`, `#幽灵外卖`, `#外卖平台监管`, `#平台审核漏洞`, `#消费者权益`

---

<a id="item-society-news-2"></a>
### [央视送检两款网红“作业糖” 配料表与实际成分不符](https://www.chinanews.com.cn/sh/2026/12-29/10756385.shtml) ⭐️ 8.0/10

据央视报道，记者网购了两款销量较高的“作业糖”糯米纸零食并送检。第一款产品类型为淀粉制品，其配料表明确写着含有柠檬黄、亮蓝、诱惑红等禁止添加的合成着色剂；第二款产品配料表标注添加天然着色剂，但实际检测出多种合成着色剂，配料标注与实际成分严重不符。报道未提及监管部门对该两款产品的处置情况。

rss · 中新网社会 · 12月29日 01:30

**标签**: `#食品安全`, `#食品添加剂`, `#消费者权益`, `#网红零食`, `#产品检测`

---

<a id="item-society-news-3"></a>
### [31 日起寒潮影响中东部 新疆西藏局地有强降雪](https://www.chinanews.com.cn/sh/2026/12-29/10756357.shtml) ⭐️ 8.0/10

据中央气象台 12 月 29 日消息，昨日全国大部降水稀少，新疆、西藏、黑龙江、吉林、内蒙古等地出现小到中雪，西藏西部局地大雪。预计 29 日，新疆西南部、西藏西部和南部等地有较强降雪，高海拔山区局地有大暴雪，需防范其对交通、农牧业、生产生活和旅游的影响。31 日起，新一股冷空气将影响我国中东部大部地区；中国天气网称，中东部气温在 12 月 29 日至 30 日持续回升后，后天起将显著降温，需关注对能源供应、人体健康和农业生产的影响。

rss · 中新网社会 · 12月29日 00:29

**标签**: `#天气预报`, `#寒潮`, `#强降雪`, `#中东部`, `#民生影响`

---
{% endraw %}
