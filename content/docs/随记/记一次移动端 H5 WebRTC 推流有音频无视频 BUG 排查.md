---
title: 记一次移动端 H5 WebRTC 推流有音频无视频 BUG 排查
date: 2026-11-23T11:00:23+08:00
author: LiangMingJian
---

# 摘要

现有一项目，是基于 WebRTC，并使用 Vue 编写的一个音视频互动网页。

该网页在 PC 调试时，音视频互动正常，但是在手机真机调试时（使用手机浏览器），发现问题：**远端没有手机推送的视频画面**（本端预览能看见自己的摄像头画面）。

通过控制台日志排查，发现远端其实是存在声音的、只是没有视频。视频 RTP 的 `packetsSent` 恒为 0，而音频正常。

最终经过逐层排查，最终锁定根源为——**华为手机的海思 H264 硬件编码器（`NdkVideoEncodeAccelerator` / `OMX.hisi`）只支持 Baseline profile（H264-BL），不支持 Constrained Baseline（H264-CB）；而 SRS 的 WebRTC answer 默认回 Constrained Baseline，导致视频编码器无法初始化、零帧输出。**

修复方式：**前端在 `publish()` 时用 `setCodecPreferences` 强制只推送 offer Baseline H264，让 SRS 只能返回 Baseline**。

> 该排查日志为 AI 排查后保留的日志，经本人修改优化后作为笔记使用，方便后续类似问题快速解决。

---

# 1. 背景与现象

## 现象

- 手机浏览器端在「互动讨论」模式时，本端能正常看到自己的摄像头预览画面，但是远端只能听见音频，看不见画面。
- PC 浏览器端在「互动讨论」模式同样条件时，本端和远端都能正常看见对应的摄像头预览画面。
- 手机浏览器端的控制台日志显示音频 RTP 持续发包，视频 RTP 始终不发包。

## 架构

- 前端推拉流使用的都是 **WebRTC**，调用 SRS 的 `/rtc/v1/publish` 与 `/rtc/v1/play`。
- 后端使用自建的 SRS 4 服务，提供 WebRTC 转换功能。
- 本端自己的预览画面直接读 `getUserMedia` 返回的 `MediaStream`，并不是重新拉流，因此「本端有画面」不能证明推流成功（本次排查容易误解）。

## 环境

| 项 | 值 |
|---|---|
| 推流端 | 手机 HONOR X10，HarmonyOS，Edge |
| 服务端 | SRS 4 |
| 拉流端 | Windows 10，Electron 客户端软件 |
| 网络 | 内网 |

# 2. 排查日志

## 阶段一：怀疑 ICE 不通

**假设**：ICE 候选没建立，媒体通道不通，所以没画面。

**过程**：手机端日志显示 `packetsSent` 全 0（没有发送视频数据），进一步发现浏览器 **0 ICE candidate**。一度怀疑是浏览器安全策略、STUN 缺失等。

**结论**：单独制作一个最简 HTML 文件测试 ICE，在手机模拟器发现 ICE 异常，真机上完全正常。但是真机上仍然无法看到视频画面，因此**假设证伪**，问题不在 ICE。

> 事后看，手机模拟器和真机环境差异巨大，调试测试时还是要优先真机设备。

---

**WebRTC 是怎么在浏览器中实现推流的？**

WebRTC 是浏览器唯一具有的推流操作，其必须运行在‌ HTTPS 或 LocalHost 安全上下文下，HTTP 非本地域名会直接导致 `navigator.mediaDevices` 对象未定义，完全无法启动采集流程。这是浏览器的底层安全策略，无法通过 JavaScript 代码绕过。

> 特别的，你可以临时调整浏览器配置 `chrome://flags/#unsafely-treat-insecure-origin-as-secure` 短时间的允许 HTTP 非本地域名访问音视频设备。

在获取到音视频设备权限后，浏览器遵循以下的流程，将音视频数据打包发送到对应的 WebRTC 服务器。

- **底层媒体采集**：通过调用 `navigator.mediaDevices.getUserMedia()` 从操作系统设备驱动读取原始音视频帧。
- **RTCPeerConnection 初始化与轨道绑定**：配置 STUN/TURN 服务器，同时开启 ICE 代理，遍历采集到的 MediaStream 中的音视频轨道，调用 `addTrack()` 将轨道绑定到 RTCPeerConnection，同时为每个轨道创建对应的 RTP 发送器，准备发送。
- **SDP 会话协商**：SDP 是推流双方交换通信规则的核心协议，WebRTC 本身不定义信令传输方式，因此需要使用 WebSocket 完成交换。双方交换 SDP 后，完成编解码优先级、传输参数的双向确认，推流的媒体规则正式达成。
-  **ICE 候选收集与连通性探测**：ICE 框架会自动探测所有可能的网络路径，解决 NAT 内网穿透问题，这是 WebRTC 能在复杂公网环境下通信的核心。ICE 代理会对所有候选地址配对进行连通性校验，选出延迟最低、最稳定的可用路径，当 `iceConnectionState` 变为 `connected` 时，媒体传输的底层 UDP 通路正式打通，可以传递数据。
- **音视频编码**：在通信链路打通后，便可以对音视频帧进行编码。
- **DTLS-SRTP 加密传输**：所有编码完成的数据帧会通过 DTLS 握手后加密成 SRTP 数据包，通过 UDP 协议传输，区别于 RTMP 的 TCP 明文传输，最终完成推流。

以上便是 WebRTC 的推流过程。

在本次记录中，因为本端自己的预览画面是直接读 `getUserMedia` 返回的 `MediaStream`，画面正常，因此绝无可能是因为底层媒体采集出现的问题，因此排查时，需要逐步通过**打日志**的方法，对上述链路中的每一步进行检查。最终 AI 在链路 ICE 候选收集发现了 **0 ICE candidate** 的问题，所以第一步便怀疑这个，然后进行验证。

---

## 阶段二：锁定「视频编码器零输出」

因为 ICE 正常，因此排除了网络问题，但**视频仍然没画面**。此时观察到日志给出了一个关键信号：

```
[SRS推流][stats] outbound-rtp: [
  {"kind":"audio","packetsSent":95,"bytesSent":6419},
  {"kind":"video","packetsSent":0,"bytesSent":0,"framesSent":0,
   "framesEncoded":0,"keyFramesEncoded":0,
   "qualityLimitationReason":"none","codec":"video/H264"}
] iceConn=connected conn=connected
```

1. **音频正常**：`packetsSent` 95 持续增长（Opus 软编，不受影响）；
2. **视频零帧**：`framesEncoded=0`、`packetsSent=0`（没有编码）；
3. **`qualityLimitationReason="none"`**：排除 CPU / 带宽限制。

到这里，问题收敛为：**视频帧不是发不出去，而是视频编码器根本没产出帧。**

## 阶段三：排除「无 H264 编码器」

**假设**：Edge Android 没有 H264 编码器，而 SRS 只接收 H264，因此导致编码器无法启动，没有开启视频编码。

**过程**：打印浏览器编码能力：

```
[SRS推流][能力] 浏览器支持的视频编码器: [
  "video/VP8","video/VP9","video/AV1",
  "video/H264(...profile-level-id=420032)",
  "video/H264(...profile-level-id=4d0032)",
  "video/H264(...profile-level-id=640032)",
  "video/H264(...profile-level-id=42e032)"
]
```

**结论**：浏览器明确支持 H264（四个 profile 齐全），**假设证伪**，Edge Android 是带 H264 编码器的，那为什么没有启动呢？

## 阶段四：排除「协商落空」

**假设**：H264 协商没正确落到 sender 上。

**过程**：打印 sender 协商后的参数：

```
[SRS推流][sender] video encodings= [{"active":true,...}]
[SRS推流][sender] video codecs= [
  {"mimeType":"video/H264","sdpFmtpLine":"...profile-level-id=42e01f","payloadType":118},
  {"mimeType":"video/red","payloadType":122}
]
```

`active=true`、codecs 正确协商出 H264（payload 118）。**配置层面全部正常**，但 `encoderImplementation` 始终是 `undefined`——编码器实例从未被创建。

**所有「配置」检查都对，但编码器就是不起来**。

## 阶段五：loopback 测试页

会不会是编码器用不了呢？带着这个疑问，同时为了排除所有环境影响，使用纯 HTML+Javascript 写了一个 **loopback 测试页**，单独测试 `RTCPeerConnection`，**完全不经过 SRS**，使用 `setCodecPreferences` 强制指定 codec，直接看编码器能否产帧。

| 强制编码 | encoder | framesEncoded | 结论 |
|---|---|---|---|
| H264（全部） | `NdkVideoEncodeAccelerator(OMX.hisi...)` | 59→299 持续增长 | 硬编码正常 |
| VP8 | `libvpx` | 58→538 持续增长 | 软编码正常 |

**结果表明，编码器正常可用，硬编码和软编码都正常！**

## 阶段六：profile 对比

为什么单独测试时编码正常，但是放到项目里面就编码不正常呢？两者的协商的时候会不会有什么不同？

把 loopback（成功）和真实推流（失败）的协商结果并排对比，**发现唯一实质差异**：

| 场景 | 协商出的 H264 profile | 结果 |
|---|---|---|
| loopback | `42001f`（**Baseline**） | 正常产帧 |
| SRS answer | `42e01f`（**Constrained Baseline**） | 零帧 |

可以看见，两者 profile 的 `iop` 字节有差异：Baseline 是 `42 00`，Constrained Baseline 是 `42 e0`。

问题会不会就是这个呢？为了验证，在扩展测试 loopback 页加了两个针对性按钮：

| 强制测试 | encoder | framesEncoded |
|---|---|---|
| H264-CB（`42e0`，Constrained Baseline） | `undefined` | 恒 0 |
| H264-BL（`4200`，Baseline） | `NdkVideoEncodeAccelerator(OMX.hisi...)` | 持续增长 |

**最终结论**：这台机器的硬编码仅支持 Baseline，拒绝 Constrained Baseline。

> 得到结论时，我想起了 HONOR X10 的芯片是海思的麒麟芯片，那有没有可能是因为这个芯片不像其他 ARM 芯片一样支持 Constrained Baseline 呢？这个问题并没有深究。

# 3. 根因分析

## profile-level-id

在 WebRTC 推流下，‌Baseline‌ 特指 H.264 编码的‌ Baseline Profile（基线档次）‌，是 WebRTC 场景下最常用的视频编码配置子集。

而 `profile-level-id` 是 SDP 协商中用来指示编码器选型的关键字段，其是一个 6 位十六进制字符（3 字节）。

| 字节 | 名称 | 含义 |
|---|---|---|
| `42` | `profile_idc` | profile 类型（`0x42`=66 即 Baseline） |
| `00`/`e0` | `profile_iop` | 约束标志（constraint_set flags） |
| `1f`/`32` | `level_idc` | 级别（分辨率 / 码率上限） |

BL 和 CB 都属于 Baseline 家族（`profile_idc=42`），差别只在 `profile_iop`：

- **Baseline（BL）**：`42 00 xx`，无额外约束；
- **Constrained Baseline（CB）**：`42 e0 xx`，`constraint_set1_flag=1`，承诺禁用 **FMO / ASO / 冗余 slice** 三个可选特性。

## 为什么「支持 BL」却「不支持 CB」

这很违反直觉，因为 CB 是 BL 的子集，理论更简单，根因怀疑在**硬编固件的注册粒度**：

1. 海思 H264 硬编固件向系统上报能力时，**只注册了 `profile_iop=00`（完整 Baseline）这一种配置**，没有注册 `42e0` 这套配置；
2. Chromium 软件层的 `getCapabilities` 报出 4 个 H264 profile，是「内核理论能力」，**不等于底层硬编固件每种都真能初始化**；
3. WebRTC 按 SRS 回的 `42e0` 去初始化编码器时，海思固件查不到匹配配置 → 初始化失败 → `encoderImplementation=undefined`、`framesEncoded=0`。

# 4. 修复方案

在 `srsClient.js` 的 `publish()` 里，对 video transceiver 修改 `setCodecPreferences`，强制只发送 Baseline H264 offer，让 SRS 只能返回 Baseline：

```js
const videoTransceiver = pc.addTransceiver("video", { direction: "sendonly" });
try {
  const vcaps = RTCRtpSender.getCapabilities("video");
  const baselineH264 = (vcaps.codecs || []).filter(c =>
    c.mimeType === "video/H264" &&
    (c.sdpFmtpLine || "").indexOf("profile-level-id=4200") >= 0
  );
  if (baselineH264.length) {
    videoTransceiver.setCodecPreferences(baselineH264);
  }
} catch (e) {
  // console.log(e)
}
```
