202611推荐新方案peer-relay(官方实现-稳定可靠)： https://tailscale.com/docs/features/peer-relay


本文档系统梳理了在复杂国内网络环境下自建 Tailscale 节点的全过程。内容涵盖从前置的域名与 IP 准备、TLS 证书的实际获取与目录挂载、基础架构设计、运营商端口阻断的底层理论剖析、代理客户端（Clash）流量冲突的排查，到最终实现本土 ~60ms 极速中继的完整配置。

---

## 零、 前置准备：IP、域名与 TLS 证书的实际获取方式

在开始搭建之前，必须准备好一台拥有**公网 IP** 的云服务器和一个**专属域名**，并为其签发合规的 **TLS 证书** 。

### 1. 公网 IP 的作用与获取
* **作用**：公网 IP 是服务器在互联网上的“绝对坐标”，作为无法直接建立 P2P 连接时的“中转站（DERP）” 。
* **获取方式**：在云厂商（如阿里云、腾讯云等）处购买云服务器，系统会分配一个固定的 IPv4 公网 IP（例如 `123.123.123.123`） 。

### 2. 域名的作用与获取
* **作用**：Tailscale 强制要求客户端与 DERP 中继之间的通信**必须经过 HTTPS/TLS 加密**，因此必须通过域名（如 `my.domain.cn`）来承载证书的签发与验证 。
* **获取方式与备案警告**：在域名注册商处购买并添加 A 记录指向服务器 IP 。如果使用**国内机房**的服务器在 443 端口运行服务，域名**必须完成工信部 ICP 备案**，否则未备案域名直接裸连国内 443 端口会被机房防火墙拦截并触发连接重置（RST） 。

### 3. TLS 证书的实际生成与目录挂载
由于国内云服务商对 80 端口的严格管控以及海外 Let's Encrypt 验证服务器的连通性限制，`derper` 内置的自动申请流程往往会失败 。因此，通常采用手动获取并挂载证书的方式 。

* **手动生成与放置方式**：通过 Certbot 或其他合规途径签发证书，确保证书文件正确生成（例如包含公钥 `my.domain.cn.crt` 和私钥 `my.domain.cn.key`） 。
* **目录映射**：将宿主机存放证书的目录（如 `/root/derp-certs`）通过 `-v` 参数挂载至容器内部，并通过 `-certmode manual` 参数指定手动加载模式，使 derper 服务能够稳定读取正确的证书文件 。

---

## 一、 系统架构与网络拓扑

* **客户端**：macOS / Windows / Linux 终端，通过 Clash 代理分流隔离不必要的流量干扰 。
* **服务端（自建国内 VPS）**：运行 `derper` 服务容器，提供低延迟的私有中继（DERP）通道 。
* **核心目标**：绕过官方海外中继，将异地节点之间的中继延迟压制在 **~60ms** 的本土极速 。

---

## 二、 核心配置步骤

### 1. 在 VPS 上部署 Derper 服务
使用 Docker 在国内 VPS 上部署 `derper` 容器，同时将宿主机的证书目录正确挂载到容器内 ：

```bash
docker run -d \
  --name derper \
  --restart always \
  -p 443:443 \
  -p 3478:3478/udp \
  -v /etc/letsencrypt/live/my.domain.cn:/app/certs:ro \
  -e DERP_DOMAIN=my.domain.cn \
  -e DERP_CERT_MODE=manual \
  -e DERP_STUN_PORT=3478 \
  fredliang/derper
```

### 2. 在 Tailscale 官方后台配置 DERP Map
登录 Tailscale 官网控制台，在 **Access Controls** 中自定义 `derpMap`，将自建节点注册进去 ：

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
            "HostName": "my.domain.cn",
            "IPv4": "123.123.123.123",
            "HTTPSPort": 443,
            "STUNPort": 3478
          }
        ]
      }
    }
  }
}
```
配置样例参考：
<img width="1362" height="714" alt="image" src="https://github.com/user-attachments/assets/9bd88387-e807-4f00-8b10-bbd3b5a25c60" />


### 3. 本地客户端代理分流优化（Clash / Mihomo）
为避免本地代理工具对 Tailscale 的 HTTPS 流量或 DERP 握手造成中间人劫持或 DNS 污染，必须在配置文件中加入严格的直连规则 ：

```yaml
rules:
  # 锁死自建 DERP 域名和 VPS IP 绝对直连
  - DOMAIN,my.domain.cn,DIRECT
  - IP-CIDR,123.123.123.123/32,DIRECT,no-resolve
  # Tailscale 虚拟网段和官方控制面分流
  - IP-CIDR,100.64.0.0/10,DIRECT,no-resolve
  # 国内一般需要代理才能够访问，所以下面一行，不能打开注释
  #- DOMAIN-SUFFIX,tailscale.com,DIRECT
```

同时，在 `fake-ip-filter` 中排除自建域名 ：

```yaml
fake-ip-filter:
  - 'my.domain.cn'
```

配置成功后， ping结果参考如下：
<img width="990" height="488" alt="image" src="https://github.com/user-attachments/assets/dd465891-7d33-4779-8238-907150c81bf5" />


---

## 三、 核心问题、理论分析与故障排查

### 1. 为什么单纯把 derper 改成非标端口（如 4433）依然容易被封？
* **DPI 深度包检测**：现代骨干网防火墙不单纯依赖端口黑白名单，TLS 握手阶段明文的 SNI（如 `my.domain.cn`）会被抓包识别 。
* **协议行为学特征**：DERP 基于长期的双向加密心跳连接与高频 UDP STUN 探测包，极易被安全系统标记 。

### 2. `curl: (35) Recv failure: Connection reset by peer`
* **原因**：国内机房与运营商对未备案或非标准流量存在基于 SNI 的主动阻断机制 。
* **解法**：确保 Clash 规则已正确配置直连，或将 derper 迁移至海外优质优化线路（如香港 CMI）规避审查 。

### 3. 服务器端 `panic: cryptobyte` 内存崩溃
* **原因**：本地代理客户端（如 Clash 的 TUN 模式）误将发往 DERP 的 TLS 握手报文进行了篡改或重写，导致服务器收到畸形超长数据包触发崩溃 。
* **解法**：在 `fake-ip-filter` 中严格加入 derper 域名，并在 rules 顶部声明强制直连 。

### 4. 频繁出现 `TLS handshake error`
* **原因**：VPS 端口遭到外部自动化扫描或频繁触发机房安全策略导致未完成的握手被强行截断 。
* **解法**：执行 `docker restart derper` 清理卡死的中继句柄状态，并配合正确的客户端直连路由 。

---

## 四、 常见 IP 掩码格式与子网划分原理

* **核心作用**：指明 IP 地址中代表网络位与主机位的区间，供路由器通过“按位与”运算判断目标设备是否在本地局域网内 。
* **常用对照表** ：
  * `/32` (`255.255.255.255`)：单机精确匹配（1台主机） 
  * `/24` (`255.255.255.0`)：常见局域网（254台可用主机） 
  * `/16` (`255.255.0.0`)：大型企业或云厂商 VPC（65,534台可用主机） 

---

## 五、 常用运维与验证命令

* **检查 Tailscale 节点连接状态与当前中继** ：
  ```bash
  tailscale status
  tailscale netcheck
  ```
* **测试点对点或中继延迟** ：
  ```bash
  tailscale ping <目标节点虚拟IP>
  ```
* **查看 VPS 容器实时日志排查握手异常** ：
  ```bash
  docker logs -f derper
  ```
