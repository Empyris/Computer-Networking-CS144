# Computer Networks: A Systems Approach（计算机网络：系统方法）· 行内双语

> **原书**：Larry L. Peterson, Bruce S. Davie, *Computer Networks: A Systems Approach*, Release Version 6.1（第 6 版开源发行版），2019-11-26。
> **本卷覆盖**：源文件 `Peterson网络_p001-020.pdf`，PDF 第 1–20 页 = 封面、空白页、目录（书页 i–ii）、PREFACE（书页 1–4）、Chapter 1 Foundation 起首至 §1.2.3 statistical multiplexing 前段（书页 5–16）。
> **切块约定**：每块以 `<!-- ===== pNNN ===== -->` 开头，NNN 为 **PDF 页码**；块内 `> 来源注` 一行给出该页对应的印刷页码与页眉、页脚信息。

**阅读约定**

1. 译文以中文为主体，术语首次出现写 `English（中文短注）`，此后正文只留 English 原词。
2. 网络四层术语与 CS144 讲义双语版保持一致，一律不意译：**application layer（应用层）/ transport layer（传输层）/ network layer（网络层）/ link layer（链路层）**。其余核心词同样保留：packet / frame / datagram / message / segment / socket / ACK / window / congestion control / flow control / routing / forwarding / MTU / ARP / DNS / TCP / UDP / IP / switch / router / host / channel / multiplexing / encapsulation / header / payload。
3. 行内公式用 `$...$`，块级公式用 ```math 围栏；不使用行间美元定界符，也不使用反斜杠方括号定界符。
4. 类型标签配色：<span style="color:#1f6feb;">**[Key Takeaway]**</span> 原书自带小结框；<span style="color:#117864;">**[definition]**</span> 定义；<span style="color:#6c3483;">**[example]**</span> 例子；<span style="color:#943126;">**[note]**</span> 原书脚注与插框。**自写内容一律绿色 `[译注]`，绝不占用上述任何颜色。**
5. 本卷不含习题（原书 Exercises 集中在各章末，本 20 页范围内无 `[exercise]` 块）。
6. 插图以 `[Figure N：它演示的是什么]` 保留；若该页只有图题、文字层无法复原拓扑与箭头顺序，明写「无法复原」并只给正文可核的部分，不编造。
7. 原文自身错误以 `†` 标记，并在该处给出判定依据。

---

<!-- ===== p001 ===== -->
> 来源注：PDF 第 1 页 = 封面（全页无页码）；页眉无，页脚为日期 `Nov 26, 2019`。

## 封面

**Computer Networks: A Systems Approach**（计算机网络：系统方法）

Release Version 6.1

Peterson and Davie

Nov 26, 2019

> **版本坐标**：这是 6th Edition 的 **Release Version 6.1**，即作者以「living document（活文档）」形式持续修订的开源发行版。与商业印刷的第 6 版相比，6.1 修订的是细节与勘误，章号与节号未重排——这一点很关键：CS144 的 reading 按节号引用（如 §5.2 Reliable Byte Stream），若版本间节号漂移，课程 reading 就会失效。

<span style="color:#1e8449;">**[译注]** 封面上只有三样东西可锚：书名、版本号、日期。值得在这里停下的是 **"A Systems Approach"** 这个方法名前缀——它不是副标题装饰，而是对全书组织方式的承诺：书不按「协议清单」组织，而按「设计问题 → 需求 → 机制 → 取舍」组织。判据在于目录：第 1 章是 Foundation（需求与架构），其后每章都先给 Requirements 再给具体协议；若换成协议大全式写法，章序会变成 OSI 自下而上的 physical → link → network，而本书把 End-to-End Protocols（第 5 章）放在 Congestion Control（第 6 章）之前，正是因为「端到端可靠字节流」这个需求先于「怎么控制拥塞」这个优化问题。

**消失测试**：抽掉「systems approach」这条组织原则，第 1 章会退化为术语表（layer / protocol / service 三个词的定义），读者拿到 §5.2 TCP 时无法回答「为什么 TCP 的 window 既是 flow control 又是 congestion control 的载体」——因为这个问题只能在「需求 → 机制」的框架里提出。

**落点**：§1.2 Requirements（本卷 p013 起）；§1.3 Architecture（本卷 p020 起，续见下一卷）。CS144 课程的对应位置是 Lecture 1–2 的「the Internet is a system of systems」，以及 Lab1–Lab3 逐层加代码的顺序。</span>

---

<!-- ===== p002 ===== -->
> 来源注：PDF 第 2 页 = 空白页（版式留白，位于封面与目录之间）；文字层为空。

本页为空白页，无内容。

---

<!-- ===== p003 ===== -->
> 来源注：PDF 第 3 页 = 目录第 1 页（书页 i）；页脚 `i`；页眉 `TABLE OF CONTENTS`。

## TABLE OF CONTENTS（目录，第 1 页）

**1 Foundation**（基础）— 5
　1.1 Applications — 6
　1.2 Requirements — 9
　1.3 Architecture — 21
　1.4 Software — 31
　1.5 Performance — 37

**2 Direct Links**（直连链路）— 47
　2.1 Technology Landscape — 48
　2.2 Encoding — 51
　2.3 Framing — 54
　2.4 Error Detection — 59
　2.5 Reliable Transmission — 65
　2.6 Multi-Access Networks — 77
　2.7 Wireless Networks — 83
　2.8 Access Networks — 95

**3 Internetworking**（网络互联）— 103
　3.1 Switching Basics — 104
　3.2 Switched Ethernet — 116
　3.3 Internet (IP) — 125
　3.4 Routing — 151
　3.5 Implementation — 169

**4 Advanced Internetworking**（高级网络互联）— 179
　4.1 Global Internet — 180
　4.2 IP Version 6 — 190
　4.3 Multicast — 200
　4.4 Multiprotocol Label Switching — 210
　4.5 Routing Among Mobile Devices — 221

**5 End-to-End Protocols**（端到端协议）— 229
　5.1 Simple Demultiplexor (UDP) — 230
　5.2 Reliable Byte Stream (TCP) — 233
　5.3 Remote Procedure Call — 260
　5.4 Transport for Real-Time (RTP) — 276

<span style="color:#1e8449;">**[译注]** 这半页目录是整个学期的时间表。**第 5 章 §5.2 Reliable Byte Stream (TCP) 占 233–259 共 27 页**，是全书单节篇幅最长的一块，也正好压在 CS144 的 Lab1–Lab4 上：Lab1 的 `ByteStream`（把乱序到达的子串拼成有序字节流）对应 §5.2 里 sequence number 与 reassembly 的处理；Lab2 的 TCP receiver 对应 acknowledgement 与 window advertisement；Lab3 的 TCP sender 对应 retransmission timer 与 sliding window；Lab4 的 connection management 对应三次握手与状态机。**第 6 章 Congestion Control（287 起）却在 CS144 的 lab 范围之外**——这是最容易误判的地方，见 p004 那条注。

**消失测试**：不知道 §5.2 = 233–259 这个区间，读 CS144 时会把讲义里的 `seqno` / `ackno` / `window size` 当成 lab 自定义的概念，而不知道教材已经在 27 页里把「为什么 window 必须由接收端公告」讲完了；后果是 Lab2 的 `window_size()` 会写成写死 64000 的常数，而 `Recv` 的容量检查失效。

**落点**：§5.2（书页 233）；CS144 Lab1 `byte_stream.cc` / Lab2 `tcp_receiver.cc` / Lab3 `tcp_sender.cc`；本机已有 CS144 讲义双语版可作为对照，术语以本卷的 application layer / transport layer / network layer / link layer 为准。</span>

---

<!-- ===== p004 ===== -->
> 来源注：PDF 第 4 页 = 目录第 2 页（书页 ii）；页脚 `ii`。

## TABLE OF CONTENTS（目录，第 2 页）

**6 Congestion Control**（拥塞控制）— 287
　6.1 Issues in Resource Allocation — 288
　6.2 Queuing Disciplines — 296
　6.3 TCP Congestion Control — 301
　6.4 Advanced Congestion Control — 311
　6.5 Quality of Service — 323

**7 End-to-End Data**（端到端数据）— 341
　7.1 Presentation Formatting — 342
　7.2 Multimedia Data — 355

**8 Network Security**（网络安全）— 373
　8.1 Trust and Threats — 374
　8.2 Cryptographic Building Blocks — 375
　8.3 Key Predistribution — 383
　8.4 Authentication Protocols — 389
　8.5 Example Systems — 395

**9 Applications**（应用）— 415
　9.1 Traditional Applications — 416
　9.2 Multimedia Applications — 437
　9.3 Infrastructure Applications — 449
　9.4 Overlay Networks — 461

<span style="color:#1e8449;">**[译注]** 目录下半页很容易被读成「后面还有四章，慢慢来」，但这里真正要标出的是**第 6 章与 CS144 Lab3 的边界**。CS144 的 TCP sender 只要求实现「基于 window 的发送与超时重传」，**不要求实现 congestion control**：lab 里没有一个地方要你维护 `cwnd`（拥塞窗口）。第 6 章 §6.3 讲的 AIMD 与慢启动，是端主机在**没有网络反馈**的前提下靠丢包/延迟推断拥塞的一整套启发式；把它误当成 Lab3 的必做项，会让你在 `tcp_sender.cc` 里塞一个没人调用的 `cwnd` 变量，而真正的 lab 判据（`bytes_in_flight()` 与 `window_size()` 的关系、`tick()` 的超时翻倍）反而没写对。

**判据的量化形式**：发送窗口实际受限量为

```math
\text{send\_window} = \min\big(\text{cwnd},\ \text{rwnd}\big),
```

其中 rwnd 由接收端公告（Lab2/Lab4）、cwnd 由拥塞控制算法维护（第 6 章）。Lab3 只测 rwnd 那一半；抽掉 cwnd 这一项，Lab3 全部测试仍应通过——如果通不过，说明你把 rwnd 的逻辑写进了本不属于它的位置。这个「抽掉仍成立」的检验，就是判断某个机制是否属于当前 lab 范围的最快办法。

**落点**：§6.3 TCP Congestion Control（书页 301）与 §5.2 的 window 机制（书页 233）；CS144 Lab3 的 `TCPSender::fill_window()` / `tick()` 两个函数；对照 CSAPP 第 11 章「socket 与阻塞 I/O」理解发送缓冲区为何不是无限大。</span>

---

<!-- ===== p005 ===== -->
> 来源注：PDF 第 5 页 = PREFACE 首页（书页 1）；页眉 `PREFACE`；页脚 `1`。

## PREFACE（前言）

自《Computer Networks: A Systems Approach》第 5 版出版以来已近十年。这些年变化很大，最显著的是 cloud（云）与 smartphone app（智能手机应用）的爆发式涌现。从许多方面看，这让人想起 1996 年我们出版本书第 1 版时，Web 对 Internet 正在产生的剧烈影响。†

> † 原文作 "the dramatic **affect** the Web was having"；此处 affect 应为 effect（名词）。这是全书反复出现的同一处拼写互换（另一例见 p014 附近 "the impact ... affect"），不影响语义。

第 6 版适应了时代，但把 **Systems Approach** 保持为它的北极星。概括来说，我们在四个方面更新与改进了这个新版本：

- 我们刷新了例子以反映世界的当前状态。这包括删除过时的东西（例如 dial-up modem，拨号调制解调器），改用流行应用（例如 Netflix、Spotify）来引出正在讨论的问题，并更新数字以代表当代技术的水平（例如 10-Gbps Ethernet）。
- 我们把「导致 multicast、real-time video streaming、quality-of-service 这些技术出现的原始研究」与「如今已为人熟知的 GoToMeeting、Netflix、Spotify 这类 cloud 应用」之间的点连了起来。这与我们强调**设计过程而非只看最终结果**一脉相承——在今天这一点尤其重要，因为 Internet 的很大一部分主要以专有商业服务的形式提供。
- 我们把 Internet 放进 Cloud 的更大背景中，同样重要的是，放进塑造 Cloud 的商业力量背景中。这对全书呈现的技术细节影响很小，但它在每章末尾新增的 **Perspective** 一节里得到讨论。我们希望这一讨论的一个副产品，是培养对 Internet 持续演化及其所代表的创新机会的理解。
- 我们把网络设计的重要原则提炼成贯穿全书的 **Key Takeaways**（要点）。每条 takeaway 都是一句简明的陈述，或是一条通用的系统设计规则，或是一个基本的网络概念，取材于其上下文中的例子。在教学法上，这些 takeaway 对应本书的高层学习目标。

<span style="color:#1f6feb;">**[Key Takeaway]**</span> 上面四条里，真正具有机制意义的是第三条与第四条：**Perspective** 把「技术为什么这样演化」写进书里，**Key Takeaways** 把每节的结论压缩成一句可被检验的设计规则。这两者都不是装饰——它们是这本 489 页的书能被当作一学期课程主干的原因。

<span style="color:#1e8449;">**[译注]** 前言的这四条更新里，只有第 4 条会影响你**怎么读**这本书，其余三条只影响**读什么例子**。Key Takeaways 的作用可以用一句话判据表达：**每条 takeaway 必须能独立成一条可被反驳的设计规则**，否则它就是章节摘要而不是 takeaway。例如本卷 p018（书页 14）那条「a network can be constructed from a nesting of networks」，可以被反驳的版本是「网络必须递归可组合：任取两个网络，用一个节点把它们连起来仍是网络」——这条一旦不成立，internetwork（网络之网络）的整套递归构造就崩掉，第 3 章 Internetworking 的前提也就没了。

**消失测试**：如果没有 Key Takeaways 这一层抽象，读者面对的是 9 章 ≈ 300 个具体协议决策；要回答「QUIC 为什么把可靠传输从内核搬到用户态」这类问题，只能靠记忆比对，而不能沿「哪条设计规则被放松了」这条线索回溯。反过来，有了这层规则，第 5 章新增的 QUIC 小节就落在一个可判定的位置上：它改变了「可靠字节流必须由 OS 提供」这条假设。

**落点**：全书 Key Takeaways 的分布可用 `grep -c "Key Takeaway"` 统计（本书每节末一条）；方法论上对应第 1 章 §1.2 的六条 requirements（本卷 p009–p020）。</span>

---

<!-- ===== p006 ===== -->
> 来源注：PDF 第 6 页 = PREFACE 续页（书页 2）；页脚 `2 TABLE OF CONTENTS`。

更具体地说，第 6 版包含以下主要变化：

- 第 1 章新增 Perspective 一节，引出反复出现的 **Cloudification**（云化）主题。
- 新增 §2.8 描述 Access Network（接入网），包括 Passive Optical Networks（PON，无源光网络）与 5G 的 Radio Access Networks（RAN，无线接入网）。
- 重构了 §3.1（Switching Basics）与 §3.2（Switched Ethernet）之间的主题分布，扩充了 VLAN 的覆盖。
- §3.5 更新，纳入 White-Box Switches（白盒交换机）与 Software-Defined Networks（SDN，软件定义网络）的描述。
- 第 3 章新增 Perspective 一节，描述 VXLAN 以及 overlay（覆盖网）在 Cloud 中的作用。
- 重构了 §4.1（Global Internet）与 §4.2（IP Version 6）之间的主题分布。
- 第 4 章新增 Perspective 一节，描述 Cloud 如何影响 Internet 的结构。
- §5.2 扩充，加入对 QUIC 的讨论。
- §5.3 扩充，加入对 gRPC 的描述。
- §6.3 与 §6.4 更新，加入对 TCP CUBIC、DCTCP 与 BBR 的描述。
- §6.4 扩充，加入对 Active Queue Management（AQM，主动队列管理）的描述。
- §7.1 扩充，加入对 Protocol Buffers 的描述。
- §7.2 扩充，加入对 HTTP Adaptive Streaming（HTTP 自适应流）的描述。
- 新增 §8.1，引出 Threats 与 Trust 的对偶关系。
- 重构了 §8.3（Key Predistribution）与 §8.2（Authentication Protocols）之间的主题分布。†

> † 原文写作 "Sections 8.3 (Key Predistribution) and 8.2 (Authentication Protocols)"，节号倒序排列；按正文实际顺序应为 8.2 在前、8.3 在后。这只是列举顺序问题，但读者若按此处描述去找「8.2 里的 Key Predistribution」会找不到。

- 第 8 章新增 Perspective 一节，描述 Decentralized Identity Management（去中心化身份管理）与 Blockchain（区块链）的作用。
- §9.1 更新，加入对 HTTP/2 的描述，并讨论 REST、gRPC 与 Cloud Services。
- §9.3 扩充，加入对现代 Network Management Systems 的描述，包括 OpenConfig 与 gNMI 的使用。

<span style="color:#1e8449;">**[译注]** 这 17 条变更清单里，**只有两条会改变你已有的 CS144 心智模型**，其余都是内容增补。第一条是 **§5.2 加入 QUIC**：CS144 教你的是「可靠字节流由内核的 TCP 提供，应用通过 socket 使用」；QUIC 把重传、流控、甚至部分连接管理搬到用户态库（如 Chromium 的 QUICHE），于是 transport layer 的实现位置从 kernel 变成了 application-linked library。第二条是 **§3.5 加入 White-Box Switches 与 SDN**：CS144 Lab6 里你写的是一个固定转发表的 IP router，而 SDN 把转发表的**生成**从路由器自身的分布式算法（第 3.4 节）搬到一个中心控制器——这两件事的改变量正好是「控制平面与数据平面分离」，对应本卷 p018 起讲的 routing 与 forwarding 的区分。

**可判定的判据**：判断一条变更是否触及模型，看它是否改变了「哪个组件持有哪份状态」。QUIC 把 congestion control 的 `cwnd` 状态从内核 socket 搬到用户进程，SDN 把路由表从每台交换机搬到控制器——两者都改变了状态归属；而「加入 Protocol Buffers 的描述」只是序列化格式的例子替换，状态归属未变。

**落点**：§3.5（书页 169）、§5.2 QUIC 小节（书页 233 起，具体位置以正文标题为准）；CS144 Lab5/Lab6 的网络接口与路由器；对照第 3 章 §3.4 Routing 理解「分布式 vs 集中式」的对偶。</span>

---

<!-- ===== p007 ===== -->
> 来源注：PDF 第 7 页 = Acknowledgements（书页 3）；页脚 `TABLE OF CONTENTS 3`。

## Acknowledgements（致谢）

我们要感谢以下人士对新增内容的帮助：

- Larry Brakmo：TCP Congestion Control
- Carmelo Cascone：White-Box Switches
- Charles Chan：White-Box Switches
- Jude Nelson：Decentralized Identity
- Oguz Sunay：Cellular Networks
- Thomas Vachuska：Network Management

以及以下各位（github 用户）的各类贡献与缺陷修复：

- Mohammed Al-Ameen
- Andy Bavier
- Manuel Berfelde
- Chris Goldsworthy
- John Hartman
- Diego López León
- Matteo Scandolo
- Mike Wawrzoniak
- (spacewander)
- Arnaud (arvdrpoo)
- Desmond (kingdido999)
- Guo (ZJUGuoShuai)
- Hellman (eshellman)
- Xtao (vertextao)
- Mike Appelman
- Seth (springbov)

最后，我们要感谢以下审阅者提出的许多有益评论与建议。他们的影响是显著的。

- Mark J. Indelicate，Rochester Institute of Technology
- Michael Yonshik Choi，Illinois Institute of Technology
- Sarvesh Kulkarni，Villanova University
- Alexander L. Wijesinha，Towson University

Larry & Bruce
2019 年 11 月

<span style="color:#1e8449;">**[译注]** 这一页在阅读上通常被跳过，但对这本以 GitHub 托管的开源教材而言，致谢名单是一条**可用的技术线索**：它按主题点名了新增内容的作者，等价于一份「哪一节是后来加进来的」索引。具体地，"Larry Brakmo: TCP Congestion Control" 这条指向 §6.3 的 CUBIC/BBR 增补（Brakmo 本人是 TCP Vegas 的作者之一，1994 年那篇论文是 delay-based congestion control 的源头）；"Oguz Sunay: Cellular Networks" 指向 §2.8 的 5G RAN。判据是：当你在 §6.3 读到 BBR 的瓶颈带宽估计时，知道它不是教科书作者的第一手工作，而是一位 TCP 研究者的投稿，因此该处的表述会更贴近实现而非教学顺序。

**消失测试**：没有这页，你仍然能读完全书；但你会少一条「哪一节与全书其他部分的年代不同」的线索——尤其在第 1 章的 1996 年话语与第 6 章的 BBR（2016）之间，读者容易误以为全书同代。

**落点**：§6.3（书页 301）的 CUBIC/BBR 段落；§2.8（书页 95）的 5G RAN。开源发行版的 GitHub issue 与 commit 历史是比致谢更细的一手索引（A 级来源）。</span>

---

<!-- ===== p008 ===== -->
> 来源注：PDF 第 8 页 = 空白页（书页 4），仅页眉与页脚；文字层只有两行重复的页眉/页脚。

本页为空白页，无正文内容（原书版式留白，用于让第 1 章从右手页起排）。

---

<!-- ===== p009 ===== -->
> 来源注：PDF 第 9 页 = 第 1 章首页（书页 5）；页眉 `CHAPTER ONE / FOUNDATION`；页脚 `5`。

# 第 1 章 FOUNDATION（基础）

> *I must create a System, or be enslav'd by another Man's; I will not Reason and Compare: my business is to Create.*
> ——William Blake（我必须造出一个系统，否则就要被别人的系统奴役；我不去推理与比较：我的事业是创造。）

## Problem: Building a Network（问题：造一个网络）

假设你想造一个计算机网络，它要有可能扩展到全球规模，并支撑从 teleconferencing（远程会议）、video on demand（视频点播）、electronic commerce（电子商务）、distributed computing（分布式计算）到 digital libraries（数字图书馆）这样多样的应用。哪些现成技术可以作为底层的 building block（积木），你又该设计什么样的软件架构，把这些积木整合成一个有效的通信服务？回答这个问题就是本书的首要目标——描述可用的建筑材料，然后展示如何从地面起步（from the ground up）把它们搭成一个网络。

在我们理解如何设计一个计算机网络之前，首先应当就「计算机网络究竟是什么」达成一致。曾经，"network" 一词指的是把哑终端（dumb terminal）接到大型机（mainframe）上的那组串行线路。其他重要的网络还包括语音电话网（voice telephone network）与用于分发视频信号的有线电视网（cable TV network）。这些网络的共同点是：它们专门处理某一种数据（击键、语音或视频），并且通常连接专用设备（终端、听筒、电视机）。

那么，把计算机网络与这些其他类型的网络区分开的是什么？**计算机网络最重要的特征大概是它的 generality（通用性）。** 计算机网络主要由通用可编程硬件（general-purpose programmable hardware）构成，而且它们不为某个特定应用（例如打电话或传送电视信号）做优化。相反，它们能够承载许多不同类型的数据，并支持宽广且不断增长的应用范围。今天，计算机网络的职能已在很大程度上接管了以往由单一用途网络承担的功能。本章考察计算机网络的一些典型应用，并讨论「想支持这些应用的网络设计者」必须意识到的 requirements（需求）。

一旦我们理解了需求，接下来怎么做？幸运的是，我们并不是在造第一个网络。前人已经走过——其中最著名的是缔造 Internet 的那个研究者群体。我们将用 Internet 积累的丰富经验来指导自己的设计。这些经验凝结在一个 network architecture（网络架构）之中：它指明了可用的硬件与软件组件，并展示了如何把它们编排成一个完整的网络系统。

<span style="color:#1e8449;">**[译注]** 这一页给出的唯一**可判真假**的命题是「generality 是计算机网络区别于其他网络的特征」，而它支撑的是全书后续所有复用决策。把这条命题写成量：设网络需承载 $m$ 种应用、$n$ 种物理介质，则**专用网络**的方案数是「一种应用一张网」即 $m$ 张网、每张只认一种介质；**通用网络**的方案数是一条公共的 packet 接口，介质差异被压到最底层的 link layer。前者的维护成本随 $m$ 线性增长，后者近似常数——这就是 packet switching 经济性的来源，而不是「效率」这个空词。

**消失测试**：抽掉 generality，回到电话网那种按应用特化的设计，则新增任何一种数据类型（例如把视频从模拟信号换成 IP 分组的流）都要新建一张网并新建一套交换设备；对应到今天的实践，就是每次换应用都要重做物理层，视频会议不可能复用网页浏览的链路。

**落点**：§1.2.2 Scalable Connectivity（本卷 p014）与 §1.2.3 Cost-Effective Resource Sharing（本卷 p018）；CS144 的对应点是 Lecture 1「the hourglass / narrow waist」与 Lab0 里「所有应用都通过 socket 访问同一套网络」这一事实；跨学科坐标是 6.042J 的 counting（乘积 vs 线性增长）。</span>

<span style="color:#1e8449;">**[译注]** 本页末段那句「用 Internet 的经验指导设计」不是修辞，它决定了这本书的**来源等级**：全书几乎所有机制都以真实协议为样本（ARPANET 的 TCP、Ethernet 的 CSMA/CD、ATM 的 cell），因此读者可以随时回到 RFC 与源码核对。这与「先讲抽象模型再举例子」的教材相反——本书是先有实物、再抽原则。判断一处内容是否属于这类「实物抽样」有个简单测试：看它能不能被一个 `文件:行` 或一份 RFC 号定位。§5.2 的 TCP 能（RFC 9293 的 `tcp_input.c` 逻辑），而 §1.3 的 OSI 七层不能（它是 ISO 7498 的参考模型，没有任何 OSI 网络在运行——原书在 p028 自己承认了这一点）。

**消失测试**：如果把「以真实协议为样本」换成「以理想模型为样本」，第 2 章的 stop-and-wait 与 sliding window 就不会带上「sender 在重传时要不要翻倍超时」这类实现细节，读者写 Lab3 时会漏掉 `tick()` 里的 RTO doubling，导致 `tick()` 测试全线失败。

**落点**：§2.5 Reliable Transmission（书页 65）；CS144 Lab3 的 `tick()` 与非对称重传；一手来源是 RFC 9293（TCP）与 RFC 5681（congestion control），属 A 级。</span>

---

<!-- ===== p010 ===== -->
> 来源注：PDF 第 10 页 = 第 1 章（书页 6）；页脚 `6 Chapter 1. Foundation`。

除了理解网络如何建造，理解网络如何被**运营或管理**、以及网络应用如何被**开发**，也正变得越来越重要。我们几乎所有人现在都在家里、办公室、有时在车里拥有计算机网络，所以运营网络不再是少数专家的事。而随着智能手机的普及，这一代人中从事网络应用开发的人数比过去多得多。因此我们需要从多个视角来考虑网络：建造者（builders）、运营者（operators）、应用开发者（application developers）。

为了让读者走上「理解如何建造、运营与编程一个网络」的道路，本章做四件事。第一，它探究不同应用与不同人群对网络提出的 requirements。第二，它引入 network architecture 这一观念，为全书其余部分奠定基础。第三，它介绍实现计算机网络时的一些关键要素。最后，它指出用于评价计算机网络性能的关键度量（metrics）。

### 1.1 Applications（应用）

大多数人通过 Internet 的应用来认识它：World Wide Web、email、social media、streaming music or movies、videoconferencing、instant messaging、file-sharing，仅举数例。也就是说，我们是以网络**用户**的身份与 Internet 交互的。Internet 用户是「以某种方式与 Internet 交互」的最大一类人群，但还有若干其他重要的群体（constituencies）。

有一群人是**创造应用**的——近年来这群人大幅扩张，因为强大的编程平台与新设备（如智能手机）创造了快速开发应用并把它们带向大市场的新机会。

然后是**运营或管理网络**的人——这多半是幕后工作，但它至关重要，而且往往非常复杂。随着家庭网络的普及，越来越多的人也在（哪怕只是很小程度地）成为网络运营者。

最后是**设计与建造构成 Internet 的设备与协议**的人。这最后一个群体是诸如本书这类网络教材的传统目标读者，也将继续是我们的主要着眼点。不过全书我们也会考虑应用开发者与网络运营者的视角。

考虑这些视角将使我们更好地理解网络必须满足的多样需求。应用开发者如果理解底层技术如何工作、如何与应用交互，也能做出更好的应用。因此，在我们着手弄清如何建造网络之前，先更贴近地看看今天的网络所支持的应用类型。

<span style="color:#1e8449;">**[译注]** 这段把读者分成三类，其实际用途是**决定你读每一节时要问哪个问题**：建造型读「这个机制怎么实现」（→ 源码与 Lab），运营型读「这个机制失效时怎么定位」（→ 状态、日志、计数器），开发型读「这个机制向我承诺什么语义」（→ API 与契约）。三者对同一段文字问的问题不同，混着读就会两头落空。以 §1.2.4 的 reliable message delivery 为例：开发者只需要知道「要么全收到要么报错」，建造者要关心重传定时器怎么设，运营者要关心丢包率突增时如何区分「链路坏」与「拥塞」。

**可判定的判据**：一个机制是否属于你当前视角，看它是否出现在你的**可观测面**上。开发者能观测到的只有 socket 调用返回值与 errno；运营者能观测到接口计数器（`netstat -s` 里的 retransmit、`/proc/net/snmp` 里的 InErrs）；建造者能观测到的是寄存器和缓冲区。三者不重叠。

**消失测试**：如果不区分视角，CS144 的 Lab5 会变成灾难——网络接口（`NetworkInterface`）既面向「上层给 datagram」的开发者契约，又面向「下层收发 frame」的建造细节，混在一起写就会出现「把 frame 当 datagram 直接投递给上层」的经典错误，导致 ARP 应答被当成 IP 分组解析。

**落点**：§1.2.4 Support for Common Services（下一卷 p017 起）；CS144 Lab5/Lab6；CSAPP 第 11 章对「应用可见的 socket 语义 vs 内核实现」的划分是同一区分的另一处实例。</span>

<span style="color:#1e8449;">**[译注]** 「大多数人以用户身份与 Internet 交互」这句话之后紧跟的三段其实是**需求来源的分类学**，而不是社会观察。它对本书结构有一处硬约束：既然三类人提出的 requirement 会冲突，网络架构就必须提供一个**分派机制**，让不同需求落到不同的层。这正是 §1.3 要用 layering 的原因——layering 不是美学，而是冲突消解的手段：应用开发者要的是丰富的语义（可靠、有序、加密），建造者要的是每跳最快的转发（无尽头的重传、无状态），两者的需求被强制分到 transport layer 与 network layer 两层里各自满足。

**消失测试**：抽掉这层分派，把可靠性做进路由器（即让 network layer 保证可靠传输），则每一跳都要维护重传缓冲与序号，路由器状态从 $O(1)$ 变成 $O(\text{连接数})$，核心网的可扩展性直接崩掉——这正是 end-to-end argument 的反面，也是第 5 章把可靠性放在端主机的原因。

**落点**：§1.3.1 Layering and Protocols（本卷 p021 起）与 §1.3.5 Internet Architecture（下一卷 p029）；CS144 Lab6 的路由器只做 forwarding，不维护任何连接状态，可作为这条判据的实物证据。</span>

---

<!-- ===== p011 ===== -->
> 来源注：PDF 第 11 页 = 第 1 章（书页 7）；页脚 `1.1. Applications 7`。

#### 1.1.1 Classes of Applications（应用的类别）

World Wide Web 是那个把 Internet 从「主要由科学家与工程师使用的、有点冷门的工具」推成今日主流现象的应用。Web 本身已成为如此强大的平台，以至于许多人把它与 Internet 混为一谈；而把 Web 说成**单个**应用也多少有些牵强。

在其基本形态中，Web 呈现一个直觉上简单的界面。用户浏览满是文字与图形对象的页面，点击他们想进一步了解的对象，相应的新页面就出现了。大多数人也知道，在表象之下，页面上每个可选中对象都绑定着「下一个要查看的页面或对象」的一个标识符。这个标识符称为 **Uniform Resource Locator（URL，统一资源定位符）**，它提供了一种标识「你从浏览器里可能查看的所有对象」的办法。例如，

`http://www.cs.princeton.edu/llp/index.html`

是介绍本书作者之一的一个页面的 URL：字符串 `http` 表示应当使用 **Hypertext Transfer Protocol（HTTP，超文本传输协议）** 来下载该页面，`www.cs.princeton.edu` 是提供该页面的机器名，`/llp/index.html` 唯一标识 Larry 在该站点上的主页。

然而大多数 Web 用户并不知道的是：仅仅点击这样一个 URL，Internet 上可能就要交换**十几条 message**；如果网页很复杂、嵌入了大量对象，交换的条数还要多得多。这些 message 交换包括：

- 最多 **6 条 message** 用于把服务器名（`www.cs.princeton.edu`）翻译成它的 **Internet Protocol（IP）** 地址（`128.112.136.35`）；
- **3 条 message** 用于在你的浏览器与该服务器之间建立一条 **Transmission Control Protocol（TCP）** 连接；
- **4 条 message** 用于你的浏览器发出 HTTP "GET" 请求、服务器用被请求的页面响应（并且双方各自确认收到对方的那条 message）；
- **4 条 message** 用于拆除这条 TCP 连接。

当然，这还不包括 Internet 节点整天为彼此交换的成千上万条 message——那些 message 只是为了让彼此知道「自己存在、且准备好提供网页、把名字翻译成地址、把 message 向最终目的地转发」。

Internet 另一个广泛流行的应用类别是投递「流式（streaming）」音频与视频。video on demand 与 Internet radio 这类服务使用这项技术。虽然我们常常从一个网站开始发起一次 streaming session，但音频与视频的投递与「取一个纯文字加图片的简单网页」有一些重要差别。例如，你往往并不想先把整个视频文件下载完（这个过程可能要几分钟）再去看第一幕。streaming audio and video 意味着 message 从发送者到接收者的传递要更及时，接收者在到达时基本上就一边显示视频或播放音频。

<span style="color:#1e8449;">**[译注]** 这是全章信息密度最高的一段：它把「点一个链接」拆成 $6+3+4+4 = 17$ 条 message。**最值得挂上去的是 CS144 Lab0**：Lab0 要你写 `webget`，做的事正是「解析 URL → 建 TCP 连接 → 发 GET → 读响应 → 关闭」。教材这段给了这五步的报文账本，于是 lab 里那些看似莫名其妙的等待就有了归因——连接建立占 3 条（SYN / SYN-ACK / ACK），也就是 **1 个 RTT**；拆除占 4 条（FIN、ACK、FIN、ACK，可合并成 3 条），又是 1 个 RTT。所以一次不带缓存的 `webget`，首字节时间至少是

```math
T_{\text{first byte}} \;\ge\; T_{\text{DNS}} + 1\,\text{RTT} + T_{\text{server}},
```

DNS 那 6 条若缓存未命中，按迭代解析（root → TLD → 权威）三层各一次往返计算，就接近 $3$ 个 RTT。这条不等式解释了为什么 HTTP keep-alive 与 DNS 缓存是第一代 Web 性能优化里最划算的两项：前者省掉 1 个 RTT，后者直接删掉 $T_{\text{DNS}}$ 这一项。

**消失测试**：如果不做这份报文账本，Lab0 的 `webget` 超时后就无从判断是 DNS、握手还是服务器慢；更实际地，你在 Lab4 写 `TCPConnection` 时会以为「关闭」只是一次 FIN，而实际要覆盖 FIN_WAIT/TIME_WAIT 的多报文交换。

**落点**：§9.1 Traditional Applications（书页 416，HTTP 细节）与 §9.3.1 DNS（书页 449）；CS144 Lab0（`webget`）、Lab4（连接关闭）；一手来源是 RFC 9110（HTTP 语义）与 RFC 1034/1035（DNS）。</span>

<span style="color:#1e8449;">**[译注]** 这段的「6 条 DNS message」需要一个限定语，否则读者会把它当成典型值去核对。用 UDP 的 DNS 单次查询-应答只有 **2 条**；要到 6 条，得是缓存未命中且解析器逐层向上问（root、TLD、authoritative 各一次往返）。原文用 "up to six messages" 表达的是上界，不是均值——这个区别在测量上很要命：如果你在 Lab0 里观测 `webget` 的耗时并按 6 条报文的固定成本建模，缓存命中时（2 条）你会把 2 个 RTT 的差额错误归给「服务器慢」。

**可算的方向性判断**：局域网内 RTT ≈ 0.2 ms 时，6 条 vs 2 条 DNS 的差额是 $2\,\text{RTT} \approx 0.4$ ms，可忽略；跨洋 RTT ≈ 150 ms 时同一差额是 $300$ ms，比一次 TCP 握手还贵一倍——这正是 DNS 缓存（TTL 通常 300–86400 s）在广域上比在局域上重要得多的原因，也是原文脚注 1 说「300 ms 是电话通话可容忍的往返延迟上界」的同一量级。

**落点**：§9.3 Infrastructure Applications（书页 449）；RFC 1035 的 recursion 描述；本页脚注 1（human factors：300 ms 上界、100 ms 很好）。</span>

> <span style="color:#943126;">**[note]**</span> 脚注 1：并非真的「尽可能快」……人因（human factors）研究表明，在人们开始抱怨之前，电话通话中可容忍的往返延迟上限约为 300 ms 是合理的；而 100 ms 的延迟听起来已经很好。

---

<!-- ===== p012 ===== -->
> 来源注：PDF 第 12 页 = 第 1 章（书页 8），本页整页为插图；页脚 `8 Chapter 1. Foundation`。

[Figure 1.1：一张**多媒体应用**的界面截图，演示「视频会议（videoconferencing）作为一类网络应用长什么样」——图中有参与者的视频画面与旁侧的信息面板。]

> **无法复原说明**：本页在源 PDF 中只有图题一行文字，图像本身未进入文字层。截图内的具体控件、参与者姓名、分辨率等细节无法从文字层复原，故不描述。正文可核的部分只有一句：这是「一个此类系统的例子」（"An example of one such system is shown in Figure 1.1"），指 1990 年代初以来在 Internet 上运行的视频会议工具中的一款商业产品。

<span style="color:#1e8449;">**[译注]** 图 1.1 被单独排成整页，这个版式选择本身是本页唯一可讨论的判断。插图独立成页的代价是正文被打断一页，收益是图能以足够尺寸呈现「多媒体界面」这种细节不可缩小的内容。对读者的实际影响是：**别把这张图当作技术图去读**——它没有拓扑、没有箭头、没有时间轴，唯一的信息是「视频会议这类应用在界面上是多个视频窗口 + 元信息」。真正承载机制的图是 p016 的 Figure 1.3（switched network）与 p017 的 Figure 1.4（interconnection of networks），那两张才有节点与链路。

**消失测试**：如果删掉图 1.1，正文论证不受影响（它只是举例）；但如果删掉 p016/p017 的两张拓扑图，§1.2.2 关于「直接连通 vs 间接连通」的论证就失去载体，读者会误以为 switch 与 router 的区别只是名字不同。

**落点**：§1.1.1（本页所属节）；§1.2.2 Scalable Connectivity（本卷 p014–p017）；CS144 里与之对应的「应用层长什么样」的位置是 Lab0 的 `webget`——同样是应用视角，同样不涉及协议内部。</span>

---

<!-- ===== p013 ===== -->
> 来源注：PDF 第 13 页 = 第 1 章（书页 9）；页脚 `1.2. Requirements 9`。

运行在 Internet 上的视频会议工具从 1990 年代初就已存在，但在最近几年获得了广泛使用，市场上已有若干商业产品。这类系统的一个例子如图 1.1 所示。正如下载一个网页所涉及的比表面看到的多一点，视频应用也是如此。例如，把视频内容装进一个相对低带宽的网络，或者确保视频与音频保持同步并按时到达以获得良好的用户体验，都是网络与协议设计者必须操心的问题。我们将在本书后面考察这些问题以及许多其他与多媒体应用相关的问题。

虽然只是两个例子，从 Web 下载页面与参加一次视频会议已经展示了可以构建在 Internet 之上的应用的多样性，并暗示了 Internet 设计的复杂性。在本书后面，我们将给出一套更完整的应用类型分类学（taxonomy），以帮助我们讨论关键设计决策，因为我们要建造、运营并使用能支撑如此广泛应用范围的网络。本书结尾会重新回到这两个具体应用，以及其他几个能说明今日 Internet 上可能性之广的应用。

眼下，对几个典型应用的这番快速浏览已经足以让我们开始考察那些必须解决的问题——如果我们要建造一个能支撑如此应用多样性的网络。

### 1.2 Requirements（需求）

我们为自己设定了一个雄心勃勃的目标：理解如何从地面起步（from the ground up）建造一个计算机网络。实现这个目标的方法将是：从第一性原理出发，然后提出我们在真正建造一个网络时会自然提出的那类问题。每一步我们都会用今天的协议来说明可供选择的各种设计取舍，但我们不会把既有的产物当作教条（gospel）。相反，我们会追问（并回答）「网络为什么被设计成现在这个样子」。虽然「只理解今天是怎么做的」很诱人，但重要的是认识到底层的概念，因为随着技术演进与新应用的发明，网络在不断变化。我们的经验是：一旦你理解了基本思想，之后遇到的任何新协议都会相对容易消化。

<span style="color:#1e8449;">**[译注]** 「不会把既有产物当作教条」这句是本书的方法论承诺，它有一个可操作的推论：**每个协议细节都应能回答「如果反过来会怎样」**。以本段所在的 §1.2 为例，后面要讲的 requirements（可扩展连通、成本有效的资源共享、公共服务的支持、可管理性）每一条都对应一个反例：抽掉 scalability 就得到「只为几台机器服务的局域网」；抽掉 cost-effective sharing 就得到 circuit switching 的电话网；抽掉 manageability 就得到「一旦配好就谁也不敢动」的电信机房文化。

**可判定的判据**：判断你是否真的理解了某个机制，看你能不能说出它的**失效版本**长什么样、在什么条件下更优。例如 stop-and-wait 的失效版本是 sliding window；而 sliding window 在「带宽时延积远小于一个 packet」的链路上并不优于 stop-and-wait——此时窗口大于 1 只增加缓冲区而不增加吞吐，因为 $B\cdot\text{RTT} \ll \text{MSS}$。

**消失测试**：如果只记住「今天是这么做的」，遇到 QUIC 这种把可靠传输搬进用户态的协议就无法定位它改变了哪条假设——而本书 p006 的变更清单恰好把它列为 §5.2 的新增内容。

**落点**：§1.2.1–§1.2.5（本卷 p013–下一卷 p021）；CS144 的对应读法是「每讲一个机制，就在 lab 里找到它对应的那几行测试」；对照 6.042J 的「反例优先」训练。</span>

<span style="color:#1e8449;">**[译注]** 这里出现了本书的第一个「尺度声明」：视频会议工具「从 1990 年代初就已存在」，而广泛使用发生在最近几年——这句话在 2019 年的语境里指的是 cloud 化之后的 WebRTC 路线。它提示一个读法：**本书对每项技术的年代标注是刻意的**，因为第 6 版的自述目标之一就是把「原始研究」与「当代 cloud 应用」连起来（见 p005 第 2 条）。所以读者遇到年代信息时，应当把它当作「这条机制在哪个约束下被发明」的坐标，而不是历史花絮。

**可算的例子**：视频会议对延迟的要求比 streaming 严得多（本段之后 §1.1.1 续页给出量化：300 ms 往返是可容忍上界，100 ms 很好）。设单跳排队延迟为 $q$、编码延迟为 $e$、网络往返为 $R$，则端到端可感知延迟近似 $e + q + R/2$；要让总延迟低于 150 ms，在 $R = 60$ ms 的城际链路上留给编解码与排队的预算只有约 120 ms——这解释了为什么实时视频必须用能在 100 ms 内编完一帧的编码器，而不能用为压缩率优化的离线编码。

**落点**：§1.1.1（本页所属节）与 §9.2 Multimedia Applications（书页 437）；§5.4 Transport for Real-Time (RTP)（书页 276）；一手坐标是 RFC 3550（RTP）。</span>

---

<!-- ===== p014 ===== -->
> 来源注：PDF 第 14 页 = 第 1 章（书页 10）；页脚 `10 Chapter 1. Foundation`。

#### 1.2.1 Stakeholders（利益相关者）

如上所述，网络的学习者可以采取若干视角。当我们写本书第 1 版时，大多数人口根本没有 Internet 接入，而有接入的人在上班时、在大学里、或在家通过 dial-up modem（拨号调制解调器）获得它。流行应用的数量一只手就能数完。因此，像当时大多数书一样，我们把重点放在「设计网络设备与协议的人」的视角上。我们继续以此为焦点，并希望读完本书后你知道如何设计未来的网络设备与协议。

不过，我们也想覆盖另外两类利益相关者的视角：开发网络应用的人，以及管理或运营网络的人。让我们看看这三类利益相关者会怎样列出他们对网络的要求：

- 一位**应用程序员**会列出他或她的应用所需的服务：例如，保证应用发出的每条 message 都在一定时间内无错地送达，或者当用户在移动时能够平滑地在不同网络连接之间切换。
- 一位**网络运营者**会列出一个易于管理与运营的系统的特征：例如，其中的故障可以被轻易隔离，新设备可以被加入网络并正确配置，用量容易被计量核算。
- 一位**网络设计者**会列出一个成本有效的设计所具有的性质：例如，网络资源被高效利用，并被公平地分配给不同用户。性能问题也很可能是重要的。

本节试图把不同利益相关者的要求提炼成一份对「驱动网络设计的主要考虑」的高层导引，并在此过程中指出本书其余部分所应对的挑战。

<span style="color:#1e8449;">**[译注]** 这三条要求的排列顺序值得注意：**应用程序员要「保证」，运营者要「可隔离」，设计者要「高效 + 公平」**——三者两两冲突。最典型的冲突是「高效 vs 公平」与「保证 vs 高效」：如果给每个应用预留带宽以保证其时延（这是保证），链路在空闲时就被浪费（不高效）；如果完全按需抢占（高效），就没有任何应用能拿到保证。解决这对冲突的工程手段是**统计复用 + 概率性保证**：不是保证「$100$ Mbps 一定给你」，而是保证「$99.9\%$ 的包延迟低于 $t$」。这条从「确定性保证」到「统计保证」的降级，是本页三条要求能被同时满足的唯一途径。

**可判定的判据**：看到一个 QoS 承诺时，先问它是确定性的还是统计性的。DiffServ 的 per-hop behavior 是统计性的（无绝对上界），IntServ/RSVP 试图做确定性的（有每流预留状态，代价是路由器状态 $O(\text{流数})$）。前者可扩展、后者不可——这就是为什么 Internet 最终选了 DiffServ 路线。

**消失测试**：抽掉「统计保证」这个中间态，网络只能在「完全无保证（best effort）」与「按流预留（不可扩展）」两端选；前者无法支撑实时语音，后者无法支撑十亿级用户。

**落点**：§6.5 Quality of Service（书页 323）；§1.2.3（本卷 p018 起的 statistical multiplexing）；CS144 的对应观察点是 Lab3 里没有任何带宽预留，发送速率完全由接收窗口与丢包反馈决定。</span>

<span style="color:#1e8449;">**[译注]** 「用户移动时平滑切换连接」这一条在 1996 年（第 1 版）是幻想，在 2019 年（第 6 版）是 §4.5 Routing Among Mobile Devices 的主题，而在 CS144 里完全没有对应 lab——这不是教材的问题，而是 lab 的边界：**移动性属于路由层，而 CS144 的 lab 只做到「端主机 + 一台固定路由器」。** 读者应该明确这条边界，否则会试图在 `TCPConnection` 里解决 IP 变化的问题。

**消失测试**：如果不把「移动性」明确划归 §4.5，你会误以为 TCP 连接能扛住 IP 地址变化；实际上 TCP 的四元组（源 IP、源端口、目的 IP、目的端口）一旦有一项变了，内核就认为这是另一条连接，旧连接只能靠重传超时后报错。QUIC 用 connection ID 解耦了「连接标识」与「四元组」，才可以做到换网不断连——这正是 §5.2 新增 QUIC 小节的实质。

**落点**：§4.5（书页 221）；§5.2 QUIC 小节；一手坐标是 RFC 9000（QUIC transport）里的 Connection ID 机制。</span>

---

<!-- ===== p015 ===== -->
> 来源注：PDF 第 15 页 = 第 1 章（书页 11）；页脚 `1.2. Requirements 11`。本页上半为 Figure 1.2，下半为 §1.2.2 正文起首。

[Figure 1.2：**直接链路（direct link）的两种形态**——(a) point-to-point（点对点），一条物理介质只连接两个节点；(b) multiple-access（多址），一条物理介质被两个以上节点共享。图只呈现介质与节点的连接关系，不涉及时序。]

#### 1.2.2 Scalable Connectivity（可扩展的连通性）

从最明显的说起：一个网络必须在一组计算机之间提供 connectivity（连通性）。有时建造一个只连接少数几台选定机器的有限网络就够了。事实上，出于隐私与安全的考虑，许多私有（公司）网络的明确目标就是**限制**被连接的机器集合。相反，另一些网络（Internet 是首要例子）被设计成能够增长，从而有可能连接世界上所有计算机。一个被设计为可支撑任意大规模增长的系统，被称为 **scale（可扩展）**。以 Internet 为模型，本书处理 scalability（可扩展性）这一挑战。

要更完整地理解连通性的要求，我们需要更贴近地看看网络中的计算机是如何连接的。连通性发生在许多不同层次上。在最底层，一个网络可以由两台或多台计算机通过某种物理介质（例如同轴电缆 coaxial cable 或光纤 optical fiber）**直接**连接而成。我们把这样的物理介质称为 **link（链路）**，并常常把它连接的计算机称为 **node（节点）**。（有时一个节点是某种更专门的硬件而不是计算机，但在本讨论中我们忽略这个区分。）如图 1.2 所示，物理链路有时被限制为一对节点（这样的链路称为 **point-to-point**，点对点），而在其他情况下，两个以上的节点可以共享一条物理链路（这样的链路称为 **multiple-access**，多址）。无线链路——例如蜂窝网与 Wi-Fi 网提供的那些——是一类重要的 multiple-access 链路。multiple-access 链路在规模上总是受限的，既包括它能覆盖的地理距离，也包括它能连接的节点数。正因如此，它们常常实现所谓的 **last mile（最后一英里）**，把终端用户连到网络的其余部分。

<span style="color:#1e8449;">**[译注]** point-to-point 与 multiple-access 的区别不是描述性的，它决定了**谁来负责「不要同时说话」**。point-to-point 链路上只有一个发送者，冲突不存在，因此链路层可以极简（例如 SONET 的 framing）；multiple-access 链路上有 $n$ 个潜在发送者，必须引入介质访问控制（medium access control, MAC）算法，而 MAC 算法的吞吐上限有一个硬约束：在共享介质上，无论算法多聪明，**有效吞吐不超过链路速率**，且随冲突概率上升而下降。这一点正好接上第 2.6 节的多址协议（ALOHA、CSMA/CD）。

**可算的判据**：纯 ALOHA 的最大吞吐是 $S = G e^{-2G}$，在 $G = 0.5$ 处取极大 $S_{\max} = 1/(2e) \approx 0.184$；slotted ALOHA 是 $S_{\max} = 1/e \approx 0.368$。也就是说明明有 10 Mbps 的介质，纯 ALOHA 只能跑出 1.84 Mbps——这个数字是「multiple-access 必须付的税」，point-to-point 不付。

**消失测试**：如果不区分这两类链路，CS144 Lab5 里 `NetworkInterface` 的「发送」会被理解成无竞争的写操作；实际上以太网在共享介质时代要靠 CSMA/CD 退避重发，现代交换式以太网虽然点对点化了，但仍然保留了帧格式与最小帧长（64 B）这些当年为冲突检测留的痕迹。

**落点**：§2.6 Multi-Access Networks（书页 77）；§2.8 Access Networks（书页 95，PON 与 5G RAN 就是 last mile 的当代形态）；CS144 Lab5 的 Ethernet frame 与 MTU；一手坐标是 IEEE 802.3 与 ALOHA 的原始论文（Abramson, 1970）。</span>

<span style="color:#1e8449;">**[译注]** 本页最后一句「multiple-access 总是受限」给出的两个限制维度（地理距离与节点数）值得定量化，因为它是 last mile 技术选择的全部理由。设共享介质的总速率为 $B$、节点数为 $n$、每节点平均需求为 $r$，则必须满足 $n r \le \eta B$，其中 $\eta \le 1$ 是 MAC 效率（ALOHA 的 $\eta \approx 0.18$，CSMA/CD 在中等负载下 $\eta \approx 0.6\text{–}0.9$）。这条不等式解释了三件事：为什么同轴电缆时代的以太网必须限制单段长度（冲突检测窗口 = $2 \times$ 传播时延，长度越长窗口越大、效率越低）；为什么 PON 用分光器把一条光纤分给 32 户而不是 3200 户；为什么 5G 的 RAN 要把小区做小（节点数少、每节点可用速率高）。

**消失测试**：抽掉这个约束，你会认为「把一条链路分给越多用户越经济」；实际上超出 $\eta B$ 之后每增加一个用户，所有人的平均吞吐都下降，而不是简单摊薄。

**落点**：§2.8（书页 95）的 PON 与 5G RAN 描述；§2.6（书页 77）的 MAC 效率讨论；跨学科坐标是 6.042J 的 pigeonhole / 平均数论证。</span>

---

<!-- ===== p016 ===== -->
> 来源注：PDF 第 16 页 = 第 1 章（书页 12），本页整页为插图；页脚 `12 Chapter 1. Foundation`。

[Figure 1.3：**switched network（交换式网络）**——一组节点，每个节点连到一条或多条 point-to-point link；连接到至少两条链路的节点运行转发软件，把从一条链路收到的数据从另一条链路发出。图中的云（cloud）区分了两类节点：云**内部**实现网络的节点（switch，交换机，主要功能是存储并转发 packet）与云**外部**使用网络的节点（host，主机，支撑用户并运行应用程序）。]

> **无法复原说明**：本页文字层只有图题 `Figure 1.3.: Switched network.`。节点的具体个数、云的轮廓、链路的方向箭头均未进入文字层，故不描述。**可核的部分**来自正文（书页 11，本卷 p015）：云内的节点是 switch、云外的节点是 host，且云本身是「任意一种网络」的占位符。若需要精确的拓扑，应以源 PDF 的图像层为准。

<span style="color:#1e8449;">**[译注]** 这张图与它的图题之间有一个容易被忽略的问题：图题只写 "Switched network"，但正文给它的载荷远多于「一个交换网络」——它同时定义了 **switch 与 host 的界线**，以及 **cloud 作为占位符**的用法。这个界线是全书后面所有讨论的坐标系：**host 是通信的端点，switch 是通信的中转**，而「谁必须实现哪一层」由这条界线决定（见下一卷 p029 的「下三层在所有节点上实现，transport 及以上只在端主机上实现」）。

**可判定的判据**：拿到任何一个网络设备，问它是否终结了某个连接的语义。switch 不终结（它不维护端到端状态），host 终结（它维护 socket 与序号空间）。这条判据比「看是否转发」更可靠，因为 NAT 设备也转发但确实终结了连接语义。

**消失测试**：抽掉这条界线，CS144 Lab6 的路由器就会被迫维护每条 TCP 连接的重传状态，路由器内存从 $O(1)$（转发表 + 队列）变成 $O(\text{并发连接数})$，核心网无法承载十亿级连接。

**落点**：§3.1 Switching Basics（书页 104）与 §3.3 Internet (IP)（书页 125）；CS144 Lab5（`NetworkInterface` 是 host 侧的边界）、Lab6（`Router` 是 switch 侧的边界）；cloud 作为占位符的用法见图 1.4（本卷 p017）。</span>

---

<!-- ===== p017 ===== -->
> 来源注：PDF 第 17 页 = 第 1 章（书页 13），本页整页为插图；页脚 `1.2. Requirements 13`。

[Figure 1.4：**interconnection of networks（网络的互连）**——一组相互独立的网络（各自画成一朵云）被互连成一个 internetwork（互联网，简称 internet）。连接两朵或多朵云的节点是 router 或 gateway，它从一朵云接收 message 并向另一朵云转发，作用与 switch 类似。]

> **无法复原说明**：本页文字层只有图题 `Figure 1.4.: Interconnection of networks.`。云的个数、router 的位置与链路箭头无法从文字层复原，故只给正文可核的部分（书页 11–12）：连接两朵以上云的节点称为 router 或 gateway；一个 internet 本身可被看作另一种网络，因此 internet 可以由一组 internet 递归构成。

<span style="color:#1e8449;">**[译注]** 图 1.3 与图 1.4 是**同一个构造的两次应用**，而两者的差别正是全书最关键的抽象：图 1.3 把「节点 + 链路」折叠成一朵云，图 1.4 把「云」当成新的「节点」再连起来。这个折叠之所以合法，是因为云对外只承诺一件事——**把交给它的 message 从入口送到指定的出口**；内部有多少跳、用什么技术，对外不可见。这就是分层里的「接口与实现分离」在图形上的第一次出现。

**可算的判据**：递归折叠允许规模指数增长。若每朵云最多连 $k$ 个子网、每个子网最多 $m$ 台 host，则两层嵌套可寻址 $k \cdot m$ 台；若允许 $d$ 层嵌套，则可达 $k^{d}$ 量级——这正是 IP 地址分层（前缀聚合）的算术基础。反过来说，如果地址是扁平的（每台 host 一个随机 32 位数），转发就退化成线性查表 $O(n)$，因为前缀之间没有可聚合的结构。

**消失测试**：抽掉递归可组合性，internetwork 只能在「一张扁平的大网」与「互不相通的孤岛」之间选；前者地址空间不可扩，后者就是 1980 年代各厂商私有网络协议的处境（SNA、DECnet 各自为政），也正是「Internet 的根本创新是互连异构网络」这句话的所指。

**落点**：§3.3 Internet (IP)（书页 125）与 §4.1 Global Internet（书页 180，前缀聚合与 CIDR）；CS144 Lab6 的转发表用的就是**最长前缀匹配**；跨学科坐标是 6.042J 的树与 trie（前缀结构的查找复杂度 $O(\log n)$ 到 $O(w)$，$w$ 为前缀位宽）。</span>

---

<!-- ===== p018 ===== -->
> 来源注：PDF 第 18 页 = 第 1 章（书页 14）；页脚 `14 Chapter 1. Foundation`。

如果计算机网络被限制在「所有节点都通过一条公共物理介质直接互连」的情形，那么要么网络能连接的计算机数量非常有限，要么从每个节点背后引出的线缆数量很快就会变得既难以管理又非常昂贵。幸运的是，两个节点之间的连通性并不必然意味着它们之间有一条**直接的**物理连接——间接连通（indirect connectivity）可以在一组协作的节点之间实现。考虑下面两个「一组计算机如何被间接连接」的例子。

图 1.3 展示了一组节点，每个节点连到一条或多条 point-to-point link 上。那些连接到至少两条链路的节点运行软件，把从一条链路收到的数据从另一条链路发出。若以系统化的方式组织起来，这些转发节点就构成一个 **switched network（交换式网络）**。交换式网络有许多类型，其中最常见的两种是 **circuit switched（电路交换）** 与 **packet switched（分组交换）**。前者最著名地用于电话系统，后者被绝大多数计算机网络采用，也是本书的焦点。（不过，circuit switching 在光网络领域正有某种程度的回归，随着对网络容量需求的持续增长，这一点变得重要。）

packet-switched 网络的重要特征是：这类网络中的节点彼此发送**离散的数据块**。把这些数据块想象成对应某份应用数据——一个文件、一封 email、一张图像。我们把每个数据块称为 **packet（分组）** 或 **message（消息）**，眼下我们互换使用这两个术语。†

> † **术语不一致**：此处明说 packet 与 message 互换使用，但同一节稍后（书页 16，本卷 p020）为解释 statistical multiplexing 又必须把两者区分开——"This limited-size block of data is typically referred to as a packet, to distinguish it from the arbitrarily large message that an application program might want to transmit."。这是作者自己意识到并修正的用法：message 指应用层任意长度的整体，packet 指网络上传输的有界块。阅读时应以第二处定义为准，本处属宽泛用法。

packet-switched 网络通常采用一种称为 **store-and-forward（存储转发）** 的策略。顾名思义，store-and-forward 网络中的每个节点先从某条链路接收一个完整的 packet，把该 packet 存进内部存储器，然后把完整的 packet 转发给下一个节点。相反，circuit-switched 网络先沿一系列链路建立一条专用电路（dedicated circuit），然后允许源节点在这条电路上向目的节点发送一串比特。在计算机网络中使用 packet switching 而非 circuit switching 的主要理由是 efficiency（效率），下一个小节讨论。

图 1.3 中的云把**内部**实现网络的节点（它们通常称为 **switch**，主要功能是存储并转发 packet）与云**外部**使用网络的节点（它们传统上称为 **host**，支撑用户并运行应用程序）区分开来。还要注意，云是计算机网络最重要的图标之一。一般来说，我们用云来表示任意类型的网络，无论它是一条 point-to-point link、一条 multiple-access link，还是一个 switched network。因此，每当你在图中看到一朵云，都可以把它看作本书所涵盖的任何一种网络技术的占位符。†

> † 脚注 1（原文）："The use of clouds to represent networks predates the term cloud computing by at least a couple of decades, but there **an** increasingly rich connection between these two usages, which we explore in the Perspective discussion at the end of each chapter." 此处 "there an" 缺谓语，应为 "there **is** an"。

<span style="color:#1e8449;">**[译注]** store-and-forward 与 circuit switching 的对比是本章第一个**可以算出来**的取舍，而算它的关键量是「链路空闲时间占比」。设一条链路上有 $n$ 条流、每条流活跃概率为 $p$（活跃时以速率 $R$ 发送），circuit switching 为每条流预留固定时隙，链路容量必须按 $nR$ 配置，实际利用率期望为 $p$；statistical multiplexing（packet switching）按需分配，只需按 $npR$ 加余量配置，同样负载下所需容量约为前者的 $p$ 倍。$p = 0.1$ 时，packet switching 只需约 1/10 的容量就能承载同样的流量——这就是原文所说的 "efficiency"。

**消失测试**：如果不做 store-and-forward（即让节点边收边转发，cut-through），端到端延迟能省掉每个节点的一个 packet 时间，但节点必须能处理「头部到了、尾部还没到」的中间状态，且无法在转发前做完整性检查；在误码率 $10^{-6}$ 的铜缆时代，这会让坏包在网络里跑完全程才被丢弃，浪费的带宽大于省下的延迟。现代数据中心（误码率极低）重新启用 cut-through 交换，正是因为那个前提变了。

**落点**：§1.2.3 Cost-Effective Resource Sharing（本卷 p015 起）；§3.1 Switching Basics（书页 104）对 cut-through 与 store-and-forward 的正式对比；CS144 Lab6 的路由器实现的是 store-and-forward（收完整 datagram、查表、入队）。</span>

<span style="color:#1e8449;">**[译注]** 本页脚注那句「云的用法比 cloud computing 这个词早至少二十年」看似闲笔，其实预告了第 6 版的一条主线：**同一个词在两层含义上同时被使用**。网络拓扑里的云是「不可见的内部」，cloud computing 里的云是「不可见的实现」——两者的共同点是「把实现细节藏在一个边界之后」，即封装。这个巧合被作者刻意保留，是因为它正好可以解释为什么 §1.3 的 layering 与今天的数据中心抽象是同一种思维。

**可判定的判据**：判断一处「云」是哪种用法，看**边界内是否存在可观测的状态**。拓扑里的云：内部节点有转发表与队列，但对端点不可见。cloud computing 的云：内部有虚拟机和存储，但对应用只暴露 API。两者的判据一致——边界之外只承诺语义，不承诺实现。

**消失测试**：抽掉「云 = 占位符」这个约定的后果很具体：读者会在第 2、3、4 章的图里把每朵云都当成一个具体设备去追问内部结构，从而错失「图在不同抽象层上可复用」这一读图技巧。图 1.4（p017）就是把图 1.3 的云当成节点再用一次的直接证据。

**落点**：§3.3 与 §4.1 的图；每章末的 Perspective（本卷 p005 提到其设立理由）；跨学科坐标是 CSAPP 里「抽象层」的同一手法（ISA 对编译器隐藏微架构）。</span>

<span style="color:#1e8449;">**[译注]** 本段还有一句容易被读过去的话：「circuit switching 在光网络领域正有某种程度的回归」。它指的是全光交换（optical circuit switching）在数据中心骨干里的使用——因为当链路速率到 100 Gbps 以上时，电的 packet switching 的功耗与缓存成本变得不可接受，而波长级的电路交换只需配置光开关。这条「回归」对本课程的实际意义是：**packet switching 不是无条件更优**，它的优势建立在「流量突发性强、平均速率低」这个统计前提上；当流量变成大块、持续的（如数据中心间的批量同步），电路交换重新划算。

**可算的判据**：判据是带宽时延积 $B \cdot \text{RTT}$ 与「平均突发长度」之比。若单条流持续以接近线速发送（突发长度 $\gg B\cdot\text{RTT}$），预留电路的浪费率趋近 0，packet switching 的统计增益消失，反而多付了每包的头部与排队开销。

**消失测试**：如果坚持「packet 一定优于 circuit」，就无法解释为什么 §2.8 的 PON 在下行用广播、上行用 TDMA（一种电路式分配），也无法解释为什么 5G 的 RAN 要做调度式分配而非纯竞争。

**落点**：§2.8 Access Networks（书页 95）；§3.1 的 switching 分类；一手坐标是数据中心光交换的公开文献（如 Google 的 Jupiter 网络架构，A 级）。</span>

---

<!-- ===== p019 ===== -->
> 来源注：PDF 第 19 页 = 第 1 章（书页 15）；页脚 `1.2. Requirements 15`。

一组计算机可以被间接连接的第二种方式如图 1.4 所示。在这种情况下，一组相互独立的网络（云）被互连起来，形成一个 **internetwork**，简称 **internet**。我们采用 Internet 的约定：把一般性的「网络的网络」写作小写 i 的 internet，而我们每天使用的 TCP/IP Internet 写作大写 I 的 Internet。连接到两个或更多网络的节点通常称为 **router（路由器）** 或 **gateway（网关）**，它扮演的角色与 switch 大致相同——它把 message 从一个网络转发到另一个网络。注意，一个 internet 本身可以被看作另一种网络，这意味着 internet 可以由一组 internet 构成。因此，我们可以通过把云互连成更大的云，递归地建造任意大的网络。可以合理地论证，「互连彼此差异极大的网络」这一想法正是 Internet 的根本创新，而 Internet 成功扩展到全球规模、数十亿节点，是早期 Internet 架构师若干非常好的设计决策的结果，这些我们稍后讨论。

仅仅因为一组 host 彼此直接或间接连通，并不意味着我们已经成功提供了 host-to-host connectivity。最终的要求是：每个节点必须能够说明它想与网络上的**哪一个**其他节点通信。这是通过给每个节点分配一个 **address（地址）** 来实现的。地址是一个标识节点的字节串；也就是说，网络可以用节点的地址把它与连到该网络的其他节点区分开。当源节点想让网络把一条 message 投递给某个目的节点时，它就指明目的节点的地址。如果发送与接收节点不是直接相连的，网络的 switch 与 router 就用这个地址来决定如何把 message 向目的地方向转发。基于目的地址、系统地决定如何把 message 向目的节点转发的这一过程，称为 **routing（路由）**。

这段关于 addressing 与 routing 的简要介绍，预设了源节点想把一条 message 发给**单个**目的节点（**unicast**，单播）。虽然这是最常见的场景，源节点也有可能想向网络上**所有**节点广播（**broadcast**）一条 message。或者，源节点可能想发给其他节点中的某个子集而非全部，这种情形称为 **multicast（多播）**。因此，除了节点专用的地址，网络的另一项要求是它支持 multicast 与 broadcast 地址。

<span style="color:#1f6feb;">**[Key Takeaway]**</span> 从这段讨论中要带走的主要想法是：我们可以**递归地**定义一个网络——它由两个或多个被物理链路连接的节点构成，或由两个或多个被一个节点连接的网络构成。换言之，网络可以由网络的嵌套来构造，而在最底层，网络由某种物理介质实现。提供网络连通性的关键挑战之一，是为网络上可达的每个节点（无论逻辑的或物理的）定义地址，并使用这些地址把 message 向适当的目的节点转发。[Next]

<span style="color:#1e8449;">**[译注]** 本页把 routing 定义为「基于目的地址、系统地决定如何转发」——注意动词是 **decide**，不是 **do**。这个区分是第 3 章 §3.4 与 §3.5 的分水岭，也是 CS144 Lab6 最容易踩空的坑：**routing 是生成转发表的过程（分布式算法、可能很慢），forwarding 是每个 packet 到达时按表查一次的动作（必须在纳秒级完成）**。Lab6 只测 forwarding——路由表是给定的静态文件。如果你在 `Router::route` 里做任何与「学习拓扑」相关的事，就已经越界了。

**可算的判据**：forwarding 的时间预算由线速决定。10 Gbps 链路上一个最小帧（64 B）到达间隔是

```math
t_{\min} = \frac{64 \times 8\ \text{bit}}{10^{10}\ \text{bit/s}} = 51.2\ \text{ns},
```

所以查表必须在几十纳秒内完成——这解释了为什么转发表要用硬件 trie 或 TCAM 实现，而不是软件里的哈希表遍历。相对地，routing 的一次收敛可以在秒级（BGP 的收敛时间常以十秒计）。

**落点**：§3.4 Routing（书页 151）与 §3.5 Implementation（书页 169）；CS144 Lab6 `Router` 与 `route_table` 静态文件；跨学科坐标是 6.042J 里的图与最短路（Dijkstra 的复杂度 $O(E + V\log V)$），以及 CSAPP 第 6 章存储层次对「查表要在 cache 里」的支撑。</span>

<span style="color:#1e8449;">**[译注]** Key Takeaway 那句「递归定义」有一个直接的算术后果，值得在这里算一次，因为它是全章唯一能自证的可扩展性论证：设第 $0$ 层是「节点 + 链路」，每往上叠一层，把 $k$ 个下层实体用一个节点连起来。则第 $d$ 层的实体数是 $k^{d}$，跨越任意两个端点最多经过 $2d$ 个中间节点（最坏路径长度线性于层数，而非规模）。也就是说，从 $10^{3}$ 台主机扩到 $10^{9}$ 台主机，路径长度只从 $2 \times 3$ 增加到 $2 \times 5$，而扁平拓扑（全互连或单层交换）需要 $O(N)$ 条链路。

**消失测试**：抽掉递归嵌套，只留「所有节点直接互连」，$N$ 台主机需要 $N(N-1)/2$ 条链路——$N = 1000$ 时约 50 万条，机架与布线成本直接让方案不可行。这正是本页开头那句话（「要么数量有限，要么线缆多得难以管理」）的定量版本。

**落点**：§1.2.2（本卷 p014–p015）与 §4.1 Global Internet（书页 180）；跨学科坐标是 6.042J 的树与深度（$k$ 叉树的深度是 $\log_{k} N$）。</span>

---

<!-- ===== p020 ===== -->
> 来源注：PDF 第 20 页 = 第 1 章（书页 16）；页脚 `16 Chapter 1. Foundation`。

#### 1.2.3 Cost-Effective Resource Sharing（成本有效的资源共享）

如上所述，本书聚焦 packet-switched 网络。本节解释计算机网络的关键要求——**efficiency（效率）**——它如何促使我们把 packet switching 作为策略选择。

给定一组由网络嵌套间接连接的节点，任意一对 host 都有可能跨越一串链路与节点互相发送 message。当然，我们想做的远不止支持一对通信中的 host——我们想为**所有** host 对提供交换 message 的能力。那么问题就是：所有想通信的 host 如何共享这个网络，特别是当它们想**同时**使用它的时候？而且，好像这个问题还不够难似的：当若干 host 都想同时使用同一条链路时，它们如何共享这条链路？

要理解 host 如何共享一个网络，我们需要引入一个基本概念：**multiplexing（复用）**，即使一项系统资源在多个用户之间共享。在直觉层面，multiplexing 可以用与分时计算机系统的类比来解释：单个物理 processor 在多个 job 之间被共享（复用），每个 job 都相信自己拥有一个私有的 processor。类似地，多个用户发送的数据可以在构成网络的物理链路上被复用。

要看清这可能如何工作，考虑图 1.5 所示的简单网络：网络左侧的三台 host（发送方 S1–S3）通过共享一个只包含一条物理链路的交换式网络，向右侧的三台 host（接收方 R1–R3）发送数据。（为简单起见，假设 S1 发给 R1，依此类推。）在这种情况下，三条数据流（对应三对 host）被 switch 1 复用到一条物理链路上，然后被 switch 2 解复用（demultiplexed）回分离的流。注意，我们对「一条数据流」究竟对应什么有意保持含混。就本讨论而言，假设左侧每台 host 都有大量数据想发给右侧的对应方。

[Figure 1.5：**把多条逻辑流复用到一条物理链路上**——三对 host（S1–R1、S2–R2、S3–R3）经两条 switch 之间的**单条**物理链路相连；switch 1 把三条流合并进这条链路，switch 2 再把它们分开。图上并列画出了三条流各自的数据块在共享链路上的排列（即第 1.6 图将展开的 packet 交错）。]

> **部分可复原**：图题进入文字层（`Figure 1.5.: Multiplexing multiple logical flows over a single physical link.`），正文又给出了节点名与角色，因此拓扑（三对 host、两台 switch、一条共享链路）可核。但图中数据块的**具体交错顺序与时间刻度**未进入文字层，无法复原，故不描述。

<span style="color:#1e8449;">**[译注]** multiplexing 这段的类比有一个**必须修正**的地方：分时计算机系统的「每个 job 都相信自己独占一个 processor」是由 **context switch 的时间片**保证的，而网络里的「每条流都觉得自己独占带宽」并不是靠时间片，而是靠**统计**——只在有数据时才占用，且每次占用有上界（即 packet 的长度）。这个差别决定了后面 §1.2.3 的整个论证走向：正因为不是时间片，才需要额外的机制保证「不漏掉任何一条流」（否则一条大流可以永远占住链路），于是引入了 packet 的大小上界与交换机的调度。

**可算的方向性判断**：设链路速率 $B$、平均 packet 长度 $L$、活跃流数 $n_{\text{active}}$，则每条流在「公平轮转」下得到的速率约为 $B/n_{\text{active}}$。注意分母是**活跃**流数而不是总流数——这是 statistical multiplexing 与 STDM 的本质区别：STDM 的分母是**固定**流数 $n$，因此单流上限被永久锁死在 $B/n$，即使其他 $n-1$ 条流一个比特都不发。

**消失测试**：抽掉「按需占用」这条，回到时间片轮转，则一条只想发 1 MB 的流也必须等自己那一轮时隙，且其他时隙空转；在 $n = 1000$、$p = 0.01$ 的突发流量下，链路利用率上限是 $1\%$。

**落点**：§1.2.3 全节（本卷 p019–下一卷 p021）；CS144 Lab3 里「发送窗口内的数据交错发出」正是同一机制的端主机侧；跨学科坐标是 CSAPP 第 8 章 signal/进程调度里的时分复用（相同的思想，不同的资源）。</span>

<span style="color:#1e8449;">**[译注]** 「我们对『一条数据流』究竟对应什么有意保持含混」这句是作者的免责声明，但它有实质后果：**flow（流）不是网络协议里的一个原语**。在 IP 层，路由器看到的是一个个独立 datagram，没有任何「流」的状态；flow 是端主机或测量工具事后通过五元组（源 IP、源端口、目的 IP、目的端口、协议号）**归类**出来的概念。这个区别在 CS144 里非常具体：Lab5/Lab6 的网络接口与路由器**都不维护 flow 表**，你唯一能看到的 per-flow 状态在 `TCPConnection` 与 `TCPSender` 里。

**可判定的判据**：如果某个机制需要「记住上一条包属于哪条流」，它就引入了 $O(\text{流数})$ 的状态，因此不可能是无状态网络层的义务。NAT 与 stateful firewall 正是靠打破这条判据工作的（它们维护连接表），代价是连接表耗尽时新连接被拒——这是可观测的失败模式（表满、丢新连接）。

**消失测试**：抽掉「flow 只是归类」这个认识，你可能在 Lab6 的路由器里试图做 per-flow 排队以保证公平；但 lab 的测试框架只按 datagram 转发计数，per-flow 状态会让转发变慢且在测试中不可见。

**落点**：§1.2.3（本节）；§6.2 Queuing Disciplines（书页 296，per-flow 排队才在这里正式出现）；§3.3 IP 的 datagram 模型（书页 125）；CS144 Lab5/Lab6 无流状态这一事实。</span>

---

> **本卷末说明**：本卷止于书页 16 的 §1.2.3 中段（"There are several different methods for multiplexing..." 之前）。STDM / FDM / statistical multiplexing 的完整论证、Figure 1.6、Key Takeaway、§1.2.4–§1.5 与 §1.3 全文见下一份 `Peterson网络_p021-040.bilingual.md`（PDF 第 21–40 页 = 书页 17–36）。
