---
title: "VXLAN 简介"
date: "2026-12-05 18:09:28"
tags:
  - network
---
## 摘要

[RFC 7348: Virtual eXtensible Local Area Network (VXLAN)](https://datatracker.ietf.org/doc/rfc7348/) 是一种在三层网络上，叠加二层网络的架构。

本文，循序渐进的介绍了：

1. VTEP(VXLAN Tunnel Endpoint)两两相连
2. 集中式的vxlan网关：解决多个VTEP之间的互相通信
3. 我不知道，估计也用不上的 EVPN ：将控制面独立出来，可以避免所有流量必须走同一个vxlan网关

## 基础实验

### 网络拓扑

![](../../assets/2026-12-05-1.png)

#### VM1 配置

```shell
ip link add vxlan100 type vxlan id 100 local 192.168.80.128 remote 192.168.80.129 dstport 4789

ip link add br0 type bridge
ip link add veth1 type veth peer name veth1-peer

ip link set vxlan100 master br0
ip link set veth1 master br0

ip addr add 10.10.10.11/24 dev veth1-peer

ip link set vxlan100 up
ip link set br0 up
ip link set veth1 up
ip link set veth1-peer up
```

#### VM2 配置

```shell
ip link add vxlan100 type vxlan id 100 local 192.168.80.129 remote 192.168.80.128 dstport 4789

ip link add br0 type bridge
ip link add veth1 type veth peer name veth1-peer

ip link set vxlan100 master br0
ip link set veth1 master br0

ip addr add 10.10.10.12/24 dev veth1-peer

ip link set vxlan100 up
ip link set br0 up
ip link set veth1 up
ip link set veth1-peer up
```

### 通信流程

我们可以在 vm1 上的 ens33(underlay) 和 vxlan100 上抓包，看到封装前后的数据包。

1. vm1 上的 veth1-peer(10.10.10.11) ，想要访问 vm2 上的 veth1-peer(10.10.10.12)。
   - vm1-veth1-peer 发送一个 arp 的广播报文。
   - vm1-br0 收到 arp 广播报文后，进行洪泛。即，将该数据帧复制，并发往所有接入该网桥的活动接口。
   - 从 vxlan100 发出的时候，做vxlan 外层封装。其中，src-ip 为 192.168.80.128，dst-ip 为 192.168.80.129。
   - 封装完成后，外层报文会被当作一个本地产生的普通 UDP 报文，重新走一遍网络协议栈的发送流程，其中就包括对 VTEP 目的 IP 的路由查找。(从iptables的角度，报文会先经过 output chain, 然后再经过 postrouting chain)
2. vm2 上收到了包含 vxlan 封装的报文。
   - vxlan 驱动解析 VXLAN 头（8 字节），取出 VNI = 100
   - 查登记表：(4789, 100) → 命中 vxlan100
   - 剥掉外层 IP/UDP/VXLAN 头，还原出内层以太网帧
   - FDB 学习：内层源 MAC ←  关联外层源 IP（对端 VTEP）
   - **把内层帧作为 "从 vxlan100 收到的" 交给 br0，之后该怎么处理怎么处理**。

### 简单走马观花下内核中的vxlan

让 AI 总结下：

1. **发送方向**：Linux 网络设备，都采用相同的核心抽象。每个设备驱动，只需注册自己的发送回调。协议栈手里有 skb，调用 dev->ndo_start_xmit() 就能交出所有权。所以每个设备只要一个函数指针，抽象非常干净。
2. **接收方向**：可能是因为收包方式，软硬件等形式各不相同，无法统一。
3. **发送方向(vxlan_xmit)**：构造外层 UDP/VXLAN 头;
   - VXLAN 封装时，外层 IPv4/IPv6 头，可以从内层报文继承一些字段(看配置)：ECN，DF , DSCP, TTL。
4. **接收方向(vxlan_rcv)**：内核 UDP 协议栈，收到目的端口 4789 的 UDP 报文后，将报文交给vxlan；解掉外层封装后，把内层报文从 vxlan 网卡送入协议栈，报文看起来就像从 vxlan100 进来的。

## 其他

### 三个 vxlan 端点

上面的实验中，我们测试了两个 VTEP 之间的互连。

如果有三个 VTEP 需要互连，可以采用两两互联的方式。

```plain
         VTEP-A
          /    \
         /      \
        /        \
    VTEP-B------VTEP-C
```

静态全互联，适用于小规模，没有很好的扩展性。

### 多个 VTEP：集中式 VXLAN 网关

VTEP 再多点，上面这种两两互联，就不太现实了。集中式网关，可以解决这个问题。

集中式网关，可以是二层的，也可以是三层的。两者差不多。

比如，下面这个是一个三层的 VXLAN 网关配置。

1. VXLAN 的 remote 参数，用来指定固定的远端 VTEP 地址。不是 VXLAN 接口必须具备的参数。
2. 当不指定 remote 时，Linux VXLAN 可以工作在多点（Multipoint）模式，通过 FDB 决定每个数据包应该发送给哪个远端 VTEP。
3. 注意：多点模式下，已知单播靠 FDB 转发；广播、未知单播等 BUM 流量，需要手工添加洪泛表项（`bridge fdb append 00:00:00:00:00:00 dev vxlan100 master dst <对端VTEP_IP>`），否则无法到达远端 VTEP。

```shell
# 创建 VNI 100
ip link add vxlan100 type vxlan \
    id 100 \
    local 192.168.1.100 \
    dstport 4789 \
    dev eth0

# 创建 VNI 200
ip link add vxlan200 type vxlan \
    id 200 \
    local 192.168.1.100 \
    dstport 4789 \
    dev eth0

# 启动接口
ip link set vxlan100 up
ip link set vxlan200 up

# 开启 IPv4 转发
sysctl -w net.ipv4.ip_forward=1

# 配置两个 VXLAN 网络的网关地址
ip addr add 10.10.10.1/24 dev vxlan100
ip addr add 10.20.20.1/24 dev vxlan200
```

![](../../assets/2026-12-05-2.png)

### 多个 vxlan 端点：EVPN

上一节的 vxlan 汇聚网关，有个问题，所有的流量都必须走汇聚网关。即使，是两个物理距离非常近的 VTEP, 也必须走汇聚网关。因为， VTEP 依赖数据平面泛洪，来学习远端主机信息。

而，EVPN 可以解决这个问题。

EVPN 负责告诉 VTEP：

```plain
MAC 地址：AA:AA:AA:AA:AA:AA
IP 地址：10.0.0.10
所在 VTEP：192.168.1.10
所属 VNI：100
```

EVPN 本质上是 VXLAN 的控制平面补充，而不是另一种隧道技术。

Linux 内核已经支持 VXLAN，EVPN 控制平面则通常由 FRRouting（FRR） 实现。

**我没配置过，也不会配置FRR。不管它，反正用不到。**

但是，估计不外乎这样 ？VTEP 上，启动一个上报和接受 FDB 的 FRR 程序；然后再有个服务器，启动一个转发和汇总 FDB 的 FRR 程序。

### vxlan 适用的场景

VXLAN 主要应用在大型企业数据中心、云计算平台和互联网公司的数据中心网络中。尤其是有大量服务器、虚拟机、容器和多租户业务的企业，VXLAN 的价值比较明显。

我进不了大公司。所以，了解了解，应对日常即可，复杂的用不上。
