---
title: 如何修改 Docker 默认 Bridge 网桥的 IP 域
date: 2026-11-27T14:21:02+08:00
author: LiangMingJian
---

# 需求

Docker 在 Linux 设备启动时，会创建一个 docker0 的网桥，这个网桥的 IP 通常会是 `172.17.0.1/16` 这个域。

当用户现场网络也是 `172.17.0.1/16` 这个域时，就发生了网络冲突。其他设备无法通过网络访问这台安装了 Dokcer 的服务器。（所有到达服务器的数据，会因为 docker0 这个网桥，被提前接收，然后丢弃，导致服务器自己没办法接收数据，从而其他设备也无法接收到响应）

# 修改 Bridge 网桥的 IP 域

**1. 停止 Docker 并清理旧网桥**

```bash
systemctl stop docker
ip link set docker0 down
ip link delete docker0
```

注意，如果有容器连在默认网络上，请先停止或删除，否则网桥无法删除。

**2. 编辑 `/etc/docker/daemon.json`**

```json
{
  "bip": "172.18.0.1/16"
}
```

- `bip` 的值就是 `docker0` 的新 IP 和掩码，Docker 会自动据此推算 subnet 并把 gateway 设为 `172.18.0.1`。
- 其余推荐的 IP 段有：`10.100.0.0/16`，`10.200.0.0/16`，`10.50.0.0/16`（`10.0.0.0/8`）

**3. 重启 Docker**

```bash
systemctl start docker
ip addr show docker0      # 应显示 172.18.0.1/16
docker network inspect bridge   # 确认 Subnet/Gateway
```
