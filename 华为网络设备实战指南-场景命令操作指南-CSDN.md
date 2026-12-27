# 《华为网络设备实战指南》场景与命令操作指南

> 基于《华为网络设备实战指南》全书整理，按「实战场景 → 子场景 → 操作命令」组织，共 **50 章 / 407 个子场景 / 5238 条 VRP 命令**，附 **184 条命令速查表**。
> 适用于 HCIA/HCIP/HCIE 备考、网络工程师日常配置速查及 eNSP 实验对照；代码块中 ``<Huawei>`` 等提示符表示当前配置视图，粘贴到设备时只需保留命令本身。

## 目录

- 第1篇 走进网络世界（第1～4章）
  - 第1章 从一根网线说起：网络到底在传什么（1 个子场景）
  - 第2章 OSI 与 TCP/IP：网络世界的"普通话"（1 个子场景）
  - 第3章 IP 地址与子网划分：给设备发"门牌号"（2 个子场景）
  - 第4章 初识华为设备：VRP系统与第一次登录（9 个子场景）
- 第2篇 交换机：局域网的交通警察（第5～8章）
  - 第5章 交换机是怎么"聪明"起来的（5 个子场景）
  - 第6章 VLAN与Trunk：给网络"划格子"（8 个子场景）
  - 第7章 STP 生成树：破解网络"环路"谜题（5 个子场景）
  - 第8章 链路聚合与端口安全（12 个子场景）
- 第3篇 路由器：数据包的导航仪（第9～13章）
  - 第9章 路由基础：路由器如何"看地图"（7 个子场景）
  - 第10章 静态路由与默认路由（13 个子场景）
  - 第11章 OSPF动态路由：网络"自组织"的魔法（11 个子场景）
  - 第12章 RIP与路由重分发（9 个子场景）
  - 第13章 路由策略与策略路由（8 个子场景）
- 第4篇 防火墙与网络安全：网络的门卫（第14～18章）
  - 第14章 防火墙基础：从"门卫"说起（3 个子场景）
  - 第15章 安全区域与状态检测（7 个子场景）
  - 第16章 NAT网络地址转换（6 个子场景）
  - 第17章 ACL访问控制列表（9 个子场景）
  - 第18章 VPN：加密的"私密隧道"（6 个子场景）
- 第5篇 进阶与高可靠（第19～24章）
  - 第19章 三层交换与VLAN间路由（3 个子场景）
  - 第20章 DHCP与网络基础服务（5 个子场景）
  - 第21章 无线局域网 WLAN 入门（5 个子场景）
  - 第22章 网络高可靠：VRRP与BFD（7 个子场景）
  - 第23章 IPv6与组播初探（6 个子场景）
  - 第24章 网络管理与运维：SNMP、日志与 Telemetry（6 个子场景）
- 第6篇 综合实战（第25～28章）
  - 第25章 中小企业网络综合组网案例（16 个子场景）
  - 第26章 数据中心网络基础（2 个子场景）
  - 第27章 网络故障排查方法论（14 个子场景）
  - 第28章 eNSP模拟器：把实验台装进电脑（4 个子场景）
- 第7篇 详细案例实战篇（第29～50章）
  - 第29章 案例：10人小公司网络从零搭建（8 个子场景）
  - 第30章 案例：200人企业VLAN隔离与互通（8 个子场景）
  - 第31章 案例：双出口路由与智能选路（10 个子场景）
  - 第32章 案例：防火墙安全策略体系落地（9 个子场景）
  - 第33章 案例：NAT Server 发布对外服务（12 个子场景）
  - 第34章 案例：总部与分支 IPSec VPN 互联（14 个子场景）
  - 第35章 案例：企业无线 WLAN 全覆盖（9 个子场景）
  - 第36章 案例：校园网宿舍区改造（9 个子场景）
  - 第37章 案例：数据中心服务器区网络（10 个子场景）
  - 第38章 案例：VRRP 双网关高可靠改造（9 个子场景）
  - 第39章 案例：OSPF 多区域骨干网（12 个子场景）
  - 第40章 案例：链路聚合与 STP 优化（9 个子场景）
  - 第41章 案例：DHCP 服务器与地址统一管理（7 个子场景）
  - 第42章 案例：出口流量管控与 ACL 策略（11 个子场景）
  - 第43章 案例：IPv6 双栈改造（7 个子场景）
  - 第44章 案例：网络监控与运维体系搭建（8 个子场景）
  - 第45章 案例：十大典型故障排查实录（11 个子场景）
  - 第46章 案例：连锁门店广域网组网（9 个子场景）
  - 第47章 案例：医院网络融合与业务隔离（13 个子场景）
  - 第48章 案例：酒店客房与访客网络（11 个子场景）
  - 第49章 案例：智能工厂冗余环网（11 个子场景）
  - 第50章 案例：大型企业全网综合项目（10 个子场景）
- 附录 A VRP 常用命令速查表

## 第1篇 走进网络世界

### 第1章 从一根网线说起：网络到底在传什么

> 清晨，你在地铁里点开一条短视频，手指轻轻一划，画面立刻跳了出来；你给同事发了一句"收到"，对方几乎在同一秒回复。这一切看起来像魔法，其实背后是一根根网线、一台台设备，以及

#### 1.4.2 第一次和华为设备"对话"

理论讲了不少，手痒了吧？华为设备用一套叫 VRP（Versatile Routing Platform，通用路由平台） 的操作系统。下面是你在真实设备上（或 eNSP 模拟器里）敲下的第一段命令，就像和设备的第一次握手。别怕，每一行我都会拆解给你看。

```text
<Huawei> system-view
[Huawei] sysname R1
[R1] interface GigabitEthernet0/0/0
[R1-GigabitEthernet0/0/0] description Link_to_PC1
[R1-GigabitEthernet0/0/0] ip address 192.168.1.1 255.255.255.0
[R1-GigabitEthernet0/0/0] quit
[R1] display ip interface brief
```

**逐行解释**

> &lt;Huawei&gt;：尖括号表示你当前在用户视图（只能看，不能改），设备默认名字叫 Huawei。 system-view：进入系统视图—从这里开始才能修改配置。提示符变成 [Huawei]，方括号表示系统视图。 sysname R1：把设备名字改成 R1。给它起个好名字，是排障时的好习惯。 interface GigabitEthernet0/0/0：进入千兆以太网接口 0/0/0 的配置视图。华为设备接口命名很有规律：GigabitEthernet 表示千兆以太网口，后面的 0/0/0 分别是"槽位号/子槽号/端口号"。 description Link_to_PC1：给接口写个说明"这是连到 PC1 的链路"。这行命令不写也能通，但写了能救你的命—半年后你绝不会记得这个口接的是什么。 ip address 192.168.1.1 255.255.255.0：给接口配置 IP 地址和子网掩码。这就是给设备"发门牌号"，第 3 章会详细讲。 quit：退出当前接口视图，回到系统视图。 display ip interface brief：查看所有接口的 IP 配置和状态摘要。这个命令你以后会敲一万遍，它是排障的第一把钥匙。

### 第2章 OSI 与 TCP/IP：网络世界的"普通话"

> 想象一下，如果全世界每个人都用自己家乡的方言通话，北京人讲京腔、广东人讲粤语、法国人讲法语，那跨省打电话会是一场灾难。网络世界最初就是这样一片"方言混乱"的江湖：不同厂商的设备各说各话，彼此听不懂。于是人们坐下来制定了一套"普通话标准"—这就是分层模型。这一章，我们先讲清楚"为什么非要分层"，再带你看两张最重要的地图：教科书上的 OSI 七层模型，和互联网上真正在跑的 TCP/IP 四层模型。

#### 2.4.3 用命令看看封装的"证据"

理论讲完了，用华为设备的命令验证一下。下面这条命令能查看接口的报文统计，让你看到真实设备收发包的情况：

```text
<Huawei> system-view
[Huawei] sysname R1
[R1] interface GigabitEthernet0/0/0
[R1-GigabitEthernet0/0/0] ip address 10.1.1.1 255.255.255.0
[R1-GigabitEthernet0/0/0] undo shutdown
[R1-GigabitEthernet0/0/0] quit
[R1] display interface GigabitEthernet0/0/0
```

如果你只想看简要状态，用这条命令更清爽：发送数据封装：加头部经过网络逐跳转发接收数据解封装：拆头部每层的头部像是给数据套上一个信封，写上本层的地址信息。

```text
[R1] display ip interface brief
```

### 第3章 IP 地址与子网划分：给设备发"门牌号"

> 你有没有想过，快递员为什么能在一座几百万人口的城市里，准确找到你家？答案就是门牌号—省、市、区、街道、楼栋、房号，一层层定位，从不迷路。网络世界也一样：要让一个数据包跨越千山万水找到目标设备，每台设备就必须有一个独一无二的"门牌号"，这就是 IP 地址。这一章我们从

#### 3.4.3 在华为设备上配置子网地址

在设备上，子网划分体现为给接口配 IP 地址和掩码。下面是典型配置：

```text
<Huawei> system-view
[Huawei] sysname R1
[R1] interface GigabitEthernet0/0/0
[R1-GigabitEthernet0/0/0] description To_LAN1
[R1-GigabitEthernet0/0/0] ip address 192.168.1.1 255.255.255.192
[R1-GigabitEthernet0/0/0] undo shutdown
[R1-GigabitEthernet0/0/0] quit
[R1] interface GigabitEthernet0/0/1
[R1-GigabitEthernet0/0/1] description To_LAN2
[R1-GigabitEthernet0/0/1] ip address 192.168.1.65 255.255.255.192
[R1-GigabitEthernet0/0/1] undo shutdown
[R1-GigabitEthernet0/0/1] quit
[R1] display ip interface brief
```

#### 3.6.2 实战 IP 规划的五条经验

在华为设备上，规划落地时通常用命令行批量配置，比如下面这段给多个 VLANIF 接口配网关地址的命令：

```text
[Huawei] system-view
[Huawei] sysname CoreSW
[CoreSW] vlan batch 10 20 30
[CoreSW] interface Vlanif 10
[CoreSW-Vlanif10] description RD_Department
[CoreSW-Vlanif10] ip address 192.168.10.1 255.255.255.192
[CoreSW-Vlanif10] quit
[CoreSW] interface Vlanif 20
[CoreSW-Vlanif20] description Sales_Department
[CoreSW-Vlanif20] ip address 192.168.10.65 255.255.255.224
[CoreSW-Vlanif20] quit
[CoreSW] display ip interface brief
```

### 第4章 初识华为设备：VRP系统与第一次登录

> 想象一下，你第一次拿到一台崭新的华为交换机，拆开包装，"沉甸甸"的机身、密密麻麻的网口、闪烁的指示灯，还有一根看起来毫不起眼的蓝色串口线。你把它接上电源，风扇"嗡"地转起来，指示灯像圣诞树一样闪烁，可设备上没有一个屏幕、没有一个按钮能让你 configure（配置）它—它就像一个沉默的"钢铁巨人"。怎么和它说话？答案就是那根 Console 线，加上一个叫 PuTTY 的小软件。

#### 4.5.2 视图切换命令

```text
<Huawei> system-view  # 从用户视图进入系统视图
[Huawei] interface GigabitEthernet0/0/1  # 从系统视图进入接口视图
[Huawei-GigabitEthernet0/0/1] quit  # 从接口视图退回系统视图
[Huawei] quit  # 从系统视图退回用户视图
<Huawei> return  # 任意视图直接退回用户视图（快捷键 Ctrl+Z）
```

**逐行解释**

> - 第 1 行 system-view：进入系统视图，提示符从 &lt;&gt; 变成 []，表示你拿到了"修改配置的权限"。 - 第 2 行 interface GigabitEthernet0/0/1：进入 GE0/0/1 接口视图，提示符带上接口名，之后的配置只针对这个口。 - 第 3 行 quit：退回上一级视图。 - 第 4 行 quit：再退一级，回到用户视图。 - 第 5 行 return：不管你在哪一层，一键回到用户视图，等价于 Ctrl+Z，是"紧急逃生键"。记忆技巧：尖括号 &lt;&gt; 是"只能看"，方括号 [] 是"能改"，带接口名的方括号是"只能改这个口"。看提示符就知道自己在哪、能干什么。

#### 4.6.1 配置设备名称（sysname）

```text
<Huawei> system-view
[Huawei] sysname SW-Core-01
```

#### 4.6.2 配置接口 IP 地址

交换机默认是二层设备，接口不能直接配 IP。要配 IP，通常有两种做法：给三层接口（如路由器的以太口）配，或给交换机的 VLANIF 逻辑接口配。为了第一次实验简单，我们以路由器接口为例（交换机 VLANIF 在第 6、19 章讲）。

```text
[SW-Core-01] interface GigabitEthernet0/0/1
[SW-Core-01-GigabitEthernet0/0/1] ip address 192.168.1.1 255.255.255.0
[SW-Core-01-GigabitEthernet0/0/1] undo shutdown
[SW-Core-01-GigabitEthernet0/0/1] quit
```

**逐行解释**

> - 第 1 行：进入 GE0/0/1 接口视图。 - 第 2 行 ip address 192.168.1.1 255.255.255.0：给接口配置 IP 地址 192.168.1.1 和子网掩码 255.255.255.0（第 3 章讲过掩码）。 - 第 3 行 undo shutdown：华为设备接口默认可能是 shutdown（关闭）状态，必须执行 undo shutdown 把它"打开"。这是新手最常漏掉的一步—配了 IP 却 ping 不通，八成是接口还关着。 - 第 4 行 quit：退回系统视图。

#### 4.6.3 查看配置（display current-configuration）

配完怎么确认？用 display 系列命令查看。

```text
[SW-Core-01] display current-configuration
<SW-Core-01> display ip interface brief
```

再看两个常用的"体检命令"：

```text
<Huawei> display version
<Huawei> display interface GigabitEthernet0/0/1
```

#### 4.6.4 保存配置（save）

这是新手最容易忘、后果最严重的一步。不保存，重启后所有配置清零，一夜回到解放前。

```text
<SW-Core-01> save The current configuration will be written to the device. Are you sure to continue?
[Y/N] y Now saving...... Save the configuration successfully.
```

#### 4.6.5 第一次登录就该做的"安全三件事"

新设备出厂往往没有口令，谁插上 Console 线都能进—这在实验室无所谓，但在生产环境是"裸奔"。首次配置建议顺手做三件事（详细安全配置见第 14、15 章）：

```text
[Huawei] sysname SW-Core-01
[Huawei] aaa
[Huawei-aaa] local-user admin password irreversible-cipher Huawei@123
[Huawei-aaa] local-user admin privilege level 15
[Huawei-aaa] local-user admin service-type ssh
[Huawei] user-interface console 0
[Huawei-ui-console0] authentication-mode aaa
```

**逐行解释**

> - aaa：进入 AAA（认证、授权、计费）配置视图，这是管理"用户账号"的地方。 - local user admin password irreversible-cipher Huawei@123：创建本地用户 admin，密码用不可逆加密保存 （VRP 推荐写法）。 - local-user admin privilege level 15：给用户最高权限级别 15（0～15，数字越大权限越高）。 - local-user admin service-type ssh：允许该用户用 SSH 登录。 - user-interface console 0：进入 Console 用户界面视图。 - authentication-mode aaa：把 Console 登录改为 AAA 认证，这样下次插线就得输账号密码了。

#### 4.7.1 ? 帮助：随叫随到的"老师"

在任意位置敲 ?，系统会列出可用的命令或参数：

```text
<Huawei> dis? display
```

```text
[Huawei] interface ?
```

#### 4.7.3 历史命令回显

VRP 会记住你敲过的命令，用上箭头 ↑ 就能调出上一条，下箭头 ↓ 往后翻。反复配多台设备时，这个功能是"续命神器"，不用一遍遍重敲。

```text
<Huawei> display history-command
```

#### 4.8.2 从备份恢复配置

```text
<Huawei> tftp 192.168.1.100 get backup-vrpcfg.zip vrpcfg.zip
<Huawei> reboot
```

## 第2篇 交换机：局域网的交通警察

### 第5章 交换机是怎么"聪明"起来的

> 想象一间大教室，老师要找"坐在第三排靠窗的小明"交作业。如果老师站在门口扯着嗓子喊："小明！第三排靠窗的小明在吗？"—全班几十号人都得抬头回应，这就是集线器的工作方式，吵闹又低效。后来老师学聪明了，手里有了张座位表：要找谁，瞅一眼表，直接走到那个座位旁边轻声说。"座位表"就是交换机里的 MAC 地址表，它让交换机从"大喇叭"进化成了"记得每个人座位的聪明人"。

#### 5.1.4 全双工与自动协商：告别"对讲机"时代

在华为设备上查看和设置端口双工与速率：

```text
[Huawei] interface GigabitEthernet0/0/1
[Huawei-GigabitEthernet0/0/1] undo negotiation auto
[Huawei-GigabitEthernet0/0/1] duplex full
[Huawei-GigabitEthernet0/0/1] speed 100
[Huawei-GigabitEthernet0/0/1] display this
```

**逐行解释**

> - undo negotiation auto：关闭自动协商（默认开启）。只有在对方设备不支持自动协商、或需要强制指定时才这么做。 - duplex full：强制全双工模式。 - speed 100：强制速率为 100Mbit/s。 - display this：显示当前视图下的配置，确认刚才的设置已生效。实践忠告：能自动协商就别强制。手动写死 speed/duplex 是很多"速率不匹配"故障的根源—你把一端强制 100M 全双工，另一端还在自动协商，就可能协商成 100M 半双工，性能骤降还伴随大量冲突。除非你很清楚对方设备行为，否则让它们自己商量。

#### 5.2.3 在华为设备上查看 MAC 地址

每台华为设备自己也有 MAC 地址，常用管理接口的 MAC 可以查：

```text
<Huawei> display interface GigabitEthernet0/0/1
```

```text
[Huawei] display bridge mac-address
```

> 参考输出：`System bridge MAC address: 00e0-fc12-3456`

**逐行解释**

> - display interface GigabitEthernet0/0/1：查看接口的详细信息，其中"Hardware address"就是该接口的 MAC 地址。 - display bridge mac-address：查看设备的"系统桥 MAC 地址"。对于交换机，很多逻辑接口（如 VLANIF）会共用这个系统 MAC，它是设备身份的重要标识。

#### 5.3.2 表项结构与老化机制

VLAN 该 MAC 所属 VLAN（第 6 章讲） 1类型动态学习 / 静态配置 dynamic / static剩余老化时间条目还能存活多久 300s（表 5-2：MAC 地址表项结构）老化（Aging）是个重要设计：如果一台电脑关机或换了位置，表里的旧记录不能永久留着。VRP 默认老化时间是 300 秒（5 分钟）—超过这个时间没有任何以该 MAC 为源的帧出现，条目就被自动删除。

```text
[Huawei] mac-address aging-time 600
[Huawei] display mac-address aging-time 收到帧 源MAC=A 查MAC表 有A则更新 查目的MAC 找B的位置 转发/泛洪 已知单播/未知泛洪
```

**逐行解释**

> - mac-address aging-time 600：把 MAC 地址表老化时间改为 600 秒。网络拓扑稳定、终端多的场合可以适当调长，减少"反复学习"；终端频繁变动则调短。 - display mac-address aging-time：查看当前生效的老化时间，确认修改成功。静态条目（static）不会老化，管理员手动配置，用于关键设备固定绑定（配合端口安全，第 8 章讲）。动态条目（dynamic）才是交换机自己学的，会老化。

#### 5.5.4 用命令验证你的推演

推演完，可以用 VRP 命令看表验证。假设按上面拓扑配好，主机互 ping 之后查表：

```text
<Huawei> display mac-address
```

**逐行解释**

> - 每台互通过信的主机，其 MAC 都会出现在表里，对应它接入的端口。 - 三台主机对应三条记录，说明交换机已经"记住"了 A、B、C 的座位。 - Age(s) 在 ping 之后会刷新（回零重新计时），因为通信产生的帧带上了新的源 MAC，触发了学习更新。 - 如果某台主机一直没通信，它的条目会在 300 秒后消失—这就是老化机制在起作用。动手小实验：在 eNSP 中搭这个拓扑，先 display mac-address 看空表，再让 PC1 ping PC2，立刻再查一次，观察表怎么"长"出来；然后把 PC1 的网线拔掉，等 5 分钟再查，看条目是否老化消失。这个实验能把"学习"和"老化"两个抽象概念变成肉眼可见的现象。

#### 5.7 查看 MAC 地址表：display mac-address 实战

理论最后落到命令。华为 VRP 提供了完善的 MAC 表查看与维护命令，这是排障的常用工具。

```text
<Huawei> display mac-address
```

```text
<Huawei> display mac-address summary
<Huawei> display mac-address 00e0-fc12-3456
<Huawei> display mac-address flapping record
```

**逐行解释**

> - display mac-address：列出整张 MAC 地址表。输出中每行是一条记录：MAC Address 是学到的地址，VLAN/VSI 是所属 VLAN，Learned-From 是从哪个口学到的，Type 为 dynamic（动态学习）或 static（静态配置），Age(s) 是剩余老化秒数。Total items displayed 给出条目总数。 - display mac address summary：按端口、VLAN 汇总统计 MAC 条目数量，快速看出哪个口下挂了多少设备。 - display mac-address 00e0-fc12-3456：只查某个特定 MAC 的记录，排障时"定向打击"很方便。 - display mac-address flapping record：查看"MAC 漂移记录"—如果某个 MAC 频繁在两个端口间跳，这里会留下痕迹，是排查环路和仿冒攻击的重要线索（第 7、8 章会用到）。常用命令作用典型场景 display mac-address 查看完整 MAC 表确认某设备 MAC 是否在表、在哪个口 display mac-address summary 汇总统计快速掌握各端口学习情况 display mac-address &lt;MAC&gt; 查询指定 MAC 定位特定设备位置 display mac-address flapping record 查看漂移记录排查环路、MAC 仿冒 mac-address aging-time &lt;秒&gt; 修改老化时间调整表项存活时长 undo mac-address 清空动态 MAC 表强制设备重新学习（临时手段） 排障心法：用户说"电脑 A 突然 ping 不通电脑 B"，第一步常常是 display mac-address | include &lt;MAC&gt; （部分 VRP 支持管道符过滤），看 A 的 MAC 到底被学在哪个口。如果发现学到了错误的端口，或压根没学到，问题往往出在物理链路、环路或端口安全上。

### 第6章 VLAN与Trunk：给网络"划格子"

> 想象一栋没有隔墙的开放式办公楼：财务在算账、研发在讨论代码、访客在等咖啡，几百号人全挤在一个大厅里。财务冲着人群喊一句"张会计，这笔款批了吗？"，所有人都得抬头听一眼—这就是第5章讲过的"广播域"。后来物业决定砌墙：财务一间、研发一间、访客一间，每个房间只能听见自己屋里的喊声。砌墙并没有改变"谁坐在哪"，却把吵闹的大厅切成了安静的隔间。VLAN（虚拟局域网） 干的正是这件事：不动一根网线，就在二层网络上"砌墙划格子"。

#### 6.4.1 创建VLAN

配置 VLAN 的第一步是"造格子"—把 VLAN 创建出来。

```text
<Huawei> system-view
[Huawei] sysname SW1
[SW1] vlan 10
[SW1-vlan10] description Finance
[SW1-vlan10] quit
[SW1] vlan batch 20 30
[SW1] display vlan
```

**逐行解释**

> system-view：从用户视图进入系统视图（特权配置模式），这是所有配置的前提。 sysname SW1：把设备名改为 SW1，方便多设备环境下辨认。 vlan 10：创建 VLAN 10 并进入该 VLAN 视图。如果该 VLAN 已存在，则直接进入，不会报错。 description Finance：给 VLAN 10 起个描述名"Finance"（财务），便于运维识别。描述只在本机有意义，不跨设备传播。 quit：退出当前视图，回到系统视图。 vlan batch 20 30：批量创建 VLAN 20 和 VLAN 30。要一次创建几十个 VLAN 时，这条命令能省下大量手写时间，也可写成 vlan batch 10 to 50 创建一段连续 VLAN。 Trunk 链路用 802.1Q 标签区分不同 VLAN 的帧，一根线传递多个 VLAN。 display vlan：查看已创建的 VLAN 列表及其端口成员，确认配置结果。

#### 6.4.2 配置Access端口

接着把连接 PC 的端口划进对应 VLAN。以 SW1 为例：

```text
[SW1] interface GigabitEthernet0/0/1
[SW1-GigabitEthernet0/0/1] port link-type access
[SW1-GigabitEthernet0/0/1] port default vlan 10
[SW1-GigabitEthernet0/0/1] quit
[SW1] interface GigabitEthernet0/0/2
[SW1-GigabitEthernet0/0/2] port link-type access
[SW1-GigabitEthernet0/0/2] port default vlan 20
[SW1-GigabitEthernet0/0/2] quit
```

**逐行解释**

> interface GigabitEthernet0/0/1：进入千兆以太网口 GE0/0/1 的接口视图。GigabitEthernet 常缩写为 GE。 port link-type access：把端口链路类型设为 Access。华为端口默认是 Hybrid，所以这一步不能省。 port default vlan 10：设置该 Access 口的默认 VLAN（PVID）为 10。这条命令等价于把端口"划进" VLAN 10—收进来的 Untagged 帧会被打上 VID=10 的标签，发出去的帧会剥掉标签。第二个接口同理，划进 VLAN 20。配置顺序有讲究：必须先 port link-type access，再 port default vlan。如果端口当前是 Trunk/ Hybrid，直接写 port default vlan 会报错。就像先确定"这个座位是单人的"，再安排"谁坐这儿"。

#### 6.4.3 配置Trunk端口

现在配置两台交换机之间的互联口，让它同时承载 VLAN 10 和 VLAN 20。

```text
[SW1] interface GigabitEthernet0/0/24
[SW1-GigabitEthernet0/0/24] port link-type trunk
[SW1-GigabitEthernet0/0/24] port trunk allow-pass vlan 10 20
[SW1-GigabitEthernet0/0/24] quit
```

```text
[SW2] interface GigabitEthernet0/0/24
[SW2-GigabitEthernet0/0/24] port link-type trunk
[SW2-GigabitEthernet0/0/24] port trunk allow-pass vlan 10 20
[SW2-GigabitEthernet0/0/24] quit
```

**逐行解释**

> port link-type trunk：把端口设为 Trunk 类型。 port trunk allow-pass vlan 10 20：设置允许通过的 VLAN 列表为 10 和 20。只有列表里的 VLAN，其 tagged 帧才能从这个口进出。这条命令很关键—默认 Trunk 只允许 VLAN 1 通过，如果不加这条，VLAN 10、20 的帧一个都过不去，两台交换机下面的 PC 就跨不通。两台交换机的 Trunk 口要做相同配置（类型一致、允许列表一致），否则会出现"一边放行、一边丢弃"的怪现象。如果要允许所有 VLAN，可写 port trunk allow-pass vlan all；隔离特定 VLAN 用 undo port trunk allow-pass vlan 1（把默认 VLAN 1 从列表里拿掉，是常见的安全加固动作）。

#### 6.4.4 配置Hybrid端口（进阶）

最后看一个 Hybrid 的例子：GE0/0/3 接 IP 电话（语音 VLAN 20，带标签），电话下面串接 PC（数据 VLAN 10，不带标签）。

```text
[SW1] interface GigabitEthernet0/0/3
[SW1-GigabitEthernet0/0/3] port link-type hybrid
[SW1-GigabitEthernet0/0/3] port hybrid pvid vlan 10
[SW1-GigabitEthernet0/0/3] port hybrid untagged vlan 10
[SW1-GigabitEthernet0/0/3] port hybrid tagged vlan 20
[SW1-GigabitEthernet0/0/3] quit
```

**逐行解释**

> port link-type hybrid：设为 Hybrid（虽然是默认值，写出来更清晰）。 port hybrid pvid vlan 10：把端口 PVID 设为 10，收到的 Untagged 帧（来自 PC）会被打上 VID=10 的标签。 port hybrid untagged vlan 10：发送 VLAN 10 的帧时剥掉标签，交给不认标签的 PC。 port hybrid tagged vlan 20：发送 VLAN 20 的帧时保留标签，交给能识别标签的 IP 电话。

#### 6.4.5 验证配置

配完一定要验证。VRP 提供了几条最常用的"验收命令"。

```text
<SW1> display vlan
<SW1> display port vlan
<SW1> display vlan 10
```

**逐行解释**

> display vlan：列出所有 VLAN 及其包含的端口。输出中能看到 VLAN 10 里有 GE0/0/1 （Access）和 GE0/0/24（Trunk），VLAN 20 里有 GE0/0/2 和 GE0/0/24。 display port vlan：按端口列出链路类型、PVID 和 Tagged/Untagged 的 VLAN 列表—这是排查"端口到底划没划对"最常用的命令，比 display vlan 更直观。 display vlan 10：只看 VLAN 10 的详细信息。常用命令作用典型场景 vlan 10 / vlan batch 10 20 创建单个 / 批量 VLAN 规划阶段"造格子" port link-type access 设为 Access 口接 PC、打印机等终端 port default vlan 10 设置 Access 口默认 VLAN 把终端划进指定 VLAN port link-type trunk 设为 Trunk 口交换机互联 port trunk allow-pass vlan 10 20 设置 Trunk 允许列表决定哪些 VLAN 跨交换机 port trunk pvid vlan 99 设置 Trunk 的 PVID 修改 Native VLAN（见 6.5） display port vlan 查看端口类型与 VLAN 归属配置验收、故障排查 （表 6-3：华为 VRP VLAN 常用配置与查看命令） 动手小实验：在 eNSP（第28章）里搭图 6-3 的拓扑，先不配 Trunk 的 allow-pass，让 PC1 ping PC3 —会发现不通；再加上 port trunk allow-pass vlan 10 20—立刻通了。这种"配置前后对比"能把 Trunk 允许列表的作用刻进脑子里。再让 PC1 ping PC2（不同 VLAN），会发现依然不通—这就引出了 6.6 节的问题。

#### 6.5.3 Native VLAN的安全隐患：VLAN跳跃攻击

用 undo port trunk allow-pass vlan 1 把默认 VLAN 1 从 Trunk 上拿掉，同时所有用户端口不要用 VLAN 1。启用端口安全、DHCP Snooping、DAI 等二层防护（第8章、第17章会涉及）。

```text
[SW1] vlan 99
[SW1-vlan99] quit
[SW1] interface GigabitEthernet0/0/24
[SW1-GigabitEthernet0/0/24] port trunk pvid vlan 99
[SW1-GigabitEthernet0/0/24] undo port trunk allow-pass vlan 99
[SW1-GigabitEthernet0/0/24] port trunk allow-pass vlan 10 20
```

**逐行解释**

> vlan 99：创建一个专用 VLAN 99，专门当"空"的 Native VLAN，不放任何业务。 port trunk pvid vlan 99：把 Trunk 的 PVID 改为 99。这样 Native VLAN 就是 99 而不是 1。 1. 2. 3. undo port trunk allow-pass vlan 99：不允许 VLAN 99 通过 Trunk—"裸奔帧"到此为止，双标签攻击失效。 port trunk allow-pass vlan 10 20：只放行真正需要的业务 VLAN。

#### 6.6.2 三种主流方案

方案二：三层交换机 + VLANIF 接口（最常用）三层交换机既能二层交换，又能三层路由。给每个 VLAN 创建一个逻辑的 VLANIF 接口（也叫 SVI，交换虚拟接口），配上网关 IP，交换机就能在各 VLANIF 之间直接路由，硬件转发、速度快、不占外部链路。这是目前企业网的主流方案。

```text
[SW1] interface Vlanif 10
[SW1-Vlanif10] ip address 192.168.10.1 255.255.255.0
[SW1-Vlanif10] quit
[SW1] interface Vlanif 20
[SW1-Vlanif20] ip address 192.168.20.1 255.255.255.0
[SW1-Vlanif20] quit
[SW1] display ip interface brief
```

**逐行解释**

> interface Vlanif 10：创建并进入 VLAN 10 对应的三层逻辑接口。它代表 VLAN 10 的"网关"。 ip address 192.168.10.1 255.255.255.0：给 VLANIF 10 配 IP，这个地址就是 VLAN 10 内 PC 的默认网关。 display ip interface brief：查看各三层接口的 IP 与状态，确认 VLANIF 已 up。注意前提：VLAN 10、20 必须已经创建，且至少有一个物理口属于该 VLAN 且状态为 up，否则 VLANIF 起不来。方案三：三层物理口（路由口） 把交换机的某个物理口用 undo portswitch 命令切换成三层路由口，直接配 IP 当路由器接口用。适合交换机与路由器/防火墙对接的场景。

#### 6.7.2 GVRP的配置与注册模式

配置 GVRP 分三层：全局开启、端口开启、设置注册模式。

```text
[SW1] gvrp
[SW1] interface GigabitEthernet0/0/24
[SW1-GigabitEthernet0/0/24] port link-type trunk
[SW1-GigabitEthernet0/0/24] port trunk allow-pass vlan all
[SW1-GigabitEthernet0/0/24] gvrp
[SW1-GigabitEthernet0/0/24] gvrp registration normal
<SW1> display gvrp status
<SW1> display gvrp statistics
```

**逐行解释**

> - gvrp（系统视图下）：全局启用 GVRP 功能。不开启的话，端口上的 GVRP 配置不生效。 gvrp（接口视图下）：在该 Trunk 口上启用 GVRP。GVRP 报文只能通过启用了 GVRP 的 Trunk 口传播。 gvrp registration normal：设置注册模式为 normal（正常），既允许 VLAN 注册进来，也允许把本机的 VLAN 通告出去。另外两种模式：fixed（固定，只通告本机手工配置的 VLAN，不接受邻居动态注册的 VLAN）、forbidden（禁止，不允许任何动态 VLAN 通过）。 display gvrp status：查看 GVRP 是否在全局启用。 display gvrp statistics：查看各端口 GVRP 报文的收发统计，用于确认邻居是否在正常"传话"。演进提示：GVRP 是较老的技术，较新的 VRP 版本（如 VRP8）已推出 MVRP（Multiple VLAN Registration Protocol，多 VLAN 注册协议） 作为替代，命令为 mvrp。新项目若确有自动注册需求，优先看设备是否支持 MVRP。

### 第7章 STP 生成树：破解网络"环路"谜题

> 某年双十一前夜，某电商仓库的网络突然"瘫"了—不是断网，而是慢到几乎打不开页面。网管员小王排查了三个小时，最后发现是新来的实习生为了" redundancy（冗余）"，把两根网线同时插在了两台交换机之间，结果好心办了坏事。这个看似"更可靠"的连接，反而让整个二层网络陷入瘫痪。这就是本章要破解的"环路谜题"。

#### 7.4.1 基础配置命令

华为交换机默认可能未开启 STP，或者运行的是 STP 的某个模式。开启和配置 STP 的命令如下：

```text
<Huawei> system-view
[Huawei] sysname SW1
[SW1] stp enable
[SW1] stp mode stp
[SW1] stp root primary
[SW1] quit
<SW1> save
```

```text
[SW2] stp root secondary
```

**逐行解释**

> system-view：从用户视图进入系统视图（配置模式），所有全局配置都在这里进行。 sysname SW1：把设备命名为 SW1，方便识别（相当于给设备起个名字）。 stp enable：全局开启 STP 功能。华为交换机在部分版本默认开启，但显式配置是好习惯。 stp mode stp：设置 STP 工作模式为传统 STP（对应 IEEE 802.1D）。可选模式还有 rstp（快速生成树）和 mstp（多实例生成树）。 stp root primary：将本机设为主根桥。这是一条"快捷命令"，本质是把桥优先级自动设为 0（最小值），确保本机成为根桥。 quit：退回上一级视图。 save：保存配置，防止重启丢失。如果想指定设备为备份根桥，用：

#### 7.4.2 手工指定桥优先级与端口参数

除了快捷命令，也可以手动精确控制：

```text
[SW3] stp priority 8192
[SW3] interface GigabitEthernet0/0/1
[SW3-GigabitEthernet0/0/1] stp cost 20000
[SW3-GigabitEthernet0/0/1] stp port priority 16
[SW3-GigabitEthernet0/0/1] quit
```

#### 7.4.3 查看 STP 状态

配置完怎么验证？用 display stp 家族命令：

```text
<SW1> display stp
<SW1> display stp brief
<SW1> display stp interface GigabitEthernet0/0/1
```

#### 7.4.4 典型案例分析

场景：三台交换机 SW1、SW2、SW3 组成三角形，要求 SW1 为主根、SW2 为备根，SW3 与 SW2 之间的链路作为备份（平时阻塞）。

```text
[SW1] display stp brief
```

> 参考输出：`MSTID Port Role STP State Protection 0 GE0/0/1 ROOT FORWARDING NONE 0 GE0/0/2 DESI FORWARDING NONE 0 GE0/0/3 ALTE DISCARDING NONE`

#### 7.5.2 MSTP（多实例生成树，IEEE 802.1s）

华为配置 MSTP 的关键命令：

```text
[SW1] stp mode mstp
[SW1] stp region-configuration
[SW1-mst-region] region-name Huawei
[SW1-mst-region] instance 1 vlan 10
[SW1-mst-region] instance 2 vlan 20
[SW1-mst-region] active region-configuration
[SW1-mst-region] quit
```

### 第8章 链路聚合与端口安全

> 想象你每天上下班都要经过一座跨江大桥。这座大桥只有一条车道，每天早晚高峰堵得水泄不通。市长的解决方案出人意料—不是限行，而是再 parallel 修几座一模一样的桥，看起来像一座"超宽大桥"。更妙的是，其中一座桥施工封闭时，交警会提前指挥车辆改走其他桥，你几乎感觉不到拥堵。这就是链路聚合（Eth-Trunk）的故事：把多条物理链路"绑"成一条逻辑链路，带宽叠加、互为备份。

#### 8.2.1 手工负载分担模式配置

在 SW1 上配置：

```text
<SW1> system-view
[SW1] interface Eth-Trunk 1
[SW1-Eth-Trunk1] quit
[SW1] interface GigabitEthernet0/0/1
[SW1-GigabitEthernet0/0/1] eth-trunk 1
[SW1-GigabitEthernet0/0/1] quit
[SW1] interface GigabitEthernet0/0/2
[SW1-GigabitEthernet0/0/2] eth-trunk 1
[SW1-GigabitEthernet0/0/2] quit
```

**逐行解释**

> interface Eth-Trunk 1：创建（如果不存在则新建）并进入 Eth-Trunk 1 接口视图。Eth-Trunk 是一个"逻辑接口"，编号范围通常是 0~63。 quit：退回系统视图。 interface GigabitEthernet0/0/1：进入物理接口 GE0/0/1。 eth-trunk 1：把该物理接口加入 Eth-Trunk 1。加入后，这个物理口不再作为独立三层/二层接口使用，而是成为聚合组的成员。对 GE0/0/2 重复同样操作。 SW2 上做完全相同的配置（两台交换机都要创建 Eth-Trunk 并加入成员口）。手工模式下两端不需要跑 LACP，但必须保证两端加入的成员口一一对应。

#### 8.2.2 静态 LACP 模式配置

接下来是生产中更常用的静态 LACP 模式：

```text
<SW1> system-view
[SW1] interface Eth-Trunk 1
[SW1-Eth-Trunk1] mode lacp-static
[SW1-Eth-Trunk1] max active-linknumber 2
[SW1-Eth-Trunk1] quit
[SW1] interface GigabitEthernet0/0/1
[SW1-GigabitEthernet0/0/1] eth-trunk 1
[SW1-GigabitEthernet0/0/1] lacp priority 100
[SW1-GigabitEthernet0/0/1] quit
[SW1] interface GigabitEthernet0/0/2
[SW1-GigabitEthernet0/0/2] eth-trunk 1
[SW1-GigabitEthernet0/0/2] quit
[SW1] interface GigabitEthernet0/0/3
[SW1-GigabitEthernet0/0/3] eth-trunk 1
[SW1-GigabitEthernet0/0/3] quit
```

**逐行解释**

> mode lacp-static：把 Eth-Trunk 的工作模式设为静态 LACP。注意：修改模式前，Eth-Trunk 下不能有成员口，所以要先改模式，再加成员口（顺序很重要）。 max active-linknumber 2：设置最大活动链路数为 2。我们加入了 3 个成员口，但只有 2 条同时转发，第 3 条作为备份。 lacp priority 100：设置该成员口的 LACP 优先级为 100（默认 32768）。优先级数值越小越优先 —优先级高的接口优先成为活动链路。这里把 GE0/0/1 设为高优先级，确保它成为活动链路。哪两条链路成为活动链路？LACP 根据"系统优先级 + 系统 MAC"确定主动端（Actor），再由主动端根据"接口优先级 + 接口编号"挑选活动接口。数值越小越优先。所以 GE0/0/1（优先级 100）和 GE0/0/2 （默认 32768，但编号小于 GE0/0/3）成为活动链路，GE0/0/3 作为备份。

#### 8.2.4 查看与验证

配置完成后，用以下命令验证：

```text
<SW1> display eth-trunk 1
<SW1> display interface Eth-Trunk 1
<SW1> display lacp statistics eth-trunk 1
```

#### 8.2.5 负载分担方式

可以修改哈希算法：

```text
[SW1] interface Eth-Trunk 1
[SW1-Eth-Trunk1] load-balance src-dst-mac
```

#### 8.2.6 二层与三层 Eth-Trunk

前面配置的 Eth-Trunk 工作在二层（作为交换端口），但 Eth-Trunk 也可以作为三层接口使用—直接给它配 IP 地址，参与路由转发。这在核心层很常见：

```text
[SW1] interface Eth-Trunk 1
[SW1-Eth-Trunk1] undo portswitch
[SW1-Eth-Trunk1] ip address 10.1.1.1 255.255.255.252
[SW1-Eth-Trunk1] quit
```

#### 8.3.2 端口安全的基本配置

```text
[SW1] interface GigabitEthernet0/0/10
[SW1-GigabitEthernet0/0/10] port-security enable
[SW1-GigabitEthernet0/0/10] port-security max-mac-num 1
[SW1-GigabitEthernet0/0/10] port-security protect-action shutdown
[SW1-GigabitEthernet0/0/10] quit
```

**逐行解释**

> port-security enable：在该接口上启用端口安全功能。 port-security max-mac-num 1：设置该端口允许学习的最大 MAC 地址数为 1。也就是说，这个端口只能接一台设备；接第二台就会被处理。 port-security protect-action shutdown：设置违规保护动作为 shutdown（关闭端口）。这是最严格的动作—一旦有非法 MAC 接入，端口直接被关闭（Err-Down 状态），需要管理员手工恢复或配置自动恢复。

#### 8.3.3 三种安全动作

如果端口被 shutdown 变成 Err-Down 状态，怎么恢复？有两种方法：一是手工在接口下执行 shutdown 再undo shutdown（先关后开，让端口重新初始化）；二是配置自动恢复：

```text
[SW1] error-down auto-recovery cause port-security interval 300
```

此外，Sticky MAC 还有"老化时间"的概念。默认情况下，安全 MAC 地址（包括 Sticky MAC）不会老化，会一直保留在配置里。但某些场景（如笔记本频繁更换）可以配置老化：

```text
[SW1] interface GigabitEthernet0/0/10
[SW1-GigabitEthernet0/0/10] port-security aging-time 300
```

#### 8.3.4 MAC 地址绑定与 Sticky MAC

方式一：静态绑定（手工配置）管理员手工把允许的 MAC 地址写进配置：

```text
[SW1] interface GigabitEthernet0/0/10
[SW1-GigabitEthernet0/0/10] port-security enable
[SW1-GigabitEthernet0/0/10] port-security mac-address 00e0-fc01-0203
```

方式二：Sticky MAC（粘滞 MAC）Sticky MAC 是"自动学习 + 自动固化"：端口先自动学习接入设备的 MAC，然后把这些 MAC "粘"进配置（相当于自动登记），后续只有这些 MAC 能通过。这样既省去手工录入，又能锁定合法设备。

```text
[SW1] interface GigabitEthernet0/0/10
[SW1-GigabitEthernet0/0/10] port-security enable
[SW1-GigabitEthernet0/0/10] port-security mac-address sticky
[SW1-GigabitEthernet0/0/10] port-security max-mac-num 1
```

#### 8.3.5 端口隔离

端口隔离（Port Isolation）是另一项实用的二层安全功能：把同一 VLAN 内的某些端口互相隔离，使它们不能直接通信，但都能与上联口通信。典型场景是酒店客房、宿舍—每个房间都能上网，但房间之间互相访问不到。

```text
[SW1] interface GigabitEthernet0/0/11
[SW1-GigabitEthernet0/0/11] port-isolate enable group 1
[SW1-GigabitEthernet0/0/11] quit
[SW1] interface GigabitEthernet0/0/12
[SW1-GigabitEthernet0/0/12] port-isolate enable group 1
[SW1-GigabitEthernet0/0/12] quit
```

#### 8.4.2 核心交换机配置（SW1）

```text
<SW1> system-view
[SW1] sysname SW1
[SW1] interface Eth-Trunk 1
[SW1-Eth-Trunk1] mode lacp-static
[SW1-Eth-Trunk1] max active-linknumber 2
[SW1-Eth-Trunk1] load-balance src-dst-mac
[SW1-Eth-Trunk1] quit
[SW1] interface GigabitEthernet0/0/1
[SW1-GigabitEthernet0/0/1] eth-trunk 1
[SW1-GigabitEthernet0/0/1] quit
[SW1] interface GigabitEthernet0/0/2
[SW1-GigabitEthernet0/0/2] eth-trunk 1
[SW1-GigabitEthernet0/0/2] quit
[SW1] interface GigabitEthernet0/0/3
[SW1-GigabitEthernet0/0/3] eth-trunk 1
[SW1-GigabitEthernet0/0/3] quit
```

#### 8.4.3 接入端口安全配置（SW1）

```text
[SW1] interface GigabitEthernet0/0/10
[SW1-GigabitEthernet0/0/10] port-security enable
[SW1-GigabitEthernet0/0/10] port-security mac-address sticky
[SW1-GigabitEthernet0/0/10] port-security max-mac-num 1
[SW1-GigabitEthernet0/0/10] port-security protect-action restrict
[SW1-GigabitEthernet0/0/10] quit
```

#### 8.4.4 验证命令

```text
<SW1> display eth-trunk 1
<SW1> display interface Eth-Trunk 1
<SW1> display port-security interface GigabitEthernet0/0/10
```

## 第3篇 路由器：数据包的导航仪

### 第9章 路由基础：路由器如何"看地图"

> 你有没有用过手机导航？输入目的地，它立刻规划出一条路线—走哪条路、在哪转弯、预计多久到达。路由器干的就是这个活，只不过它导航的是数据包。当你打开一个网页，数据包要从你的电脑跨越千山万水到达服务器，中间要经过十几个路由器，每个路由器都像一个小导航仪，看一眼数据包的目的地址，查一下自己手里的"地图"（路由表），然后决定把它从哪个出口送出去。

#### 9.2.1 初识路由表

```text
<Huawei> display ip routing-table
```

> 参考输出：`Route Flags: R - relay, D - download to fib`

#### 9.2.2 路由表是怎么来的？三大来源

2. 静态路由（Static）管理员手工配置的路由。适合网络规模小、拓扑稳定的场景。优点是简单、可控、不占用带宽（不跑协议）；缺点是不会自动适应拓扑变化—链路断了，静态路由还在，数据包会继续往"断桥"上送。华为命令：

```text
[Huawei] ip route-static 10.1.1.0 255.255.255.0 192.168.1.2
```

#### 9.4.1 基本配置命令

```text
<Huawei> system-view
[Huawei] sysname R1
[R1] interface GigabitEthernet0/0/0
[R1-GigabitEthernet0/0/0] ip address 192.168.1.1 255.255.255.0
[R1-GigabitEthernet0/0/0] quit
[R1] ip route-static 10.1.1.0 255.255.255.0 192.168.1.2
```

**逐行解释**

> system-view：进入系统视图。 sysname R1：命名路由器为 R1。 interface GigabitEthernet0/0/0：进入接口视图。 ip address 192.168.1.1 255.255.255.0：配置接口 IP 地址和子网掩码。配置后，路由器自动生成 192.168.1.0/24 的直连路由。 quit：退回系统视图。 ip route-static 10.1.1.0 255.255.255.0 192.168.1.2：添加一条静态路由—目的网段 10.1.1.0/24，下一跳 192.168.1.2（即 R2 的接口地址）。 R2 的配置类似：配置接口 IP，并（如需回包）添加回程静态路由指向 R1。

#### 9.4.2 出接口 vs 下一跳

```text
[R1] ip route-static 10.1.1.0 255.255.255.0 192.168.1.2
[R1] ip route-static 10.1.1.0 255.255.255.0 GigabitEthernet0/0/0
```

#### 9.4.3 默认路由

有一类特殊的静态路由极其常用—默认路由（Default Route），目的地址为 0.0.0.0/0，掩码全 0，匹配所有目的地址：

```text
[R1] ip route-static 0.0.0.0 0.0.0.0 192.168.1.254
```

默认路由还有一种"高级玩法"—浮动静态路由，用于链路备份。做法是配置两条默认路由，优先级一高一低：

```text
[R1] ip route-static 0.0.0.0 0.0.0.0 192.168.1.254 preference 60
[R1] ip route-static 0.0.0.0 0.0.0.0 192.168.1.253 preference 100
```

#### 9.4.4 验证路由

```text
<R1> display ip routing-table
<R1> display ip routing-table 10.1.1.1
<R1> display ip routing-table protocol static
```

验证连通性用 ping 和 tracert：

```text
<R1> ping -a 192.168.1.1 10.1.1.1
<R1> tracert 10.1.1.1
```

#### 9.5 本章小结

匹配是第一原则：掩码越长越优先，与协议优先级无关。 ③ 掩码长度相同时，比较优先级（Pre）：直连 0 &gt; OSPF 10 &gt; 静态 60 &gt; RIP 100 。 ④ 优先级也相同时比较开销（Cost），数值小者胜；三者皆同则形成等价路由可负载分担。 ⑤ 默认路由 0.0.0.0/0 掩码最短，只在无更精确匹配时生效，是访问互联网的"最后出口" 。

```text
[R1] display ip routing-table
```

> 参考输出：`Route Flags: R - relay, D - download to fib Destination/Mask Proto Pre Cost NextHop Interface 0.0.0.0/0 Static 60 0 10.0.0.2 GE0/0/0 10.1.1.0/24 Direct 0 0 0.0.0.0 GE0/0/1 192.168.1.0/24 OSPF 10 20 10.0.0.2 GE0/0/0`

### 第10章 静态路由与默认路由

> 想象你刚到一座陌生的城市，手里没有手机导航，只有一张纸质地图。你想去一家餐馆，于是拿笔在地图上把要经过的每条街道都画了一遍—这就是"静态路由"。它简单、可靠、完全由你说了算，但城市一旦修路改道，你就得重新画。本章我们就从这张"手工绘制的导航地图"讲起，先把两台路由器连通，再逐步把网络做大，然后认识"不知道往哪走就走这条路"的默认路由，最后学一招给主路备

#### 10.2.1 ip route-static 命令拆解

举一个具体的例子：

```text
[AR1] ip route-static 192.168.2.0 255.255.255.0 192.168.1.2
```

#### 10.2.2 下一跳与出接口：两种"指路"方式

方式二：指定出接口。直接告诉路由器"从 GigabitEthernet0/0/0 口发出去"，命令写成：

```text
[AR1] ip route-static 192.168.2.0 255.255.255.0 GigabitEthernet0/0/0
```

#### 10.2.3 从零开始：两台路由器的完整配置

先在 AR1 上配置：

```text
<Huawei> system-view
[Huawei] sysname AR1
[AR1] interface GigabitEthernet0/0/0
[AR1-GigabitEthernet0/0/0] ip address 192.168.1.1 255.255.255.0
[AR1-GigabitEthernet0/0/0] quit
[AR1] interface LoopBack 0
[AR1-LoopBack0] ip address 10.1.1.1 255.255.255.255
[AR1-LoopBack0] quit
[AR1] ip route-static 192.168.2.0 255.255.255.0 192.168.1.2
```

再在 AR2 上做对称的配置：

```text
<Huawei> system-view
[Huawei] sysname AR2
[AR2] interface GigabitEthernet0/0/0
[AR2-GigabitEthernet0/0/0] ip address 192.168.1.2 255.255.255.0
[AR2-GigabitEthernet0/0/0] quit
[AR2] interface LoopBack 0
[AR2-LoopBack0] ip address 10.2.2.2 255.255.255.255
[AR2-LoopBack0] quit
[AR2] ip route-static 10.1.1.1 255.255.255.255 192.168.1.1
```

#### 10.2.4 验证配置：display ip routing-table

配置完不要急着庆祝，先用 display ip routing-table 看看路由表：

```text
[AR1] display ip routing-table
```

> 参考输出：`Route Flags: R - relay, D - download to fib`

#### 10.3.1 三台路由器串联

```text
[AR1] ip route-static 192.168.3.0 255.255.255.0 192.168.12.2
[AR2] ip route-static 192.168.3.0 255.255.255.0 192.168.23.3
```

#### 10.3.2 等价静态路由与负载分担

现实网络里常有这样的需求：去往同一个目的地，有两条 equally good 的路径。华为 VRP 允许配置两条目标网段和掩码相同、但下一跳不同的静态路由，形成等价静态路由，实现负载分担。

```text
[AR1] ip route-static 192.168.3.0 255.255.255.0 192.168.12.2
[AR1] ip route-static 192.168.3.0 255.255.255.0 192.168.13.3
```

#### 10.3.3 用路由汇总减少条目

如果 AR2 后面接了很多网段，比如 192.168.16.0/24 到 192.168.31.0/24 共 16 个网段，我们不必在AR1 上写 16 条静态路由。可以用一条汇总路由覆盖它们：

```text
[AR1] ip route-static 192.168.16.0 255.255.240.0 192.168.12.2
```

#### 10.3.4 黑洞路由：把流量"引进垃圾箱"

静态路由还有一个特别的用法—黑洞路由（Blackhole Route），也叫 Null0 路由。它的下一跳指向一个虚拟的空接口 NULL0，凡是被这条路由匹配的数据包都会被悄悄丢弃，就像扔进了一个无底洞。

```text
[AR1] ip route-static 192.168.100.0 255.255.255.0 NULL0
```

#### 10.4.2 配置默认路由

默认路由的配置和普通静态路由写法一样，只是目标网段和掩码写成 0.0.0.0：

```text
[AR1] ip route-static 0.0.0.0 0.0.0.0 192.168.1.1
```

#### 10.5.2 主备链路配置实例

假设 AR1 有两条路可以到达 AR2 后面的 192.168.2.0/24：主路走 GE0/0/0（下一跳 192.168.1.2），备路走 GE0/0/1（下一跳 192.168.12.2）。配置如下：

```text
[AR1] interface GigabitEthernet0/0/0
[AR1-GigabitEthernet0/0/0] ip address 192.168.1.1 255.255.255.0
[AR1-GigabitEthernet0/0/0] quit
[AR1] interface GigabitEthernet0/0/1
[AR1-GigabitEthernet0/0/1] ip address 192.168.12.1 255.255.255.0
[AR1-GigabitEthernet0/0/1] quit
[AR1] ip route-static 192.168.2.0 255.255.255.0 192.168.1.2 preference 60
[AR1] ip route-static 192.168.2.0 255.255.255.0 192.168.12.2 preference 100
```

#### 10.5.3 验证主备切换

平时查看路由表，只能看到主路由：

```text
[AR1] display ip routing-table 192.168.2.0
```

> 参考输出：`Destination/Mask Proto Pre Cost Flags NextHop Interface`

192.168.2.0/24 Static 60 0 RD 192.168.1.2 GigabitEthernet0/0/0备路由"藏"在哪里呢？用 display ip routing-table protocol static 可以看到所有静态路由，包括未激活的：

```text
[AR1] display ip routing-table protocol static Public routing table : Static
```

#### 10.7.2 第二板斧：ping

ping 用来测试连通性，它发送 ICMP 回显请求报文，看对方是否回应。

```text
<AR1> ping 192.168.2.1
```

#### 10.7.3 第三板斧：tracert

```text
<AR1> tracert 192.168.3.1
```

### 第11章 OSPF动态路由：网络"自组织"的魔法

> 还记得上一章手工画"导航地图"的疲惫吗？如果城市里每天都有新路开通、旧路封闭，你还得天天拿笔改地图，是不是想想就头大？现实中真正的大网络就是这样—链路时断时通，设备随时增减。于是网络工程师们发明了一种"会自己画地图"的协议：每台路由器把自己周围的道路情况告诉邻居，邻居再告诉邻居，最后所有人都拼出同一张完整的地图，并且能自动算出最快路线。这就是 OSPF。

#### 11.3.2 Router ID 的选举规则

自动选举有不确定性—接口一变，Router ID 可能跟着变，导致 OSPF 邻居关系重建。所以工程实践中强烈建议手工指定。

```text
[AR1] ospf 1 router-id 1.1.1.1
```

#### 11.5.3 配置 DR 优先级

```text
[AR1] interface GigabitEthernet0/0/0
[AR1-GigabitEthernet0/0/0] ospf dr-priority 100
[AR1-GigabitEthernet0/0/0] quit
```

#### 11.6.3 从 LSDB 到路由表

用命令查看 LSDB：

```text
[AR1] display ospf lsdb
```

#### 11.7 OSPF 网络类型

网络类型典型链路是否选 DR Hello 间隔邻居发现方式NBMA（非广播多路访问） 帧中继、ATM 是 30 秒手工指定邻居（peer）P2P（点到点） PPP、HDLC 串口否 10 秒组播自动发现P2MP（点到多点） 非全连通的 NBMA 改造否 30 秒组播自动发现华为设备上，OSPF 会根据接口封装的链路层协议自动确定网络类型，一般无需手工修改。特殊情况下可用命令修改：

```text
[AR1] interface GigabitEthernet0/0/0
[AR1-GigabitEthernet0/0/0] ospf network-type p2p
```

#### 11.8.1 单区域配置

AR1 的配置：

```text
<Huawei> system-view
[Huawei] sysname AR1
[AR1] interface GigabitEthernet0/0/0
[AR1-GigabitEthernet0/0/0] ip address 192.168.1.1 255.255.255.0
[AR1-GigabitEthernet0/0/0] quit
[AR1] interface LoopBack 0
[AR1-LoopBack0] ip address 1.1.1.1 255.255.255.255
[AR1-LoopBack0] quit
[AR1] ospf 1 router-id 1.1.1.1
[AR1-ospf-1] area 0
[AR1-ospf-1-area-0.0.0.0] network 192.168.1.0 0.0.0.255
[AR1-ospf-1-area-0.0.0.0] network 1.1.1.1 0.0.0.0
[AR1-ospf-1-area-0.0.0.0] quit
[AR1-ospf-1] quit
```

AR2 的配置是对称的：

```text
[AR2] ospf 1 router-id 2.2.2.2
[AR2-ospf-1] area 0
[AR2-ospf-1-area-0.0.0.0] network 192.168.1.0 0.0.0.255
[AR2-ospf-1-area-0.0.0.0] network 2.2.2.2 0.0.0.0
```

silent-interface：让接口"只听不说"。有些接口（比如连接终端用户的接入网口）没必要发 OSPF Hello，反而可能被人伪造 OSPF 报文攻击。把它设为静默接口，OSPF 只把它的网段宣告出去，但不在上面收发 Hello ：

```text
[AR1] ospf 1
[AR1-ospf-1] silent-interface GigabitEthernet0/0/1
```

#### 11.8.2 多区域配置与 ABR

现在把网络扩展成多区域。拓扑：AR1 的 GE0/0/0 在 Area 0，GE0/0/1 在 Area 1，所以 AR1 是一台ABR（区域边界路由器）—连接骨干区域和非骨干区域的路由器。

```text
[AR1] ospf 1 router-id 1.1.1.1
[AR1-ospf-1] area 0
[AR1-ospf-1-area-0.0.0.0] network 192.168.1.0 0.0.0.255
[AR1-ospf-1-area-0.0.0.0] quit
[AR1-ospf-1] area 1
[AR1-ospf-1-area-0.0.0.1] network 192.168.2.0 0.0.0.255
[AR1-ospf-1-area-0.0.0.1] quit
[AR1-ospf-1] quit
```

#### 11.8.3 Cost 开销与带宽参考值

接口类型带宽默认 Cost（参考值 100M） 问题GE 千兆口 1000 Mbps 1 与百兆口同为 1，无法区分FE 百兆口 100 Mbps 1 与千兆口无法区分百兆以下 10 Mbps 10 能区分看出问题了吗？默认参考值 100 Mbps 下，千兆口和百兆口的 Cost 都是 1，OSPF 分不清快慢。解决办法是把参考带宽调大：

```text
[AR1] ospf 1
[AR1-ospf-1] bandwidth-reference 10000
```

如果只想改某个接口的 Cost，可以直接在接口下指定：

```text
[AR1] interface GigabitEthernet0/0/0
[AR1-GigabitEthernet0/0/0] ospf cost 50
```

#### 11.8.4 OSPF 认证配置

接口认证（推荐，基于接口）：

```text
[AR1] interface GigabitEthernet0/0/0
[AR1-GigabitEthernet0/0/0] ospf authentication-mode md5 1 cipher Huawei@123
```

区域认证（在区域视图下配置，区域内所有接口生效）：

```text
[AR1] ospf 1
[AR1-ospf-1] area 0
[AR1-ospf-1-area-0.0.0.0] authentication-mode simple cipher Huawei@123
```

#### 11.9.1 display ospf peer：查邻居

```text
[AR1] display ospf peer
```

#### 11.9.2 display ospf routing：查 OSPF 路由表

```text
[AR1] display ospf routing
```

#### 11.9.3 display ospf lsdb 与 display ospf interface

```text
[AR1] display ospf interface GigabitEthernet0/0/0
```

### 第12章 RIP与路由重分发

> 如果把 OSPF 比作精通地图绘制的现代导航系统，那 RIP 就是网络界的"老式信使"—它不画地图，只知道"去某地要经过几个路口"，然后把消息一站站传下去。这个诞生于 1988 年的协议，如今在生产网络里已不多见，但它背后"距离矢量"的思想是本入门必修课。更要紧的是，现实网络往往不是只有一种协议：老网点跑 RIP，新核心跑 OSPF，出口还有静态路由，怎么让它们互相"听懂"？

#### 12.1.2 RIP 的三个关键数字

计时器默认值作用更新计时器（Update） 30 秒发送路由更新的周期老化计时器（Age） 180 秒路由失效判定时间垃圾回收计时器（Garbage-collect） 120 秒失效路由保留在表中的时间华为 VRP 上可以修改这些计时器：

```text
[AR1] rip 1
[AR1-rip-1] timers rip 30 180 120
```

#### 12.2.1 基本配置

AR1 的配置：

```text
<Huawei> system-view
[Huawei] sysname AR1
[AR1] interface GigabitEthernet0/0/0
[AR1-GigabitEthernet0/0/0] ip address 192.168.1.1 255.255.255.0
[AR1-GigabitEthernet0/0/0] quit
[AR1] rip 1
[AR1-rip-1] version 2
[AR1-rip-1] network 192.168.1.0
[AR1-rip-1] network 10.0.0.0
```

AR2 配置对称：

```text
[AR2] rip 1
[AR2-rip-1] version 2
[AR2-rip-1] network 192.168.1.0
[AR2-rip-1] network 20.0.0.0
```

#### 12.2.3 验证 RIP 配置

用 display rip 系列命令检查：

```text
[AR1] display rip 1 route Route Flags : R - RIP, A - Aging, S - Suppressed, G - Garbage-collect
```

#### 12.2.4 两个实用配置：静默接口与默认路由通告

默认路由通告（default-route-advertise）：企业出口路由器通常有一条指向运营商的默认路由，如何让内网其他 RIP 路由器也知道这条"万能出口"？用 default-route-advertise 把默认路由注入 RIP：

```text
[AR1] rip 1
[AR1-rip-1] default-route-advertise
```

#### 12.3.2 规避机制一：水平分割

在 R2—R3 的例子里，R3 从 R2 学到的"去 X 的路由"不会再通告给 R2，从而切断了互相欺骗的循环。华为设备默认开启水平分割，可用命令查看或配置：

```text
[AR1] interface GigabitEthernet0/0/0
[AR1-GigabitEthernet0/0/0] rip split-horizon
```

#### 12.3.3 规避机制二：毒性逆转

华为 VRP 在 RIP 视图下开启毒性逆转：

```text
[AR1] rip 1
[AR1-rip-1] poison-reverse
```

#### 12.5.3 双向重分发配置实例

先在 AR2 上把 RIP 路由注入 OSPF： RIP域学到路由 ASBR import-route rip OSPF域引入外部路由全网可达互相学习在 ASBR 上执行 import-route，把一种协议的路由引入另一种协议。

```text
[AR2] ospf 1 router-id 2.2.2.2
[AR2-ospf-1] area 0
[AR2-ospf-1-area-0.0.0.0] network 192.168.2.0 0.0.0.255
[AR2-ospf-1-area-0.0.0.0] quit
[AR2-ospf-1] import-route rip 1 cost 10
[AR2-ospf-1] quit
```

再把 OSPF 路由注入 RIP：

```text
[AR2] rip 1
[AR2-rip-1] version 2
[AR2-rip-1] network 192.168.1.0
[AR2-rip-1] import-route ospf 1 cost 3
[AR2-rip-1] import-route static cost 2
```

#### 12.6.2 规避方法一：路由过滤

第一步，定义前缀列表，只允许特定网段：

```text
[AR2] ip ip-prefix FROM-RIP index 10 permit 10.0.0.0 8
[AR2] ip ip-prefix FROM-RIP index 20 deny 0.0.0.0 0 less-equal 32
```

第二步，在重分发时应用过滤：

```text
[AR2] ospf 1
[AR2-ospf-1] import-route rip 1 cost 10 route-policy FROM-RIP-POLICY
```

或者在协议视图下用 filter-policy 过滤收发路由：

```text
[AR2] rip 1
[AR2-rip-1] filter-policy ip-prefix FROM-RIP export
```

#### 12.6.3 规避方法二：调整 preference

第二个办法是调整路由优先级（preference），让设备优先选择"正确"的路由来源。

```text
[AR2] rip 1
[AR2-rip-1] preference 120
```

OSPF 侧也可以调整外部路由的优先级：

```text
[AR2] ospf 1
[AR2-ospf-1] preference ase 160
```

### 第13章 路由策略与策略路由

> 想象你是一家快递分拣中心的主管。有一天老板给你两项任务：第一，把运单上写错的地址改掉，让包裹按正确的路线发出；第二，不动运单上的地址，但指定某几辆货车必须走高速、另一些走国道。前者是"改地图"，后者是"改车辆的行车路线"。在网络世界里，前者叫路由策略，后者叫策略路由。这两个名字只差两个字，很多新手却因此栽了跟头—明明配了一堆命令，数据包还是不听话。

#### 13.2.1 ACL：最基础的"筛子"

用在路由过滤时，通常只需要基本 ACL，因为我们只想筛出"某个源网段"的路由。注意这里的"源"指的是路由条目里的目的网络地址，而不是数据包里的源地址—这个术语上的别扭，是新手第一个困惑点。ACL 使用通配符掩码（反掩码），0.0.0.255 表示前 24 位必须一致，后 8 位任意。

```text
<Huawei> system-view
[Huawei] sysname R1
[R1] acl number 2000
[R1-acl-basic-2000] rule 5 permit source 192.168.10.0 0.0.0.255
[R1-acl-basic-2000] rule 10 deny source 192.168.20.0 0.0.0.255
[R1-acl-basic-2000] quit
```

**逐行解释**

> system-view 从用户视图进入系统视图；sysname R1 把设备改名为 R1；acl number 2000 创建基本 ACL 并进入其视图；rule 5 permit source 192.168.10.0 0.0.0.255 表示序号 5 的规则放行 192.168.10.0/24 这个网段；rule 10 deny ... 拒绝 192.168.20.0/24；最后的 quit 退回上一级视图。

#### 13.2.2 ip-prefix 前缀列表：专挑网段的"精密筛"

ACL 能筛网段，但有个短板：它很难精确表达"只要 10.0.0.0/8 下面掩码长度在 16 到 24 之间的子网"。 IP 前缀列表（ip-prefix）就是为这件事而生的，它专门匹配路由的目的网络地址和掩码长度。

```text
[R1] ip ip-prefix P-LAN index 10 permit 192.168.10.0 24
[R1] ip ip-prefix P-LAN index 20 permit 10.0.0.0 8 greater-equal 16 less-equal 24
[R1] ip ip-prefix P-LAN index 30 deny 10.0.0.0 8 greater-equal 25 less-equal 32
[R1] display ip ip-prefix P-LAN
```

#### 13.3.1 node 序号与"自上而下、首次命中"

第 2 条是重灾区。看下面这个配置：

```text
[R1] route-policy RP-EXPORT permit node 10
[R1-route-policy] if-match ip-prefix P-LAN
[R1-route-policy] apply cost 100
[R1-route-policy] quit
[R1] route-policy RP-EXPORT permit node 20
[R1-route-policy] apply ip-address next-hop 10.1.1.1
[R1-route-policy] quit
[R1] route-policy RP-EXPORT deny node 30
[R1-route-policy] quit
```

**逐行解释**

> 第一段创建 permit 节点 10，匹配前缀列表 P-LAN 的路由把开销改为 100；第二段创建 permit 节点 20，没有 if-match，意味着匹配所有路由，把下一跳改为 10.1.1.1；第三段创建 deny 节点 30。问题来了—节点 20 已经"兜底"放行了所有路由，节点 30 永远没有执行机会。这就是新手常犯的错误：以为 deny 节点能"拦住"剩下的路由，实际上它成了摆设。正确做法是把"拒绝"放在前面，或者干脆不放兜底 permit 节点，让末尾的隐含 deny 生效。

#### 13.4.1 import 方向：入表之前过滤

filter-policy ... import 作用在"接收路由"的方向。协议从邻居那里收到路由更新后，先经过这道闸门筛选，通过的才允许写入 IP 路由表。

```text
[R1] ospf 1
[R1-ospf-1] filter-policy ip-prefix P-LAN import
[R1-ospf-1] filter-policy route-policy RP-EXPORT export
[R1-ospf-1] quit
<R1> display ip routing-table protocol ospf
```

#### 13.5.2 配置步骤逐行拆解

下面把"财务部（192.168.10.0/24）走电信出口 202.1.1.1"做成 PBR：

```text
[R1] acl number 3001
[R1-acl-adv-3001] rule 5 permit ip source 192.168.10.0 0.0.0.255
[R1-acl-adv-3001] quit
[R1] traffic classifier C-FIN operator or
[R1-classifier-C-FIN] if-match acl 3001
[R1-classifier-C-FIN] quit
[R1] traffic behavior B-TELECOM
[R1-behavior-B-TELECOM] redirect ip-nexthop 202.1.1.1
[R1-behavior-B-TELECOM] quit
[R1] traffic policy P-PBR
[R1-trafficpolicy-P-PBR] classifier C-FIN behavior B-TELECOM
[R1-trafficpolicy-P-PBR] quit
[R1] interface GigabitEthernet0/0/0
[R1-GigabitEthernet0/0/0] traffic-policy P-PBR inbound
[R1-GigabitEthernet0/0/0] quit
```

**逐行解释**

> acl number 3001 创建高级 ACL；rule 5 permit ip source 192.168.10.0 0.0.0.255 匹配来自财务部的 IP 报文；traffic classifier C-FIN operator or 创建名为 C-FIN 的流分类，operator or 表示多个规则取"或"；if-match acl 3001 把 ACL 挂进流分类；traffic behavior B-TELECOM 创建流行为；redirect ip-nexthop 202.1.1.1 把报文下一跳重定向到电信网关；traffic policy P-PBR 创建流策略；classifier C FIN behavior B-TELECOM 完成绑定；traffic-policy P-PBR inbound 把策略应用到接口 GE0/0/0 的入方向 —这点非常关键，PBR 必须在数据包"刚进门"时就拦截，等它到了出接口再改就晚了。

#### 13.5.3 双出口选路实战

实际项目里，双出口通常这样设计：默认路由指向主线路（比如电信），再用 PBR 把特定业务引到备线路（联通）。配置要点：

```text
[R1] ip route-static 0.0.0.0 0.0.0.0 202.1.1.1 preference 60
[R1] ip route-static 0.0.0.0 0.0.0.0 202.2.2.1 preference 100
[R1] acl number 3002
[R1-acl-adv-3002] rule 5 permit ip source 192.168.20.0 0.0.0.255
[R1-acl-adv-3002] quit
[R1] traffic classifier C-RD operator or
[R1-classifier-C-RD] if-match acl 3002
[R1-classifier-C-RD] quit
[R1] traffic behavior B-UNICOM
[R1-behavior-B-UNICOM] redirect ip-nexthop 202.2.2.1
[R1-behavior-B-UNICOM] quit
[R1] traffic policy P-DUAL
[R1-trafficpolicy-P-DUAL] classifier C-RD behavior B-UNICOM
[R1-trafficpolicy-P-DUAL] quit
[R1] interface GigabitEthernet0/0/1
[R1-GigabitEthernet0/0/1] traffic-policy P-DUAL inbound
```

#### 13.6.1 常用 display 命令

```text
<R1> display acl all
<R1> display ip ip-prefix P-LAN
<R1> display route-policy RP-EXPORT
<R1> display traffic policy user-defined P-PBR
<R1> display traffic policy statistics interface GigabitEthernet0/0/0 inbound
<R1> display ip routing-table protocol ospf
```

#### 13.6.3 重分发场景：把策略用在"协议交界处"

路由策略还有一个非常重要的战场—路由重分发。当网络里同时运行 OSPF 和 RIP，或者静态路由要引入动态协议时，两种协议对"开销"的定义都不一样，直接引入会造成次优路径甚至环路。这时就要用route-policy 在交界处"把关" 。

```text
[R1] route-policy RP-TO-OSPF permit node 10
[R1-route-policy] if-match ip-prefix P-LAN
[R1-route-policy] apply cost 50
[R1-route-policy] apply tag 100
[R1-route-policy] quit
[R1] ospf 1
[R1-ospf-1] import-route static route-policy RP-TO-OSPF
[R1-ospf-1] quit
<R1> display ip routing-table 192.168.10.0 verbose
```

**逐行解释**

> route-policy RP-TO-OSPF permit node 10 创建放行节点；if-match ip-prefix P-LAN 只匹配前缀列表里的网段；apply cost 50 把引入 OSPF 后的开销统一设为 50，避免静态路由原本的"距离"概念扰乱 OSPF 的 SPF 计算；apply tag 100 打上标记 100，方便后面用 if-match tag 100 识别这些路由并防止环路；import-route static route-policy RP-TO-OSPF 表示引入静态路由时套用该策略。最后用 display ip routing-table ... verbose 查看路由的详细属性，确认 tag 和 cost 是否符合预期。

## 第4篇 防火墙与网络安全：网络的门卫

### 第14章 防火墙基础：从"门卫"说起

> 清晨的写字楼，保安老李坐在大堂门口。他要做三件事：核对访客身份（访问控制）、把推销员挡在门外（隔离）、在登记本上写下"张三，9:12 来访"（审计）。网络里的防火墙，就是数字世界的老李。路由器只管"把包裹送到"，从不过问"这个包裹该不该送"；防火墙却要问一句："你是谁？从哪来？要到哪去？"本章就从老李的工作讲起，带你看懂防火墙的作用、发展脉络、华为 USG 产品线，以及最核心的"状态检测"原理。

#### 14.6.2 一条策略长什么样

下面是一条典型的"允许内网访问外网 HTTP/HTTPS"策略：

```text
<Huawei> system-view
[FW] sysname FW1
[FW1] security-policy
[FW1-policy-security] rule name PERMIT_LAN_INTERNET
[FW1-policy-security-rule-PERMIT_LAN_INTERNET] source-zone trust
[FW1-policy-security-rule-PERMIT_LAN_INTERNET] destination-zone untrust
[FW1-policy-security-rule-PERMIT_LAN_INTERNET] source-address 192.168.1.0 24
[FW1-policy-security-rule-PERMIT_LAN_INTERNET] service http
[FW1-policy-security-rule-PERMIT_LAN_INTERNET] service https
[FW1-policy-security-rule-PERMIT_LAN_INTERNET] action permit
[FW1-policy-security-rule-PERMIT_LAN_INTERNET] quit
[FW1-policy-security] quit
```

**逐行解释**

> sysname FW1 改设备名；security-policy 进入安全策略视图（华为 USG 使用 security policy，而不是早期版本的 policy interzone）；rule name PERMIT_LAN_INTERNET 创建一条名为 PERMIT_LAN_INTERNET 的规则；source-zone trust 指定源安全区域为 Trust；destination-zone untrust 指定目的区域为 Untrust；source-address 192.168.1.0 24 指定源网段，掩码可用长度"24"表示； service http 和 service https 指定允许的服务；action permit 设置动作为允许；两个 quit 逐层退出视图。提醒：如果某字段不配置，通常表示"任意"（any）。比如不写 destination-address，就代表允许访问任何目的地址。生产环境中建议把地址和服务写得尽量精确，遵循最小权限原则—只给业务必需的最小访问权限。

#### 14.7.2 基本配置逐行拆解

下面完成"改主机名 + 配管理口 IP + 放行管理服务 + 加入安全区域"这一套开局动作：

```text
<Huawei> system-view
[USG6000] sysname FW1
[FW1] interface GigabitEthernet0/0/0
[FW1-GigabitEthernet0/0/0] ip address 192.168.0.1 255.255.255.0
[FW1-GigabitEthernet0/0/0] service-manage http permit
[FW1-GigabitEthernet0/0/0] service-manage https permit
[FW1-GigabitEthernet0/0/0] service-manage ping permit
[FW1-GigabitEthernet0/0/0] quit
[FW1] firewall zone trust
[FW1-zone-trust] add interface GigabitEthernet0/0/0
[FW1-zone-trust] quit
[FW1] aaa
[FW1-aaa] manager-user admin
[FW1-aaa-manager-user-admin] password cipher Huawei@123456
[FW1-aaa-manager-user-admin] service-type ssh telnet web
[FW1-aaa-manager-user-admin] level 15
[FW1-aaa-manager-user-admin] quit
[FW1-aaa] quit
[FW1] stelnet server enable
```

**逐行解释**

> interface GigabitEthernet0/0/0 进入管理口；ip address 192.168.0.1 255.255.255.0 设置管理 IP；service-manage http permit / https permit 允许通过该接口访问设备的 Web 网管—这是 USG 防火墙特有的命令，别忘了配，否则即使 IP 通了也打不开管理页面；service-manage ping permit 允许 ping 通管理口，方便测试；firewall zone trust 进入 Trust 区域视图，add interface GigabitEthernet0/0/0 把 Huawei@123456 设置加密密码，service-type ssh telnet web 指定可用的服务类型，level 15 设为最高权限级别；最后 stelnet server enable 开启 STelnet 服务。配置完成后，把电脑 IP 设为 192.168.0.x 网段，浏览器访问 https://192.168.0.1 就能进入 Web 网管界面，用图形化方式完成后续配置。

#### 14.8 验证命令与常见翻车现场

```text
<FW1> display version
<FW1> display interface brief
<FW1> display zone
<FW1> display security-policy rule all
<FW1> display firewall session table
<FW1> display firewall session table verbose
```

**逐行解释**

> display version 查看系统版本和授权信息；display interface brief 查看接口状态；display zone 查看安全区域及加入的接口；display security-policy rule all 查看所有安全策略；display firewall session table 查看当前会话表；display firewall session table verbose 查看会话的详细信息（含五元组、状态、超时时间）。现象可能原因排查命令打不开 Web 网管未配置 service-manage，或接口未加入区域 display interface brief / display zone 内网 ping 不通外网安全策略未放行，或区域划分错误 display security-policy rule all 会话表看不到条目首包被策略拒绝，或路由不可达 display firewall session table 策略配了却不生效规则顺序问题，被前面的 deny 命中 display security-policy rule all…

### 第15章 安全区域与状态检测

> 搬进新小区时你会发现，小区被分成住宅区、商业区、访客接待区，每个区域的门禁权限都不一样：住户能进住宅区，外卖员只能到访客区，快递柜放在商业区边缘。华为防火墙也用同样的思路管理网络—把接口划进不同的"安全区域"，再用"安全策略"规定谁能去哪。上一章我们认识了门卫（防火墙）和它的登记本（会话表），这一章就带你走进门卫的办公室：看清区域怎么划、策略怎么写、会话表怎么读，以及 FTP 这种"暗号协议"为什么需要 ASPF 特殊照顾。

#### 15.1.3 自定义区域与接口加入

如果四个默认区域不够用（比如要单独隔离访客网络），可以创建自定义区域：

```text
<Huawei> system-view
[FW] firewall zone name Guest
[FW-zone-Guest] set security-level 20
[FW-zone-Guest] add interface GigabitEthernet0/0/2
[FW-zone-Guest] quit
<FW> display zone
```

**逐行解释**

> firewall zone name Guest 创建名为 Guest 的自定义安全区域并进入视图；set security-level 20 设置其安全级别为 20（介于 Untrust 的 5 和 DMZ 的 50 之间），不同版本语法可能略有差异，请以所用版本为准；add interface GigabitEthernet0/0/2 把接口 GE0/0/2 加入该区域；display zone 查看区域配置结果。一个接口同一时间只能属于一个安全区域。如果把接口从 A 区域移到 B 区域，需要先在 A 区域视图下执行 undo add interface，再到 B 区域视图下添加。忘记这一步是新手常见错误—你会发现接口"同时在两个区域里"，其实设备根本不允许。

#### 15.2.2 域内流量的处理

判断技巧：如果两台 PC 接在同一台防火墙的同区域接口上，互相 ping 不通，先别怀疑安全策略—更可能是 IP 地址、掩码、网关配置问题，或者接口没有加入同一区域。

```text
[FW] firewall zone trust
[FW-zone-trust] add interface GigabitEthernet0/0/1
[FW-zone-trust] add interface GigabitEthernet0/0/3
[FW-zone-trust] quit
[FW] firewall zone untrust
[FW-zone-untrust] add interface GigabitEthernet0/0/2
[FW-zone-untrust] quit
```

```text
<FW> display zone
```

#### 15.3.2 完整配置逐行拆解

```text
<Huawei> system-view
[FW] security-policy
[FW-policy-security] rule name TRUST_TO_UNTRUST
[FW-policy-security-rule-TRUST_TO_UNTRUST] source-zone trust
[FW-policy-security-rule-TRUST_TO_UNTRUST] destination-zone untrust
[FW-policy-security-rule-TRUST_TO_UNTRUST] source-address 192.168.1.0 24
[FW-policy-security-rule-TRUST_TO_UNTRUST] service http
[FW-policy-security-rule-TRUST_TO_UNTRUST] service https
[FW-policy-security-rule-TRUST_TO_UNTRUST] action permit
[FW-policy-security-rule-TRUST_TO_UNTRUST] quit
[FW-policy-security] quit
```

```text
<FW> display security-policy rule all
```

```text
[FW-policy-security] rule name DENY_TO_BAD
[FW-policy-security-rule-DENY_TO_BAD] source-zone trust
[FW-policy-security-rule-DENY_TO_BAD] destination-zone untrust
[FW-policy-security-rule-DENY_TO_BAD] destination-address 1.2.3.0 24
[FW-policy-security-rule-DENY_TO_BAD] action deny
[FW-policy-security-rule-DENY_TO_BAD] quit
```

**逐行解释**

> security-policy 进入安全策略视图；rule name TRUST_TO_UNTRUST 创建规则并命名，规则名最好体现"从哪到哪、干什么"，便于日后维护；source-zone trust 和 destination-zone untrust 定义区域方向；source-address 192.168.1.0 24 限定源网段，掩码长度为 24 位；两条 service 定义允许的协议； action permit 设置允许动作；display security-policy rule all 查看策略列表，确认配置顺序和内容。如果要拒绝某类流量，把动作改为 action deny 即可。例如拒绝内网访问某外网网段：

#### 15.4.1 display firewall session table 解读

配置好策略后，怎么知道流量有没有真的通过？答案就是查看会话表：

```text
<FW> display firewall session table
<FW> display firewall session table verbose
<FW> reset firewall session table 收到数据包 判断源/目的区域 匹配安全策略 自上而下逐条匹配 命中permit 允许并建立会话 命中deny 丢弃并记录日志
```

#### 15.5.2 ASPF 如何工作

在华为防火墙上，ASPF 通常在域间视图下启用：

```text
[FW] firewall interzone trust untrust
[FW-interzone-trust-untrust] detect ftp
[FW-interzone-trust-untrust] quit
<FW> display firewall interzone trust untrust
```

**逐行解释**

> firewall interzone trust untrust 进入 Trust 与 Untrust 之间的域间视图；detect ftp 开启对 FTP 协议的 ASPF 检测；display firewall interzone trust untrust 查看域间配置。除了 FTP，常见的可检测协议还包括 SIP、H.323、QQ、MSN 等，具体支持列表以设备版本为准。关联的 ALG（Application Layer Gateway，应用层网关） 概念：ALG 是执行协议解析和地址/端口转换的功能模块，ASPF 是它在防火墙安全检测侧的实现。两者目标一致—让"端口会动态变化"的应用能穿过防火墙和 NAT。在华为文档中，这两个术语经常一起出现。

#### 15.6.3 三种典型场景的地址写法

下面的配置演示场景二：

```text
[FW] nat server protocol tcp global 202.1.1.10 80 inside 10.0.0.10 80
[FW] security-policy
[FW-policy-security] rule name UNTRUST_TO_DMZ
[FW-policy-security-rule-UNTRUST_TO_DMZ] source-zone untrust
[FW-policy-security-rule-UNTRUST_TO_DMZ] destination-zone dmz
[FW-policy-security-rule-UNTRUST_TO_DMZ] destination-address 10.0.0.10 32
[FW-policy-security-rule-UNTRUST_TO_DMZ] service http
[FW-policy-security-rule-UNTRUST_TO_DMZ] action permit
[FW-policy-security-rule-UNTRUST_TO_DMZ] quit
[FW-policy-security] quit
<FW> display firewall session table verbose
```

**逐行解释**

> nat server protocol tcp global 202.1.1.10 80 inside 10.0.0.10 80 配置静态目的 NAT（NAT Server），把公网地址的 80 端口映射到内网服务器；source-zone untrust 和 destination-zone dmz 定义从外网到 DMZ 的方向；destination-address 10.0.0.10 32 写的是转换后的私网地址，主机地址用 32 位掩码；service http 限定只放行网页服务；action permit 允许访问。最后用 display firewall session table verbose 验证会话是否建立，并查看 NAT 映射是否正确。

#### 15.7.1 完整配置清单

现在把接口、区域、安全策略、NAT、路由串起来，完成"内网 192.168.1.0/24 访问互联网"的完整配置：

```text
<Huawei> system-view
[FW] sysname FW1
[FW1] interface GigabitEthernet0/0/1
[FW1-GigabitEthernet0/0/1] ip address 192.168.1.254 255.255.255.0
[FW1-GigabitEthernet0/0/1] quit
[FW1] interface GigabitEthernet0/0/2
[FW1-GigabitEthernet0/0/2] ip address 202.1.1.2 255.255.255.0
[FW1-GigabitEthernet0/0/2] quit
[FW1] firewall zone trust
[FW1-zone-trust] add interface GigabitEthernet0/0/1
[FW1-zone-trust] quit
[FW1] firewall zone untrust
[FW1-zone-untrust] add interface GigabitEthernet0/0/2
[FW1-zone-untrust] quit
[FW1] security-policy
[FW1-policy-security] rule name LAN_TO_INTERNET
[FW1-policy-security-rule-LAN_TO_INTERNET] source-zone trust
[FW1-policy-security-rule-LAN_TO_INTERNET] destination-zone untrust
[FW1-policy-security-rule-LAN_TO_INTERNET] source-address 192.168.1.0 24
[FW1-policy-security-rule-LAN_TO_INTERNET] action permit
[FW1-policy-security-rule-LAN_TO_INTERNET] quit
[FW1-policy-security] quit
[FW1] nat-policy
[FW1-policy-nat] rule name NAT_LAN
[FW1-policy-nat-rule-NAT_LAN] source-zone trust
[FW1-policy-nat-rule-NAT_LAN] destination-zone untrust
[FW1-policy-nat-rule-NAT_LAN] source-address 192.168.1.0 24
[FW1-policy-nat-rule-NAT_LAN] action source-nat easy-ip
[FW1-policy-nat-rule-NAT_LAN] quit
[FW1-policy-nat] quit
[FW1] ip route-static 0.0.0.0 0.0.0.0 202.1.1.1
```

**逐行解释**

> 前两段给 GE0/0/1（内网口）和 GE0/0/2（外网口）配置 IP 地址；接着把两个接口分别加入 Trust 和 Untrust 区域；security-policy 下的 rule name LAN_TO_INTERNET 允许内网网段访问外网（这里没写 service，表示允许所有服务）；

### 第16章 NAT网络地址转换

> 想象你住在一个大型园区里，园区只有 10 个对外信箱，但住着上千户人家。每家每户的信件要寄到外地，都得先塞进这 10 个公共信箱中的一个，并在信封角落写上"3 号楼 502 转"。外地的回信寄到公共信箱，管理员再根据那行小字把信送到真正的住户手里。这个"公共信箱 + 小字备注"的机制，就是网络世界里的 NAT（网络地址转换）。

#### 16.3.1 nat-policy：源NAT的"总开关"

在华为 USG 防火墙上，NAT 是通过 nat-policy（NAT 策略） 来定义的，它和安全策略是两套独立但结构相似的策略。一条 NAT 策略（rule name）同样由"条件 + 动作"两部分组成：条件描述"什么样的流量"，动作描述"怎么转换"。这种"条件 + 动作"的写法是华为防火墙各类策略的统一套路，学会一种，其他的就触类旁通了。

```text
<Huawei> system-view
[FW] nat-policy
[FW-policy-nat] rule name SNAT_LAN
[FW-policy-nat-rule-SNAT_LAN] source-zone trust
[FW-policy-nat-rule-SNAT_LAN] destination-zone untrust
[FW-policy-nat-rule-SNAT_LAN] source-address 192.168.1.0 24
[FW-policy-nat-rule-SNAT_LAN] action source-nat easy-ip
[FW-policy-nat-rule-SNAT_LAN] quit
[FW-policy-nat] quit
<FW> display nat-policy rule all
```

**逐行解释**

> nat-policy 进入 NAT 策略视图；rule name SNAT_LAN 创建一条名为 SNAT_LAN 的规则（名字建议体现用途）；source-zone trust 和 destination-zone untrust 限定这条规则作用于"从 Trust 到 Untrust"的流量；source-address 192.168.1.0 24 限定源网段；action source-nat easy-ip 是核心动作— 用出接口的公网地址做源 NAT（Easy-IP 后面详述）；最后 display nat-policy rule all 查看配置结果。关键：NAT 策略只决定"要不要转换、怎么转换"，不决定"让不让过"。放行与否由安全策略（security policy）决定。两条策略必须同时命中，业务才通。这是防火墙配置与路由器配置最大的区别之一。

#### 16.3.2 地址池 + no-PAT：一对一的"换证"

如果手上有一小段公网地址，想做一对一的动态映射，需要先建地址池（address-group）。

```text
<Huawei> system-view
[FW] nat address-group NAT_POOL
[FW-address-group-NAT_POOL] section 0 202.1.1.10 202.1.1.20
[FW-address-group-NAT_POOL] quit
[FW] nat-policy
[FW-policy-nat] rule name SNAT_NO_PAT
[FW-policy-nat-rule-SNAT_NO_PAT] source-zone trust
[FW-policy-nat-rule-SNAT_NO_PAT] destination-zone untrust
[FW-policy-nat-rule-SNAT_NO_PAT] source-address 192.168.1.0 24
[FW-policy-nat-rule-SNAT_NO_PAT] action source-nat address-group NAT_POOL no-pat
[FW-policy-nat-rule-SNAT_NO_PAT] quit
```

**逐行解释**

> nat address-group NAT_POOL 创建名为 NAT_POOL 的地址池并进入视图；section 0 202.1.1.10 202.1.1.20 定义地址池中的一段连续地址，从 202.1.1.10 到 202.1.1.20（共 11 个），编号 0 是这段的序号；action source-nat address-group NAT_POOL no-pat 中的 no-pat 表示只换地址、不换端口—一台内网设备独占一个公网地址，地址池用完就无法新建连接。

#### 16.3.3 NAPT端口复用：一个IP带全网

去掉 no-pat 关键字，就是带端口复用的 NAPT：

```text
[FW-policy-nat] rule name SNAT_NAPT
[FW-policy-nat-rule-SNAT_NAPT] source-zone trust
[FW-policy-nat-rule-SNAT_NAPT] destination-zone untrust
[FW-policy-nat-rule-SNAT_NAPT] source-address 192.168.1.0 24
[FW-policy-nat-rule-SNAT_NAPT] action source-nat address-group NAT_POOL
[FW-policy-nat-rule-SNAT_NAPT] quit
```

```text
<FW> display firewall session table verbose
```

#### 16.3.4 Easy-IP：直接用出接口地址

很多小企业、分支网点只有一个公网 IP，而且这个 IP 是运营商动态分配的（每次拨号可能变）。这种情况下，维护地址池毫无意义—直接告诉防火墙"用出接口当前的地址做转换"就行了，这就是 Easy IP：

```text
[FW-policy-nat] rule name SNAT_EASY_IP
[FW-policy-nat-rule-SNAT_EASY_IP] source-zone trust
[FW-policy-nat-rule-SNAT_EASY_IP] destination-zone untrust
[FW-policy-nat-rule-SNAT_EASY_IP] source-address 192.168.1.0 24
[FW-policy-nat-rule-SNAT_EASY_IP] action source-nat easy-ip
```

**逐行解释**

> action source-nat easy-ip 表示源地址转换成报文出接口（这里是连接外网的 GE0/0/2）当前的 IP 地址，端口复用自动进行。它的最大好处是"零维护"：运营商换了 IP，你什么都不用改，防火墙自动用新地址转换。缺点是所有内网用户都共享出接口那一个地址，无法做精细的地址规划。源NAT方式关键字地址关系端口复用典型场景静态一对一静态映射（nat server 等） 固定一对一否对外发布服务器动态 no-PAT address-group + no-pat 动态一对一否需要固定公网地址的少量用户 NAPT address-group 多对一/多对少是企业出口、地址池场景…

#### 16.4.2 NAT Server：对外发布服务的标准做法

华为 USG 上配置"公网地址 → 内网服务器"的映射，最常用的是 nat server 命令。它本质上是一条静态的目的 NAT，映射关系固定不变：

```text
<Huawei> system-view
[FW] nat server protocol tcp global 202.1.1.100 80 inside 10.0.0.10 80
[FW] nat server protocol tcp global 202.1.1.100 443 inside 10.0.0.10 443
<FW> display nat server
```

关键点：nat server 只解决了"地址转换"，还必须配置安全策略放行外网到 DMZ 的访问，否则报文在策略检查阶段就被丢弃。而且策略里的目的地址要写转换后的私网地址（10.0.0.10），原因见 16.5 节。

```text
[FW] security-policy
[FW-policy-security] rule name UNTRUST_TO_DMZ_WEB
[FW-policy-security-rule-UNTRUST_TO_DMZ_WEB] source-zone untrust
[FW-policy-security-rule-UNTRUST_TO_DMZ_WEB] destination-zone dmz
[FW-policy-security-rule-UNTRUST_TO_DMZ_WEB] destination-address 10.0.0.10 32
[FW-policy-security-rule-UNTRUST_TO_DMZ_WEB] service http
[FW-policy-security-rule-UNTRUST_TO_DMZ_WEB] service https
[FW-policy-security-rule-UNTRUST_TO_DMZ_WEB] action permit
[FW-policy-security-rule-UNTRUST_TO_DMZ_WEB] quit
```

**逐行解释**

> 第一条命令把公网地址 202.1.1.100 的 TCP 80 端口（HTTP）映射到内网服务器 10.0.0.10 的 80 端口；第二条同理映射 443 端口（HTTPS）；protocol tcp 指定协议类型；global 后面跟公网地址和端口，inside 后面跟内网地址和端口；display nat server 查看映射表。逐行解读：定义从 Untrust 到 DMZ 的安全策略；destination-address 10.0.0.10 32 是转换后的私网地址，32 位掩码表示一台主机；两条 service 只放行 HTTP 和 HTTPS，体现"最小权限"原则；action permit 允许访问。

#### 16.6.1 验证命令族

```text
<FW> display nat-policy rule all
<FW> display nat address-group
<FW> display nat server
<FW> display firewall session table verbose
<FW> display current-configuration | include nat
```

**逐行解释**

> display nat-policy rule all 显示所有 NAT 策略规则，核对源区域、目的区域、源地址和动作是否正确；display nat address-group 显示地址池配置，确认地址范围和编号；display nat server 显示静态映射表，确认公网地址/端口与内网服务器的对应关系；display firewall session table verbose 是最有信息量的命令，它显示会话中的 NAT 转换详情（转换前后的地址与端口）；display current configuration | include nat 通过管道符过滤出所有含 nat 的配置行，适合快速总览。一条带 NAT 信息的会话表项大致长这样（示意）： TCP 192.168.1.10:52341 -&gt; 202.1.1.10:2048 -&gt; 8.8.8.8:80 trust -&gt; untrust policy: SNAT_LAN 解读：内网 192.168.1.10 用源端口 52341 访问 8.8.8.8 的 80 端口；防火墙把它转换成 202.1.1.10:2048；区域方向是 trust → untrust；命中的 NAT 策略是 SNAT_LAN。看到这样的输出，就说明 NAT 正在正常工作。

### 第17章 ACL访问控制列表

> 小区门口的保安手里有一本册子，上面写着："允许 3 号楼住户进入；禁止 5 号楼 502 在晚上 10 点后进入；其他人一律登记。"这本册子就是 ACL（访问控制列表）的现实原型。上一章我们配 NAT 和安全策略时，反复用到"源地址""目的地址""服务"这些匹配条件，它们背后真正干活的，正是 ACL 这套匹配机制。可以说，不懂 ACL，你就只能照抄配置；懂了 ACL，你才能预判一条策略会命中哪些流量、漏掉哪些流量。

#### 17.2.1 三条铁律

举个例子。你想"允许 192.168.1.0/24 网段访问服务器，但禁止其中的 192.168.1.100"。如果这样写：

```text
[FW] acl number 3000
[FW-acl-adv-3000] rule 10 permit ip source 192.168.1.0 0.0.0.255
[FW-acl-adv-3000] rule 20 deny ip source 192.168.1.100 0
```

会发生什么？192.168.1.100 的报文在检查 rule 10 时就匹配了"允许整个网段"，立即放行，根本走不到rule 20。那条禁止规则成了永远不生效的"摆设"。正确做法是把特殊的拒绝规则放在前面：

```text
[FW] acl number 3000
[FW-acl-adv-3000] rule 5 deny ip source 192.168.1.100 0
[FW-acl-adv-3000] rule 10 permit ip source 192.168.1.0 0.0.0.255
```

#### 17.2.2 隐含拒绝：最容易踩的坑

这意味着：如果你只想拒绝少数几个 IP，不能只写 deny 规则，必须在最后补一条 rule permit ip 放行其余流量，否则全网瘫痪。

```text
[FW] acl number 2000
[FW-acl-basic-2000] rule 5 deny source 192.168.1.100 0
[FW-acl-basic-2000] rule 10 deny source 192.168.1.101 0
[FW-acl-basic-2000] rule 100 permit source any
```

**逐行解释**

> rule 5 deny source 192.168.1.100 0 拒绝主机 192.168.1.100（通配符 0 表示精确匹配这台主机）；第二条拒绝 192.168.1.101；rule 100 permit source any 放行其他所有地址—这条绝不能漏，编号 100 留足了以后插入新规则的余地。

#### 17.2.3 rule编号与插入规则

```text
[FW] acl number 2000
[FW-acl-basic-2000] rule 7 permit source 192.168.1.50 0
[FW-acl-basic-2000] undo rule 10
[FW-acl-basic-2000] display this
<FW> display acl 2000
```

#### 17.3.3 计算实例：一个"别扭"的网段

/28 的子网掩码是 255.255.255.240，换算成通配符掩码：255-240 = 15，所以是 0.0.0.15。规则写成：

```text
[FW-acl-basic-2000] rule 20 permit source 192.168.1.0 0.0.0.15
```

再看一个跨网段的例子：如果想同时匹配 192.168.1.0/24 和 192.168.3.0/24 两个网段，怎么写？这两个网段的二进制第三字节分别是 00000001 和 00000011，只有最低位不同，其余 7 位相同（都是0000001）。

```text
[FW-acl-basic-2000] rule 25 permit source 192.168.1.0 0.0.2.255
```

#### 17.4.2 基本ACL：只看来源的"简版名单"

基本 ACL 的语法非常简洁，只匹配源地址：

```text
<Huawei> system-view
[FW] acl number 2000
[FW-acl-basic-2000] rule 5 deny source 192.168.1.100 0
[FW-acl-basic-2000] rule 10 permit source 192.168.1.0 0.0.0.255
[FW-acl-basic-2000] rule 15 permit source any
[FW-acl-basic-2000] quit
<FW> display acl 2000
```

**逐行解释**

> acl number 2000 创建并进入基本 ACL 视图（2000 落在基本 ACL 范围内）；rule 5 deny source 192.168.1.100 0 精确拒绝一台主机；rule 10 permit source 192.168.1.0 0.0.0.255 允许整个网段； rule 15 permit source any 兜底放行其他所有地址（避免隐含拒绝误伤）；display acl 2000 查看规则及每条规则的匹配次数。基本 ACL 的优点是简单、匹配快，缺点是"眼神不好"—它只看源地址，无法区分访问的是哪台服务器、用什么协议。所以用它做过滤时，一旦挂错位置就容易"误伤无辜"（见 17.5.2 节）。

#### 17.4.3 高级ACL：眼观六路的"精细名单"

高级 ACL 可以匹配五元组及更多条件，语法也更丰富：

```text
<Huawei> system-view
[FW] acl number 3000
[FW-acl-adv-3000] rule 5 permit ip source 192.168.1.0 0.0.0.255 destination 10.0.0.10 0
[FW-acl-adv-3000] rule 10 deny tcp source 192.168.1.100 0 destination 10.0.0.10 0 destination port eq 80
[FW-acl-adv-3000] rule 15 permit ip source any destination any
[FW-acl-adv-3000] quit
<FW> display acl 3000
```

高级 ACL 还能匹配更多条件，下面这条规则演示了几个常用参数：

```text
[FW-acl-adv-3000] rule 20 deny udp source 192.168.1.0 0.0.0.255 source-port eq 137 destination any
[FW-acl-adv-3000] rule 25 deny icmp source any destination 10.0.0.10 0
[FW-acl-adv-3000] rule 30 permit tcp source 192.168.1.0 0.0.0.255 destination any destination port range 1024 65535
```

**逐行解释**

> acl number 3000 创建高级 ACL；rule 5 permit ip source ... destination ... 允许内网网段访问服务器 10.0.0.10，ip 表示匹配所有 IP 协议；rule 10 deny tcp ... destination-port eq 80 拒绝特定主机访问该服务器的 HTTP 服务（eq 80 表示目的端口等于 80）；rule 15 permit ip source any destination any 兜底放行；display acl 3000 查看结果。

#### 17.5.1 time-range：让 ACL"按时上班"

有时我们需要"只在特定时间生效"的规则，比如"禁止员工工作时间访问娱乐网站"。华为 VRP 用 time range（时间段） 实现：

```text
<Huawei> system-view
[FW] time-range WORKTIME 08:00 to 18:00 working-day
[FW] time-range WEEKEND 00:00 to 24:00 off-day
[FW] acl number 3000
[FW-acl-adv-3000] rule 10 deny ip source 192.168.1.0 0.0.0.255 destination 10.0.0.10 0 time-range WORKTIME
[FW-acl-adv-3000] rule 15 permit ip source any destination any
[FW-acl-adv-3000] quit
<FW> display time-range all
```

```text
[FW] time-range PROJECT 08:00 01/01/2026 to 18:00 12/31/2026
[FW] time-range DINNER 12:00 to 14:00 daily
<FW> display time-range PROJECT
```

**逐行解释**

> time-range WORKTIME 08:00 to 18:00 working-day 定义名为 WORKTIME 的时间段，工作日 8 点到 18 点生效；working-day 指周一至周五，off-day 指周六周日；time-range WORKTIME 参数把时间段绑定到ACL规则上，只有在该时间段内这条规则才参与匹配；display time-range all 查看所有时间段及其当前状态（Active 或 Inactive）。华为 VRP 的时间段还支持"绝对时间段"和"周期时间段"两种写法，上面例子里的 working-day 属于周期时间段。绝对时间段写法如下：

#### 17.5.2 ACL应用位置原则

把 ACL 挂到接口上，用 traffic-filter 命令：

```text
<Huawei> system-view
[Router] interface GigabitEthernet0/0/1
[Router-GigabitEthernet0/0/1] traffic-filter inbound acl 3000
[Router-GigabitEthernet0/0/1] quit
<Router> display traffic-filter statistics interface GigabitEthernet0/0/1 inbound
```

```text
[FW] firewall interzone trust untrust
[FW-interzone-trust-untrust] packet-filter 3000 inbound
[FW-interzone-trust-untrust] quit
```

**逐行解释**

> 进入接口 GE0/0/1；traffic-filter inbound acl 3000 在该接口的入方向应用高级 ACL 3000 —入方向指报文进入设备的方向；display traffic-filter statistics interface ... inbound 查看过滤统计，能看到匹配和丢弃的报文数量，是验证 ACL 是否生效的直接证据。方向选择：inbound 是报文进入接口（即将被设备处理），outbound 是报文离开接口。过滤规则要挂在正确的方向上—想限制"外网访问内网"，就在外网接口的 inbound 方向；想限制"内网访问外网"，就在内网接口的 inbound 方向或外网接口的 outbound 方向。基本 ACL（2000-2999） 高级 ACL（3000-3999） - 只看源IP地址 - 配置简单 - 通常靠近目的端 - 控制粗粒度访问 - 看源/目的IP、端口、协议 - 控制精细 - 通常靠近源端 - 减少无效流量那么，在华为 USG 防火墙上 ACL 又该怎么用？需要澄清一个常见困惑：USG 防火墙的主力过滤手段是"安全策略"（security-policy），它用 source-zone、destination-zone、source-address 等字段直接描述规则，不需要先写 ACL 再调用。但这不代表 ACL 在防火墙上没用—ACL 依然被 NAT、路由策略、策略路由、Telnet 登录限制等功能广泛调用。部分老版本 USG 还支持在域间视图下用 packet-filter 调用 ACL：

#### 17.6.1 验证命令族

```text
<FW> display acl all
<FW> display acl 2000
<FW> display acl 3000
<FW> display time-range all
<FW> display traffic-filter statistics interface GigabitEthernet0/0/1 inbound
```

**逐行解释**

> display acl all 显示所有 ACL 的概要；display acl 2000 和 display acl 3000 显示指定 ACL 的详细规则，包括每条规则的编号、动作、匹配条件和匹配次数（testing/hits）；display time-range all 查看时间段状态；display traffic-filter statistics ... 查看接口上流量过滤的统计信息。一条典型的 ACL 输出（示意）：解读：这张 ACL 有 3 条规则。括号里的数字是匹配次数，非常有用—如果某条 deny 规则的匹配次数始终为 0，说明它可能被前面的规则"抢先匹配"了，或者根本没有被流量命中。匹配次数是判断规则顺序是否合理的直接证据。

### 第18章 VPN：加密的"私密隧道"

> 出差在外，你需要访问公司内网的财务系统。互联网是一条四通八达但"人来人往"的大马路，你的账号密码、合同数据直接在这条马路上跑，就像把裸奔的信件贴着公告栏寄出去—谁都能看

#### 18.3.3 感兴趣流：哪些报文钻隧道

比如总部内网 192.168.1.0/24 访问分部内网 192.168.2.0/24 的流量，应该走隧道；而总部访问互联网网页的流量，直接走公网出口即可。用一条 ACL 精确区分这两类流量：

```text
[FW] acl number 3000
[FW-acl-adv-3000] rule 5 permit ip source 192.168.1.0 0.0.0.255 destination 192.168.2.0 0.0.0.255
[FW-acl-adv-3000] quit
```

**逐行解释**

> acl number 3000 创建高级 ACL；rule 5 permit ip source 192.168.1.0 0.0.0.255 destination 192.168.2.0 0.0.0.255 定义"总部内网到分部内网"的流量为感兴趣流。注意两端 ACL 必须互为镜像— 总部侧是 192.168.1.0 → 192.168.2.0，分部侧就要写 192.168.2.0 → 192.168.1.0。写反了隧道建立了也通不了，这是最常见的 IPSec 配置错误之一。

#### 18.4.3 第二步：配置IKE安全提议

IKE 提议定义第一阶段协商使用的算法：

```text
[FW-A] ike proposal 1
[FW-A-ike-proposal-1] encryption-algorithm aes-cbc-256
[FW-A-ike-proposal-1] authentication-algorithm sha2-256
[FW-A-ike-proposal-1] authentication-method pre-share
[FW-A-ike-proposal-1] dh group14
[FW-A-ike-proposal-1] quit
<FW-A> display ike proposal
```

**逐行解释**

> ike proposal 1 创建编号为 1 的 IKE 安全提议；encryption-algorithm aes-cbc-256 指定第一阶段用 AES-256-CBC 加密算法；authentication-algorithm sha2-256 指定完整性校验算法为 SHA2-256； authentication-method pre-share 指定用预共享密钥认证（两端配置相同的密钥）；dh group14 指定 Diffie-Hellman 密钥交换组为 group14（2048 位，安全性较高）；display ike proposal 查看配置。一致性要求：两端的 IKE 提议必须完全一致（算法、认证方法、DH 组），否则第一阶段协商失败。这是排障时第一个要核对的地方。

#### 18.4.4 第三步：配置IKE对等体

IKE 对等体（peer）描述"跟谁协商"：

```text
[FW-A] ike peer PEER_B
[FW-A-ike-peer-PEER_B] ike-proposal 1
[FW-A-ike-peer-PEER_B] remote-address 202.1.2.1
[FW-A-ike-peer-PEER_B] pre-shared-key cipher Huawei@123
[FW-A-ike-peer-PEER_B] quit
```

**逐行解释**

> ike peer PEER_B 创建名为 PEER_B 的 IKE 对等体；ike-proposal 1 引用刚才创建的 IKE 提议；remote-address 202.1.2.1 指定对端（分部防火墙）的公网地址；pre-shared-key cipher Huawei@123 设置预共享密钥，cipher 关键字表示密钥在配置文件中以密文形式保存。FW-B 侧要对称配置，指向 FW A 的地址 202.1.1.1 。

#### 18.4.5 第四步：配置IPSec安全提议

```text
[FW-A] ipsec proposal PROP_A
[FW-A-ipsec-proposal-PROP_A] encapsulation-mode tunnel
[FW-A-ipsec-proposal-PROP_A] transform esp
[FW-A-ipsec-proposal-PROP_A] esp encryption-algorithm aes-256
[FW-A-ipsec-proposal-PROP_A] esp authentication-algorithm sha2-256
[FW-A-ipsec-proposal-PROP_A] quit
```

**逐行解释**

> ipsec proposal PROP_A 创建名为 PROP_A 的 IPSec 安全提议；encapsulation-mode tunnel 指定隧道模式（站点到站点必选）；transform esp 指定使用 ESP 协议；esp encryption-algorithm aes-256 指定 ESP 的加密算法为 AES-256；esp authentication-algorithm sha2-256 指定 ESP 的认证算法为 SHA2-256 。

#### 18.4.6 第五步：配置IPSec策略并应用

IPSec 策略把前面所有组件串起来：

```text
[FW-A] ipsec policy POLICY_A 1 isakmp
[FW-A-ipsec-policy-isakmp-POLICY_A-1] security acl 3000
[FW-A-ipsec-policy-isakmp-POLICY_A-1] ike-peer PEER_B
[FW-A-ipsec-policy-isakmp-POLICY_A-1] proposal PROP_A
[FW-A-ipsec-policy-isakmp-POLICY_A-1] quit
[FW-A] interface GigabitEthernet0/0/2
[FW-A-GigabitEthernet0/0/2] ipsec policy POLICY_A
[FW-A-GigabitEthernet0/0/2] quit
```

**逐行解释**

> ipsec policy POLICY_A 1 isakmp 创建名为 POLICY_A、序号为 1 的 IPSec 策略，isakmp 表示使用 IKE 自动协商（区别于手工方式 manual）；security acl 3000 引用感兴趣流 ACL；ike-peer PEER_B 引用 IKE 对等体；proposal PROP_A 引用 IPSec 安全提议；最后进入连接公网的接口 GE0/0/2，执行 ipsec policy POLICY_A 把策略应用到接口上—不应用的话前面全白配。

#### 18.5.1 验证命令族

```text
<FW-A> display ike proposal
<FW-A> display ike peer
<FW-A> display ike sa
<FW-A> display ipsec proposal
<FW-A> display ipsec policy
<FW-A> display ipsec sa
<FW-A> display firewall session table
```

**逐行解释**

> display ike proposal 和 display ike peer 查看第一阶段配置；display ike sa 查看 IKE SA 状态，第一阶段成功时能看到 SA 处于 ESTABLISHED 状态；display ipsec proposal 和 display ipsec policy 查看第二阶段配置；display ipsec sa 查看 IPSec SA，第二阶段成功时会显示 SPI、加密算法、封装模式、感兴趣流等信息；display firewall session table 查看是否有 ESP 或 UDP 4500 的会话。一条成功的 display ike sa 输出大致包含：解读：看到 IKE_AM_ESTABLISHED 这样的状态，说明第一阶段（主模式）已经建立成功。如果状态一直是 IKE_AM_INIT 或类似"协商中"的状态，说明第一阶段卡住了，重点检查算法是否一致、预共享密钥是否相同、UDP 500 是否放行。 display ipsec sa 输出中，重点看三样：SPI 值（唯一标识 SA）、封装模式（应为 tunnel）、匹配的 ACL 编号（应为你定义的感兴趣流 ACL）。如果这三样都正确，隧道基本就通了。

## 第5篇 进阶与高可靠

### 第19章 三层交换与VLAN间路由

> 想象你住在一栋被切成许多"隔间"的写字楼里。财务部在 301 房间，市场部在 501 房间，中间隔着一道道防火门—平时谁也见不着谁，这就是 VLAN 隔离。可偏偏有一天，财务要给市场送一份合同，怎么办？下楼、出门、再上楼、找到房间—这一趟"绕行"，就是路由。在第6章，我们学会了用 VLAN 把一台交换机切成多个"隔间"，广播被关在各自的房间里，网络既安全又清爽。可麻烦也随之而来：隔间之间成了"老死不相往来"的陌生人。

#### 19.2.3 完整配置：让两个VLAN"握手言和"

第一步：交换机侧配置（划分 VLAN。

```text
<Huawei> system-view
[Huawei] sysname SW1
[SW1] vlan batch 10 20
[SW1] interface GigabitEthernet0/0/1
[SW1-GigabitEthernet0/0/1] port link-type access
[SW1-GigabitEthernet0/0/1] port default vlan 10
[SW1-GigabitEthernet0/0/1] quit
[SW1] interface GigabitEthernet0/0/2
[SW1-GigabitEthernet0/0/2] port link-type access
[SW1-GigabitEthernet0/0/2] port default vlan 20
[SW1-GigabitEthernet0/0/2] quit
[SW1] interface GigabitEthernet0/0/24
[SW1-GigabitEthernet0/0/24] port link-type trunk
[SW1-GigabitEthernet0/0/24] port trunk allow-pass vlan 10 20
[SW1-GigabitEthernet0/0/24] return
```

```text
<Huawei> system-view
[Huawei] sysname R1
[R1] interface GigabitEthernet0/0/0.10
[R1-GigabitEthernet0/0/0.10] dot1q termination vid 10
[R1-GigabitEthernet0/0/0.10] ip address 192.168.10.254 255.255.255.0
[R1-GigabitEthernet0/0/0.10] arp broadcast enable
[R1-GigabitEthernet0/0/0.10] quit
[R1] interface GigabitEthernet0/0/0.20
[R1-GigabitEthernet0/0/0.20] dot1q termination vid 20
[R1-GigabitEthernet0/0/0.20] ip address 192.168.20.254 255.255.255.0
[R1-GigabitEthernet0/0/0.20] arp broadcast enable
[R1-GigabitEthernet0/0/0.20] return
```

```text
[R1] display ip interface brief
[R1] display ip routing-table
[R1] display arp
```

**逐行解释**

> system-view：从用户视图进入系统视图，这是所有配置的起点； sysname SW1：给设备起个名字，方便辨认（多设备时尤其重要）； vlan batch 10 20：一次性创建 VLAN 10 和 VLAN 20（batch 表示批量）； interface GigabitEthernet0/0/1：进入 GE0/0/1 接口视图； port link-type access：把端口设为接入模式，用于连接终端电脑； port default vlan 10：把这个接入端口划入 VLAN 10；同理 GE0/0/2 划入 VLAN 20； port link-type trunk 与 port trunk allow-pass vlan 10 20：把连接路由器的口设为 Trunk，并允许 VLAN 10、20 的带标签帧通过。第二步：路由器侧配置（创建子接口） 逐行拆解： interface GigabitEthernet0/0/0.10：创建并进入物理口 GE0/0/0 的子接口 .10； dot1q termination vid 10：该子接口终结 VLAN 10 标签，收发 VLAN 10 的帧； ip address 192.168.10.254 255.255.255.0：把子接口设为 VLAN 10 网段的网关，掩码 24 位； arp broadcast enable：使能 ARP 广播响应（关键！）；第二个子接口 .20 同理，作为 VLAN 20 的网关。第三步：终端配置与验证把 PC1 的 IP 设为 192.168.10.10/24、网关 192.168.10.254；PC2 设为 192.168.20.20/24、网关 192.168.20.254。然后在 PC1 上 ping 192.168.20.20，能通就成功了。在路由器上可以用下面的命令核对状态：

#### 19.3.3 VLANIF接口：给每个VLAN一个"网关门牌"

配置 VLANIF 的完整过程（仍然是上面那个拓扑，但这次用三层交换机替代路由器）：

```text
<Huawei> system-view
[Huawei] sysname LSW1
[LSW1] vlan batch 10 20
[LSW1] interface GigabitEthernet0/0/1
[LSW1-GigabitEthernet0/0/1] port link-type access
[LSW1-GigabitEthernet0/0/1] port default vlan 10
[LSW1-GigabitEthernet0/0/1] quit
[LSW1] interface GigabitEthernet0/0/2
[LSW1-GigabitEthernet0/0/2] port link-type access
[LSW1-GigabitEthernet0/0/2] port default vlan 20
[LSW1-GigabitEthernet0/0/2] quit
[LSW1] interface Vlanif 10
[LSW1-Vlanif10] ip address 192.168.10.254 255.255.255.0
[LSW1-Vlanif10] quit
[LSW1] interface Vlanif 20
[LSW1-Vlanif20] ip address 192.168.20.254 255.255.255.0
[LSW1-Vlanif20] return
```

```text
[LSW1] display ip interface brief
[LSW1] display ip routing-table
[LSW1] display vlan
```

**逐行解释**

> vlan batch 10 20：创建 VLAN 10 和 VLAN 20； interface GigabitEthernet0/0/1 + port link-type access + port default vlan 10：把接 PC1 的接口划入 VLAN 10； GE0/0/2 同理划入 VLAN 20； interface Vlanif 10：创建并进入 VLANIF 10 逻辑接口（前提：VLAN 10 已存在）； ip address 192.168.10.254 255.255.255.0：给 VLANIF 10 配网关 IP； interface Vlanif 20 与对应 IP：同理配置 VLAN 20 的网关。

#### 19.5.2 典型组网案例：中小企业网络

核心交换机 LSW1 的关键配置：

```text
<Huawei> system-view
[Huawei] sysname LSW1
[LSW1] vlan batch 10 20 30
[LSW1] interface Vlanif 10
[LSW1-Vlanif10] ip address 192.168.10.254 255.255.255.0
[LSW1-Vlanif10] quit
[LSW1] interface Vlanif 20
[LSW1-Vlanif20] ip address 192.168.20.254 255.255.255.0
[LSW1-Vlanif20] quit
[LSW1] interface Vlanif 30
[LSW1-Vlanif30] ip address 192.168.30.254 255.255.255.0
[LSW1-Vlanif30] quit
[LSW1] interface GigabitEthernet0/0/24
[LSW1-GigabitEthernet0/0/24] port link-type access
[LSW1-GigabitEthernet0/0/24] port default vlan 10
```

### 第20章 DHCP与网络基础服务

> 公司来了二十位新员工，行政小姐姐给每人发了一根网线，附上一张纸条："IP 地址填 192.168.10.28，网关 192.168.10.1，DNS 填……"话还没说完，员工小李已经崩溃了："这么长的数字我哪记得住？填错了上不了网算谁的？"更糟的是，过了两周有人离职，那个 IP 还"挂"在表里没人敢用；新人又来，小姐姐翻出 Excel 表格一查—地址冲突了。这个"发门牌号"的苦差事，正是本章要替你解决的。

#### 20.4.1 全局地址池配置

场景：三层交换机 SW1 作为 DHCP 服务器，通过 Vlanif 10 接口（地址 192.168.10.1/24）为用户网段192.168.10.0/24 分配地址。

```text
<SW1> system-view
[SW1] sysname SW1
[SW1] dhcp enable
[SW1] ip pool pool1
[SW1-ip-pool-pool1] network 192.168.10.0 mask 255.255.255.0
[SW1-ip-pool-pool1] gateway-list 192.168.10.1
[SW1-ip-pool-pool1] dns-list 8.8.8.8 114.114.114.114
[SW1-ip-pool-pool1] lease day 3
[SW1-ip-pool-pool1] excluded-ip-address 192.168.10.1 192.168.10.10
[SW1-ip-pool-pool1] quit
[SW1] interface Vlanif 10
[SW1-Vlanif10] ip address 192.168.10.1 255.255.255.0
[SW1-Vlanif10] dhcp select global
[SW1-Vlanif10] quit
```

**逐行解释**

> system-view：从用户视图进入系统视图，这是所有配置的前提。 sysname SW1：给设备起名为 SW1，方便识别。 dhcp enable：全局使能 DHCP 功能。华为设备默认关闭 DHCP，不敲这条，后面全白搭—这是新手最常漏的第一步。 ip pool pool1：创建名为 pool1 的全局地址池，并进入地址池视图。 network 192.168.10.0 mask 255.255.255.0：定义地址池可分配的网段和掩码。只有这个网段的地址才会被分配。 gateway-list 192.168.10.1：指定下发给客户端的默认网关，通常就是本设备的 Vlanif 接口地址。 dns-list 8.8.8.8 114.114.114.114：指定下发的 DNS 服务器，可跟多个地址，客户端按顺序使用。 lease day 3：设置租期为 3 天（也可以用 lease hour 8、lease minute 30 等）。 excluded-ip-address 192.168.10.1 192.168.10.10：把 .1 到 .10 这 10 个地址排除出可分配范围，留给网关、服务器、打印机等需要固定地址的设备。这一步是防止地址冲突的关键好习惯。 interface Vlanif 10：进入网关接口。 ip address 192.168.10.1 255.255.255.0：给接口配 IP，作为该网段网关。 dhcp select global：指定该接口下的客户端使用全局地址池分配地址。这一步把接口和地址池"绑定"起来。配置完成后，把 PC 设为"自动获取 IP"，稍等片刻就能拿到 192.168.10.11 之后的地址。

#### 20.4.2 接口地址池配置

如果网络简单、一个接口对应一个网段，用接口地址池更省事—地址范围自动等于接口的 IP 网段，不用单独建池。

```text
<SW1> system-view
[SW1] dhcp enable
[SW1] interface Vlanif 20
[SW1-Vlanif20] ip address 192.168.20.1 255.255.255.0
[SW1-Vlanif20] dhcp select interface
[SW1-Vlanif20] dhcp server gateway-list 192.168.20.1
[SW1-Vlanif20] dhcp server dns-list 8.8.8.8
[SW1-Vlanif20] dhcp server lease day 2
[SW1-Vlanif20] dhcp server excluded-ip-address 192.168.20.2 192.168.20.20
```

**逐行解释**

> dhcp select interface：指定使用接口地址池，地址范围自动取自接口所在网段 192.168.20.0/24。 dhcp server gateway-list ...：在接口视图下，参数命令前要加 dhcp server 前缀，这与全局池视图不同，是新手容易搞混的地方。 dhcp server lease day 2：接口池的租期设为 2 天。 dhcp server excluded-ip-address ...：同样可以排除一段地址。对比提示：全局池用 ip pool + network 定义范围，接口池用 dhcp select interface 自动取接口网段；全局池命令在池视图下写，接口池命令要加 dhcp server 前缀且在接口视图下写。记住这条，配置就不会"张冠李戴"。对比项全局地址池接口地址池适用场景多网段、复杂网络接口与网段一一对应的简单网络地址范围来源 network 命令手工指定自动取接口 IP 所在网段关键命令 dhcp select global dhcp select interface 命令视图地址池视图接口视图（命令加 dhcp server 前缀） 灵活性高（可跨接口复用） 低（绑定单个接口）

#### 20.4.3 验证：display ip pool

配置完总得"验收"。华为设备用 display ip pool 查看地址池状态：

```text
<SW1> display ip pool name pool1
<SW1> display ip pool name pool1 used
<SW1> display ip pool interface Vlanif20
```

**逐行解释**

> display ip pool name pool1：查看全局池 pool1 的总览，包括起始/结束地址、网关、DNS、租期、已用/空闲地址数量。 display ip pool name pool1 used：只看已分配出去的地址及对应客户端的 MAC 地址，排查"谁占了地址"时非常好用。 display ip pool interface Vlanif20：查看接口地址池的使用情况。

#### 20.5.2 DHCP Relay 配置

场景：客户端在网段 192.168.10.0/24，网关是路由器 R1 的 GE0/0/0（192.168.10.1）；DHCP 服务器在远端，地址 10.0.0.2。

```text
<R1> system-view
[R1] dhcp enable
[R1] interface GigabitEthernet0/0/0
[R1-GigabitEthernet0/0/0] ip address 192.168.10.1 255.255.255.0
[R1-GigabitEthernet0/0/0] dhcp select relay
[R1-GigabitEthernet0/0/0] dhcp relay server-ip 10.0.0.2
[R1-GigabitEthernet0/0/0] quit
[R1] ip route-static 10.0.0.0 255.255.255.0 172.16.0.2
```

**逐行解释**

> dhcp select relay：把该接口设为 DHCP 中继模式。 dhcp relay server-ip 10.0.0.2：指定远端 DHCP 服务器的 IP，中继会把客户端请求单播转发给它。 ip route-static 10.0.0.0 255.255.255.0 172.16.0.2：确保路由器有到服务器网段的路由（下一跳 172.16.0.2），否则中继报文"出门就迷路"。工程提示：远端 DHCP 服务器上必须配置与客户端网段对应的地址池（如 network 192.168.10.0 mask 255.255.255.0），否则服务器收到请求也会因为没有可用地址而拒绝。中继只是"传话"，真正发地址的是服务器。

#### 20.6.2 DHCP Snooping 配置

```text
<SW1> system-view
[SW1] dhcp enable
[SW1] dhcp snooping enable
[SW1] vlan 10
[SW1-vlan10] dhcp snooping enable
[SW1-vlan10] quit
[SW1] interface GigabitEthernet0/0/1
[SW1-GigabitEthernet0/0/1] dhcp snooping trusted
[SW1-GigabitEthernet0/0/1] quit
```

**逐行解释**

> dhcp snooping enable（全局）：全局开启 DHCP Snooping 功能。 dhcp snooping enable（VLAN 视图）：在 VLAN 10 内使能侦听，只对指定 VLAN 生效。 dhcp snooping trusted：把 GE0/0/1 设为信任端口—它连接合法的 DHCP 服务器。其余端口默认是非信任端口，不用逐个配置。配置完成后，用 display dhcp snooping user-bind all 查看生成的绑定表。

### 第21章 无线局域网 WLAN 入门

> 出差住进酒店，掏出手机一连 Wi-Fi，秒速刷起短视频；回到公司，笔记本也是自动连上办公室的网络，走到哪都没断过。你有没有好奇过：明明没有一根线连着电脑，网页是怎么"飞"过来的？ 更神奇的是，整栋楼几十号人共用一个网络，为什么手机连的是"Office-5G"，而不会错连到隔壁公司的"Neighbor"？这背后，是一套叫 WLAN（无线局域网）的技术体系在默默工作。

#### 21.4.2 底层网络与 DHCP 准备

AP 要上线，先得有 IP 并通过 Option 43 找到 AC。

```text
<AC> system-view
[AC] sysname AC1
[AC] vlan batch 100 101
[AC] interface GigabitEthernet0/0/1
[AC-GigabitEthernet0/0/1] port link-type trunk
[AC-GigabitEthernet0/0/1] port trunk allow-pass vlan 100 101
[AC-GigabitEthernet0/0/1] quit
[AC] dhcp enable
[AC] ip pool ap-pool
[AC-ip-pool-ap-pool] network 192.168.100.0 mask 255.255.255.0
[AC-ip-pool-ap-pool] gateway-list 192.168.100.1
[AC-ip-pool-ap-pool] option 43 sub-option 2 ip-address 192.168.100.1
[AC-ip-pool-ap-pool] quit
[AC] ip pool sta-pool
[AC-ip-pool-sta-pool] network 192.168.101.0 mask 255.255.255.0
[AC-ip-pool-sta-pool] gateway-list 192.168.101.1
[AC-ip-pool-sta-pool] dns-list 8.8.8.8
[AC-ip-pool-sta-pool] quit
[AC] interface Vlanif 100
[AC-Vlanif100] ip address 192.168.100.1 255.255.255.0
[AC-Vlanif100] dhcp select global
[AC-Vlanif100] quit
[AC] interface Vlanif 101
[AC-Vlanif101] ip address 192.168.101.1 255.255.255.0
[AC-Vlanif101] dhcp select global
[AC-Vlanif101] quit
```

**逐行解释**

> vlan batch 100 101：一次性创建 VLAN 100、101。100 给 AP 管理用，101 给无线终端业务用 —管理网与业务网分离是标准做法。 port link-type trunk + port trunk allow-pass vlan 100 101：把连接 AP 的接口设为 Trunk，允许两个 VLAN 通过。 dhcp enable：使能 DHCP，给 AP 和 STA 发地址。 ip pool ap-pool / network 192.168.100.0 ...：给 AP 分配管理地址的地址池。 option 43 sub-option 2 ip-address 192.168.100.1：关键中的关键，告诉 AP"AC 的地址是 192.168.100.1"，AP 靠它找到 AC 。 ip pool sta-pool：给无线终端分配业务地址的池，下发网关和 DNS。 interface Vlanif 100/101 + ip address + dhcp select global：为两个 VLAN 创建三层网关接口并启用全局地址池分配。

#### 21.4.3 配置安全、SSID 与 VAP 模板

进入 WLAN 视图，依次创建三块"积木"。

```text
[AC] wlan
[AC-wlan-view] security-profile name sec-huawei
[AC-wlan-sec-prof-sec-huawei] security wpa2 psk pass-phrase Huawei@123 aes
[AC-wlan-sec-prof-sec-huawei] quit
[AC-wlan-view] ssid-profile name ssid-huawei
[AC-wlan-ssid-prof-ssid-huawei] ssid Huawei-Guest
[AC-wlan-ssid-prof-ssid-huawei] quit
[AC-wlan-view] vap-profile name vap-huawei
[AC-wlan-vap-prof-vap-huawei] forward-mode tunnel
[AC-wlan-vap-prof-vap-huawei] service-vlan vlan-id 101
[AC-wlan-vap-prof-vap-huawei] security-profile sec-huawei
[AC-wlan-vap-prof-vap-huawei] ssid-profile ssid-huawei
[AC-wlan-vap-prof-vap-huawei] quit
```

**逐行解释**

> wlan：进入 WLAN 视图，所有无线配置都在这里完成。 security-profile name sec-huawei：创建名为 sec-huawei 的安全模板。 security wpa2 psk pass-phrase Huawei@123 aes：指定认证方式为 WPA2-PSK，预共享密钥为 Huawei@123，加密算法为 AES。这是目前家用和中小企业最主流的配置（详见 21.6 节）。 ssid-profile name ssid-huawei + ssid Huawei-Guest：创建 SSID 模板，设定无线网名叫 Huawei Guest。 vap-profile name vap-huawei：创建 VAP（虚拟接入点）模板，它是安全、SSID 等模板的"总成"。 forward-mode tunnel：数据采用隧道转发，STA 流量经 CAPWAP 送回 AC。 service-vlan vlan-id 101：指定业务 VLAN 为 101，STA 的地址将从该 VLAN 的池里分配。 security-profile sec-huawei / ssid-profile ssid-huawei：把前面做好的安全、SSID 模板引用进 VAP。

#### 21.4.4 配置 AP 组并绑定射频

最后把 VAP 模板"装"到 AP 的射频上。

```text
[AC-wlan-view] ap-group name default
[AC-wlan-ap-group-default] vap-profile vap-huawei wlan 1 radio 0
[AC-wlan-ap-group-default] vap-profile vap-huawei wlan 1 radio 1
[AC-wlan-ap-group-default] quit
[AC-wlan-view] ap auth-mode mac-auth
[AC-wlan-view] ap-id 0 ap-mac 00e0-fc12-3456
[AC-wlan-ap-0] ap-name AP-1
[AC-wlan-ap-0] ap-group default
[AC-wlan-ap-0] quit
```

**逐行解释**

> ap-group name default：创建（或进入）名为 default 的 AP 组。 vap-profile vap-huawei wlan 1 radio 0：在 AP 组的射频 0（2.4 GHz）上启用 VAP 模板，wlan 1 是 VAP 的编号。 vap-profile vap-huawei wlan 1 radio 1：在射频 1（5 GHz）上同样启用（radio 2 通常是第三个射频或用作扫描）。 AP 组 / AP 应用 VAP 模板 VAP 模板关联安全模板 + SSID模板安全模板认证与加密方式 SSID 模板 SSID 名称与隐藏 ap auth-mode mac-auth：设置 AP 认证方式为 MAC 认证—只有登记过 MAC 的 AP 才能上线，安全性更高。 ap-id 0 ap-mac 00e0-fc12-3456：登记一台 AP 的 MAC 地址，分配 AP ID 为 0。 ap-name AP-1 / ap-group default：给它起名并划入 default AP 组，从而继承该组的 VAP 配置。工程提示：如果不想登记 MAC，可用 ap auth-mode no-auth 让所有 AP 都能上线，适合实验环境；但生产网络建议用 MAC 认证，防止有人私接 AP 接入内网。

#### 21.4.5 验证配置

配置完用以下命令"验收"：

```text
<AC> display ap all
<AC> display ap-group name default
<AC> display vap ssid Huawei-Guest
<AC> display ssid-profile name ssid-huawei
```

**逐行解释**

> display ap all：查看所有 AP 的状态，State 为 normal 表示已正常上线。 display ap-group name default：查看 AP 组引用了哪些 VAP 模板。 display vap ssid Huawei-Guest：查看 VAP 是否已创建并在广播。 display ssid-profile name ssid-huawei：确认 SSID 名称配置。这时打开手机的 Wi-Fi 列表，应该能看到 Huawei-Guest 这个名字，输入密码 Huawei@123 即可连上，并自动获取到 192.168.101.0/24 网段的地址。如果看不到这个名字，优先回头检查 AP 是否上线以及 VAP 是否正确绑定了射频。

#### 21.5.2 信道与功率规划原则

华为设备支持手工指定信道和功率：

```text
[AC-wlan-view] ap-group name default
[AC-wlan-ap-group-default] radio 0
[AC-wlan-group-radio-default/0] channel 20mhz 1
[AC-wlan-group-radio-default/0] eirp 12
[AC-wlan-group-radio-default/0] quit
```

**逐行解释**

> channel 20mhz 1：把 2.4 GHz 射频固定为 20 MHz 带宽、信道 1。 eirp 12：设置等效全向辐射功率为 12 dBm。数值越大信号越强，但覆盖过大会增加干扰，需按现场实测调整。功率每增加 3 dBm，发射能量大约翻倍；但覆盖半径并不会同比例扩大，反而更容易"越界"干扰邻区。工程上常把 2.4 GHz 射频功率设在 10～20 dBm 之间，5 GHz 略高一些，具体要结合墙体材质、AP 安装高度和现场勘测结果来定。记住一个原则：无线的目标不是"信号最强"，而是"信号够用且干扰最小" 。

### 第22章 网络高可靠：VRRP与BFD

> 某天上午九点，某公司的网络突然"全断"了—所有人打不开网页、连不上服务器。运维小张冲到机房，发现核心网关交换机黑屏了。原来整栋楼的电脑都把这台交换机当成"出门的唯一大门"（默认网关），门一倒，谁也出不去。老板站在身后问："咱们不是花了大价钱买设备吗，怎么一台坏了就全瘫？"小张心里委屈：买了两台设备，但备份的那台一直"闲着"，没人告诉它什么时候该顶上。这个故事，正是本章要解决的问题—如何让网络在设备故障时"无感切换"。

#### 22.3.1 基本 VRRP 配置

```text
<SW1> system-view
[SW1] interface Vlanif 10
[SW1-Vlanif10] ip address 192.168.1.2 24
[SW1-Vlanif10] vrrp vrid 1 virtual-ip 192.168.1.1
[SW1-Vlanif10] vrrp vrid 1 priority 120
[SW1-Vlanif10] vrrp vrid 1 preempt-mode timer delay 20
[SW1-Vlanif10] quit
```

```text
<SW2> system-view
[SW2] interface Vlanif 10
[SW2-Vlanif10] ip address 192.168.1.3 24
[SW2-Vlanif10] vrrp vrid 1 virtual-ip 192.168.1.1
[SW2-Vlanif10] quit
```

#### 22.3.2 接口跟踪（Track）：让"大门"感知上游故障

解决办法是接口跟踪（Track）：让 VRRP 监控某个接口的状态，一旦该接口 Down，就自动降低自己的优先级，从而让 Backup 顺利抢占。

```text
[SW1-Vlanif10] vrrp vrid 1 track interface GigabitEthernet0/0/1 reduced 30
```

#### 22.3.3 查看与验证

配置完成后，用以下命令验证：

```text
<SW1> display vrrp
<SW1> display vrrp brief
```

#### 22.4.2 双备份组配置

```text
[SW1] interface Vlanif 10
[SW1-Vlanif10] vrrp vrid 1 virtual-ip 192.168.10.1
[SW1-Vlanif10] vrrp vrid 1 priority 120
[SW1-Vlanif10] quit
[SW1] interface Vlanif 20
[SW1-Vlanif20] vrrp vrid 2 virtual-ip 192.168.20.1
[SW1-Vlanif20] quit
```

```text
[SW2] interface Vlanif 10
[SW2-Vlanif10] vrrp vrid 1 virtual-ip 192.168.10.1
[SW2-Vlanif10] quit
[SW2] interface Vlanif 20
[SW2-Vlanif20] vrrp vrid 2 virtual-ip 192.168.20.1
[SW2-Vlanif20] vrrp vrid 2 priority 120
[SW2-Vlanif20] quit
```

#### 22.5.3 BFD 配置

在两台设备间建立一个 BFD 会话（以 SW1 为例）：

```text
<SW1> system-view
[SW1] bfd
[SW1-bfd] quit
[SW1] bfd 1 bind peer-ip 192.168.1.3 interface Vlanif 10 source-ip 192.168.1.2
[SW1-bfd-session-1] discriminator local 10
[SW1-bfd-session-1] discriminator remote 20
[SW1-bfd-session-1] min-tx-interval 100
[SW1-bfd-session-1] min-rx-interval 100
[SW1-bfd-session-1] detect-multiplier 3
[SW1-bfd-session-1] commit
[SW1-bfd-session-1] quit
```

**逐行解释**

> bfd：全局使能 BFD 功能，进入 BFD 视图后 quit 退出。 bfd 1 bind peer-ip 192.168.1.3 interface Vlanif 10 source-ip 192.168.1.2：创建 BFD 会话 1，绑定对端 IP（SW2 的 192.168.1.3）、本端出接口（Vlanif 10）和本端源 IP（192.168.1.2）。 discriminator local 10：设置本端标识符（本地鉴别值）为 10。周期性发送BFD报文检测链路状态超时未收到回应判定链路故障通知VRRP 触发主备切换流量切换到备设备业务不中断 BFD 检测可达毫秒级，远快于 VRRP 自身的秒级通告，大幅缩短切换时间。 discriminator remote 20：设置对端标识符为 20。两端的 local/remote 必须交叉对应：SW1 的 local=10、remote=20，SW2 就要 local=20、remote=10。 min-tx-interval 100：发送间隔 100 毫秒。 min-rx-interval 100：期望接收间隔 100 毫秒。 detect-multiplier 3：检测倍数 3。 commit：提交配置。BFD 会话参数修改后必须 commit 才生效—这是华为 BFD 配置的标志性步骤，新手最容易漏掉。 SW2 上做对称配置（peer-ip 换成 192.168.1.2，source-ip 换成 192.168.1.3，local/remote 对调）。配置完成后用 display bfd session all 查看，状态为 Up 表示会话正常。

#### 22.6.2 联动配置

在 SW1 的 VRRP 备份组里跟踪 BFD 会话：

```text
[SW1-Vlanif10] vrrp vrid 1 track bfd-session 1 reduced 30
```

#### 22.7.2 HRP 基本原理与配置

HRP 的两台防火墙分为主用（HRP_M）和备用（HRP_S），通过专门的心跳接口（Heartbeat）同步状态。基本配置：

```text
<FW1> system-view
[FW1] hrp enable
[FW1] hrp interface GigabitEthernet0/0/6 remote 10.0.0.2
[FW1] hrp mirror session enable
```

**逐行解释**

> hrp enable：全局使能 HRP 功能。 hrp interface GigabitEthernet0/0/6 remote 10.0.0.2：指定 GE0/0/6 为心跳接口，对端心跳地址为 10.0.0.2，用于两台防火墙间同步状态。 hrp mirror session enable：开启会话表镜像（同步），让备机实时拥有主机的会话。 FW2 上做对称配置（remote 指向 FW1 的心跳地址）。配置完成后，用 display hrp state 查看主备状态，display hrp statistics 查看同步统计。工程提示：心跳链路本身就是关键链路，建议用专门的接口甚至专门的物理链路，并和 VRRP/BFD 配合，避免"心跳一断，双机都抢主"（脑裂）的情况。

### 第23章 IPv6与组播初探

> 2019 年 11 月 25 日，一个看似平常的日子，全球互联网却悄悄跨过了一道门槛—国际互联网名称与数字地址分配机构（ICANN）宣布，全球 IPv4 地址已经全部分配完毕。这意味着"新号码"再也没有了。有人打了个比方：IPv4 地址就像一座只有 43 亿个门牌号的老城区，房子早就盖满，后来者只能挤在别人家里"合住"（NAT）。而 IPv6 则是规划中的超级新区，门牌号多到"给地球上每一粒沙子都分配一个"还绰绰有余。

#### 23.4.2 配置全球单播地址

场景：在路由器 R1 的 GE0/0/0 接口上配置全球单播地址 2001:db8:1::1/64。

```text
<R1> system-view
[R1] ipv6
[R1] interface GigabitEthernet0/0/0
[R1-GigabitEthernet0/0/0] ipv6 enable
[R1-GigabitEthernet0/0/0] ipv6 address 2001:db8:1::1 64
[R1-GigabitEthernet0/0/0] quit
```

**逐行解释**

> system-view：从用户视图进入系统视图，所有配置的前提。 ipv6：全局使能 IPv6 转发。不执行这条，设备不会转发 IPv6 报文。 interface GigabitEthernet0/0/0：进入 GE0/0/0 接口视图。 ipv6 enable：在该接口上使能 IPv6。执行后，接口会自动生成一个 fe80:: 开头的链路本地地址 （基于 EUI-64 规则）。 ipv6 address 2001:db8:1::1 64：配置全球单播地址。这里用的是"地址 + 前缀长度"写法，64 表示前缀长 64 位，等价于 2001:db8:1::1/64。华为也支持 ipv6 address 2001:db8:1::1/64 这种带斜杠的写法。 quit：退出接口视图。

#### 23.4.3 配置 IPv6 静态路由

和 IPv4 类似，IPv6 也有静态路由，只是命令前缀换成 ipv6。场景：让 R1 去往 2001:db8:2::/64 网段的流量，交给下一跳 2001:db8:12::2。

```text
[R1] ipv6 route-static 2001:db8:2:: 64 2001:db8:12::2
```

#### 23.4.4 查看与验证

配置完总得验一下，常用两条命令：

```text
<R1> display ipv6 interface brief
<R1> display ipv6 routing-table
```

#### 23.5.2 双栈（Dual Stack）：一套设备，两套地址

它的工作逻辑很聪明：当双栈设备收到一个数据包，看一眼版本号—是 IPv4 就交给 IPv4 协议栈处理，是 IPv6 就交给 IPv6 协议栈处理，各走各路，互不干扰。当一台双栈主机要访问某个网站，它会通过 DNS 查询：如果域名同时有 A 记录（IPv4）和 AAAA 记录（IPv6），优先用 IPv6；没有 IPv6 就退回 IPv4。

```text
[R1] interface GigabitEthernet0/0/0
[R1-GigabitEthernet0/0/0] ip address 192.168.1.1 255.255.255.0
[R1-GigabitEthernet0/0/0] ipv6 enable
[R1-GigabitEthernet0/0/0] ipv6 address 2001:db8:1::1 64
[R1-GigabitEthernet0/0/0] quit
```

#### 23.7.3 华为 IGMP 配置

```text
<R1> system-view
[R1] multicast routing-enable
[R1] interface GigabitEthernet0/0/0
[R1-GigabitEthernet0/0/0] igmp enable
[R1-GigabitEthernet0/0/0] igmp version 3
[R1-GigabitEthernet0/0/0] quit
```

**逐行解释**

> multicast routing-enable：全局使能组播路由。这是所有三层组播功能的总开关，不敲它，组播路由表建立不起来。 interface GigabitEthernet0/0/0：进入连接接收者网段的接口。 igmp enable：在该接口使能 IGMP，开始处理主机的加入/离开报文。 igmp version 3：把 IGMP 版本设为 v3（默认 v2）。 quit：退出接口视图。验证命令：display igmp interface 查看接口的 IGMP 状态与版本，display igmp group 查看已加入的组播组及成员端口信息。

#### 23.8.3 华为 PIM 配置示例

先看 PIM-DM（在相关接口上使能）：

```text
<R1> system-view
[R1] multicast routing-enable
[R1] interface GigabitEthernet0/0/0
[R1-GigabitEthernet0/0/0] pim dm
[R1-GigabitEthernet0/0/0] quit
```

再看 PIM-SM（配置静态 RP）：

```text
[R1] multicast routing-enable
[R1] interface GigabitEthernet0/0/0
[R1-GigabitEthernet0/0/0] pim sm
[R1-GigabitEthernet0/0/0] quit
[R1] pim
[R1-pim] static-rp 1.1.1.1
```

### 第24章 网络管理与运维：SNMP、日志与 Telemetry

> 凌晨两点，监控室的电话刺耳地响了。值班工程师小李迷迷糊糊爬起来，用户投诉"全网断了两小时"。他登录设备翻日志，才发现核心交换机三天前就报过"温度过高"，但那条告警淹没在几千条无用日志里，没人看见；等真出事时，大家只能互相问"到底是哪台设备先坏的"。像不像家里漏水—等见到水渍才发现水管早就渗了。网络运维的痛点从来不是"设备会坏"，而是"坏了不知道、知道了查不清、查清了来不及"。

#### 24.4.1 配置 SNMPv2c

先看一个 SNMPv2c 的典型配置（适用于老旧网管平台）：

```text
<R1> system-view
[R1] snmp-agent
[R1] snmp-agent sys-info version v2c
[R1] snmp-agent sys-info contact zhangsan@company.com
[R1] snmp-agent sys-info location Room-301-Building-A
[R1] snmp-agent community read cipher Huawei@Read2024
[R1] snmp-agent community write cipher Huawei@Write2024
[R1] snmp-agent acl 2000
[R1] quit
```

**逐行解释**

> snmp-agent：全局使能 SNMP Agent 功能。这是总开关。 snmp-agent sys-info version v2c：设置 SNMP 版本为 v2c（华为默认开启 v1/v2c/v3，这里显式指定）。 snmp-agent sys-info contact ...：设置联系人信息，方便管理。 snmp-agent sys-info location ...：设置设备位置信息。 snmp-agent community read cipher Huawei@Read2024：设置只读团体字，cipher 表示以密文形式保存 （配置文件里不显示明文）。 snmp-agent community write cipher Huawei@Write2024：设置读写团体字。读写权限能改配置，务必妥善保管。 snmp-agent acl 2000：只允许 ACL 2000 中 permit 的网管服务器访问 SNMP，其他一律拒绝。这是重要的安全加固。 quit：退出系统视图。

#### 24.4.2 配置 SNMPv3

SNMPv3 的配置稍复杂，因为它要建"用户—组—视图"的体系：

```text
[R1] snmp-agent
[R1] snmp-agent sys-info version v3
[R1] snmp-agent mib-view included ViewAll iso
[R1] snmp-agent group v3 NetGroup privacy read-view ViewAll write-view ViewAll
[R1] snmp-agent usm-user v3 NetUser
[R1] snmp-agent usm-user v3 NetUser group NetGroup
[R1] snmp-agent usm-user v3 NetUser authentication-mode sha cipher Auth@Pass2024
[R1] snmp-agent usm-user v3 NetUser privacy-mode aes128 cipher Priv@Pass2024
```

**逐行解释**

> snmp-agent sys-info version v3：只启用 v3 版本。 snmp-agent mib-view included ViewAll iso：创建一个名为 ViewAll 的 MIB 视图，包含 iso 节点下的全部对象（iso 是 MIB 树的根之一，代表全部）。 snmp-agent group v3 NetGroup privacy read-view ViewAll write-view ViewAll：创建 v3 组 NetGroup，安全级别为 privacy（认证+加密），指定读视图和写视图都是 ViewAll。 snmp-agent usm-user v3 NetUser：创建 v3 用户 NetUser。 snmp-agent usm-user v3 NetUser group NetGroup：把用户加入组 NetGroup，从而继承组的权限。 authentication-mode sha cipher Auth@Pass2024：配置认证方式为 SHA，认证密码为 Auth@Pass2024 （密文保存）。 privacy-mode aes128 cipher Priv@Pass2024：配置加密方式为 AES128，加密密码为 Priv@Pass2024。网管平台上填写对应的用户名、认证协议与密码、加密协议与密码，安全级别选 authPriv，即可对接。

#### 24.4.3 配置 Trap 告警

让设备在异常时主动向网管上报告警：

```text
[R1] snmp-agent trap enable
[R1] snmp-agent trap source GigabitEthernet0/0/0
[R1] snmp-agent target-host trap address udp-domain 192.168.1.100 params securityname NetUser v3 privacy
```

#### 24.5.3 华为日志配置

```text
<R1> system-view
[R1] info-center enable
[R1] info-center loghost 192.168.1.200
[R1] info-center loghost source Vlanif 1
[R1] info-center source default channel loghost log level warning
[R1] info-center timestamp log date precision-time millisecond
```

```text
<R1> display logbuffer
<R1> display trapbuffer
<R1> terminal monitor
<R1> terminal logging
```

**逐行解释**

> info-center enable：使能 Info-center 日志功能（通常默认开启）。 info-center loghost 192.168.1.200：指定日志主机地址为 192.168.1.200，日志将以 Syslog 报文发往该服务器。 info-center loghost source Vlanif 1：指定发往日志主机的报文源接口为 Vlanif 1，确保源 IP 可达且便于服务器识别。日志产生各模块输出 Info-center 按等级过滤选择通道控制台/缓冲/主机输出与存储供排障查阅 Info-center 统一收集日志，按等级与通道分发到不同目的地。 info-center source default channel loghost log level warning：设置输出到 loghost 通道的日志级别为 warning，即只发 0~4 级日志。 info-center timestamp log date precision-time millisecond：设置日志时间戳带日期且精确到毫秒，方便精确追溯事件发生顺序。常用的查看命令：

#### 24.6.2 华为 NTP 配置

把设备配置为 NTP 客户端，向 NTP 服务器 192.168.1.10 同步时间：

```text
<R1> system-view
[R1] ntp-service enable
[R1] ntp-service unicast-server 192.168.1.10
[R1] ntp-service source-interface Vlanif 1
```

```text
<R1> display clock
<R1> display ntp-service status
<R1> display ntp-service sessions
```

#### 24.7.4 华为 Telemetry 配置简介

下面给出一个静态订阅的示意配置（以 VRP8 支持 Telemetry 的设备为例，具体命令随版本略有差异）：

```text
[R1] telemetry
[R1-telemetry] sensor-group SG1
[R1-telemetry-sensor-group-SG1] sensor-path huawei-ifm:ifm/interfaces/interface
[R1-telemetry] destination-group DG1
[R1-telemetry-destination-group-DG1] ipv4-address 192.168.1.300 port 10001 protocol grpc
[R1-telemetry] subscription SUB1
[R1-telemetry-subscription-SUB1] sensor-group SG1 sample-interval 1000
[R1-telemetry-subscription-SUB1] destination DG1
```

## 第6篇 综合实战

### 第25章 中小企业网络综合组网案例

> 想象一下，你刚入职一家200人的公司，老板把你叫到办公室："小张，咱们新办公楼要重新搞网络，你能不能从头到尾搞定？"你心里一紧—这可是把前面二十四章的功力全部调出来的时刻。 VLAN怎么划？IP怎么分？交换机怎么连？路由怎么走？出口怎么防？服务器怎么发布到外网？别慌。

#### 25.4.1 接入交换机：VLAN 划分与端口加入

先看一台接入交换机 SW-A1（一楼），假设研发部的电脑接在 GE0/0/1，财务部接在 GE0/0/2，上联汇聚的口是 GE0/0/23 和 GE0/0/24。

```text
<Huawei> system-view
[Huawei] sysname SW-A1
[SW-A1] vlan batch 10 20 30 40 50 99
[SW-A1] interface GigabitEthernet0/0/1
[SW-A1-GigabitEthernet0/0/1] port link-type access
[SW-A1-GigabitEthernet0/0/1] port default vlan 10
[SW-A1-GigabitEthernet0/0/1] quit
[SW-A1] interface GigabitEthernet0/0/2
[SW-A1-GigabitEthernet0/0/2] port link-type access
[SW-A1-GigabitEthernet0/0/2] port default vlan 20
[SW-A1-GigabitEthernet0/0/2] quit
```

**逐行解释**

> system-view：从用户视图进入系统视图，这是所有配置的起点。尖括号 &lt;Huawei&gt; 变成方括号 [Huawei]，就是进来了。 sysname SW-A1：给设备起名字叫 SW-A1，方便在多台设备间切换时不迷路。 vlan batch 10 20 30 40 50 99：一次性批量创建这些 VLAN。比一个一个 vlan 10 创建高效得多。 interface GigabitEthernet0/0/1：进入千兆以太网口 GE0/0/1 的接口视图。 port link-type access：把端口设为 Access 模式，这种口只属于一个 VLAN，专门接电脑、打印机这类终端。 port default vlan 10：把这个 Access 口划入 VLAN 10，插在这口上的电脑就属于研发部了。 quit：退回上一级视图。

#### 25.4.2 汇聚交换机：Trunk 与 Eth-Trunk

接入交换机要把各个 VLAN 的数据送到汇聚层，上联口必须用 Trunk 模式—它能同时承载多个VLAN 的帧，并在帧上打 802.1Q 标签（Tag），让对端知道这帧属于哪个 VLAN 。

```text
[SW-A1] interface GigabitEthernet0/0/24
[SW-A1-GigabitEthernet0/0/24] port link-type trunk
[SW-A1-GigabitEthernet0/0/24] port trunk allow-pass vlan 10 20 30 40 50 99
[SW-A1-GigabitEthernet0/0/24] quit
```

两台汇聚交换机之间，我们把两条物理链路绑成 Eth-Trunk，既加带宽又做备份：

```text
[SW-C1] interface Eth-Trunk 1
[SW-C1-Eth-Trunk-1] mode lacp-static
[SW-C1-Eth-Trunk-1] port link-type trunk
[SW-C1-Eth-Trunk-1] port trunk allow-pass vlan 10 20 30 40 50 99
[SW-C1-Eth-Trunk-1] quit
[SW-C1] interface GigabitEthernet0/0/23
[SW-C1-GigabitEthernet0/0/23] eth-trunk 1
[SW-C1] interface GigabitEthernet0/0/24
[SW-C1-GigabitEthernet0/0/24] eth-trunk 1
```

#### 25.4.3 STP 防环：给网络装上"刹车"

华为设备默认开启 STP，我们使用更快的 MSTP（多实例生成树），并手工指定根桥，避免根桥被随机选举到某台接入交换机上（那会导致次优路径）。

```text
[SW-C1] stp enable
[SW-C1] stp mode mstp
[SW-C1] stp instance 0 root primary
[SW-C2] stp enable
[SW-C2] stp mode mstp
[SW-C2] stp instance 0 root secondary
```

#### 25.4.4 端口安全：防止员工"乱接路由器"

需求 N5 要求防止乱接设备。端口安全（Port Security）可以限制一个端口能学习的 MAC 地址数量，甚至绑定指定 MAC，一旦发现异常就关闭端口。

```text
[SW-A1] interface GigabitEthernet0/0/1
[SW-A1-GigabitEthernet0/0/1] port-security enable
[SW-A1-GigabitEthernet0/0/1] port-security max-mac-num 1
[SW-A1-GigabitEthernet0/0/1] port-security protect-action shutdown
[SW-A1-GigabitEthernet0/0/1] port-security mac-address sticky
```

#### 25.4.5 DHCP：让电脑自动获取地址

需求 N4 要求自动分配地址。我们在汇聚核心 SW-C1 上配置 DHCP 服务器，为各 VLAN 分配 IP、网关、DNS 。

```text
[SW-C1] dhcp enable
[SW-C1] ip pool VLAN10
[SW-C1-ip-pool-VLAN10] network 192.168.10.0 mask 255.255.255.0
[SW-C1-ip-pool-VLAN10] gateway-list 192.168.10.1
[SW-C1-ip-pool-VLAN10] dns-list 114.114.114.114 8.8.8.8
[SW-C1-ip-pool-VLAN10] excluded-ip-address 192.168.10.1 192.168.10.9
[SW-C1-ip-pool-VLAN10] lease day 8
[SW-C1-ip-pool-VLAN10] quit
[SW-C1] interface Vlanif10
[SW-C1-Vlanif10] dhcp select global
```

```text
[SW-A1] dhcp enable
[SW-A1] dhcp snooping enable
[SW-A1] interface GigabitEthernet0/0/24
[SW-A1-GigabitEthernet0/0/24] dhcp snooping trusted
```

#### 25.5.1 三层网关：VLANIF 接口

VLAN 之间要通信，需要一个"翻译官"—三层网关。我们在汇聚交换机上为每个 VLAN 创建 VLANIF 接口并配 IP，它就是该 VLAN 内主机的默认网关。

```text
[SW-C1] interface Vlanif10
[SW-C1-Vlanif10] ip address 192.168.10.1 255.255.255.0
[SW-C1-Vlanif10] quit
[SW-C1] interface Vlanif20
[SW-C1-Vlanif20] ip address 192.168.20.1 255.255.255.0
[SW-C1-Vlanif20] quit
[SW-C1] interface Vlanif50
[SW-C1-Vlanif50] ip address 192.168.50.1 255.255.255.0
```

#### 25.5.2 静态+默认路由：把流量交给出门卫

```text
[SW-C1] ip route-static 0.0.0.0 0.0.0.0 192.168.99.2
[SW-C1] ip route-static 192.168.0.0 255.255.0.0 192.168.99.2
```

#### 25.5.3 双出口的路由优先级

两条出口链路要分主备，靠的是路由优先级（Preference）。华为设备把静态路由默认优先级设为60，数值越小越优先。我们给备用链路配一个更大的优先级值，实现"主链断了自动走备链"：

```text
[FW] ip route-static 0.0.0.0 0.0.0.0 202.1.1.1 preference 60
[FW] ip route-static 0.0.0.0 0.0.0.0 211.1.1.1 preference 100
```

#### 25.5.4 OSPF 多区域方案：当网络长大以后

OSPF 的核心价值是"自动收敛"—网络变了，路由器自己算新路，不用人熬夜改配置。而多区域设计则把故障"关进笼子"：一个区域里的链路抖动，不会让全网路由器都重算最短路径。下面是把本项目改成OSPF 多区域的配置示例：汇聚交换机 SW-C1 作为 ABR（区域边界路由器），骨干区域 Area 0 连接出口方向，Area 1 承载研发和财务的网段。

```text
[SW-C1] ospf 1 router-id 1.1.1.1
[SW-C1-ospf-1] area 0
[SW-C1-ospf-1-area-0.0.0.0] network 192.168.99.0 0.0.0.255
[SW-C1-ospf-1-area-0.0.0.0] quit
[SW-C1-ospf-1] area 1
[SW-C1-ospf-1-area-0.0.0.1] network 192.168.10.0 0.0.0.255
[SW-C1-ospf-1-area-0.0.0.1] network 192.168.20.0 0.0.0.255
[SW-C1-ospf-1-area-0.0.0.1] quit
```

#### 25.6.1 安全区域：给网络分区

untrust（非信任区）：连接电信、联通外网，放两个外网口。 dmz（隔离区）：放官网服务器，既不进内网也不直接暴露在外网。

```text
<FW> system-view
[FW] sysname FW
[FW] firewall zone trust
[FW-zone-trust] add interface GigabitEthernet0/0/0
[FW-zone-trust] quit
[FW] firewall zone untrust
[FW-zone-untrust] add interface GigabitEthernet0/0/1
[FW-zone-untrust] add interface GigabitEthernet0/0/2
[FW-zone-untrust] quit
[FW] firewall zone dmz
[FW-zone-dmz] add interface GigabitEthernet0/0/3
[FW-zone-dmz] quit
```

#### 25.6.2 配置接口 IP

```text
[FW] interface GigabitEthernet0/0/0
[FW-GigabitEthernet0/0/0] ip address 192.168.99.2 255.255.255.0
[FW] interface GigabitEthernet0/0/1
[FW-GigabitEthernet0/0/1] ip address 202.1.1.2 255.255.255.0
[FW] interface GigabitEthernet0/0/3
[FW-GigabitEthernet0/0/3] ip address 192.168.50.254 255.255.255.0
```

#### 25.6.3 安全策略：默认拒绝，按需放行

华为防火墙遵循默认拒绝（default deny）原则：区域间流量默认全部丢弃，必须显式写策略放行。这就像小区门禁—不登记的人一律不放行。

```text
[FW] security-policy
[FW-policy-security] rule name trust_to_untrust
[FW-policy-security-rule-trust_to_untrust] source-zone trust
[FW-policy-security-rule-trust_to_untrust] destination-zone untrust
[FW-policy-security-rule-trust_to_untrust] source-address 192.168.0.0 255.255.0.0
[FW-policy-security-rule-trust_to_untrust] action permit
[FW-policy-security-rule-trust_to_untrust] quit
[FW-policy-security] rule name untrust_to_dmz_http
[FW-policy-security-rule-untrust_to_dmz_http] source-zone untrust
[FW-policy-security-rule-untrust_to_dmz_http] destination-zone dmz
[FW-policy-security-rule-untrust_to_dmz_http] destination-address 192.168.50.10 32
[FW-policy-security-rule-untrust_to_dmz_http] destination-port eq 80
[FW-policy-security-rule-untrust_to_dmz_http] service http
[FW-policy-security-rule-untrust_to_dmz_http] action permit
```

#### 25.6.4 NAT：让内网共享上网

内网用的是私网地址（192.168.x.x），私网地址不能在公网上路由。要让全公司200人共享几个公网 IP 上网，就得靠 NAT（网络地址转换）。我们用最省事的 Easy-IP：直接用防火墙外网口的公网 IP 做转换。

```text
[FW] nat-policy
[FW-policy-nat] rule name nat_easyip
[FW-policy-nat-rule-nat_easyip] source-zone trust
[FW-policy-nat-rule-nat_easyip] destination-zone untrust
[FW-policy-nat-rule-nat_easyip] source-address 192.168.0.0 255.255.0.0
[FW-policy-nat-rule-nat_easyip] action source-nat easy-ip
```

#### 25.6.5 NAT Server：把官网服务器"摆到"公网

内网服务器 192.168.50.10 想让外网客户通过公网 IP 202.1.1.10 访问，需要 NAT Server（也叫目的NAT / 端口映射）。它把"访问公网 IP 某端口"的流量，转发到内网服务器的对应端口。

```text
[FW] nat server http_server protocol tcp global 202.1.1.10 80 inside 192.168.50.10 80
```

#### 25.7.1 分层验证：从下往上，逐层确认

第一层，看接口和 VLAN 是否正确：

```text
<SW-A1> display ip interface brief
<SW-A1> display vlan
<SW-A1> display interface GigabitEthernet0/0/1
```

第二层，看链路聚合和生成树：

```text
<SW-C1> display eth-trunk 1
<SW-C1> display stp brief
```

第三层，看路由和邻居：

```text
<SW-C1> display ip routing-table
<FW> display ip routing-table
<FW> display firewall session table
<FW> display nat server
```

#### 25.7.2 连通性测试：从近到远

验证命令准备好了，开始实际测试。顺序同样是从近到远：

```text
<PC> ping 192.168.10.1
<PC> ping 192.168.20.10
<PC> ping 114.114.114.114
<FW> ping -a 202.1.1.10 8.8.8.8
<PC> tracert 8.8.8.8
```

### 第26章 数据中心网络基础

> 如果说园区网（前面章节的办公室网络）像一座普通的居民小区，那数据中心就像一座超大型的"数据工厂"—里面成千上万台服务器日夜不停地运转，支撑着网站的访问、云平台的计算、海量数据的存储。给这样一座工厂设计网络，思路和给办公楼拉网线完全不同：这里的关键词是"不能停、不能堵、虚拟机想搬到哪就搬到哪"。

#### 26.3.3 堆叠配置简介

堆叠配置因机型和版本而异，下面给出典型思路（以 iStack 为例），目的是让你看懂配置逻辑，具体命令以所用机型的官方配置指南为准。

```text
[SW] stack
[SW-stack] stack slot 0 priority 200
[SW-stack] quit
[SW] interface stack-port 0/1
[SW-stack-port0/1] port interface GigabitEthernet0/0/27 enable
[SW-stack-port0/1] port interface GigabitEthernet0/0/28 enable
[SW-stack-port0/1] quit
```

**逐行解释**

> stack：进入堆叠配置视图。 stack slot 0 priority 200：设置槽位 0 的堆叠优先级为 200。优先级越高越容易被选为主交换机 （Master），这里人为让这台当主设备。 interface stack-port 0/1：创建逻辑堆叠端口 stack-port 0/1。 port interface GigabitEthernet0/0/27 enable：把物理口 GE0/0/27 加入堆叠端口，作为堆叠链路。堆叠链路就是成员间"合体"的通道。 port interface GigabitEthernet0/0/28 enable：再加一条物理口做堆叠，形成冗余的堆叠链路。两台设备都配好、接上堆叠线、重启后，它们会选举主备并合并成一台逻辑交换机。之后你登录进去，看到的是 Slot 0、Slot 1 这样的槽位，接口编号变成 GE0/0/1（主设备）和 GE1/0/1（备设备）这种形式。

#### 26.4.5 VXLAN 配置简介

华为 CloudEngine（CE）系列数据中心交换机支持 VXLAN。下面给一个极简的配置片段，让你直观感受 VXLAN 的关键要素（不同版本语法略有差异，以官方文档为准）：

```text
[CE] bridge-domain 10
[CE-bd-10] vxlan vni 5010
[CE-bd-10] quit
[CE] interface Vbdif10
[CE-Vbdif10] ip address 192.168.10.1 255.255.255.0
[CE] interface Nve1
[CE-Nve1] source 1.1.1.1
[CE-Nve1] vni 5010 head-end peer-list 2.2.2.2
```

**逐行解释**

> bridge-domain 10：创建桥域（BD）10。BD 是 VXLAN 里的二层转发实体，可以理解为"VXLAN 版的 VLAN"。 vxlan vni 5010：把 BD 10 绑定到 VNI 5010，即这个二层域对应 VXLAN 网络 5010。 interface Vbdif10：创建 BD 的逻辑三层接口 Vbdif10，相当于 VLANIF，作为该 VXLAN 网络的网关。 ip address 192.168.10.1 ...：给网关配 IP。 interface Nve1：创建 VXLAN 隧道接口 NVE（Network Virtualization Edge）。 source 1.1.1.1：指定本端 VTEP 的 IP 地址（用 Loopback 地址最稳定）。 vni 5010 head-end peer-list 2.2.2.2：为 VNI 5010 指定对端 VTEP 地址 2.2.2.2。封装后的报文就发给这个对端。这就是 VXLAN 隧道的两端。说明：上面是"静态 VXLAN"的手工配置方式，需要手工指定对端 VTEP。大规模云网络里，通常用 EVPN（Ethernet VPN） 作为控制平面，自动发现和分发 VTEP、MAC/IP 信息，免去手工维护 peer-list 的麻烦。EVPN 是进阶内容，此处仅作了解。

### 第27章 网络故障排查方法论

> 凌晨两点，手机铃声响得像警报—"全网断了，客户在投诉！"你从床上弹起来，打开电脑，手心冒汗，脑子里一片空白：先 ping 网关？还是先看日志？还是先把设备重启一下试试？如果你也有过这种"故障一来，思路全乱"的经历，这一章就是为你写的。排障不是玄学，更不是靠运气"重启大法"；它像医生看病，有一套可复用的问诊流程、听诊工具和诊断思路。

#### 27.1.2 四大法宝：分段、分层、对比、替换

这是实战中最高效的方法之一。同一个交换机上，A 端口的用户能上网，B 端口的用户不能，那就把A、B 的配置、状态、指示灯逐项对比：

```text
<Huawei> display interface GigabitEthernet0/0/1  # 好的端口
<Huawei> display interface GigabitEthernet0/0/2  # 坏的端口
```

#### 27.2.2 各层查什么：从网线到应用

```text
<Huawei> display interface GigabitEthernet0/0/1 GigabitEthernet0/0/1
```

> 参考输出：`current state : UP Line protocol current state : UP Description:HUAWEI, AR Series, GigabitEthernet0/0/1 Interface Switch Port, PVID : 1, TPID : 8100(Hex), The Maximum Frame Length is 9216 IP Sending Frames' Format is PKTFMT_ETHNT_2, Hardware address is 00e0-fc12-3456 Last physical up time : 2026-11-`

检查项：MAC 地址表有没有学到对端 MAC、VLAN 划分是否正确、Trunk 是否放行相应 VLAN、STP 是否把端口阻塞了。

```text
<Huawei> display mac-address MAC address table of slot 0:
```

------------------------------------------------------------------------------- MAC Address VLAN/ PEVLAN CEVLAN Port Type LSP/LSR-ID VSI/SI MAC-Tunnel -------------------------------------------------…

```text
<Huawei> display stp brief
```

这是排障的主战场。检查项：IP 地址/掩码是否正确、路由表有没有目标网段的路由、网关是否可达、ACL 有没有拦截。

```text
<Huawei> display ip interface brief
```

> 参考输出：`Interface IP Address/Mask Physical Protocol Vlanif10 192.168.10.254/24 up up Vlanif20 192.168.20.254/24 up up GigabitEthernet0/0/1 10.1.1.1/30 up up NULL0 unassigned up up(s)`

一眼就能看出每个三层接口有没有配 IP、状态是否 UP。unassigned 表示没配地址；down/down 表示接口没起来。

```text
<Huawei> display ip routing-table 192.168.30.0 24
```

> 参考输出：`Route Flags: R - relay, D - download to fib`

检查项：TCP/UDP 端口是否监听、防火墙/安全策略是否放行端口。常用 telnet &lt;IP&gt; &lt;端口&gt; 测试端口连通性：

```text
<Huawei> telnet 192.168.10.1 80 Trying 192.168.10.1 : 80 ... Press CTRL+T to quit
```

#### 27.3.2 看路由表：display ip routing-table

路由表是路由器的"导航地图"。排障时重点看三件事：目标网段在不在、下一跳是谁、优先级/开销是否合理。

```text
<Huawei> display ip routing-table
```

> 参考输出：`Route Flags: R - relay, D - download to fib`

#### 27.3.3 看 MAC 地址表：display mac-address

交换机的"通讯录"，记录 MAC 地址和端口的映射。查二层转发问题、排查环路都靠它：

```text
<Huawei> display mac-address vlan 10
```

#### 27.3.4 看 OSPF 邻居：display ospf peer

OSPF 排障的"金标准"。邻居状态必须达到 Full，否则路由学不到：

```text
<Huawei> display ospf peer
```

#### 27.3.5 看会话表：display session table

这是防火墙上的命令（USG 系列），用于查看状态检测会话表。会话表记录了每一条穿过防火墙的连接，是判断"流量到底过没过防火墙"的关键：

```text
<USG> display session table Session Table Information:
```

#### 27.3.6 ping 与 tracert：最朴素也最强大

ping 基于 ICMP 协议，测试目的地是否可达、往返时延、丢包率：

```text
<Huawei> ping 192.168.1.1
```

tracert（华为 VRP 用 tracert，Windows 下是 tracert，Linux 下是 traceroute）利用 ICMP 超时报文，逐跳显示数据包经过的路径：

```text
<Huawei> tracert 8.8.8.8
```

#### 27.4.1 案例一：PC 拿不到 IP 地址

物理层：看 PC 网口灯亮不亮，交换机接口是否 UP。在 PC 上执行 ipconfig /all，确认是 DHCP 自动获取模式。在 DHCP 服务器上（或网关设备上）查看地址池使用情况：

```text
<Huawei> display ip pool name pool1
```

```text
<Huawei> display dhcp server statistics
```

#### 27.4.2 案例二：VLAN 间不通

确认两台 PC 的 IP、掩码、网关配置正确。检查三层网关（VLANIF 接口）是否存在且 UP：

```text
<Huawei> display ip interface brief | include Vlanif
```

> 参考输出：`Vlanif10 192.168.10.254/24 up up Vlanif20 192.168.20.254/24 up up`

检查路由表有没有对方网段：

```text
<Huawei> display ip routing-table 192.168.20.0 24
```

检查 Trunk 是否放行相关 VLAN：

```text
<Huawei> display port vlan  # 放行 VLAN 10、20
```

> 参考输出：`Port Link Type PVID Trunk VLAN List ------------------------------------------------- GE0/0/1 trunk 1 1-10 20`

#### 27.4.3 案例三：OSPF 邻居起不来

检查物理接口 UP/UP，直连 ping 是否通。检查 OSPF 进程、Area、network 宣告是否正确：

```text
<Huawei> display current-configuration | section ospf ospf 1 router-id 1.1.1.1
```

```text
<Huawei> display ospf peer
<Huawei> display ospf error  # 查看 OSPF 错误计数，定位 handshake 失败原因
```

如果卡在 ExStart/Exchange，重点查 MTU：

```text
<Huawei> display interface GigabitEthernet0/0/1 | include MTU
```

#### 27.4.4 案例四：NAT 不生效

确认默认路由指向运营商：

```text
<Huawei> display ip routing-table 0.0.0.0 0.0.0.0/0 Static 60 0 RD 202.1.1.1 GigabitEthernet0/0/1
```

检查 NAT 配置（以路由器 Easy-IP 为例）：

```text
<Huawei> display current-configuration | section acl acl number 3000
```

```text
<Huawei> display nat session
```

如果是防火墙，查看会话表和 NAT 策略：

```text
<USG> display session table
<USG> display nat-policy rule all
```

#### 27.4.5 案例五：环路风暴

查看交换机 CPU 占用：

```text
<Huawei> display cpu-usage CPU Usage: 95%  # 异常高
```

查看 MAC 地址表，寻找"漂移"的 MAC—同一个 MAC 在不同端口间反复出现：

```text
<Huawei> display mac-address | include 00e0-fc12-3456 00e0-fc12-3456 10 - - GE0/0/1 dynamic 00e0-fc12-3456 10 - - GE0/0/2 dynamic  # 同一 MAC 出现在两个端口，典型的环路
```

查看接口错包/广播包计数是否暴涨：

```text
<Huawei> display interface GigabitEthernet0/0/1 | include broadcast
```

检查 STP 状态，看是否有端口该阻塞却没阻塞：

```text
<Huawei> display stp brief
```

#### 27.5.1 抓包：给网络做"胃镜"

方式二：端口镜像（Observing Port）。把交换机某个端口的流量"复制"一份到接了抓包电脑的观察端口：

```text
<Huawei> system-view
[Huawei] observe-port 1 interface GigabitEthernet0/0/24  # 指定观察口，接抓包电脑
[Huawei] interface GigabitEthernet0/0/1  # 进入被观察口（业务口）
[Huawei-GigabitEthernet0/0/1] port-mirroring to observe-port 1 both
[Huawei-GigabitEthernet0/0/1] quit
```

**逐行解释**

> observe-port 1 interface GigabitEthernet0/0/24：创建一个观察组 1，把 GE0/0/24 指定为观察端口，抓包电脑插在这里。 port-mirroring to observe-port 1 both：把本端口（GE0/0/1）的进出（both）流量都复制到观察口。之后在接在 GE0/0/24 的电脑上开 Wireshark，就能看到 GE0/0/1 的所有流量。方式三：设备内置抓包。部分华为设备支持 capture-packet 命令直接在设备上抓包并输出到终端，适合没有外接抓包电脑的场合。抓到包后，重点看什么？以 DHCP 故障为例，在 Wireshark 里过滤 bootp 或 dhcp，看四个报文是否齐全： Discover（客户端广播找服务器） → Offer（服务器提供地址） → Request（客户端请求） → Ack（服务器确认） 如果只有 Discover 没有 Offer，问题在服务器或中间链路；如果有 Offer 但客户端不用，可能是客户端配置问题。抓包分析要"由上到下"看：先看以太网帧头（MAC、VLAN 标签对不对），再看 IP 头（源/目的地址、 TTL），再看传输层（TCP/UDP 端口、标志位），最后看应用层内容。这和 OSI 分层排障的思路完全一致。

#### 27.5.2 日志与告警：设备的"黑匣子"

设备会把它认为"重要"的事件记录到日志缓冲区（logbuffer）和告警缓冲区（trapbuffer）。这是故障发生时的"第一现场"，很多时候能直接告诉你答案。

```text
<Huawei> display logbuffer Logging buffer configuration and contents:
```

```text
<Huawei> display trapbuffer  # 查看告警缓冲区
<Huawei> display alarm  # 查看当前活动告警
```

### 第28章 eNSP模拟器：把实验台装进电脑

> 学网络最怕什么？不是命令记不住，而是"没设备练"。真机一台路由器几千上万，交换机、防火墙配齐能买一辆小汽车；就算公司有设备，你也未必有权限随便插拔、反复 reset—万一把生产环境搞断了，后果很"精彩"。有没有办法在家里的笔记本上搭一个"网络实验室"，想怎么折腾就怎么折腾，配错了大不了删掉重来？答案是肯定的：华为 eNSP 模拟器。它能让你在电脑上"捏"出路由器、交换机、防火墙、PC，连线、启动、敲命令、抓包，和真机几乎一模一样。

#### 28.4 第一个实验：两台 PC 加一台交换机，互 ping 通

PC&gt;ping 192.168.1.20 Ping 192.168.1.20: 32 data bytes, Press Ctrl_C to break From 192.168.1.20: bytes=32 seq=1 ttl=128 time=1 ms From 192.168.1.20: bytes=32 seq=2 ttl=128 time=1 ms--- 192.168.1.20 pin…

```text
<Huawei> display mac-address MAC Address VLAN/VSI Port Type 00e0-fc12-3456 1 GE0/0/1 dynamic  # 学到 PC1 的 MAC 5489-98ab-cdef 1 GE0/0/2 dynamic # 学到 PC2 的 MAC
```

#### 28.5.1 实验二：静态路由让跨网段互通

```text
<AR1> ping -a 12.1.1.1 23.1.1.3
```

```text
<AR1> display ip routing-table protocol static 23.1.1.0/24 Static 60 0 RD 12.1.1.2 GigabitEthernet0/0/0
```

**逐行解释**

> ip address 12.1.1.1 255.255.255.0：给接口配 IP 和掩码，相当于给路由器"家门牌"。 ip route-static 23.1.1.0 255.255.255.0 12.1.1.2：添加一条静态路由—"想去 23.1.1.0/24，请把包交给下一跳 12.1.1.2（AR2）"。AR2 两边都是直连网段，不用配静态路由。验证：在 AR1 上 ping AR3：

#### 28.5.2 实验三：VLAN 与 VLANIF 实现三层互通

```text
<Huawei> system-view
[Huawei] sysname S1
[S1] vlan batch 10 20  # 一次创建 VLAN 10 和 20
[S1] interface GigabitEthernet0/0/1
[S1-GigabitEthernet0/0/1] port link-type access
[S1-GigabitEthernet0/0/1] port default vlan 10  # 把 GE0/0/1 划入 VLAN 10
[S1-GigabitEthernet0/0/1] quit
[S1] interface GigabitEthernet0/0/2
[S1-GigabitEthernet0/0/2] port link-type access
[S1-GigabitEthernet0/0/2] port default vlan 20  # 把 GE0/0/2 划入 VLAN 20
[S1-GigabitEthernet0/0/2] quit
[S1] interface Vlanif 10  # 创建 VLAN 10 的三层逻辑接口
[S1-Vlanif10] ip address 192.168.10.254 255.255.255.0
[S1-Vlanif10] quit
[S1] interface Vlanif 20  # 创建 VLAN 20 的三层逻辑接口
[S1-Vlanif20] ip address 192.168.20.254 255.255.255.0
[S1-Vlanif20] quit
```

**逐行解释**

> vlan batch 10 20：批量创建 VLAN 10 和 20（batch 表示批量，省得一个一个建）。 port link-type access：把接口设为接入模式—只连接终端、只属于一个 VLAN 。 port default vlan 10：把该接口划入 VLAN 10。 interface Vlanif 10：创建 VLAN 10 的逻辑三层接口，并配 IP 作为该 VLAN 内 PC 的网关。交换机由此获得"路由"能力，实现 VLAN 间互通。验证：PC1 的网关填 192.168.10.254，PC2 的网关填 192.168.20.254，然后互相 ping。再用 display ip interface brief 确认两个 VLANIF 都是 up/up。

#### 28.5.3 实验四：防火墙安全策略与 NAT

配置（以 eNSP 中 USG5500 的经典 policy interzone 语法为例）：

```text
<USG> system-view
[USG] interface GigabitEthernet0/0/0
[USG-GigabitEthernet0/0/0] ip address 192.168.1.254 255.255.255.0
[USG-GigabitEthernet0/0/0] quit
[USG] interface GigabitEthernet0/0/1
[USG-GigabitEthernet0/0/1] ip address 202.1.1.1 255.255.255.0
[USG-GigabitEthernet0/0/1] quit
[USG] firewall zone trust
[USG-zone-trust] add interface GigabitEthernet0/0/0
[USG-zone-trust] quit
[USG] firewall zone untrust
[USG-zone-untrust] add interface GigabitEthernet0/0/1
[USG-zone-untrust] quit
[USG] policy interzone trust untrust outbound  # 配置从 trust 到 untrust 的安全策略
[USG-policy-interzone-trust-untrust-outbound] policy 1
[USG-policy-interzone-trust-untrust-outbound-1] policy source 192.168.1.0 0.0.0.255
[USG-policy-interzone-trust-untrust-outbound-1] action permit
[USG-policy-interzone-trust-untrust-outbound-1] quit
[USG] nat-policy interzone trust untrust outbound  # 配置源 NAT（Easy-IP）
[USG-nat-policy-interzone-trust-untrust-outbound] policy 1
[USG-nat-policy-interzone-trust-untrust-outbound-1] action source-nat
[USG-nat-policy-interzone-trust-untrust-outbound-1] easy-ip GigabitEthernet0/0/1
```

```text
<USG> display session table icmp VPN:public --> public 192.168.1.10:1 --> 202.1.1.2:2048
```

**逐行解释**

> firewall zone trust / add interface ...：把接口加入安全区域。防火墙靠"区域"而不是接口来判断流量方向—trust（信任）通常接内网，untrust（非信任）接外网。 policy interzone trust untrust outbound：定义从 trust 到 untrust 方向的安全策略。默认防火墙拒绝跨区流量，必须显式 permit 才能放行。 policy source 192.168.1.0 0.0.0.255 + action permit：允许内网网段访问外网。 nat-policy ... easy-ip：把内网私有地址转换成防火墙外网口（GE0/0/1）的地址出网，这就是 Easy-IP 。验证：PC1 ping 外网 PC，然后在防火墙上查看会话表：

## 第7篇 详细案例实战篇

### 第29章 案例：10人小公司网络从零搭建

> 周六上午九点，你接到大学同学老周的电话："我刚从大厂出来创业，租了间八十平的办公室，十来个人，明天就要搬进去。网线拉好了，可网络一点没有，你能不能过来给搭一下？要求不多

#### 29.3.1 接入交换机 SW1 的完整配置

第一步，创建 VLAN 并把办公 PC 的端口划入 VLAN 10。我们以 GE0/0/1 为例，其余 GE0/0/2 到GE0/0/8 照此办理。

```text
<Huawei> system-view
[Huawei] sysname SW1
[SW1] vlan batch 10 20 30
[SW1] interface GigabitEthernet0/0/1
[SW1-GigabitEthernet0/0/1] port link-type access
[SW1-GigabitEthernet0/0/1] port default vlan 10
[SW1-GigabitEthernet0/0/1] quit
```

```text
[SW1] interface GigabitEthernet0/0/9
[SW1-GigabitEthernet0/0/9] port link-type access
[SW1-GigabitEthernet0/0/9] port default vlan 30
[SW1-GigabitEthernet0/0/9] quit
[SW1] interface GigabitEthernet0/0/11
[SW1-GigabitEthernet0/0/11] port link-type access
[SW1-GigabitEthernet0/0/11] port default vlan 20
[SW1-GigabitEthernet0/0/11] quit
```

```text
[SW1] interface GigabitEthernet0/0/24
[SW1-GigabitEthernet0/0/24] port link-type trunk
[SW1-GigabitEthernet0/0/24] port trunk allow-pass vlan 10 20 30
[SW1-GigabitEthernet0/0/24] quit
```

第四步，给办公口加端口安全，防止员工私接小交换机或小路由器。端口安全（Port Security）限制一个端口能学习的 MAC 地址数量，违规就关闭端口。

```text
[SW1] interface GigabitEthernet0/0/1
[SW1-GigabitEthernet0/0/1] port-security enable
[SW1-GigabitEthernet0/0/1] port-security max-mac-num 1
[SW1-GigabitEthernet0/0/1] port-security protect-action shutdown
[SW1-GigabitEthernet0/0/1] port-security mac-address sticky
[SW1-GigabitEthernet0/0/1] quit
```

第五步，开启 STP 并把接终端的口设为边缘端口，加快终端上线速度。STP（生成树协议）负责在有多条二层路径时拆环，防止广播风暴。

```text
[SW1] stp enable
[SW1] stp mode rstp
[SW1] interface GigabitEthernet0/0/1
[SW1-GigabitEthernet0/0/1] stp edged-port enable
[SW1-GigabitEthernet0/0/1] quit
```

**逐行解释**

> system-view：从用户视图（尖括号 &lt;Huawei&gt;）进入系统视图（方括号 [Huawei]），这是所有配置的起点。就像进自家门要先开门一样。 sysname SW1：给设备起名叫 SW1。多台设备调试时，名字是防止"配错机器"的第一道保险。 vlan batch 10 20 30：一次性批量创建三个 VLAN。比逐个 vlan 10、vlan 20 高效得多，也不会漏。 interface GigabitEthernet0/0/1：进入千兆以太网口 GE0/0/1 的接口视图，接下来的配置只针对这个口生效。 port link-type access：把端口设为 Access 模式。这种口只属于一个 VLAN，专门接电脑、打印机这类不"认识" VLAN 标签的终端。 port default vlan 10：把这个 Access 口划入 VLAN 10，插在这口上的电脑就成了"办公网的人"。 quit：退回上一级视图。华为 VRP 用 quit 逐层退出，用 return 可直接回用户视图。第二步，把打印机和服务器划入 VLAN 30，把访客口划入 VLAN 20。逐行拆解： interface GigabitEthernet0/0/9 ~ port default vlan 30：把 9 口设为 Access 并划入 VLAN 30，接网络打印机。10 口接服务器同理（此处省略，照抄即可）。 interface GigabitEthernet0/0/11 ~ port default vlan 20：把 11 口设为 Access 并划入 VLAN 20，供访客使用。12 口若有无线 AP，同样划入 VLAN 20。这里体现了一个原则：谁接终端，谁就用 Access 口；VLAN 的"标签"只在交换机之间传递时才有意义。第三步，配置上联口 GE0/0/24 为 Trunk。Trunk 口能同时承载多个 VLAN 的帧，并在帧上打 802.1Q 标签，让对端 R1 知道这帧属于哪个 VLAN 。这是单臂路由能工作的前提。逐行拆解： port link-type trunk：把 24 口设为 Trunk 模式。它和 Access 是两种最基本的端口链路类型，一个是"单频道"，一个是"多频道"。 port trunk allow-pass vlan 10 20 30：只允许这三个 VLAN 的帧通过 Trunk。华为设备 Trunk 默认只放行 VLAN 1，所以必须手工放行所有业务 VLAN。这一步忘了配，是新手最常见的"全网卡不通"事故之一。逐行拆解： port-security enable：在接口上启用端口安全功能，总开关。 port-security max-mac-num 1：该端口最多只允许学习 1 个 MAC 地址。员工如果私接一个五口小交换机带三台机器，第三个 MAC 进来就会触发违规。 port-security protect-action shutdown：违规时直接把端口 shutdown（关闭）。也可选 restrict （丢弃并告警，端口不关）。 port-security mac-address sticky：开启 sticky MAC，把首次学到的合法 MAC 地址"粘"下来作为绑定，形成半自动绑定，省去手工逐条录入的麻烦。逐行拆解： stp enable：全局开启 STP 功能。华为交换机默认已开启，显式配置一遍是良好习惯。 stp mode rstp：设为快速生成树模式（RSTP），收敛比传统 STP 快得多，终端即插即用体验更好。只对"接终端且确定不会形成环路"的口设边缘端口；上联口 GE0/0/24 绝不能设，否则环路时无法阻塞。一步可选，但值得知道。

#### 29.3.2 出口路由器 R1 的完整配置（网关 + DHCP + 默认路由）

第一步，创建子接口并封装 802.1Q。以 VLAN 10 为例。

```text
<Huawei> system-view
[Huawei] sysname R1
[R1] interface GigabitEthernet0/0/0.10
[R1-GigabitEthernet0/0/0.10] dot1q termination vid 10
[R1-GigabitEthernet0/0/0.10] ip address 192.168.10.1 255.255.255.0
[R1-GigabitEthernet0/0/0.10] arp broadcast enable
[R1-GigabitEthernet0/0/0.10] dhcp select global
```

```text
[R1] interface GigabitEthernet0/0/0.20
[R1-GigabitEthernet0/0/0.20] dot1q termination vid 20
[R1-GigabitEthernet0/0/0.20] ip address 192.168.20.1 255.255.255.0
[R1-GigabitEthernet0/0/0.20] arp broadcast enable
[R1-GigabitEthernet0/0/0.20] dhcp select global
[R1] interface GigabitEthernet0/0/0.30
[R1-GigabitEthernet0/0/0.30] dot1q termination vid 30
[R1-GigabitEthernet0/0/0.30] ip address 192.168.30.1 255.255.255.0
[R1-GigabitEthernet0/0/0.30] arp broadcast enable
```

```text
[R1] dhcp enable
[R1] ip pool VLAN10
[R1-ip-pool-VLAN10] network 192.168.10.0 mask 255.255.255.0
[R1-ip-pool-VLAN10] gateway-list 192.168.10.1
[R1-ip-pool-VLAN10] dns-list 114.114.114.114 8.8.8.8
[R1-ip-pool-VLAN10] excluded-ip-address 192.168.10.1 192.168.10.9
[R1-ip-pool-VLAN10] lease day 8
```

```text
[R1] ip pool VLAN20
[R1-ip-pool-VLAN20] network 192.168.20.0 mask 255.255.255.0
[R1-ip-pool-VLAN20] gateway-list 192.168.20.1
[R1-ip-pool-VLAN20] dns-list 114.114.114.114
[R1-ip-pool-VLAN20] excluded-ip-address 192.168.20.1 192.168.20.9
[R1-ip-pool-VLAN20] lease day 1
```

第五步，配置 R1 到 USG 的互联接口和默认路由。这是让内网流量"出门"的关键一步。

```text
[R1] interface GigabitEthernet0/0/1
[R1-GigabitEthernet0/0/1] ip address 192.168.100.1 255.255.255.252
[R1-GigabitEthernet0/0/1] quit
[R1] ip route-static 0.0.0.0 0.0.0.0 192.168.100.2
```

```text
[R1] acl 3000
[R1-acl-adv-3000] rule 5 deny ip source 192.168.20.0 0.0.0.255 destination 192.168.10.0 0.0.0.255
[R1-acl-adv-3000] rule 10 deny ip source 192.168.20.0 0.0.0.255 destination 192.168.30.0 0.0.0.255
[R1-acl-adv-3000] rule 15 permit ip source 192.168.20.0 0.0.0.255
[R1-acl-adv-3000] quit
[R1] interface GigabitEthernet0/0/0.20
[R1-GigabitEthernet0/0/0.20] traffic-filter inbound acl 3000
```

**逐行解释**

> interface GigabitEthernet0/0/0.10：创建子接口 GE0/0/0.10。点后面的 .10 是子接口号，通常和 VLAN ID 取一样的值方便记忆。 dot1q termination vid 10：让这个子接口终结（termination）VLAN 10 的 802.1Q 标签—收到带 VLAN 10 标签的帧就剥掉标签交给三层处理，发出的帧则打上 VLAN 10 标签。这是单臂路由的核心命令。 ip address 192.168.10.1 255.255.255.0：给子接口配 IP，它就是 VLAN 10 里所有电脑的默认网关，地址与规划表一致。 arp broadcast enable：华为路由器子接口默认不转发 ARP 广播，必须开启这条，否则 PC 的 ARP 请求到不了网关，出现"有地址但 ping 不通网关"的怪现象。这是新手最容易漏的一条。 dhcp select global：让该接口使用全局地址池给用户分配地址（地址池下面创建）。第二步，如法炮制 VLAN 20 和 VLAN 30 的子接口。VLAN 30 是服务器/打印机，用静态地址，不需要 dhcp select global，但网关子接口照样要建。逐行拆解： .20 子接口对应 VLAN 20 访客网，网关 192.168.20.1，同样要 arp broadcast enable 和 dhcp select global。 .30 子接口对应 VLAN 30 服务器网，网关 192.168.30.1。注意这里没有 dhcp select global，因为打印机和服务器用静态地址，不需要 DHCP 下发。三个子接口共用同一个物理口 GE0/0/0，靠 VLAN 标签区分—这就是"单臂路由"名字的由来：一根胳膊（一个物理接口）扛下所有 VLAN 的网关。第三步，配置 DHCP 全局地址池。先开启 DHCP 总开关，再为 VLAN 10 建地址池。逐行拆解： dhcp enable：全局开启 DHCP 功能。这是所有 DHCP 配置的总开关，不开它后面全白配。 ip pool VLAN10：创建一个名为 VLAN10 的地址池。名字最好和 VLAN 对应，排障时一眼能认出来。 network 192.168.10.0 mask 255.255.255.0：定义可分配的网段，和规划表一致。 gateway-list 192.168.10.1：下发的默认网关，正是子接口 GE0/0/0.10 的地址。这里必须与网关一致，否则电脑拿到错误网关出不了网段。 dns-list 114.114.114.114 8.8.8.8：下发 DNS 服务器地址，让员工能解析域名（不然只能 IP 上网）。 excluded-ip-address 192.168.10.1 192.168.10.9：排除这段地址不参与分配，留给网关和将来可能的静态设备。 lease day 8：租期 8 天，到期前客户端自动续租。小网终端变动少，租期长一点减少 DHCP 报文开销。第四步，为 VLAN 20 访客网建地址池。访客流动性大，租期设短一点更合理。逐行拆解： ip pool VLAN20：创建访客地址池。 gateway-list 192.168.20.1：网关指向 VLAN 20 的子接口地址，与办公网严格分开。 lease day 1：访客租期只有 1 天。访客明天就走了，短租期能让地址快速回收，避免被访客长期占用。逐行拆解： interface GigabitEthernet0/0/1：进入连接 USG 的物理口。逐行拆解：位任意，等价 /24 。 rule 10：同样禁止访客访问服务器/打印机网。

#### 29.3.3 USG 防火墙的完整配置（安全区域 + 安全策略 + Easy-IP NAT）

第一步，配置接口 IP 并加入安全区域。

```text
<USG> system-view
[USG] sysname USG
[USG] interface GigabitEthernet0/0/0
[USG-GigabitEthernet0/0/0] ip address 192.168.100.2 255.255.255.252
[USG-GigabitEthernet0/0/0] quit
[USG] interface GigabitEthernet0/0/1
[USG-GigabitEthernet0/0/1] ip address 200.1.1.2 255.255.255.0
[USG-GigabitEthernet0/0/1] quit
[USG] firewall zone trust
[USG-zone-trust] add interface GigabitEthernet0/0/0
[USG-zone-trust] quit
[USG] firewall zone untrust
[USG-zone-untrust] add interface GigabitEthernet0/0/1
[USG-zone-untrust] quit
```

```text
[USG] security-policy
[USG-policy-security] rule name trust_to_untrust
[USG-policy-security-rule-trust_to_untrust] source-zone trust
[USG-policy-security-rule-trust_to_untrust] destination-zone untrust
[USG-policy-security-rule-trust_to_untrust] source-address 192.168.10.0 255.255.255.0
[USG-policy-security-rule-trust_to_untrust] source-address 192.168.20.0 255.255.255.0
[USG-policy-security-rule-trust_to_untrust] source-address 192.168.30.0 255.255.255.0
[USG-policy-security-rule-trust_to_untrust] action permit
```

```text
[USG] nat-policy
[USG-policy-nat] rule name nat_easyip
[USG-policy-nat-rule-nat_easyip] source-zone trust
[USG-policy-nat-rule-nat_easyip] destination-zone untrust
[USG-policy-nat-rule-nat_easyip] source-address 192.168.0.0 255.255.0.0
[USG-policy-nat-rule-nat_easyip] action source-nat easy-ip
```

第四步，配置 USG 的回程路由和默认路由。USG 必须知道"回内网的三个网段该怎么走"，否则回包会丢。

```text
[USG] ip route-static 192.168.10.0 255.255.255.0 192.168.100.1
[USG] ip route-static 192.168.20.0 255.255.255.0 192.168.100.1
[USG] ip route-static 192.168.30.0 255.255.255.0 192.168.100.1
[USG] ip route-static 0.0.0.0 0.0.0.0 200.1.1.1
```

**逐行解释**

> sysname USG：给防火墙起名。 ip address 192.168.100.2 255.255.255.252：内网口 GE0/0/0 地址，与 R1 的 .1 配对，同处 192.168.100.0/30 网段。 ip address 200.1.1.2 255.255.255.0：外网口 GE0/0/1 配运营商给的公网地址（这里用 200.1.1.2 做示例）。 firewall zone trust：进入信任区视图。华为防火墙预定义 trust、untrust、dmz、local 四个区域，local 代表设备自身。 add interface GigabitEthernet0/0/0：把内网口加入 trust 区。一个接口只能属于一个区域。 firewall zone untrust + add interface GigabitEthernet0/0/1：把外网口加入非信任区。区域划分的意义：跨区域流量才受安全策略检查；同区域内默认放行。我们把内网和外网分到两个区，中间就有了一道"门禁"。第二步，写安全策略，允许内网访问外网。逐行拆解： security-policy：进入安全策略视图。华为 USG 用安全策略（security policy）统一管控，取代了老版本繁琐的 packet filter 。 rule name trust_to_untrust：创建一条名为 trust_to_untrust 的策略，名字要有含义，方便排障。 source-zone trust / destination-zone untrust：定义流量方向—从信任区到非信任区，即内网出外网。 source-address ...：连续三行列出三个内网网段。注意这里是子网掩码（255.255.255.0），和前面 ACL 的反掩码不同，别写混了。 action permit：动作是允许。没有这条策略，内网一台机器都上不了外网。默认拒绝原则：没有写任何"untrust→trust"的策略，所以外网主动访问内网一律被拒—正好符合安全需求。第三步，配置 Easy-IP NAT，让十个人共享一个公网 IP。逐行拆解： nat-policy：进入 NAT 策略视图。 source-zone trust / destination-zone untrust：只对内网出外网的流量做源 NAT。 source-address 192.168.0.0 255.255.0.0：用一条大网段涵盖 192.168.10/20/30 三个 VLAN，简化配置。 action source-nat easy-ip：Easy-IP 是最省事的源 NAT 方式—直接用防火墙出接口的公网 IP （200.1.1.2）做转换，靠不同端口号区分不同内网主机的会话，这就是 NAPT（端口复用） 。因为老周只有一个公网 IP，Easy-IP 是唯一合适的选择。逐行拆解：前三条：到三个内网网段的静态路由，下一跳都是 R1 的互联地址 192.168.100.1。没有这三条，外网回包到了 USG 不知道往哪送，会被丢弃—这是"能 ping 出去但回不来"的典型根因。 ip route-static 0.0.0.0 0.0.0.0 200.1.1.1：USG 自己的默认路由，指向运营商网关 200.1.1.1，把去互联网的包送出去。路由是"双向"的：R1 有默认路由指向 USG，USG 有回程路由指向 R1，两者配对才构成完整通路。

#### 29.4.1 逐项验证命令与预期输出

第一层，验证 SW1 的 VLAN 与端口状态。先在 SW1 上看 VLAN 是否创建、端口是否划对。

```text
<SW1> display vlan
<SW1> display interface brief
```

第二层，验证 R1 的子接口与路由。

```text
<R1> display ip interface brief
<R1> display ip routing-table
```

第三层，验证 DHCP 地址池。

```text
<R1> display ip pool name VLAN10
```

第四层，验证 USG 的安全策略、NAT 与会话表。

```text
<USG> display zone
<USG> display security-policy rule all
<USG> display nat-policy rule all
<USG> display firewall session table
```

#### 29.4.2 端到端业务测试

验证命令看完"设备觉得自己对"，还要做端到端测试看"业务真的对"。测试顺序同样是从近到远，每一步都对应一个明确的目的。

```text
<PC-办公> ping 192.168.10.1
<PC-办公> ping 192.168.30.10
<PC-办公> ping 114.114.114.114
<PC-办公> ping www.baidu.com
<PC-办公> tracert 8.8.8.8
<PC-访客> ping 192.168.10.5
<PC-访客> ping 114.114.114.114
```

#### 29.5.1 故障一：办公 PC 拿不到 IP 地址

排查步骤。我们按从终端到设备的顺序查。第一步，在 PC 上确认是不是 DHCP 模式；第二步，在 R1 上看地址池有没有被分配出去；第三步，看子接口是否配了 dhcp select global；第四步，看 SW1 的Trunk 是否放行 VLAN 10。

```text
<PC-办公> ipconfig /all
<R1> display ip pool name VLAN10
<R1> display current-configuration interface GigabitEthernet0/0/0.10
<SW1> display vlan
```

```text
[R1] interface GigabitEthernet0/0/0.10
[R1-GigabitEthernet0/0/0.10] dhcp select global
[R1-GigabitEthernet0/0/0.10] return
<PC-办公> ipconfig /renew
```

**逐行解释**

> 进入子接口视图，补上 dhcp select global。 return 直接退回用户视图，省得一层层 quit。在 PC 上执行 ipconfig /renew 重新发起 DHCP 请求；立刻能看到拿到 192.168.10.x 地址。复盘。这类故障排查的钥匙是"看 Used 计数"：Used : 0 指向服务端没回应，要查 DHCP 配置和接口绑定；Used 有值但 PC 还是 169.254，则要查中间链路（Trunk、VLAN 归属）。顺着计数走，比瞎猜快十倍。

#### 29.5.2 故障二：内网能互通，但上不了外网

排查步骤。内网互通说明二层、三层网关都正常，问题一定在出口方向。我们按"R1 默认路由 → USG 安全策略 → NAT → USG 回程路由"的顺序查。

```text
<PC-办公> ping 192.168.30.10
<PC-办公> ping 114.114.114.114
<R1> display ip routing-table 0.0.0.0
<USG> display security-policy rule all
<USG> display nat-policy rule all
<USG> display firewall session table
```

```text
[USG] security-policy
[USG-policy-security] rule name trust_to_untrust
[USG-policy-security-rule-trust_to_untrust] source-zone trust
[USG-policy-security-rule-trust_to_untrust] destination-zone untrust
[USG-policy-security-rule-trust_to_untrust] source-address 192.168.0.0 255.255.0.0
[USG-policy-security-rule-trust_to_untrust] action permit
[USG-policy-security-rule-trust_to_untrust] quit
<USG> display security-policy rule all
```

**逐行解释**

> 重新进入安全策略视图，补全 source-zone trust、destination-zone untrust 和 source-address。关键在 action permit：没有这一行，策略就是不完整的。最后再 display security-policy rule all 确认策略存在且动作为 permit，并用 display firewall session table 看有没有会话生成。复盘。记住一个排查口诀："内网通、外网断，先查安全策略再查 NAT"。因为内网通说明网关和路由没问题，外网断的锅基本在出口设备上；而防火墙的默认拒绝特性让它成为最可能的"嫌疑犯"。把这个顺序刻进脑子，能省下大量弯路。故障二还揭示了另一个排障思维：用"通"与"不通"的边界来划追责任范围。内网通、外网不通，说明问题一定在"内网和外网之间"的设备上；如果只是某台 PC 不通，问题一定在那台 PC 到交换机这一段。把故障现象先做"边界切割"，能把排查范围从"全网"缩小到"一台设备、一条链路、一条策略"。这种思维比记住某条具体命令更重要，因为设备会换、版本会变，而分层切割的方法永远有效。下次遇到陌生故障，先别急着敲命令，在纸上画一条线：线的左边是通的，右边是不通的—问题就在那条线上。

#### 29.5.3 故障三：访客居然能访问办公电脑

排查步骤。访客能进办公网，说明隔离 ACL 没生效。我们查三处：ACL 规则本身、ACL 应用位置、访客网段是否真的进了 VLAN 20。

```text
<SW1> display vlan
<R1> display acl 3000
<R1> display current-configuration interface GigabitEthernet0/0/0.20
<PC-访客> ping 192.168.10.5
```

```text
[R1] interface GigabitEthernet0/0/0.20
[R1-GigabitEthernet0/0/0.20] traffic-filter inbound acl 3000
[R1-GigabitEthernet0/0/0.20] quit
```

```text
<PC-访客> ping 192.168.10.5
<PC-访客> ping 114.114.114.114
```

**逐行解释**

> 进入访客子接口，补上 traffic-filter inbound acl 3000，把 ACL 应用到入方向。再测：访客 ping 办公电脑应该"Request timed out"（不通），ping 外网 IP 应该通—因为 ACL 的 rule 15 放行访客访问其他所有地方。如果补上后访客连外网也不通了，说明 rule 15 漏配或顺序错了（华为 ACL 按规则编号从小到大匹配，一旦命中就停止），要检查 rule 15 是否存在且编号大于 deny 规则。复盘。ACL 类故障的统一排查法是"两看"：一看规则对不对，二看应用到哪儿。规则写得再漂亮，没应用到接口就是废纸；应用错方向（该 inbound 写成 outbound）也会事与愿违。养成 display current configuration interface 的习惯，一眼就能看出接口上到底挂了什么策略。这三个故障还透露出一个共同规律：配置遗漏比配置错误更常见。写错一条命令，设备通常会报错或功能明显异常，很容易发现；漏写一条命令，设备什么反应都没有，配置看起来"干干净净"，问题却实实在在存在。所以配完每一台设备，务必用 display current-configuration 把配置从头到尾读一遍，重点核对那些"不起眼但关键"的行：arp broadcast enable、dhcp select global、action permit、traffic-filter。我习惯把这四行叫做"小网四大关键行"，每次配完都专门找它们，十年来没失过手。这四个"关键行"还提示了一个学习方法：华为命令虽然成千上万，但真正决定网络能不能通的，往往就是那么几十条核心命令。把它们在脑子里排成一张清单，配置时逐条对照，比死记硬背整本手册有效得多。本书反复强调"逐行拆解"，目的正是帮你把这几十条命令的真正含义搞清楚，而不是只记住一串字符。等哪天你离开教程也能独立把一个小网配出来，这些命令才真正长在你手里。

### 第30章 案例：200人企业VLAN隔离与互通

> 周一早上八点半，你刚坐下，手机就响了。电话那头是恒远制造的信息部王经理，语气里透着疲惫："我们新厂区搬进去三个月了，网络一直凑合用，现在实在扛不住了—财务说他们的报表能被研发随便看到，生产部昨天整条线断网两小时，访客连上 WiFi 居然能扫到车间服务器。老板下了死命令，这个月必须整改。你说怎么办？"你一边听一边在纸上画：两百人、五个部门、既要隔离又要互通、不能影响生产、预算还得报批。

#### 30.3.1 接入交换机 SW-A1 与 SW-A2 的完整配置

第一步，创建 VLAN 并把行政部端口划入 VLAN 10。

```text
<Huawei> system-view
[Huawei] sysname SW-A1
[SW-A1] vlan batch 10 20 30 40 50 99
[SW-A1] interface GigabitEthernet0/0/1
[SW-A1-GigabitEthernet0/0/1] port link-type access
[SW-A1-GigabitEthernet0/0/1] port default vlan 10
[SW-A1-GigabitEthernet0/0/1] stp edged-port enable
[SW-A1-GigabitEthernet0/0/1] quit
```

第二步，把两台上联物理口绑成 Eth-Trunk 并配置为 Trunk。这是 N6 需求的核心。

```text
[SW-A1] interface Eth-Trunk 1
[SW-A1-Eth-Trunk-1] mode lacp-static
[SW-A1-Eth-Trunk-1] port link-type trunk
[SW-A1-Eth-Trunk-1] port trunk allow-pass vlan 10 20 30 40 50 99
[SW-A1-Eth-Trunk-1] quit
[SW-A1] interface GigabitEthernet0/0/23
[SW-A1-GigabitEthernet0/0/23] eth-trunk 1
[SW-A1] interface GigabitEthernet0/0/24
[SW-A1-GigabitEthernet0/0/24] eth-trunk 1
```

```text
[SW-A1] stp enable
[SW-A1] stp mode mstp
[SW-A1] stp bpdu-protection
[SW-A1] interface GigabitEthernet0/0/1
[SW-A1-GigabitEthernet0/0/1] stp edged-port enable
```

```text
<Huawei> system-view
[Huawei] sysname SW-A2
[SW-A2] vlan batch 10 20 30 40 50 99
[SW-A2] interface GigabitEthernet0/0/1
[SW-A2-GigabitEthernet0/0/1] port link-type access
[SW-A2-GigabitEthernet0/0/1] port default vlan 40
[SW-A2-GigabitEthernet0/0/1] stp edged-port enable
[SW-A2] interface GigabitEthernet0/0/17
[SW-A2-GigabitEthernet0/0/17] port link-type access
[SW-A2-GigabitEthernet0/0/17] port default vlan 50
[SW-A2] interface Eth-Trunk 2
[SW-A2-Eth-Trunk-2] mode lacp-static
[SW-A2-Eth-Trunk-2] port link-type trunk
[SW-A2-Eth-Trunk-2] port trunk allow-pass vlan 10 20 30 40 50 99
[SW-A2-Eth-Trunk-2] quit
[SW-A2] interface GigabitEthernet0/0/23
[SW-A2-GigabitEthernet0/0/23] eth-trunk 2
[SW-A2] interface GigabitEthernet0/0/24
[SW-A2-GigabitEthernet0/0/24] eth-trunk 2
```

**逐行解释**

> interface Eth-Trunk 1：创建逻辑聚合口 Eth-Trunk 1。它像一个"加粗的管道"，把两条千兆链路绑成一条逻辑链路。 mode lacp-static：采用静态 LACP 模式，由 LACP 协议（IEEE 802.3ad/802.1AX）自动协商成员口的活动状态，一条成员链路故障时另一条继续转发。 port link-type trunk：聚合口设为 Trunk 模式，因为它要同时承载多个 VLAN 的帧。 port trunk allow-pass vlan 10 20 30 40 50 99：务必放行所有业务 VLAN。华为 Trunk 默认只放行 VLAN 1，漏配这行会导致对应部门全部断网—这是本项目最高频的故障（见 30.5.2）。 eth-trunk 1：把物理口 GE0/0/23、GE0/0/24 加入聚合组 1。注意：加入 Eth-Trunk 的物理口不能再单独配 IP 或 VLAN，配置要在 Eth-Trunk 接口视图下做。第三步，配置 MSTP 并开启 BPDU 保护，防止员工私接交换机造成环路。逐行拆解： stp enable：全局开启 STP 功能，华为交换机默认开启，显式配置一遍更稳妥。 stp mode mstp：设为多实例生成树模式。本项目只有一个实例也够用，但 MSTP 兼容 RSTP 且便于将来按 VLAN 分流，留出扩展余地。 stp bpdu-protection：开启 BPDU 保护。边缘端口一旦收到 BPDU（说明有人私接了交换机），就立即把端口 error-down，从根源上掐断私接行为带来的环路。 stp edged-port enable：再次确认接 PC 的口是边缘端口。注意：Eth-Trunk 上联口绝不能设为边缘端口，否则环路时无法阻塞。第四步，配置 SW-A2。它服务生产部和访客，VLAN 归属不同，上联到 SW-C1 的 GE0/0/25、 GE0/0/26。逐行拆解： sysname SW-A2 与 vlan batch：命名并创建同样的 VLAN 集合，保证两台接入交换机 VLAN 数据库一致。 port default vlan 40：GE0/0/1 接生产部终端，划入 VLAN 40。生产部的检测设备也用 Access 口接入。 port default vlan 50：GE0/0/17 接访客有线口或访客 AP，划入 VLAN 50。访客 AP 的 SSID 映射到 VLAN 50，WLAN 详细配置见第 21 章。 interface Eth-Trunk 2：SW-A2 用聚合组 2 上联，与 SW-A1 的聚合组 1 对应 SW-C1 上的不同聚合口，避免混淆。 port trunk allow-pass vlan 10 20 30 40 50 99：同样要放行全部 VLAN。这里是 30.5.2 故障的现场—当初就是漏写了 VLAN 40。 eth-trunk 2：把 GE0/0/23、GE0/0/24 加入聚合组 2。

#### 30.3.2 汇聚三层交换机 SW-C1 的完整配置

第一步，创建 VLAN 并配置 VLANIF 网关。网关是各 VLAN 主机的"出门关口"，必须和 DHCP 下发的地址一致。

```text
<Huawei> system-view
[Huawei] sysname SW-C1
[SW-C1] vlan batch 10 20 30 40 50 99
[SW-C1] interface Vlanif10
[SW-C1-Vlanif10] ip address 192.168.10.1 255.255.255.0
[SW-C1-Vlanif10] quit
[SW-C1] interface Vlanif20
[SW-C1-Vlanif20] ip address 192.168.20.1 255.255.255.0
[SW-C1-Vlanif20] quit
[SW-C1] interface Vlanif30
[SW-C1-Vlanif30] ip address 192.168.30.1 255.255.255.0
[SW-C1] interface Vlanif40
[SW-C1-Vlanif40] ip address 192.168.40.1 255.255.255.0
[SW-C1] interface Vlanif50
[SW-C1-Vlanif50] ip address 192.168.50.1 255.255.255.0
[SW-C1] interface Vlanif99
[SW-C1-Vlanif99] ip address 192.168.99.1 255.255.255.0
```

```text
[SW-C1] interface Eth-Trunk 1
[SW-C1-Eth-Trunk-1] mode lacp-static
[SW-C1-Eth-Trunk-1] port link-type trunk
[SW-C1-Eth-Trunk-1] port trunk allow-pass vlan 10 20 30 40 50 99
[SW-C1-Eth-Trunk-1] quit
[SW-C1] interface GigabitEthernet0/0/23
[SW-C1-GigabitEthernet0/0/23] eth-trunk 1
[SW-C1] interface GigabitEthernet0/0/24
[SW-C1-GigabitEthernet0/0/24] eth-trunk 1
[SW-C1] interface Eth-Trunk 2
[SW-C1-Eth-Trunk-2] mode lacp-static
[SW-C1-Eth-Trunk-2] port link-type trunk
[SW-C1-Eth-Trunk-2] port trunk allow-pass vlan 10 20 30 40 50 99
[SW-C1-Eth-Trunk-2] quit
[SW-C1] interface GigabitEthernet0/0/25
[SW-C1-GigabitEthernet0/0/25] eth-trunk 2
[SW-C1] interface GigabitEthernet0/0/26
[SW-C1-GigabitEthernet0/0/26] eth-trunk 2
```

```text
[SW-C1] dhcp enable
[SW-C1] ip pool VLAN10
[SW-C1-ip-pool-VLAN10] network 192.168.10.0 mask 255.255.255.0
[SW-C1-ip-pool-VLAN10] gateway-list 192.168.10.1
[SW-C1-ip-pool-VLAN10] dns-list 114.114.114.114 8.8.8.8
[SW-C1-ip-pool-VLAN10] excluded-ip-address 192.168.10.1 192.168.10.9
[SW-C1-ip-pool-VLAN10] lease day 8
[SW-C1] ip pool VLAN20
[SW-C1-ip-pool-VLAN20] network 192.168.20.0 mask 255.255.255.0
[SW-C1-ip-pool-VLAN20] gateway-list 192.168.20.1
[SW-C1-ip-pool-VLAN20] dns-list 114.114.114.114
[SW-C1-ip-pool-VLAN20] excluded-ip-address 192.168.20.1 192.168.20.9
[SW-C1-ip-pool-VLAN20] lease day 8
[SW-C1] ip pool VLAN50
[SW-C1-ip-pool-VLAN50] network 192.168.50.0 mask 255.255.255.0
[SW-C1-ip-pool-VLAN50] gateway-list 192.168.50.1
[SW-C1-ip-pool-VLAN50] dns-list 114.114.114.114
[SW-C1-ip-pool-VLAN50] excluded-ip-address 192.168.50.1 192.168.50.9
[SW-C1-ip-pool-VLAN50] lease day 1
[SW-C1] interface Vlanif10
[SW-C1-Vlanif10] dhcp select global
[SW-C1] interface Vlanif20
[SW-C1-Vlanif20] dhcp select global
[SW-C1] interface Vlanif50
[SW-C1-Vlanif50] dhcp select global
```

```text
[SW-C1] interface GigabitEthernet0/0/1
[SW-C1-GigabitEthernet0/0/1] ip address 192.168.100.1 255.255.255.252
[SW-C1-GigabitEthernet0/0/1] quit
[SW-C1] ip route-static 0.0.0.0 0.0.0.0 192.168.100.2
```

```text
[SW-C1] ospf 1 router-id 1.1.1.1
[SW-C1-ospf-1] area 0
[SW-C1-ospf-1-area-0.0.0.0] network 192.168.100.0 0.0.0.3
[SW-C1-ospf-1-area-0.0.0.0] quit
[SW-C1-ospf-1] area 1
[SW-C1-ospf-1-area-0.0.0.1] network 192.168.10.0 0.0.0.255
[SW-C1-ospf-1-area-0.0.0.1] network 192.168.20.0 0.0.0.255
[SW-C1-ospf-1-area-0.0.0.1] quit
```

```text
[SW-C1] acl 3001
[SW-C1-acl-adv-3001] rule 5 deny ip source 192.168.50.0 0.0.0.255 destination 192.168.10.0 0.0.0.255
[SW-C1-acl-adv-3001] rule 10 deny ip source 192.168.50.0 0.0.0.255 destination 192.168.20.0 0.0.0.255
[SW-C1-acl-adv-3001] rule 15 deny ip source 192.168.50.0 0.0.0.255 destination 192.168.30.0 0.0.0.255
[SW-C1-acl-adv-3001] rule 20 deny ip source 192.168.50.0 0.0.0.255 destination 192.168.40.0 0.0.0.255
[SW-C1-acl-adv-3001] rule 25 permit ip source 192.168.50.0 0.0.0.255
[SW-C1-acl-adv-3001] quit
[SW-C1] interface Vlanif50
[SW-C1-Vlanif50] traffic-filter inbound acl 3001
```

```text
[SW-C1] acl 3002
[SW-C1-acl-adv-3002] rule 5 deny ip source 192.168.20.0 0.0.0.255 destination 192.168.50.0 0.0.0.255
[SW-C1-acl-adv-3002] rule 10 permit ip source 192.168.20.0 0.0.0.255
[SW-C1-acl-adv-3002] quit
[SW-C1] interface Vlanif20
[SW-C1-Vlanif20] traffic-filter inbound acl 3002
```

**逐行解释**

> vlan batch 10 20 30 40 50 99：先建 VLAN，VLANIF 接口必须建立在已存在的 VLAN 上。 interface Vlanif10 + ip address 192.168.10.1 255.255.255.0：创建 VLAN 10 的三层网关接口并配 IP。它就是行政部电脑的默认网关。依次配置 VLANIF20/30/40/50/99，地址与规划表逐一对应。网关地址必须与后面 gateway-list 下发的地址完全一致，否则电脑拿到地址也出不了网段—这是 30.5.1 故障的根源。 VLANIF99 是网络设备管理网关，交换机、AP 的管理地址都放在这个网段。第二步，配置对接两台接入交换机的 Eth-Trunk。逐行拆解： Eth-Trunk 1 对接 SW-A1，Eth-Trunk 2 对接 SW-A2，两端聚合组号不必相同，但 allow-pass 的 VLAN 列表必须一致。 mode lacp-static 与接入端保持一致，否则 LACP 无法协商，聚合口起不来。 port trunk allow-pass vlan 10 20 30 40 50 99：两端都要放行全部 VLAN。任何一端漏配，对应 VLAN 都会"单向不通"。手工指定 STP 根桥，避免根桥被随机选举到接入交换机上导致次优路径：stp instance 0 root primary 在 SW-C1 上配置。第三步，配置 DHCP 服务器。五个 VLAN 各建一个地址池，这里给出行政、财务和访客三个作为示范，研发与生产照抄修改地址即可。逐行拆解： dhcp enable：全局开启 DHCP 功能，总开关。 ip pool VLAN10 及 network / gateway-list / dns-list：定义网段、网关、DNS，三者都要与规划表一致。 excluded-ip-address ... 1 ... 9：排除网关和预留地址，防止地址冲突。 lease day 8：办公网租期 8 天，减少 DHCP 报文开销；访客网 lease day 1，租期一天，便于地址快速回收。 dhcp select global：在 VLANIF 接口上启用全局地址池分配。五个 VLAN 的接口都要配，漏一个该网段的电脑就拿不到地址。VLAN 99 管理地址用静态，不开 DHCP。第四步，配置路由。先用静态路由打通出口，再给出将来升级到 OSPF 的方案。逐行拆解： ip address 192.168.100.1 255.255.255.252：SW-C1 到 FW 的互联地址，/30 掩码点对点专用。 ip route-static 0.0.0.0 0.0.0.0 192.168.100.2：默认路由，所有去外网的流量下一跳指向 FW。就像导航里那句"其他所有地方，都先上高速" 。五个内网的网段是 VLANIF 直连路由，系统自动生成，不用手工加。什么时候用 OSPF？当网络有多台三层设备、多条路径、需要自动绕开故障时，OSPF 才显出价值。本项目只有一台汇聚交换机，静态路由足够且更可控。预留的升级配置如下，供网络长大后再用。静态路由和 OSPF 的选择，本质上是一场"可控"与"自动"的权衡。静态路由的每一条路径都是人写死的，网络结构不变时它最直观、最好排障，display ip routing-table 一看就明白；但网络一复杂、路径示前 24 位精确匹配，别写成子网掩码。逐行拆解： ospf 1 router-id 1.1.1.1：启动 OSPF 进程并手工指定 Router ID，建议用 Loopback 地址，避免接口变化导致邻居重建。 area 0：骨干区域，所有非骨干区域必须与它相连。逐行拆解：

#### 30.3.3 出口防火墙 FW 的完整配置

第一步，配置接口 IP 并加入安全区域。

```text
<Huawei> system-view
[Huawei] sysname FW
[FW] interface GigabitEthernet0/0/0
[FW-GigabitEthernet0/0/0] ip address 192.168.100.2 255.255.255.252
[FW-GigabitEthernet0/0/0] quit
[FW] interface GigabitEthernet0/0/1
[FW-GigabitEthernet0/0/1] ip address 200.1.1.2 255.255.255.0
[FW-GigabitEthernet0/0/1] quit
[FW] firewall zone trust
[FW-zone-trust] add interface GigabitEthernet0/0/0
[FW-zone-trust] quit
[FW] firewall zone untrust
[FW-zone-untrust] add interface GigabitEthernet0/0/1
[FW-zone-untrust] quit
```

```text
[FW] security-policy
[FW-policy-security] rule name internal_to_internet
[FW-policy-security-rule-internal_to_internet] source-zone trust
[FW-policy-security-rule-internal_to_internet] destination-zone untrust
[FW-policy-security-rule-internal_to_internet] source-address 192.168.0.0 255.255.0.0
[FW-policy-security-rule-internal_to_internet] action permit
[FW-policy-security-rule-internal_to_internet] quit
```

```text
[FW] nat-policy
[FW-policy-nat] rule name nat_easyip
[FW-policy-nat-rule-nat_easyip] source-zone trust
[FW-policy-nat-rule-nat_easyip] destination-zone untrust
[FW-policy-nat-rule-nat_easyip] source-address 192.168.0.0 255.255.0.0
[FW-policy-nat-rule-nat_easyip] action source-nat easy-ip
```

```text
[FW] ip route-static 192.168.0.0 255.255.0.0 192.168.100.1
[FW] ip route-static 0.0.0.0 0.0.0.0 200.1.1.1
```

**逐行解释**

> ip address 192.168.100.2 255.255.255.252：内网口地址，与 SW-C1 的 .1 配对，同处 192.168.100.0/30。 ip address 200.1.1.2 255.255.255.0：外网口配运营商给的公网地址（示例）。 firewall zone trust + add interface GigabitEthernet0/0/0：把内网口加入信任区。 firewall zone untrust + add interface GigabitEthernet0/0/1：把外网口加入非信任区。华为防火墙预定义 trust、untrust、dmz、local 四个区域，同区域内默认放行，跨区域才检查安全策略。本项目把内网和外网分到两个区，中间就有了"门禁"。汇聚层还有一个容易被忽视的作用：它是策略的统一执行点。接入交换机只做"把终端接进来"的粗活， ACL、DHCP、网关这些精细活全放在汇聚，好处是改一条策略只动一台设备，不用挨个登录接入交换机。缺点是汇聚一旦故障，全网业务都受影响—所以我们给它配了冷备机，并把配置存档。架构设计里没有"绝对正确"，只有"权衡之后的选择" 。另外要提醒的是，汇聚交换机的 CPU 和内存要留有余量：两百人的 DHCP 请求、ACL 匹配、跨 VLAN 转发都压在它身上，选型时不能只看端口数，还要看交换容量与包转发率是否满足。第二步，写安全策略，允许内网访问外网。逐行拆解： security-policy：进入安全策略视图，华为 USG 用安全策略统一管控跨区域流量。 rule name internal_to_internet：创建有明确含义的策略名，排障时一眼看懂。 source-zone trust / destination-zone untrust：方向是内网出外网。 source-address 192.168.0.0 255.255.0.0：用一条大网段涵盖五个内网 VLAN。注意这里是子网掩码，和 ACL 里的反掩码不同，别写混。 action permit：动作允许。没有这行，两百人一个都上不了外网。没有写 untrust→trust 的策略，所以外网主动访问内网一律被拒—这正是安全防护的底线。第三步，配置 Easy-IP NAT。逐行拆解： nat-policy：进入 NAT 策略视图。 source-zone trust / destination-zone untrust：只对内网出外网的流量做源 NAT。 action source-nat easy-ip：Easy-IP 直接用 FW 出接口的公网 IP 做转换，靠端口号区分两百多个内网主机的会话，这就是 NAPT 端口复用。恒远只有一个公网 IP，Easy-IP 是唯一合适的选择。为什么不写 nat address-group？那需要一批公网地址，本项目只有一个，用不上。第四步，配置回程路由。FW 必须知道回内网的五个网段怎么走，否则回包会丢。逐行拆解： ip route-static 192.168.0.0 255.255.0.0 192.168.100.1：一条汇总路由覆盖五个内网网段，下一跳是 SW-C1。用汇总路由比写五条明细更简洁，也便于将来新增 VLAN（只要还在 192.168.0.0/16 内）。 ip route-static 0.0.0.0 0.0.0.0 200.1.1.1：FW 的默认路由指向运营商网关，把去互联网的包送出去。路由要成对：SW-C1 有默认路由指向 FW，FW 有回程路由指向 SW-C1，两者配对才构成完整通路。少一条，就会出现"能 ping 出去但回不来"。

#### 30.4.1 逐项验证命令与预期输出

第一层，验证接入层的 VLAN 与 Eth-Trunk。

```text
<SW-A1> display vlan
<SW-A1> display eth-trunk 1
<SW-A1> display stp brief
```

第二层，验证汇聚层的 VLANIF 网关与路由。

```text
<SW-C1> display ip interface brief
<SW-C1> display ip routing-table
```

第三层，验证 DHCP 地址池。

```text
<SW-C1> display ip pool name VLAN30
<SW-C1> display ip pool name VLAN50
```

第四层，验证 ACL 隔离策略。

```text
<SW-C1> display acl 3001
<SW-C1> display acl 3002
<SW-C1> display traffic-filter statistics interface Vlanif50
```

第五层，验证出口防火墙。

```text
<FW> display zone
<FW> display security-policy rule all
<FW> display nat-policy rule all
<FW> display firewall session table
```

#### 30.4.2 端到端业务测试

设备状态对了，还要做端到端测试。两百人的网络尤其要做一张跨 VLAN 连通性矩阵，把"谁通谁不通"一次性测清楚，避免顾此失彼。

```text
<PC-研发> ping 192.168.30.1
<PC-研发> ping 192.168.20.10
<PC-研发> ping 192.168.40.10
<PC-研发> ping 114.114.114.114
<PC-财务> ping 192.168.50.20
<PC-访客> ping 192.168.10.10
<PC-访客> ping 192.168.30.10
<PC-访客> ping 114.114.114.114
<PC-研发> tracert 8.8.8.8
```

#### 30.5.1 故障一：VLAN 间完全不通

现象描述。项目第一阶段，工程师在测试段用三台手工配了静态地址的 PC 验证 VLAN 间互通—行政PC（192.168.10.100/24，网关 .1）、财务 PC（192.168.20.100/24，网关 .1）、研发 PC （192.168.30.100/24，网关 .1）。结果三台机器互相 ping 全部超时。

```text
<SW-C1> display vlan
<SW-C1> display ip interface brief
<SW-C1> display ip routing-table
<PC-行政> ping 192.168.10.1
```

解决命令。补上 VLANIF 接口并配 IP。

```text
[SW-C1] interface Vlanif10
[SW-C1-Vlanif10] ip address 192.168.10.1 255.255.255.0
[SW-C1-Vlanif10] quit
[SW-C1] interface Vlanif20
[SW-C1-Vlanif20] ip address 192.168.20.1 255.255.255.0
[SW-C1-Vlanif20] quit
[SW-C1] interface Vlanif30
[SW-C1-Vlanif30] ip address 192.168.30.1 255.255.255.0
[SW-C1-Vlanif30] quit
```

```text
<SW-C1> display ip interface brief
<PC-行政> ping 192.168.20.100
```

**逐行解释**

> 依次创建 VLANIF10/20/30 并配置规划表中的网关地址。其余 VLANIF40/50/99 同样补齐。 display ip interface brief 确认六个 Vlanif 接口都 up/up。再测跨 VLAN ping，应该立刻通了。复盘。这个故障的排查钥匙是 display ip interface brief 里有没有 VLANIF。"同 VLAN 通、跨 VLAN 不通"几乎可以锁定三层问题；再看 VLANIF 是否存在、地址是否与网关一致，十有八九能定位。记住：VLAN 是二层的"隔间"，VLANIF 是三层通往隔间的"门"，只砌墙不开门，谁也出不去。这个故障还提醒我们：分层割接时，每一阶段都要有明确的验证目标。第一阶段只验二层（同 VLAN 通），第二阶段才验三层（跨 VLAN 通），第三阶段验出口（上网），第四阶段验策略（隔离）。如果第一阶段就把 DHCP、ACL、NAT 全配上，一旦不通，你根本分不清是哪一层出了问题。把复杂项目切成若干个小阶段，每个阶段只引入一类新变量，验证通过再往下走—这是控制风险最有效的办法，也是大型项目不翻车的秘密。另外，这个项目也说明"文档里的规划表"和"设备里的实际配置"必须保持一致。我们出现过一次小插曲：规划表里 VLAN 40 的地址池写到 .254，但设备上只配到 .200，导致新来的检测设备拿不到地址。后来靠逐行比对规划表和 display current-configuration 才发现。规划表是"应然"，设备配置是"实然"，交付前一定要让两者对齐。建议用一张核对表，把每个 VLAN 的网关、池子范围、租期逐项打勾，别嫌繁琐。我们后来把这张核对表并入交付文档，信息部每次新增 VLAN 都会拿出来用一遍，效果比培训还管用。说到底，网络工程是一门细节活：差一个 VLAN、少一行 permit、写错一个掩码，都可能变成一场事故。把细节交给清单和工具，而不是交给记性，你才能在这行干得久、干得稳。

#### 30.5.2 故障二：Trunk 漏放 VLAN 导致生产部断网

排查步骤。只有生产部（VLAN 40）出问题，其他 VLAN 正常，说明汇聚层和出口没问题，问题在生产部的接入链路或 VLAN 40 本身。我们查 SW-A2 的上联 Eth-Trunk。

```text
<SW-A1> display vlan 40
<SW-A2> display vlan 40
<SW-A2> display current-configuration interface Eth-Trunk 2
<SW-C1> display current-configuration interface Eth-Trunk 2
<PC-生产> ping 192.168.40.1
```

解决命令。在 SW-A2 的 Eth-Trunk 2 上追加 VLAN 40。

```text
[SW-A2] interface Eth-Trunk 2
[SW-A2-Eth-Trunk-2] port trunk allow-pass vlan 40
[SW-A2-Eth-Trunk-2] quit
<SW-A2> display current-configuration interface Eth-Trunk 2
<PC-生产> ping 192.168.40.1
<PC-生产> ping 114.114.114.114
```

**逐行解释**

> 追加 port trunk allow-pass vlan 40。注意华为命令默认追加而非覆盖，直接写新 VLAN 即可，不用把整串列表重写一遍。再次 display current-configuration interface Eth-Trunk 2 确认 VLAN 40 已在列表中。生产 PC 重新发起 DHCP 请求后拿到地址，ping 网关和外网应恢复。重要提醒：改完后必须核对两端 allow-pass 列表完全一致，否则仍会单向不通。复盘。这类故障有统一排查法：遇到"某部门全断、其他正常"，第一时间对比该部门 VLAN 经过的所有 Trunk 口的 allow-pass 列表。用 display current-configuration interface 逐段复制出来比对，哪端漏了就补哪端。我习惯配完 Trunk 就截一张 display vlan 的图，把每个 Trunk 口应该出现在哪些 VLAN 里核对一遍—这个小动作能挡住一半的"部门断网"事故。这个事故还说明一个道理：配置一致性比配置本身更重要。两端 Trunk 的 allow-pass 列表如果不一样，就会出现"这边能发、那边收不到"的单向故障，比全断更难排查。所以每次改 Trunk，都要在两端同时改、同时核对。我现在的习惯是把所有 Trunk 的 allow-pass 列表统一成"10 20 30 40 50 99"这一串，每台设备都复制粘贴同一行，从源头杜绝不一致。能用统一模板解决的，就别靠人的记性。

#### 30.5.3 故障三：DHCP 地址池耗尽

排查步骤。只有新终端拿不到地址，老终端正常，第一反应就是地址池用完了。我们查研发部的地址池。

```text
<PC-新> ipconfig /all
<SW-C1> display ip pool name VLAN30
<SW-C1> display ip pool name VLAN30 conflict
```

解决命令。两步走：先应急扩大池子、缩短租期，再规划长期方案。

```text
[SW-C1] ip pool VLAN30
[SW-C1-ip-pool-VLAN30] excluded-ip-address 192.168.30.201 192.168.30.254
[SW-C1-ip-pool-VLAN30] undo excluded-ip-address 192.168.30.201 192.168.30.254
[SW-C1-ip-pool-VLAN30] lease day 1 hour 0 minute 0
[SW-C1-ip-pool-VLAN30] quit
<PC-新> ipconfig /renew
<SW-C1> display ip pool name VLAN30
```

### 第31章 案例：双出口路由与智能选路

> 周五下午四点半，你正收拾书包准备下班，手机响了。电话那头是星辰贸易公司的网络管理员老王，语气里透着无奈："小张啊，我们上个月刚拉了联通的专线，想着电信、联通两条线互为备份，结果今天电信那边光缆被挖断了—全网居然一点没切过去，财务部报账系统卡了整整两个小时。更奇怪的是，明明联通的线是好着的，有人上网却快有人慢，还有人说访问我们合作方的系统死活连不上。

#### 31.3.1 核心交换机 SW1 的完整配置

配置思路：先在 SW1 上创建三个业务 VLAN 和两个互联 VLAN，把端口划入对应 VLAN；再为每个VLAN 创建 VLANIF 三层接口并配置 IP，作为内网主机的网关；最后配置两条默认路由指向两台出口路由器，用优先级分主备，并用 NQA 检测 R1 的可达性—一旦 R1 方向故障，主默认路由自动失效，流量切到 R2。

```text
<Huawei> system-view
[Huawei] sysname SW1
[SW1] vlan batch 10 20 30 100 200
[SW1] interface GigabitEthernet0/0/1
[SW1-GigabitEthernet0/0/1] port link-type access
[SW1-GigabitEthernet0/0/1] port default vlan 10
[SW1-GigabitEthernet0/0/1] quit
[SW1] interface GigabitEthernet0/0/4
[SW1-GigabitEthernet0/0/4] port link-type access
[SW1-GigabitEthernet0/0/4] port default vlan 20
[SW1-GigabitEthernet0/0/4] quit
[SW1] interface GigabitEthernet0/0/7
[SW1-GigabitEthernet0/0/7] port link-type access
[SW1-GigabitEthernet0/0/7] port default vlan 30
[SW1-GigabitEthernet0/0/7] quit
```

```text
[SW1] interface GigabitEthernet0/0/23
[SW1-GigabitEthernet0/0/23] port link-type trunk
[SW1-GigabitEthernet0/0/23] port trunk allow-pass vlan 100
[SW1-GigabitEthernet0/0/23] quit
[SW1] interface GigabitEthernet0/0/24
[SW1-GigabitEthernet0/0/24] port link-type trunk
[SW1-GigabitEthernet0/0/24] port trunk allow-pass vlan 200
[SW1-GigabitEthernet0/0/24] quit
```

然后创建 VLANIF 网关接口：

```text
[SW1] interface Vlanif10
[SW1-Vlanif10] ip address 192.168.10.1 255.255.255.0
[SW1-Vlanif10] quit
[SW1] interface Vlanif20
[SW1-Vlanif20] ip address 192.168.20.1 255.255.255.0
[SW1-Vlanif20] quit
[SW1] interface Vlanif30
[SW1-Vlanif30] ip address 192.168.30.1 255.255.255.0
[SW1-Vlanif30] quit
[SW1] interface Vlanif100
[SW1-Vlanif100] ip address 192.168.100.1 255.255.255.0
[SW1-Vlanif100] quit
[SW1] interface Vlanif200
[SW1-Vlanif200] ip address 192.168.200.1 255.255.255.0
[SW1-Vlanif200] quit
```

最后配置默认路由。这里我们用 NQA（Network Quality Analyzer，网络质量分析）来"盯住"主出口。先创建一个 NQA 测试例，持续 ping 电信网关；再让主默认路由绑定这个测试例：

```text
[SW1] nqa test-instance admin r1_detect
[SW1-nqa-admin-r1_detect] test-type icmp
[SW1-nqa-admin-r1_detect] destination-address ipv4 192.168.100.2
[SW1-nqa-admin-r1_detect] frequency 10
[SW1-nqa-admin-r1_detect] probe-count 3
[SW1-nqa-admin-r1_detect] interval seconds 2
[SW1-nqa-admin-r1_detect] timeout 2
[SW1-nqa-admin-r1_detect] start now
[SW1-nqa-admin-r1_detect] quit
[SW1] ip route-static 0.0.0.0 0.0.0.0 192.168.100.2 preference 60 track nqa admin r1_detect
[SW1] ip route-static 0.0.0.0 0.0.0.0 192.168.200.2 preference 100
```

**逐行解释**

> system-view：从用户视图进入系统视图，提示符从尖括号变成方括号，这是所有配置的起点。 sysname SW1：给设备命名为 SW1，方便在多台设备间切换时不会搞混。 vlan batch 10 20 30 100 200：一次批量创建五个 VLAN。其中 10/20/30 是业务网段，100/200 是与两台出口路由器的互联 VLAN。用 batch 比逐个 vlan 创建高效得多。 interface GigabitEthernet0/0/1：进入 GE0/0/1 接口视图。 port link-type access：把端口设为 Access 模式—这种口只属于一个 VLAN，专门接 PC、打印机这类不认识 VLAN 标签的终端。 port default vlan 10：把该 Access 口划入 VLAN 10，插在上面的电脑就属于研发部网段。 quit：退回上一级视图。GE0/0/4、GE0/0/7 的财务部、市场部配置同理，分别划入 VLAN 20、 30。接下来配置上联口。上联口连接的是路由器，而路由器上要用子接口或 VLANIF 对接，因此这里把上联口设为 Trunk，允许互联 VLAN 通过：逐行拆解： nqa test-instance admin r1_detect：创建一个 NQA 测试例，管理员名 admin、测试例名 r1_detect。NQA 是华为设备的"主动探针"，能定期发测试报文探测链路好坏。 test-type icmp：测试类型为 ICMP，也就是模拟 ping。 destination-address ipv4 192.168.100.2：探测目标是 R1 的内侧接口地址。探测它，等于探测"SW1 到 R1 这段通不通"。 frequency 10：每 10 秒发起一轮测试。 probe-count 3：每轮发 3 个探测报文。 interval seconds 2：探测报文之间间隔 2 秒。 timeout 2：单个探测的超时时间为 2 秒。 start now：立即启动测试。 ip route-static 0.0.0.0 0.0.0.0 192.168.100.2 preference 60 track nqa admin r1_detect：主默认路由，下一跳 R1，优先级 60，并绑定 NQA 测试例—探测失败时这条路由自动失效。这就是"故障自动切换"的关键一行。 ip route-static 0.0.0.0 0.0.0.0 192.168.200.2 preference 100：备默认路由，下一跳 R2，优先级 100。平时主路由在，它不出现在路由表中；主路由失效，它立刻"浮"上来接管。这种路由叫浮动静态路由。

#### 31.3.2 主出口路由器 R1 的完整配置

配置思路：R1 承担电信出口。第一步配好三个接口的 IP（内网侧、电信侧、过桥侧）；第二步配主备两条默认路由—主走电信网关，备走过桥线交给 R2；第三步用 NQA 探测电信网关并绑定主路由；第四步配 Easy-IP NAT，让内网私网地址转换成电信公网地址；第五步为后面的 PBR 准备好 ACL。

```text
<Huawei> system-view
[Huawei] sysname R1
[R1] interface GigabitEthernet0/0/0
[R1-GigabitEthernet0/0/0] ip address 192.168.100.2 255.255.255.0
[R1-GigabitEthernet0/0/0] quit
[R1] interface GigabitEthernet0/0/1
[R1-GigabitEthernet0/0/1] ip address 202.1.1.2 255.255.255.252
[R1-GigabitEthernet0/0/1] quit
[R1] interface GigabitEthernet0/0/2
[R1-GigabitEthernet0/0/2] ip address 192.168.12.1 255.255.255.252
[R1-GigabitEthernet0/0/2] quit
```

```text
[R1] ip route-static 192.168.10.0 255.255.255.0 192.168.100.1
[R1] ip route-static 192.168.20.0 255.255.255.0 192.168.100.1
[R1] ip route-static 192.168.30.0 255.255.255.0 192.168.100.1
[R1] ip route-static 192.168.200.0 255.255.255.0 192.168.12.2
```

然后是 NQA 检测与主备默认路由：

```text
[R1] nqa test-instance admin ct_detect
[R1-nqa-admin-ct_detect] test-type icmp
[R1-nqa-admin-ct_detect] destination-address ipv4 202.1.1.1
[R1-nqa-admin-ct_detect] frequency 10
[R1-nqa-admin-ct_detect] probe-count 3
[R1-nqa-admin-ct_detect] interval seconds 2
[R1-nqa-admin-ct_detect] timeout 2
[R1-nqa-admin-ct_detect] start now
[R1-nqa-admin-ct_detect] quit
[R1] ip route-static 0.0.0.0 0.0.0.0 202.1.1.1 preference 60 track nqa admin ct_detect
[R1] ip route-static 0.0.0.0 0.0.0.0 192.168.12.2 preference 100
```

接下来配置 NAT Easy-IP。"Easy-IP"是华为的叫法：直接用出接口的公网 IP 做转换，不事先定义地址池，最省事。先用 ACL 圈定"哪些内网地址允许被转换"：

```text
[R1] acl number 3000
[R1-acl-adv-3000] rule 5 permit ip source 192.168.10.0 0.0.0.255
[R1-acl-adv-3000] rule 10 permit ip source 192.168.20.0 0.0.0.255
[R1-acl-adv-3000] rule 15 permit ip source 192.168.30.0 0.0.0.255
[R1-acl-adv-3000] quit
[R1] interface GigabitEthernet0/0/1
[R1-GigabitEthernet0/0/1] nat outbound 3000
```

**逐行解释**

> sysname R1：设备命名。 interface GigabitEthernet0/0/0 + ip address 192.168.100.2 255.255.255.0：内侧口，连接 SW1 的 Vlanif100，作为内网流量进入 R1 的入口。 ip address 202.1.1.2 255.255.255.252：电信侧口，/30 掩码，对端是运营商网关 202.1.1.1。注意掩码必须写成 255.255.255.252，写成 /24 会导致 R1 认为整个 202.1.1.0/24 都是直连，把本该交给运营商的地址"吃"在本地。 ip address 192.168.12.1 255.255.255.252：过桥口，连接 R2 的 GE0/0/2。这条链路是故障时的内部逃生通道。接下来是回程路由和主备默认路由。R1 必须知道内网各网段怎么回去，否则内网用户 ping 通了出去、回包却找不到路：

#### 31.3.3 备用出口路由器 R2 的完整配置

配置思路：R2 是联通出口，配置和 R1 是对称的—内侧口接 SW1 的 Vlanif200，外侧口接联通，过桥口接 R1。默认路由主走联通、备走过桥线到 R1。NQA 探测联通网关。NAT 用联通口的公网 IP。

```text
<Huawei> system-view
[Huawei] sysname R2
[R2] interface GigabitEthernet0/0/0
[R2-GigabitEthernet0/0/0] ip address 192.168.200.2 255.255.255.0
[R2-GigabitEthernet0/0/0] quit
[R2] interface GigabitEthernet0/0/1
[R2-GigabitEthernet0/0/1] ip address 211.1.1.2 255.255.255.252
[R2-GigabitEthernet0/0/1] quit
[R2] interface GigabitEthernet0/0/2
[R2-GigabitEthernet0/0/2] ip address 192.168.12.2 255.255.255.252
[R2-GigabitEthernet0/0/2] quit
```

```text
[R2] ip route-static 192.168.10.0 255.255.255.0 192.168.200.1
[R2] ip route-static 192.168.20.0 255.255.255.0 192.168.200.1
[R2] ip route-static 192.168.30.0 255.255.255.0 192.168.200.1
[R2] ip route-static 192.168.100.0 255.255.255.0 192.168.12.1
[R2] nqa test-instance admin cu_detect
[R2-nqa-admin-cu_detect] test-type icmp
[R2-nqa-admin-cu_detect] destination-address ipv4 211.1.1.1
[R2-nqa-admin-cu_detect] frequency 10
[R2-nqa-admin-cu_detect] probe-count 3
[R2-nqa-admin-cu_detect] interval seconds 2
[R2-nqa-admin-cu_detect] timeout 2
[R2-nqa-admin-cu_detect] start now
[R2-nqa-admin-cu_detect] quit
[R2] ip route-static 0.0.0.0 0.0.0.0 211.1.1.1 preference 60 track nqa admin cu_detect
[R2] ip route-static 0.0.0.0 0.0.0.0 192.168.12.1 preference 100
```

```text
[R2] acl number 3000
[R2-acl-adv-3000] rule 5 permit ip source 192.168.10.0 0.0.0.255
[R2-acl-adv-3000] rule 10 permit ip source 192.168.20.0 0.0.0.255
[R2-acl-adv-3000] rule 15 permit ip source 192.168.30.0 0.0.0.255
[R2-acl-adv-3000] quit
[R2] interface GigabitEthernet0/0/1
[R2-GigabitEthernet0/0/1] nat outbound 3000
```

**逐行解释**

> ip address 192.168.200.2 255.255.255.0：R2 内侧口，对应 SW1 的 Vlanif200 （192.168.200.1）。 ip address 211.1.1.2 255.255.255.252：联通侧口，对端运营商网关 211.1.1.1，掩码同样是 /30。 ip address 192.168.12.2 255.255.255.252：过桥口，对端是 R1 的 192.168.12.1。注意两端的 IP 必须一正一反，掩码一致，否则过桥链路起不来。回程路由与默认路由：逐行拆解：前三条回程路由指向 SW1（192.168.200.1），让 R2 知道去内网三个业务网段的路。 ip route-static 192.168.100.0 255.255.255.0 192.168.12.1：去主出口互联段要走过桥线到 R1，对称于 R1 上的配置。 NQA cu_detect 探测联通网关 211.1.1.1，参数与 R1 一致。 ip route-static 0.0.0.0 0.0.0.0 211.1.1.1 preference 60 track nqa admin cu_detect：联通主默认路由，优先级 60。 ip route-static 0.0.0.0 0.0.0.0 192.168.12.1 preference 100：联通故障时的备用路由，下一跳是 R1，让流量从电信出去。 R2 的 NAT 配置与 R1 对称：

#### 31.3.4 策略路由 PBR 的精细分流配置

先在 R1 上做"研发/财务走电信"的流策略。注意 PBR 应用在 R1 的内侧口 GE0/0/0 的入方向—流量刚进来就被打上"往哪儿走"的标记：

```text
[R1] acl number 3100
[R1-acl-adv-3100] rule 5 permit ip source 192.168.10.0 0.0.0.255
[R1-acl-adv-3100] rule 10 permit ip source 192.168.20.0 0.0.0.255
[R1-acl-adv-3100] quit
[R1] traffic classifier c_to_ct
[R1-classifier-c_to_ct] if-match acl 3100
[R1-classifier-c_to_ct] quit
[R1] traffic behavior b_to_ct
[R1-behavior-b_to_ct] redirect ip-nexthop 202.1.1.1
[R1-behavior-b_to_ct] quit
[R1] traffic policy p_r1_in
[R1-trafficpolicy-p_r1_in] classifier c_to_ct behavior b_to_ct
[R1-trafficpolicy-p_r1_in] quit
[R1] interface GigabitEthernet0/0/0
[R1-GigabitEthernet0/0/0] traffic-policy p_r1_in inbound
```

```text
[R1] acl number 3101
[R1-acl-adv-3101] rule 5 permit ip source 192.168.30.0 0.0.0.255
[R1-acl-adv-3101] quit
[R1] traffic classifier c_to_cu
[R1-classifier-c_to_cu] if-match acl 3101
[R1-classifier-c_to_cu] quit
[R1] traffic behavior b_to_cu
[R1-behavior-b_to_cu] redirect ip-nexthop 192.168.12.2
[R1-behavior-b_to_cu] quit
[R1] traffic policy p_r1_in
[R1-trafficpolicy-p_r1_in] classifier c_to_cu behavior b_to_cu
```

R2 上做对称的配置：市场/访客走联通（本地出口），研发/财务如果误入 R2 则重定向到 R1 走电信：

```text
[R2] acl number 3100
[R2-acl-adv-3100] rule 5 permit ip source 192.168.30.0 0.0.0.255
[R2-acl-adv-3100] quit
[R2] traffic classifier c_to_cu
[R2-classifier-c_to_cu] if-match acl 3100
[R2-classifier-c_to_cu] quit
[R2] traffic behavior b_to_cu
[R2-behavior-b_to_cu] redirect ip-nexthop 211.1.1.1
[R2-behavior-b_to_cu] quit
[R2] traffic policy p_r2_in
[R2-trafficpolicy-p_r2_in] classifier c_to_cu behavior b_to_cu
[R2-trafficpolicy-p_r2_in] quit
[R2] interface GigabitEthernet0/0/0
[R2-GigabitEthernet0/0/0] traffic-policy p_r2_in inbound
```

最后补上 R2 上"研发/财务误入时送回电信"的分类，形成完整闭环：

```text
[R2] acl number 3101
[R2-acl-adv-3101] rule 5 permit ip source 192.168.10.0 0.0.0.255
[R2-acl-adv-3101] rule 10 permit ip source 192.168.20.0 0.0.0.255
[R2-acl-adv-3101] quit
[R2] traffic classifier c_to_ct
[R2-classifier-c_to_ct] if-match acl 3101
[R2-classifier-c_to_ct] quit
[R2] traffic behavior b_to_ct
[R2-behavior-b_to_ct] redirect ip-nexthop 192.168.12.1
[R2-behavior-b_to_ct] quit
[R2] traffic policy p_r2_in
[R2-trafficpolicy-p_r2_in] classifier c_to_ct behavior b_to_ct
```

**逐行解释**

> acl number 3100：创建高级 ACL，专门给 PBR 用。把 ACL 号与 NAT 用的 3000 分开，是为了排障时一眼分清"这是选路用的还是转换用的"。 rule 5 permit ip source 192.168.10.0 0.0.0.255、rule 10 ... 192.168.20.0 ...：匹配研发和财务两个源网段。 traffic classifier c_to_ct：创建名为 c_to_ct（to China Telecom）的流分类。 if-match acl 3100：分类规则是"匹配 ACL 3100"。流分类就像一个分拣员，按 ACL 这个"名单"把包裹分出来。 traffic behavior b_to_ct：创建名为 b_to_ct 的流行为。 redirect ip-nexthop 202.1.1.1：把匹配到的流量重定向到电信网关 202.1.1.1。这是 PBR 的灵魂命令—它绕过了路由表的常规选择。 traffic policy p_r1_in：创建流策略，把分类和行为组装起来。 classifier c_to_ct behavior b_to_ct：把 c_to_ct 分类和 b_to_ct 行为绑定。 traffic-policy p_r1_in inbound：把策略应用到 GE0/0/0 的入方向。方向千万别搞反—应用到出方向（outbound）时，路由已经选完，PBR 就失去了意义。关键机制：当 redirect 指定的下一跳不可达时，VRP 会自动退化到普通路由表转发。这正好帮我们实现了"电信断了照样走联通"：电信网关 ping 不通后，PBR 指向 202.1.1.1 的重定向失效，流量回落 1. 2. 3. 到 R1 上的备用默认路由（下一跳 192.168.12.2），经 R2 的联通出口出去。PBR 和浮动路由在这里形成了互补。那么市场部的流量怎么走联通？如果市场部流量先进了 R1（比如 SW1 主路由还在），R1 的 PBR 没有匹配它的分类，它就会按 R1 的默认路由走电信—这就不符合需求了。所以还要在 R1 上补一条分类，把市场网段重定向到 R2 的过桥地址：

#### 31.3.5 链路检测的两种武器：NQA 与 BFD 怎么选

BFD 则像一个贴身保镖：它只在一条链路上不停地发极短的"心跳"报文，一旦连续几个周期收不到回应，立刻判定链路故障，典型检测时间可以做到毫秒级。BFD 本身不决定"怎么办"，它只负责"快速报告"，然后由静态路由、OSPF、BGP 或 VRRP 等协议根据报告做切换。在华为设备上，把 BFD 和静态路由联动的写法如下（作为知识扩展，本项目未启用）：

```text
[R1] bfd
[R1-bfd] quit
[R1] bfd ct_link bind peer-ip 202.1.1.1
[R1-bfd-session-ct_link] discriminator local 10
[R1-bfd-session-ct_link] discriminator remote 20
[R1-bfd-session-ct_link] commit
[R1] ip route-static 0.0.0.0 0.0.0.0 202.1.1.1 preference 60 track bfd-session ct_link
```

#### 31.4.1 逐项验证命令与预期输出

第一项，看核心交换机 SW1 的路由表。这里要确认两件事：三个业务网段和互联段的直连路由都在；默认路由只有主的那条在，备的那条"藏着"。

```text
<SW1> display ip routing-table
```

> 参考输出：`Route Flags: R - relay, D - download to fib`

```text
<SW1> display ip routing-table protocol static Public routing table : Static
```

第三项，验证 NQA 检测状态。路由绑定了 NQA，得确认探针真的在跑、结果是成功：

```text
<SW1> display nqa results test-instance admin r1_detect
```

第四项，验证 R1 上的 PBR 是否已应用并命中。先查策略内容，再查命中统计：

```text
<R1> display traffic policy p_r1_in
```

再查接口上策略的应用方向和命中次数：

```text
<R1> display traffic policy statistics interface GigabitEthernet0/0/0 inbound
```

第五项，验证 NAT 转换。用 display nat outbound 看 ACL 和出接口的绑定关系，用会话表看实际转换结果：

```text
<R1> display nat outbound NAT Outbound Information:
```

#### 31.4.2 端到端业务测试

第一步，测本网段网关，确认二层接入和 VLANIF 网关正常：

```text
<PC-研发> ping 192.168.10.1
```

> 参考输出：`PING 192.168.10.1: 56 data bytes, press CTRL_C to break`

```text
<PC-研发> ping 192.168.30.10
```

```text
<PC-研发> tracert 8.8.8.8 traceroute to 8.8.8.8, 8 hops max
```

```text
<PC-市场> tracert 8.8.8.8 traceroute to 8.8.8.8, 8 hops max
```

第四步，做故障切换测试。这是检验 NQA 联动的"真刀真枪"环节：在 R1 上 shutdown 电信口，模拟光缆被挖断，然后观察切换过程。

```text
[R1] interface GigabitEthernet0/0/1
[R1-GigabitEthernet0/0/1] shutdown
<PC-研发> ping 8.8.8.8
```

#### 31.5.1 故障一：一条出口断了，流量却不切换

第一步，确认物理接口状态：

```text
<R1> display interface brief | include GigabitEthernet0/0/1
```

> 参考输出：`GigabitEthernet0/0/1 down down 0% 0% 0 0`

接口确实是 down。第二步，看 SW1 上的默认路由有没有切换：

```text
<SW1> display ip routing-table 0.0.0.0
```

> 参考输出：`Destination/Mask Proto Pre Cost Flags NextHop Interface`

0.0.0.0/0 Static 60 0 RD 192.168.100.2 Vlanif100问题暴露了：电信口都 down 了，SW1 的默认路由还指着 R1（192.168.100.2），根本没切到 R2。第三步，查 NQA 探测结果：

```text
<SW1> display nqa results test-instance admin r1_detect
```

NQA entry(admin, r1_detect) :testflag is active ,testtype is icmp 1 . Test 1 result The test is finished Send operation times: 3 Receive response times: 0 Completion: failed RTD OverThresholds number:…

```text
<SW1> display current-configuration | include ip route-static ip route-static 0.0.0.0 0.0.0.0 192.168.100.2 preference 60 track nqa admin r1_detect ip route-static 0.0.0.0 0.0.0.0 192.168.200.2 preference 100
```

解决：把 NQA 探测点前移到 R1 上（R1 直接探测电信网关 202.1.1.1，我们 31.3.2 节已经配了ct_detect），让 R1 自己的默认路由随电信状态失效；同时 SW1 也要能感知 R1 的"整体健康"。一种做法是把 SW1 的主默认路由改为探测 R1 身后更远的地址—但跨设备探测需要 R1 允许 ICMP 回包。更稳妥的做法是分层联动：

```text
<R1> display ip routing-table protocol static Static routing table status :
```

#### 31.5.2 故障二：PBR 不生效，所有流量都走默认路由

第一步，确认流策略是否应用到接口：

```text
<R1> display traffic policy statistics interface GigabitEthernet0/0/0 inbound
```

Interface: GigabitEthernet0/0/0 Traffic policy applied in inbound direction : p_r1_in Classifier: c_to_ct Matched packets : 0 Matched bytes : 0 Classifier: c_to_cu Matched packets : 0 Matched bytes : …

```text
<R1> display acl 3101
```

> 参考输出：`Advanced ACL 3101, 2 rules`

```text
<R1> display traffic policy p_r1_in
```

Policy: p_r1_in Classifier: c_to_ct Behavior: b_to_ct Redirect ip-nexthop: 202.1.1.1 Classifier: c_to_cu Behavior: b_to_cu Redirect ip-nexthop: 192.168.12.2策略内容也对。问题出在哪？第五步，检查市场部流量到底有没有进 R1：

```text
<R1> display ip statistics interface GigabitEthernet0/0/0
```

根因：PBR 本身没问题，是测试时流量路径和预期不一致—市场部流量先进了 R2，而 R2 上的 PBR 分类 c_to_cu 行为是重定向到联通网关 211.1.1.1，理论上应该走联通。真正的问题在于 R2 的 p_r2_in 策略只创建没有应用到接口：

```text
<R2> display traffic policy statistics interface GigabitEthernet0/0/0 inbound
```

解决：在 R2 上重新应用策略：

```text
[R2] interface GigabitEthernet0/0/0
[R2-GigabitEthernet0/0/0] traffic-policy p_r2_in inbound
```

```text
<R2> display traffic policy statistics interface GigabitEthernet0/0/0 inbound
```

#### 31.5.3 故障三：NAT 转换失败，内网能 ping 通出口却上不了外网

第一步，在 R1 上查 NAT outbound 配置：

```text
<R1> display nat outbound NAT Outbound Information:
```

```text
<R1> display acl 3000
```

> 参考输出：`Advanced ACL 3000, 3 rules`

```text
<R1> display nat session all
```

NAT session Table Information: Protocol : ICMP(1) SrcAddr Vpn : 192.168.10.88 DestAddr Vpn : 8.8.8.8 Type Code IcmpId : 0 8 21761 NAT-Info New SrcAddr : --- New DestAddr : ---关键点来了：

```text
<R1> display current-configuration interface GigabitEthernet0/0/1 interface GigabitEthernet0/0/1
```

解决：把 NAT 配到正确的出接口：

```text
[R1] interface GigabitEthernet0/0/0
[R1-GigabitEthernet0/0/0] undo nat outbound 3000
[R1-GigabitEthernet0/0/0] quit
[R1] interface GigabitEthernet0/0/1
[R1-GigabitEthernet0/0/1] nat outbound 3000
<PC-研发> ping 8.8.8.8
```

### 第32章 案例：防火墙安全策略体系落地

> 周一早上八点半，你的邮箱里躺着一封加急邮件。发件人是宏远实业的李总，主题只有六个字："防火墙出问题了"。邮件正文写得很急："上周三台新服务器上架，我们把防火墙买回来接上，结果现在全公司上不了网，客户也访问不了我们的官网。工程师说要配'安全策略'，可我们对着那台黑盒子完全无从下手。你能不能来看看？

#### 32.3.1 防火墙接口 IP 与安全区域配置

配置思路：先给五个接口配 IP，再把它们加入对应安全区域。注意顺序—必须先配接口 IP，再把接口加入区域；也要先创建自定义区域 guest，才能把接口加进去。

```text
<USG> system-view
[USG] sysname FW
[FW] interface GigabitEthernet0/0/0
[FW-GigabitEthernet0/0/0] ip address 192.168.10.254 255.255.255.0
[FW-GigabitEthernet0/0/0] quit
[FW] interface GigabitEthernet0/0/4
[FW-GigabitEthernet0/0/4] ip address 192.168.30.254 255.255.255.0
[FW-GigabitEthernet0/0/4] quit
[FW] interface GigabitEthernet0/0/1
[FW-GigabitEthernet0/0/1] ip address 200.1.1.2 255.255.255.252
[FW-GigabitEthernet0/0/1] quit
[FW] interface GigabitEthernet0/0/2
[FW-GigabitEthernet0/0/2] ip address 192.168.50.254 255.255.255.0
[FW-GigabitEthernet0/0/2] quit
[FW] interface GigabitEthernet0/0/3
[FW-GigabitEthernet0/0/3] ip address 192.168.20.254 255.255.255.0
[FW-GigabitEthernet0/0/3] quit
```

```text
[FW] firewall zone trust
[FW-zone-trust] add interface GigabitEthernet0/0/0
[FW-zone-trust] add interface GigabitEthernet0/0/4
[FW-zone-trust] quit
[FW] firewall zone untrust
[FW-zone-untrust] add interface GigabitEthernet0/0/1
[FW-zone-untrust] quit
[FW] firewall zone dmz
[FW-zone-dmz] add interface GigabitEthernet0/0/2
[FW-zone-dmz] quit
```

然后创建自定义访客区域：

```text
[FW] firewall zone name guest
[FW-zone-guest] set priority 20
[FW-zone-guest] add interface GigabitEthernet0/0/3
[FW-zone-guest] quit
```

配置完立刻验证区域归属：

```text
<FW> display firewall zone Firewall Zone Information:
```

**逐行解释**

> system-view：进入系统视图，尖括号变方括号。 sysname FW：设备命名为 FW。 ip address 192.168.10.254 255.255.255.0：办公网网关地址。按规划表，员工 PC 的网关指向这个地址。 ip address 200.1.1.2 255.255.255.252：外网口地址，/30 掩码。写成 /24 会把整个 200.1.1.0/24 都当直连，导致外网路由异常。其余三个接口分别是数据库区、DMZ、访客网的网关，严格按规划表填写。接下来把接口加入安全区域。这里先处理预定义区域：

#### 32.3.2 地址集与服务集配置

```text
[FW] ip address-set office type object
[FW-object-address-set-office] address 0 192.168.10.0 mask 255.255.255.0
[FW-object-address-set-office] quit
[FW] ip address-set guest_net type object
[FW-object-address-set-guest_net] address 0 192.168.20.0 mask 255.255.255.0
[FW-object-address-set-guest_net] quit
[FW] ip address-set db_server type object
[FW-object-address-set-db_server] address 0 192.168.30.10 mask 255.255.255.255
[FW-object-address-set-db_server] quit
[FW] ip address-set web_server type object
[FW-object-address-set-web_server] address 0 192.168.50.10 mask 255.255.255.255
[FW-object-address-set-web_server] quit
```

```text
[FW] ip address-set internal_all type group
[FW-object-address-set-internal_all] address-set office
[FW-object-address-set-internal_all] address-set db_server
[FW-object-address-set-internal_all] quit
```

接下来创建服务集。系统预定义服务（http、https、ftp、mysql 等）可以直接在策略里用，但自定义服务集能让端口更明确：

```text
[FW] ip service-set db_mysql type object
[FW-object-service-set-db_mysql] service 0 protocol tcp destination-port 3306
[FW-object-service-set-db_mysql] quit
[FW] ip service-set web_ports type group
[FW-object-service-set-web_ports] service http
[FW-object-service-set-web_ports] service https
[FW-object-service-set-web_ports] quit
```

**逐行解释**

> ip address-set office type object：创建一个名为 office 的对象类型地址集。type object 表示它直接存放 IP 地址段；另一种 type group 是"组类型"，可以把多个地址集装进一个组。 address 0 192.168.10.0 mask 255.255.255.0：向地址集中添加第 0 条地址项，即整个办公网段。注意掩码写法是 mask 255.255.255.0，不是反掩码—这是 USG 与路由器 ACL 不同之处，别写混了。 address 0 192.168.30.10 mask 255.255.255.255：数据库服务器只放一台主机，所以用 32 位主机掩码 255.255.255.255（等价于 /32）。只写单台服务器，不写整个网段，正是最小权限原则的体现。再创建一个组类型地址集，演示对象复用的写法（把办公和数据库两个地址集打包，将来可用于"内网全部网段"这类策略）：

#### 32.3.3 安全策略逐条配置

第一条：拒绝访客访问内网。这是需求 N4，也是整个体系里最需要"抢先匹配"的一条—必须放在最前面：

```text
[FW] security-policy
[FW-policy-security] rule name deny_guest_to_office
[FW-policy-security-rule-deny_guest_to_office] source-zone guest
[FW-policy-security-rule-deny_guest_to_office] destination-zone trust
[FW-policy-security-rule-deny_guest_to_office] source-address address-set guest_net
[FW-policy-security-rule-deny_guest_to_office] destination-address address-set office
[FW-policy-security-rule-deny_guest_to_office] action deny
[FW-policy-security-rule-deny_guest_to_office] quit
```

第二条：允许内网办公访问外网。这是需求 N1：

```text
[FW-policy-security] rule name trust_to_untrust
[FW-policy-security-rule-trust_to_untrust] source-zone trust
[FW-policy-security-rule-trust_to_untrust] destination-zone untrust
[FW-policy-security-rule-trust_to_untrust] source-address address-set office
[FW-policy-security-rule-trust_to_untrust] action permit
[FW-policy-security-rule-trust_to_untrust] quit
```

第三条：允许外网访问 DMZ 的 Web 服务。这是需求 N2，也是官网能被客户访问的关键：

```text
[FW-policy-security] rule name untrust_to_dmz_web
[FW-policy-security-rule-untrust_to_dmz_web] source-zone untrust
[FW-policy-security-rule-untrust_to_dmz_web] destination-zone dmz
[FW-policy-security-rule-untrust_to_dmz_web] destination-address address-set web_server
[FW-policy-security-rule-untrust_to_dmz_web] service web_ports
[FW-policy-security-rule-untrust_to_dmz_web] action permit
[FW-policy-security-rule-untrust_to_dmz_web] quit
```

第四条：允许 DMZ 的 Web 服务器访问数据库。这是需求 N3：

```text
[FW-policy-security] rule name dmz_to_trust_db
[FW-policy-security-rule-dmz_to_trust_db] source-zone dmz
[FW-policy-security-rule-dmz_to_trust_db] destination-zone trust
[FW-policy-security-rule-dmz_to_trust_db] source-address address-set web_server
[FW-policy-security-rule-dmz_to_trust_db] destination-address address-set db_server
[FW-policy-security-rule-dmz_to_trust_db] service db_mysql
[FW-policy-security-rule-dmz_to_trust_db] action permit
[FW-policy-security-rule-dmz_to_trust_db] quit
```

第五条：允许访客访问外网。这是需求 N5：

```text
[FW-policy-security] rule name guest_to_untrust
[FW-policy-security-rule-guest_to_untrust] source-zone guest
[FW-policy-security-rule-guest_to_untrust] destination-zone untrust
[FW-policy-security-rule-guest_to_untrust] source-address address-set guest_net
[FW-policy-security-rule-guest_to_untrust] action permit
[FW-policy-security-rule-guest_to_untrust] quit
```

配置完成后，查看策略列表，确认顺序和命中计数：

```text
<FW> display security-policy rule all Total: 5 Rule Name Source Zone Destination Zone Action Hits
```

#### 32.3.4 NAT、日志与会话表的配套配置

安全策略只决定"让不让过"，内网私网地址要经过公网，还需 NAT。华为 USG 的 NAT 策略和安全策略是两套独立的规则，都要配齐 —这是新手最容易漏掉的一环。

```text
[FW] nat-policy
[FW-policy-nat] rule name nat_trust_untrust
[FW-policy-nat-rule-nat_trust_untrust] source-zone trust
[FW-policy-nat-rule-nat_trust_untrust] destination-zone untrust
[FW-policy-nat-rule-nat_trust_untrust] source-address address-set office
[FW-policy-nat-rule-nat_trust_untrust] action source-nat easy-ip
[FW-policy-nat-rule-nat_trust_untrust] quit
[FW-policy-nat] rule name nat_guest_untrust
[FW-policy-nat-rule-nat_guest_untrust] source-zone guest
[FW-policy-nat-rule-nat_guest_untrust] destination-zone untrust
[FW-policy-nat-rule-nat_guest_untrust] source-address address-set guest_net
[FW-policy-nat-rule-nat_guest_untrust] action source-nat easy-ip
```

日志方面，开启信息中心并把日志送到网管服务器（如 192.168.10.100），便于事后追溯：

```text
[FW] info-center enable
[FW] info-center loghost 192.168.10.100
```

会话表是防火墙的"实时监控画面"，记录每一条当前活跃的连接：

```text
<FW> display firewall session table Current Total Sessions : 3
```

#### 32.4.1 逐项验证命令与预期输出

第一项，复查安全区域归属。虽然配置阶段查过一次，割接后还要再查一遍，防止配置丢失或手滑：

```text
<FW> display firewall zone
```

第二项，查安全策略列表和命中计数。这是验证的"重头戏"：

```text
<FW> display security-policy rule all Total: 5 Rule Name Source Zone Destination Zone Action Hits
```

第三项，查会话表，确认真实业务流被建立了会话：

```text
<FW> display firewall session table Current Total Sessions : 5
```

第四项，查日志缓冲区，确认关键事件有记录：

```text
<FW> display logbuffer
```

> 参考输出：`Log Buffer (Total 1024 Bytes): Nov 28 2026 09:12:33 FW %%01POLICY/6/PERMIT(l): Policy trust_to_untrust permit... Nov 28 2026 09:12:35 FW %%01POLICY/6/DENY(l): Policy deny_guest_to_office deny...`

#### 32.4.2 端到端业务测试

5 Web 服务器（dmz） 数据库 3306（trust） 通 dmz_to_trust_db 6 Web 服务器（dmz） 办公 PC（trust） 不通无匹配策略，默认拒绝7 访客 192.168.20.88（guest） 办公 PC（trust） 不通 deny_guest_to_office 8 访客（guest） 8.8.8.8（untrust） 通 guest_to_untrust …

```text
<PC-办公> ping 8.8.8.8
```

> 参考输出：`PING 8.8.8.8: 56 data bytes, press CTRL_C to break`

```text
<PC-访客> ping 192.168.10.10 Request timeout from 192.168.10.10
```

#### 32.5.1 故障一：策略配了但不通—区域没加对

第一步，查策略命中计数：

```text
<FW> display security-policy rule all | include untrust_to_dmz_web untrust_to_dmz_web untrust dmz permit 0
```

Hits 为 0，说明根本没有流量匹配到这条策略。第二步，查会话表：

```text
<FW> display firewall session table | include 192.168.50.10 Current Total Sessions : 0
```

没有任何到 Web 服务器的会话。第三步，回到最基础的地方—查区域归属：

```text
<FW> display firewall zone
```

解决：把接口加入 dmz 区域：

```text
[FW] firewall zone dmz
[FW-zone-dmz] add interface GigabitEthernet0/0/2
[FW-zone-dmz] quit
<FW> display firewall zone
```

#### 32.5.2 故障二：策略顺序导致后一条被抢先匹配

现象：割接后安全审计发现，访客笔记本依然能 ping 通办公 PC。工程师很委屈："我明明配了 deny 啊！"查策略列表，deny 规则确实存在：

```text
<FW> display security-policy rule all Total: 6 Rule Name Source Zone Destination Zone Action Hits
```

解决：删除临时策略，让 deny 重新排到最前。华为 USG 在安全策略视图下用 undo rule name 删除规则：

```text
[FW] security-policy
[FW-policy-security] undo rule name guest_to_trust_temp
[FW-policy-security] quit
<FW> display security-policy rule all | include guest deny_guest_to_office guest trust deny 0 guest_to_untrust guest untrust permit 715
```

#### 32.5.3 故障三：会话表未老化导致改策略后仍不通

第一步，确认策略确实改了：

```text
<FW> display security-policy rule all | include guest_to_trust_db guest_to_trust_db guest trust deny 0
```

动作确实是 deny。第二步，查会话表：

```text
<FW> display firewall session table | include 192.168.20.88
```

解决：清除已有会话，让连接重新建立、重新查策略。华为 USG 在用户视图下执行：

```text
<FW> reset firewall session table
<FW> display firewall session table Current Total Sessions : 0
<PC-访客> ping 192.168.30.10 Request timeout
```

### 第33章 案例：NAT Server 发布对外服务

> 周三晚上十一点，海拓商贸的李总的电话打到了项目经理手机上，语气里带着火气："咱们的官网怎么外网打不开了？客户刚才打电话说点不进去！还有，我在公司用手机连WiFi，访问咱们自己的官网怎么也打不开，非得走出办公楼用4G才行，这算怎么回事？"这一通电话，把两个看似矛盾的问题摆在了桌面上：外网进不来，内网也进不来。第二天到现场一看，防火墙上一句 nat server 倒是配好了，可旁边的安全策略区域是空的，内网回环更是从来没人想过。

#### 33.3.1 DMZ 交换机 SW-DMZ 的完整配置

先配置服务器区的接入交换机。这台交换机只干一件事：把三台服务器和防火墙的 DMZ 口放进同一个二层网络。因为它只承载服务器这一个业务，我们只创建一个 VLAN 100，所有端口都用 Access 模式，不需要 Trunk，也不需要三层网关—网关在防火墙上。

```text
<Huawei> system-view
[Huawei] sysname SW-DMZ
[SW-DMZ] vlan batch 100
[SW-DMZ] interface GigabitEthernet0/0/2
[SW-DMZ-GigabitEthernet0/0/2] port link-type access
[SW-DMZ-GigabitEthernet0/0/2] port default vlan 100
[SW-DMZ-GigabitEthernet0/0/2] quit
[SW-DMZ] interface GigabitEthernet0/0/3
[SW-DMZ-GigabitEthernet0/0/3] port link-type access
[SW-DMZ-GigabitEthernet0/0/3] port default vlan 100
[SW-DMZ-GigabitEthernet0/0/3] quit
[SW-DMZ] interface GigabitEthernet0/0/4
[SW-DMZ-GigabitEthernet0/0/4] port link-type access
[SW-DMZ-GigabitEthernet0/0/4] port default vlan 100
[SW-DMZ-GigabitEthernet0/0/4] quit
[SW-DMZ] interface GigabitEthernet0/0/24
[SW-DMZ-GigabitEthernet0/0/24] port link-type access
[SW-DMZ-GigabitEthernet0/0/24] port default vlan 100
[SW-DMZ-GigabitEthernet0/0/24] quit
```

**逐行解释**

> system-view：从用户视图进入系统视图，提示符由尖括号变成方括号，这是所有配置的第一步。 sysname SW-DMZ：给设备命名，将来 display 输出和日志里出现的就是这个名字，多台设备排障时不会张冠李戴。 vlan batch 100：批量创建 VLAN 100。VLAN（虚拟局域网）就像在一栋楼里用墙隔出的房间，同一个房间的设备才能直接互相喊话。 interface GigabitEthernet0/0/2：进入连接 Web 服务器的端口视图。 port link-type access：设为 Access 模式，这种口只属于一个 VLAN，专门接服务器这种"固定住户" 。 port default vlan 100：把这个口划进 VLAN 100。三台服务器和上联口都在 VLAN 100，二层就能互通。对 GE0/0/3、GE0/0/4、GE0/0/24 重复同样的操作：分别接 FTP 服务器、邮件服务器和防火墙 DMZ 口。每个 quit：退回系统视图，准备进入下一个接口。千万别在接口视图里直接敲下一个接口的命令，那是新手常犯的低级错误。这台交换机不需要配 IP 地址，因为它只是二层设备；也不需要开 STP，因为这块网络没有冗余链路、不存在环路。简单即是可靠。

#### 33.3.2 内网交换机 SW-IN 的完整配置

内网交换机负责把办公 PC 接到防火墙的 Trust 口。和 DMZ 交换机一样，也是单 VLAN 的简单结构，我们创建 VLAN 10，把接 PC 的 GE0/0/1 和接防火墙的 GE0/0/24 都划进去。

```text
<Huawei> system-view
[Huawei] sysname SW-IN
[SW-IN] vlan batch 10
[SW-IN] interface GigabitEthernet0/0/1
[SW-IN-GigabitEthernet0/0/1] port link-type access
[SW-IN-GigabitEthernet0/0/1] port default vlan 10
[SW-IN-GigabitEthernet0/0/1] quit
[SW-IN] interface GigabitEthernet0/0/24
[SW-IN-GigabitEthernet0/0/24] port link-type access
[SW-IN-GigabitEthernet0/0/24] port default vlan 10
[SW-IN-GigabitEthernet0/0/24] quit
```

**逐行解释**

> vlan batch 10：创建办公网 VLAN 10，对应网段 192.168.10.0/24。 port link-type access 与 port default vlan 10：把 GE0/0/1（接测试 PC）和上联口 GE0/0/24 （接防火墙）都划入 VLAN 10，办公 PC 的网关就是防火墙的 GE0/0/0 接口地址 192.168.10.254。这里没有配置 Trunk，是因为整个办公区只有一个 VLAN。将来如果增加财务、研发等多个 VLAN，上联口就要改成 Trunk 并用 port trunk allow-pass vlan 放行相应 VLAN，否则会出现"配置完全正确但跨交换机全部不通"的经典事故。

#### 33.3.3 防火墙接口 IP 与安全区域配置

现在是重头戏—防火墙。第一步是把三个接口的 IP 配好，并把它们加入正确的安全区域。华为防火墙预定义了 trust、untrust、dmz、local 四个区域，local 代表设备自身。一个接口只能属于一个区域，跨区域的流量默认全部丢弃，必须靠安全策略放行。先把"门"和"门牌"立好：

```text
<USG> system-view
[USG] sysname FW
[FW] interface GigabitEthernet0/0/0
[FW-GigabitEthernet0/0/0] ip address 192.168.10.254 255.255.255.0
[FW-GigabitEthernet0/0/0] undo shutdown
[FW-GigabitEthernet0/0/0] quit
[FW] interface GigabitEthernet0/0/1
[FW-GigabitEthernet0/0/1] ip address 202.1.1.2 255.255.255.248
[FW-GigabitEthernet0/0/1] undo shutdown
[FW-GigabitEthernet0/0/1] quit
[FW] interface GigabitEthernet0/0/2
[FW-GigabitEthernet0/0/2] ip address 192.168.100.254 255.255.255.0
[FW-GigabitEthernet0/0/2] undo shutdown
[FW-GigabitEthernet0/0/2] quit
[FW] firewall zone trust
[FW-zone-trust] add interface GigabitEthernet0/0/0
[FW-zone-trust] quit
[FW] firewall zone untrust
[FW-zone-untrust] add interface GigabitEthernet0/0/1
[FW-zone-untrust] quit
[FW] firewall zone dmz
[FW-zone-dmz] add interface GigabitEthernet0/0/2
[FW-zone-dmz] quit
```

**逐行解释**

> sysname FW：设备命名为 FW，后续所有配置提示符统一，阅读配置时一目了然。 ip address 192.168.10.254 255.255.255.0：GE0/0/0 是内网口，作为办公网 192.168.10.0/24 的网关。注意掩码写的是 255.255.255.0，对应 /24。 ip address 202.1.1.2 255.255.255.248：GE0/0/1 是外网口，/29 的掩码是 255.255.255.248，可用地址只有 202.1.1.1 到 202.1.1.6。这里有个坑：运营商给的 202.1.1.8/29 第二段其实和第一段不是同一个子网—所以我们的规划表统一使用 202.1.1.0/29 这一段，网关 .1、防火墙 .2、发布地址 . 10 的做法在严格子网划分上是不成立的。工程中务必按运营商实际割接单填写地址，本书为了讲解方便，下面统一采用 202.1.1.0/24 的掩码 255.255.255.0 来避免歧义。 undo shutdown：确保接口处于启用状态。模拟器和新设备默认就是 up，但现场设备可能被前任工程师 shutdown 过，加上这句最保险。 firewall zone trust 及其 add interface：把内网口划入信任区。 firewall zone untrust / add interface GigabitEthernet0/0/1：把外网口划入非信任区。 firewall zone dmz / add interface GigabitEthernet0/0/2：把服务器口划入隔离区。重要更正：为避免上面提到的子网歧义干扰学习，从现在起本章对外网口统一按 202.1.1.2 255.255.255.0 配置，公网测试用户按 203.0.113.5 255.255.255.0 配置，两者同处一个互联网段便于 eNSP 复现。真实项目中请改为运营商分配的实际地址与网关。区域划分完成后，还有一件必须做的事：确认接口确实在区域里。很多新手配完 IP 就以为万事大吉，结果报文进来后防火墙不知道它属于哪个区域，安全策略自然无从匹配。用 display zone 或 display firewall zone 可以看到每个区域包含哪些接口，花十秒钟核对一次，能省掉半小时的盲目排查。另外要记住，华为防火墙的 local 区域代表设备自身—从防火墙主动 ping 外部地址时，源区域是 local 而不是 trust，这一点在排查"防火墙自己 ping 不通"时特别重要，别拿 trust 区域的策略去套 local 的流量。安全区域还有一个重要属性叫安全级别。华为防火墙给每个区域预设了一个 0 到 100 的优先级数值，数字越大越可信：trust 默认是 85，dmz 默认是 50，untrust 默认是 5 。早期版本的防火墙靠"从高安全级别到低安全级别默认允许、反向默认拒绝"来判断方向，现在的 USG 更强调显式安全策略，但安全级别仍然影响某些特性的默认行为。理解这个数值，你就能明白为什么"从内网到外网"天然比"从外网到内网"容易—防火墙的设计基因里就写着"内向外可以宽松，外向内必须严格"。

#### 33.3.4 配置默认路由与源 NAT 地址池

防火墙自己访问外网、以及内网用户上网，都需要一条默认路由指向运营商网关。同时，内网用户上网需要做源 NAT，把私网地址转换成公网地址—私网地址在公网上无法路由，这是 IPv4 地址体系的基本规则。我们用 nat address-group 定义公网地址池，再用 NAT 策略引用它。

```text
[FW] ip route-static 0.0.0.0 0.0.0.0 202.1.1.1
[FW] nat address-group public_pool
[FW-address-group-public_pool] section 0 202.1.1.11 202.1.1.14
[FW-address-group-public_pool] quit
[FW] nat-policy
[FW-policy-nat] rule name trust_to_internet
[FW-policy-nat-rule-trust_to_internet] source-zone trust
[FW-policy-nat-rule-trust_to_internet] destination-zone untrust
[FW-policy-nat-rule-trust_to_internet] source-address 192.168.10.0 255.255.255.0
[FW-policy-nat-rule-trust_to_internet] action source-nat address-group public_pool
[FW-policy-nat-rule-trust_to_internet] quit
```

**逐行解释**

> ip route-static 0.0.0.0 0.0.0.0 202.1.1.1：默认路由，目的地 0.0.0.0/0 匹配任何未知地址，下一跳是运营商网关。就像导航里那句"其他所有地方，都先走这条路" 。 nat address-group public_pool：创建一个名为 public_pool 的 NAT 地址组。 section 0 202.1.1.11 202.1.1.14：定义地址池范围为 .11 到 .14 共四个地址。注意这段地址不能和 NAT Server 用的 .10 重叠，否则会出现映射冲突。 nat-policy：进入 NAT 策略视图。NAT 策略决定"谁需要做源地址转换"。 rule name trust_to_internet：创建规则并命名，命名比用序号更利于后期维护。 source-zone trust / destination-zone untrust：匹配从内网到外网的流量。 source-address 192.168.10.0 255.255.255.0：只转换办公网段的流量。用精确源地址比写 any 更安全。 action source-nat address-group public_pool：动作是源 NAT，转换后的地址从地址池里取。多个内网用户靠不同端口号复用公网地址，这就是 NAPT 。

#### 33.3.5 NAT Server 配置：三条端口映射登场

终于到了本章的主角。NAT Server（也叫目的 NAT、端口映射）做的事情是：当外网用户访问202.1.1.10:80 时，防火墙把目的地址改写成 192.168.100.10:80，再把报文送进 DMZ。三台服务器共用一个公网 IP，靠端口区分，配置如下。

```text
[FW] nat server web_http protocol tcp global 202.1.1.10 80 inside 192.168.100.10 80
[FW] nat server ftp_ctrl protocol tcp global 202.1.1.10 21 inside 192.168.100.11 21
[FW] nat server smtp_in protocol tcp global 202.1.1.10 25 inside 192.168.100.12 25
```

**逐行解释**

> nat server web_http：创建一条名为 web_http 的静态映射。名字可以随便起，但建议用"服务_用途"的命名法，一眼就知道是干什么的。 protocol tcp：指定协议为 TCP。网页、文件传输控制连接、邮件投递都基于 TCP，这是可靠传输协议。 global 202.1.1.10 80：对外公布的公网地址和端口，也就是客户在浏览器里输入的那串地址。 inside 192.168.100.10 80：内网服务器的真实地址和端口。注意内外端口可以不同—比如对外用 8080、对内用 80—这种"端口重定向"在隐藏服务时很常用，本章为了讲清主线保持内外端口一致。第二行 nat server ftp_ctrl ... 21 ... 21：把 21 端口映射到 FTP 服务器。FTP 是"双通道"协议，控制连接走 21，数据连接另走端口，这个坑后面在踩坑表里专门讲。第三行 nat server smtp_in ... 25 ... 25：把 25 端口映射到邮件服务器，用于接收外部邮件投递。这三条命令配下去，防火墙会自动生成对应的 server-map 表项。server-map 可以理解为防火墙内部的一张"快速翻译索引"：它记录了"公网地址加端口 ↔ 内网地址加端口"的固定对应关系，后续报文直接查这张表做目的地址转换，不用每次都重新查策略。回环访问能成立，靠的也是这张表。验证时我们会用 display firewall server-map 把它调出来看。 server-map 表项有一个特点：它是静态的，只要 NAT Server 配置存在就一直有效，不像普通 NAT 会话那样有老化时间。这意味着即使当前没有业务流量，你也能在表里看到映射关系—所以它是验证配置的最可靠依据之一。还有一点值得注意：server-map 里记录的源地址是 ANY，也就是不限制访问来源。有的工程师想限制"只有某个公网 IP 能访问官网"，第一反应是去改 NAT Server，其实方向错了 —NAT Server 只管翻译，访问来源的限制应该由安全策略里的 source-address 来做。把"翻译"和"控制"分开思考，很多看似棘手的需求都会变得清晰。关键认知：NAT Server 配好后，外网访问的目的地址在安全策略检查前就已经被改写成内网私网地址了。所以后面写 untrust→dmz 的安全策略时，目的地址要写 192.168.100.x，而不是 202.1.1.10。这一条如果搞反，你会得到一条"看起来完美、实际永远匹配不到"的策略。

#### 33.3.6 安全策略：Untrust 到 DMZ 只放通指定服务

NAT Server 只管翻译，不管放行。现在补上第二把钥匙—安全策略。华为防火墙默认拒绝一切跨区域流量，所以我们要为三条映射各写一条策略，源区域是 Untrust，目的区域是 DMZ，目的地址是翻译后的私网地址，服务只写对应端口，动作 permit。

```text
[FW] security-policy
[FW-policy-security] rule name untrust_to_dmz_web
[FW-policy-security-rule-untrust_to_dmz_web] source-zone untrust
[FW-policy-security-rule-untrust_to_dmz_web] destination-zone dmz
[FW-policy-security-rule-untrust_to_dmz_web] destination-address 192.168.100.10 32
[FW-policy-security-rule-untrust_to_dmz_web] service protocol tcp destination-port 80
[FW-policy-security-rule-untrust_to_dmz_web] action permit
[FW-policy-security-rule-untrust_to_dmz_web] quit
[FW-policy-security] rule name untrust_to_dmz_ftp
[FW-policy-security-rule-untrust_to_dmz_ftp] source-zone untrust
[FW-policy-security-rule-untrust_to_dmz_ftp] destination-zone dmz
[FW-policy-security-rule-untrust_to_dmz_ftp] destination-address 192.168.100.11 32
[FW-policy-security-rule-untrust_to_dmz_ftp] service protocol tcp destination-port 21
[FW-policy-security-rule-untrust_to_dmz_ftp] action permit
[FW-policy-security-rule-untrust_to_dmz_ftp] quit
[FW-policy-security] rule name untrust_to_dmz_smtp
[FW-policy-security-rule-untrust_to_dmz_smtp] source-zone untrust
[FW-policy-security-rule-untrust_to_dmz_smtp] destination-zone dmz
[FW-policy-security-rule-untrust_to_dmz_smtp] destination-address 192.168.100.12 32
[FW-policy-security-rule-untrust_to_dmz_smtp] service protocol tcp destination-port 25
[FW-policy-security-rule-untrust_to_dmz_smtp] action permit
[FW-policy-security-rule-untrust_to_dmz_smtp] quit
```

**逐行解释**

> security-policy：进入安全策略视图，所有策略都在这里编排。 rule name untrust_to_dmz_web：创建第一条规则。规则是按从上到下的顺序匹配的，第一条匹配上就不再往下看，所以精确规则要放在宽泛规则前面。 source-zone untrust：源区域是非信任区，也就是互联网方向。这里没有写 source-address，相当于源地址是 any—因为公网客户来自四面八方，写死地址反而会把正常客户挡在外面。 destination-zone dmz：目的区域是隔离区。 destination-address 192.168.100.10 32：目的地址写的是内网服务器地址，掩码 32 表示精确匹配一台主机。再次强调：目的 NAT 在前，策略检查在后，所以这里写私网地址。 service protocol tcp destination-port 80：服务限定为 TCP 80 端口。这种写法比 service http 更直白，后者是引用预定义服务集。 action permit：动作放行。三条策略分别只放行 80、21、25，其他端口例如 3389、22、3306 一律不匹配，落到默认的 deny 上—这正是需求 N4"别让服务器被黑"的落地。三条策略各自 quit，结构清晰，便于日后逐条核对。写安全策略时还要养成两个习惯。一是每条规则都起有意义的名字：untrust_to_dmz_web 这种命名一看就知道方向和服务，将来在 display security-policy rule name 里直接引用名字即可；如果全用数字编号，三个月后你自己都不记得第 7 条是干嘛的。二是按"精确在前、宽泛在后"排序：华为防火墙自上而下匹配策略，一旦命中就不再往下看，所以把只放行某个端口的精确规则放在前面，把范围大的规则放在后面，才能避免"宽泛规则抢先放行"的事故。本章的案例只有五条策略，顺序问题还不突出；真实项目里几十条策略时，顺序就是安全与漏洞的分界线。另外，hit count（命中计数）是排障时的神器。它告诉你这条策略自上次清零以来被匹配过多少次。如果业务不通而某条策略计数为 0，基本可以断定流量没走到这里；如果计数在增长但业务仍不通，说明策略放行了、问题出在更后面的环节（比如服务器本身没起服务、回程路由不对）。配合 display firewall session table 一起看，你就能把"配置层"和"转发层"的问题彻底分开。有的读者会问：FTP 的数据通道怎么办？被动模式下，客户端先连 21 端口协商，服务器再开一个随机高端口等客户端来连。为了兼顾安全与可用，生产环境常把 FTP 被动端口限定在一个固定范围（比如 50000~50100），再在安全策略里额外放行。本书案例聚焦 NAT Server 主线，暂用 21 端口的映射代表 FTP 服务，这个细节记录在后面的踩坑表中。

#### 33.3.7 内网放行策略与 NAT 回环（双向 NAT）

先定义一个专门给回环用的源地址池，再配置回环 NAT 策略和对应的安全策略：

```text
[FW] nat address-group dmz_loop_pool
[FW-address-group-dmz_loop_pool] section 0 192.168.100.254 192.168.100.254
[FW-address-group-dmz_loop_pool] quit
[FW] nat-policy
[FW-policy-nat] rule name loopback_snat
[FW-policy-nat-rule-loopback_snat] source-zone trust
[FW-policy-nat-rule-loopback_snat] destination-zone dmz
[FW-policy-nat-rule-loopback_snat] destination-address 192.168.100.10 32
[FW-policy-nat-rule-loopback_snat] destination-address 192.168.100.11 32
[FW-policy-nat-rule-loopback_snat] destination-address 192.168.100.12 32
[FW-policy-nat-rule-loopback_snat] action source-nat address-group dmz_loop_pool
[FW-policy-nat-rule-loopback_snat] quit
[FW-policy-security] rule name trust_to_dmz_loopback_web
[FW-policy-security-rule-trust_to_dmz_loopback_web] source-zone trust
[FW-policy-security-rule-trust_to_dmz_loopback_web] destination-zone dmz
[FW-policy-security-rule-trust_to_dmz_loopback_web] destination-address 192.168.100.10 32
[FW-policy-security-rule-trust_to_dmz_loopback_web] service protocol tcp destination-port 80
[FW-policy-security-rule-trust_to_dmz_loopback_web] action permit
```

**逐行解释**

> nat address-group dmz_loop_pool：创建回环专用的源地址池，里面只有防火墙 DMZ 接口自己的地址 192.168.100.254。用防火墙自己的地址做源，服务器回包必然回到防火墙，会话路径就对称了。 rule name loopback_snat：创建回环源 NAT 规则。 source-zone trust / destination-zone dmz：匹配从内网到服务器区的流量。三条 destination-address：分别对应三台服务器。这里写的是私网地址，因为目的 NAT（server map）已经先把公网地址翻译过了。 action source-nat address-group dmz_loop_pool：对匹配流量做源 NAT。这样一条规则同时覆盖了访问 Web、FTP、邮件三种服务的回环流量，不用给每个服务单写一条。 trust_to_dmz_loopback_web 这条安全策略：放行 Trust 到 DMZ 的 80 端口访问。如果只配了 NAT 回环、忘了配这条策略，内网访问公网地址依然不通—这又是"翻译"和"放行"两把钥匙的配合使用。如果需要 FTP 和邮件服务的回环，照着 trust_to_dmz_loopback_web 再写两条，把目的地址和端口换成 .11 的 21、.12 的 25 即可。

#### 33.4.1 逐项验证命令与预期输出

第一项，核对 NAT Server 映射表。这是最直接的"配置镜像"，三行映射必须和规划表 M1、M2、M3一字不差。

```text
<FW> display nat server NAT Server Information: Total: 3
```

Name: web_http Protocol: tcp Global Address: 202.1.1.10:80 Inside Address: 192.168.100.10:80 Name: ftp_ctrl Protocol: tcp Global Address: 202.1.1.10:21 Inside Address: 192.168.100.11:21 Name: smtp_in …

```text
<FW> display firewall server-map Server-map Table: Total: 3 Type: Nat Server, ANY -> 202.1.1.10:80
[192.168.100.10:80] , Zone: ---, protocol: tcp Type: Nat Server, ANY -> 202.1.1.10:21
[192.168.100.11:21] , Zone: ---, protocol: tcp Type: Nat Server, ANY -> 202.1.1.10:25
[192.168.100.12:25] , Zone: ---, protocol: tcp
```

第三项，核对安全策略，确认命中计数。这个命令的精髓在于看 hit count：配了策略但计数为 0，说明流量根本没匹配上它，十有八九是目的地址写成了公网地址。

```text
<FW> display security-policy rule all Total: 5 Rule Name: untrust_to_dmz_web
```

第四项，也是最直观的一项—看会话表。业务通不通，会话表说了算。我们让公网用户访问一次官网，再让内网 PC 用公网地址访问一次，然后查看：

```text
<FW> display firewall session table Current Total Sessions: 3
```

#### 33.4.2 端到端业务测试

表项都对了，开始"真刀真枪"地测。建议按下面的顺序做，每一步都留下记录：

```text
<PC-公网> telnet 202.1.1.10 80 Trying 202.1.1.10 ... Connected to 202.1.1.10.
<PC-公网> telnet 202.1.1.10 21 Trying 202.1.1.10 ... Connected to 202.1.1.10.
<PC-公网> telnet 202.1.1.10 25 Trying 202.1.1.10 ... Connected to 202.1.1.10.
<PC-公网> telnet 202.1.1.10 3389 Connection refused.
<PC-内网> ping 192.168.100.10
```

> 参考输出：`Reply from 192.168.100.10: bytes=32 time=1ms TTL=64`

#### 33.5.1 故障一：NAT Server 配了，外网访问还是不通

排查步骤：先在防火墙上确认翻译表项是否存在，再看安全策略有没有命中，最后看会话表有没有生成。

```text
<FW> display nat server
```

解决：补上正确策略（或把写错的目的地址改成私网地址），然后再次发起访问验证。

```text
[FW] security-policy
[FW-policy-security] rule name untrust_to_dmz_web
[FW-policy-security-rule-untrust_to_dmz_web] source-zone untrust
[FW-policy-security-rule-untrust_to_dmz_web] destination-zone dmz
[FW-policy-security-rule-untrust_to_dmz_web] destination-address 192.168.100.10 32
[FW-policy-security-rule-untrust_to_dmz_web] service protocol tcp destination-port 80
[FW-policy-security-rule-untrust_to_dmz_web] action permit
```

```text
<FW> display security-policy rule name untrust_to_dmz_web
```

#### 33.5.2 故障二：网页能开，FTP 和邮件始终连不上

排查步骤：网页能通说明防火墙到 DMZ 的大路径没问题，问题大概率出在 FTP 和邮件这两条映射本身或对应策略上。先对照规划表逐项核对映射。

```text
<FW> display nat server NAT Server Information: Total: 3
```

解决：先删掉错误映射，再按规划表重新添加，最后核对策略目的地址。

```text
[FW] undo nat server ftp_ctrl
[FW] undo nat server smtp_in
[FW] nat server ftp_ctrl protocol tcp global 202.1.1.10 21 inside 192.168.100.11 21
[FW] nat server smtp_in protocol tcp global 202.1.1.10 25 inside 192.168.100.12 25
<FW> display nat server
```

#### 33.5.3 故障三：内网用户用公网地址访问服务器不通

现象：外网客户访问官网一切正常，但内部员工在办公室访问 http://202.1.1.10 打不开，浏览器提示"无排查步骤：外网通说明 NAT Server 和安全策略都对；内网地址通说明服务器本身和 DMZ 网络正常。问题集中在"内网访问公网地址"这条特殊路径上，重点查回环 NAT 和 Trust→DMZ 的安全策略。

```text
<FW> display firewall session table Current Total Sessions: 2
```

回环还有一个容易忽略的方向：内网用户访问的不只是 Web，还可能是 FTP 和邮件。我们的loopback_snat 规则用三条 destination-address 覆盖了三台服务器，源 NAT 部分一次搞定；但安全策略部分只写了 Web 的 80 端口，FTP 和邮件的回环需要另外补两条规则。这个"NAT 规则合并、安全策略分开"的设计很有代表性：NAT 关心的是"地址怎么改"，可以合并。

```text
[FW] nat address-group dmz_loop_pool
[FW-address-group-dmz_loop_pool] section 0 192.168.100.254 192.168.100.254
[FW] nat-policy
[FW-policy-nat] rule name loopback_snat
[FW-policy-nat-rule-loopback_snat] source-zone trust
[FW-policy-nat-rule-loopback_snat] destination-zone dmz
[FW-policy-nat-rule-loopback_snat] destination-address 192.168.100.10 32
[FW-policy-nat-rule-loopback_snat] action source-nat address-group dmz_loop_pool
[FW] security-policy
[FW-policy-security] rule name trust_to_dmz_loopback_web
[FW-policy-security-rule-trust_to_dmz_loopback_web] source-zone trust
[FW-policy-security-rule-trust_to_dmz_loopback_web] destination-zone dmz
[FW-policy-security-rule-trust_to_dmz_loopback_web] destination-address 192.168.100.10 32
[FW-policy-security-rule-trust_to_dmz_loopback_web] service protocol tcp destination-port 80
[FW-policy-security-rule-trust_to_dmz_loopback_web] action permit
```

### 第34章 案例：总部与分支 IPSec VPN 互联

> 恒远制造的信息化王总监最近有点焦头烂额。上海和成都两个分支要访问总部的 ERP 系统，之前图省事直接走公网明文，结果有次客户订单数据在传输途中被人"看"了个干净，虽然没造成损失，却把老板吓出一身冷汗。租运营商专线？一问报价，两条专线一年的钱够再招两个工程师。有没有办法既省钱又保密？有，这就是本章要讲的 IPSec VPN—在公网上挖一条加密的"地道"，让分支和总部像在同一个局域网里一样通信，而外人只能看到一串看不懂的密文。

#### 34.3.1 总部防火墙 FW-HQ 的接口与区域配置

```text
<USG> system-view
[USG] sysname FW-HQ
[FW-HQ] interface GigabitEthernet0/0/0
[FW-HQ-GigabitEthernet0/0/0] ip address 192.168.10.254 255.255.255.0
[FW-HQ-GigabitEthernet0/0/0] undo shutdown
[FW-HQ-GigabitEthernet0/0/0] quit
[FW-HQ] interface GigabitEthernet0/0/1
[FW-HQ-GigabitEthernet0/0/1] ip address 1.1.1.1 255.255.255.0
[FW-HQ-GigabitEthernet0/0/1] undo shutdown
[FW-HQ-GigabitEthernet0/0/1] quit
[FW-HQ] firewall zone trust
[FW-HQ-zone-trust] add interface GigabitEthernet0/0/0
[FW-HQ-zone-trust] quit
[FW-HQ] firewall zone untrust
[FW-HQ-zone-untrust] add interface GigabitEthernet0/0/1
[FW-HQ-zone-untrust] quit
[FW-HQ] ip route-static 0.0.0.0 0.0.0.0 1.1.1.254
```

**逐行解释**

> sysname FW-HQ：总部设备命名，HQ 是 Headquarters（总部）的缩写。 ip address 192.168.10.254 255.255.255.0：内网口作为总部局域网的网关，ERP 服务器 192.168.10.10 的网关就指向它。 ip address 1.1.1.1 255.255.255.0：外网口地址。这个地址是分支配置 remote-address 时要填的值，写错了两端永远找不到对方。 firewall zone trust 与 add interface GigabitEthernet0/0/0：内网口加入信任区。 firewall zone untrust 与 add interface GigabitEthernet0/0/1：外网口加入非信任区。IPSec 策略要应用在这个口上。 ip route-static 0.0.0.0 0.0.0.0 1.1.1.254：默认路由保证总部自己能上网，也是 IKE 报文能发出去的前提。配完先用 ping -a 1.1.1.1 2.2.2.1 和 ping -a 1.1.1.1 3.3.3.1 测试到两个分支公网地址的连通性。这里 -a 参数指定源地址，模拟以公网口身份发包—如果这一步不通，后面所有 VPN 配置都不用做，先去查运营商链路或中间路由。

#### 34.3.2 总部感兴趣流 ACL：定义"哪些流量进隧道"

ACL 是 VPN 的"筛选器"。只有匹配 ACL 的流量才会被加密送进隧道，不匹配的按普通路由走本地出口。总部有两个分支，所以要写两条 ACL：3000 对应上海，3001 对应成都。

```text
[FW-HQ] acl number 3000
[FW-HQ-acl-adv-3000] rule permit ip source 192.168.10.0 0.0.0.255 destination 192.168.20.0 0.0.0.255
[FW-HQ-acl-adv-3000] quit
[FW-HQ] acl number 3001
[FW-HQ-acl-adv-3001] rule permit ip source 192.168.10.0 0.0.0.255 destination 192.168.30.0 0.0.0.255
[FW-HQ-acl-adv-3001] quit
```

**逐行解释**

> acl number 3000：创建高级 ACL 3000。华为 ACL 编号有规矩：2000 到 2999 是基本 ACL（只能匹配源地址），3000 到 3999 是高级 ACL（能匹配源、目的、协议、端口）。VPN 感兴趣流必须同时指定源和目的，所以只能用 3000 以上的高级 ACL。 rule permit ip source 192.168.10.0 0.0.0.255 destination 192.168.20.0 0.0.0.255：允许总部网段访问上海网段。注意两个反掩码都是 0.0.0.255—它表示"前三个八位组必须完全一样，最后一个随意"，等价于 /24 网段。 acl number 3001 及其规则：同理，目的改成成都的 192.168.30.0/24。每条规则都用 permit ip：协议写 ip 表示匹配所有 IP 流量，包括 TCP、UDP、ICMP。这样分支既能 ping 通服务器，也能访问 ERP 的网页服务。

#### 34.3.3 总部 IKE 提案与对等体：协商"怎么加密"

第一阶段叫 IKE SA，负责两端互相认证并协商出保护后续协商的密钥。我们创建一个 IKE 提案，再为两个分支各建一个对等体（peer） 。

```text
[FW-HQ] ike proposal 1
[FW-HQ-ike-proposal-1] encryption-algorithm aes-cbc-256
[FW-HQ-ike-proposal-1] dh group14
[FW-HQ-ike-proposal-1] authentication-algorithm sha2-512
[FW-HQ-ike-proposal-1] authentication-method pre-share
[FW-HQ-ike-proposal-1] sa duration 86400
[FW-HQ-ike-proposal-1] quit
[FW-HQ] ike peer hq_to_b1
[FW-HQ-ike-peer-hq_to_b1] pre-shared-key simple Huawei@VPN2026
[FW-HQ-ike-peer-hq_to_b1] ike-proposal 1
[FW-HQ-ike-peer-hq_to_b1] remote-address 2.2.2.1
[FW-HQ-ike-peer-hq_to_b1] version v1
[FW-HQ-ike-peer-hq_to_b1] dpd on-demand
[FW-HQ-ike-peer-hq_to_b1] quit
[FW-HQ] ike peer hq_to_b2
[FW-HQ-ike-peer-hq_to_b2] pre-shared-key simple Huawei@VPN2026
[FW-HQ-ike-peer-hq_to_b2] ike-proposal 1
[FW-HQ-ike-peer-hq_to_b2] remote-address 3.3.3.1
[FW-HQ-ike-peer-hq_to_b2] version v1
[FW-HQ-ike-peer-hq_to_b2] dpd on-demand
[FW-HQ-ike-peer-hq_to_b2] quit
```

**逐行解释**

> ike proposal 1：创建编号为 1 的 IKE 安全提案。两端提案编号可以不同，但里面的算法参数必须一致。 encryption-algorithm aes-cbc-256：阶段一使用 AES-256 对称加密算法。AES 是目前主流的安全算法，256 位密钥强度足够。 dh group14：使用 2048 位 DH 组做密钥交换。DH（Diffie-Hellman）的神奇之处在于，双方可以在不直接传递密钥的情况下协商出同一个共享密钥—即使有人监听了全部通信，也算不出密钥。 authentication-algorithm sha2-512：用 SHA2-512 做哈希认证，保证协商消息没被篡改。 authentication-method pre-share：采用预共享密钥方式认证。这是最常用也最好理解的方式：双方事先约定一个口令，就像对暗号。 sa duration 86400：IKE SA 寿命一天，到期自动重新协商。 ike peer hq_to_b1：创建到上海分支的对等体。名字里带上方向，一眼就知道连的是谁。 pre-shared-key simple Huawei@VPN2026：设置预共享密钥。simple 表示配置里以明文形式保存（不同版本可能显示加密），两端必须逐字符完全一致，包括大小写和符号。这是本章排障案例一的主题。 remote-address 2.2.2.1：对端公网地址，即上海分支防火墙的外网口。 version v1：使用 IKEv1 协议。IKEv1 兼容性最好；IKEv2 更高效但两端必须都支持。 dpd on-demand：开启按需死亡对等体检测。平时不发探测包，一段时间没收到对端消息时才发，兼顾检测能力与带宽开销。另一种模式是 periodic（周期性检测），每隔固定间隔发一次探测，发现故障更快但会持续占用少量带宽。对分支这种按流量计费的广域网链路，on-demand 更经济；对总部核心链路则用 periodic 更稳妥。关于预共享密钥的强度再多提醒一句：它是所有安全的根基，一旦泄露，加密强度再高也没意义。建议至少 12 位，混合大小写字母、数字和符号，并且不要用公司名称、生日这类猜得出来的组合。更重要的是，密钥要通过安全渠道传递—电话口述、微信明文发送都不可取，最好线下交接或使用带外管理方式。我见过有人把密钥写在配置文档的注释里，然后把文档发到公司大群，等于把保险箱密码贴在了门上。 - 第二个 peer hq_to_b2 除 remote-address 改成 3.3.3.1 外完全相同—复制粘贴时记得改这一行，不然两个 peer 会指向同一个分支。

#### 34.3.4 总部 IPSec 提案与安全策略：协商"怎么保护数据"

第二阶段叫 IPSec SA，负责协商真正保护业务数据的密钥。IPSec 用 ESP（封装安全载荷）协议把整个 IP 报文加密封装。

```text
[FW-HQ] ipsec proposal tran1
[FW-HQ-ipsec-proposal-tran1] encapsulation-mode tunnel
[FW-HQ-ipsec-proposal-tran1] protocol esp
[FW-HQ-ipsec-proposal-tran1] esp encryption-algorithm aes-256
[FW-HQ-ipsec-proposal-tran1] esp authentication-algorithm sha2-256
[FW-HQ-ipsec-proposal-tran1] quit
[FW-HQ] ipsec policy hq_policy 1 isakmp
[FW-HQ-ipsec-policy-isakmp-hq_policy-1] security acl 3000
[FW-HQ-ipsec-policy-isakmp-hq_policy-1] ike-peer hq_to_b1
[FW-HQ-ipsec-policy-isakmp-hq_policy-1] proposal tran1
[FW-HQ-ipsec-policy-isakmp-hq_policy-1] pfs dh-group14
[FW-HQ-ipsec-policy-isakmp-hq_policy-1] sa duration 3600
[FW-HQ-ipsec-policy-isakmp-hq_policy-1] quit
[FW-HQ] ipsec policy hq_policy 2 isakmp
[FW-HQ-ipsec-policy-isakmp-hq_policy-2] security acl 3001
[FW-HQ-ipsec-policy-isakmp-hq_policy-2] ike-peer hq_to_b2
[FW-HQ-ipsec-policy-isakmp-hq_policy-2] proposal tran1
[FW-HQ-ipsec-policy-isakmp-hq_policy-2] pfs dh-group14
[FW-HQ-ipsec-policy-isakmp-hq_policy-2] sa duration 3600
[FW-HQ-ipsec-policy-isakmp-hq_policy-2] quit
[FW-HQ] interface GigabitEthernet0/0/1
[FW-HQ-GigabitEthernet0/0/1] ipsec policy hq_policy
[FW-HQ-GigabitEthernet0/0/1] quit
```

**逐行解释**

> ipsec proposal tran1：创建 IPSec 安全提案，命名 tran1（transform 的缩写）。 encapsulation-mode tunnel：使用隧道模式。隧道模式把整个原始 IP 报文（包括原始 IP 头）加密后封装进新的 IP 报文，对端看到的外层地址是防火墙的公网地址，内网的真实地址被完全隐藏。与之相对的是传输模式，只加密上层数据、保留原 IP 头，多用于主机到主机的场景。 protocol esp：使用 ESP 协议。ESP 同时提供加密和认证，比 AH 协议更常用。 esp encryption-algorithm aes-256 / esp authentication-algorithm sha2-256：阶段二的加密和认证算法。注意阶段一用了 sha2-512、阶段二用 sha2-256，这没问题—两个阶段是独立的协商，只要两端对应一致即可。 ipsec policy hq_policy 1 isakmp：创建 IPSec 策略 hq_policy，序号 1，采用 ISAKMP（即 IKE 动态协商）方式。一个策略名下面可以挂多个序号，每个序号对应一条隧道。 security acl 3000：把策略与 ACL 3000 绑定—匹配这条 ACL 的流量走这条隧道。 ike-peer hq_to_b1：指定这条隧道用的 IKE 对等体。 proposal tran1：引用刚才创建的 IPSec 提案。 pfs dh-group14：启用完美前向保密（PFS）。它让每条 IPSec SA 使用独立的密钥材料，即使长期密钥泄露，过去的会话也不会被解密。 sa duration 3600：IPSec SA 寿命一小时，到期重新协商。 ipsec policy hq_policy 2 isakmp：第二条策略，序号 2，绑定 ACL 3001 和 peer hq_to_b2，对应成都分支。 ipsec policy hq_policy：在外网口上应用整个策略。这一步是所有配置的"总开关"—策略不应用到接口，前面全白配。隧道模式和传输模式的选择也值得展开。隧道模式把整个原始 IP 报文加密后作为新报文的数据部分，外层 IP 头里写的是防火墙的公网地址，内网的 192.168 地址完全藏在密文里—这正是站点到站点 VPN 需要的效果。传输模式则不改 IP 头，只加密上层数据，省了几十字节开销，但原始的私网地址会在公网上明文出现，无法在两个私网之间使用。所以只要是"网段对网段"的互联，就用隧道模式；只有"主机对主机"的加密通信才考虑传输模式。 SA 寿命的设置也有讲究。阶段二我们设了 3600 秒（一小时），意味着每小时会重新协商一次密钥。频繁更换密钥能降低被破解的风险，但协商本身也有开销和短暂的中断窗口。生产环境常用 3600 到 28800 秒之间的值；如果链路极不稳定，可以适当延长寿命，减少协商次数。另外，PFS（完美前向保密）虽然会增加一点 DH 计算开销，但它保证每条 SA 的密钥独立，即使长期密钥泄露也不会波及历史通信，这个代价非常值得。

#### 34.3.5 总部安全策略：放行 VPN 流量与 IKE 报文

很多人以为"IPSec 配好了流量自然就通"，这是误区。华为防火墙上，IKE 协商报文（UDP 500）需要安全策略放行，否则第一阶段根本建立不起来。另外，解密后的业务流量在信任区和非信任区之间流动，也需要策略放行。

```text
[FW-HQ] security-policy
[FW-HQ-policy-security] rule name local_to_untrust_ike
[FW-HQ-policy-security-rule-local_to_untrust_ike] source-zone local
[FW-HQ-policy-security-rule-local_to_untrust_ike] destination-zone untrust
[FW-HQ-policy-security-rule-local_to_untrust_ike] service protocol udp destination-port 500
[FW-HQ-policy-security-rule-local_to_untrust_ike] action permit
[FW-HQ-policy-security-rule-local_to_untrust_ike] quit
[FW-HQ-policy-security] rule name untrust_to_local_ike
[FW-HQ-policy-security-rule-untrust_to_local_ike] source-zone untrust
[FW-HQ-policy-security-rule-untrust_to_local_ike] destination-zone local
[FW-HQ-policy-security-rule-untrust_to_local_ike] service protocol udp source-port 500
[FW-HQ-policy-security-rule-untrust_to_local_ike] action permit
[FW-HQ-policy-security-rule-untrust_to_local_ike] quit
[FW-HQ-policy-security] rule name vpn_trust_to_untrust
[FW-HQ-policy-security-rule-vpn_trust_to_untrust] source-zone trust
[FW-HQ-policy-security-rule-vpn_trust_to_untrust] destination-zone untrust
[FW-HQ-policy-security-rule-vpn_trust_to_untrust] source-address 192.168.10.0 255.255.255.0
[FW-HQ-policy-security-rule-vpn_trust_to_untrust] destination-address 192.168.20.0 255.255.255.0
[FW-HQ-policy-security-rule-vpn_trust_to_untrust] destination-address 192.168.30.0 255.255.255.0
[FW-HQ-policy-security-rule-vpn_trust_to_untrust] action permit
[FW-HQ-policy-security-rule-vpn_trust_to_untrust] quit
[FW-HQ-policy-security] rule name vpn_untrust_to_trust
[FW-HQ-policy-security-rule-vpn_untrust_to_trust] source-zone untrust
[FW-HQ-policy-security-rule-vpn_untrust_to_trust] destination-zone trust
[FW-HQ-policy-security-rule-vpn_untrust_to_trust] source-address 192.168.20.0 255.255.255.0
[FW-HQ-policy-security-rule-vpn_untrust_to_trust] source-address 192.168.30.0 255.255.255.0
[FW-HQ-policy-security-rule-vpn_untrust_to_trust] destination-address 192.168.10.0 255.255.255.0
[FW-HQ-policy-security-rule-vpn_untrust_to_trust] action permit
```

**逐行解释**

> source-zone local / destination-zone untrust 加 UDP 500：放行防火墙自己发出的 IKE 协商报文。记住 local 代表设备自身，从防火墙主动发起的流量源区域是 local，不是 trust 。 untrust_to_local_ike 反向规则：放行对端发来的 IKE 响应报文，源端口是 500。这两条规则是第一阶段协商的前提，漏掉任何一条都会导致 display ike sa 一直看不到 SA。 vpn_trust_to_untrust：放行总部访问分支的业务流量，源是总部内网段，目的写了两条 destination-address，覆盖上海和成都。 vpn_untrust_to_trust：放行分支访问总部的回程业务流量，源写了两个分支网段，目的是总部网段。 NAS 提示：加密后的 ESP 报文（协议号 50）由 IPSec 模块处理，通常不需要额外的安全策略放行；真正需要显式放行的是明文的 IKE 报文和解密后的业务流量。

#### 34.3.6 总部路由：把分支网段指向隧道出口

最后补上到两个分支网段的路由。目的是让防火墙知道"去 192.168.20.0 该从外网口出去"，IPSec 模块再根据 ACL 拦截并加密。

```text
[FW-HQ] ip route-static 192.168.20.0 255.255.255.0 2.2.2.1
[FW-HQ] ip route-static 192.168.30.0 255.255.255.0 3.3.3.1
```

#### 34.3.7 上海分支 FW-B1 的镜像配置

先做接口、区域、路由、本地出口的源 NAT：

```text
<USG> system-view
[USG] sysname FW-B1
[FW-B1] interface GigabitEthernet0/0/0
[FW-B1-GigabitEthernet0/0/0] ip address 192.168.20.254 255.255.255.0
[FW-B1-GigabitEthernet0/0/0] undo shutdown
[FW-B1-GigabitEthernet0/0/0] quit
[FW-B1] interface GigabitEthernet0/0/1
[FW-B1-GigabitEthernet0/0/1] ip address 2.2.2.1 255.255.255.0
[FW-B1-GigabitEthernet0/0/1] undo shutdown
[FW-B1-GigabitEthernet0/0/1] quit
[FW-B1] firewall zone trust
[FW-B1-zone-trust] add interface GigabitEthernet0/0/0
[FW-B1-zone-trust] quit
[FW-B1] firewall zone untrust
[FW-B1-zone-untrust] add interface GigabitEthernet0/0/1
[FW-B1-zone-untrust] quit
[FW-B1] ip route-static 0.0.0.0 0.0.0.0 2.2.2.254
[FW-B1] ip route-static 192.168.10.0 255.255.255.0 1.1.1.1
[FW-B1] nat-policy
[FW-B1-policy-nat] rule name local_internet
[FW-B1-policy-nat-rule-local_internet] source-zone trust
[FW-B1-policy-nat-rule-local_internet] destination-zone untrust
[FW-B1-policy-nat-rule-local_internet] source-address 192.168.20.0 255.255.255.0
[FW-B1-policy-nat-rule-local_internet] action source-nat easy-ip
```

```text
[FW-B1] acl number 3000
[FW-B1-acl-adv-3000] rule permit ip source 192.168.20.0 0.0.0.255 destination 192.168.10.0 0.0.0.255
[FW-B1-acl-adv-3000] quit
[FW-B1] ike proposal 1
[FW-B1-ike-proposal-1] encryption-algorithm aes-cbc-256
[FW-B1-ike-proposal-1] dh group14
[FW-B1-ike-proposal-1] authentication-algorithm sha2-512
[FW-B1-ike-proposal-1] authentication-method pre-share
[FW-B1-ike-proposal-1] sa duration 86400
[FW-B1-ike-proposal-1] quit
[FW-B1] ike peer b1_to_hq
[FW-B1-ike-peer-b1_to_hq] pre-shared-key simple Huawei@VPN2026
[FW-B1-ike-peer-b1_to_hq] ike-proposal 1
[FW-B1-ike-peer-b1_to_hq] remote-address 1.1.1.1
[FW-B1-ike-peer-b1_to_hq] version v1
[FW-B1-ike-peer-b1_to_hq] dpd on-demand
[FW-B1-ike-peer-b1_to_hq] quit
[FW-B1] ipsec proposal tran1
[FW-B1-ipsec-proposal-tran1] encapsulation-mode tunnel
[FW-B1-ipsec-proposal-tran1] protocol esp
[FW-B1-ipsec-proposal-tran1] esp encryption-algorithm aes-256
[FW-B1-ipsec-proposal-tran1] esp authentication-algorithm sha2-256
[FW-B1-ipsec-proposal-tran1] quit
[FW-B1] ipsec policy b1_policy 1 isakmp
[FW-B1-ipsec-policy-isakmp-b1_policy-1] security acl 3000
[FW-B1-ipsec-policy-isakmp-b1_policy-1] ike-peer b1_to_hq
[FW-B1-ipsec-policy-isakmp-b1_policy-1] proposal tran1
[FW-B1-ipsec-policy-isakmp-b1_policy-1] pfs dh-group14
[FW-B1-ipsec-policy-isakmp-b1_policy-1] sa duration 3600
[FW-B1-ipsec-policy-isakmp-b1_policy-1] quit
[FW-B1] interface GigabitEthernet0/0/1
[FW-B1-GigabitEthernet0/0/1] ipsec policy b1_policy
[FW-B1-GigabitEthernet0/0/1] quit
```

```text
[FW-B1] security-policy
[FW-B1-policy-security] rule name local_to_untrust_ike
[FW-B1-policy-security-rule-local_to_untrust_ike] source-zone local
[FW-B1-policy-security-rule-local_to_untrust_ike] destination-zone untrust
[FW-B1-policy-security-rule-local_to_untrust_ike] service protocol udp destination-port 500
[FW-B1-policy-security-rule-local_to_untrust_ike] action permit
[FW-B1-policy-security-rule-local_to_untrust_ike] quit
[FW-B1-policy-security] rule name untrust_to_local_ike
[FW-B1-policy-security-rule-untrust_to_local_ike] source-zone untrust
[FW-B1-policy-security-rule-untrust_to_local_ike] destination-zone local
[FW-B1-policy-security-rule-untrust_to_local_ike] service protocol udp source-port 500
[FW-B1-policy-security-rule-untrust_to_local_ike] action permit
[FW-B1-policy-security-rule-untrust_to_local_ike] quit
[FW-B1-policy-security] rule name vpn_to_hq
[FW-B1-policy-security-rule-vpn_to_hq] source-zone trust
[FW-B1-policy-security-rule-vpn_to_hq] destination-zone untrust
[FW-B1-policy-security-rule-vpn_to_hq] source-address 192.168.20.0 255.255.255.0
[FW-B1-policy-security-rule-vpn_to_hq] destination-address 192.168.10.0 255.255.255.0
[FW-B1-policy-security-rule-vpn_to_hq] action permit
[FW-B1-policy-security-rule-vpn_to_hq] quit
[FW-B1-policy-security] rule name hq_to_vpn
[FW-B1-policy-security-rule-hq_to_vpn] source-zone untrust
[FW-B1-policy-security-rule-hq_to_vpn] destination-zone trust
[FW-B1-policy-security-rule-hq_to_vpn] source-address 192.168.10.0 255.255.255.0
[FW-B1-policy-security-rule-hq_to_vpn] destination-address 192.168.20.0 255.255.255.0
[FW-B1-policy-security-rule-hq_to_vpn] action permit
[FW-B1-policy-security-rule-hq_to_vpn] quit
[FW-B1-policy-security] rule name local_internet_permit
[FW-B1-policy-security-rule-local_internet_permit] source-zone trust
[FW-B1-policy-security-rule-local_internet_permit] destination-zone untrust
[FW-B1-policy-security-rule-local_internet_permit] source-address 192.168.20.0 255.255.255.0
[FW-B1-policy-security-rule-local_internet_permit] action permit
```

**逐行解释**

> 接口和区域配置与总部类似，只是地址变成上海分支的 192.168.20.254 和 2.2.2.1。 ip route-static 192.168.10.0 255.255.255.0 1.1.1.1：去总部内网的流量指向总部公网地址，由 IPSec 加密后送进隧道。 nat-policy 与 action source-nat easy-ip：这是本地出口的关键。分支员工访问互联网时，源地址转换成外网口地址 2.2.2.1，直接从本地出去，不经过总部。一个常见的疑问：源 NAT 会不会把要去总部的流量也转换了？不会。因为去总部的流量匹配 ACL 3000 后会先被 IPSec 封装，外层源地址本来就是 2.2.2.1；而 NAT 策略的 destination-zone untrust 虽然会匹配到，但 IPSec 处理优先级更高，加密流量不受源 NAT 影响。接着配上海的加密参数和安全策略，注意 ACL 的源目的与总部完全相反：逐行拆解： ACL 3000 的规则是 source 192.168.20.0 destination 192.168.10.0—和总部的 ACL 3000 正好镜像。两边合起来构成一对对称的感兴趣流，这是第二阶段协商成功的必要条件。 remote-address 1.1.1.1：对端是总部防火墙的公网地址。预共享密钥、IKE 提案、IPSec 提案三个部分必须与总部逐项一致，否则第一阶段或第二阶段会失败。分支只有一条隧道，所以 IPSec 策略只有一个序号 1，不需要像总部那样写两条。补上分支的安全策略，包括 IKE 报文放行和本地上网放行：

#### 34.4.1 第一阶段验证：IKE SA 是否建立

```text
<FW-HQ> display ike sa Conn-ID Peer VPN Flag(s) Phase
```

#### 34.4.2 第二阶段验证：IPSec SA 是否生成

第一阶段只是"建立了一条安全的协商通道"，真正保护数据的是第二阶段的 IPSec SA。用 display ipsec sa 查看，重点看 SPI、对端地址、ACL 和封装模式。

```text
<FW-HQ> display ipsec sa Interface: GigabitEthernet0/0/1
```

#### 34.4.3 统计验证：流量真的在隧道里跑吗

表项建立不等于流量跑通。display ipsec statistics 能告诉你有没有报文被加密、有没有解密失败—这是判断"隧道里是否真的有业务"的最直接证据。

```text
<FW-HQ> display ipsec statistics IPsec statistics:
```

#### 34.4.4 端到端业务测试：从分支 PC 发起

所有表项都对了，最后从真实业务端测试。注意必须在分支 PC 上 ping，而不是在防火墙上—前面说过，不同源区域走的路径不同。

```text
<PC-B1> ping -a 192.168.20.100 192.168.10.10
<PC-B1> ping 8.8.8.8
<PC-B1> tracert 192.168.10.10
```

> 参考输出：`PING 192.168.10.10: 56 data bytes, press CTRL_C to break Reply from 192.168.10.10: bytes=56 Sequence=1 ttl=254 time=35 ms Reply from 192.168.10.10: bytes=56 Sequence=2 ttl=254 time=32 ms`

> 参考输出：`Reply from 8.8.8.8: bytes=32 time=28 ms TTL=56`

#### 34.5.1 故障一：IKE 第一阶段协商失败—预共享密钥不一致

排查步骤：先在分支上查看 IKE SA 状态，再打开调试信息看协商卡在哪一步，最后逐项比对两端的认证参数。

```text
<FW-B1> display ike sa Number of IKE SA: 0
<FW-B1> display ike statistics IKE statistics:
```

这里顺便讲讲 IKE 第一阶段的两个模式：主模式（Main Mode）用六条消息完成协商，身份信息加密传输，安全性好；野蛮模式（Aggressive Mode）只用三条消息，速度快但身份明文，通常用于对端地址不固定的场景。默认采用主模式，我们这个案例两端都有固定公网 IP，主模式正合适。如果协商日志里看到第一阶段消息数不对，就要检查两端模式是否一致。

```text
[FW-B1] ike peer b1_to_hq
[FW-B1-ike-peer-b1_to_hq] pre-shared-key simple Huawei@VPN2026
[FW-B1-ike-peer-b1_to_hq] quit
```

```text
<FW-B1> display ike sa Conn-ID Peer Flag(s) Phase 1 1.1.1.1 RD|ST v1:1 Number of IKE SA: 1
```

#### 34.5.2 故障二：第二阶段协商失败—感兴趣流不匹配

排查步骤：第一阶段成功说明认证和 IKE 参数没问题，问题锁定在第二阶段—重点检查 IPSec 提案和感兴趣流 ACL。

```text
<FW-B2> display ike sa Conn-ID Peer Flag(s) Phase 1 1.1.1.1 RD|ST v1:1
<FW-B2> display ipsec sa Number of IPSec SA: 0
<FW-B2> display acl 3000
<FW-HQ> display acl 3001
<FW-HQ> display ipsec policy hq_policy 2 IPsec policy: hq_policy, sequence: 2
```

> 参考输出：`Advanced ACL 3000, 1 rule rule 5 permit ip source 192.168.30.0 0.0.0.255 destination 192.168.10.0 0.0.0.255`

> 参考输出：`Advanced ACL 3001, 1 rule rule 5 permit ip source 192.168.10.0 0.0.0.255 destination 192.168.30.0 0.0.0.255`

第二阶段协商的本质，是双方各自拿出自己的感兴趣流，检查"你说的保护范围和我说的保护范围是不是互为镜像"。总部的 ACL 3002 要么不存在、要么范围不对，对端一看就拒绝，于是 IPSec SA 始终建不起来。注意这个故障不会报"认证失败"（那是第一阶段的事），只会表现为第二阶段 SA 缺失。

```text
[FW-HQ] ipsec policy hq_policy 2 isakmp
[FW-HQ-ipsec-policy-isakmp-hq_policy-2] undo security acl 3002
[FW-HQ-ipsec-policy-isakmp-hq_policy-2] security acl 3001
[FW-HQ-ipsec-policy-isakmp-hq_policy-2] quit
```

```text
<FW-HQ> reset ike sa
<FW-B2> display ipsec sa
```

> 参考输出：`Tunnel local: 3.3.3.1 Tunnel remote: 1.1.1.1 Flow: 192.168.30.0/24 -&gt; 192.168.10.0/24`

#### 34.5.3 故障三：隧道建立但业务不通—路由或安全策略问题

排查步骤：这是最迷惑人的一类故障—隧道是好的，问题出在"业务流量有没有被送进隧道"或者"解密后有没有被放行"。按顺序检查分支路由、ACL 命中计数、安全策略命中计数。

```text
<FW-B1> display ip routing-table 192.168.10.10
<FW-B1> display acl 3000
```

> 参考输出：`Route Flags: R - relay, D - download to fib Destination/Mask Proto Pre Cost NextHop Interface 192.168.10.0/24 Static 60 0 0.0.0.0 GigabitEthernet0/0/1`

> 参考输出：`Advanced ACL 3000, 1 rule rule 5 permit ip source 192.168.20.0 0.0.0.255 destination 192.168.10.0 0.0.0.255`

解决：调整策略顺序，把 VPN 专用策略移到前面。不同版本的调整方式略有差异，常见做法是先删除再按正确顺序重建。

```text
[FW-B1] security-policy
[FW-B1-policy-security] undo rule name local_internet_permit
[FW-B1-policy-security] undo rule name vpn_to_hq
[FW-B1-policy-security] rule name vpn_to_hq
[FW-B1-policy-security-rule-vpn_to_hq] source-zone trust
[FW-B1-policy-security-rule-vpn_to_hq] destination-zone untrust
[FW-B1-policy-security-rule-vpn_to_hq] source-address 192.168.20.0 255.255.255.0
[FW-B1-policy-security-rule-vpn_to_hq] destination-address 192.168.10.0 255.255.255.0
[FW-B1-policy-security-rule-vpn_to_hq] action permit
[FW-B1-policy-security-rule-vpn_to_hq] quit
[FW-B1-policy-security] rule name local_internet_permit
[FW-B1-policy-security-rule-local_internet_permit] source-zone trust
[FW-B1-policy-security-rule-local_internet_permit] destination-zone untrust
[FW-B1-policy-security-rule-local_internet_permit] source-address 192.168.20.0 255.255.255.0
[FW-B1-policy-security-rule-local_internet_permit] action permit
```

```text
<FW-B1> display security-policy rule name vpn_to_hq Rule Name: vpn_to_hq
```

### 第35章 案例：企业无线 WLAN 全覆盖

> 周五下午四点半，你正收拾东西准备度周末，手机响了，是恒创设计公司的行政经理："喂，我们下周一搬新办公楼，五层楼全部要用无线，员工能上网、客户来访客能扫码上网，可会议室那边信号死活不行，你能来看看吗？"你赶到现场一看：五层楼空空荡荡，弱电井里堆着没拆封的 AP，网口贴着标签却没人说得清哪个口接哪台 AP。

#### 35.3.1 PoE 交换机 SW-POE1 的完整配置

先看 VLAN、Trunk 与 PoE 部分：

```text
<Huawei> system-view
[Huawei] sysname SW-POE1
[SW-POE1] vlan batch 99 100 101 102
[SW-POE1] poe enable
[SW-POE1] interface GigabitEthernet0/0/1
[SW-POE1-GigabitEthernet0/0/1] port link-type access
[SW-POE1-GigabitEthernet0/0/1] port default vlan 100
[SW-POE1-GigabitEthernet0/0/1] poe enable
[SW-POE1-GigabitEthernet0/0/1] quit
[SW-POE1] interface GigabitEthernet0/0/24
[SW-POE1-GigabitEthernet0/0/24] port link-type trunk
[SW-POE1-GigabitEthernet0/0/24] port trunk allow-pass vlan 99 100 101 102
[SW-POE1-GigabitEthernet0/0/24] quit
```

```text
[SW-POE1] dhcp enable
[SW-POE1] ip pool ap-mgmt
[SW-POE1-ip-pool-ap-mgmt] network 192.168.100.0 mask 255.255.255.0
[SW-POE1-ip-pool-ap-mgmt] gateway-list 192.168.100.1
[SW-POE1-ip-pool-ap-mgmt] option 43 sub-option 2 ip-address 192.168.100.1
[SW-POE1-ip-pool-ap-mgmt] excluded-ip-address 192.168.100.1 192.168.100.9
[SW-POE1-ip-pool-ap-mgmt] lease day 8
[SW-POE1-ip-pool-ap-mgmt] quit
[SW-POE1] interface Vlanif100
[SW-POE1-Vlanif100] ip address 192.168.100.2 255.255.255.0
[SW-POE1-Vlanif100] dhcp select global
```

第二台 PoE 交换机 SW-POE2 配置几乎一样，只是管理地址和端口不同。为节省篇幅，只列出差异部分，但每一行都要理解：

```text
<Huawei> system-view
[Huawei] sysname SW-POE2
[SW-POE2] vlan batch 99 100 101 102
[SW-POE2] poe enable
[SW-POE2] interface GigabitEthernet0/0/24
[SW-POE2-GigabitEthernet0/0/24] port link-type trunk
[SW-POE2-GigabitEthernet0/0/24] port trunk allow-pass vlan 99 100 101 102
[SW-POE2-GigabitEthernet0/0/24] quit
[SW-POE2] interface GigabitEthernet0/0/1
[SW-POE2-GigabitEthernet0/0/1] port link-type access
[SW-POE2-GigabitEthernet0/0/1] port default vlan 100
[SW-POE2-GigabitEthernet0/0/1] poe enable
[SW-POE2-GigabitEthernet0/0/1] quit
[SW-POE2] interface Vlanif100
[SW-POE2-Vlanif100] ip address 192.168.100.3 255.255.255.0
[SW-POE2-Vlanif100] dhcp select global
```

**逐行解释**

> system-view：从用户视图进入系统视图，提示符从尖括号 &lt;Huawei&gt; 变成方括号 [Huawei]。这是所有配置的第一步。 sysname SW-POE1：改名，方便远程登录多台设备时认清"我是谁"。 vlan batch 99 100 101 102：批量创建四个 VLAN。一条命令顶四条 vlan xxx，敲错的概率也小。 poe enable：全局开启 PoE 供电功能。华为 PoE 交换机默认 PoE 功能是关闭的，这一步漏了， AP 插上去灯都不亮。 interface GigabitEthernet0/0/1：进入 GE0/0/1 接口视图，这个口接 1F 的 AP。 port link-type access：设为 Access 口。Access 口只属于一个 VLAN，专门接终端类设备（这里 AP 从"以太网视角"看就是一台终端）。 port default vlan 100：把口划入 AP 管理 VLAN 100。 poe enable（接口下）：在这个口上供电。全局开了还不够，端口级也要开—这是华为交换机的两层开关设计。 interface GigabitEthernet0/0/24 + port link-type trunk：进入上联口并设为 Trunk。Trunk 口能同时承载多个 VLAN 的带标签帧，是交换机之间互联的标准模式。 port trunk allow-pass vlan 99 100 101 102：放行这四个 VLAN。华为 Trunk 默认只放行 VLAN 1，这一行不配，后面全网卡不通—和我在第25章反复强调的坑是同一个。接下来配置 DHCP 与 Option 43。AP 上电后通过 DHCP 拿到 192.168.100.x 地址，但光有地址还不够，它得知道 AC 在哪。Option 43 就是 DHCP 报文里一个"附加字段"，专门用来下发 AC 的 IP 地址列表。

#### 35.3.2 无线控制器 AC 的完整配置

第一步：基础 VLAN 与 CAPWAP 源接口。

```text
<Huawei> system-view
[Huawei] sysname AC
[AC] vlan batch 99 100 101 102
[AC] interface Vlanif100
[AC-Vlanif100] ip address 192.168.100.1 255.255.255.0
[AC-Vlanif100] quit
[AC] interface Vlanif101
[AC-Vlanif101] ip address 192.168.101.1 255.255.255.0
[AC-Vlanif101] dhcp select global
[AC-Vlanif101] quit
[AC] interface Vlanif102
[AC-Vlanif102] ip address 192.168.102.1 255.255.255.0
[AC-Vlanif102] dhcp select global
[AC-Vlanif102] quit
[AC] interface GigabitEthernet0/0/1
[AC-GigabitEthernet0/0/1] port link-type trunk
[AC-GigabitEthernet0/0/1] port trunk allow-pass vlan 100 101 102
[AC-GigabitEthernet0/0/1] quit
[AC] capwap source interface vlanif100
```

企业环境不允许随便一台 AP 插上网线就能加入网络，所以要开启 MAC 认证，把 AP 的 MAC 地址登记成白名单。AP 的 MAC 一般在机器底部标签上，也可以用 display ap all 在未认证列表里先看到。

```text
[AC] wlan
[AC-wlan-view] ap auth-mode mac-auth
[AC-wlan-view] ap-id 0 ap-mac 00e0-fc01-0001
[AC-wlan-ap-0] ap-name AP-1F-A
[AC-wlan-ap-0] ap-group name office
[AC-wlan-ap-0] quit
[AC-wlan-view] ap-id 1 ap-mac 00e0-fc01-0002
[AC-wlan-ap-1] ap-name AP-1F-B
[AC-wlan-ap-1] ap-group name office
[AC-wlan-ap-1] quit
```

安全模板（security-profile）定义"用什么加密算法和认证方式"。员工 SSID 用 WPA2-PSK，密码建议 12 位以上、大小写数字符号混合。

```text
[AC-wlan-view] security-profile name sec-staff
[AC-wlan-security-prof-sec-staff] security wpa2 psk pass-phrase Huawei@2026 aes
[AC-wlan-security-prof-sec-staff] quit
```

如果公司以后接入统一身份认证，可以改成 802.1X 企业认证（每个员工独立账号，离职销号即失效），配置如下，作为备选：

```text
[AC-wlan-view] security-profile name sec-staff-dot1x
[AC-wlan-security-prof-sec-staff-dot1x] security wpa2 dot1x aes
[AC-wlan-security-prof-sec-staff-dot1x] quit
[AC] radius-server template radius-auth
[AC-radius-radius-auth] radius-server authentication 192.168.100.100 1812
[AC-radius-radius-auth] radius-server shared-key cipher Huawei@Radius
[AC-radius-radius-auth] quit
```

SSID 模板最简单，只定义 Wi-Fi 名字：

```text
[AC-wlan-view] ssid-profile name ssid-staff
[AC-wlan-ssid-prof-ssid-staff] ssid HC-Staff
[AC-wlan-ssid-prof-ssid-staff] quit
```

VAP 模板（虚拟接入点模板）是把 SSID、安全、业务 VLAN 等"拼装"起来的总模板：

```text
[AC-wlan-view] vap-profile name vap-staff
[AC-wlan-vap-prof-vap-staff] forward-mode tunnel
[AC-wlan-vap-prof-vap-staff] service-vlan vlan-id 101
[AC-wlan-vap-prof-vap-staff] ssid-profile ssid-staff
[AC-wlan-vap-prof-vap-staff] security-profile sec-staff
[AC-wlan-vap-prof-vap-staff] user-isolate enable
[AC-wlan-vap-prof-vap-staff] quit
```

访客 SSID 用开放认证（不需要密码），但关联后必须通过 Portal 页面登录。Portal 认证的流程是：终端关联 SSID → 访问任意网页被重定向到认证页 → 输入手机号或账号 → Portal 服务器通知 AC 放行→ 终端可以上网。

```text
[AC-wlan-view] security-profile name sec-guest
[AC-wlan-security-prof-sec-guest] security open
[AC-wlan-security-prof-sec-guest] quit
[AC-wlan-view] ssid-profile name ssid-guest
[AC-wlan-ssid-prof-ssid-guest] ssid HC-Guest
[AC-wlan-ssid-prof-ssid-guest] quit
[AC-wlan-view] portal-profile name portal-guest
[AC-wlan-portal-prof-portal-guest] server-ip 192.168.100.100
[AC-wlan-portal-prof-portal-guest] quit
[AC-wlan-view] vap-profile name vap-guest
[AC-wlan-vap-prof-vap-guest] forward-mode tunnel
[AC-wlan-vap-prof-vap-guest] service-vlan vlan-id 102
[AC-wlan-vap-prof-vap-guest] ssid-profile ssid-guest
[AC-wlan-vap-prof-vap-guest] security-profile sec-guest
[AC-wlan-vap-prof-vap-guest] portal-profile portal-guest
[AC-wlan-vap-prof-vap-guest] user-isolate enable
[AC-wlan-vap-prof-vap-guest] quit
```

射频模板（radio profile）定义 2.4G 和 5G 的工作信道与功率。我们在 35.2.3 已经排好棋盘般的信道表，现在把它敲进设备：

```text
[AC-wlan-view] radio-2g-profile name default-2g
[AC-wlan-radio-2g-prof-default-2g] channel 1
[AC-wlan-radio-2g-prof-default-2g] power 50
[AC-wlan-radio-2g-prof-default-2g] band-steer enable
[AC-wlan-radio-2g-prof-default-2g] quit
[AC-wlan-view] radio-5g-profile name default-5g
[AC-wlan-radio-5g-prof-default-5g] channel 36
[AC-wlan-radio-5g-prof-default-5g] power 75
[AC-wlan-radio-5g-prof-default-5g] quit
[AC-wlan-view] ap-group name office
[AC-wlan-ap-group-office] radio-2g-profile default-2g radio 0
[AC-wlan-ap-group-office] radio-5g-profile default-5g radio 1
[AC-wlan-ap-group-office] vap-profile vap-staff wlan 1 radio 0
[AC-wlan-ap-group-office] vap-profile vap-staff wlan 1 radio 1
[AC-wlan-ap-group-office] vap-profile vap-guest wlan 2 radio 0
[AC-wlan-ap-group-office] vap-profile vap-guest wlan 2 radio 1
[AC-wlan-ap-group-office] quit
```

员工和访客终端的 IP 由 AC 统一分配（因为网关在 AC 的 VLANIF 上）：

```text
[AC] dhcp enable
[AC] ip pool staff
[AC-ip-pool-staff] network 192.168.101.0 mask 255.255.255.0
[AC-ip-pool-staff] gateway-list 192.168.101.1
[AC-ip-pool-staff] dns-list 114.114.114.114 8.8.8.8
[AC-ip-pool-staff] excluded-ip-address 192.168.101.1 192.168.101.9
[AC-ip-pool-staff] lease day 8
[AC-ip-pool-staff] quit
[AC] ip pool guest
[AC-ip-pool-guest] network 192.168.102.0 mask 255.255.255.0
[AC-ip-pool-guest] gateway-list 192.168.102.1
[AC-ip-pool-guest] dns-list 114.114.114.114
[AC-ip-pool-guest] excluded-ip-address 192.168.102.1 192.168.102.9
[AC-ip-pool-guest] lease day 1
[AC-ip-pool-guest] quit
[AC] ip route-static 0.0.0.0 0.0.0.0 192.168.100.254
```

#### 35.3.3 出口路由器 AR 的完整配置

先配接口地址和路由：

```text
<Huawei> system-view
[Huawei] sysname AR
[AR] interface GigabitEthernet0/0/0
[AR-GigabitEthernet0/0/0] ip address 192.168.100.254 255.255.255.0
[AR-GigabitEthernet0/0/0] quit
[AR] interface GigabitEthernet0/0/1
[AR-GigabitEthernet0/0/1] ip address 202.1.1.2 255.255.255.0
[AR-GigabitEthernet0/0/1] quit
[AR] ip route-static 0.0.0.0 0.0.0.0 202.1.1.1
[AR] ip route-static 192.168.101.0 255.255.255.0 192.168.100.1
[AR] ip route-static 192.168.102.0 255.255.255.0 192.168.100.1
```

再配 NAT。用 ACL 匹配需要转换的网段，然后在外部口做 nat outbound：

```text
[AR] acl number 3000
[AR-acl-adv-3000] rule 5 permit ip source 192.168.101.0 0.0.0.255
[AR-acl-adv-3000] rule 10 permit ip source 192.168.102.0 0.0.0.255
[AR-acl-adv-3000] quit
[AR] interface GigabitEthernet0/0/1
[AR-GigabitEthernet0/0/1] nat outbound 3000
```

最后，实现需求 N2 和 N5 中的"访客隔离与限速"。访客网段不能访问员工网段和内网管理段，用 ACL 拒绝；同时给访客整体限速，避免有人用访客网开迅雷把出口带宽吃满：

```text
[AR] acl number 3001
[AR-acl-adv-3001] rule 5 deny ip source 192.168.102.0 0.0.0.255 destination 192.168.101.0 0.0.0.255
[AR-acl-adv-3001] rule 10 deny ip source 192.168.102.0 0.0.0.255 destination 192.168.99.0 0.0.0.255
[AR-acl-adv-3001] rule 15 permit ip source 192.168.102.0 0.0.0.255
[AR-acl-adv-3001] quit
[AR] interface GigabitEthernet0/0/0
[AR-GigabitEthernet0/0/0] traffic-filter inbound acl 3001
[AR] qos car acl 3001 cir 20480000
```

#### 35.4.1 第一步：看 AP 是否成功上线

在 AC 上执行：

```text
<AC> display ap all Total AP information:
```

#### 35.5.1 排障。如果是 confirm 之类的中间状态，多半是 AC 和 AP 版本不兼容或证书校验没过。

```text
<SW-POE1> display poe power
```

现象：周六布完线，1F 两台 AP 的指示灯狂闪但始终不亮"正常"灯。在 AC 上执行 display ap all，只看到两台 AP 的记录，State 列是 idle，STA 数为 0。员工还没来，但下周就要验收，你后背开始冒汗。

```text
<SW-POE1> display poe interface GigabitEthernet0/0/1
```

第二步查 Option 43 和 CAPWAP 源：

```text
[SW-POE1] interface Vlanif100
[SW-POE1-Vlanif100] display this
```

```text
[SW-POE1] ip pool ap-mgmt
[SW-POE1-ip-pool-ap-mgmt] option 43 sub-option 2 ip-address 192.168.100.1
[SW-POE1-ip-pool-ap-mgmt] quit
```

```text
<SW-POE1> display ip pool name ap-mgmt
```

#### 35.4.2 第二步：看 VAP 是否成功下发

AP 上线只是"人到了"，还要确认"活儿分到了"—也就是 VAP 模板有没有真正下发到射频上。在 AC 上执行：

```text
<AC> display vap
```

> 参考输出：`SSID: HC-Staff`

再用终端视角验证"手机能不能搜到、连上、拿到地址"：

```text
<AC> display station ssid HC-Staff
<AC> display station ssid HC-Guest 0011-2233-77aa 2 AP-2F-A HC-Guest 192.168.102.8 run -48
```

> 参考输出：`Rf/WLAN : Radio 0/WLAN 1 STA MAC AP ID AP name SSID IP address State RSSI 0011-2233-4455 0 AP-1F-A HC-Staff 192.168.101.12 run -55 0011-2233-44a1 1 AP-1F-B HC-Staff 192.168.101.13 run -63`

#### 35.4.3 第三步：端到端业务测试

前面都正常，最后测"能不能真的用"。按顺序做四件事：

```text
<PC-Staff> ping 192.168.101.1
<PC-Staff> ping 114.114.114.114
<PC-Staff> tracert 8.8.8.8
<AR> display nat session all
```

#### 35.5.2 故障二：AP 正常在线，但手机搜不到 HC-Staff 或提示密码错误

排查步骤：先确认是"没广播"还是"认证失败"。第一步看 VAP 下发了没有：

```text
<AC> display vap
```

> 参考输出：`SSID: HC-Guest`

第二步追查为什么没绑定。回忆 35.3.2 的配置—昨晚为了"加强安全"，你把员工密码从 Huawei@2025 改成 Huawei@2026，改完后保存了配置，但当时 AC 提示"配置需在 AP 组下重新应用"。你没在意，直接下班了。

```text
<AC-wlan-view> display security-profile name sec-staff
```

根因：修改模板后未在 AP 组下重新应用，配置变更没有同步到 AP。

```text
[AC-wlan-view] ap-group name office
[AC-wlan-ap-group-office] undo vap-profile wlan 1 radio 0
[AC-wlan-ap-group-office] undo vap-profile wlan 1 radio 1
[AC-wlan-ap-group-office] vap-profile vap-staff wlan 1 radio 0
[AC-wlan-ap-group-office] vap-profile vap-staff wlan 1 radio 1
[AC-wlan-ap-group-office] quit
```

```text
<AC> display vap
```

> 参考输出：`SSID: HC-Staff WLAN ID: 1 VAP state: normal SSID: HC-Guest WLAN ID: 2 VAP state: normal`

#### 35.5.3 故障三：能连上 HC-Staff、拿到地址，但上不了网

排查步骤：按"网关 → 路由 → NAT"逐层击破。第一步测网关：

```text
<PC-Staff> ping 192.168.101.1
```

```text
<AC> display ip routing-table | include 0.0.0.0
```

```text
[AR] display acl 3000
```

> 参考输出：`Advanced ACL 3000, 1 rule`

```text
[AR] ip route-static 192.168.101.0 255.255.255.0 192.168.100.1
[AR] acl number 3000
[AR-acl-adv-3000] rule 5 permit ip source 192.168.101.0 0.0.0.255
[AR] display acl 3000
```

> 参考输出：`Advanced ACL 3000, 2 rules`

### 第36章 案例：校园网宿舍区改造

> 晚上十点，某职业技术学院网络中心的电话响了，学生处老师劈头盖脸一句："老师，六号宿舍楼又全断了！学生们在群里刷屏，说明天要投诉到校长信箱！"你赶到机房，一看出口带宽曲线—平时 200Mbps 的流量，此刻被几个 IP 占得死死的；再查日志，满屏都是 ARP 冲突告警。更糟的是，学生私接的无线路由器在宿舍里"隔空打架"，广播包像潮水一样淹了整栋楼。

#### 36.3.1 接入交换机 SW-ACC-1F-1 的完整配置

先看 VLAN 与端口基础配置：

```text
<Huawei> system-view
[Huawei] sysname SW-ACC-1F-1
[SW-ACC-1F-1] vlan batch 900 1101 to 1108
[SW-ACC-1F-1] interface GigabitEthernet0/0/1
[SW-ACC-1F-1-GigabitEthernet0/0/1] port link-type access
[SW-ACC-1F-1-GigabitEthernet0/0/1] port default vlan 1101
[SW-ACC-1F-1-GigabitEthernet0/0/1] quit
[SW-ACC-1F-1] interface GigabitEthernet0/0/24
[SW-ACC-1F-1-GigabitEthernet0/0/24] port link-type trunk
[SW-ACC-1F-1-GigabitEthernet0/0/24] port trunk allow-pass vlan 900 1101 to 1108
[SW-ACC-1F-1-GigabitEthernet0/0/24] quit
```

```text
[SW-ACC-1F-1] interface GigabitEthernet0/0/1
[SW-ACC-1F-1-GigabitEthernet0/0/1] port-security enable
[SW-ACC-1F-1-GigabitEthernet0/0/1] port-security max-mac-num 3
[SW-ACC-1F-1-GigabitEthernet0/0/1] port-security protect-action restrict
[SW-ACC-1F-1-GigabitEthernet0/0/1] port-security mac-address sticky
[SW-ACC-1F-1-GigabitEthernet0/0/1] quit
```

DHCP Snooping 与 ARP 防护（防假 DHCP、防 ARP 欺骗）：这是本项目的"安全核心三件套"。

```text
[SW-ACC-1F-1] dhcp enable
[SW-ACC-1F-1] dhcp snooping enable
[SW-ACC-1F-1] dhcp snooping check dhcp-chaddr enable
[SW-ACC-1F-1] interface GigabitEthernet0/0/24
[SW-ACC-1F-1-GigabitEthernet0/0/24] dhcp snooping trusted
[SW-ACC-1F-1-GigabitEthernet0/0/24] quit
[SW-ACC-1F-1] arp anti-attack check user-bind enable
[SW-ACC-1F-1] arp anti-attack gateway-duplicate enable
[SW-ACC-1F-1] interface GigabitEthernet0/0/1
[SW-ACC-1F-1-GigabitEthernet0/0/1] ip source check user-bind enable
[SW-ACC-1F-1-GigabitEthernet0/0/1] arp limit 8
```

风暴控制（防广播风暴）：学生把网线自环或私接交换机形成环路时，广播包会指数级放大，必须在该端口自动限流或阻断。

```text
[SW-ACC-1F-1] interface GigabitEthernet0/0/1
[SW-ACC-1F-1-GigabitEthernet0/0/1] storm-control broadcast enable
[SW-ACC-1F-1-GigabitEthernet0/0/1] storm-control broadcast min-rate 1000
[SW-ACC-1F-1-GigabitEthernet0/0/1] storm-control broadcast max-rate 2000
[SW-ACC-1F-1-GigabitEthernet0/0/1] storm-control interval 5
[SW-ACC-1F-1-GigabitEthernet0/0/1] storm-control action block
[SW-ACC-1F-1-GigabitEthernet0/0/1] quit
```

802.1X 认证（让学生用账号上网）：802.1X 是端口级网络准入控制，学生不认证就只能访问认证服务器，认证通过后才放行正常网络访问。

```text
[SW-ACC-1F-1] dot1x enable
[SW-ACC-1F-1] dot1x authentication-method eap
[SW-ACC-1F-1] radius-server template radius-auth
[SW-ACC-1F-1-radius-radius-auth] radius-server authentication 10.10.253.10 1812
[SW-ACC-1F-1-radius-radius-auth] radius-server accounting 10.10.253.10 1813
[SW-ACC-1F-1-radius-radius-auth] radius-server shared-key cipher Huawei@Campus
[SW-ACC-1F-1-radius-radius-auth] quit
[SW-ACC-1F-1] aaa
[SW-ACC-1F-1-aaa] authentication-scheme dorm-auth
[SW-ACC-1F-1-aaa-authen-dorm-auth] authentication-mode radius
[SW-ACC-1F-1-aaa] quit
[SW-ACC-1F-1] domain default
[SW-ACC-1F-1-aaa-domain-default] authentication-scheme dorm-auth
[SW-ACC-1F-1-aaa-domain-default] radius-server radius-auth
[SW-ACC-1F-1-aaa-domain-default] quit
[SW-ACC-1F-1] interface GigabitEthernet0/0/1
[SW-ACC-1F-1-GigabitEthernet0/0/1] dot1x enable
```

**逐行解释**

> sysname SW-ACC-1F-1：命名规则"楼层-序号"，排障时看名字就知道位置。 vlan batch 900 1101 to 1108：批量创建管理 VLAN 900 和 101~108 宿舍的 VLAN。to 关键字一次创建连续 VLAN，比逐个写省事得多。 interface GigabitEthernet0/0/1 + port link-type access + port default vlan 1101：GE0/0/1 接 101 宿舍，设为 Access 口并划入 VLAN 1101。每个房间独占一个 VLAN，私接设备即使塞进交换机，也只能在自己房间 VLAN 里折腾。 port link-type trunk + port trunk allow-pass vlan 900 1101 to 1108：上联口设为 Trunk，放行管理 VLAN 和本楼的 8 个房间 VLAN。再次强调—华为 Trunk 默认只放行 VLAN 1，这行不配全楼不通。端口安全（防私接）：限制每个端口能学习的 MAC 地址数量，学生私接路由器或交换机时 MAC 会暴增，触发保护动作。

#### 36.3.2 汇聚交换机 SW-AGG1 的完整配置

先看 Eth-Trunk 与 Trunk：

```text
<Huawei> system-view
[Huawei] sysname SW-AGG1
[SW-AGG1] vlan batch 900 1101 to 1116 1201 to 1216
[SW-AGG1] interface Eth-Trunk 1
[SW-AGG1-Eth-Trunk-1] mode lacp-static
[SW-AGG1-Eth-Trunk-1] port link-type trunk
[SW-AGG1-Eth-Trunk-1] port trunk allow-pass vlan all
[SW-AGG1-Eth-Trunk-1] quit
[SW-AGG1] interface GigabitEthernet0/0/23
[SW-AGG1-GigabitEthernet0/0/23] eth-trunk 1
[SW-AGG1] interface GigabitEthernet0/0/24
[SW-AGG1-GigabitEthernet0/0/24] eth-trunk 1
[SW-AGG1] interface GigabitEthernet0/0/1
[SW-AGG1-GigabitEthernet0/0/1] port link-type trunk
[SW-AGG1-GigabitEthernet0/0/1] port trunk allow-pass vlan 900 1101 to 1116
```

再看 MSTP 防环：

```text
[SW-AGG1] stp enable
[SW-AGG1] stp mode mstp
[SW-AGG1] stp region-configuration
[SW-AGG1-mst-region] region-name dorm
[SW-AGG1-mst-region] instance 1 vlan 900 1101 to 1616
[SW-AGG1-mst-region] active region-configuration
[SW-AGG1-mst-region] quit
[SW-AGG1] stp instance 1 root primary
[SW-AGG2] stp enable
[SW-AGG2] stp mode mstp
[SW-AGG2] stp region-configuration
[SW-AGG2-mst-region] region-name dorm
[SW-AGG2-mst-region] instance 1 vlan 900 1101 to 1616
[SW-AGG2-mst-region] active region-configuration
[SW-AGG2-mst-region] quit
[SW-AGG2] stp instance 1 root secondary
```

最后是管理 VLANIF：

```text
[SW-AGG1] interface Vlanif900
[SW-AGG1-Vlanif900] ip address 10.10.254.2 255.255.255.0
[SW-AGG1-Vlanif900] quit
[SW-AGG1] ip route-static 0.0.0.0 0.0.0.0 10.10.254.1
```

#### 36.3.3 核心交换机 SW-CORE1/SW-CORE2 的完整配置

先看 VLANIF 网关与 VRRP。以 101 宿舍（VLAN 1101，网段 10.10.0.0/28）为例：

```text
<Huawei> system-view
[Huawei] sysname SW-CORE1
[SW-CORE1] dhcp enable
[SW-CORE1] vlan batch 900 910 1101 to 1616
[SW-CORE1] interface Vlanif1101
[SW-CORE1-Vlanif1101] ip address 10.10.0.2 255.255.255.240
[SW-CORE1-Vlanif1101] vrrp vrid 1 virtual-ip 10.10.0.1
[SW-CORE1-Vlanif1101] vrrp vrid 1 priority 120
[SW-CORE1-Vlanif1101] vrrp vrid 1 preempt-mode timer delay 20
[SW-CORE1-Vlanif1101] dhcp select relay
[SW-CORE1-Vlanif1101] dhcp relay server-ip 10.10.253.10
[SW-CORE1-Vlanif1101] quit
[SW-CORE2] interface Vlanif1101
[SW-CORE2-Vlanif1101] ip address 10.10.0.3 255.255.255.240
[SW-CORE2-Vlanif1101] vrrp vrid 1 virtual-ip 10.10.0.1
[SW-CORE2-Vlanif1101] vrrp vrid 1 priority 100
[SW-CORE2-Vlanif1101] dhcp select relay
[SW-CORE2-Vlanif1101] dhcp relay server-ip 10.10.253.10
```

```text
[SW-CORE1] ospf 1 router-id 1.1.1.1
[SW-CORE1-ospf-1] area 0
[SW-CORE1-ospf-1-area-0.0.0.0] network 10.10.0.0 0.0.255.255
[SW-CORE1-ospf-1-area-0.0.0.0] quit
[SW-CORE1-ospf-1] quit
[SW-CORE1] ip route-static 0.0.0.0 0.0.0.0 10.10.254.254
[SW-CORE2] ospf 1 router-id 2.2.2.2
[SW-CORE2-ospf-1] area 0
[SW-CORE2-ospf-1-area-0.0.0.0] network 10.10.0.0 0.0.255.255
[SW-CORE2-ospf-1-area-0.0.0.0] quit
```

最后做限速。需求 N3 要求防止带宽争抢，我们在核心上对每间宿舍 VLAN 做 CAR 监管，每间4Mbps（4 人共享，人均 1Mbps，看视频够用，开迅雷就卡）：

```text
[SW-CORE1] acl number 3000
[SW-CORE1-acl-adv-3000] rule 5 permit ip source 10.10.0.0 0.0.0.15
[SW-CORE1-acl-adv-3000] quit
[SW-CORE1] traffic classifier c-dorm
[SW-CORE1-classifier-c-dorm] if-match acl 3000
[SW-CORE1-classifier-c-dorm] quit
[SW-CORE1] traffic behavior b-dorm
[SW-CORE1-behavior-b-dorm] car cir 4096000
[SW-CORE1-behavior-b-dorm] quit
[SW-CORE1] traffic policy p-dorm
[SW-CORE1-trafficpolicy-p-dorm] classifier c-dorm behavior b-dorm
[SW-CORE1-trafficpolicy-p-dorm] quit
[SW-CORE1] interface Vlanif1101
[SW-CORE1-Vlanif1101] traffic-policy p-dorm inbound
```

**逐行解释**

> vlan batch 900 910 1101 to 1616：核心上要创建所有 VLAN，因为每个 VLAN 都有对应的 VLANIF 网关。这里用 to 一次创建 1101~1616 的连续 VLAN（实际包含楼层间的间隔，华为会按范围创建所有编号，规划时要确认没有多余 VLAN 被误创建）。 interface Vlanif1101 + ip address 10.10.0.2 255.255.255.240：CORE1 的物理地址用 .2。注意掩码 /28 写成 255.255.255.240，和规划表一致。 vrrp vrid 1 virtual-ip 10.10.0.1：创建 VRRP 备份组 1，虚拟 IP 为 .1—这就是学生电脑里填的默认网关。学生完全感知不到后台有两台核心。 vrrp vrid 1 priority 120：CORE1 优先级 120（默认 100），优先级高的成为 Master。把性能更强、位置更优的核心设为主用。 vrrp vrid 1 preempt-mode timer delay 20：抢占延迟 20 秒。主核心故障恢复后，不立即抢回 Master，等 20 秒确认稳定再切回，避免链路抖动造成网关反复切换。 CORE2 用 .3、优先级 100、同样的虚拟 IP，作为 Backup。两台核心的虚拟 IP 必须完全相同，否则不是同一个备份组。 dhcp select relay + dhcp relay server-ip 10.10.253.10：VLANIF 上启用 DHCP 中继，把学生的 DHCP 请求转发给服务器区的 DHCP 服务器。这样地址池集中管理，两台核心都不用各自维护 96 个池，主备切换时 DHCP 不受影响。其余 95 个 VLAN 的 VLANIF 按同样模板配置：CORE1 用 .2、CORE2 用 .3、虚拟 IP 用 .1，VRRP 组号按房间编号递增（1101 用 vrid 1，1102 用 vrid 2……），dhcp relay server-ip 都指向 10.10.253.10。96 行配置用脚本批量生成，建议生成后用 display current-configuration | include vrrp 抽查。接着配 OSPF，让核心与各网段、出口互通：

#### 36.3.4 出口防火墙 FW 的完整配置

先配区域和接口地址：

```text
<Huawei> system-view
[Huawei] sysname FW
[FW] firewall zone trust
[FW-zone-trust] add interface GigabitEthernet0/0/0
[FW-zone-trust] quit
[FW] firewall zone untrust
[FW-zone-untrust] add interface GigabitEthernet0/0/1
[FW-zone-untrust] quit
[FW] firewall zone dmz
[FW-zone-dmz] add interface GigabitEthernet0/0/2
[FW-zone-dmz] quit
[FW] interface GigabitEthernet0/0/0
[FW-GigabitEthernet0/0/0] ip address 10.10.254.254 255.255.255.0
[FW] interface GigabitEthernet0/0/1
[FW-GigabitEthernet0/0/1] ip address 202.1.1.2 255.255.255.0
[FW] interface GigabitEthernet0/0/2
[FW-GigabitEthernet0/0/2] ip address 10.10.253.254 255.255.255.0
```

再配安全策略，默认拒绝、按需放行：

```text
[FW] security-policy
[FW-policy-security] rule name dorm_to_internet
[FW-policy-security-rule-dorm_to_internet] source-zone trust
[FW-policy-security-rule-dorm_to_internet] destination-zone untrust
[FW-policy-security-rule-dorm_to_internet] source-address 10.10.0.0 255.255.0.0
[FW-policy-security-rule-dorm_to_internet] action permit
[FW-policy-security-rule-dorm_to_internet] quit
[FW-policy-security] rule name core_to_server
[FW-policy-security-rule-core_to_server] source-zone trust
[FW-policy-security-rule-core_to_server] destination-zone dmz
[FW-policy-security-rule-core_to_server] source-address 10.10.254.0 255.255.255.0
[FW-policy-security-rule-core_to_server] destination-address 10.10.253.10 32
[FW-policy-security-rule-core_to_server] action permit
[FW-policy-security-rule-core_to_server] quit
[FW-policy-security] rule name deny_dorm_to_server
[FW-policy-security-rule-deny_dorm_to_server] source-zone trust
[FW-policy-security-rule-deny_dorm_to_server] destination-zone dmz
[FW-policy-security-rule-deny_dorm_to_server] source-address 10.10.0.0 255.255.0.0
[FW-policy-security-rule-deny_dorm_to_server] action deny
```

接着配 NAT，让学生共享公网地址上网：

```text
[FW] nat-policy
[FW-policy-nat] rule name dorm_nat
[FW-policy-nat-rule-dorm_nat] source-zone trust
[FW-policy-nat-rule-dorm_nat] destination-zone untrust
[FW-policy-nat-rule-dorm_nat] source-address 10.10.0.0 255.255.0.0
[FW-policy-nat-rule-dorm_nat] action source-nat easy-ip
[FW-policy-nat-rule-dorm_nat] quit
[FW] ip route-static 0.0.0.0 0.0.0.0 202.1.1.1
[FW] ip route-static 10.10.0.0 255.255.0.0 10.10.254.1
```

最后是与认证服务器的联动配置。防火墙通过 RADIUS 与认证服务器对接，未认证用户的会话不会建立；同时做出口总带宽兜底：

```text
[FW] radius-server template radius-auth
[FW-radius-radius-auth] radius-server authentication 10.10.253.10 1812
[FW-radius-radius-auth] radius-server accounting 10.10.253.10 1813
[FW-radius-radius-auth] radius-server shared-key cipher Huawei@Campus
[FW-radius-radius-auth] quit
[FW] qos car acl 3000 cir 200000000
```

#### 36.4.1 二层安全验证：把"防护有没有生效"变成看得见的证据

第一件，端口安全表。执行 display port-security interface GigabitEthernet0/0/1 看 101 宿舍端口的安全状态：

```text
<SW-ACC-1F-1> display port-security interface GigabitEthernet0/0/1
```

> 参考输出：`Port security: enable Max mac-num: 3 Protect action: restrict Sticky MAC: enable Secure MAC address count: 2`

第二件，DHCP Snooping 绑定表。这是判断"假 DHCP 防护是否生效"的核心证据：

```text
<SW-ACC-1F-1> display dhcp snooping user-bind all
<SW-ACC-1F-1> display dhcp snooping DHCP Snooping is enabled DHCP Snooping trust interface:
```

> 参考输出：`MAC address IP address VLAN Interface Lease 0011-2233-aa01 10.10.0.4 1101 GigabitEthernet0/0/1 2026-11-28 10:30 0011-2233-aa02 10.10.0.5 1101 GigabitEthernet0/0/1 2026-11-28 10:32 0011-2233-bb01 10.10.0.20 1102 GigabitEthernet0/0/2 2026-11-28 10:31`

第三件，ARP 表与 ARP 防护统计。在核心上看 101 宿舍的网关 ARP 是否正常：

```text
<SW-CORE1> display arp | include 10.10.0. IP ADDRESS MAC ADDRESS EXPIRE TYPE INTERFACE 10.10.0.4 0011-2233-aa01 18 D-Static
<SW-ACC-1F-1> display arp anti-attack statistics ARP packet check: 12543 packets, 0 discarded ARP limit: 0 packets discarded
```

> 参考输出：`Vlanif1101 10.10.0.5 0011-2233-aa02 20 D-Static Vlanif1101`

第四件，风暴控制与生成树状态：

```text
<SW-ACC-1F-1> display storm-control interface GigabitEthernet0/0/1 Broadcast: enable min-rate: 1000 pps max-rate: 2000 pps Action: block Status: normal
<SW-AGG1> display stp brief
```

> 参考输出：`MSTID Port Role STP State Protection 1 GigabitEthernet0/0/23 ROOT FORWARDING NONE 1 GigabitEthernet0/0/24 ALTE DISCARDING NONE`

#### 36.4.2 三层与业务验证：认证、网关、连通性一层层过

二层确认无误后，验证认证和三层业务。先看 802.1X 在线用户：

```text
<SW-ACC-1F-1> display dot1x interface
```

> 参考输出：`GigabitEthernet0/0/1 802.1X: enabled on GigabitEthernet0/0/1 Authentication method: EAP Online users: 2`

再看 VRRP 网关状态和 OSPF 邻居：

```text
<SW-CORE1> display vrrp Vlanif1101 | Virtual Router 1
```

最后是端到端连通性测试：

```text
<PC-101> ping 10.10.0.1
<PC-101> ping 10.10.253.10
<PC-101> ping 114.114.114.114
<PC-101> tracert 8.8.8.8
<FW> display firewall session table | include 10.10.0.4
```

#### 36.5.1 故障一：私接路由器导致 DHCP 混乱，学生 IP 乱跳

排查步骤：第一步在接入交换机上看 DHCP Snooping 绑定表和丢弃统计：

```text
<SW-ACC-1F-1> display dhcp snooping user-bind all | include 0011-2233-aa
<SW-ACC-1F-1> display dhcp snooping statistics Discarded DHCP reply packets: 3562
<SW-ACC-1F-1> display port-security interface GigabitEthernet0/0/1 Secure MAC address count: 3 Violation count: 47
```

> 参考输出：`MAC address IP address VLAN Interface Lease 0011-2233-aa01 192.168.1.100 1101 GigabitEthernet0/0/1 --`

解决：技术上，DHCP Snooping 与端口安全已把影响限制在单间宿舍（VLAN 1101），不会扩散到其他房间—这正是"每间宿舍一个 VLAN"的价值。管理上，把违规端口临时隔离并通知学生处：

```text
[SW-ACC-1F-1] interface GigabitEthernet0/0/1
[SW-ACC-1F-1-GigabitEthernet0/0/1] shutdown
[SW-ACC-1F-1-GigabitEthernet0/0/1] description VIOLATION-PRIVATE-ROUTER-20261128
```

#### 36.5.2 故障二：广播风暴导致全楼瞬间卡顿

排查步骤：第一步在核心上看哪台接入交换机的上联口流量异常：

```text
<SW-CORE1> display interface GigabitEthernet0/0/1 | include Broadcast
```

解决：先物理断开—到 305 宿舍拔掉违规网线。然后在接入交换机上把该端口的 storm-control 动作升级为 shutdown，并开启环路检测：

```text
[SW-ACC-3F-1] interface GigabitEthernet0/0/5
[SW-ACC-3F-1-GigabitEthernet0/0/5] storm-control action shutdown
[SW-ACC-3F-1-GigabitEthernet0/0/5] loopback-detect enable
[SW-ACC-3F-1-GigabitEthernet0/0/5] loopback-detect action shutdown
[SW-ACC-3F-1-GigabitEthernet0/0/5] quit
[SW-ACC-3F-1] stp enable
[SW-ACC-3F-1] stp mode mstp
```

#### 36.5.3 故障三：ARP 欺骗导致同学频繁掉线

排查步骤：第一步在核心上对比 ARP 表和 DHCP Snooping 绑定表—这是识别 ARP 欺骗最直接的方法：

```text
<SW-CORE1> display arp | include 10.10.3. IP ADDRESS MAC ADDRESS EXPIRE TYPE INTERFACE 10.10.3.1 0011-2233-dd01 12 D-Static
<SW-ACC-4F-1> display dhcp snooping user-bind all | include 1404
<SW-ACC-4F-1> display arp anti-attack statistics ARP packet check: 8932 packets, 1204 discarded
```

> 参考输出：`Vlanif1404 10.10.3.4 0011-2233-dd02 18 D-Static Vlanif1404 10.10.3.5 0011-2233-dd03 3 D-Static Vlanif1404`

> 参考输出：`MAC address IP address VLAN Interface 0011-2233-dd02 10.10.3.4 1404 GigabitEthernet0/0/1 0011-2233-dd03 10.10.3.5 1404 GigabitEthernet0/0/2`

第二步定位攻击者端口。在接入交换机上查哪个端口在大量发 ARP：

```text
<SW-ACC-4F-1> display arp anti-attack user-bind statistics Interface Checked Discarded
```

> 参考输出：`GigabitEthernet0/0/2 5120 1204`

解决：先隔离攻击端口，再在网关上做静态 ARP 绑定作为第二道防线：

```text
[SW-ACC-4F-1] interface GigabitEthernet0/0/2
[SW-ACC-4F-1-GigabitEthernet0/0/2] shutdown
[SW-CORE1] arp static 10.10.3.1 00e0-fc01-0001 vid 1404 interface Vlanif1404
[SW-CORE1] arp anti-attack gateway-duplicate enable
```

### 第37章 案例：数据中心服务器区网络

> 凌晨两点，你被一通电话从被窝里拽起来："兄弟，咱们机房那几十台服务器全断了一片，业务群已经炸锅了！"你迷迷糊糊连上设备一看，接入交换机只活了一台，服务器双网卡有一半插在"死"了的那台上。更要命的是，你本来以为两台核心做了冗余，结果其中一台挂掉后，另外一台根本没接管网关—原来之前那位工程师只堆了设备，没把"堆叠""跨设备聚合""网关冗余"这几件事真正做扎实。

#### 37.3.1 接入交换机 iStack 堆叠配置

先在 A1 上配置：

```text
<Huawei> system-view
[Huawei] sysname SW-ACCESS
[SW-ACCESS] stack
[SW-ACCESS-stack] stack slot 0 renumber 0
[SW-ACCESS-stack] stack slot 0 priority 200
[SW-ACCESS-stack] stack slot 0 domain 10
[SW-ACCESS-stack] quit
[SW-ACCESS] interface stack-port 0/1
[SW-ACCESS-stack-port0/1] port interface GigabitEthernet0/0/47 enable
[SW-ACCESS-stack-port0/1] port interface GigabitEthernet0/0/48 enable
[SW-ACCESS-stack-port0/1] quit
[SW-ACCESS] quit
<SW-ACCESS> save
```

```text
<Huawei> system-view
[Huawei] sysname SW-ACCESS
[SW-ACCESS] stack
[SW-ACCESS-stack] stack slot 0 renumber 1
[SW-ACCESS-stack] stack slot 0 priority 100
[SW-ACCESS-stack] stack slot 0 domain 10
[SW-ACCESS-stack] quit
[SW-ACCESS] interface stack-port 0/1
[SW-ACCESS-stack-port0/1] port interface GigabitEthernet0/0/47 enable
[SW-ACCESS-stack-port0/1] port interface GigabitEthernet0/0/48 enable
[SW-ACCESS-stack-port0/1] quit
[SW-ACCESS] quit
<SW-ACCESS> save
```

**逐行解释**

> system-view：进入系统视图，配置从这里开始。 sysname SW-ACCESS：给堆叠系统起统一名字。堆叠后两台共享一个配置和管理 IP，因此名字也统一。 stack：进入 iStack 配置视图，这里设置成员编号、优先级和域。 stack slot 0 renumber 0：把本地槽位 0 的成员编号设为 0。成员编号是堆叠系统里设备的"身份证"，必须全网唯一。 stack slot 0 priority 200：把成员 0 的堆叠优先级设为 200（取值范围 1~255，默认 100）。优先级高的在主交换机选举中胜出，这里让 A1 当主。 stack slot 0 domain 10：设置堆叠域为 10。同一堆叠域的成员才能互相发现并组建堆叠，避免相邻机柜的堆叠"串门"。 interface stack-port 0/1：进入堆叠逻辑口 0/1 视图。堆叠口是专门承载堆叠链路的逻辑接口。 port interface GigabitEthernet0/0/47 enable：把物理口 GE0/0/47 加入堆叠口，作为堆叠链路。 port interface GigabitEthernet0/0/48 enable：再加一条 GE0/0/48 做冗余堆叠链路，一条断了另一条顶上。 save：保存配置。堆叠参数修改后必须重启才生效，所以先保存再重启。在 A2 上做对应配置（注意成员编号改为 1、优先级保持默认较低）：

#### 37.3.2 核心交换机 CSS 堆叠配置

先在 C1 上配置：

```text
<Huawei> system-view
[Huawei] sysname SW-CORE
[SW-CORE] set css mode css-card
[SW-CORE] set css id 1
[SW-CORE] set css priority 200
[SW-CORE] css enable Info: CSS is enabled. Please reboot the switch.
<SW-CORE> save
```

```text
<Huawei> system-view
[Huawei] sysname SW-CORE
[SW-CORE] set css mode css-card
[SW-CORE] set css id 2
[SW-CORE] set css priority 100
[SW-CORE] css enable Info: CSS is enabled. Please reboot the switch.
<SW-CORE> save
```

**逐行解释**

> set css mode css-card：设置 CSS 模式为堆叠卡模式。S7700 支持堆叠卡和业务口两种模式，堆叠卡模式专用、性能更好。 set css id 1：设置本机的 CSS ID 为 1。两台核心的 ID 必须不同（1 和 2）。 set css priority 200：设置优先级 200，让 C1 成为主交换机（Master）。 css enable：使能 CSS 功能，系统会提示需要重启生效。 save：保存配置后重启。在 C2 上配置（ID 改为 2，优先级保持默认较低）：

#### 37.3.3 跨设备 Eth-Trunk 链路聚合配置

```text
<SW-ACCESS> system-view
[SW-ACCESS] interface Eth-Trunk 1
[SW-ACCESS-Eth-Trunk1] mode lacp-static
[SW-ACCESS-Eth-Trunk1] port link-type trunk
[SW-ACCESS-Eth-Trunk1] port trunk allow-pass vlan 10 20 30 40 99
[SW-ACCESS-Eth-Trunk1] quit
[SW-ACCESS] interface GigabitEthernet0/0/23
[SW-ACCESS-GigabitEthernet0/0/23] eth-trunk 1
[SW-ACCESS] interface GigabitEthernet1/0/24
[SW-ACCESS-GigabitEthernet1/0/24] eth-trunk 1
```

**逐行解释**

> interface Eth-Trunk 1：创建并进入逻辑聚合口 Eth-Trunk 1。 mode lacp-static：采用静态 LACP 模式，由 LACP 协议（IEEE 802.3ad/802.1AX）自动协商成员口的活动状态。跨设备聚合必须用 LACP 模式。 port link-type trunk：把聚合口设为 Trunk，承载多个 VLAN。 port trunk allow-pass vlan 10 20 30 40 99：放行业务 VLAN。忘了这行，所有 VLAN 都过不来 —这是最经典的"全网瘫痪"事故。 eth-trunk 1（GE1/0/1）：把 C1 上的 GE1/0/1 加入聚合组。 eth-trunk 1（GE2/0/1）：把 C2 上的 GE2/0/1 也加入同一个聚合组。这两个口分属 CSS 的两台成员，正体现了"跨设备"聚合。再在接入 iStack 上做同样配置（注意成员口是 GE0/0/23 和 GE1/0/24，分属 A1 和 A2）：

#### 37.3.4 VLANIF 网关与 MSTP 大二层配置

先创建 VLAN 和 VLANIF 网关：

```text
<SW-CORE> system-view
[SW-CORE] vlan batch 10 20 30 40 99
[SW-CORE] interface Vlanif10
[SW-CORE-Vlanif10] ip address 10.10.10.1 255.255.255.0
[SW-CORE-Vlanif10] quit
[SW-CORE] interface Vlanif20
[SW-CORE-Vlanif20] ip address 10.10.20.1 255.255.255.0
[SW-CORE-Vlanif20] quit
[SW-CORE] interface Vlanif30
[SW-CORE-Vlanif30] ip address 10.10.30.1 255.255.255.0
[SW-CORE-Vlanif30] quit
[SW-CORE] interface Vlanif40
[SW-CORE-Vlanif40] ip address 10.10.40.1 255.255.255.0
[SW-CORE-Vlanif40] quit
[SW-CORE] interface Vlanif99
[SW-CORE-Vlanif99] ip address 10.10.99.1 255.255.255.0
```

```text
[SW-CORE] stp enable
[SW-CORE] stp mode mstp
[SW-CORE] stp region-configuration
[SW-CORE-mst-region] region-name DC
[SW-CORE-mst-region] instance 1 vlan 10 20
[SW-CORE-mst-region] instance 2 vlan 30 40
[SW-CORE-mst-region] active region-configuration
[SW-CORE-mst-region] quit
[SW-CORE] stp instance 1 root primary
[SW-CORE] stp instance 2 root secondary
```

接入交换机也要配相同的 MST 域（域名、映射必须一致），并把上联口设为根口：

```text
<SW-ACCESS> system-view
[SW-ACCESS] stp enable
[SW-ACCESS] stp mode mstp
[SW-ACCESS] stp region-configuration
[SW-ACCESS-mst-region] region-name DC
[SW-ACCESS-mst-region] instance 1 vlan 10 20
[SW-ACCESS-mst-region] instance 2 vlan 30 40
[SW-ACCESS-mst-region] active region-configuration
```

**逐行解释**

> vlan batch 10 20 30 40 99：批量创建业务 VLAN。 interface Vlanif10 + ip address 10.10.10.1 255.255.255.0：为 VLAN 10 创建三层网关接口并配 IP。服务器把 10.10.10.1 设为默认网关，跨 VLAN 通信就由它转发。其余 VLANIF 同理。注意网关统一用 .1，与规划表一致，方便记忆和排障。再配置 MSTP，把不同 VLAN 映射到不同实例，实现负载分担与防环：逐行拆解： stp enable：全局开启生成树功能。 stp mode mstp：设为 MSTP 模式，兼容 RSTP 且支持多实例。 stp region-configuration：进入 MST 域配置视图。同一个域的交换机必须有相同的域名、VLAN 映射和修订级别，否则会被当作不同的域。 region-name DC：域名设为 DC。 instance 1 vlan 10 20：把 VLAN 10、20 映射到实例 1。 instance 2 vlan 30 40：把 VLAN 30、40 映射到实例 2。 active region-configuration：激活域配置。这一步千万不能忘，配完不激活等于没配。 stp instance 1 root primary：让核心 CSS 作为实例 1 的主根桥。 stp instance 2 root secondary：作为实例 2 的备根桥。这样两个实例的根桥可以分布在两台设备上，实现流量分担。

#### 37.3.5 服务器双网卡 bonding 配合

```text
<SW-ACCESS> system-view
[SW-ACCESS] vlan batch 10 20 30 40 99
[SW-ACCESS] interface GigabitEthernet0/0/1
[SW-ACCESS-GigabitEthernet0/0/1] port link-type access
[SW-ACCESS-GigabitEthernet0/0/1] port default vlan 10
[SW-ACCESS-GigabitEthernet0/0/1] stp edged-port enable
[SW-ACCESS-GigabitEthernet0/0/1] quit
[SW-ACCESS] interface GigabitEthernet1/0/1
[SW-ACCESS-GigabitEthernet1/0/1] port link-type access
[SW-ACCESS-GigabitEthernet1/0/1] port default vlan 10
[SW-ACCESS-GigabitEthernet1/0/1] stp edged-port enable
```

**逐行解释**

> DEVICE=bond0：定义逻辑网卡 bond0。 IPADDR=10.10.10.11：给 bond0 配业务 IP，服务器对外只呈现这一个 IP。 GATEWAY=10.10.10.1：指向核心 CSS 上的 VLANIF10 网关。 BONDING_OPTS="mode=4 miimon=100 lacp_rate=fast"：mode 4 即 802.3ad LACP，与交换机 LACP 模式握手；miimon=100 表示每 100 毫秒检测一次链路；lacp_rate=fast 表示 LACP 报文快速发送（每秒一次），故障切换更快。 MASTER=bond0 / SLAVE=yes：把 eth0、eth1 声明为 bond0 的从属网卡。交换机侧对应的服务器接入端口要划入同一 VLAN（以 A1 的 GE0/0/1 为例）：逐行拆解： port link-type access：服务器网卡接 Access 口，只属于一个 VLAN。 port default vlan 10：把口划入 VLAN 10（Web 业务区）。 stp edged-port enable：把口设为边缘端口。服务器不会形成环路，设为边缘端口后无需等待 STP 收敛，上线即转发，加快服务器上线速度。

#### 37.3.6 防火墙安全策略配置

配置思路：核心 CSS 通过 GE1/0/24 连接防火墙 FW。防火墙划分 trust（内网服务器区）、untrust （外网）区域，并配置安全策略实现业务隔离与 internet 访问。

```text
<FW> system-view
[FW] sysname FW
[FW] interface GigabitEthernet0/0/0
[FW-GigabitEthernet0/0/0] ip address 10.10.99.2 255.255.255.0
[FW] interface GigabitEthernet0/0/1
[FW-GigabitEthernet0/0/1] ip address 202.1.1.2 255.255.255.0
[FW] firewall zone trust
[FW-zone-trust] add interface GigabitEthernet0/0/0
[FW-zone-trust] quit
[FW] firewall zone untrust
[FW-zone-untrust] add interface GigabitEthernet0/0/1
[FW-zone-untrust] quit
```

```text
[FW] security-policy
[FW-policy-security] rule name server_to_internet
[FW-policy-security-rule-server_to_internet] source-zone trust
[FW-policy-security-rule-server_to_internet] destination-zone untrust
[FW-policy-security-rule-server_to_internet] source-address 10.10.10.0 255.255.255.0
[FW-policy-security-rule-server_to_internet] action permit
[FW-policy-security-rule-server_to_internet] quit
[FW-policy-security] rule name app_to_db
[FW-policy-security-rule-app_to_db] source-zone trust
[FW-policy-security-rule-app_to_db] destination-zone trust
[FW-policy-security-rule-app_to_db] source-address 10.10.20.0 255.255.255.0
[FW-policy-security-rule-app_to_db] destination-address 10.10.30.0 255.255.255.0
[FW-policy-security-rule-app_to_db] action permit
```

核心 CSS 上还需要一条默认路由把外网流量交给防火墙：

```text
[SW-CORE] ip route-static 0.0.0.0 0.0.0.0 10.10.99.2
```

**逐行解释**

> interface GigabitEthernet0/0/0 + ip address 10.10.99.2：防火墙内网口，连接核心的管理 VLANIF99 网段。 interface GigabitEthernet0/0/1 + ip address 202.1.1.2：防火墙外网口，连接 internet。 firewall zone trust / add interface GigabitEthernet0/0/0：把内网口加入信任区。 firewall zone untrust / add interface GigabitEthernet0/0/1：把外网口加入非信任区。安全策略与隔离（默认拒绝，按需放行）：

#### 37.4.1 逐项验证命令与预期输出

第一项，验证接入层 iStack 堆叠：

```text
<SW-ACCESS> display stack
```

第二项，验证核心 CSS 堆叠：

```text
<SW-CORE> display css status
```

第三项，验证跨设备 Eth-Trunk：

```text
<SW-CORE> display eth-trunk 1
```

第四项，验证 VLAN 与 VLANIF 网关：

```text
<SW-CORE> display vlan
<SW-CORE> display ip interface brief
```

第五项，验证 MSTP 状态：

```text
<SW-CORE> display stp brief
```

#### 37.5.1 故障一：堆叠分裂导致配置丢失

```text
<SW-ACCESS> display stack MemberID 0 Role Master MemberID 1 Role Master <-- 两个 Master！典型的堆叠分裂
<SW-ACCESS> display current-configuration | include vlan  # 发现两台配置不一致，部分 VLAN 只在其中一台上存在
```

解决：先物理恢复堆叠链路，然后配置 MAD 检测（推荐用 Eth-Trunk 做 MAD 或直接对堆叠口做BFD 检测），让分裂时只有一台保持活动：

```text
[SW-ACCESS] mad detect mode relay
[SW-ACCESS] interface Eth-Trunk 2
[SW-ACCESS-Eth-Trunk2] mad relay enable
```

#### 37.5.2 故障二：跨设备 Eth-Trunk 不通

```text
<SW-CORE> display eth-trunk 1 MemberName Status Weight GigabitEthernet1/0/1 Down 1 GigabitEthernet2/0/1 Down 1
<SW-CORE> display interface GigabitEthernet1/0/1  # 查看物理口详细状态，重点关注 LACP 状态和链路类型
<SW-CORE> display lacp statistics eth-trunk 1  # 查看 LACP 报文收发是否正常
```

解决：统一两端为 LACP 模式，并补全 VLAN 放行：

```text
[SW-ACCESS] interface Eth-Trunk 1
[SW-ACCESS-Eth-Trunk1] mode lacp-static
[SW-ACCESS-Eth-Trunk1] port trunk allow-pass vlan 10 20 30 40 99
```

#### 37.5.3 故障三：主备切换业务中断

```text
<SW-CORE> display css status CSS status : Enable Master/Backup : Backup <-- 备机已升主
<SW-CORE> display arp | include 10.10.10.1  # 查看网关 IP 对应的 MAC 地址是否变化
<SW-CORE> display interface Vlanif10  # 查看网关接口状态与 MAC
```

### 第38章 案例：VRRP 双网关高可靠改造

> 周五下午五点半，你正收拾包准备下班，运维群里突然炸了："内网全断！所有电脑都上不了网！"你冲到机房一看，核心交换机 SW1 的电源模块烧了，而全公司几百台电脑的默认网关，恰恰就配在这一台设备上。换电源、调配置、等重启—折腾了一个半小时，业务才恢复。老板当晚就拍板："必须给我改成双网关，一台挂了另一台自动顶上，切换时间不能超过几秒。"这就是本章要讲的经典改造：用 VRRP 把两个网关"合体"成一个虚拟网关，让网关故障对用户完全透明。

#### 38.3.1 SW1 主网关完整配置

配置思路：在 SW1 上创建业务 VLAN 10 和上行 VLAN 99，配置 VLANIF10 的实 IP （192.168.10.252），然后创建 VRRP 备份组 1，设置虚拟 IP、优先级 150、抢占延迟、通告间隔、认证，并跟踪上行接口和 BFD 会话。

```text
<Huawei> system-view
[Huawei] sysname SW1
[SW1] vlan batch 10 99
[SW1] interface GigabitEthernet0/0/23
[SW1-GigabitEthernet0/0/23] port link-type trunk
[SW1-GigabitEthernet0/0/23] port trunk allow-pass vlan 10 99
[SW1-GigabitEthernet0/0/23] quit
[SW1] interface GigabitEthernet0/0/1
[SW1-GigabitEthernet0/0/1] port link-type access
[SW1-GigabitEthernet0/0/1] port default vlan 99
[SW1-GigabitEthernet0/0/1] quit
```

```text
[SW1] interface Vlanif10
[SW1-Vlanif10] ip address 192.168.10.252 255.255.255.0
[SW1-Vlanif10] vrrp vrid 1 virtual-ip 192.168.10.1
[SW1-Vlanif10] vrrp vrid 1 priority 150
[SW1-Vlanif10] vrrp vrid 1 preempt-mode timer delay 20
[SW1-Vlanif10] vrrp vrid 1 timer advertise 1
[SW1-Vlanif10] vrrp vrid 1 authentication-mode simple plain Huawei@123
[SW1-Vlanif10] vrrp vrid 1 track interface GigabitEthernet0/0/1 reduced 60
[SW1-Vlanif10] quit
[SW1] interface Vlanif99
[SW1-Vlanif99] ip address 192.168.99.252 255.255.255.0
```

**逐行解释**

> system-view：进入系统视图。 sysname SW1：设备命名，方便多设备切换时不迷路。 vlan batch 10 99：创建业务 VLAN 10 和上行互联 VLAN 99。 interface GigabitEthernet0/0/23 + port link-type trunk + port trunk allow-pass vlan 10 99：连接接入交换机的下联口设为 Trunk，放行 VLAN 10 和 99。 interface GigabitEthernet0/0/1 + port link-type access + port default vlan 99：上行到路由器的口设为 Access 并划入 VLAN 99。这样 SW1 通过 VLANIF99 与路由器互通。配置 VLAN 和 Trunk 时有个容易忽略的点：VRRP 通告走的是 VLAN 10。SW1 和 SW2 必须能通过 VLAN 10 二层互通（经接入交换机或直连），通告才能送达。如果 SW1 的下联口没放行 VLAN 10，或者接入交换机上 VLAN 10 不通，两台核心就收不到对方通告，双双升主。所以配完 VLAN 后，先用 display vlan 10 确认两台核心都有 VLAN 10、且 Trunk 放行列表包含 VLAN 10，再往下配 VRRP。这一步的验证成本很低，但能避免 38.5.1 那种最头疼的双主故障。另外，VLAN 99 作为上行互联专用网段，不要和 VLAN 10 的业务混用。管理/互联 VLAN 独立是网络设计的基本原则—业务网的广播、风暴不该影响到核心之间的心跳和管理通道。本例把上行口做成 Access 划入 VLAN 99，简单明了；实际工程若一条上行要承载多个 VLAN，可改为 Trunk 并相应调整路由器子接口配置。接着配置 VLANIF 与 VRRP 主体：逐行拆解： interface Vlanif10：进入业务网关接口。 ip address 192.168.10.252 255.255.255.0：配置 SW1 在业务网段的实地址。注意它不是虚拟 IP。 vrrp vrid 1 virtual-ip 192.168.10.1：创建 VRRP 备份组 1，指定虚拟 IP 为 192.168.10.1。这一行是 VRRP 的"灵魂"，有了它，这个组才存在。 vrrp vrid 1 priority 150：把 SW1 的优先级设为 150，高于 SW2 的 100，确保它成为 Master。 vrrp vrid 1 preempt-mode timer delay 20：开启抢占并设置 20 秒延迟。主故障恢复后，等 20 秒再抢回，避免链路抖动导致的频繁切换。 vrrp vrid 1 timer advertise 1：把 VRRP 通告间隔设为 1 秒（默认也是 1 秒，此处显式写明）。 Master 每秒发一次通告告诉 Backup"我还活着"；Backup 连续 3 个周期（约 3 秒）收不到通告就认为 Master 挂了，升为主。 vrrp vrid 1 authentication-mode simple plain Huawei@123：配置简单明文认证，同一备份组内所有设备密码必须一致。认证能防止非法设备误入备份组抢 Master 。 vrrp vrid 1 track interface GigabitEthernet0/0/1 reduced 60：跟踪上行接口 GE0/0/1，该口 down 时优先级自动减 60（150→90），低于 SW2 的 100，触发 SW2 抢占。这是 V3 需求的核心配置。

#### 38.3.2 SW2 备网关完整配置

配置思路：SW2 的配置与 SW1 镜像对称，关键是 vrid 相同、虚拟 IP 相同、认证密码相同，但接口实IP 和优先级不同（192.168.10.253、优先级保持默认 100）。

```text
<Huawei> system-view
[Huawei] sysname SW2
[SW2] vlan batch 10 99
[SW2] interface GigabitEthernet0/0/23
[SW2-GigabitEthernet0/0/23] port link-type trunk
[SW2-GigabitEthernet0/0/23] port trunk allow-pass vlan 10 99
[SW2-GigabitEthernet0/0/23] quit
[SW2] interface GigabitEthernet0/0/1
[SW2-GigabitEthernet0/0/1] port link-type access
[SW2-GigabitEthernet0/0/1] port default vlan 99
[SW2-GigabitEthernet0/0/1] quit
```

这段和 SW1 类似，不再逐行重复。重点是下面的 VRRP 配置：

```text
[SW2] interface Vlanif10
[SW2-Vlanif10] ip address 192.168.10.253 255.255.255.0
[SW2-Vlanif10] vrrp vrid 1 virtual-ip 192.168.10.1
[SW2-Vlanif10] vrrp vrid 1 preempt-mode timer delay 20
[SW2-Vlanif10] vrrp vrid 1 timer advertise 1
[SW2-Vlanif10] vrrp vrid 1 authentication-mode simple plain Huawei@123
[SW2-Vlanif10] vrrp vrid 1 track interface GigabitEthernet0/0/1 reduced 60
[SW2-Vlanif10] quit
[SW2] interface Vlanif99
[SW2-Vlanif99] ip address 192.168.99.253 255.255.255.0
```

**逐行解释**

> ip address 192.168.10.253 255.255.255.0：SW2 的实地址，与 SW1 的 .252 不同，和虚拟 IP .1 也不同。 vrrp vrid 1 virtual-ip 192.168.10.1：必须与 SW1 完全一致（同组号、同虚拟 IP），否则两者不在同一个备份组，形不成主备。这里没有 priority 150，所以 SW2 使用默认优先级 100，低于 SW1 的 150，正常状态为 Backup。 authentication-mode simple plain Huawei@123：密码必须与 SW1 一致，否则认证失败，SW2 无法加入备份组。 track interface ... reduced 60：SW2 升主后如果自己的上行链路也断了，同样降优先级—虽然此时它已是 Master，降优先级没用了（Master 不比较优先级），但配合 BFD 和回程路由调整，仍能保证故障路径被感知。实际工程中备机的 track 配置主要为将来角色互换做准备。关键提醒：VRRP 备份组的"三同一异"—同 vrid、同虚拟 IP、同认证密码，异实 IP、异优先级。任何一项"同"没做到，主备关系就建立不起来。这是排障时第一个要核对的清单。 SW2 配完后，先在 SW2 上 display vrrp 确认它是 Backup、Master IP 指向 SW1 的 192.168.10.252。此刻先别急着把终端网关切到虚拟 IP—因为主设备 SW1 还没配，虚拟 IP 还没有 Master，现在切会造成断网。先把两台设备的 VRRP 状态都验正常，再统一把终端网关指向虚拟 IP，这是割接的安全顺序。对几百台终端，可以通过 DHCP 地址池统一修改默认网关字段，或者用域脚本批量推送，比逐台手工改高效得多。还有个实践中的问题：SW2 作为备机，平时不转发业务流量，它的性能可能被"浪费"了。要不要让两台设备都干活（双活）？VRRP 本身是主备协议，一个备份组里只有一台 Master。但可以通过多备份组实现负载分担：创建两个 VRRP 组，组 1 以 SW1 为主、组 2 以 SW2 为主，让一部分终端用组 1 的虚拟 IP 做网关、另一部分用组 2 的虚拟 IP 做网关。这样两台设备都在转发，资源充分利用，任一设备故障时另一台接管两个组。不过这会让配置翻倍、排障复杂，对本案例的规模没必要，了解即可。

#### 38.3.3 BFD 联动加速切换配置

在 SW1 上配置 BFD 会话：

```text
[SW1] bfd
[SW1-bfd] quit
[SW1] bfd atob bind peer-ip 192.168.10.253 interface Vlanif10 source-ip 192.168.10.252
[SW1-bfd-session-atob] discriminator local 1
[SW1-bfd-session-atob] discriminator remote 2
[SW1-bfd-session-atob] commit
[SW1-bfd-session-atob] quit
[SW1] interface Vlanif10
[SW1-Vlanif10] vrrp vrid 1 track bfd-session atob reduced 60
```

```text
[SW2] bfd
[SW2-bfd] quit
[SW2] bfd btoa bind peer-ip 192.168.10.252 interface Vlanif10 source-ip 192.168.10.253
[SW2-bfd-session-btoa] discriminator local 2
[SW2-bfd-session-btoa] discriminator remote 1
[SW2-bfd-session-btoa] commit
[SW2-bfd-session-btoa] quit
[SW2] interface Vlanif10
[SW2-Vlanif10] vrrp vrid 1 track bfd-session btoa reduced 60
```

**逐行解释**

> bfd：进入 BFD 视图，全局使能 BFD 功能。 bfd atob bind peer-ip 192.168.10.253 interface Vlanif10 source-ip 192.168.10.252：创建名为 atob 的 BFD 会话，检测对端 SW2 的 192.168.10.253，源 IP 用自己的 192.168.10.252，绑定在 Vlanif10 上。 discriminator local 1 / discriminator remote 2：设置本地标识符为 1、远端标识符为 2。BFD 会话靠这对标识符唯一确定，两端必须"交叉对应"—SW1 的 local 要对上 SW2 的 remote，反之亦然。 commit：提交配置。BFD 参数用"两段式"提交，commit 之前配置不生效，这是华为 BFD 的特色，忘了 commit 会话就起不来。 vrrp vrid 1 track bfd-session atob reduced 60：让 VRRP 跟踪这个 BFD 会话，BFD 检测到故障时优先级减 60。在 SW2 上配置对称的 BFD 会话：

#### 38.3.4 接入交换机双上联与 STP 配置

配置思路：接入交换机 ASW1 分别上联 SW1 和 SW2。两条上行链路会形成二层环路，必须用 MSTP 阻塞其中一条。我们把到 SW1 的链路设为优选（成本低），到 SW2 的链路成本高作为备份。

```text
<Huawei> system-view
[Huawei] sysname ASW1
[ASW1] vlan batch 10 99
[ASW1] stp enable
[ASW1] stp mode mstp
[ASW1] interface GigabitEthernet0/0/23
[ASW1-GigabitEthernet0/0/23] port link-type trunk
[ASW1-GigabitEthernet0/0/23] port trunk allow-pass vlan 10 99
[ASW1-GigabitEthernet0/0/23] stp instance 0 cost 20000
[ASW1-GigabitEthernet0/0/23] quit
[ASW1] interface GigabitEthernet0/0/24
[ASW1-GigabitEthernet0/0/24] port link-type trunk
[ASW1-GigabitEthernet0/0/24] port trunk allow-pass vlan 10 99
[ASW1-GigabitEthernet0/0/24] stp instance 0 cost 40000
```

配置 STP 后一定要用 display stp brief 看端口角色（ROOT/ALTE/DISCARDING），确认阻塞的是你期望的那条链路。STP 的根桥位置也要留意—建议手工把 SW1 设为根桥、SW2 设为备根桥，避免根桥被随机选举到接入交换机上（那会导致流量绕远、收敛异常）：

```text
[SW1] stp instance 0 root primary
[SW2] stp instance 0 root secondary
```

**逐行解释**

> stp enable + stp mode mstp：开启生成树并设为 MSTP 模式。 port link-type trunk + port trunk allow-pass vlan 10 99：两个上联口都设为 Trunk 并放行业务 VLAN。 stp instance 0 cost 20000（到 SW1）：设置路径开销 20000，较低，成为优选路径。 stp instance 0 cost 40000（到 SW2）：设置路径开销 40000，较高，正常情况下被 STP 阻塞作为备份。

#### 38.3.5 出口路由器配置

配置思路：路由器 R1 通过 VLAN 99 分别与 SW1（192.168.99.252）、SW2（192.168.99.253）互通。需要配置到业务网段 192.168.10.0/24 的回程路由，主下一跳指向 SW1、备下一跳指向 SW2（浮动静态路由），以及指向外网的默认路由。

```text
<Huawei> system-view
[Huawei] sysname R1
[R1] interface GigabitEthernet0/0/0
[R1-GigabitEthernet0/0/0] ip address 192.168.99.1 255.255.255.0
[R1-GigabitEthernet0/0/0] quit
[R1] interface GigabitEthernet0/0/1
[R1-GigabitEthernet0/0/1] ip address 192.168.99.2 255.255.255.0
[R1-GigabitEthernet0/0/1] quit
[R1] interface GigabitEthernet0/0/2
[R1-GigabitEthernet0/0/2] ip address 202.1.1.2 255.255.255.0
```

```text
[R1] ip route-static 192.168.10.0 255.255.255.0 192.168.99.252 preference 60
[R1] ip route-static 192.168.10.0 255.255.255.0 192.168.99.253 preference 100
[R1] ip route-static 0.0.0.0 0.0.0.0 202.1.1.1
```

**逐行解释**

> GigabitEthernet0/0/0 配 192.168.99.1：连接 SW1 的上行口。 GigabitEthernet0/0/1 配 192.168.99.2：连接 SW2 的上行口。 GigabitEthernet0/0/2 配 202.1.1.2：外网口。逐行拆解：第一条：到业务网段的回程路由，下一跳 SW1（192.168.99.252），优先级 60，主用。第二条：同样目的地，下一跳 SW2（192.168.99.253），优先级 100，备用。这就是浮动静态路由—平时不用，主路由失效时自动"浮"上来接管。华为设备静态路由默认优先级就是 60，这里显式写出便于理解。第三条：默认路由指向外网下一跳 202.1.1.1，让内网用户能上网。回程路由为什么也要冗余？因为 VRRP 只解决"终端→网关"方向，流量出了网关还要经过路由器回来。如果路由器到业务网段的回程路由只指 SW1，那么 VRRP 切到 SW2 后，去程走 SW2、回程却还找 SW1，而 SW1 此时可能已故障，回包就丢了。所以网关冗余必须配套回程路由冗余，否则只做了一半。浮动静态路由的工作机制值得再拆开看。路由表里到 192.168.10.0/24 有两条静态路由，优先级 60 的 （下一跳 SW1）和优先级 100 的（下一跳 SW2）。华为设备选路时优先选优先级数值小的，所以平时用 SW1 那条。当 SW1 故障、它的上行接口 down 时，指向 SW1 的路由因为"下一跳不可达"而自动失效，从路由表里消失；这时优先级 100 的那条就"浮"上来成为活动路由，回程流量改走 SW2 。整个过程不需要人工干预，和 VRRP 的配合天衣无缝。但这里有个前提：路由器必须能感知到"下一跳不可达"。如果 SW1 只是内部故障、但连接路由器的接口还是 up 的，路由器会继续把回包发给 SW1，而 SW1 转不出去—又是一个"半瘫"场景。解决方法和 VRRP 一样：给静态路由绑定 BFD 或 NQA 检测，让路由器能探测到下一跳的"真实可达性"，而不只看接口 up/down。华为静态路由支持 track bfd-session 参数，把回程路由和 BFD 会话绑定，故障时被检测的路由立即失效。这也是本书反复强调的道理：冗余不是配两条就完事，还要让系统知道什么时候该切。关于本章的地址简化：前面提到路由器两个口配同网段地址在实际设备上会冲突。规范做法是用两个 / 30 互联段，比如 SW1—R1 用 192.168.91.0/30（SW1 侧 .1、R1 侧 .2），SW2—R1 用 192.168.92.0/30（SW2 侧 .1、R1 侧 .2），然后回程路由分别指向 .1。本书为突出 VRRP 主线、减少地址干扰，用了简化的同网段示意，读者上机实验时请按规范做法调整。

#### 38.4.1 逐项验证命令与预期输出

第一项，在 SW1 上查看 VRRP 状态：

```text
<SW1> display vrrp
```

第二项，查看 VRRP 统计信息：

```text
<SW1> display vrrp statistics
```

第三项，查看 BFD 会话状态：

```text
<SW1> display bfd session all
```

第四项，验证接入交换机 STP 状态：

```text
<ASW1> display stp brief
```

#### 38.5.1 故障一：双 Master 冲突

```text
<SW1> display vrrp
```

解决：把 SW2 的优先级改回默认（删除 priority 配置或设为 100），并核对认证密码一致：

```text
[SW2-Vlanif10] undo vrrp vrid 1 priority
[SW2-Vlanif10] vrrp vrid 1 authentication-mode simple plain Huawei@123
```

#### 38.5.2 故障二：上行断了网关不切换

```text
<SW1> display vrrp
```

解决：确认 SW2 抢占模式开启，并适当缩短抢占延迟；同时把 track 扣减值算准（150−60=90 &lt;100）：

```text
[SW2-Vlanif10] vrrp vrid 1 preempt-mode timer delay 5
[SW1-Vlanif10] vrrp vrid 1 track interface GigabitEthernet0/0/1 reduced 60
```

#### 38.5.3 故障三：切换后不通

解决：确保 VRRP 新 Master 发送免费 ARP（华为设备默认会发。

```text
<SW2> reset arp all
<SW2> display arp | include 192.168.10
```

### 第39章 案例：OSPF 多区域骨干网

> 凌晨两点，电话响了。电话那头是华远集团的信息中心主任，语气里带着疲惫："我们上个季度又并购了一家工厂，现在全网四十多台三层设备，静态路由表已经改不动了。上周核心链路抖了一下， waited 了十几分钟才恢复，业务部门投诉电话打爆了。"你心里清楚，这不是加几条路由能解决的问题—网络长大了，该请 OSPF 多区域来"接管交通"了。这一章，我们就陪你从需求梳理走到割接验收，把总部、两个分支园区、出口 ASBR 串成一张规矩的多区域骨干网。

#### 39.3.2 总部 ABR—RT1 的完整配置

第一段，基础接口配置。

```text
<Huawei> system-view
[Huawei] sysname RT1
[RT1] interface LoopBack0
[RT1-LoopBack0] ip address 1.1.1.1 255.255.255.255
[RT1-LoopBack0] quit
[RT1] interface GigabitEthernet0/0/0
[RT1-GigabitEthernet0/0/0] description To-RT2-GE0/0/0
[RT1-GigabitEthernet0/0/0] ip address 10.0.12.1 255.255.255.252
[RT1-GigabitEthernet0/0/0] quit
[RT1] interface GigabitEthernet0/0/1
[RT1-GigabitEthernet0/0/1] description To-RT4-GE0/0/1
[RT1-GigabitEthernet0/0/1] ip address 10.0.14.1 255.255.255.252
[RT1-GigabitEthernet0/0/1] quit
[RT1] interface GigabitEthernet0/0/2
[RT1-GigabitEthernet0/0/2] description To-RT3-GE0/0/0-Area10
[RT1-GigabitEthernet0/0/2] ip address 10.1.13.1 255.255.255.252
[RT1-GigabitEthernet0/0/2] quit
[RT1] interface Vlanif10
[RT1-Vlanif10] ip address 192.168.10.1 255.255.255.0
[RT1-Vlanif10] quit
[RT1] interface Vlanif20
[RT1-Vlanif20] ip address 192.168.20.1 255.255.255.0
[RT1-Vlanif20] quit
```

```text
[RT1] ospf 1 router-id 1.1.1.1
[RT1-ospf-1] area 0
[RT1-ospf-1-area-0.0.0.0] network 1.1.1.1 0.0.0.0
[RT1-ospf-1-area-0.0.0.0] network 10.0.12.0 0.0.0.3
[RT1-ospf-1-area-0.0.0.0] network 10.0.14.0 0.0.0.3
[RT1-ospf-1-area-0.0.0.0] network 192.168.10.0 0.0.0.255
[RT1-ospf-1-area-0.0.0.0] network 192.168.20.0 0.0.0.255
[RT1-ospf-1-area-0.0.0.0] quit
[RT1-ospf-1] area 10
[RT1-ospf-1-area-0.0.0.10] network 10.1.13.0 0.0.0.3
[RT1-ospf-1-area-0.0.0.10] quit
[RT1-ospf-1] quit
```

```text
[RT1] ospf 1
[RT1-ospf-1] area 10
[RT1-ospf-1-area-0.0.0.10] abr-summary 192.168.30.0 255.255.254.0
[RT1-ospf-1-area-0.0.0.10] quit
[RT1-ospf-1] quit
```

**逐行解释**

> system-view：从用户视图进入系统视图，提示符从尖括号变成方括号，这是所有配置的总入口。 sysname RT1：给设备命名为 RT1，多台设备间切换时不会迷路。 interface LoopBack0：创建逻辑环回接口，配上 /32 的 1.1.1.1。Loopback 是"永远不会 down"的虚拟接口，用它做 Router ID 和 OSPF 通告最稳定。 description To-RT2-GE0/0/0：给接口写注释，说明这根线连到谁。这条命令不参与协议计算，但在排障时价值连城。 ip address 10.0.12.1 255.255.255.252：252 就是 /30，这个网段只有 10.0.12.0 和 10.0.12.3 两个保留地址，可用的是 .1 和 .2，专供点对点互联，一个地址都不浪费。 ip address 1.1.1.1 255.255.255.255：/32 是主机路由，表示这一个精确地址，Loopback 专用。第二段，启动 OSPF 进程并宣告网段。逐行拆解： ospf 1 router-id 1.1.1.1：启动 OSPF 进程 1，手工指定 Router ID。进程号 1 只是本地标识，不同设备可以不同，但同一台设备上要区分不同实例时才用不同号。 area 0：进入骨干区域视图。注意骨干区域的编号既是 0 也是 0.0.0.0，两者等价，系统会自动显示成 area-0.0.0.0。 network 1.1.1.1 0.0.0.0：把 Loopback 宣告进 Area 0。反掩码 0.0.0.0 表示精确匹配这一个地址。宣告 Loopback 的好处是其他路由器能学到这条稳定的 /32 主机路由，方便管理。 network 10.0.12.0 0.0.0.3：0.0.0.3 是 /30 的反掩码，匹配 10.0.12.0 ~ 10.0.12.3 四个地址，正好覆盖这个互联段。 network 192.168.10.0 0.0.0.255：反掩码 0.0.0.255 对应 /24，匹配整个 192.168.10.0/24 网段。这是新手最容易写反的地方—network 后面跟的是反掩码（wildcard mask），不是子网掩码。0 表示必须匹配，255 表示任意。 area 10：进入 Area 10 视图，只宣告了到 RT3 的互联段 10.1.13.0/30。业务网段 192.168.30.0/24 和 192.168.31.0/24 是在 RT3 上宣告的，RT1 不需要重复宣告。由于 RT1 同时属于 Area 0 和 Area 10，它自动成为 ABR，这是由配置决定的，不需要额外命令声明。第三段，在 ABR 上做路由汇总。这是本章的核心技术点。逐行拆解： abr-summary 192.168.30.0 255.255.254.0：把 Area 10 内的 192.168.30.0/24 和 192.168.31.0/24 聚合成一条 192.168.30.0/23，向 Area 0 通告。注意这里用的是正常的子网掩码 255.255.254.0，不是反掩码—这是abr-summary 和 network 命令的一个重要区别，很多工程师在这里栽跟头。汇总前，Area 0 里的设备会看到两条 /24 路由；汇总后只看到一条 /23。汇总减少了 LSA 数量和路由表规模，还把 Area 10 内部的网段抖动隔离在区域内部：只要汇总网段内还有一个地址可达，汇总路由就保持稳定，其他区域感知不到具体某个 /24 的震荡。汇总要生效，前提是分支网段地址连续（30 和 31 正好能聚合成 /23）。这再次印证了规划阶段"连续分配"的价值。

#### 39.3.3 总部 ABR—RT2 的完整配置

第一段，基础接口配置。

```text
<Huawei> system-view
[Huawei] sysname RT2
[RT2] interface LoopBack0
[RT2-LoopBack0] ip address 2.2.2.2 255.255.255.255
[RT2-LoopBack0] quit
[RT2] interface GigabitEthernet0/0/0
[RT2-GigabitEthernet0/0/0] description To-RT1-GE0/0/0
[RT2-GigabitEthernet0/0/0] ip address 10.0.12.2 255.255.255.252
[RT2-GigabitEthernet0/0/0] quit
[RT2] interface GigabitEthernet0/0/1
[RT2-GigabitEthernet0/0/1] description To-RT4-GE0/0/2
[RT2-GigabitEthernet0/0/1] ip address 10.0.24.2 255.255.255.252
[RT2-GigabitEthernet0/0/1] quit
[RT2] interface GigabitEthernet0/0/2
[RT2-GigabitEthernet0/0/2] description To-RT5-GE0/0/0-Area20
[RT2-GigabitEthernet0/0/2] ip address 10.2.25.2 255.255.255.252
[RT2-GigabitEthernet0/0/2] quit
```

**逐行解释**

> sysname RT2 改名为 RT2；Loopback0 配 2.2.2.2/32 作为 Router ID；三个物理口分别连接 RT1（10.0.12.2）、RT4（10.0.24.2）、RT5（10.2.25.2），掩码都是 /30。和 RT1 一样，description 注释把每条链路的去向写得明明白白。这里要特别注意：RT2 的 GE0/0/0 地址是 10.0.12.

#### 10.0.12.1 同处一个 /30 网段，两者互为对端，地址不能配置重复。

```text
[RT2] ospf 1 router-id 2.2.2.2
[RT2-ospf-1] area 0
[RT2-ospf-1-area-0.0.0.0] network 2.2.2.2 0.0.0.0
[RT2-ospf-1-area-0.0.0.0] network 10.0.12.0 0.0.0.3
[RT2-ospf-1-area-0.0.0.0] network 10.0.24.0 0.0.0.3
[RT2-ospf-1-area-0.0.0.0] quit
[RT2-ospf-1] area 20
[RT2-ospf-1-area-0.0.0.20] network 10.2.25.0 0.0.0.3
[RT2-ospf-1-area-0.0.0.20] quit
[RT2-ospf-1] quit
```

```text
[RT2] ospf 1
[RT2-ospf-1] area 20
[RT2-ospf-1-area-0.0.0.20] abr-summary 192.168.40.0 255.255.254.0
[RT2-ospf-1-area-0.0.0.20] quit
[RT2-ospf-1] quit
```

**逐行解释**

> ospf 1 router-id 2.2.2.2 启动进程并指定 Router ID；Area 0 里宣告了 Loopback 和两条到 RT1、RT4 的互联段；Area 20 里只宣告了到 RT5 的互联段 10.2.25.0/30。RT2 因此成为 Area 0 与 Area 20 之间的 ABR。注意 RT2 并没有宣告总部的 192.168.10.0/24 和 192.168.20.0/24—那两个网段挂在 RT1 下面，由 RT1 宣告即可，两台 ABR 各管各的区域，职责清晰。第三段，生产园区路由汇总。逐行拆解：在 Area 20 视图下把 192.168.40.0/24 和 192.168.41.0/24 聚合成 192.168.40.0/23。这样 Area 0 里的 RT1、RT4 只看到一条汇总路由，而不是两条明细。与 RT1 的汇总配合，总部核心的路由表从原来的"四个分支明细 + 若干互联"压缩成"两条汇总 + 若干互联"，规模显著下降。

#### 39.3.4 Area 10 内部路由器—RT3 的完整配置

```text
<Huawei> system-view
[Huawei] sysname RT3
[RT3] interface LoopBack0
[RT3-LoopBack0] ip address 3.3.3.3 255.255.255.255
[RT3-LoopBack0] quit
[RT3] interface GigabitEthernet0/0/0
[RT3-GigabitEthernet0/0/0] description To-RT1-GE0/0/2
[RT3-GigabitEthernet0/0/0] ip address 10.1.13.3 255.255.255.252
[RT3-GigabitEthernet0/0/0] quit
[RT3] interface GigabitEthernet0/0/1
[RT3-GigabitEthernet0/0/1] description To-RD-Switch
[RT3-GigabitEthernet0/0/1] ip address 192.168.30.1 255.255.255.0
[RT3-GigabitEthernet0/0/1] quit
[RT3] interface GigabitEthernet0/0/2
[RT3-GigabitEthernet0/0/2] description To-RD-Switch-2
[RT3-GigabitEthernet0/0/2] ip address 192.168.31.1 255.255.255.0
[RT3-GigabitEthernet0/0/2] quit
[RT3] ospf 1 router-id 3.3.3.3
[RT3-ospf-1] area 10
[RT3-ospf-1-area-0.0.0.10] network 3.3.3.3 0.0.0.0
[RT3-ospf-1-area-0.0.0.10] network 10.1.13.0 0.0.0.3
[RT3-ospf-1-area-0.0.0.10] network 192.168.30.0 0.0.0.255
[RT3-ospf-1-area-0.0.0.10] network 192.168.31.0 0.0.0.255
[RT3-ospf-1-area-0.0.0.10] quit
[RT3-ospf-1] quit
```

**逐行解释**

> 前面几行是接口配置：Loopback0 配 3.3.3.3/32；GE0/0/0 配 10.1.13.3/30 与 RT1 互联； GE0/0/1、GE0/0/2 分别配 192.168.30.1/24 和 192.168.31.1/24，作为两个研发业务网段的网关。 ospf 1 router-id 3.3.3.3：启动 OSPF 进程，Router ID 用 Loopback 地址。 area 10：只宣告了 Area 10，因为 RT3 是内部路由器，不跨区域。所有接口（Loopback、互联、两个业务网段）全部宣告进 Area 10。这里体现了多区域的隔离性：RT3 的 LSDB 里只有 Area 10 的链路信息，它看不到 Area 20 的细节，也不需要知道。它要访问生产园区，只需把包发给 ABR RT1，由 RT1 沿骨干区域转发。

#### 39.3.5 ASBR—出口路由器 RT4 的完整配置

```text
<Huawei> system-view
[Huawei] sysname RT4
[RT4] interface LoopBack0
[RT4-LoopBack0] ip address 4.4.4.4 255.255.255.255
[RT4-LoopBack0] quit
[RT4] interface GigabitEthernet0/0/0
[RT4-GigabitEthernet0/0/0] description To-ISP
[RT4-GigabitEthernet0/0/0] ip address 202.1.1.4 255.255.255.252
[RT4-GigabitEthernet0/0/0] quit
[RT4] interface GigabitEthernet0/0/1
[RT4-GigabitEthernet0/0/1] description To-RT1-GE0/0/1
[RT4-GigabitEthernet0/0/1] ip address 10.0.14.4 255.255.255.252
[RT4-GigabitEthernet0/0/1] quit
[RT4] interface GigabitEthernet0/0/2
[RT4-GigabitEthernet0/0/2] description To-RT2-GE0/0/1
[RT4-GigabitEthernet0/0/2] ip address 10.0.24.4 255.255.255.252
[RT4-GigabitEthernet0/0/2] quit
[RT4] ip route-static 0.0.0.0 0.0.0.0 202.1.1.1
```

```text
[RT4] ospf 1 router-id 4.4.4.4
[RT4-ospf-1] area 0
[RT4-ospf-1-area-0.0.0.0] network 4.4.4.4 0.0.0.0
[RT4-ospf-1-area-0.0.0.0] network 10.0.14.0 0.0.0.3
[RT4-ospf-1-area-0.0.0.0] network 10.0.24.0 0.0.0.3
[RT4-ospf-1-area-0.0.0.0] quit
[RT4-ospf-1] import-route static
[RT4-ospf-1] default-route-advertise
[RT4-ospf-1] quit
```

**逐行解释**

> GE0/0/0 配公网地址 202.1.1.4/30 对端是 ISP 的 202.1.1.1；GE0/0/1、GE0/0/2 分别连 RT1、RT2。最后一行 ip route-static 0.0.0.0 0.0.0.0 202.1.1.1 配置了一条指向 ISP 的静态默认路由 —这是通往互联网的"出口指示牌"，下一步要把它引入 OSPF 。第二段，OSPF 进程与默认路由引入。逐行拆解： Area 0 里宣告了 Loopback 和两条到 RT1、RT2 的互联段。RT4 只属于 Area 0，所以只有 area 0，没有别的区域。 import-route static：把静态路由引入 OSPF。我们只有一条静态默认路由，所以这句会把默认路由重分发进来。引入的路由在 OSPF 里以 Type-5 LSDB（外部 LSA）的形式泛洪。 default-route-advertise：更"专业"的默认路由通告方式，专门用来产生一条 Type-5 默认路由 （0.0.0.0/0）并通告给邻居。它和 import-route static 有重叠—如果两者都配，默认路由可能被通告两次。生产环境二选一即可：如果只想引入默认路由，用 default-route-advertise 更精准；如果还要引入别的静态网段，用 import-route static。这里为了演示两种写法都展示，实际项目中建议只用 default-route-advertise，因为它的语义更明确、更不容易误引入其他静态路由。 default-route-advertise 有个重要的行为：只有 RT4 自己路由表里存在活跃的 0.0.0.0/0 路由时，它才会向邻居通告默认路由。这叫"有条件的通告"—如果出口链路断了，静态默认路由失效，它就不通告，全网自动停止往 RT4 发外网流量，避免黑洞。如果希望无论有没有默认路由都强行通告，可加 always 参数，但那样出口断了还会继续吸流量，一般不用。

#### 39.3.6 Area 20 内部路由器—RT5 与 cost 主备调整

RT5 位于无锡生产园区，是只属于 Area 20 的内部路由器。它除了常规配置，还要承担"主备路径"的cost 调整任务。

```text
<Huawei> system-view
[Huawei] sysname RT5
[RT5] interface LoopBack0
[RT5-LoopBack0] ip address 5.5.5.5 255.255.255.255
[RT5-LoopBack0] quit
[RT5] interface GigabitEthernet0/0/0
[RT5-GigabitEthernet0/0/0] description To-RT2-GE0/0/2
[RT5-GigabitEthernet0/0/0] ip address 10.2.25.5 255.255.255.252
[RT5-GigabitEthernet0/0/0] ospf cost 100
[RT5-GigabitEthernet0/0/0] quit
[RT5] interface GigabitEthernet0/0/1
[RT5-GigabitEthernet0/0/1] description To-PRD-Switch
[RT5-GigabitEthernet0/0/1] ip address 192.168.40.1 255.255.255.0
[RT5-GigabitEthernet0/0/1] quit
[RT5] interface GigabitEthernet0/0/2
[RT5-GigabitEthernet0/0/2] description To-PRD-Switch-2
[RT5-GigabitEthernet0/0/2] ip address 192.168.41.1 255.255.255.0
[RT5-GigabitEthernet0/0/2] quit
[RT5] ospf 1 router-id 5.5.5.5
[RT5-ospf-1] area 20
[RT5-ospf-1-area-0.0.0.20] network 5.5.5.5 0.0.0.0
[RT5-ospf-1-area-0.0.0.20] network 10.2.25.0 0.0.0.3
[RT5-ospf-1-area-0.0.0.20] network 192.168.40.0 0.0.0.255
[RT5-ospf-1-area-0.0.0.20] network 192.168.41.0 0.0.0.255
[RT5-ospf-1-area-0.0.0.20] quit
[RT5-ospf-1] quit
```

**逐行解释**

> 接口部分与 RT3 类似，GE0/0/0 配 10.2.25.5/30 与 RT2 互联，两个业务口配 192.168.40.1/24 和 192.168.41.1/24。OSPF 进程只宣告 Area 20。关键在 ospf cost 100 这一行。OSPF 用 cost（开销） 作为路径度量的"里程数"，cost 越小路径越优。默认情况下，华为设备按接口带宽自动计算 cost（千兆口 cost 通常为 1），改大 cost 就让这条链路变得"不划算"，路由算法会优先选别的路。在 RT5 的上联口把 cost 从 1 改到 100，是为了实现主备路径控制：生产园区平时走高带宽的主链路，代价高昂的备份链路（比如低速专线）平时不被选中，只有主链路故障时才顶上。 cost 调整是 OSPF 里最常用的"流量工程"手段。它的数学依据是：OSPF 路径总 cost 等于沿途各出接口 cost 之和，SPF 算法选总 cost 最小的路径。通过手工设置接口 cost，网络管理员就能像调旋钮一样引导流量走 desired 路径，而不必改动物理连接。

#### 39.3.7 认证与 silent-interface 的统一配置

区域 MD5 认证，防止非法设备接入后伪造 OSPF 邻居。同一区域的所有路由器必须配置相同的认证模式和密码，否则邻居无法建立。

```text
[RT1] ospf 1
[RT1-ospf-1] area 0
[RT1-ospf-1-area-0.0.0.0] authentication-mode md5 1 cipher Huawei@123
[RT1-ospf-1] area 10
[RT1-ospf-1-area-0.0.0.10] authentication-mode md5 1 cipher Huawei@123
[RT2] ospf 1
[RT2-ospf-1] area 0
[RT2-ospf-1-area-0.0.0.0] authentication-mode md5 1 cipher Huawei@123
[RT2-ospf-1] area 20
[RT2-ospf-1-area-0.0.0.20] authentication-mode md5 1 cipher Huawei@123
[RT3] ospf 1
[RT3-ospf-1] area 10
[RT3-ospf-1-area-0.0.0.10] authentication-mode md5 1 cipher Huawei@123
[RT4] ospf 1
[RT4-ospf-1] area 0
[RT4-ospf-1-area-0.0.0.0] authentication-mode md5 1 cipher Huawei@123
[RT5] ospf 1
[RT5-ospf-1] area 20
[RT5-ospf-1-area-0.0.0.20] authentication-mode md5 1 cipher Huawei@123
```

```text
[RT1] ospf 1
[RT1-ospf-1] silent-interface Vlanif10
[RT1-ospf-1] silent-interface Vlanif20
[RT3] ospf 1
[RT3-ospf-1] silent-interface GigabitEthernet0/0/1
[RT3-ospf-1] silent-interface GigabitEthernet0/0/2
[RT5] ospf 1
[RT5-ospf-1] silent-interface GigabitEthernet0/0/1
[RT5-ospf-1] silent-interface GigabitEthernet0/0/2
```

**逐行解释**

> authentication-mode md5 1 cipher Huawei@123 表示采用 MD5 认证，密钥编号 1，密码以密文形式保存。三台属于 Area 0 的设备（RT1、RT2、RT4）配相同密码；Area 10 的 RT1、RT3 配相同密码；Area 20 的 RT2、RT5 配相同密码。每个区域是独立的认证域，不同区域可以用不同密码，但同区域内必须一致。MD5 认证会在 OSPF 报文里携带认证摘要，没有正确密码的设备发来的报文会被直接丢弃，从而防止非法路由注入。逐行拆解：silent-interface（静默接口）让 OSPF 在该接口上只通告网段、不发 Hello 包、不建邻居。业务网段下面接的是普通电脑和服务器，它们既听不懂也不会回应 OSPF Hello，periodic 发 Hello 纯属浪费带宽，还可能被别有用心的人利用来探测网络。把业务口设为 silent， OSPF 依然会把这个网段通告出去（因为 network 命令已经宣告了），只是不再在链路上发协议报文。这是既安全又高效的做法。

#### 39.4.1 邻居状态与 LSA 数据库验证

配置刷完，第一件事不是 ping，而是确认 OSPF 邻居建没建起来。邻居是 OSPF 一切功能的基础—邻居起不来，后面全是白搭。

```text
<RT1> display ospf peer
<RT1> display ospf peer brief
```

第二步，检查 LSDB（链路状态数据库）。

```text
<RT1> display ospf lsdb
<RT1> display ospf lsdb brief
```

第三步，检查 OSPF 路由表。

```text
<RT1> display ip routing-table protocol ospf
<RT3> display ip routing-table protocol ospf
```

#### 39.4.2 端到端业务测试

邻居、LSDB、路由表都确认无误后，做实际业务测试。测试顺序从近到远。

```text
<RT3> ping -a 192.168.30.1 192.168.40.1
<RT3> tracert -a 192.168.30.1 192.168.40.1
<RT3> ping 4.4.4.4
<RT3> ping -a 192.168.30.1 202.1.1.1
```

下面是链路故障收敛测试，这是需求 N3 的核心验收项。

```text
<RT1> interface GigabitEthernet0/0/0
[RT1-GigabitEthernet0/0/0] shutdown
```

```text
<RT3> display ospf peer brief
<RT3> display ip routing-table 192.168.40.0
<RT1> interface GigabitEthernet0/0/0
[RT1-GigabitEthernet0/0/0] undo shutdown
```

#### 39.5.1 故障一：邻居卡在 ExStart，怎么也建不起来

```text
<RT1> display ospf peer
<RT1> display ospf error
<RT1> display interface GigabitEthernet0/0/2
```

```text
[RT3] interface GigabitEthernet0/0/0
[RT3-GigabitEthernet0/0/0] mtu 1500
[RT3-GigabitEthernet0/0/0] quit
<RT3> reset ospf process
```

#### 39.5.2 故障二：区域间路由缺失，总部看不到分支网段

```text
<RT1> display ospf lsdb sum-net
<RT1> display ospf routing
<RT3> display ospf lsdb
<RT3> display ospf interface
```

```text
[RT3] ospf 1
[RT3-ospf-1] area 10
[RT3-ospf-1-area-0.0.0.10] network 192.168.30.0 0.0.0.255
[RT3-ospf-1-area-0.0.0.10] network 192.168.31.0 0.0.0.255
[RT1] ospf 1
[RT1-ospf-1] area 10
[RT1-ospf-1-area-0.0.0.10] abr-summary 192.168.30.0 255.255.254.0
```

#### 39.5.3 故障三：路由环路，ping 包在两个出口间来回打转

```text
<RT4> display ip routing-table 0.0.0.0
<RT6> display ip routing-table 0.0.0.0
<RT4> display ospf lsdb external
<RT4> tracert 8.8.8.8
```

```text
[RT4] ospf 1
[RT4-ospf-1] undo default-route-advertise
[RT4-ospf-1] default-route-advertise
[RT6] ospf 1
[RT6-ospf-1] undo import-route static
```

### 第40章 案例：链路聚合与 STP 优化

> 周五下午四点，华瑞电子的网管小陈接到车间主任的电话："二楼生产线的扫码枪全断了，报表传不上去，你们网络是不是又瘫了？"小陈冲到机房，发现二楼接入交换机的上联口灯狂闪，整栋楼的网速慢得像蜗牛爬。他一查日志—广播风暴。原来前几天有人为了"加冗余"，私拉了一根网线把两台接入交换机连起来，结果形成二层环路。这不是小陈第一次遇到这种事了：上联口只有一条千兆，业务一多就堵；想加冗余又怕环路；VLAN 一多流量全挤在一条链路上。

#### 40.3.2 汇聚交换机 SW-C1：Eth-Trunk 与 LACP 配置

第一段，手工聚合 Eth-Trunk 1。

```text
<Huawei> system-view
[Huawei] sysname SW-C1
[SW-C1] vlan batch 10 20 30 40 99
[SW-C1] interface Eth-Trunk 1
[SW-C1-Eth-Trunk-1] port link-type trunk
[SW-C1-Eth-Trunk-1] port trunk allow-pass vlan 10 20 30 40 99
[SW-C1-Eth-Trunk-1] load-balance src-dst-ip
[SW-C1-Eth-Trunk-1] quit
[SW-C1] interface GigabitEthernet0/0/23
[SW-C1-GigabitEthernet0/0/23] eth-trunk 1
[SW-C1] interface GigabitEthernet0/0/24
[SW-C1-GigabitEthernet0/0/24] eth-trunk 1
[SW-C1] interface Eth-Trunk 1
[SW-C1-Eth-Trunk-1] undo shutdown
[SW-C1-Eth-Trunk-1] quit
```

```text
[SW-C1] interface Eth-Trunk 2
[SW-C1-Eth-Trunk-2] mode lacp-static
[SW-C1-Eth-Trunk-2] port link-type trunk
[SW-C1-Eth-Trunk-2] port trunk allow-pass vlan 10 20 30 40 99
[SW-C1-Eth-Trunk-2] quit
[SW-C1] interface GigabitEthernet0/0/21
[SW-C1-GigabitEthernet0/0/21] eth-trunk 2
[SW-C1] interface GigabitEthernet0/0/22
[SW-C1-GigabitEthernet0/0/22] eth-trunk 2
[SW-C1] lacp priority 100
[SW-C1] interface Eth-Trunk 2
[SW-C1-Eth-Trunk-2] lacp max active-linknumber 2
[SW-C1-Eth-Trunk-2] quit
```

```text
[SW-C1] interface Vlanif10
[SW-C1-Vlanif10] ip address 192.168.10.1 255.255.255.0
[SW-C1-Vlanif10] quit
[SW-C1] interface Vlanif20
[SW-C1-Vlanif20] ip address 192.168.20.1 255.255.255.0
[SW-C1-Vlanif20] quit
[SW-C1] interface Vlanif99
[SW-C1-Vlanif99] ip address 192.168.99.1 255.255.255.0
[SW-C1-Vlanif99] quit
[SW-C1] interface Vlanif30
[SW-C1-Vlanif30] ip address 192.168.30.2 255.255.255.0
[SW-C1-Vlanif30] quit
[SW-C1] ip route-static 192.168.30.0 255.255.255.0 192.168.30.1
[SW-C1] ip route-static 192.168.40.0 255.255.255.0 192.168.30.1
[SW-C1] dhcp enable
[SW-C1] ip pool VLAN10
[SW-C1-ip-pool-VLAN10] network 192.168.10.0 mask 255.255.255.0
[SW-C1-ip-pool-VLAN10] gateway-list 192.168.10.1
[SW-C1-ip-pool-VLAN10] dns-list 114.114.114.114
[SW-C1-ip-pool-VLAN10] quit
[SW-C1] interface Vlanif10
[SW-C1-Vlanif10] dhcp select global
[SW-C1-Vlanif10] quit
```

**逐行解释**

> sysname SW-C1：设备命名为 SW-C1。 vlan batch 10 20 30 40 99：批量创建五个 VLAN。VLAN 10/20/30/40 是业务 VLAN，99 是管理 VLAN。 interface Eth-Trunk 1：创建逻辑聚合接口 Eth-Trunk 1。华为设备默认 Eth-Trunk 工作模式是手工聚合（manual），不指定 mode 就是手工模式。 port link-type trunk：聚合口设为 Trunk 模式，承载多个 VLAN。 port trunk allow-pass vlan 10 20 30 40 99：放行这五个 VLAN。默认 Trunk 只放行 VLAN 1，业务 VLAN 必须手工放行—这是新手最常见的"全网不通"事故之一。 load-balance src-dst-ip：设置负载分担算法为"源 IP + 目的 IP 哈希"。Eth-Trunk 的负载分担是基于流的：同一条 TCP 连接（源目 IP 相同）的流量永远走同一条成员链路，保证不乱序；不同连接则被哈希分散到不同成员链路。选 src-dst-ip 是因为我们的流量主要是三层转发的 IP 包，这个维度分布最均匀。如果二层帧居多，可以选 src-dst-mac。 eth-trunk 1：把 GE0/0/23、GE0/0/24 加入聚合组 1。注意：加入 Eth-Trunk 后，物理口不能再单独配置 IP 或 VLAN，它们的一切二层属性都跟随 Eth-Trunk。 undo shutdown：确保聚合口处于 up 状态。有些设备上成员口加入后聚合口默认是 shutdown 的，需要手工开启。手工聚合的特点是配置简单、不跑协议，两端只要都把相同的物理口加入 Eth-Trunk 就能通信。但它有个缺点：无法感知链路的"假 up"状态。如果中间经过光端机，光端机到设备的这段链路正常，但光端机之间的光纤断了，设备端口仍是 up，Eth-Trunk 会继续往这条死链路发流量，造成丢包。静态 LACP 模式能解决这个问题。第二段，静态 LACP 聚合 Eth-Trunk 2（作为上联备份通道的演示）。逐行拆解： interface Eth-Trunk 2：创建第二个聚合口。 mode lacp-static：把 Eth-Trunk 2 设为静态 LACP 模式。LACP（Link Aggregation Control Protocol，链路聚合控制协议）是 IEEE 802.3ad/802.1AX 定义的协议，成员口之间会互发 LACPDU 报文协商，自动选出活动链路。三种模式对比：手工聚合（manual）不跑协议、两端配置一致即可通信；静态 LACP（lacp-static）跑 LACP 协议、系统主动协商；动态 LACP （lacp-dynamic）由协议完全接管成员的加入退出。生产环境最常用的是静态 LACP。 lacp priority 100：设置本端系统的 LACP 优先级为 100（默认 32768）。优先级数值越小越优先，它决定了 LACP 协商时谁当"主动端"—主动端负责根据端口优先级挑选活动链路。两台汇聚设备设不同的 LACP 优先级，避免两端各自选不同的活动链路导致不一致。 lacp max active-linknumber 2：最多允许 2 条活动链路。如果聚合组里有 3 个成员，第 3 条作为备份不参与转发，活动链路断了它才顶上。这就是 M-LAG（跨设备链路聚合）思路里的"活动/非活动"机制。本演示里只有两个成员，设 2 表示两条都活动。手工模式与 LACP 模式的关键区别：两端模式必须一致。如果 SW-C1 的 Eth-Trunk 1 是手工模式、逐行拆解：VLANIF10、20、99 的网关地址按规划表配置，分别对应办公、财务、管理 VLAN。

#### 40.3.3 汇聚交换机 SW-C2：对称配置与交叉根桥

SW-C2 的配置与 SW-C1 对称，但 LACP 优先级、VLANIF 地址、MSTP 根桥角色要交叉设置。

```text
<Huawei> system-view
[Huawei] sysname SW-C2
[SW-C2] vlan batch 10 20 30 40 99
[SW-C2] interface Eth-Trunk 1
[SW-C2-Eth-Trunk-1] port link-type trunk
[SW-C2-Eth-Trunk-1] port trunk allow-pass vlan 10 20 30 40 99
[SW-C2-Eth-Trunk-1] load-balance src-dst-ip
[SW-C2-Eth-Trunk-1] quit
[SW-C2] interface GigabitEthernet0/0/23
[SW-C2-GigabitEthernet0/0/23] eth-trunk 1
[SW-C2] interface GigabitEthernet0/0/24
[SW-C2-GigabitEthernet0/0/24] eth-trunk 1
[SW-C2] interface Eth-Trunk 2
[SW-C2-Eth-Trunk-2] mode lacp-static
[SW-C2-Eth-Trunk-2] port link-type trunk
[SW-C2-Eth-Trunk-2] port trunk allow-pass vlan 10 20 30 40 99
[SW-C2-Eth-Trunk-2] quit
[SW-C2] lacp priority 200
[SW-C2] interface GigabitEthernet0/0/21
[SW-C2-GigabitEthernet0/0/21] eth-trunk 2
[SW-C2] interface GigabitEthernet0/0/22
[SW-C2-GigabitEthernet0/0/22] eth-trunk 2
[SW-C2] interface Vlanif30
[SW-C2-Vlanif30] ip address 192.168.30.1 255.255.255.0
[SW-C2-Vlanif30] quit
[SW-C2] interface Vlanif40
[SW-C2-Vlanif40] ip address 192.168.40.1 255.255.255.0
[SW-C2-Vlanif40] quit
[SW-C2] interface Vlanif20
[SW-C2-Vlanif20] ip address 192.168.30.3 255.255.255.0
[SW-C2-Vlanif20] quit
[SW-C2] ip route-static 192.168.10.0 255.255.255.0 192.168.30.2
[SW-C2] ip route-static 192.168.20.0 255.255.255.0 192.168.30.2
```

```text
[SW-C2] stp enable
[SW-C2] stp mode mstp
[SW-C2] stp region-configuration
[SW-C2-mst-region] region-name HuaRui
[SW-C2-mst-region] revision-level 1
[SW-C2-mst-region] instance 1 vlan 10 20
[SW-C2-mst-region] instance 2 vlan 30 40
[SW-C2-mst-region] active region-configuration
[SW-C2-mst-region] quit
```

```text
[SW-C2] stp instance 0 root primary
[SW-C2] stp instance 1 root secondary
[SW-C2] stp instance 2 root primary
[SW-C1] stp instance 0 root primary
[SW-C1] stp instance 1 root primary
[SW-C1] stp instance 2 root secondary
```

**逐行解释**

> SW-C2 的 Eth-Trunk 1（手工模式）和 Eth-Trunk 2（LACP 模式）与 C1 完全对称，load balance src-dst-ip 保持一致。lacp priority 200 与 C1 的 100 不同，数值大的 C2 成为 LACP 被动端，保证两端选路一致。VLANIF30（192.168.30.1）是生产网关，VLANIF40（192.168.40.1）是访客网关。VLANIF20 这里配 192.168.30.3 作为互联地址（与 C1 的 .2 同网段），两条静态路由把去办公、财务网段的流量指向 C1 的 192.168.30.2 。说明：这里用 VLANIF30 同时做"生产网关"和"汇聚互联"有点混用，生产环境更规范的做法是单独划一个互联 VLAN（比如 VLAN 100）专门跑三层互联。本章为简化拓扑、减少 VLAN 数量而合并，读者在真实项目中建议单独划互联 VLAN，避免网关地址和互联地址混在一起难以管理。逐行拆解： stp enable：全局开启 STP 功能。华为交换机默认通常已开启，显式配置一遍更稳妥。 stp mode mstp：设置生成树模式为 MSTP。默认是 STP（802.1D）或 RSTP（802.1w），必须改成 MSTP 才能用多实例。 stp region-configuration：进入 MST 域配置视图。MST 域（Multiple Spanning Tree Region）是一组运行相同 MST 配置的交换机集合。 region-name HuaRui：设置域名为 HuaRui。域名区分大小写，四台交换机必须完全一致，否则会被判定为不同域、无法正常形成多实例。 revision-level 1：设置修订级别为 1。它和域名、VLAN 映射表共同构成 MST 配置标识，三者都一致才属于同一个域。 instance 1 vlan 10 20：把 VLAN 10 和 20 映射到实例 1。 instance 2 vlan 30 40：把 VLAN 30 和 40 映射到实例 2。未映射的 VLAN（如 99）留在实例 0。 active region-configuration：激活配置。这一步极易忘记—MST 域参数配完后必须 active 才会生效，不 active 等于白配。第三段，指定交叉根桥。逐行拆解：stp instance &lt;实例号&gt; root primary 把本交换机设为该实例的主根桥（优先级自动调整为 0），root secondary 设为备根桥（优先级调整为 4096）。按规划表，SW-C1 是实例 0 和 1 的主根、实例 2 的备根；SW-C2 是实例 2 的主根、实例 0 和 1 的备根。这样交叉配置，两棵实例树的根桥分别在两台汇聚上，实现负载分担。

#### 40.3.4 接入交换机 SW-A1：双上联与边缘端口

SW-A1 覆盖一到三楼，有两条上联分别到 C1 和 C2。下联端口接电脑、扫码枪和 AP。

```text
<Huawei> system-view
[Huawei] sysname SW-A1
[SW-A1] vlan batch 10 20 30 40 99
[SW-A1] interface GigabitEthernet0/0/1
[SW-A1-GigabitEthernet0/0/1] port link-type access
[SW-A1-GigabitEthernet0/0/1] port default vlan 10
[SW-A1-GigabitEthernet0/0/1] stp edged-port enable
[SW-A1-GigabitEthernet0/0/1] quit
[SW-A1] interface GigabitEthernet0/0/2
[SW-A1-GigabitEthernet0/0/2] port link-type access
[SW-A1-GigabitEthernet0/0/2] port default vlan 20
[SW-A1-GigabitEthernet0/0/2] stp edged-port enable
[SW-A1-GigabitEthernet0/0/2] quit
[SW-A1] interface GigabitEthernet0/0/23
[SW-A1-GigabitEthernet0/0/23] description To-SW-C1-GE0/0/1
[SW-A1-GigabitEthernet0/0/23] port link-type trunk
[SW-A1-GigabitEthernet0/0/23] port trunk allow-pass vlan 10 20 30 40 99
[SW-A1-GigabitEthernet0/0/23] quit
[SW-A1] interface GigabitEthernet0/0/24
[SW-A1-GigabitEthernet0/0/24] description To-SW-C2-GE0/0/1
[SW-A1-GigabitEthernet0/0/24] port link-type trunk
[SW-A1-GigabitEthernet0/0/24] port trunk allow-pass vlan 10 20 30 40 99
[SW-A1-GigabitEthernet0/0/24] quit
```

```text
[SW-A1] stp enable
[SW-A1] stp mode mstp
[SW-A1] stp region-configuration
[SW-A1-mst-region] region-name HuaRui
[SW-A1-mst-region] revision-level 1
[SW-A1-mst-region] instance 1 vlan 10 20
[SW-A1-mst-region] instance 2 vlan 30 40
[SW-A1-mst-region] active region-configuration
[SW-A1-mst-region] quit
```

```text
[SW-A1] stp bpdu-protection
[SW-A1] interface GigabitEthernet0/0/1
[SW-A1-GigabitEthernet0/0/1] stp edged-port enable
[SW-A1-GigabitEthernet0/0/1] quit
[SW-A1] display stp brief
```

**逐行解释**

> GE0/0/1、GE0/0/2 是接电脑的 Access 口，分别划入 VLAN 10、20。stp edged-port enable 把端口设为边缘端口—这类端口不参与生成树计算，从 down 到 forwarding 不需要等 30 秒的监听/ 学习延迟，电脑插上网线立刻能上网。这是解决"员工抱怨插网线要等半分钟"的标配。两条上联口设为 Trunk，放行全部五个 VLAN。边缘端口有个非常容易踩的坑：它只有在"没收到 BPDU"时才是边缘端口。一旦边缘端口收到 BPDU 报文，华为设备会自动把它降级为普通端口，重新参与生成树计算（如果开了 BPDU 保护，则直接 shutdown）。这个设计是合理的—端口对端出现交换机，说明"这不再是终端口"，必须纳入生成树管理。但也意味着，如果员工在工位上接了一台会发 BPDU 的设备（比如某些带交换功能的网络打印机、IP 电话），端口行为会突变，业务可能出现短暂中断。排障时看到某个边缘端口"自己变成了非边缘端口"，第一反应就该是查对端接了什么设备，而不是怀疑配置丢了。第二段，MSTP 域配置（与汇聚层完全一致）。逐行拆解：域名 HuaRui、修订级别 1、实例映射（1→VLAN10/20，2→VLAN30/40），三项必须与 SW-C1、SW-C2 完全一致，最后 active region-configuration 激活。如果某台设备漏了 active，或者域名拼错一个字母，它就会被排除在 MST 域之外，多实例负载分担失效—这是 MSTP 配置最贵的"一个字母"教训。第三段，全局保护功能。逐行拆解：stp bpdu-protection 全局开启 BPDU 保护。它的作用是：边缘端口如果收到 BPDU 报文（说明对面接的不是电脑而是交换机），立即把该端口 shutdown，防止私接设备引发环路。这是需求 N6 的核心。开启 BPDU 保护后，边缘端口一旦被私接交换机"欺骗"，端口立刻被关，把环路扼杀在萌芽状态。最后 display stp brief 查看各端口的 STP 状态，确认边缘端口是 forwarding、上联口一个是 forwarding 一个是 blocking（不同实例的表现不同）。

#### 40.3.5 接入交换机 SW-A2 与根保护配置

```text
<Huawei> system-view
[Huawei] sysname SW-A2
[SW-A2] vlan batch 10 20 30 40 99
[SW-A2] interface GigabitEthernet0/0/1
[SW-A2-GigabitEthernet0/0/1] port link-type access
[SW-A2-GigabitEthernet0/0/1] port default vlan 30
[SW-A2-GigabitEthernet0/0/1] stp edged-port enable
[SW-A2-GigabitEthernet0/0/1] quit
[SW-A2] interface GigabitEthernet0/0/2
[SW-A2-GigabitEthernet0/0/2] port link-type access
[SW-A2-GigabitEthernet0/0/2] port default vlan 40
[SW-A2-GigabitEthernet0/0/2] stp edged-port enable
[SW-A2-GigabitEthernet0/0/2] quit
[SW-A2] interface GigabitEthernet0/0/23
[SW-A2-GigabitEthernet0/0/23] port link-type trunk
[SW-A2-GigabitEthernet0/0/23] port trunk allow-pass vlan 10 20 30 40 99
[SW-A2-GigabitEthernet0/0/23] quit
[SW-A2] interface GigabitEthernet0/0/24
[SW-A2-GigabitEthernet0/0/24] port link-type trunk
[SW-A2-GigabitEthernet0/0/24] port trunk allow-pass vlan 10 20 30 40 99
[SW-A2-GigabitEthernet0/0/24] quit
[SW-A2] stp enable
[SW-A2] stp mode mstp
[SW-A2] stp region-configuration
[SW-A2-mst-region] region-name HuaRui
[SW-A2-mst-region] revision-level 1
[SW-A2-mst-region] instance 1 vlan 10 20
[SW-A2-mst-region] instance 2 vlan 30 40
[SW-A2-mst-region] active region-configuration
[SW-A2-mst-region] quit
[SW-A2] stp bpdu-protection
```

**逐行解释**

> SW-A2 的 GE0/0/1、GE0/0/2 划入 VLAN 30、40（生产和访客），配边缘端口； GE0/0/23、24 是到 C1、C2 的 Trunk 上联；MSTP 域参数与另外三台完全一致；最后开启 BPDU 保护。注意：SW-A2 上同样不要配 stp instance root primary—接入交换机永远不应该成为根桥，根桥只在汇聚层。根保护（Root Protection）要在汇聚层的下联口配置，防止接入交换机被私改成根桥后抢走根的位置。逐行拆解：stp root-protection 在指定端口上启用根保护。启用了根保护的端口，如果收到优先级更高的 BPDU（意味着有设备想抢根桥），端口会被置为 discarding 状态并阻塞，而不是乖乖把根桥位置让出去。这样即使有人把一台交换机的桥优先级改成 0 接到接入层，它也抢不走汇聚层的根桥位置，网络拓扑保持稳定。根保护配在"根桥的下联口"上，是所有生产网络 STP 安全的标配。根保护生效后，端口会进入一种叫 root-inconsistent（根不一致）的阻塞状态。用 display stp brief 查看时，你会看到端口状态异常，但这是正常且期望的—说明根保护正在发挥作用。等非法 BPDU 消失 （拔掉私接设备），端口会自动恢复到 forwarding，不需要人工干预。这一点和 BPDU 保护不同： BPDU 保护会 shutdown 端口、需要手工 undo shutdown，根保护则是"自动阻塞、自动恢复" 。理解两者的行为差异，排障时才不会把正常的保护动作误判为故障。需要特别提醒的是：根保护只配在根桥的指定端口上才有意义。如果在非根桥的端口上配根保护，那个端口本来就不是指定端口，配置不会生效。我们的配置里，SW-C1 是实例 1 的根桥，所以在它连接接入层的 GE0/0/1、GE0/0/2 上配根保护；SW-C2 是实例 2 的根桥，同样在它的下联口配。交叉根桥的规划，直接决定了根保护该配在哪些端口上。

#### 40.4.1 聚合与生成树状态验证

配置完成后，先验证 Eth-Trunk 是否真的把两条链路"绑"在了一起。

```text
<SW-C1> display eth-trunk 1
<SW-C1> display eth-trunk 2
```

第二步，检查 MSTP 实例与根桥。

```text
<SW-C1> display stp brief
<SW-C1> display stp instance 1
<SW-C1> display stp instance 2
<SW-A1> display stp brief
```

第三步，确认域配置一致。

```text
<SW-C1> display stp region-configuration
<SW-A1> display stp region-configuration
```

#### 40.4.2 端到端业务测试

状态确认无误后，做实际的业务测试。

```text
<PC-VLAN10> ping 192.168.30.10
<PC-VLAN20> ping 192.168.40.10
<PC-VLAN10> tracert 192.168.30.10
<PC-VLAN30> tracert 192.168.10.10
```

带宽测试是本章的特色验收项。Eth-Trunk 的"2G 带宽"不能只看状态，要用实际流量验证。

```text
<SW-C1> display interface Eth-Trunk 1
<SW-C1> display interface GigabitEthernet0/0/23
<SW-C1> display interface GigabitEthernet0/0/24
```

拔链路测试验证冗余（需求 N2）。

```text
[SW-C1] interface GigabitEthernet0/0/23
[SW-C1-GigabitEthernet0/0/23] shutdown
<SW-C1> display eth-trunk 1
<PC-VLAN10> ping 192.168.30.10
[SW-C1-GigabitEthernet0/0/23] undo shutdown
```

#### 40.5.1 故障一：聚合链路不通，两端模式不一致

```text
<SW-C1> display eth-trunk 1
<SW-C2> display eth-trunk 1
<SW-C1> display interface GigabitEthernet0/0/23
<SW-C1> display eth-trunk 2
```

```text
[SW-C2] interface Eth-Trunk 1
[SW-C2-Eth-Trunk-1] undo mode lacp-static
[SW-C2] interface Eth-Trunk 1
[SW-C2-Eth-Trunk-1] mode lacp-static
[SW-C1] interface Eth-Trunk 1
[SW-C1-Eth-Trunk-1] mode lacp-static
```

#### 40.5.2 故障二：MSTP 根桥争抢，优先级没规划

```text
<SW-A2> display stp instance 1
<SW-A2> display stp
<SW-C1> display stp instance 1
<SW-C1> display stpChanges
```

```text
[SW-A2] stp instance 1 root secondary
[SW-A2] undo stp instance 1 root primary
[SW-C1] stp instance 1 root primary
[SW-C2] stp instance 1 root secondary
```

#### 40.5.3 故障三：边缘端口接了交换机，环路把网络淹了

```text
<SW-A1> display stp brief
<SW-A1> display logbuffer | include BPDU
<SW-A1> display interface GigabitEthernet0/0/1
<SW-A1> display stp
```

除了 BPDU 保护，还应该在边缘端口上叠加端口安全，限制一个端口能学习的 MAC 地址数量：

```text
[SW-A1] interface GigabitEthernet0/0/1
[SW-A1-GigabitEthernet0/0/1] port-security enable
[SW-A1-GigabitEthernet0/0/1] port-security max-mac-num 2
[SW-A1-GigabitEthernet0/0/1] port-security protect-action restrict
```

```text
[SW-A1] stp bpdu-protection
[SW-A1] interface GigabitEthernet0/0/1
[SW-A1-GigabitEthernet0/0/1] stp edged-port enable
[SW-A1-GigabitEthernet0/0/1] undo shutdown
[SW-A1] display stp brief
```

### 第41章 案例：DHCP 服务器与地址统一管理

> 周一早上八点半，你刚坐下还没来得及泡咖啡，电话就响了。对面是星海科技的行政主管，语气里带着火气："小张啊，我们新来的同事电脑插上网线死活没网，IT 说是 IP 地址冲突；财务那边打印机昨天还好好的，今天又连不上了，说是地址变了。你上次来不是说搞个什么自动分配吗？到底什么时候能用啊？"你一边安抚，一边在心里快速过了一遍：地址手工配、冲突不断、打印机地址漂移、没有台账—这不就是最典型的"DHCP 缺位综合症"吗？别急。

#### 41.3.1 核心交换机 SW-CORE 的完整配置

照葫芦画瓢，我们把财务部、市场部、访客区、运维管理四个池也建起来。它们的结构完全相同，只是网段、网关、租期、绑定地址不同：

```text
[SW-CORE] ip pool VLAN20
[SW-CORE-ip-pool-VLAN20] network 192.168.20.0 mask 255.255.255.0
[SW-CORE-ip-pool-VLAN20] gateway-list 192.168.20.1
[SW-CORE-ip-pool-VLAN20] dns-list 114.114.114.114 8.8.8.8
[SW-CORE-ip-pool-VLAN20] lease day 15
[SW-CORE-ip-pool-VLAN20] excluded-ip-address 192.168.20.1 192.168.20.10
[SW-CORE-ip-pool-VLAN20] excluded-ip-address 192.168.20.101 192.168.20.254
[SW-CORE-ip-pool-VLAN20] static-bind ip-address 192.168.20.88 mac-address 00e0-fc02-0002
[SW-CORE-ip-pool-VLAN20] quit
[SW-CORE] ip pool VLAN30
[SW-CORE-ip-pool-VLAN30] network 192.168.30.0 mask 255.255.255.0
[SW-CORE-ip-pool-VLAN30] gateway-list 192.168.30.1
[SW-CORE-ip-pool-VLAN30] dns-list 114.114.114.114 8.8.8.8
[SW-CORE-ip-pool-VLAN30] lease day 3
[SW-CORE-ip-pool-VLAN30] excluded-ip-address 192.168.30.1 192.168.30.20
[SW-CORE-ip-pool-VLAN30] excluded-ip-address 192.168.30.201 192.168.30.254
[SW-CORE-ip-pool-VLAN30] static-bind ip-address 192.168.30.88 mac-address 00e0-fc03-0003
[SW-CORE-ip-pool-VLAN30] quit
[SW-CORE] ip pool VLAN40
[SW-CORE-ip-pool-VLAN40] network 192.168.40.0 mask 255.255.255.0
[SW-CORE-ip-pool-VLAN40] gateway-list 192.168.40.1
[SW-CORE-ip-pool-VLAN40] dns-list 114.114.114.114 8.8.8.8
[SW-CORE-ip-pool-VLAN40] lease day 1
[SW-CORE-ip-pool-VLAN40] excluded-ip-address 192.168.40.1 192.168.40.20
[SW-CORE-ip-pool-VLAN40] excluded-ip-address 192.168.40.201 192.168.40.254
[SW-CORE-ip-pool-VLAN40] quit
[SW-CORE] ip pool VLAN99
[SW-CORE-ip-pool-VLAN99] network 192.168.99.0 mask 255.255.255.0
[SW-CORE-ip-pool-VLAN99] gateway-list 192.168.99.1
[SW-CORE-ip-pool-VLAN99] dns-list 114.114.114.114 8.8.8.8
[SW-CORE-ip-pool-VLAN99] lease day 8
[SW-CORE-ip-pool-VLAN99] excluded-ip-address 192.168.99.1 192.168.99.20
[SW-CORE-ip-pool-VLAN99] excluded-ip-address 192.168.99.51 192.168.99.254
[SW-CORE-ip-pool-VLAN99] quit
```

接下来配置"运粮路"—核心与汇聚的三层互联。这里有个最容易翻车的地方：DHCP 服务器必须知道如何把回应送回客户端网段。因为中继转发来的请求里带着客户端网段信息。

```text
[SW-CORE] vlan batch 99 100
[SW-CORE] interface Vlanif100
[SW-CORE-Vlanif100] ip address 10.0.0.1 255.255.255.252
[SW-CORE-Vlanif100] quit
[SW-CORE] interface Vlanif99
[SW-CORE-Vlanif99] ip address 192.168.99.1 255.255.255.0
[SW-CORE-Vlanif99] dhcp select global
[SW-CORE-Vlanif99] quit
[SW-CORE] interface GigabitEthernet0/0/1
[SW-CORE-GigabitEthernet0/0/1] port link-type access
[SW-CORE-GigabitEthernet0/0/1] port default vlan 100
[SW-CORE-GigabitEthernet0/0/1] quit
[SW-CORE] interface GigabitEthernet0/0/2
[SW-CORE-GigabitEthernet0/0/2] port link-type access
[SW-CORE-GigabitEthernet0/0/2] port default vlan 99
[SW-CORE-GigabitEthernet0/0/2] quit
[SW-CORE] ip route-static 192.168.10.0 255.255.255.0 10.0.0.2
[SW-CORE] ip route-static 192.168.20.0 255.255.255.0 10.0.0.2
[SW-CORE] ip route-static 192.168.30.0 255.255.255.0 10.0.0.2
[SW-CORE] ip route-static 192.168.40.0 255.255.255.0 10.0.0.2
```

#### 41.3.2 汇聚交换机 SW-AGG 的完整配置（DHCP Relay）

先看 VLAN 和网关的创建：

```text
<Huawei> system-view
[Huawei] sysname SW-AGG
[SW-AGG] dhcp enable
[SW-AGG] vlan batch 10 20 30 40 100
[SW-AGG] interface Vlanif10
[SW-AGG-Vlanif10] ip address 192.168.10.1 255.255.255.0
[SW-AGG-Vlanif10] quit
[SW-AGG] interface Vlanif20
[SW-AGG-Vlanif20] ip address 192.168.20.1 255.255.255.0
[SW-AGG-Vlanif20] quit
[SW-AGG] interface Vlanif30
[SW-AGG-Vlanif30] ip address 192.168.30.1 255.255.255.0
[SW-AGG-Vlanif30] quit
[SW-AGG] interface Vlanif40
[SW-AGG-Vlanif40] ip address 192.168.40.1 255.255.255.0
[SW-AGG-Vlanif40] quit
[SW-AGG] interface Vlanif100
[SW-AGG-Vlanif100] ip address 10.0.0.2 255.255.255.252
[SW-AGG-Vlanif100] quit
```

接着是本章的重点—在每个网关接口上启用 DHCP Relay：

```text
[SW-AGG] interface Vlanif10
[SW-AGG-Vlanif10] dhcp select relay
[SW-AGG-Vlanif10] dhcp relay server-ip 10.0.0.1
[SW-AGG-Vlanif10] quit
[SW-AGG] interface Vlanif20
[SW-AGG-Vlanif20] dhcp select relay
[SW-AGG-Vlanif20] dhcp relay server-ip 10.0.0.1
[SW-AGG-Vlanif20] quit
[SW-AGG] interface Vlanif30
[SW-AGG-Vlanif30] dhcp select relay
[SW-AGG-Vlanif30] dhcp relay server-ip 10.0.0.1
[SW-AGG-Vlanif30] quit
[SW-AGG] interface Vlanif40
[SW-AGG-Vlanif40] dhcp select relay
[SW-AGG-Vlanif40] dhcp relay server-ip 10.0.0.1
[SW-AGG-Vlanif40] quit
```

最后配置物理口的 VLAN 归属和路由：

```text
[SW-AGG] interface GigabitEthernet0/0/1
[SW-AGG-GigabitEthernet0/0/1] port link-type access
[SW-AGG-GigabitEthernet0/0/1] port default vlan 100
[SW-AGG-GigabitEthernet0/0/1] quit
[SW-AGG] interface GigabitEthernet0/0/24
[SW-AGG-GigabitEthernet0/0/24] port link-type trunk
[SW-AGG-GigabitEthernet0/0/24] port trunk allow-pass vlan 10 20
[SW-AGG-GigabitEthernet0/0/24] quit
[SW-AGG] interface GigabitEthernet0/0/23
[SW-AGG-GigabitEthernet0/0/23] port link-type trunk
[SW-AGG-GigabitEthernet0/0/23] port trunk allow-pass vlan 30 40
[SW-AGG-GigabitEthernet0/0/23] quit
[SW-AGG] ip route-static 0.0.0.0 0.0.0.0 10.0.0.1
```

#### 41.3.3 接入交换机 SW-ACC1 / SW-ACC2 的完整配置（DHCP Snooping）

先看 SW-ACC1（研发部、财务部）：

```text
<Huawei> system-view
[Huawei] sysname SW-ACC1
[SW-ACC1] dhcp enable
[SW-ACC1] dhcp snooping enable
[SW-ACC1] vlan batch 10 20
[SW-ACC1] interface GigabitEthernet0/0/1
[SW-ACC1-GigabitEthernet0/0/1] port link-type access
[SW-ACC1-GigabitEthernet0/0/1] port default vlan 10
[SW-ACC1-GigabitEthernet0/0/1] quit
[SW-ACC1] interface GigabitEthernet0/0/2
[SW-ACC1-GigabitEthernet0/0/2] port link-type access
[SW-ACC1-GigabitEthernet0/0/2] port default vlan 20
[SW-ACC1-GigabitEthernet0/0/2] quit
[SW-ACC1] interface GigabitEthernet0/0/24
[SW-ACC1-GigabitEthernet0/0/24] port link-type trunk
[SW-ACC1-GigabitEthernet0/0/24] port trunk allow-pass vlan 10 20
[SW-ACC1-GigabitEthernet0/0/24] dhcp snooping trusted
[SW-ACC1-GigabitEthernet0/0/24] quit
```

SW-ACC2（市场部、访客区）的配置与 SW-ACC1 完全同构，只是 VLAN 号和端口不同：

```text
<Huawei> system-view
[Huawei] sysname SW-ACC2
[SW-ACC2] dhcp enable
[SW-ACC2] dhcp snooping enable
[SW-ACC2] vlan batch 30 40
[SW-ACC2] interface GigabitEthernet0/0/1
[SW-ACC2-GigabitEthernet0/0/1] port link-type access
[SW-ACC2-GigabitEthernet0/0/1] port default vlan 30
[SW-ACC2-GigabitEthernet0/0/1] quit
[SW-ACC2] interface GigabitEthernet0/0/2
[SW-ACC2-GigabitEthernet0/0/2] port link-type access
[SW-ACC2-GigabitEthernet0/0/2] port default vlan 40
[SW-ACC2-GigabitEthernet0/0/2] quit
[SW-ACC2] interface GigabitEthernet0/0/24
[SW-ACC2-GigabitEthernet0/0/24] port link-type trunk
[SW-ACC2-GigabitEthernet0/0/24] port trunk allow-pass vlan 30 40
[SW-ACC2-GigabitEthernet0/0/24] dhcp snooping trusted
[SW-ACC2-GigabitEthernet0/0/24] quit
```

#### 41.4.1 逐项验证命令与预期输出

```text
[SW-CORE] display ip pool
```

接着看某个地址池的详细使用情况，重点核对固定绑定是否生效：

```text
[SW-CORE] display ip pool name VLAN10 used
```

```text
[SW-AGG] display dhcp relay all
```

再到接入交换机检查 Snooping 是否按预期工作：

```text
[SW-ACC1] display dhcp snooping
```

最后确认核心的回程路由是否存在：

```text
[SW-CORE] display ip routing-table protocol static
```

> 参考输出：`Route Flags: R - relay, D - download to fib`

#### 41.5.1 故障一：PC 拿不到地址—池耗尽或 Relay 没配

第一步，在核心上看地址池还有没有存量：

```text
[SW-CORE] display ip pool name VLAN30 used
```

第二步，再看 Relay 配置有没有漏。到汇聚上执行：

```text
[SW-AGG] display dhcp relay all
```

解决：先补 Relay 配置，再清理僵尸租约。

```text
[SW-AGG] interface Vlanif30
[SW-AGG-Vlanif30] dhcp select relay
[SW-AGG-Vlanif30] dhcp relay server-ip 10.0.0.1
[SW-AGG-Vlanif30] quit
[SW-CORE] reset ip pool name VLAN30 192.168.30.21 192.168.30.200
```

```text
[SW-CORE] ip pool VLAN30
[SW-CORE-ip-pool-VLAN30] lease day 1
```

#### 41.5.2 故障二：拿到地址但上不了网—网关或 DNS 写错

为什么网关会错？回到核心地址池核对：

```text
[SW-CORE] display ip pool name VLAN20
```

解决：修正地址池的网关，并让客户端重新获取。注意一个关键细节—已经拿到地址的客户端不会主动更新网关参数，必须手工释放重连：

```text
[SW-CORE] ip pool VLAN20
[SW-CORE-ip-pool-VLAN20] undo gateway-list 192.168.20.254
[SW-CORE-ip-pool-VLAN20] gateway-list 192.168.20.1
[SW-CORE-ip-pool-VLAN20] quit C:\\>ipconfig /release C:\\>ipconfig /renew
```

#### 41.5.3 故障三：私接路由器扰乱 DHCP—Snooping 没开

排查步骤：先在接入交换机上看绑定表：

```text
[SW-ACC2] display dhcp snooping user-bind all IP Address MAC Address VLAN Interface Lease 192.168.1.101 00e0-fc99-9901 40
```

> 参考输出：`GigabitEthernet0/0/3 2026-12-04 18:30 192.168.1.102 00e0-fc99-9902 40 GigabitEthernet0/0/3 2026-12-04 18:31 192.168.1.103 00e0-fc99-9903 40 GigabitEthernet0/0/5 2026-12-04 18:32`

所有异常地址都落在 VLAN 40（访客区），MAC 地址指向几台不同终端，但网关都是 192.168.1.1—一个不属于我们规划的地址。再看 Snooping 状态：

```text
[SW-ACC2] display dhcp snooping
```

解决：三步处理。第一，开启 Snooping 并把上联口设为信任口；第二，关闭私接端口。

```text
[SW-ACC2] dhcp enable
[SW-ACC2] dhcp snooping enable
[SW-ACC2] interface GigabitEthernet0/0/24
[SW-ACC2-GigabitEthernet0/0/24] dhcp snooping trusted
[SW-ACC2-GigabitEthernet0/0/24] quit
[SW-ACC2] interface GigabitEthernet0/0/3
[SW-ACC2-GigabitEthernet0/0/3] shutdown
```

### 第42章 案例：出口流量管控与 ACL 策略

> 周三上午十点，星海科技的老板老总把 IT 主管老周叫到办公室，劈头盖脸就是一句："财务说这个月网银打不开，晚了半小时才报完税；员工上班时间刷视频刷到忘记开会；访客一来就问咱研发服务器在哪，我怀疑有人把内网资料往外发。你能不能管管？"老周回来一脸苦笑："管？我现在是'要么全放行、要么全断网'，根本没法分人管啊。"如果你也遇到过这种"一刀切"的困局—想限制一部分人、

#### 42.2.2 ACL 与时间段规划表

```text
[R11] 。本章的需求涉及"按目的地、按端口、按时间"管控，因此主力是高级 ACL，基本 ACL 只用于
```

#### 42.3.1 核心交换机 SW-CORE 的完整配置

核心交换机是"流量汇集点"，它的配置相对简单：创建 VLAN、配网关、配 Trunk、写一条默认路由把上网流量交给防火墙。这里 ip 地址规划与前一章保持一致，便于读者对照。

```text
<Huawei> system-view
[Huawei] sysname SW-CORE
[SW-CORE] vlan batch 10 20 30 40 99
[SW-CORE] interface Vlanif10
[SW-CORE-Vlanif10] ip address 192.168.10.1 255.255.255.0
[SW-CORE-Vlanif10] quit
[SW-CORE] interface Vlanif20
[SW-CORE-Vlanif20] ip address 192.168.20.1 255.255.255.0
[SW-CORE-Vlanif20] quit
[SW-CORE] interface Vlanif30
[SW-CORE-Vlanif30] ip address 192.168.30.1 255.255.255.0
[SW-CORE-Vlanif30] quit
[SW-CORE] interface Vlanif40
[SW-CORE-Vlanif40] ip address 192.168.40.1 255.255.255.0
[SW-CORE-Vlanif40] quit
[SW-CORE] interface Vlanif99
[SW-CORE-Vlanif99] ip address 192.168.99.1 255.255.255.0
[SW-CORE-Vlanif99] quit
```

接着配置物理口和默认路由：

```text
[SW-CORE] interface GigabitEthernet0/0/1
[SW-CORE-GigabitEthernet0/0/1] port link-type access
[SW-CORE-GigabitEthernet0/0/1] port default vlan 99
[SW-CORE-GigabitEthernet0/0/1] quit
[SW-CORE] interface GigabitEthernet0/0/24
[SW-CORE-GigabitEthernet0/0/24] port link-type trunk
[SW-CORE-GigabitEthernet0/0/24] port trunk allow-pass vlan 10 20
[SW-CORE-GigabitEthernet0/0/24] quit
[SW-CORE] interface GigabitEthernet0/0/23
[SW-CORE-GigabitEthernet0/0/23] port link-type trunk
[SW-CORE-GigabitEthernet0/0/23] port trunk allow-pass vlan 30 40
[SW-CORE-GigabitEthernet0/0/23] quit
[SW-CORE] ip route-static 0.0.0.0 0.0.0.0 192.168.99.254
```

#### 42.3.2 防火墙 FW 的基础配置：接口与安全区域

防火墙是本章的主角。先做"地基"：接口 IP、安全区域、安全策略、NAT 基础。注意，这里的 NAT 先用简单方式让全网能上网，稍后再叠加 ACL 精细管控—先通后控是网络改造的稳妥顺序。

```text
<USG> system-view
[USG] sysname FW
[FW] interface GigabitEthernet0/0/0
[FW-GigabitEthernet0/0/0] ip address 192.168.99.254 255.255.255.0
[FW-GigabitEthernet0/0/0] quit
[FW] interface GigabitEthernet0/0/1
[FW-GigabitEthernet0/0/1] ip address 202.1.1.2 255.255.255.0
[FW-GigabitEthernet0/0/1] quit
[FW] firewall zone trust
[FW-zone-trust] add interface GigabitEthernet0/0/0
[FW-zone-trust] quit
[FW] firewall zone untrust
[FW-zone-untrust] add interface GigabitEthernet0/0/1
[FW-zone-untrust] quit
```

接着配置基础安全策略与 NAT，让全网先能上网：

```text
[FW] security-policy
[FW-policy-security] rule name permit_trust_untrust
[FW-policy-security-rule-permit_trust_untrust] source-zone trust
[FW-policy-security-rule-permit_trust_untrust] destination-zone untrust
[FW-policy-security-rule-permit_trust_untrust] source-address 192.168.0.0 255.255.0.0
[FW-policy-security-rule-permit_trust_untrust] action permit
[FW-policy-security-rule-permit_trust_untrust] quit
[FW-policy-security] quit
[FW] nat-policy
[FW-policy-nat] rule name nat_all
[FW-policy-nat-rule-nat_all] source-zone trust
[FW-policy-nat-rule-nat_all] destination-zone untrust
[FW-policy-nat-rule-nat_all] source-address 192.168.0.0 255.255.0.0
[FW-policy-nat-rule-nat_all] action source-nat easy-ip
```

#### 42.3.3 防火墙 FW 的时间段与 ACL 配置

现在进入管控的核心。第一步，定义时间段。华为 VRP/USG 的 time-range 语法要格外注意格式—时间必须写成 HH:MM 两位数的形式，日期参数用 working-day（工作日）或 daily（每天）等关键字。

```text
[FW] time-range WORK-TIME 08:00 to 18:00 working-day
[FW] time-range OFF-TIME 18:00 to 24:00 working-day
[FW] time-range OFF-TIME 00:00 to 24:00 off-day
[FW] time-range BIZ-HOUR 08:00 to 20:00 daily
```

第二步，配置五条 ACL。先写基本 ACL 2001（供 NAT 引用，控制"哪些网段可以做 NAT"）：

```text
[FW] acl number 2001
[FW-acl-basic-2001] rule 5 permit source 192.168.10.0 0.0.0.255
[FW-acl-basic-2001] rule 10 permit source 192.168.20.0 0.0.0.255
[FW-acl-basic-2001] rule 15 permit source 192.168.30.0 0.0.0.255
[FW-acl-basic-2001] rule 20 permit source 192.168.40.0 0.0.0.255
[FW-acl-basic-2001] quit
```

先看"要特殊保障"和"要拦截"的流量：

```text
[FW] acl number 3001
[FW-acl-adv-3001] rule 5 permit ip source 192.168.10.0 0.0.0.255
[FW-acl-adv-3001] quit
[FW] acl number 3002
[FW-acl-adv-3002] rule 5 permit tcp source 192.168.20.0 0.0.0.255 destination-port eq 8080 time
```

再看兜底匹配的 ACL。为什么要兜底？因为 MQC 中没被任何流分类匹配的流量，会按设备默认行为转发，不受我们控制。为了把每一类用户的"剩余流量"也管起来（比如财务除了网银之外的流量要全部拒绝），必须显式写出兜底分类：

```text
[FW] acl number 3005
[FW-acl-adv-3005] rule 5 permit ip source 192.168.99.0 0.0.0.255
[FW-acl-adv-3005] quit
[FW] acl number 3006
[FW-acl-adv-3006] rule 5 permit ip source 192.168.20.0 0.0.0.255
[FW-acl-adv-3006] quit
[FW] acl number 3007
[FW-acl-adv-3007] rule 5 permit ip source 192.168.30.0 0.0.0.255
[FW-acl-adv-3007] quit
[FW] acl number 3008
[FW-acl-adv-3008] rule 5 permit ip source 192.168.40.0 0.0.0.255
[FW-acl-adv-3008] quit
```

#### 42.3.4 防火墙 FW 的 MQC 流策略配置与接口应用

现在把 ACL 装配成 MQC"流水线"。第一步，定义流分类，每个分类用 if-match acl 引用一条 ACL：

```text
[FW] traffic classifier C-MGR operator or
[FW-classifier-C-MGR] if-match acl 3001
[FW-classifier-C-MGR] quit
[FW] traffic classifier C-MGMT operator or
[FW-classifier-C-MGMT] if-match acl 3005
[FW-classifier-C-MGMT] quit
[FW] traffic classifier C-FIN-BANK operator or
[FW-classifier-C-FIN-BANK] if-match acl 3004
[FW-classifier-C-FIN-BANK] quit
[FW] traffic classifier C-EMP-BAD operator or
[FW-classifier-C-EMP-BAD] if-match acl 3002
[FW-classifier-C-EMP-BAD] quit
[FW] traffic classifier C-GUEST-BAD operator or
[FW-classifier-C-GUEST-BAD] if-match acl 3003
[FW-classifier-C-GUEST-BAD] quit
[FW] traffic classifier C-EMP-OK operator or
[FW-classifier-C-EMP-OK] if-match acl 3006
[FW-classifier-C-EMP-OK] quit
[FW] traffic classifier C-GUEST-OK operator or
[FW-classifier-C-GUEST-OK] if-match acl 3007
[FW-classifier-C-GUEST-OK] quit
[FW] traffic classifier C-FIN-OTHER operator or
[FW-classifier-C-FIN-OTHER] if-match acl 3008
[FW-classifier-C-FIN-OTHER] quit
```

第二步，定义流行为。行为只有两种，可以复用：

```text
[FW] traffic behavior B-PERMIT
[FW-behavior-B-PERMIT] permit
[FW-behavior-B-PERMIT] quit
[FW] traffic behavior B-DENY
[FW-behavior-B-DENY] deny
[FW-behavior-B-DENY] quit
```

第三步，创建流策略并按顺序把"分类—行为"配对。这一步的绑定顺序至关重要：

```text
[FW] traffic policy P-EXPORT
[FW-trafficpolicy-P-EXPORT] classifier C-MGR behavior B-PERMIT
[FW-trafficpolicy-P-EXPORT] classifier C-MGMT behavior B-PERMIT
[FW-trafficpolicy-P-EXPORT] classifier C-FIN-BANK behavior B-PERMIT
[FW-trafficpolicy-P-EXPORT] classifier C-EMP-BAD behavior B-DENY
[FW-trafficpolicy-P-EXPORT] classifier C-GUEST-BAD behavior B-DENY
[FW-trafficpolicy-P-EXPORT] classifier C-EMP-OK behavior B-PERMIT
[FW-trafficpolicy-P-EXPORT] classifier C-GUEST-OK behavior B-PERMIT
[FW-trafficpolicy-P-EXPORT] classifier C-FIN-OTHER behavior B-DENY
[FW-trafficpolicy-P-EXPORT] quit
```

第四步，把流策略应用到接口。这是"临门一脚"，也是故障一的重点：

```text
[FW] interface GigabitEthernet0/0/0
[FW-GigabitEthernet0/0/0] traffic-policy P-EXPORT inbound
[FW-GigabitEthernet0/0/0] quit
```

#### 42.3.5 NAT 与 ACL 的配合：让"谁能上网"再上一道锁

在防火墙 USG 上，NAT 策略本身用 source-address 匹配源网段，而不是直接引用 ACL。我们把 NAT 范围精确限定在四个业务网段（与管理网段隔离）：

```text
[FW] nat-policy
[FW-policy-nat] undo rule name nat_all
[FW-policy-nat] rule name nat_business
[FW-policy-nat-rule-nat_business] source-zone trust
[FW-policy-nat-rule-nat_business] destination-zone untrust
[FW-policy-nat-rule-nat_business] source-address 192.168.10.0 255.255.0.0
[FW-policy-nat-rule-nat_business] action source-nat easy-ip
```

如果出口设备是华为 AR 路由器而不是 USG 防火墙，NAT 可以直接引用基本 ACL 来控制"谁有资格做NAT"，写法如下（这是路由器场景，与本案例防火墙形成对照）：

```text
[AR] acl number 2001
[AR-acl-basic-2001] rule 5 permit source 192.168.10.0 0.0.0.255
[AR-acl-basic-2001] rule 10 permit source 192.168.20.0 0.0.0.255
[AR] interface GigabitEthernet0/0/1
[AR-GigabitEthernet0/0/1] nat outbound 2001
```

#### 42.4.1 逐项验证命令与预期输出

先看 ACL。用 display acl all 总览，再单独看关键 ACL：

```text
[FW] display acl 3002
```

> 参考输出：`Advanced ACL 3002, 2 rules ACL's step is 5`

再看时间段状态：

```text
[FW] display time-range WORK-TIME Current time is 10:30:15 11-27-2026 Friday Time-range : WORK-TIME
```

```text
[FW] display traffic classifier user-defined C-EMP-BAD
```

最关键的一步，确认策略真的挂到了接口上，并且有匹配计数：

```text
[FW] display current-configuration interface GigabitEthernet0/0/0 interface GigabitEthernet0/0/0
```

#### 42.4.2 端到端业务测试

财务 PC 192.168.40.x 访问网银 1.1.1.0/24 的 443 可达通过财务 PC 192.168.40.x 访问其他外网网站不可达通过网管终端 192.168.99.x 管理防火墙与核心交换机全程可达通过非工作时间的测试怎么做的？总不能真等到晚上八点。

```text
<FW> clock datetime 20:30:00 2026-11-27
<FW> display time-range WORK-TIME
```

#### 42.5.1 故障一：ACL 不生效—流策略没绑或方向写反

排查步骤：先确认规则有没有被匹配。

```text
[FW] display acl 3002
```

接着查接口配置：

```text
[FW] display current-configuration interface GigabitEthernet0/0/0 interface GigabitEthernet0/0/0
```

根因：流策略没有应用到正确的接口和方向。ACL、流分类、流行为、流策略本身都配好了，但缺了"临门一脚"的接口应用，策略从未生效。

```text
[FW] interface GigabitEthernet0/0/0
[FW-GigabitEthernet0/0/0] traffic-policy P-EXPORT inbound
[FW-GigabitEthernet0/0/0] quit
```

#### 42.5.2 故障二：时间段不生效—time-range 语法错

排查步骤：先看时间段状态。

```text
[FW] display time-range WORK-TIME Time-range : WORK-TIME
```

继续看 ACL 规则：

```text
[FW] display acl 3002
```

根因：time-range 时间格式不规范（写成 8:00 而非 08:00）导致时间段被设备判为无效；叠加规则引用混乱，造成策略行为与预期不符。

```text
[FW] undo time-range WORK-TIME
[FW] time-range WORK-TIME 08:00 to 18:00 working-day
[FW] undo time-range OFF-TIME
[FW] time-range OFF-TIME 18:00 to 24:00 working-day
[FW] time-range OFF-TIME 00:00 to 24:00 off-day
[FW] undo acl 3002
[FW] acl number 3002
[FW-acl-adv-3002] rule 5 permit tcp source 192.168.20.0 0.0.0.255 destination-port eq 8080 time
```

#### 42.5.3 故障三：误拦截—规则顺序与 deny 范围写错

排查步骤：先看流策略的绑定顺序。

```text
[FW] display traffic policy user-defined P-EXPORT
```

再看访客的 ACL：

```text
[FW] display acl 3003
```

> 参考输出：`Advanced ACL 3003, 2 rules`

解决：先修 ACL 3003 的范围，再调整流策略顺序。调整顺序最稳妥的办法是先删除整条策略再按正确顺序重建（VRP 不提供直接移动分类器位置的子命令）：

```text
[FW] undo acl 3003
[FW] acl number 3003
[FW-acl-adv-3003] rule 5 permit ip source 192.168.30.0 0.0.0.255 destination 192.168.0.0 0.0.255.255
[FW-acl-adv-3003] quit
[FW] undo traffic policy P-EXPORT
[FW] traffic policy P-EXPORT
[FW-trafficpolicy-P-EXPORT] classifier C-MGR behavior B-PERMIT
[FW-trafficpolicy-P-EXPORT] classifier C-MGMT behavior B-PERMIT
[FW-trafficpolicy-P-EXPORT] classifier C-FIN-BANK behavior B-PERMIT
[FW-trafficpolicy-P-EXPORT] classifier C-EMP-BAD behavior B-DENY
[FW-trafficpolicy-P-EXPORT] classifier C-GUEST-BAD behavior B-DENY
[FW-trafficpolicy-P-EXPORT] classifier C-EMP-OK behavior B-PERMIT
[FW-trafficpolicy-P-EXPORT] classifier C-GUEST-OK behavior B-PERMIT
[FW-trafficpolicy-P-EXPORT] classifier C-FIN-OTHER behavior B-DENY
```

### 第43章 案例：IPv6 双栈改造

> 周一早上九点，你刚端起咖啡，手机就响了。电话那头是老客户恒远实业的王工，语气里透着焦急："小张，我们上级集团下通知了，要求年内所有业务系统支持 IPv6，可我们全网跑的都是 IPv4，几百台电脑、几十台设备，一断网就停工，这活儿到底怎么干？"你一边安抚，一边在脑子里飞快盘算：IPv6 地址怎么分？现有 IPv4 业务不能停，怎么让两套协议"并排跑"？DNS 要不要改？防火墙的 IPv6 策略是不是得重写？

#### 43.3.1 接入交换机 SW-A1 的完整配置：先把 IPv6 转发起个头

接入交换机表面上不承载网关，但双栈改造有个容易忽略的前提：必须全局开启 IPv6 功能。华为交换机默认不开 IPv6 转发，如果不执行 ipv6 这条命令，即便 VLANIF 配了 IPv6 地址，设备也不会转发IPv6 报文，现象就是"IPv4 一切正常、IPv6 悄无声息地不通"。这是双栈改造的第一个高频坑。

```text
<Huawei> system-view
[Huawei] sysname SW-A1
[SW-A1] ipv6
[SW-A1] vlan batch 10 20 30 40 50 99
[SW-A1] interface GigabitEthernet0/0/1
[SW-A1-GigabitEthernet0/0/1] port link-type access
[SW-A1-GigabitEthernet0/0/1] port default vlan 10
[SW-A1-GigabitEthernet0/0/1] quit
[SW-A1] interface GigabitEthernet0/0/2
[SW-A1-GigabitEthernet0/0/2] port link-type access
[SW-A1-GigabitEthernet0/0/2] port default vlan 20
[SW-A1-GigabitEthernet0/0/2] quit
[SW-A1] interface GigabitEthernet0/0/24
[SW-A1-GigabitEthernet0/0/24] port link-type trunk
[SW-A1-GigabitEthernet0/0/24] port trunk allow-pass vlan 10 20 30 40 50 99
[SW-A1-GigabitEthernet0/0/24] quit
```

**逐行解释**

> system-view：从用户视图进入系统视图，尖括号 &lt;Huawei&gt; 变成方括号 [Huawei]，这是所有配置的起点。 sysname SW-A1：给设备起名，方便在多台设备间切换时不迷路。 ipv6：全局开启 IPv6 转发功能，这是双栈改造的总开关。没有这条，后面所有 IPv6 配置都是"纸面文章"。它只启用 IPv6 协议栈，不影响任何 IPv4 配置，正符合"不中断 IPv4"的约束。 vlan batch 10 20 30 40 50 99：批量创建 VLAN，和 IPv4 时代完全一样。 port link-type access / port default vlan 10：把接测试主机的口设为 Access 模式并划入对应 VLAN。IPv6 报文在二层依然靠 VLAN 隔离，和 IPv4 没有区别。 port link-type trunk / port trunk allow-pass vlan ...：上联口设为 Trunk 并放行所有业务 VLAN。别忘了这条，否则 VLAN 标签带不过去，IPv6 和 IPv4 会一起不通。配置完接入层，用 display ipv6 interface brief 看一眼接口状态—这时候接口上还没有 IPv6 地址，看到接口 up 即可，说明 IPv6 协议栈已经跑起来了。

#### 43.3.2 核心交换机 SW-C1：双栈网关与 RA 通告的主战场

第一步，全局开启 IPv6 并配置第一个 VLANIF 的双栈地址：

```text
<Huawei> system-view
[Huawei] sysname SW-C1
[SW-C1] ipv6
[SW-C1] vlan batch 10 20 30 40 50 99
[SW-C1] interface Vlanif10
[SW-C1-Vlanif10] ip address 192.168.10.1 255.255.255.0
[SW-C1-Vlanif10] ipv6 enable
[SW-C1-Vlanif10] ipv6 address 2001:db8:1200:10::1/64
[SW-C1-Vlanif10] ipv6 address auto link-local
[SW-C1-Vlanif10] quit
```

```text
[SW-C1] interface Vlanif20
[SW-C1-Vlanif20] ip address 192.168.20.1 255.255.255.0
[SW-C1-Vlanif20] ipv6 enable
[SW-C1-Vlanif20] ipv6 address 2001:db8:1200:20::1/64
[SW-C1-Vlanif20] ipv6 address auto link-local
[SW-C1-Vlanif20] quit
[SW-C1] interface Vlanif30
[SW-C1-Vlanif30] ip address 192.168.30.1 255.255.255.0
[SW-C1-Vlanif30] ipv6 enable
[SW-C1-Vlanif30] ipv6 address 2001:db8:1200:30::1/64
[SW-C1-Vlanif30] ipv6 address auto link-local
[SW-C1-Vlanif30] quit
[SW-C1] interface Vlanif99
[SW-C1-Vlanif99] ip address 192.168.99.1 255.255.255.0
[SW-C1-Vlanif99] ipv6 enable
[SW-C1-Vlanif99] ipv6 address 2001:db8:1200:99::1/64
[SW-C1-Vlanif99] ipv6 address auto link-local
[SW-C1-Vlanif99] quit
```

第三步，开启 RA 通告，让终端自动获取 IPv6 地址和网关：

```text
[SW-C1] interface Vlanif10
[SW-C1-Vlanif10] undo ipv6 nd ra halt
[SW-C1-Vlanif10] quit
[SW-C1] interface Vlanif20
[SW-C1-Vlanif20] undo ipv6 nd ra halt
[SW-C1-Vlanif20] quit
```

第四步，配置指向出口的 IPv6 默认路由：

```text
[SW-C1] ipv6 route-static :: 0 2001:db8:1200:99::2
[SW-C1] display ipv6 routing-table protocol static
```

**逐行解释**

> ipv6：全局开启 IPv6，和接入层同理。 interface Vlanif10：进入研发部的三层网关接口视图。 ip address 192.168.10.1 255.255.255.0：保持原有的 IPv4 地址不动。这是"不中断 IPv4"的硬要求 —我们只是"加"IPv6，绝不"改"IPv4。 ipv6 enable：在接口上启用 IPv6 功能。注意：和上一步的全局 ipv6 是两回事—全局开关管整机，接口开关管这个口，两者都要开。 ipv6 address 2001:db8:1200:10::1/64：给接口配全球单播地址 2001:db8:1200:10::1，掩码 /64。这个地址就是研发部终端的 IPv6 默认网关，对应规划表里 VLAN 10 那一行。 ipv6 address auto link-local：让接口根据 MAC 地址自动生成链路本地地址（fe80:: 开头）。链路本地地址用于邻居发现等本地通信，不开这条，很多 IPv6 协议会"哑火"。当然也可以手工指定，比如 ipv6 address fe80::1 link-local，但自动生成更省事、更不容易冲突。第二步，照葫芦画瓢，把其余 VLANIF 也配成双栈：

#### 43.3.3 防火墙 FW1 与出口路由器 AR1：让 IPv6 走出去

先看防火墙。FW1 的 GE0/0/0 接核心（trust 区），GE0/0/1 接出口路由器（untrust 区）。先配接口的 IPv6 地址并加入安全区域：

```text
<FW1> system-view
[FW1] sysname FW1
[FW1] interface GigabitEthernet0/0/0
[FW1-GigabitEthernet0/0/0] ip address 192.168.99.2 255.255.255.0
[FW1-GigabitEthernet0/0/0] ipv6 enable
[FW1-GigabitEthernet0/0/0] ipv6 address 2001:db8:1200:99::2/64
[FW1-GigabitEthernet0/0/0] quit
[FW1] interface GigabitEthernet0/0/1
[FW1-GigabitEthernet0/0/1] ip address 172.16.1.2 255.255.255.252
[FW1-GigabitEthernet0/0/1] ipv6 enable
[FW1-GigabitEthernet0/0/1] ipv6 address 2001:db8:1200:ff::2/64
[FW1-GigabitEthernet0/0/1] quit
[FW1] firewall zone trust
[FW1-zone-trust] add interface GigabitEthernet0/0/0
[FW1-zone-trust] quit
[FW1] firewall zone untrust
[FW1-zone-untrust] add interface GigabitEthernet0/0/1
[FW1-zone-untrust] quit
```

```text
[FW1] ipv6
[FW1] ipv6 route-static 2001:db8:1200:: 48 2001:db8:1200:99::1
[FW1] ipv6 route-static :: 0 2001:db8:1200:ff::1
```

最关键的一步—IPv6 安全策略。还记得需求 N5 吗？安全标准不能降。华为防火墙默认拒绝 （default deny）跨区流量，IPv6 流量同样受安全策略管辖，很多人误以为"IPv6 自带安全"就不配策略，结果 IPv4 能上网、IPv6 死活不通。

```text
[FW1] security-policy
[FW1-policy-security] rule name ipv6_trust_to_untrust
[FW1-policy-security-rule-ipv6_trust_to_untrust] source-zone trust
[FW1-policy-security-rule-ipv6_trust_to_untrust] destination-zone untrust
[FW1-policy-security-rule-ipv6_trust_to_untrust] source-address 2001:db8:1200:: 48
[FW1-policy-security-rule-ipv6_trust_to_untrust] action permit
[FW1-policy-security-rule-ipv6_trust_to_untrust] quit
```

最后是出口路由器 AR1。它连接运营商，负责把 IPv6 流量送进公网：

```text
<Huawei> system-view
[Huawei] sysname AR1
[AR1] ipv6
[AR1] interface GigabitEthernet0/0/0
[AR1-GigabitEthernet0/0/0] ip address 172.16.1.1 255.255.255.252
[AR1-GigabitEthernet0/0/0] ipv6 enable
[AR1-GigabitEthernet0/0/0] ipv6 address 2001:db8:1200:ff::1/64
[AR1-GigabitEthernet0/0/0] quit
[AR1] interface GigabitEthernet0/0/1
[AR1-GigabitEthernet0/0/1] ip address 202.1.1.2 255.255.255.252
[AR1-GigabitEthernet0/0/1] ipv6 enable
[AR1-GigabitEthernet0/0/1] ipv6 address 2001:db8:1200:100::2/64
[AR1-GigabitEthernet0/0/1] quit
[AR1] ipv6 route-static :: 0 2001:db8:1200:100::1
[AR1] ipv6 route-static 2001:db8:1200:: 48 2001:db8:1200:ff::2
```

**逐行解释**

> ipv6 enable + ipv6 address ...：给防火墙内外网口都配上 IPv6 地址。内侧 ...:99::2 对应核心的默认路由下一跳，外侧 ...:ff::2 用于和出口路由器互联。 firewall zone trust / firewall zone untrust：把接口加入安全区域。华为防火墙用安全区域 （Zone）管接口，跨区流量默认全丢，必须靠安全策略放行。接口加入区域这一步，IPv6 和 IPv4 共用同一套区域划分，不用重复建区。接着配防火墙的 IPv6 路由：一条回内网的汇总路由，一条指向出口的默认路由。逐行拆解： ipv6 address 2001:db8:1200:ff::1/64：内侧接口地址，是防火墙默认路由的下一跳。 ipv6 address 2001:db8:1200:100::2/64：外侧接口地址，从运营商分配的前缀里取。真实项目中这里换成运营商给的地址。 ipv6 route-static :: 0 2001:db8:1200:100::1：IPv6 默认路由指向运营商网关（...:100::1），这是内网 IPv6 流量走向公网的总出口。 ipv6 route-static 2001:db8:1200:: 48 2001:db8:1200:ff::2：回程路由，把公网回来的、去内网 2001:db8:1200::/48 的流量交给防火墙。这两条路加在一起，就构成了 IPv6 的"去得回得来"。

#### 43.4.1 逐项验证命令与预期输出

第一项，在核心交换机上看 IPv6 接口状态和地址：

```text
<SW-C1> display ipv6 interface brief
<SW-C1> display ipv6 interface Vlanif10
```

第二项，查 IPv6 路由表，确认去往各 VLAN 的路由和默认路由都在：

```text
<SW-C1> display ipv6 routing-table
<SW-C1> display ipv6 routing-table protocol static
```

第三项，看邻居发现（NDP）表，确认终端和网关互相"认识"：

```text
<SW-C1> display ipv6 neighbors
<SW-C1> display ipv6 neighbors Vlanif10
```

第四项，在出口路由器上确认默认路由和外网连通性：

```text
<AR1> display ipv6 routing-table protocol static
<AR1> ping ipv6 2001:db8:1200:100::1
```

#### 43.5.1 故障一：IPv6 地址配了，但 ping 不通网关

C:\\&gt; ipconfig /all C:\\&gt; netsh interface ipv6 show routes输出显示主机有 2001:db8:1200:10::35 这样的全球单播地址，但 IPv6 路由表里没有默认路由（没有 ::/0）。这说明主机拿到了地址却没有网关—典型的 RA 问题。回到核心交换机查：

```text
<SW-C1> display ipv6 interface Vlanif10
<SW-C1> display current-configuration interface Vlanif10
```

解决：执行 undo ipv6 nd ra halt 开启 RA，并在主机上重新禁用/启用网卡触发 RA。

```text
[SW-C1] interface Vlanif10
[SW-C1-Vlanif10] undo ipv6 nd ra halt
[SW-C1-Vlanif10] quit
```

#### 43.5.2 故障二：IPv4 正常，IPv6 出不了网

排查步骤：ping 网关通、ping 防火墙通，说明二层、SLAAC、核心到防火墙这一段都好；问题出在"防火墙往外"这段。在防火墙上查会话和策略：

```text
<FW1> display firewall ipv6 session table
<FW1> display security-policy rule all
<FW1> display ipv6 routing-table
```

解决：补上 IPv6 安全策略（与 43.3.3 一致）：

```text
[FW1] security-policy
[FW1-policy-security] rule name ipv6_trust_to_untrust
[FW1-policy-security-rule-ipv6_trust_to_untrust] source-zone trust
[FW1-policy-security-rule-ipv6_trust_to_untrust] destination-zone untrust
[FW1-policy-security-rule-ipv6_trust_to_untrust] source-address 2001:db8:1200:: 48
[FW1-policy-security-rule-ipv6_trust_to_untrust] action permit
```

#### 43.5.3 故障三：DNS 解析到 IPv6，但网站连不上

解决分两步。第一步，治标—在 DNS 上临时撤销该网站的 AAAA 记录，让主机直接用 IPv4，业务立即恢复；第二步，治本—与运营商联调，把 IPv6 前缀路由打通，确认 ping ipv6 运营商网关正常后，再恢复 AAAA 记录。验证：恢复 AAAA 后 curl -6 成功，且 curl -4 仍正常，双栈真正可用。

```text
<AR1> ping ipv6 2001:db8:1200:100::1
<AR1> display ipv6 routing-table protocol static
```

### 第44章 案例：网络监控与运维体系搭建

> 早上八点半，恒远实业的王工又被生产车间"叫醒"了："调度系统连不上！"他冲到机房，查了半小时才发现核心交换机某个光口光衰过大已经告警了三天，只是没人看见。网络没坏，是"没人知道它坏了"。挂了电话，他找到你："上回 IPv6 双栈改造挺顺利，现在能不能帮我们建一套'仪表盘'？设备出事先告诉我，别等工人来喊。"这句话点破了运维的真谛—网络工程师的价值不只在于"把网络建起来"，更在于"让它一直健康地跑着"。

#### 44.3.1 核心交换机 SW-C1：SNMPv3 与 Trap 告警的完整配置

第一步，全局开启 SNMP 并配置系统信息：

```text
<Huawei> system-view
[Huawei] sysname SW-C1
[SW-C1] snmp-agent
[SW-C1] snmp-agent sys-info version v3
[SW-C1] snmp-agent sys-info contact "Network Operations, Tel 400-800-1234"
[SW-C1] snmp-agent sys-info location "Building A, Floor 2, Server Room"
[SW-C1] snmp-agent sys-info version all
```

```text
[SW-C1] snmp-agent mib-view included netops-view iso
[SW-C1] snmp-agent group v3 netops-group privacy read-view netops-view write-view netops-view
[SW-C1] snmp-agent usm-user v3 netops-user group netops-group
[SW-C1] snmp-agent usm-user v3 netops-user authentication-mode sha cipher Auth@Netops2026
[SW-C1] snmp-agent usm-user v3 netops-user privacy-mode aes128 cipher Priv@Netops2026
```

```text
[SW-C1] snmp-agent trap enable
[SW-C1] snmp-agent trap source Vlanif99
[SW-C1] snmp-agent target-host trap address udp-domain 192.168.99.100 params securityname netops user v3 privacy
```

```text
[SW-C1] acl 2000
[SW-C1-acl-basic-2000] rule 5 permit source 192.168.99.100 0
[SW-C1-acl-basic-2000] rule 10 deny
[SW-C1-acl-basic-2000] quit
[SW-C1] snmp-agent acl 2000
```

第五步，补上 v2c 配置以备兼容（可选）。虽然关键设备主用 v3，但有些老网管工具只会 v2c，我们可以配一个只读 community，仍然受上面的 ACL 保护：

```text
[SW-C1] snmp-agent sys-info version all
[SW-C1] snmp-agent community read cipher Huawei_Read_2026
[SW-C1] snmp-agent target-host trap address udp-domain 192.168.99.100 params securityname Huawei_Read_2026 v2c
```

**逐行解释**

> snmp-agent：全局开启 SNMP Agent 功能，这是所有 SNMP 配置的总开关。不开这条，后面全部白配。 snmp-agent sys-info version v3：设置系统支持的 SNMP 版本为 v3。注意，如果只写 v3，那么 v2c 的查询会被拒绝—这正是我们要的"关键设备只用 v3"效果。 snmp-agent sys-info contact "..."：设置联系人信息。当 NMS 发现某设备异常时，运维人员能从设备上直接看到"该找谁"，这在多部门共管的环境里非常实用。 snmp-agent sys-info location "..."：设置设备位置。告警弹出时显示"二楼机房核心交换机"，比显示一个 IP 地址直观得多，能帮你少跑冤枉路。 snmp-agent sys-info version all：这条与第二条看似矛盾，其实最后一条生效—写成 all 是为了兼容网管站探测阶段可能先发 v2c 请求的情况；真正在访问控制上，我们靠下面的 MIB 视图和用户来约束谁能读什么。实际项目中建议明确写成 v3，避免版本歧义；这里展示 all 是为了让你认识这条命令。第二步，创建 MIB 视图与用户组。MIB（管理信息库）是设备可被查询的数据集合，用树状结构组织；视图用来限定"允许看哪部分"：逐行拆解： snmp-agent mib-view included netops-view iso：创建一个名为 netops-view 的视图，包含 iso 子树。 iso 是 MIB 树的根，包含它等于允许访问全部 MIB 节点。如果你只想让网管读接口状态，可以把范围收窄到 iso.1.3.6.1.2.1.2（interface 子树），这就是最小权限原则在 SNMP 上的应用。 snmp-agent group v3 netops-group privacy ...：创建一个 v3 用户组 netops-group，安全级别为 privacy（认证 + 加密，最高级别），并指定读写视图。securityLevel 三档：noAuthNoPriv（不认证不加密）、authNoPriv（认证不加密）、privacy（认证又加密），我们选最安全的。 snmp-agent usm-user v3 netops-user group netops-group：创建用户 netops-user 并加入该组。USM （基于用户的安全模型）是 SNMPv3 的安全核心。 authentication-mode sha cipher Auth@Netops2026：设置认证协议为 SHA，密码以密文（cipher）形式保存。认证保证"你是你"，防止身份冒充。 privacy-mode aes128 cipher Priv@Netops2026：设置加密协议为 AES128，密码密文保存。加密保证"别人看不懂"，防止抓包泄密。认证密码和加密密码要不同，这是基本的安全习惯。第三步，配置 Trap 目的地址与源接口：逐行拆解： snmp-agent trap enable：全局开启 Trap 发送功能。Trap 是设备主动上报的告警，开了它，链路 down、CPU 过高等事件才会推给 NMS 。 snmp-agent trap source Vlanif99：指定 Trap 报文的源接口为 Vlanif99。这一步极其关键—不配的话，设备会用"路由出接口"作为源地址，可能是个业务口地址，NMS 收到 Trap 后看到的源 IP 与它登记的设备管理地址对不上，就会把告警当成"陌生设备"丢弃。这就是 44.5.2 故障案例的根源。的方式指定目的。第四步，用 ACL 限制 SNMP 访问来源（安全加固）：

#### 44.3.2 接入交换机 SW-A1：SNMPv2c 与日志集中配置

先配 SNMPv2c：

```text
<Huawei> system-view
[Huawei] sysname SW-A1
[SW-A1] snmp-agent
[SW-A1] snmp-agent sys-info version v2c
[SW-A1] snmp-agent sys-info contact "Network Operations, Tel 400-800-1234"
[SW-A1] snmp-agent sys-info location "Building A, Floor 1, Wiring Closet"
[SW-A1] snmp-agent community read cipher Huawei_Read_2026
[SW-A1] snmp-agent trap enable
[SW-A1] snmp-agent trap source Vlanif99
[SW-A1] snmp-agent target-host trap address udp-domain 192.168.99.100 params securityname Huawei_Read_2026 v2c
[SW-A1] acl 2000
[SW-A1-acl-basic-2000] rule 5 permit source 192.168.99.100 0
[SW-A1-acl-basic-2000] quit
[SW-A1] snmp-agent acl 2000
```

```text
[SW-A1] info-center enable
[SW-A1] info-center loghost 192.168.99.101
[SW-A1] info-center loghost source Vlanif99
[SW-A1] info-center timestamp loghost date-time
[SW-A1] info-center source default channel loghost log level warning
```

**逐行解释**

> snmp-agent sys-info version v2c：接入交换机只用 v2c，配置简单，靠 ACL 兜底安全。 snmp-agent community read cipher Huawei_Read_2026：只读 community，与核心交换机用同一个值，便于 NMS 统一管理（生产环境建议每台不同，这里为简化示例）。 snmp-agent trap enable / snmp-agent trap source Vlanif99 / snmp-agent target-host ... v2c：Trap 三件套，与核心交换机同理，只是 community 作为参数。 ACL 部分同样只放行 NMS 地址。注意接入交换机的管理地址是 192.168.99.2，但 Trap 源统一用 Vlanif99，这样 NMS 侧看到的源地址就是规划表里的管理地址。接着配日志集中。华为设备的日志由 info-center 统一管理，我们把日志发往日志主机：逐行拆解： info-center enable：开启 info-center 日志功能总开关。华为设备默认开启，但显式执行一遍更保险。 info-center loghost 192.168.99.101：指定日志主机地址，日志通过 syslog 协议（UDP 514）发送。 info-center loghost source Vlanif99：指定日志报文的源接口为 Vlanif99，让日志主机看到的源 IP 是 192.168.99.2，便于归类。不配的话源地址可能是任意出接口，日志主机收到的日志"认不出是谁发的" 。 info-center timestamp loghost date-time：设置时间戳格式为带年月日的完整日期时间。默认可能只带"月日时分秒"，跨年日志会混淆，加上年份才完整。 info-center source default channel loghost log level warning：只把 warning 及以上等级的日志发往日志主机。这是"少而精"原则的关键—info/debug 级别的日志量极大，全发会把日志主机塞满。日志等级从低到高依次是：debug（调试）、info（信息）、warning（警告）、error（错误）、 critical（严重）、alert（告警）、emergency（紧急）。我们只发 warning 及以上，意味着"需要关注"和"需要立刻处理"的事件才入日志库，日常 info 日志留在设备本地即可。这个分级思路和前面"告警要少而精"是一脉相承的。

#### 44.3.3 出口路由器 AR1 与防火墙 FW1：NTP 时间同步与日志

在 SW-C1 上配置 NTP 并设定时区：

```text
[SW-C1] clock timezone Beijing add 08:00:00
[SW-C1] ntp-service unicast-server 192.168.99.200 source-interface Vlanif99
[SW-C1] ntp-service unicast-server 192.168.99.200 preference
```

```text
<Huawei> system-view
[Huawei] sysname AR1
[AR1] clock timezone Beijing add 08:00:00
[AR1] ntp-service unicast-server 192.168.99.200 source-interface GigabitEthernet0/0/0
[AR1] info-center enable
[AR1] info-center loghost 192.168.99.101
[AR1] info-center loghost source GigabitEthernet0/0/0
[AR1] info-center timestamp loghost date-time
[AR1] info-center source default channel loghost log level warning
[AR1] snmp-agent
[AR1] snmp-agent sys-info version v3
[AR1] snmp-agent mib-view included netops-view iso
[AR1] snmp-agent group v3 netops-group privacy read-view netops-view
[AR1] snmp-agent usm-user v3 netops-user group netops-group
[AR1] snmp-agent usm-user v3 netops-user authentication-mode sha cipher Auth@Netops2026
[AR1] snmp-agent usm-user v3 netops-user privacy-mode aes128 cipher Priv@Netops2026
[AR1] snmp-agent trap enable
[AR1] snmp-agent trap source GigabitEthernet0/0/0
[AR1] snmp-agent target-host trap address udp-domain 192.168.99.100 params securityname netops
```

防火墙 FW1 的配置与 AR1 几乎一样，只是接口换成 GE0/0/0（地址 192.168.99.5）。这里不再重复列出，照着 AR1 改接口名即可。需要提醒的是，防火墙上的 SNMP 和日志流量要在安全策略里放行— 华为防火墙默认拒绝一切，别忘了加一条允许从管理口到 NMS、日志主机、NTP 服务器的策略，否则设备侧配得再对，流量也出不去。

```text
[FW1] security-policy
[FW1-policy-security] rule name mgmt_to_nms
[FW1-policy-security-rule-mgmt_to_nms] source-zone trust
[FW1-policy-security-rule-mgmt_to_nms] destination-zone trust
[FW1-policy-security-rule-mgmt_to_nms] source-address 192.168.99.5 32
[FW1-policy-security-rule-mgmt_to_nms] destination-address 192.168.99.100 32
[FW1-policy-security-rule-mgmt_to_nms] service snmp
[FW1-policy-security-rule-mgmt_to_nms] action permit
```

**逐行解释**

> clock timezone Beijing add 08:00:00：设置时区为北京时间（UTC+8）。add 表示在本地时间上加 8 小时。不设时区的话，设备显示的是 UTC 时间，比北京时间早 8 小时，日志时间看起来"差了半天" 。 ntp-service unicast-server 192.168.99.200 source-interface Vlanif99：指定 NTP 服务器为 192.168.99.200，并规定 NTP 报文从 Vlanif99 发出。指定源接口是为了让服务器的响应能顺利回来，也便于审计。 ntp-service unicast-server 192.168.99.200 preference：把这台服务器标记为首选 （preference）。如果配了多台 NTP 服务器，设备优先同步首选的那台。出口路由器 AR1 和防火墙 FW1 同理，各自配 NTP 与日志。以 AR1 为例：

#### 44.4.1 设备侧验证命令与预期输出

第一项，检查 SNMP 配置：

```text
<SW-C1> display snmp-agent
<SW-C1> display snmp-agent sys-info
<SW-C1> display snmp-agent local-engineid
<SW-C1> display snmp-agent usm-user
<SW-C1> display snmp-agent target-host
```

第二项，检查日志配置：

```text
<SW-A1> display info-center
<SW-A1> display info-center statistics
<SW-A1> display current-configuration | include info-center
```

第三项，检查 NTP 同步状态，这是时间正确性的核心证据：

```text
<SW-C1> display clock
<SW-C1> display ntp-service status
<SW-C1> display ntp-service sessions
```

#### 44.4.2 平台侧端到端测试

第二项，Trap 告警触发测试。人为制造一个链路 down 事件：

```text
[SW-C1] interface GigabitEthernet0/0/5
[SW-C1-GigabitEthernet0/0/5] shutdown
[SW-C1-GigabitEthernet0/0/5] undo shutdown
```

第三项，日志接收测试。触发一个会产生日志的操作，比如修改接口描述：

```text
[SW-A1] interface GigabitEthernet0/0/1
[SW-A1-GigabitEthernet0/0/1] description To-Test-PC
[SW-A1-GigabitEthernet0/0/1] quit
```

#### 44.5.1 故障一：网管站读不到设备数据

解决：修正 ACL 规则：

```text
[SW-A1] acl 2000
[SW-A1-acl-basic-2000] undo rule 5
[SW-A1-acl-basic-2000] rule 5 permit source 192.168.99.100 0
[SW-A1-acl-basic-2000] quit
```

#### 44.5.2 故障二：网管收不到 Trap 告警

排查步骤：先确认设备侧 Trap 是否真的发出。在设备上查看 Trap 配置：

```text
<SW-C1> display snmp-agent trap-list
<SW-C1> display snmp-agent target-host
<SW-C1> display current-configuration | include trap source
```

解决：补齐源接口并修正目的地址：

```text
[SW-C1] snmp-agent trap source Vlanif99
[SW-C1] snmp-agent target-host trap address udp-domain 192.168.99.100 params securityname netops user v3 privacy
```

#### 44.5.3 故障三：日志时间错乱，无法关联

排查步骤：先在设备上确认时钟状态：

```text
<SW-C1> display clock
<SW-C1> display ntp-service status
<SW-C1> display ntp-service sessions
<AR1> display ntp-service status
```

解决：补配时区并等待重新同步：

```text
[AR1] clock timezone Beijing add 08:00:00
```

### 第45章 案例：十大典型故障排查实录

> 老周是干了十五年的网络工程师，手机里存着一张值班表，背面密密麻麻写满了各种"翻车现场"：某年某月某日，核心交换机电源炸了，全公司两千号人集体"掉线"；某次月底最后一天，DHCP 地址池被用光，新来的实习生对着 169.254.x.x 一筹莫展；还有一回，一条漏配的 Trunk 让两个部门"老死不相往来"……这些故事，每一个都曾让电话那头的人群情激奋，也都曾在老周的敲敲打打下水落石出。

#### 45.1.4 排障现场的信息收集清单：先把"病历"建起来

第一类：配置现状。用 display current-configuration 把设备的当前配置完整导出。这是"基线"，后面任何改动都要和它对比。千万不要在没备份的情况下改配置—那等于把自己变成"下一个故障的制造者"。

```text
<Huawei> display current-configuration
<Huawei> display current-configuration | section ospf
<Huawei> display current-configuration | include nat
<Huawei> display saved-configuration
```

```text
<Huawei> display logbuffer
<Huawei> display trapbuffer
<Huawei> display alarm
```

第四类：真实报文。当 display 命令看到的是"结果"，而你想知道"过程"时，就要抓包。可以在 PC 上用Wireshark 抓，也可以在交换机上做端口镜像：

```text
<Huawei> system-view
[Huawei] observe-port 1 interface GigabitEthernet0/0/24
[Huawei] interface GigabitEthernet0/0/1
[Huawei-GigabitEthernet0/0/1] port-mirroring to observe-port 1 both
```

**逐行解释**

> display current-configuration：查看当前运行的配置（在内存里，改了立即生效）。 | section ospf：管道符加 section 只显示 OSPF 相关配置段，比翻几百行配置快得多。 | include nat：只显示包含关键字 nat 的行，适合快速核对某类配置。 display saved-configuration：查看已保存到闪存的配置。如果当前配置和保存配置不一致，说明有人改了但没 save，或者刚重启过—这本身就是一条重要线索。第二类：设备状态。用 display 系列命令看接口、路由、协议状态，这些是"只读"命令，排障初期可以放心大胆地敲，不会破坏任何配置。核心命令在第27章已系统列出，这里强调一个顺序：先看 display ip interface brief（接口 IP 与 up/down），再看 display ip routing-table（有没有路），最后看具体协议的邻居/会话状态。第三类：日志与告警。日志是设备的"黑匣子"，记录故障发生那一刻发生了什么：

#### 45.2.1 故障一：全员断网—核心交换机电源与 STP 震荡

参照图 45-2 的分层定位决策树，全网断先ping网关，确认故障层次。老周远程登录核心交换机，第一板斧是看接口和日志：

```text
<CoreSW> display ip interface brief
```

> 参考输出：`Interface IP Address/Mask Physical Protocol Vlanif10 192.168.10.254/24 up up Vlanif20 192.168.20.254/24 up up GigabitEthernet0/0/1 10.1.1.1/30 up up GigabitEthernet0/0/2 10.1.1.5/30 \*down \*down`

逐行看：VLANIF 网关都 up，说明三层网关本身还在。

```text
<CoreSW> display logbuffer | include 2026-11-25 Nov 25 09:12:03+08:00 CoreSW
```

> 参考输出：`%%01IFNET/4/LINK_STATE(l):The line protocol`

```text
<CoreSW> display stp brief
```

```text
<CoreSW> display stp topology-change Protocol : STP Topology change count : 128  # 拓扑变更计数暴涨 Last topology change : 2026-11-25 09:12:09
```

```text
<CoreSW> system-view
[CoreSW] interface GigabitEthernet0/0/1
[CoreSW-GigabitEthernet0/0/1] undo shutdown
[CoreSW-GigabitEthernet0/0/1] quit
[CoreSW] stp enable
[CoreSW] stp mode mstp
[CoreSW] stp instance 0 root primary
[CoreSW] stp bpdu-protection
```

**逐行解释**

> system-view：进入系统视图，一切配置的起点。 interface GigabitEthernet0/0/1 → undo shutdown：进入震荡的接口并取消管理员关闭状态。 stp enable / stp mode mstp：确认 STP 开启并采用 MSTP 模式，让环路有"刹车"。 stp instance 0 root primary：手工把这台核心指定为主根桥，避免根桥被某台接入交换机随机抢走，导致次优路径。 stp bpdu-protection：在边缘端口启用 BPDU 保护，防止下游私接交换机引发拓扑震荡。硬件层面，更换故障电源模块、重新插紧光纤并检查光衰，接口才彻底稳定。改完 display stp topology-change 看计数不再增长，display ospf peer 邻居回到 Full，全网恢复。

#### 45.2.2 故障二：部分 PC 拿不到 IP—DHCP 地址池耗尽

先在故障 PC 上 ipconfig /all，确认是 DHCP 自动获取模式、地址是 169.254（Windows 的自动私有地址，表示没从 DHCP 拿到地址）。然后登录 DHCP 服务器设备查地址池：

```text
<CoreSW> display ip pool name VLAN20
```

```text
<CoreSW> display dhcp server statistics
```

短期先释放"僵尸地址"—把那些长期离线、MAC 已不在网上的租约清掉：

```text
<CoreSW> display ip pool name VLAN20 used
<CoreSW> reset ip pool name VLAN20 conflict
```

长期则扩大地址池：把掩码从 /24 调整为 /23，可用地址从 253 个翻倍到 506 个：

```text
<CoreSW> system-view
[CoreSW] ip pool VLAN20
[CoreSW-ip-pool-VLAN20] network 192.168.20.0 mask 255.255.254.0
[CoreSW-ip-pool-VLAN20] gateway-list 192.168.20.254
[CoreSW-ip-pool-VLAN20] dns-list 114.114.114.114
[CoreSW-ip-pool-VLAN20] lease day 3
```

**逐行解释**

> network 192.168.20.0 mask 255.255.254.0：掩码变成 /23，网段扩展为 192.168.20.0~192.168.21.255，可用地址翻倍。 gateway-list 192.168.20.254：网关保持不变，注意新网段里这个地址依然有效。 lease day 3：租期从 8 天缩短到 3 天，让离职员工、僵尸地址更快回收。同时把 VLANIF20 的接口掩码也改成 /23，并配置地址池使用率告警，达到 80% 就提醒管理员，别再等"用光了"才发现。

#### 45.3.1 故障三：VLAN 间不通—Trunk 漏放 VLAN

先确认两台 PC 的 IP、掩码、网关都对，再查三层网关（VLANIF 接口）是否存在且 up：

```text
<CoreSW> display ip interface brief | include Vlanif
```

> 参考输出：`Vlanif10 192.168.10.254/24 up up Vlanif30 192.168.30.254/24 up up`

两个 VLANIF 都在且 up，跨网段直连路由应该存在。查路由表：

```text
<CoreSW> display ip routing-table 192.168.30.0 24
```

> 参考输出：`Destination/Mask Proto Pre Cost Flags NextHop Interface 192.168.30.0/24 Direct 0 0 D 192.168.30.254 Vlanif30`

```text
<SW-A1> display port vlan
```

> 参考输出：`Port Link Type PVID Trunk VLAN List`

为了印证，再看交换机端口的 VLAN 通过情况：

```text
<SW-A1> display vlan 30
```

```text
<SW-A1> system-view
[SW-A1] interface GigabitEthernet0/0/23
[SW-A1-GigabitEthernet0/0/23] port trunk allow-pass vlan 10 20 30
[SW-A1-GigabitEthernet0/0/23] quit
[SW-A1] interface GigabitEthernet0/0/24
[SW-A1-GigabitEthernet0/0/24] port trunk allow-pass vlan 10 20 30
[SW-A1-GigabitEthernet0/0/24] quit
```

**逐行解释**

> interface GigabitEthernet0/0/23：进入上联 Trunk 口视图。 port trunk allow-pass vlan 10 20 30：重新放行 VLAN 10、20、30。注意这条命令会覆盖原有放行列表，所以要把所有需要的 VLAN 都写全，不能只写 30—如果只写 30，反而会把 10、20 弄丢。这是很多人改 Trunk 时踩的二次坑。两个上联口都要改，冗余链路必须保持一致，否则主备切换时又出问题。改完在 PC 上 ping 192.168.30.x，通了就说明 VLAN 间互通恢复。再用 display port vlan 复核放行列表。

#### 45.3.2 故障四：上不了外网—默认路由缺失与 NAT 没配

先在出口设备上查默认路由—去外网的流量靠它指路：

```text
<EdgeRouter> display ip routing-table 0.0.0.0
```

结果一片空白，没有任何默认路由！这就是第一个问题：设备根本不知道去外网的流量该往哪走。再查NAT 配置：

```text
<EdgeRouter> display current-configuration | include nat
```

同样没有 NAT 相关配置。再看接口和内网路由：

```text
<EdgeRouter> display ip interface brief  # 内网口 GigabitEthernet0/0/1 202.1.1.2/30 up up # 外网口
```

> 参考输出：`Interface IP Address/Mask Physical Protocol GigabitEthernet0/0/0 192.168.1.1/24 up up`

根因：新办事处的配置是工程师照着模板改的，改 IP 地址时只顾着改接口地址，漏掉了模板末尾的默认路由和 NAT outbound 两段。没有默认路由，去外网的包在出口设备就被丢弃；就算有路由，没有NAT，私网地址带着 192.168.x.x 出公网也会被运营商丢回包。两者缺一不可。

```text
<EdgeRouter> system-view
[EdgeRouter] ip route-static 0.0.0.0 0.0.0.0 202.1.1.1
[EdgeRouter] acl number 3000
[EdgeRouter-acl-adv-3000] rule 5 permit ip source 192.168.1.0 0.0.0.255
[EdgeRouter-acl-adv-3000] quit
[EdgeRouter] interface GigabitEthernet0/0/1
[EdgeRouter-GigabitEthernet0/0/1] nat outbound 3000
[EdgeRouter-GigabitEthernet0/0/1] quit
```

**逐行解释**

> ip route-static 0.0.0.0 0.0.0.0 202.1.1.1：配置默认路由，下一跳是运营商给的网关 202.1.1.1。就像导航里那句"其他所有地方，都先走这条路" 。 acl number 3000 + rule 5 permit ip source 192.168.1.0 0.0.0.255：用高级 ACL 圈定"哪些内网地址需要做 NAT"。注意华为 ACL 用的是通配符掩码 0.0.0.255（0 表示必须匹配，255 表示任意），不是子网掩码。 nat outbound 3000：在外网口启用 Easy-IP 方式的源 NAT，把匹配 ACL 3000 的内网地址转换成外网口公网 IP，靠端口区分不同会话。如果是防火墙（USG），配置思路类似，但要走 NAT 策略视图，并且别忘了安全策略—这是下一个故障的主题。改完 display ip routing-table 0.0.0.0 能看到默认路由，ping 114.114.114.114 能通，外网就恢复了。

#### 45.3.3 故障五：OSPF 邻居起不来—区域 ID 不一致

参照图 45-2 的分层决策树，先确认底层—两端直连 ping 是否通、接口是否 up：

```text
<BranchR> ping 10.1.1.1
```

```text
<BranchR> display ospf peer
```

OSPF Process 1 with Router ID 3.3.3.3 Neighbors (0 neighbors in this area)一个邻居都没有！再看 OSPF 错误统计和配置：

```text
<BranchR> display ospf error
```

```text
<BranchR> display current-configuration | section ospf ospf 1 router-id 3.3.3.3
```

```text
<HQ_R> display current-configuration | section ospf ospf 1 router-id 1.1.1.1
```

```text
<BranchR> system-view
[BranchR] ospf 1 router-id 3.3.3.3
[BranchR-ospf-1] undo area 0.0.0.1
[BranchR-ospf-1] area 0.0.0.0
[BranchR-ospf-1-area-0.0.0.0] network 10.1.1.0 0.0.0.3
[BranchR-ospf-1-area-0.0.0.0] quit
[BranchR-ospf-1] quit
<BranchR> reset ospf process
```

**逐行解释**

> undo area 0.0.0.1：删除错误的 Area 1 配置（删除区域会连带删除其下的 network 宣告）。 area 0.0.0.0 + network 10.1.1.0 0.0.0.3：把互连接口重新宣告进 Area 0，与总部一致。注意 0.0.0.3 是反掩码（通配符掩码），对应 /30 网段，写成 255.255.255.252 就错了。 reset ospf process：重启 OSPF 进程，让邻居重新建立。这是会短暂中断路由的操作，生产环境要挑维护窗口做。改完 display ospf peer 看 State 是否到 Full，display ip routing-table protocol ospf 看路由是否学全。

#### 45.4.1 故障六：网络时快时慢—环路广播风暴

先看交换机 CPU 占用—广播风暴最典型的体征就是 CPU 飙升：

```text
<SW-C1> display cpu-usage CPU Usage: 96%  # 异常高，正常应在 10%~30%
```

再看 MAC 地址表里有没有"漂移"的 MAC—同一个 MAC 在不同端口间反复出现，是环路的铁证：

```text
<SW-C1> display mac-address | include 00e0-fc12-3456 00e0-fc12-3456 10 - - GE0/0/1 dynamic 00e0-fc12-3456 10 - - GE0/0/2 dynamic  # 同一 MAC 出现在两个端口
```

同一个 MAC 一会儿在 GE0/0/1、一会儿在 GE0/0/2，交换机被"同一台设备到底在哪边"搞晕了。再看接口广播包计数是否暴涨：

```text
<SW-C1> display interface GigabitEthernet0/0/1 | include broadcast
```

```text
<SW-C1> display stp brief
```

**逐行解释**

> stp enable / stp mode mstp：重新开启 STP，让环路有"刹车"，冗余链路平时被阻塞。 stp instance 0 root secondary：把这台交换机设为备根桥，主根挂了它顶上，避免根桥被随机抢走。 broadcast-suppression 20：把广播流量限制在接口带宽的 20%以内，即使再出现环路也不会瞬间淹没全网。 loopback-detect enable：开启环路检测，人为误接的环路会被自动发现并告警或 shutdown 端口。如果想彻底消除"两根线"的隐患，更优雅的做法是用 Eth-Trunk 链路聚合把两根线绑成一条逻辑链路 —既加带宽又没有环路。

#### 45.4.2 故障七：VPN 隧道断—预共享密钥过期与感兴趣流不匹配

参照图 45-2 的分层决策树，这是加密隧道问题，重点查 IKE 和 IPSec 两个阶段。先看 IKE 安全联盟 （第一阶段）：

```text
<HQ_FW> display ike sa
```

输出为空，或者只有 MD 状态（正在协商）。再看 IPSec 安全联盟（第二阶段）：

```text
<HQ_FW> display ipsec sa
```

同样没有建立的 SA。查看当前 IKE 配置：

```text
<HQ_FW> display current-configuration | section ike ike proposal 1
```

```text
<HQ_FW> display acl 3000 acl number 3000
```

总部端补全感兴趣流 ACL：

```text
<HQ_FW> system-view
[HQ_FW] acl number 3000
[HQ_FW-acl-adv-3000] rule 15 permit ip source 192.168.1.0 0.0.0.255 destination 172.16.3.0 0.0.0.255
[HQ_FW-acl-adv-3000] quit
```

分支端同步更新预共享密钥，并重新建立隧道：

```text
<branch_FW> system-view
[branch_FW] ike peer hq
[branch_FW-ike-peer-hq] pre-shared-key cipher HuaWei@2026NewKey
[branch_FW-ike-peer-hq] quit
```

**逐行解释**

> rule 15 permit ip source 192.168.1.0 0.0.0.255 destination 172.16.3.0 0.0.0.255：在总部感兴趣流 ACL 里补上分支新网段，注意两端 ACL 必须互为镜像（总部源=分支目的，总部目的=分支源）。 pre-shared-key cipher HuaWei@2026NewKey：把分支密钥改成与总部一致的新密钥。 reset ike sa / reset ipsec sa：清掉旧的、状态异常的 SA，让隧道重新协商。注意 reset 会短暂中断隧道，但反正隧道已经断了。改完 display ike sa、display ipsec sa 应显示 SA 状态为 MI/M（正常），分支 ping -a 172.16.3.1 192.168.1.10 应能通。

#### 45.4.3 故障八：防火墙策略配了不通—区域没加与策略顺序

参照图 45-2 的分层决策树，先看防火墙会话表—这是判断"流量到底过没过墙"的第一现场：

```text
<FW> display session table destination 192.168.50.10
```

会话表里一条对应条目都没有—说明流量根本没穿过防火墙，或者被直接丢弃了。查安全策略：

```text
<FW> display security-policy rule all Total: 3 Rule Name Source Zone Destination Zone Action State policy_deny_all untrust dmz deny active  # 这条在最前面 policy_new_server untrust dmz permit active policy_allow_http trust untrust permit active
```

再查接口的区域归属：

```text
<FW> display zone dmz Zone: dmz
```

先把接口加入正确的区域：

```text
<FW> system-view
[FW] firewall zone dmz
[FW-zone-dmz] add interface GigabitEthernet0/0/3
[FW-zone-dmz] quit
```

**逐行解释**

> add interface GigabitEthernet0/0/3：把服务器接口加入 dmz 区域，让流量具备 dmz 区域属性。一个接口只能属于一个区域。 destination-address 192.168.50.10 32：把放行范围精确到单台服务器（/32 表示单个主机），遵循最小权限原则，别图省事放行整个网段。 service http：只放行 HTTP 服务端口，其他端口继续拒绝。 rule move policy_new_server before policy_deny_all：关键动作，把精确放行规则挪到全拒绝规则前面，避免被提前匹配。华为防火墙策略严格"自上而下、首条匹配即生效"，顺序就是一切。改完 display security-policy rule policy_new_server 核对命中计数（hit count）是否增长， display session table 看会话是否生成。

#### 45.5.1 故障九：无线掉线频繁—信道干扰与功率失当

先看 AP 在线状态—有没有 AP "掉线"或"异常"：

```text
<AC> display ap all ID AP-name AP-group State Channel Power 0 AP-1F-01 default normal 6 100 1 AP-1F-02 default normal 6 100 2 AP-2F-01 default normal 11 100
```

所有 AP 都 normal，设备本身没坏。但注意：AP-1F-01 和 AP-1F-02 都工作在信道 6！2.4GHz 频段的信道 1、6、11 才是互不重叠的，两个相邻 AP 用同一个信道，会互相干扰。再看邻居干扰—用display wlan ap name 看射频详情：

```text
<AC> display wlan ap name AP-1F-01 AP name : AP-1F-01 Radio 0 (2.4G):
```

把 AP 信道错开，并适当降低功率（以 AC 上配置为例）：

```text
<AC> system-view
[AC] wlan
[AC-wlan-view] ap-group name default
[AC-wlan-view-ap-group-default] radio 0
[AC-wlan-view-ap-group-default-radio-0] channel 20mhz 1
[AC-wlan-view-ap-group-default-radio-0] power 60
[AC-wlan-view-ap-group-default-radio-0] quit
[AC] wlan
[AC-wlan-view] ap id 1
[AC-wlan-ap-1] radio 0
[AC-wlan-ap-1-radio-0] channel 20mhz 6
[AC-wlan-ap-1-radio-0] power 60
```

**逐行解释**

> - wlan：进入 WLAN 视图，所有无线配置都在这里。 ap-group name default → radio 0：进入 AP 组的 2.4G 射频视图（radio 0 通常是 2.4G，radio 1 是 5G）。 channel 20mhz 1：把 AP-1F-01 的固定信道设为 1。相邻 AP 分别用 1、6、11，互不重叠。 power 60：把发射功率从 100 降到 60（约 60%），减少 AP 间的同频干扰，同时靠多个 AP 的合理布局保证覆盖。对 AP-1F-02 单独设成信道 6，AP-2F-01 保持 11，形成 1/6/11 的蜂窝式错开布局。有条件的场景优先引导客户端连 5GHz 频段（信道多、干扰少），2.4G 只作为覆盖兜底。改完观察一段时间，display wlan ap name 看 interference 是否下降，用户掉线是否消失。

#### 45.5.2 故障十：服务器发布外网访问不了—NAT Server 映射错

参照图 45-2 的分层决策树，这是对外发布问题，重点查 NAT Server、安全策略、会话表。先看 NAT Server 配置：

```text
<FW> display nat server Nat Server Information:
```

再看会话表，确认有没有流量命中：

```text
<FW> display session table destination 202.1.1.10
```

修改 NAT Server 映射，把对外端口改成 80：

```text
<FW> system-view
[FW] undo nat server name oa_server
[FW] nat server oa_server protocol tcp global 202.1.1.10 80 inside 192.168.50.10 80
```

**逐行解释**

> undo nat server name oa_server：先删除错误的映射。华为防火墙不支持直接修改已有 NAT Server 的关键参数，必须"先删后建"。 nat server oa_server protocol tcp global 202.1.1.10 80 inside 192.168.50.10 80：重建映射， global ... 80 是对外公网端口，inside ... 80 是内网服务器端口，这里二者都是 80。如果内网服务器实际监听的是 8080，则应写成 global 202.1.1.10 80 inside 192.168.50.10 8080 —对外 80、对内 8080 也是合法的"端口转换"，关键要和业务实际监听端口匹配。改完 display nat server 核对映射，外网 telnet 202.1.1.10 80 测试端口通不通，display session table 看会话是否生成。

### 第46章 案例：连锁门店广域网组网

> 想象一下，你接手了一家连锁餐饮公司的网络项目—总部在北京，全国 50 家门店分布在 20 多个城市，每家门店都要访问总部的 ERP 系统下单、盘库、对账，门店之间又不能互相看见（商业机密嘛）；老板还特别强调"成本要低、别租专线，能上网就行"。你该怎么用最省钱的办法，把这 50 家门店"串"成一张安全可靠的专网？答案就是 IPSec VPN—在便宜的互联网上挖一条加密的"隧道"。这

#### 46.3.1 总部 USG 防火墙的完整配置

第一步：配置接口 IP 并加入安全区域。

```text
<USG> system-view
[USG] sysname HQ-FW
[HQ-FW] interface GigabitEthernet0/0/0
[HQ-FW-GigabitEthernet0/0/0] ip address 10.0.0.1 255.255.255.0
[HQ-FW-GigabitEthernet0/0/0] quit
[HQ-FW] interface GigabitEthernet0/0/1
[HQ-FW-GigabitEthernet0/0/1] ip address 202.1.1.2 255.255.255.252
[HQ-FW-GigabitEthernet0/0/1] quit
[HQ-FW] firewall zone trust
[HQ-FW-zone-trust] add interface GigabitEthernet0/0/0
[HQ-FW-zone-trust] quit
[HQ-FW] firewall zone untrust
[HQ-FW-zone-untrust] add interface GigabitEthernet0/0/1
[HQ-FW-zone-untrust] quit
```

```text
[HQ-FW] ike proposal 1
[HQ-FW-ike-proposal-1] encryption-algorithm aes-256
[HQ-FW-ike-proposal-1] dh group14
[HQ-FW-ike-proposal-1] authentication-algorithm sha2-256
[HQ-FW-ike-proposal-1] authentication-method pre-share
[HQ-FW-ike-proposal-1] quit
[HQ-FW] ike peer branch
[HQ-FW-ike-peer-branch] ike-proposal 1
[HQ-FW-ike-peer-branch] pre-shared-key cipher HuaWei@Chain2026
[HQ-FW-ike-peer-branch] quit
```

```text
[HQ-FW] ipsec proposal 1
[HQ-FW-ipsec-proposal-1] esp encryption-algorithm aes-256
[HQ-FW-ipsec-proposal-1] esp authentication-algorithm sha2-256
[HQ-FW-ipsec-proposal-1] quit
[HQ-FW] acl number 3000
[HQ-FW-acl-adv-3000] rule 5 permit ip source 10.0.0.0 0.0.0.255 destination 172.16.0.0 0.0.255.255
[HQ-FW-acl-adv-3000] rule 10 deny ip
[HQ-FW-acl-adv-3000] quit
```

```text
[HQ-FW] ipsec policy-template branch-tpl 1
[HQ-FW-ipsec-policy-template-branch-tpl-1] security acl 3000
[HQ-FW-ipsec-policy-template-branch-tpl-1] proposal 1
[HQ-FW-ipsec-policy-template-branch-tpl-1] ike-peer branch
[HQ-FW-ipsec-policy-template-branch-tpl-1] quit
[HQ-FW] ipsec policy hq-policy 10 isakmp template branch-tpl
[HQ-FW] interface GigabitEthernet0/0/1
[HQ-FW-GigabitEthernet0/0/1] ipsec policy hq-policy
[HQ-FW-GigabitEthernet0/0/1] quit
```

```text
[HQ-FW] security-policy
[HQ-FW-policy-security] rule name branch_to_erp
[HQ-FW-policy-security-rule-branch_to_erp] source-zone untrust
[HQ-FW-policy-security-rule-branch_to_erp] destination-zone trust
[HQ-FW-policy-security-rule-branch_to_erp] source-address 172.16.0.0 255.255.0.0
[HQ-FW-policy-security-rule-branch_to_erp] destination-address 10.0.0.10 32
[HQ-FW-policy-security-rule-branch_to_erp] service http
[HQ-FW-policy-security-rule-branch_to_erp] action permit
[HQ-FW-policy-security-rule-branch_to_erp] quit
```

**逐行解释**

> - system-view → sysname HQ-FW：进入系统视图并给设备起名，便于多设备切换时不迷路。 interface GigabitEthernet0/0/0 → ip address 10.0.0.1 255.255.255.0：内网口，连接总部核心交换机，地址是内网网关。 interface GigabitEthernet0/0/1 → ip address 202.1.1.2 255.255.255.252：外网口，连接互联网。/ 30 掩码只有 2 个可用地址，是点对点链路的常用选择。 firewall zone trust → add interface GigabitEthernet0/0/0：把内网口加入信任区。 firewall zone untrust → add interface GigabitEthernet0/0/1：把外网口加入非信任区。华为防火墙预定义 trust、untrust、dmz、local 四个区域，跨区域流量默认拒绝。第二步：配置 IKE 提议与安全联盟。逐行拆解： ike proposal 1：创建 IKE 提议 1，定义第一阶段（IKE SA）的加密算法、DH 组和认证算法。 encryption-algorithm aes-256：用 AES-256 对称加密，安全性高且性能好，是目前的主流选择。 dh group14：使用 2048 位 DH 组，用于安全地协商共享密钥。DH 组号越大越安全但计算越慢， group14 是安全与性能的平衡点。 authentication-algorithm sha2-256：用 SHA2-256 做完整性校验。 authentication-method pre-share：认证方式用预共享密钥（Pre-Shared Key），即双方事先约定一个密码。50 家门店用同一个密钥可以简化管理，但安全性略低；条件允许可每店一密钥。 ike peer branch：创建 IKE 对等体，注意这里没有 remote-address—这正是模板模式的特点，总部接受任意地址的门店连接。第三步：配置 IPSec 提议与感兴趣流。逐行拆解： ipsec proposal 1：创建 IPSec 提议，定义第二阶段（IPSec SA）的封装参数，即真正保护数据的 ESP 如何加密和认证。 esp encryption-algorithm aes-256：ESP（封装安全载荷）用 AES-256 加密数据。 acl number 3000：高级 ACL，定义总部侧的感兴趣流。 rule 5 permit ip source 10.0.0.0 0.0.0.255 destination 172.16.0.0 0.0.255.255：一条汇总规则覆盖全部 50 家门店—源是总部内网 10.0.0.0/24，目的是所有门店 172.16.0.0/16（0.0.255.255 是 /16 的通配符掩码）。注意华为 ACL 用通配符掩码，0 表示必须精确匹配，255 表示任意。 rule 10 deny ip：显式拒绝其余流量，让规则意图更清晰（虽然 ACL 末尾隐含拒绝）。第四步：配置 IPSec 策略模板并应用到外网口。逐行拆解： ipsec policy-template branch-tpl 1：创建名为 branch-tpl 的策略模板，序号 1。模板里引用前面定义的感兴趣流 ACL、IPSec 提议和 IKE 对等体。 security acl 3000 / proposal 1 / ike-peer branch：把三件"零件"组装进模板—"保护什么流量、怎么保护、和谁建立"。第五步：配置安全策略，只放行门店访问 ERP。逐行拆解：

#### 46.3.2 门店 USG 防火墙的完整配置

第一步：接口与区域（与总部类似，地址换成门店的）。

```text
<USG> system-view
[USG] sysname Store01-FW
[Store01-FW] interface GigabitEthernet0/0/0
[Store01-FW-GigabitEthernet0/0/0] ip address 172.16.1.1 255.255.255.0
[Store01-FW-GigabitEthernet0/0/0] quit
[Store01-FW] interface GigabitEthernet0/0/1
[Store01-FW-GigabitEthernet0/0/1] ip address 61.1.1.2 255.255.255.252
[Store01-FW-GigabitEthernet0/0/1] quit
[Store01-FW] firewall zone trust
[Store01-FW-zone-trust] add interface GigabitEthernet0/0/0
[Store01-FW-zone-trust] quit
[Store01-FW] firewall zone untrust
[Store01-FW-zone-untrust] add interface GigabitEthernet0/0/1
[Store01-FW-zone-untrust] quit
```

第二步：IKE 与 IPSec 提议（与总部必须一致）。

```text
[Store01-FW] ike proposal 1
[Store01-FW-ike-proposal-1] encryption-algorithm aes-256
[Store01-FW-ike-proposal-1] dh group14
[Store01-FW-ike-proposal-1] authentication-algorithm sha2-256
[Store01-FW-ike-proposal-1] authentication-method pre-share
[Store01-FW-ike-proposal-1] quit
[Store01-FW] ike peer hq
[Store01-FW-ike-peer-hq] remote-address 202.1.1.2
[Store01-FW-ike-peer-hq] pre-shared-key cipher HuaWei@Chain2026
[Store01-FW-ike-peer-hq] quit
[Store01-FW] ipsec proposal 1
[Store01-FW-ipsec-proposal-1] esp encryption-algorithm aes-256
[Store01-FW-ipsec-proposal-1] esp authentication-algorithm sha2-256
[Store01-FW-ipsec-proposal-1] quit
```

```text
[Store01-FW] acl number 3000
[Store01-FW-acl-adv-3000] rule 5 permit ip source 172.16.1.0 0.0.0.255 destination 10.0.0.0 0.0.0.255
[Store01-FW-acl-adv-3000] quit
[Store01-FW] ipsec policy store01 10 isakmp
[Store01-FW-ipsec-policy-isakmp-store01-10] security acl 3000
[Store01-FW-ipsec-policy-isakmp-store01-10] proposal 1
[Store01-FW-ipsec-policy-isakmp-store01-10] ike-peer hq
[Store01-FW-ipsec-policy-isakmp-store01-10] quit
[Store01-FW] interface GigabitEthernet0/0/1
[Store01-FW-GigabitEthernet0/0/1] ipsec policy store01
[Store01-FW-GigabitEthernet0/0/1] quit
```

```text
[Store01-FW] acl number 3001
[Store01-FW-acl-adv-3001] rule 5 deny ip source 172.16.1.0 0.0.0.255 destination 10.0.0.0 0.0.0.255
[Store01-FW-acl-adv-3001] rule 10 permit ip source 172.16.1.0 0.0.0.255
[Store01-FW-acl-adv-3001] quit
[Store01-FW] nat-policy
[Store01-FW-policy-nat] rule name nat_internet
[Store01-FW-policy-nat-rule-nat_internet] source-zone trust
[Store01-FW-policy-nat-rule-nat_internet] destination-zone untrust
[Store01-FW-policy-nat-rule-nat_internet] source-address 172.16.1.0 255.255.255.0
[Store01-FW-policy-nat-rule-nat_internet] destination-address-exclude 10.0.0.0 255.255.0.0
[Store01-FW-policy-nat-rule-nat_internet] action source-nat easy-ip
```

```text
[Store01-FW] dhcp enable
[Store01-FW] ip pool store01
[Store01-FW-ip-pool-store01] network 172.16.1.0 mask 255.255.255.0
[Store01-FW-ip-pool-store01] gateway-list 172.16.1.1
[Store01-FW-ip-pool-store01] dns-list 114.114.114.114
[Store01-FW-ip-pool-store01] quit
[Store01-FW] interface GigabitEthernet0/0/0
[Store01-FW-GigabitEthernet0/0/0] dhcp select global
[Store01-FW-GigabitEthernet0/0/0] quit
[Store01-FW] ip route-static 0.0.0.0 0.0.0.0 61.1.1.1
```

**逐行解释**

> ike proposal 1 及下面的加密、认证参数：必须和总部逐字一致，否则 IKE 第一阶段协商失败，隧道起不来。 ike peer hq → remote-address 202.1.1.2：门店必须明确指定总部的公网地址—这是门店和总部的本质区别：总部被动等，门店主动找。 pre-shared-key cipher HuaWei@Chain2026：预共享密钥和总部一致。这个密钥是双方身份的"暗号"，错一个字符隧道就废。 ipsec proposal 1：第二阶段参数同样要和总部一致。第三步：配置感兴趣流与 IPSec 策略。逐行拆解： rule 5 permit ip source 172.16.1.0 0.0.0.255 destination 10.0.0.0 0.0.0.255：门店侧感兴趣流只写自己的内网段到总部—注意目的只有 10.0.0.0/24，绝不能写 172.16.0.0/16，否则门店会试图和其他门店建隧道，违反隔离需求 N2。这就是"总部粗、门店细"的具体落实。 ipsec policy store01 10 isakmp：门店用普通 IPSec 策略（不是模板），主动发起协商。 security acl 3000 / proposal 1 / ike-peer hq：组装"保护什么、怎么保护、和谁建"。 ipsec policy store01：在外网口应用策略。第四步：配置出口 NAT 与 VPN 流量豁免（关键坑）。门店既要上公网，又要访问总部 ERP，这两类流量走不同路径：访问 ERP 的进隧道，上公网走 NAT。如果 NAT 配置"一刀切"，把去总部的流量也做了源 NAT，隧道就匹配不上了—这是分支 VPN 最高频的坑。逐行拆解： acl number 3001 中的 rule 5 deny ip ... destination 10.0.0.0 0.0.0.255：先用 deny 规则排除去总部内网的流量，不让它做 NAT。华为 NAT 匹配 ACL 时，deny 的流量不转换。 rule 10 permit ip source 172.16.1.0 0.0.0.255：其余内网流量允许做 NAT，用于上公网。 nat-policy → rule name nat_internet：进入 NAT 策略视图，创建上网的 NAT 规则。 destination-address-exclude 10.0.0.0 255.255.0.0：NAT 免转换的关键配置—目的地址是总部网段的流量不做源 NAT（有的版本支持该语法；若不支持，则用前面 ACL 3001 的 deny 规则配合 nat outbound 3001 实现同样效果）。 action source-nat easy-ip：其余流量用出接口公网 IP 做源 NAT（NAPT），让门店 PC 共享上网。第五步：配置内网 DHCP 与默认路由。逐行拆解： dhcp enable：全局开启 DHCP 功能。 ip pool store01 → network 172.16.1.0 mask 255.255.255.0：创建门店的地址池，网段按编号规则填充。批量部署时把这段做成脚本自动替换 N 即可。 gateway-list 172.16.1.1：下发网关，即门店防火墙内网口地址。 dns-list 114.114.114.114：下发 DNS，供门店上公网解析域名。 dhcp select global：在内网口启用全局地址池分配。 ip route-static 0.0.0.0 0.0.0.0 61.1.1.1：默认路由指向门店宽带运营商网关，让上网流量有路可走。去总部的流量由 IPSec 策略接管，不依赖这条默认路由。

#### 46.3.3 路由汇总与分支间隔离设计

路由汇总：总部通过 IPSec 模板接受 50 家门店的连接，隧道建立后，总部需要知道"回门店的包往哪送"。在模板模式下，IPSec 会把匹配感兴趣流的反向流量引导进对应隧道，但为了稳妥，我们还可以加一条汇总黑洞路由防止路由环路：

```text
[HQ-FW] ip route-static 172.16.0.0 255.255.0.0 NULL0 preference 200
```

**逐行解释**

> ip route-static 172.16.0.0 255.255.0.0 NULL0：把所有门店网段的汇总路由指向空接口 NULL0，意思是"没有更精确路由的、去门店的包直接丢弃"。 preference 200：把它设为很低的优先级（数值大），这样具体的 IPSec 路由（优先级更高）会优先匹配；只有当某家门店隧道没建起来时，流量才会掉进黑洞被丢弃，而不是在总部和运营商之间来回兜圈。分支间隔离：这是需求 N2 的核心。我们从三个层面保证门店之间"老死不相往来"：层面隔离手段配置位置效果感兴趣流门店 ACL 只写"本店→总部"，不含"本店→其他门店"门店 ACL 3000 门店间流量不进隧道总部模板总部感兴趣流只含"总部→门店"，不含"门店→门店"总部 ACL 3000 总部不为门店间流量建隧道安全策略只放行"门店→ERP"，不放行"门店→门店"总部安全策略即使流量到了也被拒绝三道闸门层层设防，任何一层都能挡住门店互访。这就是为什么需求表要把"隔离"单列一条—它不是一个配置点，而是一套贯穿感兴趣流、模板、安全策略的设计原则。补充思考：万一未来业务变化，确实需要某两家门店互访（比如区域配送中心），怎么办？正确做法是在总部安全策略里精确放行这两家的特定服务，而不是把感兴趣流放宽到整个 172.16.0.0/16—后者会让 50 家门店全部互通，等于把隔离需求彻底推翻。

#### 46.3.4 门店接入交换机与总部高可靠增强

门店接入交换机配置：

```text
<Huawei> system-view
[Huawei] sysname Store01-SW
[Store01-SW] vlan batch 10 20 30 99
[Store01-SW] interface GigabitEthernet0/0/1
[Store01-SW-GigabitEthernet0/0/1] port link-type access
[Store01-SW-GigabitEthernet0/0/1] port default vlan 10
[Store01-SW-GigabitEthernet0/0/1] quit
[Store01-SW] interface GigabitEthernet0/0/2
[Store01-SW-GigabitEthernet0/0/2] port link-type access
[Store01-SW-GigabitEthernet0/0/2] port default vlan 20
[Store01-SW-GigabitEthernet0/0/2] quit
[Store01-SW] interface GigabitEthernet0/0/24
[Store01-SW-GigabitEthernet0/0/24] port link-type trunk
[Store01-SW-GigabitEthernet0/0/24] port trunk allow-pass vlan 10 20 30 99
[Store01-SW-GigabitEthernet0/0/24] quit
[Store01-SW] stp enable
[Store01-SW] stp mode mstp
```

```text
[HQ-FW] interface Eth-Trunk 1
[HQ-FW-Eth-Trunk-1] mode lacp-static
[HQ-FW-Eth-Trunk-1] ip address 10.0.0.1 255.255.255.0
[HQ-FW-Eth-Trunk-1] quit
[HQ-FW] interface GigabitEthernet0/0/2
[HQ-FW-GigabitEthernet0/0/2] eth-trunk 1
[HQ-FW] interface GigabitEthernet0/0/3
[HQ-FW-GigabitEthernet0/0/3] eth-trunk 1
```

**逐行解释**

> vlan batch 10 20 30 99：批量创建收银、办公、访客、管理四个 VLAN，与 46.2.4 的规划对应。 port link-type access + port default vlan 10：把 GE0/0/1 设为 Access 口并划入 VLAN 10，接收银机。 port link-type trunk + port trunk allow-pass vlan 10 20 30 99：上联口设为 Trunk 并放行四个 VLAN。这一行漏配任何一个 VLAN，那个 VLAN 的终端就全网不通—这是第 27 章反复强调的经典坑。 stp enable + stp mode mstp：开启生成树防止二层环路。门店常有人私接小路由器或交换机，没有 STP 分分钟广播风暴。总部高可靠增强：总部是全网核心，单点故障影响 50 家门店。我们用 Eth-Trunk 把两条到核心交换机的链路聚合起来：逐行拆解： interface Eth-Trunk 1：创建逻辑聚合口 Eth-Trunk 1，IP 配在逻辑口上而不是物理口。 mode lacp-static：采用静态 LACP 模式，由链路聚合控制协议自动协商成员口状态。 ip address 10.0.0.1 255.255.255.0：把原来配在 GE0/0/0 上的内网网关地址迁到 Eth-Trunk 1。 eth-trunk 1：把 GE0/0/2、GE0/0/3 两条物理链路加入聚合组。一条断了另一条顶上，业务不中断。

#### 46.4.1 逐项验证 IKE 与 IPSec 状态

在门店发起一次访问总部 ERP 的动作（比如 ping -a 172.16.1.1 10.0.0.10），触发隧道协商，然后在总部和门店分别查看：

```text
<HQ-FW> display ike sa Conn-ID Peer VPN Flag(s) Phase
```

```text
<HQ-FW> display ipsec sa =============================== Interface: GigabitEthernet0/0/1
```

再用 display ipsec policy 和 display security-policy rule all 核对策略有没有应用到接口、安全策略命中计数（hit count）有没有增长：

```text
<HQ-FW> display ipsec policy
<HQ-FW> display security-policy rule name branch_to_erp
```

#### 46.4.2 端到端业务测试

隧道状态正常后，做端到端业务测试。测试顺序从近到远：

```text
<Store01-FW> ping -a 172.16.1.1 10.0.0.10
<Store01-FW> tracert -a 172.16.1.1 10.0.0.10
<Store01-FW> display session table destination 10.0.0.10
<Store01-PC> ping 10.0.0.10
```

**逐行解释**

> ping -a 172.16.1.1 10.0.0.10：指定源地址为门店内网网关，模拟门店 PC 访问 ERP 服务器。通了说明隧道和数据转发都正常。 tracert -a 172.16.1.1 10.0.0.10：逐跳追踪路径，能看到流量"穿越"隧道直达总部，中间跳数很少 （隧道对上层是透明的）。 display session table destination 10.0.0.10：查看防火墙会话表，确认流量确实穿过了门店和总部防火墙。最后在门店 PC 上实际 ping ERP 服务器，并用浏览器打开 ERP 页面，做真实业务验证。验证结果用表格记录下来，作为交付文档的一部分：验证项命令期望结果判断标准 IKE 第一阶段 display ike sa 有 SA，状态 RD|ST 非空且稳定 IPSec 第二阶段 display ipsec sa 有成对 Inbound/Outbound SA 加密套件与配置一致策略应用 display ipsec policy 外网口已应用接口绑定正确安全策略命中 display security-policy rule name hit count 增长有实际命中隧道连通 ping -a 172.16.1.1 10.0.0.

#### 46.5.1 故障一：部分门店 VPN 不通—分支配置模板错

在门店 07 上查 IKE 状态，并对比一家正常的门店 06：

```text
<Store07-FW> display ike sa Info: No IKE SA found.  # 一个 SA 都没有
```

再看门店 07 的 IKE peer 配置：

```text
<Store07-FW> display current-configuration | section ike ike peer hq
```

remote-address 202.1.1.2 pre-shared-key cipher HuaWei@Chain2026配置看着没问题。再看感兴趣流 ACL—问题在这里：

```text
<Store07-FW> display acl 3000 acl number 3000
```

删掉错误的规则 10，只保留精确指向总部的规则：

```text
<Store07-FW> system-view
[Store07-FW] acl number 3000
[Store07-FW-acl-adv-3000] undo rule 10
[Store07-FW-acl-adv-3000] quit
<Store07-FW> reset ike sa
<Store07-FW> display ike sa
```

**逐行解释**

> undo rule 10：删除错误放宽的感兴趣流规则。华为 ACL 规则按编号管理，undo rule 10 精确删除指定编号。 reset ike sa：清除可能残留的异常 SA，让隧道重新协商。改完 display ike sa 应立刻出现 SA，ping ERP 恢复。同时修正第二批的配置模板，避免后续门店继续踩坑，并回头核对已部署的第二批门店有没有同类问题。

#### 46.5.2 故障二：VPN 通但 ERP 访问慢—MTU 与分片问题

用不同大小的包测试，快速判断是否分片问题：

```text
<Store03-FW> ping -a 172.16.1.1 -s 1400 -f 10.0.0.10
```

```text
<Store03-FW> display interface GigabitEthernet0/0/1 | include MTU
```

在两个出口接口的 TCP 层做 MSS 钳制，让 TCP 握手时协商更小的报文段，从根上避免分片：

```text
<Store03-FW> system-view
[Store03-FW] interface GigabitEthernet0/0/1
[Store03-FW-GigabitEthernet0/0/1] tcp adjust-mss 1200
[Store03-FW-GigabitEthernet0/0/1] quit
```

**逐行解释**

> tcp adjust-mss 1200：把 TCP SYN 报文里的 MSS（最大报文段长度）改成 1200 字节。这样双方后续发送的 TCP 段都不会超过 1200 字节，加上 IPSec 封装后仍在 1500 以内，避免分片。在总部和门店两端都要配置，因为流量是双向的。 1200 是个经验值（1500 减去约 60~80 字节封装开销再留余量），可根据实测调整。改完重新打开 ERP 页面、上传大附件，ping -s 1500 -f 仍可能不通（ICMP 大包不受 MSS 影响），但 TCP 业务恢复正常—这才是我们真正要的效果。

#### 46.5.3 故障三：门店间不该互通却通了—安全策略范围过大

先看总部安全策略，找有没有"漏网"的放行规则：

```text
<HQ-FW> display security-policy rule all Rule Name Source Zone Dest Zone Source Address Action Hit branch_to_erp untrust trust 172.16.0.0/16 permit 892 store_to_store_temp untrust untrust 172.16.0.0/16 permit 37  # 可疑！ deny_all untrust untrust any deny 0
```

发现一条 store_to_store_temp 规则：源区域 untrust、目的区域 untrust、源地址 172.16.0.0/16、动作permit，且有 37 次命中—这就是门店互访的通道！再看 IPSec SA：

```text
<HQ-FW> display ipsec sa | include 172.16
```

```text
<HQ-FW> display acl 3000 acl number 3000
```

先把总部感兴趣流改回正确方向：

```text
<HQ-FW> system-view
[HQ-FW] acl number 3000
[HQ-FW-acl-adv-3000] undo rule 5
[HQ-FW-acl-adv-3000] rule 5 permit ip source 10.0.0.0 0.0.0.255 destination 172.16.0.0 0.0.255.255
[HQ-FW-acl-adv-3000] quit
```

再删除那条宽泛的放行规则，恢复默认拒绝：

```text
[HQ-FW] security-policy
[HQ-FW-policy-security] undo rule name store_to_store_temp
[HQ-FW-policy-security] rule name deny_store_to_store
[HQ-FW-policy-security-rule-deny_store_to_store] source-zone untrust
[HQ-FW-policy-security-rule-deny_store_to_store] destination-zone untrust
[HQ-FW-policy-security-rule-deny_store_to_store] source-address 172.16.0.0 255.255.0.0
[HQ-FW-policy-security-rule-deny_store_to_store] destination-address 172.16.0.0 255.255.0.0
[HQ-FW-policy-security-rule-deny_store_to_store] action deny
[HQ-FW-policy-security-rule-deny_store_to_store] quit
```

```text
<HQ-FW> reset ike sa
```

**逐行解释**

> undo rule 5 + 重建 rule 5：把总部感兴趣流改回"总部→门店"的正确方向，从源头不再为门店互访建隧道。 undo rule name store_to_store_temp：删除那条危险的宽泛 permit 规则。新建 deny_store_to_store 规则：显式拒绝 untrust→untrust 的门店互访流量，作为隔离需求的"铁门"。即使将来有人误配了感兴趣流，安全策略这一层也能挡住。 reset ike sa：清除已建立的门店间 SA，让错误隧道拆掉。改完从门店 02 ping 门店 03，应该不通；门店 ping ERP 依然正常。隔离需求恢复。

### 第47章 案例：医院网络融合与业务隔离

> 凌晨两点，一家三甲医院的信息科主任打来电话，语气里全是疲惫："医生那边投诉 HIS 开医嘱卡得像幻灯片，影像科调个 CT 片子要等半分钟，更要命的是昨天安全检查发现，病区休息区的访客 WiFi 居然能 ping 通病历服务器……我们 7×24 不能停网，你可得救救场。"这不是虚构的桥段，而是医院网络最真实的日常—业务要快、数据要安全、网络还不能断。

#### 47.3.1 核心交换机 CSS 堆叠配置

需要提醒的是：CSS 堆叠成员的物理端口编号会带上"槽位号"前缀，例如堆叠后 SW-C1 的 GE0/0/1 可能表示为 GE1/0/0/1，具体以设备实际显示为准。本书为便于阅读，统一用简化的接口名。

```text
<SW-C1> system-view
[SW-C1] sysname SW-C1
[SW-C1] set css id 1
[SW-C1] set css priority 200
[SW-C1] interface css-port 1/0/1
[SW-C1-css-port-1/0/1] port enable
[SW-C1-css-port-1/0/1] quit
[SW-C1] css enable
<SW-C2> system-view
[SW-C2] sysname SW-C2
[SW-C2] set css id 2
[SW-C2] set css priority 150
[SW-C2] interface css-port 1/0/1
[SW-C2-css-port-1/0/1] port enable
[SW-C2-css-port-1/0/1] quit
[SW-C2] css enable
```

```text
[SW-C1] vlan batch 10 11 20 30 40 99 100
[SW-C1] interface Vlanif10
[SW-C1-Vlanif10] ip address 10.1.10.1 255.255.255.0
[SW-C1-Vlanif10] quit
[SW-C1] interface Vlanif11
[SW-C1-Vlanif11] ip address 10.1.11.1 255.255.255.0
[SW-C1-Vlanif11] quit
[SW-C1] interface Vlanif20
[SW-C1-Vlanif20] ip address 10.1.20.1 255.255.255.0
[SW-C1-Vlanif20] quit
[SW-C1] interface Vlanif30
[SW-C1-Vlanif30] ip address 10.1.30.1 255.255.255.0
[SW-C1-Vlanif30] quit
[SW-C1] interface Vlanif100
[SW-C1-Vlanif100] ip address 10.1.100.1 255.255.255.0
[SW-C1-Vlanif100] quit
[SW-C1] interface Vlanif99
[SW-C1-Vlanif99] ip address 10.1.99.1 255.255.255.0
```

**逐行解释**

> system-view：从用户视图进入系统视图，尖括号&lt; &gt;变成方括号[ ]，标志着进入配置模式。这是所有配置的起点。 sysname SW-C1：给设备命名，方便在多台设备间切换时不迷路。 set css id 1：设置本机的 CSS 成员 ID 为 1。两台成员必须设置不同的 ID（这里是 1 和 2），否则堆叠无法建立。这就像给双胞胎起不同的名字。 set css priority 200：设置 CSS 优先级为 200，数值越大越优先成为主设备（Master）。我们把 SW-C1 设为主，SW-C2 设为备（150）。 interface css-port 1/0/1：进入 CSS 堆叠端口视图。堆叠端口是专门用于成员互联的物理口。 port enable：启用该 CSS 端口，让堆叠链路可以收发数据。 css enable：全局开启 CSS 功能并使能配置生效。这一步通常需要重启设备，重启后两台设备会自动协商、建立堆叠。 SW-C2 的配置与 SW-C1 对称，只是 ID 为 2、优先级为 150，成为备用设备。堆叠建立后，用 display css status 验证（见 47.4.1）。两台设备逻辑合一后，我们只需在其中一台 （主设备）上继续配置 VLAN 和网关。逐行拆解： vlan batch 10 11 20 30 40 99 100：一次性批量创建所有业务 VLAN，比逐个 vlan 命令高效得多。 interface Vlanif10：创建并进入 VLAN 10 的三层逻辑接口视图。VLANIF 是 VLAN 的"三层网关"，本网段主机的默认网关就指向它。 ip address 10.1.10.1 255.255.255.0：给 VLANIF10 配置 IP 地址，必须与规划表中的网关一致。其余 VLANIF 依此类推，分别配置 10.1.11.1（影像）、10.1.20.1（办公）、10.1.30.1（访客）、10.1.100.1（服务器）、10.1.99.1（管理）。这样，各 VLAN 内的主机就有了自己的网关。VLAN 10 的医生工作站要访问 VLAN 100 的 HIS 服务器，流量先到 VLANIF10，再由核心三层转发到 VLANIF100—这正是"网关"的字面含义，网络的"关口"。

#### 47.3.2 VRRP 网关冗余配置

配置思路：虽然 CSS 堆叠已经让两台核心"合二为一"，但工程上还要防一手"堆叠分裂"的极端情况—万一堆叠链路故障，两套设备各自为政，网关 IP 就会冲突。为此我们在关键业务 VLAN 上配置 VRRP （虚拟路由冗余协议），把网关 IP 设为虚拟 IP，由主备设备共同守护。正常时主设备响应，主设备故障时备设备秒级接管，终端毫无感知。

```text
[SW-C1] interface Vlanif10
[SW-C1-Vlanif10] vrrp vrid 1 virtual-ip 10.1.10.1
[SW-C1-Vlanif10] vrrp vrid 1 priority 120
[SW-C1-Vlanif10] vrrp vrid 1 preempt-mode timer delay 20
[SW-C1-Vlanif10] vrrp vrid 1 track interface GigabitEthernet1/0/0/24 reduced 30
[SW-C1-Vlanif10] quit
[SW-C1] interface Vlanif11
[SW-C1-Vlanif11] vrrp vrid 2 virtual-ip 10.1.11.1
[SW-C1-Vlanif11] vrrp vrid 2 priority 120
[SW-C1-Vlanif11] vrrp vrid 2 preempt-mode timer delay 20
```

**逐行解释**

> vrrp vrid 1 virtual-ip 10.1.10.1：在 VLANIF10 上创建 VRRP 备份组 1，虚拟 IP 为 10.1.10.1。终端把网关设为这个虚拟 IP，而不是某台设备的真实接口 IP。 vrrp vrid 1 priority 120：设置本机在备份组 1 中的优先级为 120（默认 100），数值越大越优先成为 Master。 SW-C1 配 120，SW-C2 保持默认 100，因此 SW-C1 是主、SW-C2 是备。 vrrp vrid 1 preempt-mode timer delay 20：开启抢占模式并延迟 20 秒。抢占的意思是"主设备恢复后重新夺回 Master 角色"，延迟 20 秒是为了等接口和路由稳定后再切换，避免刚恢复就抢占造成二次震荡。 vrrp vrid 1 track interface ... reduced 30：这是 VRRP 的联动跟踪功能。当上联接口 GigabitEthernet1/0/0/24 down 掉时，本机优先级自动降低 30（从 120 降到 90），低于备机的 100，于是备机立刻抢占成为 Master。这样即使本机还活着，但上联链路断了，也能及时让出网关，避免流量进了"黑洞" 。 VLANIF11（影像网）配置备份组 2，逻辑完全相同。其他业务 VLAN 可依此类推。

#### 47.3.3 MSTP 防环配置

配置思路：接入交换机双上联到两台核心，虽然 CSS 堆叠后两台核心逻辑是一台，但物理上仍存在两条上行路径。为了防止二层环路引发广播风暴，我们部署 MSTP（多实例生成树协议），并手工指定根桥。MSTP 相比传统 STP 的优势是支持"多实例"—可以把不同 VLAN 映射到不同实例，让不同业务走不同的最优路径，避免所有 VLAN 都挤在同一条链路上。

```text
[SW-C1] stp enable
[SW-C1] stp mode mstp
[SW-C1] stp region-configuration
[SW-C1-mst-region] region-name HOSPITAL
[SW-C1-mst-region] instance 1 vlan 10 11
[SW-C1-mst-region] instance 2 vlan 20 30 40
[SW-C1-mst-region] active region-configuration
[SW-C1] stp instance 1 root primary
[SW-C1] stp instance 2 root secondary
[SW-C2] stp instance 1 root secondary
[SW-C2] stp instance 2 root primary
```

**逐行解释**

> stp enable：全局开启生成树功能。华为交换机默认开启 STP，这里显式确认。 stp mode mstp：把生成树模式设为 MSTP，兼容 RSTP 且支持多实例。 stp region-configuration：进入 MST 域配置视图。同一个 MST 域内的交换机必须有相同的域名、VLAN 映射和修订级别，才能正确协同。 region-name HOSPITAL：设置 MST 域名为 HOSPITAL，全网核心和接入必须一致。 instance 1 vlan 10 11：把医疗业务网（VLAN 10）和影像网（VLAN 11）映射到实例 1。 instance 2 vlan 20 30 40：把办公、访客、员工无线映射到实例 2。 active region-configuration：激活配置。这一步千万别忘，配完不激活等于没配，是新手高频踩坑点。 stp instance 1 root primary：指定本核心为实例 1 的主根桥。医疗业务流量优先走 SW-C1。 stp instance 2 root secondary：本核心作为实例 2 的备根桥。 SW-C2 上反过来：实例 1 备根、实例 2 主根。这样业务网和办公网的根桥分开，两条上联链路都能被利用，实现"负载分担"—既防环又不浪费带宽。

#### 47.3.4 接入交换机配置：VLAN 划分、端口安全与 DHCP Snooping

配置思路：接入层是"最后一百米"，直接连接医生工作站、办公电脑和 AP。这里要做三件事：一是把端口划进正确的 VLAN（按业务不按楼层）；二是开启端口安全，防止私接路由器和私改 MAC；三是开启 DHCP Snooping，堵住非法 DHCP 服务器这个"隐形炸弹" 。

```text
<SW-A1> system-view
[SW-A1] sysname SW-A1
[SW-A1] vlan batch 10 11 20 30 40 99
[SW-A1] interface GigabitEthernet0/0/1
[SW-A1-GigabitEthernet0/0/1] port link-type access
[SW-A1-GigabitEthernet0/0/1] port default vlan 10
[SW-A1-GigabitEthernet0/0/1] quit
[SW-A1] interface GigabitEthernet0/0/2
[SW-A1-GigabitEthernet0/0/2] port link-type access
[SW-A1-GigabitEthernet0/0/2] port default vlan 20
[SW-A1-GigabitEthernet0/0/2] quit
[SW-A1] interface GigabitEthernet0/0/23
[SW-A1-GigabitEthernet0/0/23] port link-type trunk
[SW-A1-GigabitEthernet0/0/23] port trunk allow-pass vlan 10 11 20 30 40 99
[SW-A1-GigabitEthernet0/0/23] quit
[SW-A1] interface GigabitEthernet0/0/24
[SW-A1-GigabitEthernet0/0/24] port link-type trunk
[SW-A1-GigabitEthernet0/0/24] port trunk allow-pass vlan 10 11 20 30 40 99
```

```text
[SW-A1] interface GigabitEthernet0/0/1
[SW-A1-GigabitEthernet0/0/1] port-security enable
[SW-A1-GigabitEthernet0/0/1] port-security max-mac-num 2
[SW-A1-GigabitEthernet0/0/1] port-security protect-action restrict
[SW-A1-GigabitEthernet0/0/1] port-security mac-address sticky
[SW-A1-GigabitEthernet0/0/1] quit
[SW-A1] dhcp enable
[SW-A1] dhcp snooping enable
[SW-A1] interface GigabitEthernet0/0/23
[SW-A1-GigabitEthernet0/0/23] dhcp snooping trusted
[SW-A1] interface GigabitEthernet0/0/24
[SW-A1-GigabitEthernet0/0/24] dhcp snooping trusted
```

**逐行解释**

> vlan batch 10 11 20 30 40 99：批量创建接入层需要的 VLAN。注意接入交换机不需要创建 VLAN 100（服务器区在核心和防火墙侧）。 port link-type access：把连接终端的端口设为 Access 模式。这种口只属于一个 VLAN，专门接电脑、打印机这类"不懂标签"的终端。 port default vlan 10：把 GE0/0/1 划入 VLAN 10，插在这口上的工作站就属于医疗业务网。 port link-type trunk：上联口设为 Trunk 模式，能同时承载多个 VLAN 的帧并打 802.1Q 标签。 port trunk allow-pass vlan ...：必须手工放行所有业务 VLAN。Trunk 默认只放行 VLAN 1，这一步忘了配，是"全网静悄悄瘫痪"的头号元凶。两个上联口都要配，互为备份。接下来配置端口安全和 DHCP Snooping：逐行拆解： port-security enable：在接口上启用端口安全功能。 port-security max-mac-num 2：该端口最多学习 2 个 MAC 地址。医生工位常有一台工作站加一部 IP 电话，所以留 2 个；如果是纯电脑口可设为 1。超过就触发保护动作。 port-security protect-action restrict：违规时丢弃报文并上报告警，但不关闭端口。医院场景我们故意不用 shutdown—一旦员工换个电脑就断网，急诊电话打爆信息科；restrict 既能拦住异常又不会误伤业务。 port-security mac-address sticky：开启 sticky MAC，把首次学到的合法 MAC"粘"下来作为绑定，形成半自动绑定，省去手工逐条录入的麻烦。 dhcp enable、dhcp snooping enable：全局开启 DHCP 和 DHCP Snooping 功能。 dhcp snooping trusted：把两个上联口设为信任端口。只有信任端口转发的 DHCP 响应才被放行，其余端口默认非信任，非法 DHCP 服务器的响应直接丢弃。这就堵住了"有人私接路由器乱发地址"的漏洞。

#### 47.3.5 防火墙配置：安全区域、域间隔离与业务发布

先配置安全区域和接口 IP：

```text
<FW> system-view
[FW] sysname FW
[FW] firewall zone trust
[FW-zone-trust] add interface GigabitEthernet0/0/0
[FW-zone-trust] quit
[FW] firewall zone dmz
[FW-zone-dmz] add interface GigabitEthernet0/0/2
[FW-zone-dmz] quit
[FW] firewall zone guest
[FW-zone-guest] add interface GigabitEthernet0/0/3
[FW-zone-guest] quit
[FW] firewall zone untrust
[FW-zone-untrust] add interface GigabitEthernet0/0/1
[FW-zone-untrust] quit
[FW] interface GigabitEthernet0/0/0
[FW-GigabitEthernet0/0/0] ip address 10.1.99.2 255.255.255.0
[FW] interface GigabitEthernet0/0/2
[FW-GigabitEthernet0/0/2] ip address 10.1.100.254 255.255.255.0
[FW] interface GigabitEthernet0/0/3
[FW-GigabitEthernet0/0/3] ip address 10.1.30.254 255.255.255.0
[FW] interface GigabitEthernet0/0/1
[FW-GigabitEthernet0/0/1] ip address 202.1.1.2 255.255.255.0
```

```text
[FW] security-policy
[FW-policy-security] rule name med_to_dmz
[FW-policy-security-rule-med_to_dmz] source-zone trust
[FW-policy-security-rule-med_to_dmz] destination-zone dmz
[FW-policy-security-rule-med_to_dmz] source-address 10.1.10.0 255.255.255.0
[FW-policy-security-rule-med_to_dmz] source-address 10.1.11.0 255.255.255.0
[FW-policy-security-rule-med_to_dmz] destination-address 10.1.100.0 255.255.255.0
[FW-policy-security-rule-med_to_dmz] action permit
[FW-policy-security] rule name trust_to_untrust
[FW-policy-security-rule-trust_to_untrust] source-zone trust
[FW-policy-security-rule-trust_to_untrust] destination-zone untrust
[FW-policy-security-rule-trust_to_untrust] action permit
[FW-policy-security] rule name guest_to_untrust
[FW-policy-security-rule-guest_to_untrust] source-zone guest
[FW-policy-security-rule-guest_to_untrust] destination-zone untrust
[FW-policy-security-rule-guest_to_untrust] action permit
[FW-policy-security] rule name deny_guest_to_trust
[FW-policy-security-rule-deny_guest_to_trust] source-zone guest
[FW-policy-security-rule-deny_guest_to_trust] destination-zone trust
[FW-policy-security-rule-deny_guest_to_trust] action deny
[FW-policy-security] rule name deny_guest_to_dmz
[FW-policy-security-rule-deny_guest_to_dmz] source-zone guest
[FW-policy-security-rule-deny_guest_to_dmz] destination-zone dmz
[FW-policy-security-rule-deny_guest_to_dmz] action deny
```

```text
[FW] nat-policy
[FW-policy-nat] rule name nat_easyip
[FW-policy-nat-rule-nat_easyip] source-zone trust
[FW-policy-nat-rule-nat_easyip] destination-zone untrust
[FW-policy-nat-rule-nat_easyip] action source-nat easy-ip
[FW-policy-nat] rule name nat_guest
[FW-policy-nat-rule-nat_guest] source-zone guest
[FW-policy-nat-rule-nat_guest] destination-zone untrust
[FW-policy-nat-rule-nat_guest] action source-nat easy-ip
[FW] nat server HTTP_Server protocol tcp global 202.1.1.10 80 inside 10.1.100.10 80
```

**逐行解释**

> firewall zone trust：进入信任区视图。华为防火墙预定义 trust、untrust、dmz、local 四个区域，local 代表设备自身；guest 是我们按需求新建的区域。 add interface GigabitEthernet0/0/0：把接口加入区域。一个接口只能属于一个区域，这是防火墙分区的基本规则。四个区域分别加入了连接核心的 GE0/0/0（trust）、连接服务器的 GE0/0/2（dmz）、连接 AC 的 GE0/0/3（guest）、连接运营商的 GE0/0/1（untrust）。四个接口的 IP 按规划表配置：内网口 10.1.99.2、DMZ 口 10.1.100.254、访客口 10.1.30.254、外网口 202.1.1.2。然后配置核心的域间安全策略。这里体现了"严格隔离"的精髓：逐行拆解： security-policy：进入安全策略视图。华为 USG 防火墙遵循默认拒绝（default deny）原则：区域间流量默认全部丢弃，必须显式写策略放行。 rule name med_to_dmz：创建名为"医疗业务到服务器区"的策略。源区域 trust、目的区域 dmz，源地址限定为业务网和影像网两段（10.1.10.0/24、10.1.11.0/24），目的地址为服务器区，动作 permit。这条策略让医生能访问 HIS/PACS 服务器。 trust_to_untrust：允许内网访问外网，让办公和业务网能上网。 guest_to_untrust：允许访客访问外网—访客可以刷手机、查邮件，这是给家属的基本便利。 deny_guest_to_trust、deny_guest_to_dmz：这是隔离的关键两条！明确拒绝访客区访问内网区和服务器区。虽然默认拒绝已经能拦住，但显式写出 deny 策略有两个好处：一是意图清晰、便于审计；二是当将来有人误加了宽松的放行策略时，靠策略顺序（从上到下匹配）里的 deny 仍能兜住。这正是等保测评时检查"访客与内网隔离"的直接证据。策略匹配是"自上而下、首次命中即停止"，所以越具体的策略越要放前面，宽松策略放后面。如果把 trust_to_untrust 这种大范围 permit 放到了 deny 前面，隔离就会被"穿透"—这是防火墙配置最经典的坑之一。最后是 NAT 和 NAT Server，让内网共享上网、对外发布挂号服务：逐行拆解： nat-policy：进入 NAT 策略视图。内网和访客用的都是私网地址，私网地址不能在公网上路由，上网必须做源地址转换。 action source-nat easy-ip：用出接口的公网 IP 做转换，所有用户"伪装"成同一个公网 IP，靠不同端口号区分会话，这就是 NAPT（端口复用）。为访客单独写一条 NAT 策略，保证访客区流量也能正常上网。 nat server HTTP_Server protocol tcp global 202.1.1.10 80 inside 10.1.100.10 80：把公网地址 202.1.1.10 的 80 端口映射到内网服务器 10.1.100.10 的 80 端口，用于对外发布预约挂号服务。外网病人访问 http://202.1.1.10，实际到达 DMZ 区的服务器，而服务器真实地址对外隐藏。

#### 47.3.6 无线 AC 配置：员工与访客 SSID 隔离

先配置 AC 基础、SSID 模板和安全模板：

```text
<AC> system-view
[AC] sysname AC
[AC] vlan batch 30 40 99
[AC] interface Vlanif99
[AC-Vlanif99] ip address 10.1.99.2 255.255.255.0
[AC-Vlanif99] quit
[AC] capwap source interface Vlanif99
[AC] wlan
[AC-wlan-view] ssid-profile name ssid_staff
[AC-wlan-ssid-prof-ssid_staff] ssid HOSP-STAFF
[AC-wlan-ssid-prof-ssid_staff] quit
[AC-wlan-view] security-profile name sec_staff
[AC-wlan-sec-prof-sec_staff] security wpa2 psk pass-phrase Huawei@123 aes
[AC-wlan-sec-prof-sec_staff] quit
[AC-wlan-view] ssid-profile name ssid_guest
[AC-wlan-ssid-prof-ssid_guest] ssid HOSP-GUEST
[AC-wlan-ssid-prof-ssid_guest] quit
[AC-wlan-view] security-profile name sec_guest
[AC-wlan-sec-prof-sec_guest] security wpa2 psk pass-phrase Guest@123 aes
```

```text
[AC-wlan-view] vap-profile name vap_staff
[AC-wlan-vap-prof-vap_staff] ssid-profile ssid_staff
[AC-wlan-vap-prof-vap_staff] security-profile sec_staff
[AC-wlan-vap-prof-vap_staff] service-vlan vlan-id 40
[AC-wlan-vap-prof-vap_staff] user-isolate enable
[AC-wlan-vap-prof-vap_staff] quit
[AC-wlan-view] vap-profile name vap_guest
[AC-wlan-vap-prof-vap_guest] ssid-profile ssid_guest
[AC-wlan-vap-prof-vap_guest] security-profile sec_guest
[AC-wlan-vap-prof-vap_guest] service-vlan vlan-id 30
[AC-wlan-vap-prof-vap_guest] user-isolate enable
[AC-wlan-vap-prof-vap_guest] quit
[AC-wlan-view] ap auth-mode mac-auth
[AC-wlan-view] ap-id 0 ap-mac 00e0-fc12-3456
[AC-wlan-ap-0] ap-group default
[AC-wlan-view] ap-group name default
[AC-wlan-ap-group-default] vap-profile vap_staff wlan 1 radio 0
[AC-wlan-ap-group-default] vap-profile vap_guest wlan 2 radio 0
```

**逐行解释**

> vlan batch 30 40 99：创建访客、员工无线和管理 VLAN。 interface Vlanif99 配 IP 10.1.99.2：AC 的管理地址，与核心 VLANIF99（10.1.99.1）同网段。 capwap source interface Vlanif99：指定 CAPWAP（无线接入点控制与配置协议）的源接口。AP 通过 CAPWAP 隧道与 AC 通信，这条命令告诉 AP"到这个地址来找我" 。 wlan：进入 WLAN 视图，所有无线配置都在这里。 ssid-profile name ssid_staff：创建 SSID 模板，SSID 名为 HOSP-STAFF。SSID 就是手机 WiFi 列表里看到的名字。 security wpa2 psk pass-phrase Huawei@123 aes：安全模板配置，采用 WPA2-PSK（预共享密钥） 认证、AES 加密。这是目前最通用的加密方式，密码至少 8 位。访客 SSID 单独设一套密码，方便定期更换。然后创建 VAP 模板并绑定到 AP 射频：逐行拆解： vap-profile name vap_staff：创建 VAP（虚拟接入点）模板。VAP 是"一个 SSID 加一套参数"的组合，一个 AP 可以同时跑多个 VAP。 ssid-profile ssid_staff、security-profile sec_staff：引用前面定义的 SSID 模板和安全模板。 service-vlan vlan-id 40：业务 VLAN 指定为 40，员工无线终端拿到 10.1.40.0/24 的地址；访客 VAP 指定为 VLAN 30，拿到 10.1.30.0/24 的地址。两个 SSID 从 IP 层就分道扬镳。 user-isolate enable：开启用户隔离，同一 SSID 下的无线终端之间也不能互访。访客之间互相看不见，防止病区家属扫邻居的手机，这是医院和酒店场景的必备项。 ap auth-mode mac-auth：设置 AP 认证方式为 MAC 认证，只有登记过 MAC 的 AP 才能上线，防止有人私接 AP 。 ap-id 0 ap-mac 00e0-fc12-3456：把一台 AP 的 MAC 录入并分配 ID。生产环境要逐台录入。 vap-profile vap_staff wlan 1 radio 0：把员工 VAP 绑定到 AP 的 radio 0（2.4G 射频）的 wlan 1；访客 VAP 绑定到 wlan 2。一个射频上跑两个 SSID，终端各连各的。无线配置完成后，还有两项优化不能省。第一项是漫游优化：移动查房 PDA 在楼层间走动时，如果 AP 间切换不平滑，正在录入的病历可能因为断连而丢失。我们在 AC 上开启 802.11k/v/r 漫游协议（k 帮助终端发现周边 AP、v 辅助终端选择最佳 AP、r 加快切换认证），并把 WPA2 的密钥更新周期设为合理值，避免频繁重认证打断业务。第二项是访客网络安全加固：除了 user-isolate enable（同 SSID 用户隔离）和防火墙策略，还可开启 AP 的非法 AP 检测（WIDS），一旦发现有人私接路由器发射同名 SSID，AC 会告警并在网管上定位，防止"钓鱼 WiFi"诱骗病人家属输入信息。术语白话：SSID 就是手机 WiFi 列表里看到的网络名字；VAP 是"一个 SSID + 一套参数"的虚拟接入点；CAPWAP 是 AP 与 AC 之间的"专用对讲机协议"，AP 把射频收到的数据通过它送回 AC 统一处理。

#### 47.3.7 DHCP 服务器配置

配置思路：全院终端要自动获取地址。我们在核心（主设备）上配置 DHCP 服务器，为各业务 VLAN 建地址池，下发网关、DNS 。服务器区和管理 VLAN 用静态地址，不开 DHCP。

```text
[SW-C1] dhcp enable
[SW-C1] ip pool MED10
[SW-C1-ip-pool-MED10] network 10.1.10.0 mask 255.255.255.0
[SW-C1-ip-pool-MED10] gateway-list 10.1.10.1
[SW-C1-ip-pool-MED10] dns-list 114.114.114.114 8.8.8.8
[SW-C1-ip-pool-MED10] excluded-ip-address 10.1.10.1 10.1.10.9
[SW-C1-ip-pool-MED10] lease day 2
[SW-C1-ip-pool-MED10] quit
[SW-C1] interface Vlanif10
[SW-C1-Vlanif10] dhcp select global
```

**逐行解释**

> dhcp enable：全局开启 DHCP 功能，这是所有 DHCP 配置的总开关。 ip pool MED10：创建名为 MED10 的地址池。 network 10.1.10.0 mask 255.255.255.0：定义可分配网段。 gateway-list 10.1.10.1：下发默认网关，必须与 VLANIF10（也就是 VRRP 虚拟 IP）一致，否则终端出不了网段。 dns-list 114.114.114.114 8.8.8.8：下发 DNS 服务器地址。 excluded-ip-address 10.1.10.1 10.1.10.9：排除这段地址不参与分配，留给网关、打印机等静态用途。 lease day 2：租期 2 天。医院终端流动性大（移动查房设备），租期不宜太长。 dhcp select global：在 VLANIF10 接口启用全局地址池分配方式。其他 VLAN（11、20、30、40）照葫芦画瓢各建一个地址池即可。至此，逐台配置全部完成。下面进入验证环节—是骡子是马，拉出来遛遛。

#### 47.3.8 日志审计与网络管理配置

先配置 NTP（网络时间协议）统一授时。医院等保测评非常看重时钟一致性—如果防火墙和核心交换机的时间差了几分钟，出现安全事件时根本无法把两边的日志对齐。

```text
[SW-C1] ntp-service unicast-server 10.1.99.10
[SW-C1] ntp-service source-interface Vlanif99
[FW] ntp-service unicast-server 10.1.99.10
[AC] ntp-service unicast-server 10.1.99.10
```

```text
[SW-C1] snmp-agent
[SW-C1] snmp-agent sys-info version v3
[SW-C1] snmp-agent mib-view included HOSPITAL-VIEW iso
[SW-C1] snmp-agent group v3 HOSPITAL-GROUP privacy read-view HOSPITAL-VIEW
[SW-C1] snmp-agent usm-user v3 HOSPITAL-USER HOSPITAL-GROUP
[SW-C1] snmp-agent usm-user v3 HOSPITAL-USER authentication-mode sha cipher Huawei@123
[SW-C1] snmp-agent usm-user v3 HOSPITAL-USER privacy-mode aes128 cipher Huawei@456
[SW-C1] info-center loghost 10.1.99.20
```

**逐行解释**

> ntp-service unicast-server 10.1.99.10：指定 NTP 服务器地址为 10.1.99.10（我们架设在服务器区的一台时间服务器）。全网设备都向它对齐时间。 ntp-service source-interface Vlanif99：指定 NTP 报文的源接口为 Vlanif99，保证回包能正确返回。防火墙、AC 同样指向该 NTP 服务器。时间统一后，display logbuffer 里的时间戳才有比对价值。再配置 SNMPv3 网管。相比 SNMPv1/v2c 用明文团体字，SNMPv3 支持 Username-Security Model，提供认证和加密，避免网管口令被抓包窃取。逐行拆解： snmp-agent：启用 SNMP 代理功能。 snmp-agent sys-info version v3：只启用 SNMPv3 版本，禁用不安全的 v1/v2c 。 snmp-agent mib-view included HOSPITAL-VIEW iso：定义一个 MIB 视图，允许访问 iso 节点下的管理对象。 snmp-agent group v3 HOSPITAL-GROUP privacy read-view HOSPITAL-VIEW：创建 SNMPv3 组，安全级别为 privacy（既认证又加密），只读访问该视图。 snmp-agent usm-user v3 HOSPITAL-USER ...：创建用户 HOSPITAL-USER，并分别配置认证密码 （SHA 算法）和加密密码（AES128 算法）。两组密码不同，符合等保"身份鉴别"要求。 info-center loghost 10.1.99.20：把设备日志发送到日志服务器 10.1.99.20，实现日志集中留存。这样，全网设备的运行状态、接口告警、安全事件都会集中到网管平台和日志服务器，满足等保"集中管理、可审计"的要求。

#### 47.4.1 逐项验证命令与预期输出

第一层，验证 CSS 堆叠状态和 VRRP 网关：

```text
<SW-C1> display css status
<SW-C1> display vrrp
<SW-C1> display stp instance 1
```

第二层，验证防火墙会话与隔离策略是否生效：

```text
<FW> display security-policy rule all
<FW> display session table
<FW> display nat server
```

#### 47.4.2 端到端业务测试与隔离矩阵

验证命令准备好后，开始真实业务测试。我们从终端发起一系列访问，把结果填入隔离测试矩阵—这张表是"业务隔离"最直观的交付证据。

```text
<PC-MED> ping 10.1.100.10
<PC-MED> tracert 10.1.100.10
<PC-OFFICE> ping 10.1.10.50
<PC-GUEST> ping 10.1.10.50
<PC-GUEST> ping 10.1.100.10
<PC-GUEST> ping 114.114.114.114
```

#### 47.5.1 故障一：业务网与办公网串网—策略方向写反

排查步骤：第一步，在防火墙上查看相关安全策略的命中情况。我们怀疑有人为图省事加了一条大范围放行策略。

```text
<FW> display security-policy rule name office_to_med
<FW> display session table source-ip 10.1.20.0 255.255.255.0
```

根因分析：追查变更记录发现，前几天有工程师为了让"办公网访问业务网打印服务器"临时加了一条office_to_med permit 策略，本来只想放行单台打印服务器，结果 source-address/destination-address 写成了整个网段，而且方向理解反了—他把"允许业务网访问办公网"写成了"允许办公网访问业务网"。防火墙策略一旦放行，办公网就能长驱直入业务网。

```text
[FW] undo security-policy rule name office_to_med
[FW] security-policy
[FW-policy-security] rule name office_to_printer_only
[FW-policy-security-rule-office_to_printer_only] source-zone trust
[FW-policy-security-rule-office_to_printer_only] destination-zone trust
[FW-policy-security-rule-office_to_printer_only] source-address 10.1.20.0 255.255.255.0
[FW-policy-security-rule-office_to_printer_only] destination-address 10.1.10.200 32
[FW-policy-security-rule-office_to_printer_only] action permit
[FW-policy-security] rule name deny_office_to_med
[FW-policy-security-rule-deny_office_to_med] source-address 10.1.20.0 255.255.255.0
[FW-policy-security-rule-deny_office_to_med] destination-address 10.1.10.0 255.255.255.0
[FW-policy-security-rule-deny_office_to_med] action deny
```

#### 47.5.2 故障二：核心切换业务中断—VRRP 抢占与堆叠分裂

排查步骤：演练后查看 VRRP 状态和日志。

```text
<SW-C2> display vrrp
<SW-C2> display logbuffer | include VRRP
<SW-C1> display css status
```

根因分析：两个原因叠加。一是 VRRP 配置了 preempt-mode timer delay 20（抢占延迟 20 秒），这是为了防震荡，但在演练时直接拖慢了切换；二是堆叠分裂后，备机需要重新协商设备角色和转发表，增加了收敛时间。抢占延迟 20 秒在生产中本意是好的（等接口稳定），但对于 7×24 的医院显得太长。

```text
[SW-C1] interface Vlanif10
[SW-C1-Vlanif10] vrrp vrid 1 preempt-mode timer delay 5
[SW-C1-Vlanif10] vrrp vrid 1 track interface GigabitEthernet1/0/0/24 reduced 30
[SW-C1-Vlanif10] quit
[SW-C1] bfd
[SW-C1-bfd] quit
[SW-C1] interface Vlanif10
[SW-C1-Vlanif10] vrrp vrid 1 track bfd-session med_bfd reduced 30
```

#### 47.5.3 故障三：访客能访问内网—隔离策略遗漏

排查步骤：从访客终端 traceroute 到服务器，看他是怎么过去的。

```text
<PC-GUEST> tracert 10.1.100.20
<FW> display session table source-ip 10.1.30.0 255.255.255.0
<FW> display security-policy rule all
```

根因分析：这是隔离策略遗漏。之前配置过 deny_guest_to_dmz，但某次调整策略顺序时，工程师用 undo security-policy rule name 删除旧规则再重建，重建时漏掉了访客到 DMZ 的拒绝规则。而默认拒绝虽然理论上能拦住，但当时恰好有一条 guest_to_dmz_temp 的临时放行策略（为某次运维临时加的，忘了删） 在生效，两错叠加导致访客长驱直入。

```text
[FW] undo security-policy rule name guest_to_dmz_temp
[FW] security-policy
[FW-policy-security] rule name deny_guest_to_dmz
[FW-policy-security-rule-deny_guest_to_dmz] source-zone guest
[FW-policy-security-rule-deny_guest_to_dmz] destination-zone dmz
[FW-policy-security-rule-deny_guest_to_dmz] action deny
[FW-policy-security-rule-deny_guest_to_dmz] quit
[FW-policy-security] rule name deny_guest_to_trust
[FW-policy-security-rule-deny_guest_to_trust] source-zone guest
[FW-policy-security-rule-deny_guest_to_trust] destination-zone trust
[FW-policy-security-rule-deny_guest_to_trust] action deny
```

### 第48章 案例：酒店客房与访客网络

> 一家准五星级连锁酒店开业前三天，工程总监在电话里几乎是喊出来的："客房插上网线没反应，大堂 WiFi 连上了弹不出认证页，隔壁房间还能看到我们房间的共享文件夹—明天就要试营业，你说怎么办？"挂了电话，你脑子里大概会闪过一串问号：客房有线、公共区无线、办公区、访客认证，这些网络怎么在一个楼里和平共处？住客扫个码就能上网，计费系统还要对接，这活儿到底从哪下手？ 别急。

#### 48.5.2 详细拆解。

排查步骤：从 AC、认证服务器、终端 DNS 三个角度查。

```text
<AC> display web-auth-server hotel_portal
<AC> display portal-access-profile name portal_hotel
<AC> display current-configuration | include url
<SW-CORE> display ip pool name GUEST_WIRELESS | include dns-list
```

解决命令：修正服务器地址，补全 DNS，并放行探测流量。

```text
[AC] web-auth-server hotel_portal
[AC-web-auth-server-hotel_portal] undo server-ip
[AC-web-auth-server-hotel_portal] server-ip 10.2.100.10
[AC-web-auth-server-hotel_portal] url http://10.2.100.10:8080/portal
[SW-CORE] ip pool GUEST_WIRELESS
[SW-CORE-ip-pool-GUEST_WIRELESS] undo dns-list
[SW-CORE-ip-pool-GUEST_WIRELESS] dns-list 114.114.114.114 8.8.8.8 223.5.5.5
```

#### 48.3.1 核心交换机配置：VLAN 网关与 DHCP

配置思路：核心交换机是全网的"中枢"，先创建所有 VLAN 并配置 VLANIF 网关，再开启 DHCP 为客房、公共区、办公、员工无线分配地址，最后配一条默认路由指向出口路由器。

```text
<SW-CORE> system-view
[SW-CORE] sysname SW-CORE
[SW-CORE] vlan batch 10 20 30 40 99 100
[SW-CORE] interface Vlanif10
[SW-CORE-Vlanif10] ip address 10.2.10.1 255.255.255.0
[SW-CORE-Vlanif10] quit
[SW-CORE] interface Vlanif20
[SW-CORE-Vlanif20] ip address 10.2.20.1 255.255.255.0
[SW-CORE-Vlanif20] quit
[SW-CORE] interface Vlanif30
[SW-CORE-Vlanif30] ip address 10.2.30.1 255.255.255.0
[SW-CORE-Vlanif30] quit
[SW-CORE] interface Vlanif99
[SW-CORE-Vlanif99] ip address 10.2.99.1 255.255.255.0
[SW-CORE-Vlanif99] quit
[SW-CORE] interface Vlanif100
[SW-CORE-Vlanif100] ip address 10.2.100.1 255.255.255.0
```

```text
[SW-CORE] dhcp enable
[SW-CORE] ip pool GUEST_WIRED
[SW-CORE-ip-pool-GUEST_WIRED] network 10.2.10.0 mask 255.255.255.0
[SW-CORE-ip-pool-GUEST_WIRED] gateway-list 10.2.10.1
[SW-CORE-ip-pool-GUEST_WIRED] dns-list 114.114.114.114 8.8.8.8
[SW-CORE-ip-pool-GUEST_WIRED] excluded-ip-address 10.2.10.1 10.2.10.9
[SW-CORE-ip-pool-GUEST_WIRED] lease day 1
[SW-CORE-ip-pool-GUEST_WIRED] quit
[SW-CORE] interface Vlanif10
[SW-CORE-Vlanif10] dhcp select global
[SW-CORE] ip route-static 0.0.0.0 0.0.0.0 10.2.30.2
```

**逐行解释**

> system-view、sysname：进入系统视图并给设备命名。 vlan batch 10 20 30 40 99 100：批量创建客房、公共区、办公、员工无线、管理、服务器六个 VLAN。 interface Vlanif10 配 ip address 10.2.10.1：创建客房网的三层网关。客房有线终端把网关设为它，才能跨网段访问外网。其余 VLANIF 依此类推，地址与规划表一一对应。接着配置 DHCP 地址池和默认路由：逐行拆解： dhcp enable：全局开启 DHCP 功能。 ip pool GUEST_WIRED：创建客房有线地址池。 network 10.2.10.0 mask 255.255.255.0：定义可分配网段。 gateway-list 10.2.10.1：下发网关，必须与 VLANIF10 地址一致。 dns-list ...：下发 DNS 服务器，客人能解析网页域名。 excluded-ip-address 10.2.10.1 10.2.10.9：排除网关和保留地址。 lease day 1：租期 1 天。酒店客人流动快，租期短一些能让地址及时回收再利用。 dhcp select global：在 VLANIF10 上启用全局地址池分配。 ip route-static 0.0.0.0 0.0.0.0 10.2.30.2：默认路由指向出口路由器 AR 的内网口 （10.2.30.2），把所有去外网的流量交给出门。其他 VLAN（20、30、40）照葫芦画瓢各建地址池即可。管理 VLAN 99 和服务器 VLAN 100 用静态地址，不开 DHCP。

#### 48.3.2 楼层接入交换机配置：VLAN、端口隔离与 PoE

配置思路：接入层直接连接客房网口和 AP，是"隔离"的主战场。这里要做四件事：把端口划进正确VLAN、开启端口隔离让客房之间互不相见、开启 PoE 给 AP 供电、开启 DHCP Snooping 防非法 DHCP 。以三楼接入交换机 SW-F3 为例，GE0/0/1～GE0/0/24 接客房，GE0/0/23 接 AP， GE0/0/24 上联核心。

```text
<SW-F3> system-view
[SW-F3] sysname SW-F3
[SW-F3] vlan batch 10 20 30 40 99
[SW-F3] port-isolate group 1
[SW-F3] interface GigabitEthernet0/0/1
[SW-F3-GigabitEthernet0/0/1] port link-type access
[SW-F3-GigabitEthernet0/0/1] port default vlan 10
[SW-F3-GigabitEthernet0/0/1] port-isolate enable group 1
[SW-F3-GigabitEthernet0/0/1] quit
[SW-F3] interface GigabitEthernet0/0/23
[SW-F3-GigabitEthernet0/0/23] port link-type access
[SW-F3-GigabitEthernet0/0/23] port default vlan 20
[SW-F3-GigabitEthernet0/0/23] poe enable
[SW-F3-GigabitEthernet0/0/23] quit
[SW-F3] interface GigabitEthernet0/0/24
[SW-F3-GigabitEthernet0/0/24] port link-type trunk
[SW-F3-GigabitEthernet0/0/24] port trunk allow-pass vlan 10 20 30 40 99
```

```text
[SW-F3] dhcp enable
[SW-F3] dhcp snooping enable
[SW-F3] interface GigabitEthernet0/0/24
[SW-F3-GigabitEthernet0/0/24] dhcp snooping trusted
```

接入层还有一项容易被忽视的安全配置—端口安全。端口隔离解决"客人之间互不相见"，端口安全解决"客人不能私接设备搞破坏"。酒店客房的信息面板只对住客开放，有人会插上自己的小路由器，把酒店网络变成"二级路由"，造成地址混乱甚至环路。我们在客房端口上限制 MAC 地址数量，从源头堵住这类行为。

```text
[SW-F3] interface GigabitEthernet0/0/1
[SW-F3-GigabitEthernet0/0/1] port-security enable
[SW-F3-GigabitEthernet0/0/1] port-security max-mac-num 2
[SW-F3-GigabitEthernet0/0/1] port-security protect-action restrict
[SW-F3-GigabitEthernet0/0/1] port-security mac-address sticky
```

**逐行解释**

> vlan batch 10 20 30 40 99：创建本楼层的业务 VLAN。 port-isolate group 1：创建一个端口隔离组。这是实现"客房之间不能互访"的关键。 port link-type access、port default vlan 10：把客房端口设为 Access 模式并划入 VLAN 10。 port-isolate enable group 1：把客房端口加入隔离组。同一隔离组内的端口之间二层不通，但都能和隔离组外的上联口通信。这样 301 房间和 302 房间互相看不见，却都能上网—正好满足需求 H2。 poe enable：在连接 AP 的端口上开启 PoE 供电，一根网线同时传数据和供电，省去给 AP 单独拉电源的麻烦。 port trunk allow-pass vlan ...：上联口设为 Trunk 并放行所有 VLAN。最后是 DHCP Snooping，防止有人私接路由器乱发地址：逐行拆解： port-security enable：启用端口安全功能。 port-security max-mac-num 2：该端口最多学习 2 个 MAC 地址。考虑客人可能接一台电脑加一部 IP 电话，留 2 个余量；若只有一台设备可设为 1。 port-security protect-action restrict：违规时丢弃报文并上报告警，但不关闭端口。酒店绝不能用 shutdown—客人换台电脑就断网，前台会被投诉淹没；restrict 既拦住异常又保证业务连续。 port-security mac-address sticky：开启 sticky MAC，把首次学到的合法 MAC 自动"粘"下来作为绑定，省去逐条手工录入。

#### 48.3.3 出口路由器配置：NAT、带宽限制与路由联动

配置思路：出口路由器 AR 是酒店上网的"大门"，承担三项任务：用 NAT 让内网共享上网、用流量监管限制带宽、用路由保证回程流量正确。先配置接口 IP、NAT 和路由：

```text
<AR> system-view
[AR] sysname AR
[AR] interface GigabitEthernet0/0/0
[AR-GigabitEthernet0/0/0] ip address 10.2.30.2 255.255.255.0
[AR-GigabitEthernet0/0/0] quit
[AR] interface GigabitEthernet0/0/1
[AR-GigabitEthernet0/0/1] ip address 202.1.1.2 255.255.255.0
[AR-GigabitEthernet0/0/1] quit
[AR] acl number 3000
[AR-acl-adv-3000] rule permit ip source 10.2.0.0 0.0.255.255
[AR-acl-adv-3000] quit
[AR] nat address-group 1 202.1.1.10 202.1.1.20
[AR] interface GigabitEthernet0/0/1
[AR-GigabitEthernet0/0/1] nat outbound 3000 address-group 1
[AR-GigabitEthernet0/0/1] quit
[AR] ip route-static 0.0.0.0 0.0.0.0 202.1.1.1
[AR] ip route-static 10.2.0.0 255.255.0.0 10.2.30.1
```

```text
[AR] acl number 3001
[AR-acl-adv-3001] rule permit ip source 10.2.20.0 0.0.0.255
[AR-acl-adv-3001] quit
[AR] acl number 3002
[AR-acl-adv-3002] rule permit ip source 10.2.10.0 0.0.0.255
[AR-acl-adv-3002] quit
[AR] traffic classifier c_guestwifi
[AR-classifier-c_guestwifi] if-match acl 3001
[AR] traffic classifier c_guestwired
[AR-classifier-c_guestwired] if-match acl 3002
[AR] traffic behavior b_wifi
[AR-behavior-b_wifi] car cir 20480
[AR] traffic behavior b_wired
[AR-behavior-b_wired] car cir 40960
[AR] traffic policy p_limit
[AR-trafficpolicy-p_limit] classifier c_guestwifi behavior b_wifi
[AR-trafficpolicy-p_limit] classifier c_guestwired behavior b_wired
[AR] interface GigabitEthernet0/0/0
[AR-GigabitEthernet0/0/0] traffic-policy p_limit inbound
```

**逐行解释**

> interface GigabitEthernet0/0/0 配 ip address 10.2.30.2：内网口，连接核心交换机 （10.2.30.1）。 interface GigabitEthernet0/0/1 配 ip address 202.1.1.2：外网口，连接运营商，下一跳是 202.1.1.1。 acl number 3000：创建高级 ACL，允许源地址为 10.2.0.0/16 的流量—这是需要做 NAT 的内网范围。 nat address-group 1 202.1.1.10 202.1.1.20：定义一个公网地址池，共 11 个公网 IP。 nat outbound 3000 address-group 1：在外网口做源 NAT，匹配 ACL 3000 的流量用地址池里的公网 IP 转换。这就是 NAPT（端口复用）—几百个住客共享十几个公网 IP，靠端口号区分会话。 ip route-static 0.0.0.0 0.0.0.0 202.1.1.1：默认路由，去外网的流量走运营商。 ip route-static 10.2.0.0 255.255.0.0 10.2.30.1：回程路由，告诉路由器去内网各网段该怎么走。这条千万别漏，否则外网回包找不到路，全网"能出不能进" 。接下来配置带宽限制。我们用流量监管（CAR）对客网流量限速，防止个别住客滥用带宽：逐行拆解： acl number 3001/3002：分别匹配公共区无线网段（10.2.20.0/24）和客房有线网段 （10.2.10.0/24）。 traffic classifier c_guestwifi + if-match acl 3001：创建一个"流分类"，把符合 ACL 3001 的流量归类。 traffic behavior b_wifi + car cir 20480：创建一个"流行为"，car cir 20480 表示承诺信息速率为 20480 kbps（即 20 Mbps），超出部分直接丢弃。客房有线设为 40960 kbps（40 Mbps），因为商务客对带宽要求更高。 traffic policy p_limit：把"分类"和"行为"绑定成流策略—什么样的流、施以什么样的动作。 traffic-policy p_limit inbound：在内网口入方向应用策略。这样客网流量一进路由器就被限速，保护出口带宽。

#### 48.3.4 无线 AC 配置：SSID、Portal 认证与射频规划

配置思路：无线是酒店体验的门面。我们在 AC 上发布两个 SSID：HOTEL-GUEST（客用，走 Portal 认证）和 HOTEL-STAFF（员工用，WPA2 密码）。先配置基础信息和 SSID/安全模板：

```text
<AC> system-view
[AC] sysname AC
[AC] vlan batch 20 40 99
[AC] interface Vlanif99
[AC-Vlanif99] ip address 10.2.99.2 255.255.255.0
[AC-Vlanif99] quit
[AC] capwap source interface Vlanif99
[AC] wlan
[AC-wlan-view] ssid-profile name ssid_guest
[AC-wlan-ssid-prof-ssid_guest] ssid HOTEL-GUEST
[AC-wlan-ssid-prof-ssid_guest] quit
[AC-wlan-view] security-profile name sec_guest
[AC-wlan-sec-prof-sec_guest] security open
[AC-wlan-sec-prof-sec_guest] quit
[AC-wlan-view] ssid-profile name ssid_staff
[AC-wlan-ssid-prof-ssid_staff] ssid HOTEL-STAFF
[AC-wlan-ssid-prof-ssid_staff] quit
[AC-wlan-view] security-profile name sec_staff
[AC-wlan-sec-prof-sec_staff] security wpa2 psk pass-phrase Hotel@123 aes
```

```text
[AC] web-auth-server hotel_portal
[AC-web-auth-server-hotel_portal] server-ip 10.2.100.10
[AC-web-auth-server-hotel_portal] port 50200
[AC-web-auth-server-hotel_portal] shared-key cipher Portal@123
[AC-web-auth-server-hotel_portal] url http://10.2.100.10:8080/portal
[AC-web-auth-server-hotel_portal] quit
[AC] portal-access-profile name portal_hotel
[AC-portal-access-prof-portal_hotel] web-auth-server hotel_portal
[AC-portal-access-prof-portal_hotel] quit
[AC] authentication-profile name auth_hotel
[AC-authentication-profile-auth_hotel] portal-access-profile portal_hotel
[AC-authentication-profile-auth_hotel] access-domain hotel
```

```text
[AC-wlan-view] vap-profile name vap_guest
[AC-wlan-vap-prof-vap_guest] ssid-profile ssid_guest
[AC-wlan-vap-prof-vap_guest] security-profile sec_guest
[AC-wlan-vap-prof-vap_guest] service-vlan vlan-id 20
[AC-wlan-vap-prof-vap_guest] authentication-profile auth_hotel
[AC-wlan-vap-prof-vap_guest] quit
[AC-wlan-view] vap-profile name vap_staff
[AC-wlan-vap-prof-vap_staff] ssid-profile ssid_staff
[AC-wlan-vap-prof-vap_staff] security-profile sec_staff
[AC-wlan-vap-prof-vap_staff] service-vlan vlan-id 40
[AC-wlan-vap-prof-vap_staff] quit
[AC-wlan-view] ap auth-mode mac-auth
[AC-wlan-view] ap-id 0 ap-mac 00e0-fc34-5678
[AC-wlan-ap-0] ap-group default
[AC-wlan-view] ap-group name default
[AC-wlan-ap-group-default] vap-profile vap_guest wlan 1 radio 0
[AC-wlan-ap-group-default] vap-profile vap_staff wlan 2 radio 0
[AC-wlan-ap-group-default] quit
[AC-wlan-view] radio-2g-profile name radio2g
[AC-wlan-radio-2g-prof-radio2g] calibrate enable
```

**逐行解释**

> vlan batch 20 40 99：创建客用无线、员工无线、管理 VLAN。 interface Vlanif99 配 ip address 10.2.99.2：AC 的管理地址，与核心的 VLANIF99（10.2.99.1） 同网段。 capwap source interface Vlanif99：指定 CAPWAP 源接口，AP 通过它和 AC 建立隧道。 ssid HOTEL-GUEST：客用 SSID 的名字。 security open：客用 SSID 故意不设密码—客人连上后由 Portal 页面做认证，这是酒店的标准做法。如果设了密码，客人还得问前台要密码，体验大打折扣。 security wpa2 psk pass-phrase Hotel@123 aes：员工 SSID 用 WPA2-PSK + AES 加密，只有内部员工知道密码。接着配置 Portal 认证服务器和认证模板：逐行拆解： web-auth-server hotel_portal：创建一个 Web 认证服务器模板，名为 hotel_portal。 server-ip 10.2.100.10：指定 Portal 服务器地址（认证平台的 IP）。 port 50200：Portal 协议端口。AC 与 Portal 服务器通过这个端口通信。 shared-key cipher Portal@123：设置共享密钥，AC 和 Portal 服务器用同一把"钥匙"加密通信，防止被中间人伪造。 url http://10.2.100.10:8080/portal：认证页面的 URL。未认证用户访问网页时，AC 把请求重定向到这个地址，客人就看到了登录页。 portal-access-profile name portal_hotel：创建 Portal 接入模板，引用上面的 Web 认证服务器。 authentication-profile name auth_hotel：创建认证模板，把 Portal 接入模板和接入域（access domain hotel）绑定。接入域决定了用户认证时去查哪个 RADIUS 服务器。然后创建 VAP 模板并绑定 AP，同时做射频规划：逐行拆解： vap-profile name vap_guest：创建客用 VAP 模板，引用 SSID、安全模板，并指定业务 VLAN 为 20—客人拿到 10.2.20.0/24 的地址。 authentication-profile auth_hotel：关键一步，把 Portal 认证模板绑定到 VAP。这样连上 HOTEL GUEST 的终端会被强制进入 Portal 认证流程。 vap_staff：员工 VAP，业务 VLAN 40，不绑 Portal 认证，输密码直接上网。 ap auth-mode mac-auth、ap-id 0 ap-mac ...：AP 按 MAC 认证上线，防止私接 AP。 vap-profile vap_guest wlan 1 radio 0：把客用 VAP 绑定到 AP 的 2.4G 射频（radio 0）的 wlan 1；员工 VAP 绑定到 wlan 2。 radio-2g-profile name radio2g + calibrate enable：开启射频自动调优，让 AC 自动为各 AP 选择 1/6/11 信道并调整功率，减少相邻 AP 干扰。这就是需求 H7"无死角"的关键。无线配置里有几个和"体验"直接相关的细节，值得单独说明。为了让读者照着做就能复现，我们把无线侧的关键参数整理成一张配置速查表，涵盖 SSID、安全模板、业务 VLAN、认证方式和适用人群，配置时对照填写即可。

#### 48.3.5 认证计费平台对接：RADIUS 配置

配置思路：Portal 页面负责"收表"，真正的账号校验和计费由 RADIUS 服务器完成。我们在 AC 上配置RADIUS 模板和 AAA 方案，让认证请求能送到认证计费平台。

```text
[AC] radius-server template radius_hotel
[AC-radius-radius_hotel] radius-server authentication 10.2.100.10 1812
[AC-radius-radius_hotel] radius-server accounting 10.2.100.10 1813
[AC-radius-radius_hotel] radius-server shared-key cipher Radius@123
[AC-radius-radius_hotel] quit
[AC] aaa
[AC-aaa] authentication-scheme auth_hotel
[AC-aaa-authen-auth_hotel] authentication-mode radius
[AC-aaa] accounting-scheme acct_hotel
[AC-aaa-accounting-acct_hotel] accounting-mode radius
[AC-aaa] domain hotel
[AC-aaa-domain-hotel] authentication-scheme auth_hotel
[AC-aaa-domain-hotel] accounting-scheme acct_hotel
[AC-aaa-domain-hotel] radius-server radius_hotel
```

**逐行解释**

> radius-server template radius_hotel：创建 RADIUS 服务器模板。 radius-server authentication 10.2.100.10 1812：指定认证服务器地址和端口 1812（RADIUS 认证标准端口）。 radius-server accounting 10.2.100.10 1813：指定计费服务器地址和端口 1813（RADIUS 计费标准端口）。认证和计费可以同一台服务器、不同端口。 radius-server shared-key cipher Radius@123：共享密钥，必须与认证服务器侧配置一致，否则认证报文无法通过校验。 authentication-scheme auth_hotel + authentication-mode radius：创建认证方案，指定用 RADIUS 做认证。 accounting-scheme acct_hotel + accounting-mode radius：创建计费方案，指定用 RADIUS 记账。 domain hotel：创建名为 hotel 的接入域，把认证方案、计费方案、RADIUS 模板都绑定进去。这个域名正是前面 authentication-profile 里 access-domain hotel 引用的—两边对上，认证流程才能走通。认证平台除了"放行/不放行"，还有两项高级能力值得了解，它们让酒店网络从"能用"升级到"好用"。第一项是按用户下发带宽。前面在出口路由器上用 CAR 做的是"网段整体限速"，粒度较粗。更精细的做法是：在 RADIUS 服务器上为不同会员等级配置不同的带宽属性（例如普通会员 10 Mbps、金卡会员 30 Mbps），认证通过时由服务器把属性下发给 AC，AC 针对该终端执行限速。这样"付费会员更快"就有了技术支撑，运营方也能推出提速套餐。这套机制依赖 RADIUS 的标准属性字段，各厂商设备兼容性良好。第二项是无线无缝漫游。客人在大堂喝咖啡、去餐厅吃饭、回房间路上，手机会在多个 AP 之间切换。如果切换不流畅，正在进行微信语音会中断。我们在 AC 上开启 802.11k/v/r 漫游协议：k 帮助终端提前发现周边 AP，v 辅助终端挑选信号最好的 AP，r 加快切换时的认证过程，让漫游尽量无感。这与 48.3.4 的 calibrate enable 自动调优配合，共同保证"满住无死角"的需求 H7。至于为什么全网用静态路由而不是 OSPF 这类动态协议，理由和第47章医院项目类似：酒店拓扑固定，就一条出口，静态路由足够且好排障；OSPF 虽是链路状态协议、收敛快，但要维护邻居和区域，对只有 1 名 IT 的酒店是负担；RIP 这种距离矢量协议收敛慢、有环路风险，早已不适合现代网络。一句话：够用就好，把复杂留给必要的时候。

#### 48.4.1 逐项验证命令与预期输出

第一层，验证 AP 上线状态和终端关联情况：

```text
<AC> display ap all
<AC> display station ssid HOTEL-GUEST
<AC> display ap online-fail-record
```

第二层，验证认证服务器和 NAT/限速是否生效：

```text
<AC> display web-auth-server hotel_portal
<AC> display aaa online-fail-record
<AR> display nat session
<AR> display traffic policy statistics interface GigabitEthernet0/0/0 inbound
```

#### 48.4.2 端到端业务测试

```text
<PC-ROOM> ping 10.2.10.1
<PC-ROOM> ping 10.2.30.10
<PC-ROOM> ping 114.114.114.114
<STA-GUEST> 关联 HOTEL-GUEST，访问 http://www.baidu.com
<STA-GUEST> Portal 页面提交手机号认证
<STA-GUEST> 认证后访问视频网站测速
```

#### 48.5.1 故障一：AP 上线但终端拿不到 IP—业务 VLAN 与 DHCP 问题

排查步骤：先确认终端是否关联成功、地址池是否还有地址，再查 VLAN 和 Trunk。

```text
<AC> display station ssid HOTEL-GUEST
<SW-CORE> display ip pool name GUEST_WIRELESS
<SW-F3> display vlan 20
<SW-F3> display current-configuration interface GigabitEthernet0/0/24
```

解决命令：在上联 Trunk 补放行 VLAN 20。

```text
[SW-F3] interface GigabitEthernet0/0/24
[SW-F3-GigabitEthernet0/0/24] port trunk allow-pass vlan 20
```

#### 48.5.3 故障三：客房之间能互访—端口隔离没配

现象：试营业当晚，有客人投诉"能 ping 通隔壁房间的 IP，还在网络邻居里看到了对方的共享文件夹"。这是严重的安全和隐私问题，必须立刻处理。

```text
<SW-F3> display port-isolate group 1
<SW-F3> display current-configuration interface GigabitEthernet0/0/2
<SW-F3> display mac-address | include Vlanif10
```

解决命令：给遗漏的端口补配隔离，并全院排查。

```text
[SW-F3] interface GigabitEthernet0/0/2
[SW-F3-GigabitEthernet0/0/2] port-isolate enable group 1
[SW-F3-GigabitEthernet0/0/2] quit
```

#### 48.5.5 故障预防：防环、冗余与面向未来的演进

本项目的楼层接入交换机采用单上联，天然没有环路。但酒店方在验收时提出"将来要不要做双上联冗余"，答案是：可以做，而且要同时上 MSTP 和 Eth-Trunk。下面给出升级后的配置思路，供你将来改造时参考：

```text
[SW-CORE] stp enable
[SW-CORE] stp mode mstp
[SW-CORE] stp instance 0 root primary
[SW-F3] stp enable
[SW-F3] stp mode mstp
[SW-CORE] interface Eth-Trunk 1
[SW-CORE-Eth-Trunk-1] mode lacp-static
[SW-CORE-Eth-Trunk-1] port link-type trunk
[SW-CORE-Eth-Trunk-1] port trunk allow-pass vlan 10 20 30 40 99
[SW-CORE] interface GigabitEthernet0/0/5
[SW-CORE-GigabitEthernet0/0/5] eth-trunk 1
```

**逐行解释**

> stp enable、stp mode mstp：开启 MSTP（多实例生成树），兼容 RSTP 且支持按 VLAN 负载分担。 stp instance 0 root primary：手工把核心指定为主根桥，避免根桥被随机选举到某台楼层交换机上，导致流量绕远路。 interface Eth-Trunk 1 + mode lacp-static：创建链路聚合组并采用静态 LACP 模式。把两条千兆物理链路绑成一条逻辑链路，带宽翻倍且互为备份。 eth-trunk 1：把物理口加入聚合组。加入后，这个物理口不能再单独配 IP 或 VLAN。提醒：Eth-Trunk 是按"流"做负载均衡的（按源/目的 MAC 或 IP 哈希），同一个 TCP 会话始终走同一条成员链路，不会乱序。所以单线程测速可能跑不满聚合总带宽，别误以为聚合没生效。最后说一句面向未来的演进。当前全网是 IPv4 单栈，但 IPv6 的部署已是大势所趋—IPv6 采用 128 位地址，彻底解决了 IPv4 地址耗尽问题，还内置了 IPsec 支持。我们在核心交换机和出口路由器上预留了 IPv6 的接口配置位，地址段也做了规划，将来酒店要做 IPv6 双栈改造时，不必推倒重来。做规划就像写文章留白，现在多留一格，将来少拆一次墙。

### 第49章 案例：智能工厂冗余环网

> 凌晨两点十七分，你的手机响了。电话那头是某汽车零部件工厂的厂长，声音里带着火气："生产线停了！PLC 和上位机全断，车间主任说网又断了，这已经是这个月第三次！你们上次说做了冗余，怎么还断？"你一边穿衣服一边问："断的时候，是不是有人在车间里挪了台设备、碰了根网线？"电话那头愣了一下："你怎么知道……下午确实有个电工拔了交换机上的光纤重新插。"你笑了："那问题就找到了，不是网络不行，是环网的自愈没真正生效。

#### 49.3.1 核心交换机 SW-CORE-A 的完整配置

配置思路：核心交换机承担四件事—创建全厂 VLAN、配置 Eth-Trunk 与核心互联、作为各 VLAN 的三层网关（VLANIF）、作为 ERPS 环网的上联节点并参与 OSPF。它不直接跑 ERPS 环协议（那是环网节点的事），但需要把 VLAN 和 Trunk 准备好，让环网的流量能进来。我们先配置基础 VLAN 和先看基础部分：创建 VLAN、Eth-Trunk、核心互联。

```text
<Huawei> system-view
[Huawei] sysname SW-CORE-A
[SW-CORE-A] vlan batch 10 20 30 40 100 200
[SW-CORE-A] interface Eth-Trunk 1
[SW-CORE-A-Eth-Trunk1] mode lacp-static
[SW-CORE-A-Eth-Trunk1] port link-type trunk
[SW-CORE-A-Eth-Trunk1] port trunk allow-pass vlan 10 20 30 40 200
[SW-CORE-A-Eth-Trunk1] quit
[SW-CORE-A] interface GigabitEthernet0/0/1
[SW-CORE-A-GigabitEthernet0/0/1] eth-trunk 1
[SW-CORE-A] interface GigabitEthernet0/0/2
[SW-CORE-A-GigabitEthernet0/0/2] eth-trunk 1
[SW-CORE-A] interface GigabitEthernet0/0/23
[SW-CORE-A-GigabitEthernet0/0/23] port link-type trunk
[SW-CORE-A-GigabitEthernet0/0/23] port trunk allow-pass vlan 10 20 30 40 100 200
[SW-CORE-A-GigabitEthernet0/0/23] quit
```

接下来配置三层网关 VLANIF、VRRP 和 DHCP。核心采用双机，网关用 VRRP 虚拟 IP .1 提供不间断服务（VRRP 原理见第22章）。这里 SW-CORE-A 作为 VRRP 主设备，优先级 120。

```text
[SW-CORE-A] interface Vlanif10
[SW-CORE-A-Vlanif10] ip address 10.20.10.2 255.255.255.0
[SW-CORE-A-Vlanif10] vrrp vrid 1 virtual-ip 10.20.10.1
[SW-CORE-A-Vlanif10] vrrp vrid 1 priority 120
[SW-CORE-A-Vlanif10] vrrp vrid 1 preempt-mode timer delay 20
[SW-CORE-A-Vlanif10] vrrp vrid 1 track interface GigabitEthernet0/0/23 reduced 30
[SW-CORE-A-Vlanif10] dhcp select global
[SW-CORE-A-Vlanif10] quit
[SW-CORE-A] interface Vlanif20
[SW-CORE-A-Vlanif20] ip address 10.20.20.2 255.255.255.0
[SW-CORE-A-Vlanif20] vrrp vrid 2 virtual-ip 10.20.20.1
[SW-CORE-A-Vlanif20] vrrp vrid 2 priority 120
[SW-CORE-A-Vlanif20] vrrp vrid 2 track interface GigabitEthernet0/0/23 reduced 30
[SW-CORE-A-Vlanif20] quit
[SW-CORE-A] interface Vlanif30
[SW-CORE-A-Vlanif30] ip address 10.20.30.2 255.255.255.0
[SW-CORE-A-Vlanif30] vrrp vrid 3 virtual-ip 10.20.30.1
[SW-CORE-A-Vlanif30] vrrp vrid 3 priority 120
[SW-CORE-A-Vlanif30] quit
[SW-CORE-A] interface Vlanif200
[SW-CORE-A-Vlanif200] ip address 10.20.200.2 255.255.255.0
[SW-CORE-A-Vlanif200] quit
```

```text
[SW-CORE-A] dhcp enable
[SW-CORE-A] ip pool POOL10
[SW-CORE-A-ip-pool-POOL10] network 10.20.10.0 mask 255.255.255.0
[SW-CORE-A-ip-pool-POOL10] gateway-list 10.20.10.1
[SW-CORE-A-ip-pool-POOL10] dns-list 114.114.114.114
[SW-CORE-A-ip-pool-POOL10] excluded-ip-address 10.20.10.1 10.20.10.9
[SW-CORE-A-ip-pool-POOL10] lease day 8
[SW-CORE-A-ip-pool-POOL10] quit
[SW-CORE-A] ip pool POOL30
[SW-CORE-A-ip-pool-POOL30] network 10.20.30.0 mask 255.255.255.0
[SW-CORE-A-ip-pool-POOL30] gateway-list 10.20.30.1
[SW-CORE-A-ip-pool-POOL30] dns-list 114.114.114.114
[SW-CORE-A-ip-pool-POOL30] excluded-ip-address 10.20.30.1 10.20.30.9
[SW-CORE-A-ip-pool-POOL30] quit
[SW-CORE-A] ospf 1 router-id 1.1.1.1
[SW-CORE-A-ospf-1] area 0
[SW-CORE-A-ospf-1-area-0.0.0.0] network 10.20.200.0 0.0.0.255
[SW-CORE-A-ospf-1-area-0.0.0.0] network 10.20.10.0 0.0.0.255
[SW-CORE-A-ospf-1-area-0.0.0.0] network 10.20.20.0 0.0.0.255
[SW-CORE-A-ospf-1-area-0.0.0.0] network 10.20.30.0 0.0.0.255
[SW-CORE-A-ospf-1-area-0.0.0.0] quit
[SW-CORE-A-ospf-1] ip route-static 0.0.0.0 0.0.0.0 10.20.200.254
```

**逐行解释**

> ip address 10.20.10.2 ...：VLANIF10 的实地址用 .2，虚拟网关 .1 由 VRRP 提供。终端的网关指向 .1，当主设备故障时备设备接管 .1，终端无感知。 vrrp vrid 1 virtual-ip 10.20.10.1：创建 VRRP 备份组 1，虚拟 IP 为 10.20.10.1。VRRP 把多台设备"伪装"成一个虚拟路由器。 vrrp vrid 1 priority 120：把本机优先级设为 120（默认 100），确保它成为 Master。优先级高的设备"抢"到虚拟 IP 的所有权。 vrrp vrid 1 preempt-mode timer delay 20：开启抢占，延迟 20 秒。延迟抢占是为了避免主设备刚恢复时链路还没稳定就急着抢回Master，造成二次抖动。 vrrp vrid 1 track interface GigabitEthernet0/0/23 reduced 30：联动上联口。一旦上联口 down，优先级自动降低 30（从 120 降到 90，低于备机的 100），触发备机接管。这是 VRRP 与链路状态联动的关键，避免"主设备活着但上联断了"的尴尬。 dhcp select global：在 VLANIF10 上启用全局地址池分配方式（地址池在后面配置）。再配置 DHCP 地址池和 OSPF 动态路由。OSPF 让核心、环网节点、防火墙之间自动交换路由（OSPF 原理见第11章）。可能有读者会问，为什么不用更简单的 RIP？RIP（路由信息协议，RFC 1058） 是距离矢量协议，靠跳数选路、每 30 秒广播一次整张路由表，收敛慢且跳数上限只有 15，在有几条冗余路径的环网环境里很容易选出次优路径甚至产生环路。OSPF 基于链路状态和 SPF 算法，能看到完整拓扑、收敛快、支持区域划分，是这种多节点网络的正确选择。逐行拆解： dhcp enable：全局开启 DHCP 功能总开关。 ip pool POOL10：创建生产网地址池，分配范围通过 network 定义，excluded-ip-address 排除网关和静态保留段。 gateway-list 10.20.10.1：下发虚拟网关地址（注意是 VRRP 的 .1，不是实地址 .2），终端才能在主备切换后继续通信。 ospf 1 router-id 1.1.1.1：启动 OSPF 进程 1，手工指定 Router ID 为 1.1.1.1（建议用 Loopback 地址）。 area 0 + network ... 0.0.0.255：把各网段宣告进骨干区域 Area 0。注意用反掩码 0.0.0.255 而不是子网掩码。这是 OSPF 配置最容易写反的地方。 ip route-static 0.0.0.0 0.0.0.0 10.20.200.254：在 OSPF 进程下配的默认路由指向防火墙。这里用 ip route-static 在 OSPF 视图里配置，等价于在系统视图配置，下一跳是防火墙内网口。

#### 49.3.2 环网节点交换机 SW-R1 的 ERPS 配置

先在 SW-R1 上配置基础 VLAN、MST 域和端口。ERPS 要求先通过 MST 域定义"保护实例"和 VLAN 的映射关系，控制 VLAN 100 不加入任何实例。

```text
<Huawei> system-view
[Huawei] sysname SW-R1
[SW-R1] vlan batch 10 20 30 40 100 200
[SW-R1] stp region-configuration
[SW-R1-mst-region] region-name FactoryRing
[SW-R1-mst-region] instance 1 vlan 10 20 30 40 200
[SW-R1-mst-region] active region-configuration
[SW-R1-mst-region] quit
[SW-R1] interface GigabitEthernet0/0/1
[SW-R1-GigabitEthernet0/0/1] port link-type trunk
[SW-R1-GigabitEthernet0/0/1] port trunk allow-pass vlan 10 20 30 40 100 200
[SW-R1-GigabitEthernet0/0/1] quit
[SW-R1] interface GigabitEthernet0/0/3
[SW-R1-GigabitEthernet0/0/3] port link-type trunk
[SW-R1-GigabitEthernet0/0/3] port trunk allow-pass vlan 10 20 30 40 100 200
[SW-R1-GigabitEthernet0/0/3] stp disable
[SW-R1-GigabitEthernet0/0/3] quit
[SW-R1] interface GigabitEthernet0/0/4
[SW-R1-GigabitEthernet0/0/4] port link-type trunk
[SW-R1-GigabitEthernet0/0/4] port trunk allow-pass vlan 10 20 30 40 100 200
[SW-R1-GigabitEthernet0/0/4] stp disable
[SW-R1-GigabitEthernet0/0/4] quit
```

```text
[SW-R1] erps ring 1
[SW-R1-erps-ring1] control-vlan 100
[SW-R1-erps-ring1] protected-instance 1
[SW-R1-erps-ring1] add-port GigabitEthernet0/0/3
[SW-R1-erps-ring1] add-port GigabitEthernet0/0/4
[SW-R1-erps-ring1] rpl owner port GigabitEthernet0/0/4
[SW-R1-erps-ring1] version v2
[SW-R1-erps-ring1] quit
```

```text
[SW-R2] stp region-configuration
[SW-R2-mst-region] region-name FactoryRing
[SW-R2-mst-region] instance 1 vlan 10 20 30 40 200
[SW-R2-mst-region] active region-configuration
[SW-R2-mst-region] quit
[SW-R2] erps ring 1
[SW-R2-erps-ring1] control-vlan 100
[SW-R2-erps-ring1] protected-instance 1
[SW-R2-erps-ring1] add-port GigabitEthernet0/0/3
[SW-R2-erps-ring1] add-port GigabitEthernet0/0/4
[SW-R2-erps-ring1] version v2
```

**逐行解释**

> stp region-configuration + region-name FactoryRing：进入 MST 域视图并命名。四台环网节点的域名必须完全一致，否则 MST 域不一致，ERPS 保护实例无法正确识别。 instance 1 vlan 10 20 30 40 200：把业务 VLAN 映射到保护实例 1。ERPS 保护的是"实例"，不是直接保护 VLAN。控制 VLAN 100 故意不写入任何实例—这是 ERPS 的关键规则，控制 VLAN 必须独立于保护实例。 active region-configuration：激活 MST 域配置，不执行这一步前面的映射不生效。 port trunk allow-pass vlan ... 100 ...：环网端口放行控制 VLAN 100，因为 ERPS 协议报文要在环上传递。 stp disable：在 ERPS 环口上关闭 STP。这一步至关重要—ERPS 自己负责阻塞和放行，如果 STP 也在跑，两套协议会打架，端口状态混乱。环口只听 ERPS 的指挥。现在创建 ERPS 环、加入端口，并在 SW-R1 上指定 RPL Owner。逐行拆解： erps ring 1：创建 ERPS 环实例，环 ID 为 1。四台节点必须用相同的环 ID。 control-vlan 100：指定控制 VLAN 为 100。ERPS 协议报文（如 NR - No Request、RPL Blocked 等）都在这个 VLAN 里传递，环上所有节点的控制 VLAN 必须一致。 protected-instance 1：指定保护实例为 1，对应前面 MST 域里的 instance 1 vlan 10 20 30 40 200。这样 ERPS 就知道要保护哪些 VLAN 的流量。 add-port GigabitEthernet0/0/3 / add-port GigabitEthernet0/0/4：把两个环口加入 ERPS 环。一个 ERPS 节点通常有两个环口（东西向各一个）。 rpl owner port GigabitEthernet0/0/4：声明本机是 RPL Owner，并把 GE0/0/4 指定为 RPL 阻塞端口。正常状态下，这个端口被 ERPS 逻辑阻塞，环被"断开"成一条链，避免环路。这是整个环网最核心的一条命令。 version v2：使用 ERPSv2 版本（G.8032v2），支持多实例和更丰富的保护场景。四台节点版本必须一致。其余三台节点（SW-R2、SW-R3、SW-R4）的配置和 SW-R1 几乎一样，唯一区别是不配 rpl owner port，它们是普通节点（在 ERPS 术语里叫普通环节点）。SW-R2 因为要上联核心 SW-CORE-B，多一个 GE0/0/1 上联口配置。SW-R2 的关键命令块如下：逐行拆解：SW-R2 作为普通节点，只配置 MST 域和 ERPS 环的基本参数（控制 VLAN、保护实例、环口、版本），没有 rpl owner 命令—RPL Owner 全场只有 SW-R1 一个。这个"唯一 Owner"的设计，是 ERPS 能正确阻塞和恢复的前提。如果配了两个 Owner，环网会陷入"到底谁阻塞"的混乱，是自愈失败的常见根因（后面故障一会详述）。

#### 49.3.3 出口防火墙 FW 的配置

```text
[FW] security-policy
[FW-policy-security] rule name trust_to_untrust
[FW-policy-security-rule-trust_to_untrust] source-zone trust
[FW-policy-security-rule-trust_to_untrust] destination-zone untrust
[FW-policy-security-rule-trust_to_untrust] source-address 10.20.0.0 255.255.0.0
[FW-policy-security-rule-trust_to_untrust] action permit
[FW-policy-security-rule-trust_to_untrust] quit
[FW-policy-security] rule name trust_to_dmz
[FW-policy-security-rule-trust_to_dmz] source-zone trust
[FW-policy-security-rule-trust_to_dmz] destination-zone dmz
[FW-policy-security-rule-trust_to_dmz] source-address 10.20.10.0 255.255.255.0
[FW-policy-security-rule-trust_to_dmz] destination-address 10.20.50.10 32
[FW-policy-security-rule-trust_to_dmz] service http
[FW-policy-security-rule-trust_to_dmz] action permit
[FW-policy-security-rule-trust_to_dmz] quit
[FW] nat-policy
[FW-policy-nat] rule name nat_easyip
[FW-policy-nat-rule-nat_easyip] source-zone trust
[FW-policy-nat-rule-nat_easyip] destination-zone untrust
[FW-policy-nat-rule-nat_easyip] source-address 10.20.0.0 255.255.0.0
[FW-policy-nat-rule-nat_easyip] action source-nat easy-ip
```

**逐行解释**

> firewall zone trust / untrust / dmz：华为防火墙预定义四个安全区域，trust（信任）、untrust （非信任）、dmz（隔离区）、local（设备自身）。接口必须加入区域才能转发流量。 add interface GigabitEthernet0/0/0：把内网口加入 trust 区。GE0/0/0 连接核心交换机，IP 是 10.20.200.254，对应核心默认路由的下一跳。 GE0/0/1 是外网口（202.1.10.2），加入 untrust 区；GE0/0/2 是 DMZ 口（10.20.50.254），放数据采集服务器。再配置安全策略和 NAT。默认拒绝是防火墙的铁律，必须显式放行。逐行拆解： rule name trust_to_untrust：创建安全策略，允许内网（trust）访问外网（untrust）。源地址 10.20.0.0/16 覆盖全厂网段，动作 permit。这是全厂能上网的关键。 rule name trust_to_dmz：只允许生产网（10.20.10.0/24）的主机访问 DMZ 采集服务器的 HTTP 服务，且目的精确到单台主机 10.20.50.10。这就是最小权限原则—只开必要的门。办公网访问 DMZ 不在这条策略里，因此被默认拒绝。 nat-policy + action source-nat easy-ip：源 NAT 采用 Easy-IP，直接用外网口 202.1.10.2 做转换。全厂几百台设备共享一个公网 IP，靠端口号区分会话（NAPT）。

#### 49.3.4 工业交换机的端口隔离与 QoS

先在接入 PLC 的端口上配置端口隔离。端口隔离是同一 VLAN 内的二层隔离，隔离组内的端口互相不通，但都能和上联口通信。

```text
[SW-R2] vlan batch 10 20
[SW-R2] interface GigabitEthernet0/0/10
[SW-R2-GigabitEthernet0/0/10] port link-type access
[SW-R2-GigabitEthernet0/0/10] port default vlan 20
[SW-R2-GigabitEthernet0/0/10] port-isolate enable group 1
[SW-R2-GigabitEthernet0/0/10] quit
[SW-R2] interface GigabitEthernet0/0/11
[SW-R2-GigabitEthernet0/0/11] port link-type access
[SW-R2-GigabitEthernet0/0/11] port default vlan 20
[SW-R2-GigabitEthernet0/0/11] port-isolate enable group 1
```

```text
[SW-R2] acl number 3001
[SW-R2-acl-adv-3001] rule permit ip source 10.20.20.0 0.0.0.255 destination 10.20.10.0 0.0.0.255
[SW-R2-acl-adv-3001] quit
[SW-R2] traffic classifier CLC_PLC
[SW-R2-classifier-CLC_PLC] if-match acl 3001
[SW-R2-classifier-CLC_PLC] quit
[SW-R2] traffic behavior BEH_PLC
[SW-R2-behavior-BEH_PLC] remark 8021p 5
[SW-R2-behavior-BEH_PLC] quit
[SW-R2] traffic policy POL_PLC
[SW-R2-trafficpolicy-POL_PLC] classifier CLC_PLC behavior BEH_PLC
[SW-R2-trafficpolicy-POL_PLC] quit
[SW-R2] interface GigabitEthernet0/0/10
[SW-R2-GigabitEthernet0/0/10] traffic-policy POL_PLC inbound
[SW-R2-GigabitEthernet0/0/10] quit
[SW-R2] interface GigabitEthernet0/0/3
[SW-R2-GigabitEthernet0/0/3] qos trust 8021p
```

**逐行解释**

> port link-type access + port default vlan 20：把 GE0/0/10、GE0/0/11 设为 Access 口并划入 VLAN 20（设备网），接入两台 PLC。 port-isolate enable group 1：把端口加入隔离组 1。同一隔离组内的端口之间二层不通—两台 PLC 不能直接互访，它们只能通过上联口和上位机通信。这样即使某台 PLC 被入侵，也无法横向攻击同网其他 PLC。接下来配置 QoS。思路是：用 ACL 识别 PLC 的关键流量（比如目的端口是某控制端口），打上高优先级标记，并在出方向按优先级队列调度，确保拥塞时关键流量优先发送。逐行拆解： acl number 3001 + rule permit ip source 10.20.20.0 ... destination 10.20.10.0 ...：高级 ACL 匹配从设备网（PLC）到生产网（上位机）的流量，这正是需要保障的关键控制流。 traffic classifier CLC_PLC：定义流分类，用 if-match acl 3001 匹配上述 ACL。 traffic behavior BEH_PLC + remark 8021p 5：定义流行为，把匹配流量的 802.1p 优先级标记为 5 （较高优先级，取值范围 0-7，越大越优先）。802.1p 是 VLAN 标签里的 3 位优先级字段，交换机据此排队。 traffic policy POL_PLC：把流分类和流行为绑定成流策略。这是华为 QoS 的"三段式"配置：分类 （classifier）→ 行为（behavior）→ 策略（policy）。 traffic-policy POL_PLC inbound：在 PLC 接入端口的入方向应用策略，流量一进来就被打标。 qos trust 8021p：在环网端口上信任 802.1p 标记，交换机根据标记把流量放入对应优先级队列调度。这样 PLC 流量在环网里始终优先转发。

#### 49.3.5 备核心交换机 SW-CORE-B 的关键差异配置

先配置备核心的 Eth-Trunk、上联 Trunk 和 VLANIF/VRRP。

```text
<Huawei> system-view
[Huawei] sysname SW-CORE-B
[SW-CORE-B] vlan batch 10 20 30 40 100 200
[SW-CORE-B] interface Eth-Trunk 1
[SW-CORE-B-Eth-Trunk1] mode lacp-static
[SW-CORE-B-Eth-Trunk1] port link-type trunk
[SW-CORE-B-Eth-Trunk1] port trunk allow-pass vlan 10 20 30 40 200
[SW-CORE-B-Eth-Trunk1] quit
[SW-CORE-B] interface GigabitEthernet0/0/1
[SW-CORE-B-GigabitEthernet0/0/1] eth-trunk 1
[SW-CORE-B] interface GigabitEthernet0/0/2
[SW-CORE-B-GigabitEthernet0/0/2] eth-trunk 1
[SW-CORE-B] interface GigabitEthernet0/0/23
[SW-CORE-B-GigabitEthernet0/0/23] port link-type trunk
[SW-CORE-B-GigabitEthernet0/0/23] port trunk allow-pass vlan 10 20 30 40 100 200
[SW-CORE-B-GigabitEthernet0/0/23] quit
[SW-CORE-B] interface Vlanif10
[SW-CORE-B-Vlanif10] ip address 10.20.10.3 255.255.255.0
[SW-CORE-B-Vlanif10] vrrp vrid 1 virtual-ip 10.20.10.1
[SW-CORE-B-Vlanif10] quit
[SW-CORE-B] interface Vlanif20
[SW-CORE-B-Vlanif20] ip address 10.20.20.3 255.255.255.0
[SW-CORE-B-Vlanif20] vrrp vrid 2 virtual-ip 10.20.20.1
[SW-CORE-B-Vlanif20] quit
[SW-CORE-B] interface Vlanif200
[SW-CORE-B-Vlanif200] ip address 10.20.200.3 255.255.255.0
[SW-CORE-B-Vlanif200] quit
```

```text
[SW-CORE-B] ospf 1 router-id 2.2.2.2
[SW-CORE-B-ospf-1] area 0
[SW-CORE-B-ospf-1-area-0.0.0.0] network 10.20.200.0 0.0.0.255
[SW-CORE-B-ospf-1-area-0.0.0.0] network 10.20.10.0 0.0.0.255
[SW-CORE-B-ospf-1-area-0.0.0.0] network 10.20.20.0 0.0.0.255
[SW-CORE-B-ospf-1-area-0.0.0.0] quit
[SW-CORE-B-ospf-1] ip route-static 0.0.0.0 0.0.0.0 10.20.200.254 preference 100
```

**逐行解释**

> sysname SW-CORE-B 与相同的 vlan batch：备核心的 VLAN 必须与主核心完全一致，否则 VRRP 切换后某些 VLAN 在备机上不存在，业务照样中断。 ip address 10.20.10.3：备核心用 .3 作为实地址（主核心用 .2），两台设备的实地址不同，但虚拟地址都是 .1。终端网关指向 .1，永远不感知是哪台设备在真正转发。 vrrp vrid 1 virtual-ip 10.20.10.1：备机加入同一个 VRRP 备份组 1，虚拟 IP 和主机相同。注意备机没有配 priority 120，因此保持默认优先级 100，低于主机的 120，正常时它是 Backup。 GE0/0/23 上联 SW-R2（而非 SW-R1），放行同样的 VLAN。这样环网的两个上联分别落到两台核心，任何一台核心或任何一条上联故障，另一条路径都能顶上。再配置 OSPF，让备核心也参与动态路由。注意 router-id 必须和主核心不同，否则两台设备"身份证号"一样，OSPF 邻居建立会失败。逐行拆解： router-id 2.2.2.2：与主核心的 1.1.1.1 区分开。Router ID 是 OSPF 区域内的唯一标识，全网不能重复。 network ... 0.0.0.255：宣告同样的网段进 Area 0。两台核心宣告一致，OSPF 才能互相学到对方连接的网段，形成等价或备份路径。 ip route-static 0.0.0.0 0.0.0.0 ... preference 100：备核心的默认路由优先级设成 100（比主核心的默认 60 大），这样它成为"浮动默认路由"—平时不用，主核心的默认路由失效时才浮上来接管。

#### 49.4.1 环网状态的逐项验证

先在 RPL Owner（SW-R1）上查看 ERPS 环的整体状态。这是判断环网是否健康的第一命令。

```text
<SW-R1> display erps Ring 1
```

再到普通节点 SW-R2 上核对：

```text
<SW-R2> display erps Ring 1
```

如果现场是老设备跑的 RRPP，用下面命令验证（语法与 ERPS 不同）：

```text
<SW-R1> display rrpp
<SW-R1> display rrpp topology RRPP Domain 1
```

#### 49.4.2 VLAN 与网关的验证

环网健康后，验证二层 VLAN 和三层网关是否正确。

```text
<SW-R1> display vlan The total number of vlans is: 6 VLAN ID Status Ports 10 enable GE0/0/1, GE0/0/3, GE0/0/4 20 enable GE0/0/1, GE0/0/3, GE0/0/4 100 enable GE0/0/1, GE0/0/3, GE0/0/4
<SW-CORE-A> display ip interface brief Interface IP Address Status
<SW-CORE-A> display vrrp Vlanif10 |
```

> 参考输出：`Vlanif10 10.20.10.2 up/up Vlanif20 10.20.20.2 up/up Vlanif30 10.20.30.2 up/up Vlanif200 10.20.200.2 up/up`

> 参考输出：`Virtual IP 10.20.10.1 | State Master | Priority 120 Vlanif20 | Virtual IP 10.20.20.1 | State Master | Priority 120`

#### 49.4.3 断链自愈时间测试：重头戏来了

还有一个细节容易被忽略：恢复光纤后不要立刻判定测试结束。ERPS 有一个 Wait-to-Restore（等待恢复）定时器，默认几分钟，目的是防止链路反复抖动导致环网来回切换。所以插回光纤后，RPL 端口不会马上重新阻塞，而是等定时器到期才回到 Idle 状态。这是刻意设计的"滞后"，不是故障。新手看到插回线后状态还是 Protection，往往以为配置错了又去改，反而把好端端的环网改坏。

```text
<工业PC> ping -t 10.20.10.1 正在 Ping 10.20.10.1 具有 32 字节的数据: 来自 10.20.10.1 的回复: 字节=32 时间=2ms TTL=64 来自 10.20.10.1 的回复: 字节=32 时间=2ms TTL=64 请求超时。 请求超时。 来自 10.20.10.1 的回复: 字节=32 时间=3ms TTL=64 来自 10.20.10.1 的回复: 字节=32 时间=2ms TTL=64
```

判断标准：拔纤瞬间出现 1~3 个请求超时（对应 50ms 内的切换），随后立即恢复。如果丢包超过 10 个（约 2 秒以上），说明自愈没生效或者跑的不是 ERPS 而是慢速的 STP。切换完成后，在 Owner 上查看状态变化：

```text
<SW-R1> display erps Ring 1
```

#### 49.5.1 故障一：环网不能自愈—两条 RPL Owner 惹的祸

排查步骤：第一步，查所有节点的 ERPS 状态，看谁声称自己是 Owner。

```text
<SW-R1> display erps | include RPL Owner RPL Owner : Yes
<SW-R2> display erps | include RPL Owner RPL Owner : Yes
```

解决：在 SW-R2 上删除 RPL Owner 配置，只保留 SW-R1 为唯一 Owner。

```text
[SW-R2] erps ring 1
[SW-R2-erps-ring1] undo rpl owner port
[SW-R2-erps-ring1] quit
<SW-R2> display erps | include RPL Owner RPL Owner : No
```

#### 49.5.2 故障二：断链后广播风暴—阻塞端口没生效

排查步骤：先查 ERPS 环状态，看 RPL 端口是否还在阻塞。

```text
<SW-R1> display erps Ring 1
```

继续排查为什么 RPL 口没阻塞：

```text
<SW-R1> display current-configuration | include erps erps ring 1
```

解决：恢复 RPL Owner 配置。

```text
[SW-R1] erps ring 1
[SW-R1-erps-ring1] rpl owner port GigabitEthernet0/0/4
[SW-R1-erps-ring1] quit
<SW-R1> display erps | include RPL State RPL State : Blocked
```

#### 49.5.3 故障三：PLC 通信中断—QoS 与 VLAN 的双重失误

排查步骤：从近到远排查。先查端口和 VLAN：

```text
<SW-R2> display interface GigabitEthernet0/0/10 GigabitEthernet0/0/10
```

> 参考输出：`current state: UP`

```text
<SW-R2> display traffic-policy applied-record Policy POL_PLC applied on GigabitEthernet0/0/10 inbound
<SW-R2> display port-isolate group 1 Port-isolate group 1: GigabitEthernet0/0/10, GigabitEthernet0/0/11
```

```text
[SW-R2] acl number 3001
[SW-R2-acl-adv-3001] rule permit ip source 10.20.20.50 0 destination 10.20.10.0 0.0.0.255
[SW-R2-acl-adv-3001] quit
<SW-R2> display acl 3001
```

### 第50章 案例：大型企业全网综合项目

> 周一早上八点半，你刚坐下，集团 CIO 的电话就来了："小同志，咱们下半年要搬新园区，总部两个园区加数据中心要统一组网，五百多号人、两个分支、双运营商出口、无线全覆盖、还得过等保测评—你能不能拿个总方案出来？"你看着桌上摊开的前四十九章笔记，忽然意识到：这不再是某一个技术点的考题，而是一次完整的"毕业设计"。

#### 50.3.1 核心交换机 SW-CORE 的完整配置

接下来配置 Eth-Trunk、VLANIF 和 OSPF。堆叠完成后，所有配置都在逻辑核心 SW-CORE 上完成一次，两台物理机自动同步。

```text
[SW-CORE] vlan batch 100 101 40 41 90
[SW-CORE] interface Eth-Trunk 1
[SW-CORE-Eth-Trunk1] mode lacp-static
[SW-CORE-Eth-Trunk1] port link-type trunk
[SW-CORE-Eth-Trunk1] port trunk allow-pass vlan 10 11 12 20 21 30 31 90 100
[SW-CORE-Eth-Trunk1] quit
[SW-CORE] interface Eth-Trunk 2
[SW-CORE-Eth-Trunk2] mode lacp-static
[SW-CORE-Eth-Trunk2] port link-type trunk
[SW-CORE-Eth-Trunk2] port trunk allow-pass vlan 10 11 12 20 21 30 31 90 100
[SW-CORE-Eth-Trunk2] quit
[SW-CORE] interface XGigabitEthernet0/0/1
[SW-CORE-XGigabitEthernet0/0/1] eth-trunk 1
[SW-CORE] interface XGigabitEthernet0/0/2
[SW-CORE-XGigabitEthernet0/0/2] eth-trunk 1
[SW-CORE] interface XGigabitEthernet0/0/3
[SW-CORE-XGigabitEthernet0/0/3] eth-trunk 2
[SW-CORE] interface Vlanif100
[SW-CORE-Vlanif100] ip address 172.16.100.1 255.255.255.0
[SW-CORE-Vlanif100] quit
[SW-CORE] interface Vlanif101
[SW-CORE-Vlanif101] ip address 172.16.101.1 255.255.255.0
[SW-CORE-Vlanif101] quit
[SW-CORE] interface Vlanif40
[SW-CORE-Vlanif40] ip address 172.16.40.1 255.255.255.0
[SW-CORE-Vlanif40] quit
[SW-CORE] interface Vlanif41
[SW-CORE-Vlanif41] ip address 172.16.41.1 255.255.255.0
```

```text
[SW-CORE] ospf 1 router-id 1.1.1.1
[SW-CORE-ospf-1] area 0
[SW-CORE-ospf-1-area-0.0.0.0] network 172.16.100.0 0.0.0.255
[SW-CORE-ospf-1-area-0.0.0.0] network 172.16.101.0 0.0.0.255
[SW-CORE-ospf-1-area-0.0.0.0] network 172.16.40.0 0.0.0.255
[SW-CORE-ospf-1-area-0.0.0.0] network 172.16.41.0 0.0.0.255
[SW-CORE-ospf-1-area-0.0.0.0] quit
[SW-CORE-ospf-1] default-route-advertise
[SW-CORE-ospf-1] quit
[SW-CORE] ip route-static 0.0.0.0 0.0.0.0 172.16.101.254
[SW-CORE] ip route-static 172.16.200.0 255.255.255.0 172.16.101.254
[SW-CORE] ip route-static 172.16.201.0 255.255.255.0 172.16.101.254
```

**逐行解释**

> sysname SW-CORE：两台成员机起同一个名字，堆叠成功后对外只显示一个设备名。这是 CSS 的惯例，便于管理。 set css mode css：设置堆叠模式为 CSS（集群交换系统）。华为高端交换机支持 CSS 和 iStack 两种堆叠，S7700 用 CSS 。 set css id 1：本机成员 ID 设为 1。两台成员的 ID 必须不同（另一台设为 2），否则堆叠冲突。 set css priority 150：优先级 150，让本机成为 CSS 主设备。优先级高的成员机承担控制平面。 interface css-port 1/1 + port interface ... enable：把 GE0/0/1 和 GE0/0/2 配置为 CSS 堆叠成员口。两台机之间用这两条物理链路互联，形成堆叠平面。堆叠口不能跑业务。 css enable：使能 CSS 功能，设备重启后生效。重启完成后用 display css status 确认两台都进入 Master/Backup 状态。逐行拆解： vlan batch 100 101 40 41 90：创建核心需要的 VLAN。注意这里没有创建业务 VLAN 10/11/12/20 等，因为那些网关在汇聚层，业务 VLAN 只需在 Trunk 上"透传"，核心不需要为它们建 VLANIF。不过华为设备上 Trunk 放行未创建的 VLAN 通常仍可透传，但为了规范，实际工程中也会把业务 VLAN 一并创建。 Eth-Trunk 1 / Eth-Trunk 2 + mode lacp-static：分别下联汇聚 A 和汇聚 B，采用静态 LACP 模式与对端协商。万兆口 XGE0/0/1~2 加入 Eth-Trunk 1，XGE0/0/3 加入 Eth-Trunk 2。 port trunk allow-pass vlan ... 100：放行业务 VLAN 和管理 VLAN 90、互联 VLAN 100。核心到汇聚的 Trunk 要承载所有园区业务 VLAN。 interface Vlanif100 + ip address 172.16.100.1：核心-汇聚互联的三层地址。汇聚 A/B 的互联地址分别是 .2 和 .3，OSPF 邻居就建立在这个网段上。 interface Vlanif101 + ip address 172.16.101.1：核心-防火墙互联地址，防火墙内网口用 172.16.101.254。 Vlanif40 / Vlanif41：服务器区和 DMZ 区的网关放在核心，因为服务器集中连接在数据中心，网关放核心转发路径最短。最后配置 OSPF 骨干区域和默认路由。核心作为 ABR 和 ASBR，一方面连接各区域，一方面把防火墙的默认路由引入 OSPF 域。逐行拆解： ospf 1 router-id 1.1.1.1：启动 OSPF 进程，Router ID 手工指定为 1.1.1.1 。 area 0 + 四条 network：把核心互联、防火墙互联、服务器区、DMZ 区宣告进骨干区域。注意反掩码 0.0.0.255。 default-route-advertise：核心把自己路由表中的默认路由通过 OSPF 通告给全网其他路由器。这样汇聚和接入设备不用各自配默认路由，跟着 OSPF 学就行。 ip route-static 0.0.0.0 0.0.0.0 172.16.101.254：核心到防火墙的默认路由，下一跳是 FW1 内网口。后两条静态路由：指向两个分支网段，下一跳也是防火墙（VPN 在防火墙上终结），让核心知道去分支的流量要交给防火墙。

#### 50.3.2 汇聚交换机 SW-AGG-A 的完整配置

先配置 Eth-Trunk 和 MSTP。MSTP 域 HyNet 里定义两个实例：实例 1 承载 VLAN 10/11/12（A 园区办公），实例 2 承载 VLAN 20/21（B 园区研发）。SW-AGG-A 是实例 1 的主根、实例 2 的备根，SW-AGG-B 反过来，实现负载分担。

```text
<Huawei> system-view
[Huawei] sysname SW-AGG-A
[SW-AGG-A] vlan batch 10 11 12 20 21 30 31 90 100
[SW-AGG-A] stp region-configuration
[SW-AGG-A-mst-region] region-name HyNet
[SW-AGG-A-mst-region] instance 1 vlan 10 11 12 30
[SW-AGG-A-mst-region] instance 2 vlan 20 21 31
[SW-AGG-A-mst-region] active region-configuration
[SW-AGG-A-mst-region] quit
[SW-AGG-A] stp instance 1 root primary
[SW-AGG-A] stp instance 2 root secondary
[SW-AGG-A] interface Eth-Trunk 1
[SW-AGG-A-Eth-Trunk1] mode lacp-static
[SW-AGG-A-Eth-Trunk1] port link-type trunk
[SW-AGG-A-Eth-Trunk1] port trunk allow-pass vlan 10 11 12 20 21 30 31 90 100
[SW-AGG-A-Eth-Trunk1] quit
[SW-AGG-A] interface XGigabitEthernet0/0/1
[SW-AGG-A-XGigabitEthernet0/0/1] eth-trunk 1
```

```text
[SW-AGG-A] interface Vlanif10
[SW-AGG-A-Vlanif10] ip address 172.16.10.2 255.255.255.0
[SW-AGG-A-Vlanif10] vrrp vrid 10 virtual-ip 172.16.10.1
[SW-AGG-A-Vlanif10] vrrp vrid 10 priority 120
[SW-AGG-A-Vlanif10] vrrp vrid 10 preempt-mode timer delay 20
[SW-AGG-A-Vlanif10] vrrp vrid 10 track interface Eth-Trunk 1 reduced 30
[SW-AGG-A-Vlanif10] dhcp select global
[SW-AGG-A-Vlanif10] quit
[SW-AGG-A] interface Vlanif20
[SW-AGG-A-Vlanif20] ip address 172.16.20.2 255.255.255.0
[SW-AGG-A-Vlanif20] vrrp vrid 20 virtual-ip 172.16.20.1
[SW-AGG-A-Vlanif20] vrrp vrid 20 priority 100
[SW-AGG-A-Vlanif20] dhcp select global
[SW-AGG-A-Vlanif20] quit
[SW-AGG-A] interface Vlanif100
[SW-AGG-A-Vlanif100] ip address 172.16.100.2 255.255.255.0
```

```text
[SW-AGG-A] dhcp enable
[SW-AGG-A] ip pool VLAN10
[SW-AGG-A-ip-pool-VLAN10] network 172.16.10.0 mask 255.255.255.0
[SW-AGG-A-ip-pool-VLAN10] gateway-list 172.16.10.1
[SW-AGG-A-ip-pool-VLAN10] dns-list 114.114.114.114 223.5.5.5
[SW-AGG-A-ip-pool-VLAN10] excluded-ip-address 172.16.10.1 172.16.10.9
[SW-AGG-A-ip-pool-VLAN10] lease day 8
[SW-AGG-A-ip-pool-VLAN10] quit
[SW-AGG-A] ip pool VLAN20
[SW-AGG-A-ip-pool-VLAN20] network 172.16.20.0 mask 255.255.255.0
[SW-AGG-A-ip-pool-VLAN20] gateway-list 172.16.20.1
[SW-AGG-A-ip-pool-VLAN20] dns-list 114.114.114.114
[SW-AGG-A-ip-pool-VLAN20] excluded-ip-address 172.16.20.1 172.16.20.9
[SW-AGG-A-ip-pool-VLAN20] quit
```

```text
[SW-AGG-A] ospf 1 router-id 3.3.3.3
[SW-AGG-A-ospf-1] area 0
[SW-AGG-A-ospf-1-area-0.0.0.0] network 172.16.100.0 0.0.0.255
[SW-AGG-A-ospf-1-area-0.0.0.0] quit
[SW-AGG-A-ospf-1] area 10
[SW-AGG-A-ospf-1-area-0.0.0.10] network 172.16.10.0 0.0.0.255
[SW-AGG-A-ospf-1-area-0.0.0.10] network 172.16.11.0 0.0.0.255
[SW-AGG-A-ospf-1-area-0.0.0.10] network 172.16.12.0 0.0.0.255
[SW-AGG-A-ospf-1-area-0.0.0.10] network 172.16.30.0 0.0.0.255
[SW-AGG-A-ospf-1-area-0.0.0.10] network 172.16.31.0 0.0.0.255
[SW-AGG-A-ospf-1-area-0.0.0.10] network 172.16.90.0 0.0.0.255
[SW-AGG-A-ospf-1-area-0.0.0.10] quit
```

**逐行解释**

> stp region-configuration + region-name HyNet：进入 MST 域视图并命名。两台汇聚和所有接入交换机的域名、实例-VLAN 映射必须完全一致，否则 MST 域不成立，MSTP 无法正常工作。 instance 1 vlan 10 11 12 30 / instance 2 vlan 20 21 31：把 VLAN 分成两个实例。MSTP 的价值就在这里—不同实例可以有不同的根桥，从而实现"办公流量走汇聚 A、研发流量走汇聚 B"的负载分担，而不是所有 VLAN 都挤在一条上行链路上。 active region-configuration：激活配置，不执行不生效。 stp instance 1 root primary：本机是实例 1 的主根桥，VLAN 10/11/12/30 的流量优先走本机上行。root primary 本质是把桥优先级设成 4096（最优）。 stp instance 2 root secondary：本机是实例 2 的备根桥，主根是 SW-AGG-B。当 B 故障时，本机顶上。 Eth-Trunk 1：上联核心的聚合口，XGE0/0/1 是成员口，放行所有业务 VLAN。再配置各业务 VLAN 的 VLANIF 网关和 VRRP。以 VLAN 10、20 为例（其余 VLAN 同理）。逐行拆解： ip address 172.16.10.2：汇聚 A 在 VLAN 10 的实地址用 .2，汇聚 B 用 .3（后面配）。 vrrp vrid 10 virtual-ip 172.16.10.1：创建备份组 10，虚拟 IP 是规划表中的网关 .1。终端网关指向它。 priority 120（VLAN 10）：汇聚 A 在 VLAN 10 的组里优先级 120，是 Master；汇聚 B 在同样组里用默认 100，是 Backup。这样 A 园区办公流量由汇聚 A 转发，与 MSTP 实例 1 的根桥位置一致—VRRP 主设备和 MSTP 根桥要放在同一台设备上，否则会出现"网关在这台、二层路径却绕到那台"的次优路径。 vrrp vrid 20 priority 100（VLAN 20）：在 VLAN 20 的组里，汇聚 A 用默认 100，是 Backup；汇聚 B 配 120 是 Master。这就实现了网关层的负载分担。 track interface Eth-Trunk 1 reduced 30：联动上联口，上联断了优先级降 30（120→90），让备设备接管。这是避免"假活"的关键。 dhcp select global：网关接口启用全局 DHCP 地址池。接下来配置 DHCP 地址池。华为 VRP 的全局地址池要为每个 VLAN 建一个，指定网段、网关、DNS 和排除地址。逐行拆解： dhcp enable：全局开启 DHCP 总开关。 ip pool VLAN10：创建生产网地址池。network 定义网段，gateway-list 下发虚拟网关 .1（不是实地址），dns-list 下发 DNS，excluded-ip-address 排除网关和保留地址，lease day 8 设 8 天租期。关键点：两台汇聚都要配相同的地址池（内容一致），这样无论哪台成为 VRRP Master，都能为终端分配地址。VRRP 切换后 DHCP 服务不中断。最后配置 OSPF，让汇聚成为 ABR，把园区内网段宣告进 Area 10，并把 OSPF 学到的默认路由继续传递下去。逐行拆解： area 0 + network 172.16.100.0：汇聚 A 通过互联 VLAN 100 与核心建立 OSPF 邻居，加入骨干区域。

#### 50.3.3 接入交换机 SW-ACC 的配置

先做 iStack 堆叠（以成员 1 为例，成员 2 的 member id 改为 2、优先级改为 100）。

```text
<Huawei> system-view
[Huawei] sysname SW-ACC
[SW-ACC] stack
[SW-ACC-stack] stack member 1 priority 150
[SW-ACC-stack] stack member 1 domain 10
[SW-ACC-stack] stack port interface GigabitEthernet0/0/27 enable
[SW-ACC-stack] stack port interface GigabitEthernet0/0/28 enable
[SW-ACC-stack] quit
```

```text
[SW-ACC] vlan batch 10 11 12 30 31 90 100
[SW-ACC] interface GigabitEthernet0/0/1
[SW-ACC-GigabitEthernet0/0/1] port link-type access
[SW-ACC-GigabitEthernet0/0/1] port default vlan 10
[SW-ACC-GigabitEthernet0/0/1] quit
[SW-ACC] interface GigabitEthernet0/0/5
[SW-ACC-GigabitEthernet0/0/5] port link-type access
[SW-ACC-GigabitEthernet0/0/5] port default vlan 30
[SW-ACC-GigabitEthernet0/0/5] quit
[SW-ACC] interface Eth-Trunk 10
[SW-ACC-Eth-Trunk10] mode lacp-static
[SW-ACC-Eth-Trunk10] port link-type trunk
[SW-ACC-Eth-Trunk10] port trunk allow-pass vlan 10 11 12 30 31 90 100
[SW-ACC-Eth-Trunk10] quit
[SW-ACC] interface GigabitEthernet0/0/27
[SW-ACC-GigabitEthernet0/0/27] undo stack port
[SW-ACC-GigabitEthernet0/0/27] eth-trunk 10
```

```text
[SW-ACC] stp region-configuration
[SW-ACC-mst-region] region-name HyNet
[SW-ACC-mst-region] instance 1 vlan 10 11 12 30
[SW-ACC-mst-region] instance 2 vlan 20 21 31
[SW-ACC-mst-region] active region-configuration
[SW-ACC-mst-region] quit
[SW-ACC] interface GigabitEthernet0/0/1
[SW-ACC-GigabitEthernet0/0/1] port-security enable
[SW-ACC-GigabitEthernet0/0/1] port-security max-mac-num 2
[SW-ACC-GigabitEthernet0/0/1] port-security protect-action restrict
[SW-ACC-GigabitEthernet0/0/1] quit
[SW-ACC] dhcp enable
[SW-ACC] dhcp snooping enable
[SW-ACC] interface Eth-Trunk 10
[SW-ACC-Eth-Trunk10] dhcp snooping trusted
```

**逐行解释**

> stack：进入 iStack 堆叠配置视图。 stack member 1 priority 150：成员 1 优先级 150，成为堆叠主设备。 stack member 1 domain 10：堆叠域 ID 设为 10，同一堆叠的所有成员必须相同，不同堆叠之间要不同。 stack port interface ... enable：把 GE0/0/27、GE0/0/28 设为堆叠口，两台成员机用这两条链路互联。堆叠成功后，两台物理机对外显示为一台逻辑交换机，端口编号变成 GE0/0/1~GE0/0/48（成员 1）和 GE1/0/1~GE1/0/48（成员 2）。再配置 VLAN、端口划分和上联 Eth-Trunk。逐行拆解： vlan batch 10 11 12 30 31 90 100：创建本楼层需要的 VLAN。 port link-type access + port default vlan 10：GE0/0/1 接办公电脑，划入 VLAN 10。 GE0/0/5 接 AP，划入 VLAN 30（员工无线）。AP 的端口要设为 Access 并划入无线 VLAN， AP 发出的终端流量会带上该 VLAN 标签。 Eth-Trunk 10：上联聚合口，mode lacp-static，放行本楼层相关 VLAN。上联成员口加入聚合组。注意：如果端口之前被配成堆叠口（如 GE0/0/27），要先 undo stack port 恢复为普通口，再加入 Eth-Trunk—这是堆叠环境下的特殊步骤，新手容易漏。最后配置 MSTP、端口安全和 DHCP Snooping。逐行拆解： stp region-configuration + region-name HyNet + 两个 instance：接入交换机必须和汇聚使用相同的域名和实例映射，否则不在同一个 MST 域，防环失效。 port-security enable + max-mac-num 2：端口最多学 2 个 MAC 地址，防止员工私接小交换机带多台机器。 protect-action restrict：违规时丢弃并告警，但不 shutdown 端口—比直接 shutdown 更"温和"，员工换个电脑不会断网，运维压力小。 dhcp snooping enable + dhcp snooping trusted：开启 DHCP Snooping，把上联口 Eth-Trunk 10 设为信任端口。这样只有从上联口来的 DHCP 响应才被放行，员工私接家用路由器发的非法 DHCP 响应会被丢弃。这是防止"乱发地址"的利器。

#### 50.3.4 出口防火墙 FW1 的完整配置

先配置安全区域和接口 IP。

```text
<Huawei> system-view
[Huawei] sysname FW1
[FW1] firewall zone trust
[FW1-zone-trust] add interface GigabitEthernet0/0/0
[FW1-zone-trust] quit
[FW1] firewall zone untrust
[FW1-zone-untrust] add interface GigabitEthernet0/0/1
[FW1-zone-untrust] quit
[FW1] firewall zone dmz
[FW1-zone-dmz] add interface GigabitEthernet0/0/2
[FW1-zone-dmz] quit
[FW1] firewall zone name server
[FW1-zone-server] add interface GigabitEthernet0/0/3
[FW1-zone-server] quit
[FW1] interface GigabitEthernet0/0/0
[FW1-GigabitEthernet0/0/0] ip address 172.16.101.254 255.255.255.0
[FW1] interface GigabitEthernet0/0/1
[FW1-GigabitEthernet0/0/1] ip address 202.1.1.2 255.255.255.0
[FW1] interface GigabitEthernet0/0/2
[FW1-GigabitEthernet0/0/2] ip address 172.16.41.254 255.255.255.0
[FW1] interface GigabitEthernet0/0/3
[FW1-GigabitEthernet0/0/3] ip address 172.16.40.254 255.255.255.0
```

```text
[FW1] security-policy
[FW1-policy-security] rule name trust_to_untrust
[FW1-policy-security-rule-trust_to_untrust] source-zone trust
[FW1-policy-security-rule-trust_to_untrust] destination-zone untrust
[FW1-policy-security-rule-trust_to_untrust] source-address 172.16.0.0 255.255.0.0
[FW1-policy-security-rule-trust_to_untrust] action permit
[FW1-policy-security-rule-trust_to_untrust] quit
[FW1-policy-security] rule name untrust_to_dmz_web
[FW1-policy-security-rule-untrust_to_dmz_web] source-zone untrust
[FW1-policy-security-rule-untrust_to_dmz_web] destination-zone dmz
[FW1-policy-security-rule-untrust_to_dmz_web] destination-address 172.16.41.10 32
[FW1-policy-security-rule-untrust_to_dmz_web] service http
[FW1-policy-security-rule-untrust_to_dmz_web] service https
[FW1-policy-security-rule-untrust_to_dmz_web] action permit
[FW1-policy-security-rule-untrust_to_dmz_web] quit
[FW1-policy-security] rule name trust_to_server
[FW1-policy-security-rule-trust_to_server] source-zone trust
[FW1-policy-security-rule-trust_to_server] destination-zone server
[FW1-policy-security-rule-trust_to_server] source-address 172.16.10.0 255.255.255.0
[FW1-policy-security-rule-trust_to_server] destination-address 172.16.40.10 32
[FW1-policy-security-rule-trust_to_server] service tcp
[FW1-policy-security-rule-trust_to_server] action permit
```

```text
[FW1] nat-policy
[FW1-policy-nat] rule name nat_easyip
[FW1-policy-nat-rule-nat_easyip] source-zone trust
[FW1-policy-nat-rule-nat_easyip] destination-zone untrust
[FW1-policy-nat-rule-nat_easyip] source-address 172.16.0.0 255.255.0.0
[FW1-policy-nat-rule-nat_easyip] action source-nat easy-ip
[FW1-policy-nat-rule-nat_easyip] quit
[FW1] nat server web_http protocol tcp global 202.1.1.10 80 inside 172.16.41.10 80
[FW1] nat server web_https protocol tcp global 202.1.1.10 443 inside 172.16.41.10 443
[FW1] nat server mail_smtp protocol tcp global 202.1.1.11 25 inside 172.16.41.11 25
```

```text
[FW1] ip route-static 0.0.0.0 0.0.0.0 202.1.1.1 preference 60
[FW1] ip route-static 0.0.0.0 0.0.0.0 211.1.1.1 preference 100
[FW1] ip route-static 172.16.0.0 255.255.0.0 172.16.101.1
[FW1] nqa test-instance admin ct
[FW1-nqa-admin-ct] test-type icmp
[FW1-nqa-admin-ct] destination-address ipv4 202.1.1.1
[FW1-nqa-admin-ct] frequency 10
[FW1-nqa-admin-ct] start now
[FW1] ip route-static 0.0.0.0 0.0.0.0 202.1.1.1 track nqa admin ct
```

```text
[FW1] acl number 3000
[FW1-acl-adv-3000] rule permit ip source 172.16.0.0 0.0.255.255 destination 172.16.200.0 0.0.0.255
[FW1-acl-adv-3000] rule permit ip source 172.16.0.0 0.0.255.255 destination 172.16.201.0 0.0.0.255
[FW1-acl-adv-3000] quit
[FW1] ipsec proposal tran1
[FW1-ipsec-proposal-tran1] encapsulation-mode tunnel
[FW1-ipsec-proposal-tran1] transform esp
[FW1-ipsec-proposal-tran1] esp authentication-algorithm sha2-256
[FW1-ipsec-proposal-tran1] esp encryption-algorithm aes-256
[FW1-ipsec-proposal-tran1] quit
[FW1] ike proposal 1
[FW1-ike-proposal-1] encryption-algorithm aes-256
[FW1-ike-proposal-1] dh group14
[FW1-ike-proposal-1] authentication-algorithm sha2-256
[FW1-ike-proposal-1] authentication-method pre-share
[FW1-ike-proposal-1] quit
[FW1] ike peer branch1
[FW1-ike-peer-branch1] pre-shared-key cipher Huawei@123456
[FW1-ike-peer-branch1] remote-address 61.1.1.2
[FW1-ike-peer-branch1] ike-proposal 1
[FW1-ike-peer-branch1] quit
[FW1] ipsec policy policy1 10 isakmp
[FW1-ipsec-policy-isakmp-policy1-10] security acl 3000
[FW1-ipsec-policy-isakmp-policy1-10] proposal tran1
[FW1-ipsec-policy-isakmp-policy1-10] ike-peer branch1
[FW1-ipsec-policy-isakmp-policy1-10] quit
[FW1] interface GigabitEthernet0/0/1
[FW1-GigabitEthernet0/0/1] ipsec policy policy1
```

**逐行解释**

> firewall zone trust / untrust / dmz：华为防火墙预定义安全区域，local 代表设备自身。 firewall zone name server：自定义一个名为 server 的区域，放 ERP/MES 服务器区 （172.16.40.0）。自定义区域让策略更清晰。 GE0/0/0 是内网口（172.16.101.254），对应核心的默认路由下一跳；GE0/0/1 是电信公网口 （202.1.1.2）；GE0/0/2 接 DMZ；GE0/0/3 接服务器区。再配置安全策略。华为防火墙默认拒绝跨区流量，必须显式放行。我们写三条核心策略：内网出外网、外网访问 DMZ、内网访问服务器区。逐行拆解： trust_to_untrust：允许内网全段访问外网，这是全网能上网的基础。 untrust_to_dmz_web：只允许外网访问 DMZ 里官网服务器的 HTTP/HTTPS，目的地址精确到单台主机 172.16.41.10。这就是规划表里的"官网 80/443"发布，最小权限。 trust_to_server：只允许办公网（172.16.10.0/24）访问 ERP 服务器（172.16.40.10）的 TCP 服务。研发网、访客网不在这个策略里，默认拒绝访问 ERP—财务数据的隔离要求在这里落地。接下来配 NAT（上网）和 NAT Server（发布服务）。逐行拆解： nat-policy + action source-nat easy-ip：内网用出接口的公网 IP（202.1.1.2）做 NAPT，五百多人共享一个公网 IP 上网，靠端口号区分会话。 nat server web_http：把公网 IP 202.1.1.10 的 80 端口映射到内网官网服务器 172.16.41.10 的 80 端口。对外隐藏了服务器真实地址。 web_https 和 mail_smtp 同理，对应规划表里的发布服务。记住：NAT Server 只做地址翻译，不放行安全策略—前面 untrust_to_dmz_web 策略必须配，否则外网还是访问不了。再配置双出口的默认路由和策略路由（PBR）。需求 N3 要求"双运营商，一条断了自动切"，我们用浮动默认路由 + NQA 链路检测实现。逐行拆解：第一条默认路由走电信（202.1.1.1），优先级 60；第二条走联通（211.1.1.1），优先级 100。平时走电信，电信断了浮动路由接管。这就是浮动静态路由（第10章）。 ip route-static 172.16.0.0 ... 172.16.101.1：回程路由，告诉防火墙回内网各网段走核心 （172.16.101.1）。 nqa test-instance admin ct：创建 NQA（网络质量分析）测试实例，用 ICMP 持续探测电信网关。一旦探测失败，联动的默认路由失效，自动切到联通。 track nqa admin ct：把默认路由和 NQA 实例绑定。没有这个 track，浮动路由"看起来很美"，但电信链路真断了也不会切—因为下一跳 202.1.1.1 可能还"在"直连网段里，路由不会自动失效。最后配置 IPSec VPN，让两个分支安全接入。IPSec 的配置分五步：感兴趣流 ACL、安全提议、IKE 提议、IKE 对等体、安全策略绑定到接口。逐行拆解： acl number 3000：定义"感兴趣流"—哪些流量要走 VPN。这里匹配总部内网（172.16.0.0/16） 到两个分支网段（172.16.200.0/24、172.16.201.0/24）的流量。只有匹配 ACL 的流量才会被 IPSec 加密，其他流量正常走公网。

#### 50.3.5 无线控制器 AC6005 的配置

先配置基础网络，让 AC 能和各 VLAN 通信，并指定 CAPWAP 隧道的源接口。CAPWAP 是 AC 和 AP 之间的管理隧道，负责下发配置、上报状态。

```text
<Huawei> system-view
[Huawei] sysname AC
[AC] vlan batch 30 31 90
[AC] interface GigabitEthernet0/0/1
[AC-GigabitEthernet0/0/1] port link-type trunk
[AC-GigabitEthernet0/0/1] port trunk allow-pass vlan 30 31 90
[AC-GigabitEthernet0/0/1] quit
[AC] interface Vlanif90
[AC-Vlanif90] ip address 172.16.90.2 255.255.255.0
[AC-Vlanif90] quit
[AC] ip route-static 0.0.0.0 0.0.0.0 172.16.90.1
[AC] capwap source interface Vlanif90
```

```text
[AC] wlan
[AC-wlan-view] security-profile name sec-employee
[AC-wlan-sec-prof-sec-employee] security wpa2 psk pass-phrase Huawei@123456 aes
[AC-wlan-sec-prof-sec-employee] quit
[AC-wlan-view] security-profile name sec-guest
[AC-wlan-sec-prof-sec-guest] security wpa2 psk pass-phrase Guest@123456 aes
[AC-wlan-sec-prof-sec-guest] quit
[AC-wlan-view] ssid-profile name ssid-employee
[AC-wlan-ssid-prof-ssid-employee] ssid Hy-Employee
[AC-wlan-ssid-prof-ssid-employee] quit
[AC-wlan-view] ssid-profile name ssid-guest
[AC-wlan-ssid-prof-ssid-guest] ssid Hy-Guest
[AC-wlan-ssid-prof-ssid-guest] quit
[AC-wlan-view] vap-profile name vap-employee
[AC-wlan-vap-prof-vap-employee] forward-mode tunnel
[AC-wlan-vap-prof-vap-employee] service-vlan vlan-id 30
[AC-wlan-vap-prof-vap-employee] ssid-profile ssid-employee
[AC-wlan-vap-prof-vap-employee] security-profile sec-employee
[AC-wlan-vap-prof-vap-employee] quit
[AC-wlan-view] vap-profile name vap-guest
[AC-wlan-vap-prof-vap-guest] service-vlan vlan-id 31
[AC-wlan-vap-prof-vap-guest] ssid-profile ssid-guest
[AC-wlan-vap-prof-vap-guest] security-profile sec-guest
```

```text
[AC-wlan-view] ap-group name office
[AC-wlan-ap-group-office] vap-profile vap-employee wlan 1 radio 0
[AC-wlan-ap-group-office] vap-profile vap-employee wlan 1 radio 1
[AC-wlan-ap-group-office] vap-profile vap-guest wlan 2 radio 0
[AC-wlan-ap-group-office] vap-profile vap-guest wlan 2 radio 1
[AC-wlan-ap-group-office] quit
[AC-wlan-view] ap auth-mode mac-auth
[AC-wlan-view] ap-id 0 ap-mac 00e0-fc12-3456
[AC-wlan-ap-0] ap-name AP-3F-A
[AC-wlan-ap-0] ap-group office
[AC-wlan-ap-0] quit
```

**逐行解释**

> vlan batch 30 31 90：创建员工无线、访客无线、管理 VLAN。 GE0/0/1 设为 Trunk，放行这些 VLAN，上联核心交换机。 Vlanif90 配管理地址 172.16.90.2，默认路由指向管理网网关 172.16.90.1。AC 通过这个地址和 AP 通信。 capwap source interface Vlanif90：指定 CAPWAP 源接口。AP 会与该地址建立 CAPWAP 隧道，所有管理和控制报文走这条隧道。再配置安全模板、SSID 模板和 VAP 模板。华为 WLAN 配置是"模板化"的：安全模板管认证加密， SSID 模板管无线名称，VAP 模板把两者和业务 VLAN 绑在一起。逐行拆解： security-profile name sec-employee：员工安全模板，采用 WPA2-PSK（预共享密钥）认证、AES 加密。密码 Huawei@123456 是演示用，生产环境建议用 802.1X + Radius 做个人认证，等保要求更高。 security-profile name sec-guest：访客用另一套密码，和员工分开。 ssid-profile name ssid-employee + ssid Hy-Employee：定义员工无线名称。 vap-profile name vap-employee：VAP（虚拟接入点）模板，把 SSID、安全模板和业务 VLAN 30 绑定。forward-mode tunnel 表示流量走 CAPWAP 隧道集中转发到 AC，便于统一管控；service vlan vlan-id 30 指定终端业务 VLAN。访客 VAP 绑定 VLAN 31，和员工完全隔离—访客拿到的地址在 172.16.31.0/24，在防火墙上只有上网权限，访问不了内网服务器。最后把 VAP 模板绑定到 AP 组，并添加 AP。逐行拆解： ap-group name office：创建 AP 组 office，统一管理一类 AP。 vap-profile vap-employee wlan 1 radio 0/1：在 AP 组的射频 0（2.4GHz）和射频 1（5GHz）上开启员工 VAP，WLAN ID 为 1。双频都开，终端可连更优频段。 vap-profile vap-guest wlan 2 radio 0/1：在双频上开启访客 VAP，WLAN ID 为 2。一个 AP 同时广播两个 SSID，靠 VLAN 隔离流量。 ap auth-mode mac-auth：设置 AP 认证方式为 MAC 认证，只有登记过 MAC 的 AP 才能接入 AC，防止私接 AP。 ap-id 0 ap-mac 00e0-fc12-3456 + ap-name + ap-group：添加一台 AP，登记其 MAC 地址、命名、加入 AP 组。约 80 台 AP 按此方式逐台添加（实际工程中可用批量导入）。

#### 50.4.1 分层验证：从下往上一层层确认

第一层：堆叠与链路聚合。先看 CSS 和 Eth-Trunk 是否正常工作。

```text
<SW-CORE> display css status
<SW-CORE> display eth-trunk 1 Eth-Trunk 1 state: up
```

> 参考输出：`CSS Status : Enable CSS Mode : CSS Local Member ID : 1 (Master) Member 2 : 2 (Backup), Running`

```text
<SW-AGG-A> display vrrp Vlanif10 |
<SW-AGG-B> display vrrp Vlanif10 |
<SW-AGG-A> display ip interface brief Interface IP Address Status
```

> 参考输出：`Virtual IP 172.16.10.1 | State Master | Priority 120 Vlanif20 | Virtual IP 172.16.20.1 | State Backup | Priority 100`

> 参考输出：`Virtual IP 172.16.10.1 | State Backup | Priority 100 Vlanif20 | Virtual IP 172.16.20.1 | State Master | Priority 120`

> 参考输出：`Vlanif10 172.16.10.2 up/up Vlanif11 172.16.11.2 up/up Vlanif100 172.16.100.2 up/up`

判断标准：每个 VLAN 必须"一台 Master、一台 Backup"，且两台的 Master 分布不同（VLAN 10 在A、VLAN 20 在 B），这才实现了网关负载分担。如果某 VLAN 两台都显示 Master（"双主"），立即检查汇聚之间的心跳链路和 VRRP 组参数。所有 VLANIF 必须 up/up。

```text
<SW-CORE> display ospf peer brief Area Neighbor State Interface 0 3.3.3.3 Full
<SW-AGG-A> display ip routing-table protocol ospf Destination NextHop Cost 0.0.0.0/0 172.16.100.1 2 172.16.20.0/24 172.16.100.3 3 172.16.40.0/24 172.16.100.1 2
```

> 参考输出：`Vlanif100 0 4.4.4.4 Full Vlanif100`

```text
<FW1> display firewall session table Current sessions: 128
```

```text
<AC> display ap all Total AP information: 80 ID MAC Name Group State 0 00e0-fc12-3456 AP-3F-A office normal 1 00e0-fc12-3457 AP-3F-B office normal
<AC> display wlan service-template SSID : Hy-Employee Bind VLAN : 30 Security : WPA2-PSK/AES
```

#### 50.5.1 故障一：跨 VLAN 不通—被遗忘的网关与 ACL

排查步骤：从近到远。先查终端自己的 IP 和网关：

```text
<PC> ipconfig IPv4 地址: 172.16.10.23 默认网关: 172.16.10.1
<SW-AGG-A> display ip interface brief | include Vlanif11
<SW-AGG-A> display acl 3011 acl number 3011
```

> 参考输出：`Vlanif11 172.16.11.2 up/up`

解决：与 CIO 确认需求后，决定恢复"办公网可访问财务服务器"（因为财务审批流程需要）。删除或调整那条 ACL：

```text
[SW-AGG-A] acl 3011
[SW-AGG-A-acl-adv-3011] undo rule 5
[SW-AGG-A-acl-adv-3011] quit
<PC> ping 172.16.11.20 来自 172.16.11.20 的回复: 字节=32 时间=1ms TTL=63
```

#### 50.5.2 故障二：出口流量不按预期走—浮动路由没联动 NQA

现象：电信链路光模块损坏后，上网业务中断了近五分钟才恢复，而设计目标是秒级切换。

```text
<FW1> display ip routing-table 0.0.0.0
<FW1> display nqa test-instance admin ct Test-type: icmp Destination: 202.1.1.1 Result: Failed (no reply)
<FW1> display current-configuration | include track ip route-static 0.0.0.0 0.0.0.0 202.1.1.1 track nqa admin ct
```

> 参考输出：`Destination/Mask Proto Pre NextHop 0.0.0.0/0 Static 60 202.1.1.1 0.0.0.0/0 Static 100 211.1.1.1`

解决：缩短 NQA 探测周期，并配合 BFD 实现毫秒级检测。同时把联通路由也加上浮动属性确认。

```text
[FW1] nqa test-instance admin ct
[FW1-nqa-admin-ct] frequency 3
[FW1-nqa-admin-ct] probe-count 3
[FW1-nqa-admin-ct] timeout 1
[FW1-nqa-admin-ct] start now
[FW1] bfd ct bind peer-ip 202.1.1.1
[FW1-bfd-session-ct] discriminator local 1
[FW1-bfd-session-ct] discriminator remote 2
[FW1-bfd-session-ct] commit
```

#### 50.5.3 故障三：VPN 分支断连—两端 IKE 参数不一致

现象：华东分支突然无法访问总部 ERP，分支 ping 总部服务器全部超时，但总部访问互联网正常。

```text
<FW1> display ike sa Conn-ID Peer Flag (no SA found)
<FW1> display acl 3000 | include hit rule 5 permit ip source 172.16.0.0 0.0.255.255 destination 172.16.200.0 0.0.0.255
```

解决：统一两端 IKE 参数。把分支侧改为 group14，与总部一致（或总部迁就分支用 group1，但group1 安全性弱，不推荐）。

```text
<branch-FW> ike proposal 1 <branch-FW-ike-proposal-1] dh group14 <branch-FW-ike-proposal-1] quit
<branch-FW> reset ike sa
<FW1> display ike sa Conn-ID Peer Flag 1 61.1.1.2 RD
```

#### 50.5.4 故障四：无线认证失败—SSID 与 VAP 模板绑定错位

现象：员工连接 Hy-Employee 无线时一直提示"密码错误"，但密码没改过；连接访客 Hy-Guest 却正常。

```text
<AC> display wlan service-template SSID : Hy-Employee Bind VLAN : 30 Security : WPA2-PSK/AES Pass-phrase : Huawei@123456
<AC> display wlan client mac-address xxxx-xxxx-xxxx SSID : Hy-Employee State : auth-fail Auth-fail reason: security policy mismatch
```

解决：修正 AP 组中 radio 1 的 VAP 绑定，把访客安全模板换成员工安全模板。

```text
[AC] wlan
[AC-wlan-view] ap-group name office
[AC-wlan-ap-group-office] undo vap-profile vap-employee wlan 1 radio 1
[AC-wlan-ap-group-office] vap-profile vap-employee wlan 1 radio 1
[AC-wlan-ap-group-office] quit
```

## 附录 A VRP 常用命令速查表

> 按功能分类整理，共 184 条，便于日常配置与排障时快速检索。

### A.1 基本操作与视图

| 命令 | 功能说明 |
| --- | --- |
| `system-view` | 从用户视图进入系统视图 |
| `quit` | 返回上一级视图 |
| `return` | 或 Ctrl+Z 直接返回用户视图 |
| `sysname *名称*` | 设置设备主机名 |
| `save` | 保存当前配置到闪存 |
| `display current-configuration` | 查看当前运行配置 |
| `display saved-configuration` | 查看已保存的配置 |
| `display version` | 查看系统版本信息 |
| `display clock` | 查看系统时间 |
| `clock datetime *时:分:秒年-月-日*` | 设置系统时间 |
| `reset saved-configuration` | 清除已保存配置 |
| `reboot` | 重启设备 |
| `?` | 查看当前视图下可用命令 |
| `Tab` | 自动补全命令关键字 |
| `Ctrl+A / Ctrl+E` | 光标移到行首 / 行尾 |
| `display history-command` | 查看历史命令 |

### A.2 接口配置与查看

| 命令 | 功能说明 |
| --- | --- |
| `interface GigabitEthernet0/0/0` | 进入千兆以太网接口视图 |
| `interface Vlanif *10*` | 进入 VLANIF 三层接口视图 |
| `ip address *IP 掩码*` | 配置接口 IP 地址 |
| `ip address *IP 掩码* sub` | 配置从 IP 地址 |
| `undo ip address` | 删除接口 IP 地址 |
| `description *描述文字*` | 配置接口描述 |
| `shutdown / undo shutdown` | 关闭 / 开启接口 |
| `speed *10/100/1000*` | 设置接口速率 |
| `duplex *full/half*` | 设置双工模式 |
| `display ip interface brief` | 查看接口 IP 与状态摘要 |
| `display interface *GigabitEthernet0/0/0*` | 查看接口详细状态与统计 |
| `display interface brief` | 查看所有接口简要状态 |

### A.3 交换机：VLAN 与二层

| 命令 | 功能说明 |
| --- | --- |
| `vlan *10*` | 创建并进入 VLAN 10 |
| `vlan batch *10 20 30*` | 批量创建 VLAN |
| `port link-type access` | 设置端口为 Access 类型 |
| `port link-type trunk` | 设置端口为 Trunk 类型 |
| `port link-type hybrid` | 设置端口为 Hybrid 类型 |
| `port default vlan *10*` | 设置 Access 端口默认 VLAN |
| `port trunk allow-pass vlan *10 20*` | 设置 Trunk 允许通过的 VLAN |
| `port trunk pvid vlan *10*` | 设置 Trunk 的 PVID |
| `display vlan` | 查看 VLAN 信息 |
| `display port vlan` | 查看端口的 VLAN 配置 |
| `display mac-address` | 查看 MAC 地址表 |
| `mac-address static *MAC* *接口* vlan *10*` | 配置静态 MAC 地址表项 |
| `undo mac-address` | 清除 MAC 地址表 |

### A.4 交换机：STP 与链路聚合

| 命令 | 功能说明 |
| --- | --- |
| `stp enable` | 全局启用 STP |
| `stp mode *stp/rstp/mstp*` | 设置 STP 工作模式 |
| `stp root primary` | 指定本交换机为根桥 |
| `stp root secondary` | 指定本交换机为备份根桥 |
| `stp priority *4096*` | 设置桥优先级（4096 的倍数） |
| `stp edged-port enable` | 配置边缘端口 |
| `display stp` | 查看 STP 状态与根桥信息 |
| `display stp brief` | 查看各端口 STP 状态摘要 |
| `interface Eth-Trunk *1*` | 创建并进入 Eth-Trunk 接口 |
| `mode lacp-static` | 设置 Eth-Trunk 为 LACP 模式 |
| `trunkport GigabitEthernet 0/0/1 to 0/0/3` | 向聚合组添加成员接口 |
| `max active-linknumber *2*` | 设置活动接口数上限 |
| `display eth-trunk *1*` | 查看 Eth-Trunk 聚合状态 |
| `port-security enable` | 启用端口安全 |
| `port-security max-mac-num *1*` | 设置端口允许的最大 MAC 数 |
| `port-security mac-address sticky` | 启用 Sticky MAC |

### A.5 路由：静态路由与动态路由

| 命令 | 功能说明 |
| --- | --- |
| `ip route-static *目标网段掩码下一跳*` | 配置静态路由 |
| `ip route-static *目标网段掩码下一跳* preference *100*` | 配置浮动静态路由 |
| `ip route-static 0.0.0.0 0.0.0.0 *下一跳*` | 配置默认路由 |
| `display ip routing-table` | 查看路由表 |
| `display ip routing-table *目标IP*` | 查看特定目的的路由 |
| `ospf *1* router-id *1.1.1.1*` | 启动 OSPF 进程并设置 Router ID |
| `area *0*` | 进入 OSPF 区域视图 |
| `network *网段反掩码*` | 在区域内通告网段 |
| `silent-interface *接口*` | 设置静默接口 |
| `display ospf peer` | 查看 OSPF 邻居 |
| `display ospf routing` | 查看 OSPF 路由 |
| `display ospf lsdb` | 查看 OSPF 链路状态数据库 |
| `rip *1*` | 启动 RIP 进程 |
| `version 2` | 设置 RIP 版本为 2 |
| `import-route *static/ospf/rip*` | 引入外部路由 |
| `display ip routing-table protocol *rip/ospf*` | 查看指定协议的路由 |

### A.6 路由策略与策略路由

| 命令 | 功能说明 |
| --- | --- |
| `acl number *2000*` | 创建基本 ACL |
| `acl number *3000*` | 创建高级 ACL |
| `rule permit source *网段通配符*` | 配置 ACL 允许规则 |
| `rule deny source *网段通配符*` | 配置 ACL 拒绝规则 |
| `ip ip-prefix *名称* index *10* permit *网段掩码*` | 配置 IP 前缀列表 |
| `route-policy *名称* permit node *10*` | 创建路由策略节点 |
| `if-match ip-prefix *名称*` | 匹配前缀列表 |
| `apply preference *100*` | 修改路由优先级 |
| `filter-policy *ACL编号* import/export` | 过滤路由的接收/发布 |
| `traffic classifier *名称*` | 创建流分类 |
| `if-match acl *3000*` | 流分类匹配 ACL |
| `traffic behavior *名称*` | 创建流行为 |
| `redirect ip-nexthop *下一跳*` | 配置重定向下一跳 |
| `traffic policy *名称*` | 创建流策略 |
| `classifier *名称* behavior *名称*` | 绑定流分类与流行为 |
| `traffic-policy *名称* inbound` | 在接口应用流策略 |

### A.7 防火墙：安全区域与策略

| 命令 | 功能说明 |
| --- | --- |
| `firewall zone *trust*` | 进入安全区域视图 |
| `set priority *85*` | 设置安全区域优先级 |
| `add interface *GigabitEthernet0/0/0*` | 将接口加入安全区域 |
| `security-policy` | 进入安全策略视图 |
| `rule name *名称*` | 创建安全策略规则 |
| `source-zone *trust*` | 配置源安全区域 |
| `destination-zone *untrust*` | 配置目的安全区域 |
| `source-address *IP/掩码*` | 配置源地址 |
| `destination-address *IP/掩码*` | 配置目的地址 |
| `service *http/ftp/manual telnet*` | 配置服务 |
| `action *permit/deny*` | 配置允许或拒绝动作 |
| `display zone` | 查看安全区域信息 |
| `display security-policy rule all` | 查看所有安全策略 |
| `display session table` | 查看状态会话表 |
| `display firewall session table` | 查看防火墙会话表（部分型号） |

### A.8 防火墙：NAT

| 命令 | 功能说明 |
| --- | --- |
| `nat address-group *1*` | 创建 NAT 地址池 |
| `section *起始IP 结束IP*` | 配置地址池范围 |
| `nat-policy` | 进入 NAT 策略视图 |
| `rule name *名称*` | 创建 NAT 策略规则 |
| `source-zone *trust*` | 配置 NAT 策略源区域 |
| `destination-zone *untrust*` | 配置 NAT 策略目的区域 |
| `action source-nat address-group *1*` | 配置源 NAT 使用地址池 |
| `action source-nat easy-ip` | 配置 Easy-IP |
| `action source-nat no-pat` | 配置不做端口转换 |
| `nat server protocol tcp global *公网IP 端口* inside *私网IP 端口*` | 配置内部服务器映射 |
| `display nat-policy rule all` | 查看 NAT 策略 |
| `display nat server` | 查看 NAT Server 配置 |
| `display nat session all` | 查看 NAT 会话 |

### A.9 VPN：IPSec

| 命令 | 功能说明 |
| --- | --- |
| `ike proposal *1*` | 创建 IKE 安全提议 |
| `encryption-algorithm *aes-256*` | 配置加密算法 |
| `dh *group14*` | 配置 DH 组 |
| `authentication-algorithm *sha2-256*` | 配置认证算法 |
| `ike peer *名称*` | 创建 IKE 对等体 |
| `pre-shared-key simple *密码*` | 配置预共享密钥 |
| `remote-address *IP*` | 配置对端地址 |
| `ike-proposal *1*` | 引用 IKE 提议 |
| `ipsec proposal *名称*` | 创建 IPSec 安全提议 |
| `esp authentication-algorithm *sha2-256*` | 配置 ESP 认证算法 |
| `esp encryption-algorithm *aes-256*` | 配置 ESP 加密算法 |
| `ipsec policy *名称序号* isakmp` | 创建 IPSec 策略 |
| `security acl *3000*` | 绑定感兴趣流 ACL |
| `ike-peer *名称*` | 引用 IKE 对等体 |
| `proposal *名称*` | 引用 IPSec 提议 |
| `ipsec policy *名称* interface *接口*` | 在接口应用 IPSec 策略 |
| `display ike sa` | 查看 IKE 安全关联 |
| `display ipsec sa` | 查看 IPSec 安全关联 |

### A.10 三层交换、DHCP 与 WLAN

| 命令 | 功能说明 |
| --- | --- |
| `interface Vlanif *10*` | 创建 VLANIF 接口 |
| `dot1q termination vid *10*` | 配置子接口终结 VLAN（单臂路由） |
| `arp broadcast enable` | 开启子接口 ARP 广播 |
| `dhcp enable` | 全局启用 DHCP |
| `ip pool *名称*` | 创建 DHCP 地址池 |
| `network *网段 mask 掩码*` | 配置地址池网段 |
| `gateway-list *网关IP*` | 配置默认网关 |
| `dns-list *DNS_IP*` | 配置 DNS 服务器 |
| `lease day *3*` | 配置租约期限 |
| `excluded-ip-address *起止*` | 排除不分配的 IP |
| `dhcp select global` | 接口使用全局地址池 |
| `dhcp select relay` | 接口使用 DHCP 中继 |
| `dhcp relay server-ip *IP*` | 配置 DHCP 服务器地址 |
| `display ip pool` | 查看 DHCP 地址池 |
| `security-profile name *名称*` | 创建安全模板（WLAN） |
| `ssid-profile name *名称*` | 创建 SSID 模板 |
| `ssid *名称*` | 配置 SSID 名称 |
| `vap-profile name *名称*` | 创建 VAP 模板 |
| `display ap all` | 查看 AP 上线状态 |

### A.11 高可靠、IPv6 与运维

| 命令 | 功能说明 |
| --- | --- |
| `vrrp vrid *1* virtual-ip *IP*` | 配置 VRRP 虚拟 IP |
| `vrrp vrid *1* priority *120*` | 配置 VRRP 优先级 |
| `vrrp vrid *1* preempt-mode timer delay *10*` | 配置抢占延迟 |
| `vrrp vrid *1* track interface *接口* reduced *30*` | 监视接口并降低优先级 |
| `display vrrp` | 查看 VRRP 状态 |
| `bfd *会话名* bind peer-ip *IP*` | 创建 BFD 会话 |
| `discriminator local *1* remote *2*` | 配置 BFD 描述符 |
| `min-tx-interval *100* min-rx-interval *100*` | 配置 BFD 发送/接收间隔 |
| `detect-multiplier *3*` | 配置检测倍数 |
| `ipv6` | 全局启用 IPv6 |
| `ipv6 address *2001:db8::1/64*` | 配置 IPv6 地址 |
| `display ipv6 interface brief` | 查看 IPv6 接口 |
| `snmp-agent` | 启用 SNMP 代理 |
| `snmp-agent community read *public*` | 配置只读团体字 |
| `snmp-agent trap enable` | 启用 Trap 告警 |
| `info-center enable` | 启用日志中心 |
| `info-center loghost *IP*` | 配置日志主机 |
| `display logbuffer` | 查看日志缓冲区 |
| `ntp-service unicast-server *IP*` | 配置 NTP 服务器 |
| `display ntp-service status` | 查看 NTP 状态 |

### A.12 常用排障命令

| 命令 | 功能说明 |
| --- | --- |
| `ping *IP*` | 测试网络连通性 |
| `ping -a *源IP* *目的IP*` | 指定源地址 ping |
| `tracert *IP*` | 跟踪数据包路径 |
| `telnet *IP* *端口*` | 测试端口是否可达 |
| `display current-configuration interface *接口*` | 查看接口配置 |
| `display acl all` | 查看所有 ACL |
| `display arp` | 查看 ARP 表 |
| `display device` | 查看设备硬件信息 |
| `display cpu-usage / display memory-usage` | 查看 CPU / 内存使用率 |
| `display interface counters errors` | 查看接口错误计数 |

---

**总结**：本文覆盖从网络基础、交换与路由、防火墙安全，到高可靠、综合实战与 22 个完整项目案例的全链路 VRP 操作命令。建议结合 eNSP 逐章动手验证，并配合附录速查表形成日常运维手册。
