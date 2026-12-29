---
layout: default
title: "Horizon Summary: 2026-12-29 (ZH)"
date: 2026-12-29
lang: "zh"
---

{% raw %}
> 从 46 条内容中筛选出 12 条重要资讯。

---

**科技新闻**
1. [Ansible Galaxy 官方仓库据报遭重大入侵](#item-tech-news-1) ⭐️ 8.0/10
2. [OpenSSH 10.7 发布：修复激增，启动密码学调整](#item-tech-news-2) ⭐️ 8.0/10
3. [40C3 演讲：Starlink 用户终端攻击链研究](#item-tech-news-3) ⭐️ 8.0/10
4. [中国首部人工智能法草案提请全国人大常委会初次审议](#item-tech-news-4) ⭐️ 8.0/10
5. [Rust 开源微信客户端 agent-wechat 支持 CLI、API 与 AI 代理](#item-tech-news-5) ⭐️ 7.0/10
6. [Linux man-pages 因资金不足停止维护](#item-tech-news-6) ⭐️ 7.0/10
7. [Umber-Finch-check：确认 Claude Desktop 隐藏设备检查是否运行](#item-tech-news-7) ⭐️ 7.0/10
8. [中国通报针对 AI 开发环境的窃密挖矿木马](#item-tech-news-8) ⭐️ 7.0/10
9. [Cacti 严重漏洞：特定 nginx 配置下可免登录创建管理员](#item-tech-news-9) ⭐️ 7.0/10

**科技博客**
1. [vLLM-Omni 为 MAGI-2 提供首日支持](#item-tech-blog-1) ⭐️ 8.0/10
2. [vime v0.4.0：跨硬件平台的强化学习训练提速](#item-tech-blog-2) ⭐️ 7.0/10

**财经新闻**
1. [CNBC 发布 2026 年市场六图回顾](#item-finance-news-1) ⭐️ 7.0/10

---

## 科技新闻

<a id="item-tech-news-1"></a>
### [Ansible Galaxy 官方仓库据报遭重大入侵](https://lava.security/blog/ansible-galaxy-compromise) ⭐️ 8.0/10

据报，Ansible Galaxy 官方注册表发生重大入侵，下载过集合（collections）和角色（roles）的用户面临供应链安全风险，并已因此被提示进行完整性检查。目前可见材料只有标题级信息，没有漏洞利用方式、受影响包清单或官方处置说明，也未确认是否存在恶意版本。事件仍处早期披露阶段，维护者需要关注后续公告与核查指引。

hackernews · geerlingguy · 12月28日 17:00 · [社区讨论](https://news.ycombinator.com/item?id=51090466)

**「背景」** Lava 研究团队称，其于 2026 年 12 月 26 日发现攻击者利用零日漏洞入侵了 Ansible Galaxy 的生产基础设施。Ansible Galaxy 是 Ansible 官方内容注册表，用户通过它分发和安装集合与角色，因此生产基础设施被入侵会直接影响下游下载链。

**「影响」** Lava 表示，自 2026 年 12 月 7 日攻击发生以来，直接从 Ansible Galaxy 或通过镜像、缓存下载过集合的组织应校验其完整性，并按其建议处置。

**「社区讨论」** 有评论者认为包管理器仓库是当前最高风险目标，并建议缩小自托管服务的暴露面、改用 VPN；另一名评论者分享了盘点已安装集合和角色的版本、路径、来源与日期的做法，但称原评论已不可见，改在 Ansible 论坛重发。这些是社区经验和判断，不是对本次事件的独立确认。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://lava.security/blog/ansible-galaxy-compromise">Lava Uncovers Breach of Ansible ’s Official Registry | LAVA</a></li>

</ul>
</details>

**标签**: `#supply chain security`, `#Ansible Galaxy`, `#open source security`, `#package registry`, `#incident response`

---

<a id="item-tech-news-2"></a>
### [OpenSSH 10.7 发布：修复激增，启动密码学调整](https://www.openssh.org/releasenotes.html) ⭐️ 8.0/10

OpenSSH 10.7 已发布。发布说明称，该版本包含“空前数量”的缺陷修复，其中部分具有安全影响；在 10.6 到 10.7 之间的 2.5 个月里，提交的改动超过整个 2025 年。该项目还将此版本描述为对经典密码学信心日益下降的初步回应，尤其针对有限域密码学以及 256 位素数域上的椭圆曲线密码学，并开始在该层放弃压缩。

hackernews · hellcow · 12月28日 13:41 · [社区讨论](https://news.ycombinator.com/item?id=51087429)

**「背景」** 后量子密码学指旨在抵御量子计算机密码分析攻击的算法；这类算法目前被认为可能安全，但尚未得到证明。OpenSSH 10.7 的发布说明同时表示，未来版本将更积极地禁用经典（即非后量子）密钥协商方案；由于一处疏漏，对应的便携版将自身标识为“10.7p2”，而非通常的“10.7p1”。

**「影响」** 运行 SSH 基础设施的组织需要开始核查现有客户端、服务器配置和自动化流程对压缩的依赖，并评估有限域及 256 位素数域椭圆曲线算法的替换路径，以降低迁移时的兼容性风险。

**「社区讨论」** 一名评论者欢迎在 SSH 层放弃压缩，认为压缩本不应属于这一层，并提到其密码学影响；另有评论者询问回归 ECDSA 是否会使 nonce 重用问题再现，以及是否需要 virtio-rng 等不太直观的运行指南。还有人希望存在一个只保留少量现代密码与认证协议、排除向后兼容负担的 OpenSSH 精简子集。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://en.wikipedia.org/wiki/Post-quantum_cryptography">Post - quantum cryptography - Wikipedia</a></li>
<li><a href="https://www.openssh.org/txt/release-10.7">openssh .org/txt/ release - 10 . 7</a></li>

</ul>
</details>

**标签**: `#OpenSSH`, `#post-quantum cryptography`, `#security`, `#SSH`, `#release notes`

---

<a id="item-tech-news-3"></a>
### [40C3 演讲：Starlink 用户终端攻击链研究](https://events.ccc.de/congress/2026/hub/en/event/40c3-3336-a-spacex-odyssey-hacking-the-starlink-user-terminal/) ⭐️ 8.0/10

在 40C3（CCC）大会上，一场演讲介绍了针对 Starlink 用户终端的攻击链研究，相关社区讨论则把焦点放在厂商的修复速度上。评论者称 SpaceX 当天修复了问题、支付了 10 万美元赏金，并邀请两名学生前往雷德蒙德，以 PAC、MDWE 和 seccomp 加固其余栈。另有评论指出视频约 34:30 处说明被当天修复的是 TFTP 守护进程，并有人质疑为何先向 SpaceX 而非乌克兰方面披露。

hackernews · ersinesen · 12月28日 13:07 · [社区讨论](https://news.ycombinator.com/item?id=51086990)

**「背景」** 根据该演讲的 40C3 活动页面，研究者称其展示了首个针对 Starlink 用户终端的远程全链利用，只需本地网络访问，无需物理接触目标。Heise 的报道将演讲者列为 Georg Felber 和 Johannes Berndorfer，并同样称这是首个完整的远程利用。

**「社区讨论」** 评论者对 SpaceX 的响应给出正面评价，有人称其当天修复漏洞、支付 10 万美元赏金，并把两名学生请到雷德蒙德，用 PAC、MDWE 和 seccomp 加固其余栈；另一条评论引用视频约 34:30 处，称当天修复的是 TFTP 守护进程。也有评论质疑为何把问题告知 SpaceX 而不是乌克兰方面。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://events.ccc.de/congress/2026/hub/en/event/40c3-3336-a-spacex-odyssey-hacking-the-starlink-user-terminal/">A SpaceX Odyssey: Hacking the Starlink User Terminal - 40C3</a></li>
<li><a href="https://www.heise.de/en/news/40C3-Researchers-demonstrate-root-access-to-Starlink-user-terminal-11572731.html">40C3: Researchers demonstrate root access to Starlink user ...</a></li>

</ul>
</details>

**标签**: `#security research`, `#Starlink`, `#embedded systems`, `#bug bounty`, `#hardware hacking`

---

<a id="item-tech-news-4"></a>
### [中国首部人工智能法草案提请全国人大常委会初次审议](https://www.news.cn/politics/20261228/cecb266678354c819fd48d442d3c0a62/c.html) ⭐️ 8.0/10

《中华人民共和国人工智能法（草案）》12 月 28 日提请十四届全国人大常委会第二十六次会议初次审议。草案共 6 章 81 条，从人工智能发展、治理和国际合作等方面作出规定，并为各行业应用发展预留制度空间。草案明确统筹发展和安全，要求建立人工智能协调机制，构建覆盖全生命周期的安全风险防治体系，并建立分级分类治理机制和动态适应的监管体系。草案还对不履行安全义务、导致安全风险或严重后果等行为明确了法律责任，但目前仅处于立法程序的初次审议阶段。

telegram · zaihuapd · 12月28日 08:18

**「背景」** 按中国立法程序，法律草案须经全国人大常委会会议初次审议后，通常还要经过再次审议或多次审议、公开征求意见等环节，才能付诸表决；因此，此次提交的文本属于草案，并非已生效的法律。

**「影响」** 由于草案仍需后续审议，各行业应用预留的制度空间将如何落实、分级分类的标准与具体合规义务如何界定，都有待在后续审议和配套规则中明确，相关企业目前只能就全生命周期风险防治和法律责任追究的方向做前瞻性准备，尚无法确定最终适用范围。

**标签**: `#AI regulation`, `#China AI policy`, `#AI governance`, `#legislation`, `#risk management`

---

<a id="item-tech-news-5"></a>
### [Rust 开源微信客户端 agent-wechat 支持 CLI、API 与 AI 代理](https://github.com/thisnick/agent-wechat) ⭐️ 7.0/10

thisnick/agent-wechat 在 GitHub 日趋势榜受到关注：这是一个用 Rust 编写的开源微信客户端替代方案，面向桌面、CLI、HTTP API 和 AI 代理（OpenClaw）提供访问。仓库当前获得 3,814 个 star，单日新增 841 个。现有元数据主要说明项目定位和热度，未提供版本号、功能完成度或独立验证结果。

github · thisnick · 12月29日 02:47

**「背景」** 根据项目文档，Agent WeChat 通过共享的 Rust 后端和协议库，将桌面 UI、CLI/HTTP API 与 OpenClaw 连接到同一套微信客户端能力。其 \`wx serve\` 被描述为直接与微信服务器通信，无需运行微信应用或桌面客户端，并使用微信自身的数据格式，可接续已有的 WeChat for Linux 配置及历史记录。

**「影响」** 对希望接入微信自动化的开发者，该项目提供 CLI、HTTP API 和 21 个 OpenClaw 代理工具，可作为不依赖官方桌面客户端的集成方式。第三方报道同时提示账号风险，而微信服务条款要求用户遵守其使用规则；考虑接入的团队应先核对条款并评估相关账号风险。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://github.com/thisnick/agent-wechat">GitHub - thisnick / agent - wechat : Open source WeChat client ...</a></li>
<li><a href="https://gitdiagram.com/thisnick/agent-wechat">Agent - wechat architecture diagram ( thisnick / agent - wechat )</a></li>
<li><a href="https://thisnick.github.io/agent-wechat/">agent - wechat | agent - wechat</a></li>
<li><a href="https://www.wechat.com/en/service_terms.html">WeChat - Terms of Service</a></li>
<li><a href="https://explainx.ai/blog/agent-wechat-open-source-wechat-client-cli-http-api-openclaw-agent-plugin-github-trending-december-2026">Agent WeChat: Open-Source WeChat CLI and AI Agent API ...</a></li>

</ul>
</details>

**标签**: `#open-source`, `#rust`, `#wechat`, `#ai-agents`, `#desktop-client`

---

<a id="item-tech-news-6"></a>
### [Linux man-pages 因资金不足停止维护](https://lwn.net/ml/all/ay2sbs7hA4yy04_x@devuan/) ⭐️ 7.0/10

据 LWN 邮件列表消息，Linux man-pages 项目因资金不足已停止维护；这些手册页是许多 Linux 开发者和系统管理员查阅接口与配置文档的来源。现有材料未说明这是永久终止还是暂缓，也未给出恢复时间或接手方。

hackernews · LawnGnome · 12月28日 20:16 · [社区讨论](https://news.ycombinator.com/item?id=51093501)

**「背景」** Linux man-pages 在 2004 至 2021 年由 Michael Kerrisk 维护，他移交后项目由接任者继续；社区评论者 SEJeff 称，继任者后来也移交了维护工作，并称这是巨大损失。StartupHub.ai 报道，维护者 Alejandro Colomar 已按企业赞助协议维护该项目约两年，他表示由于资金已无法覆盖工作，将“暂时且无限期”停止 man-pages 与 shadow 项目的工作。TechRights 称，Colomar 在圣诞节发文谈及该项目维护，相关讨论随后也获得 LWN 报道。

**「影响」** 维护停止后，依赖 man-pages 查阅接口与配置行为的 Linux 开发者和系统管理员将不能再假定文档会随内核或工具链的新版本更新，需要更多依赖发行版或上游项目文档。

**「社区讨论」** 评论中，wqtz 称有人以“AI 能做这个”回应文档岗位流失，但他认为技术写作是受 AI 冲击最严重的岗位之一，并称其认识的许多从业者已被裁、转行；NordSteve 则分享了用 Claude 编写大型文档的经历，称产出混杂、组织不佳且需要大量人工指导。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://techrights.org/n/2026/12/29/GAFAM_Wants_to_Sell_Slop_Trained_on_Linux_man_pages_Would_Rathe.shtml">GAFAM Wants to Sell Slop (&#x27;Trained&#x27; on Linux man-pages ...</a></li>
<li><a href="https://www.startuphub.ai/ai-news/technology/2026/man-pages-dies-of-a-funding-model-not-neglect">Man-pages dies of a funding model, not neglect | StartupHub.ai</a></li>

</ul>
</details>

**标签**: `#Linux`, `#open source`, `#documentation`, `#software maintenance`, `#funding sustainability`

---

<a id="item-tech-news-7"></a>
### [Umber-Finch-check：确认 Claude Desktop 隐藏设备检查是否运行](https://github.com/LayoutXML/Umber-Finch-check) ⭐️ 7.0/10

GitHub 项目 Umber-Finch-check 提供一个检查脚本，让用户确认 Claude Desktop 的隐藏设备检查是否在自己的电脑上运行过。该项目在 Hacker News 引发讨论，焦点集中在遥测、隐私与透明度；但帖文没有给出检查方法、运行结果或独立技术验证。

hackernews · prototo3 · 12月28日 20:36 · [社区讨论](https://news.ycombinator.com/item?id=51093851)

**「背景」** 据 Tom's Hardware 和 The Next Web 报道，这一检查对应 Claude Desktop 中名为 Umber Finch 的加密组件；Anthropic 在该组件被指具有间谍软件性质后已将其停用。报道称该组件可生成 136 个字段的报告，涉及硬件标识、TPM 与 Secure Boot 状态、代理和端口数据，以及键盘和鼠标输入计数。

**「社区讨论」** 评论区对这是否构成不当遥测存在明显分歧：有评论者认为未写入隐私政策可能违法，也有人反问它与其他应用的回传遥测有何不同。另有评论者批评加密可执行文件与 Anthropic 对用户的态度，并认为应直接公开检查步骤和受影响位置，而不是让用户运行下载的脚本。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.tomshardware.com/tech-industry/artificial-intelligence/anthropic-disables-hidden-claude-desktop-device-inspection-test-following-spyware-accusations-umber-finch-component-could-tally-keypresses-check-open-ports-and-scan-hardware-to-detect-misuse">Anthropic disables hidden Claude Desktop device -inspection test...</a></li>
<li><a href="https://thenextweb.com/news/claude-desktop-hidden-device-check-umber-finch-anthropic">Anthropic removes hidden Claude Desktop device check after criticism</a></li>

</ul>
</details>

**标签**: `#privacy`, `#telemetry`, `#security`, `#Claude Desktop`, `#open-source tool`

---

<a id="item-tech-news-8"></a>
### [中国通报针对 AI 开发环境的窃密挖矿木马](https://www.chinanews.com.cn/gn/2026/12-28/10755870.shtml) ⭐️ 7.0/10

中国国家计算机病毒应急处理中心等机构近日通报，境内发现一款针对 Windows 平台人工智能开发环境的木马，能够伪装成系统服务长期驻留后台，并利用本机 CPU 和 GPU 算力挖矿。该木马通过延时休眠、反调试等手段规避检测，可运行 7 款挖矿程序、挖掘 30 余个币种，并窃取 Claude Code、Cursor IDE、Telegram、Discord 以及 18 款浏览器中保存的登录凭据。现有通报未给出感染规模或样本指标，也尚无独立技术复核，因此目前属于安全机构的风险预警，而非经第三方验证的感染统计。

telegram · zaihuapd · 12月28日 06:00

**「背景」** 国家计算机病毒应急处理中心是承担计算机病毒预警与应急处置的机构，计算机病毒防治技术国家工程实验室也依托国家计算机病毒协同分析平台参与了此次发现。AI 编程助手、即时通信软件和浏览器通常会保存登录令牌或账号凭据，因此针对开发环境的木马会把这类本地存储作为窃取目标。

**「影响」** 对使用 Claude Code、Cursor IDE 或在浏览器中保存登录凭据的 Windows 开发者而言，若开发机被感染，相关账号和 AI 服务凭据可能已经暴露，应优先轮换凭据并检查异常的系统服务、CPU/GPU 占用和挖矿进程。由于通报没有提供感染规模与样本指标，现阶段难以据此判断具体哪些环境已被波及。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://www.guancha.cn/ZhengZhi/2026_12_28_914254.shtml">我 国 境 内 发 现针对AI 开 发 环 境 的 木 马 病 毒</a></li>
<li><a href="https://www.nodeloc.com/t/124679">[快讯] 我 国 境 内 发 现针对 人 工 智 能 开 发 环 境 的 木 马 病 毒 - NodeLoc</a></li>

</ul>
</details>

**标签**: `#cybersecurity`, `#malware`, `#AI coding tools`, `#credential theft`, `#cryptojacking`

---

<a id="item-tech-news-9"></a>
### [Cacti 严重漏洞：特定 nginx 配置下可免登录创建管理员](https://thehackernews.com/2026/12/critical-cacti-flaw-lets-attackers.html) ⭐️ 7.0/10

Cacti 网络监控工具 1.2.0 至 1.2.31 存在一个 CVSS 9.8 的严重漏洞，当 nginx 未先检查请求文件是否存在便把请求交给 PHP-FPM 时，攻击者无需登录即可创建永久管理员账户。该漏洞以 GHSA-qpc4-4j9q-wc9g 跟踪，研究人员已在实验室复现且概念验证代码已公开，但目前尚无修复版本、没有 CVE 编号，也未确认在野攻击。受影响部署需限制访问，并在 nginx 的 PHP 位置添加文件存在检查或设置 cgi.fix\_pathinfo=0，同时审查账户与 SNMP 字符串。

telegram · zaihuapd · 12月28日 13:57

**「背景」** Cacti 通常在 nginx 后由 PHP-FPM 处理请求；问题不在登录流程，而在于 nginx 可能把不指向实际文件的请求也转交给 PHP-FPM。只有省略“先确认文件存在”这一检查的配置才会触发该漏洞，因此影响范围取决于具体部署方式。

**「影响」** 在尚无修复版本的情况下，使用受影响配置的管理员需要把 nginx 配置缓解和访问限制作为当前的直接防护措施，并审计现有管理员账户及 SNMP 字符串，以排查可能已发生的未授权变更。

<details><summary>参考链接</summary>
<ul>
<li><a href="https://thehackernews.com/2026/12/critical-cacti-flaw-lets-attackers.html">Critical Cacti Flaw Lets Attackers Create Admin Accounts Without...</a></li>

</ul>
</details>

**标签**: `#Cacti`, `#security vulnerability`, `#nginx`, `#PHP-FPM`, `#open source`

---

## 科技博客

<a id="item-tech-blog-1"></a>
### [vLLM-Omni 为 MAGI-2 提供首日支持](https://vllm.ai/blog/2026-12-29-magi2-day0) ⭐️ 8.0/10

rss · vLLM Blog · 12月29日 00:00

**「背景」** MAGI-2 是 Sand.ai 的 482B 参数扩散 Transformer，可联合生成视频与立体声，其中 463.86B 为路由专家参数；如何在多 GPU 上承载专家、控制显存并加速长序列注意力，是部署的核心难题。

**「方案」** vLLM-Omni 按路由头切分专家：36 个 MoE 层各有 16 个路由头、每头 256 个专家并选 top-8，八路 Ulysses 下每个 worker 负责两个头及其 512 个专家；两次 all-to-all 在专家选择前后交换激活，使每个 token 每方向只传一个 512 维向量。在 8 张 B300 上，FlashInfer BF16 与 NVFP4 的峰值显存为 173.42 和 89.41 GiB，后者降低 48.4%，生成时间分别为 113.36 和 111.58 秒；但每配置只计时一次，作者不认为这 1.78 秒提速可复现，且 RGB 误差从 1.44 升至 7.23。Sol-Attn 对视频块做摘要、保留音频和文本块稠密，在 93,795 token 的算子测试中于两款 RTX GPU 取得 3.31–3.55 倍加速，但相对稠密注意力有明显数值差异。作者还发现更快的注意力会压缩预取窗口：H100 上 6.25% 的预取未及时完成，服务时间仍从 62.16 降至 39.81 秒；B200 把驻留层从 8 增至 22 虽减少 43.6% 权重流量，单步仅快 0.9%，初始拷贝却增加 608.7 ms。B300 端到端优化在 8 卡和 4 卡上分别将中位延迟降低 8.0% 和 19.8%，但布局随卡数改变，不能单独归因于 GPU 数量。

**「启示」** 作者表明，大 MoE 扩散模型可通过专家并行、低精度专家、选择性注意力和分层卸载落地，但显存、保真度、延迟与预取重叠彼此耦合；单次计时和未隔离变量的结果仍需谨慎看待。

**标签**: `#MoE inference`, `#diffusion models`, `#GPU memory optimization`, `#expert parallelism`, `#vLLM-Omni`

---

<a id="item-tech-blog-2"></a>
### [vime v0.4.0：跨硬件平台的强化学习训练提速](https://vllm.ai/blog/2026-12-29-vime-v0-4-0) ⭐️ 7.0/10

rss · vLLM Blog · 12月29日 00:00

**「背景」** 强化学习训练中，rollout 生成与策略更新交替进行；模型和集群扩大后，长序列生成中的权重同步、传输开销，以及训练与推理之间的概率不一致成为瓶颈。vime v0.4.0 针对这些环节改进并扩展硬件支持。

**「方案」** 分布式全异步 rollout 将请求调度、打分和样本过滤分散到多个 Ray 节点，由全局调度器从已完成样本组中组装训练批次；训练与生成重叠时，PipelineRL 暂停解码并保留请求状态与 KV cache，避免长响应在权重更新后重算前缀。作者用 2×16 颗 NPU 和 Qwen3.5-35B-A3B 跑 GRPO（全局批 256、16K 响应上限），单步 rollout 时间从 451.65 s 降至 383.24 s（−15.15%），端到端吞吐从 5,576 提升至 6,648 tokens/s（+19.22%）。权重更新接入 vLLM 原生 Weight Transfer 框架，将协调与张量传输解耦；稀疏增量同步在首次同步后逐位比较权重分片，只发送变化值与索引。在 Qwen3-30B-A3B 上，平均更新载荷从 56.87 GiB 降至 0.38 GiB（含索引，−99.33%），同步时间从 31.63 s 降至 12.58 s（−60.2%），且与完整 checkpoint 输出一致；作者指出当前未启用打包，仍有优化空间。在线投机解码让 DSpark、EAGLE3 草稿模型随策略在线训练，并把新权重直接推送给运行中的 vLLM 引擎；8 卡 Qwen3-30B-A3B、30 轮 GRPO 中，DSpark 将 rollout 与整步分别提速 2.02× 和 1.21×，EAGLE3 为 1.83× 和 1.13×。发布还提供 Weight Checker、Trace Replay、故障恢复，以及原生 Ascend NPU 支持和 ROCm 改进。

**「启示」** 作者的结果表明，把异步 rollout、稀疏增量同步和在线投机解码协同起来，可在保持权重一致性的同时显著缩短训练步；配套的诊断与恢复工具，则决定这些优化能否稳定用于多节点长任务。

**标签**: `#reinforcement learning`, `#vLLM`, `#speculative decoding`, `#weight synchronization`, `#distributed training`

---

## 财经新闻

<a id="item-finance-news-1"></a>
### [CNBC 发布 2026 年市场六图回顾](https://www.cnbc.com/2026/12/28/2026-markets-in-six-charts-sp-500-nvidia-oil-and-the-fed.html) ⭐️ 7.0/10

CNBC 在 12 月 28 日发布的 2026 年市场六图回顾中称，美联储在 9 月和 12 月各加息一次，将基准利率区间上调至 4.00%至 4.25%。

rss · CNBC Finance · 12月28日 17:31

**「背景」** 这是美联储自 2023 年以来首次加息，原因是通胀持续高于其 2%的目标。

**「影响」** 伊朗战争使霍尔木兹海峡航运量较战前骤降近 96%，美国汽油价格 3 月底升至每加仑 3.98 美元，圣诞前夕虽回落至 3.35 美元，仍比一年前高 50 美分，直接影响家庭出行成本。

**标签**: `#AI capex`, `#Federal Reserve`, `#oil shock`, `#S&P 500`, `#bitcoin`

---
{% endraw %}
