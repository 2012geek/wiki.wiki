[gemini连接](https://gemini.google.com/app/5fe14c0d28f1108f)

本文档系统梳理了在复杂国内网络环境下自建 Tailscale 节点的全过程。内容涵盖从基础架构设计、运营商 443 端口阻断与非标端口的底层理论剖析、代理客户端（Clash）流量冲突的排查、IP 掩码原理，到最终实现本土 ~60ms 极速中继的完整配置。

---

## 一、 系统架构与网络拓扑
* **客户端**：macOS / Windows / Linux 终端，通过 Clash 代理分流隔离不必要的流量干扰。
* **服务端（自建国内 VPS）**：运行 `derper` 服务容器，提供低延迟的私有中继（DERP）通道。
* **核心目标**：绕过官方海外中继（如 SFO），将异地 Tailscale 节点之间的中继延迟压制在 **~60ms** 的本土极速。

---

## 二、 核心配置步骤

### 1. 在 VPS 上部署 Derper 服务
使用 Docker 在国内 VPS 上快速部署 derper 容器。将容器映射到标准的 HTTPS 端口（或通过反向代理托管）。

```bash
docker run -d \
  --name derper \
  --restart always \
  -p 443:443 \
  -p 3478:3478/udp \
  fredliang/derper \
  /bin/sh -c "/app/derper -addr :443 -stun-port 3478 -certmode manual -hostname derp.yianchenyianchen.xyz"
```

### 2. 在 Tailscale 官方后台配置 DERP Map
登录 Tailscale 官网控制台，在 Access Controls 中自定义 derpMap，将自建节点注册进去：

```json
{
  "derpMap": {
    "OmitDefaultRegions": false,
    "Regions": {
      "900": {
        "RegionID": 900,
        "RegionCode": "cn-local",
        "RegionName": "Domestic Custom DERP",
        "Nodes": [
          {
            "Name": "900a",
            "RegionID": 900,
            "HostName": "derp.yianchenyianchen.xyz",
            "IPv4": "123.57.174.237",
            "HTTPSPort": 443,
            "STUNPort": 3478
          }
        ]
      }
    }
  }
}
```

### 3. 本地客户端代理分流优化（Clash / Mihomo）
为避免本地代理工具（如 Clash）对 Tailscale 的 HTTPS 流量或 DERP 握手造成中间人劫持或 DNS 污染，必须在配置文件中加入严格的直连规则：

```yaml
rules:
  # 锁死自建 DERP 域名和 VPS IP 绝对直连
  - DOMAIN,derp.yianchenyianchen.xyz,DIRECT
  - IP-CIDR,123.57.174.237/32,DIRECT,no-resolve
  # Tailscale 虚拟网段和官方控制面分流
  - IP-CIDR,100.64.0.0/10,DIRECT,no-resolve
  - DOMAIN-SUFFIX,tailscale.com,DIRECT
```

同时，在 fake-ip-filter 中排除自建域名：

```yaml
fake-ip-filter:
  - 'derp.yianchenyianchen.xyz'
```

---

## 三、 核心问题、理论分析与故障排查

### 1. 为什么单纯把 derper 改成非标端口（如 4433）依然容易被封？
* **理论分析**：
  * **DPI 深度包检测**：现代骨干网和机房防火墙早已不单纯依赖端口黑白名单。即使运行在 4433 端口，TLS 握手的 Client hello 阶段明文 SNI（如 derp.yianchenyianchen.xyz）依然会被 DPI 抓包识别。
  * **协议行为学特征**：DERP 协议基于长期、高频心跳的双向加密长连接，伴随大量的 STUN UDP 探测包，极易被云厂商和运营商的安全感知系统标记为未知隧道或代理。

### 2. curl: (35) Recv failure: Connection reset by peer
* **现象**：使用 `curl -Iv https://derp.yianchenyianchen.xyz` 时，刚发出 Client hello 就在同一微秒内收到 TCP RST 报文。
* **原因**：国内机房与运营商对未备案、非标准的 HTTPS 流量存在基于 SNI 的主动阻断机制。
* **解法**：确保 Clash 规则已正确配置直连，避免被代理内核误拦截；或将 derper 迁移至海外优质优化线路（如香港 CMI 线路）以规避大陆合规审查。

### 3. 服务器端 panic: cryptobyte 内存崩溃
* **现象**：服务端 docker 日志中出现 `cryptobyte: pending child length exceeds 3-byte length prefix` 异常并伴随 panic。
* **原因**：本地代理客户端（Clash 的 TUN 模式或中间人解密模块）误将发往 DERP 的 TLS 握手报文进行了篡改或重写，导致服务器收到畸形超长数据包，触发 Go 语言底层标准库的安全防护崩溃。
* **解法**：在 Clash 的 fake-ip-filter 中严格加入 derper 域名，并在 rules 中最顶部声明强制直连。

### 4. 频繁出现 TLS handshake error ... connection reset by peer
* **现象**：容器重启后，服务端日志持续打印大量的 `TLS handshake error`。
* **原因**：VPS 的 443 端口遭到外部自动化扫描或频繁触发机房安全策略，导致未完成的 TLS 握手被强行截断。
* **解法**：执行 `docker restart derper` 清理内存中卡死的长连接句柄状态，并配合正确的客户端直连路由，恢复正常握手时序。

---

## 四、 常见 IP 掩码格式与子网划分原理

在网络配置与路由管理中，理解 IP 子网掩码至关重要：
* **核心作用**：指明 IP 地址中哪一部分代表网络位（Network ID），哪一部分代表主机位（Host ID），供路由器通过“按位与”运算判断目标设备是否在本地局域网内。
* **常见格式**：
  * **十进制点分格式**：如 `255.255.255.0`
  * **CIDR 斜杠记法**：如 `/24`（代表 24 个连续的二进制 1）
  * **二进制格式**：如 `11111111.11111111.11111111.00000000`
* **常用对照表**：
  * `/32` (`255.255.255.255`)：单机精确匹配（1台主机）
  * `/24` (`255.255.255.0`)：常见局域网（254台可用主机）
  * `/16` (`255.255.0.0`)：大型企业或云厂商 VPC（65,534台可用主机）

---

## 五、 常用运维与验证命令

**检查 Tailscale 节点连接状态与当前中继**：
```bash
tailscale status
```

**测试点对点或中继延迟（查看是否走自建 cn-server）**：
```bash
tailscale ping <目标节点虚拟IP>
```

**查看 VPS 容器实时日志排查握手异常**：
```bash
docker logs -f derper
```