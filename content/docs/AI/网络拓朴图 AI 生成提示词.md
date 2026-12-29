---
title: 网络拓朴图 AI 生成提示词
date: 2026-11-03T18:00:04+08:00
author: LiangMingJian
---

# 提示词

```
生成{{XXX}}的拓扑图，要求以标准的 mxGraphModel 格式 xml 文件进行输出。
```

注意不要一次性生成多个结构的拓扑图。另外，生成的代码文件需要以 .xml 格式另保存，然后通过 https://app.diagrams.net 进行修改。

# 原理

通过标准的 mxGraphModel 格式生成的 xml 文件，可以在开源工具 drawio 加载后读取使用。
