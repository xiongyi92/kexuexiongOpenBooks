# 《华为网络设备实战指南》附录 A：VRP 常用命令速查表

> 本系列完结篇，汇总全书 **184 条**高频 VRP 命令及功能说明，按功能分类，适合日常运维与排障速查。

## 命令速查总表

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

**系列完结**：全系列共 9 篇正文 + 1 篇速查附录，覆盖全书 50 章、407 个子场景、5238 条 VRP 命令。
