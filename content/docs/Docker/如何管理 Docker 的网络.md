---
title: 如何管理 Docker 的网络
date: 2024-12-25T11:13:21+08:00
author: LiangMingJian
---

# 查看网络信息

通过`network`对 docker 内部的网络环境进行管理。

```bash
docker network ls
```

# 查看网络的 IP 域

```bash
docker network inspect 网卡名称
```

# 清除不要的网络

```bash
docker network prune
```
