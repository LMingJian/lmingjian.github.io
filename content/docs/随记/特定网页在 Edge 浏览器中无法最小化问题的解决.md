---
title: 特定网页在 Edge 浏览器中无法最小化问题的解决
date: 2026-12-14T10:22:33+08:00
author: LiangMingJian
---

# BUG 描述

现有一个使用了 Vue3 开发的 A 网页系统，在调试时，使用 Edge 浏览器访问。出现点击浏览器最小化按钮后，浏览器又立即弹出的问题，无法在 A 网页开启时最小化浏览器。

在测试时，发现切换标签页，不保留在 A 网页系统时，浏览器最小化正常。

另外还发现，更换电脑后，在不同版本的 Edge 浏览器中，不会复现这个问题，在 A 网页系统时，浏览器能最小化。

# 解决修复

通过 AI 无法排查出问题。通过 Bing 描述现象搜索后，找到以下链接：

[ 浏览器无法最小化，点击最小化后又会自己弹出来 ](https://learn.microsoft.com/zh-cn/answers/questions/5792001/question-5792001)

[ vue3项目edge浏览器无法最小化问题排查 ](https://www.cnblogs.com/misillas/p/19614838)

[ Vue 下，修复 Edge 浏览器窗口最小化后立即恢复的问题 ](https://wiki.4ading.com/vue/trouble/edge-minimize-problem/)

依据上面链接的介绍，这是因为 Vue Router 和新版 Egde 的兼容性问题：

1. 当页面可见性发生变化时，Edge 会触发 `visibilitychange` 事件
2. Vue Router 会监听此事件，在页面隐藏时调用 `history.replaceState()` 或 `history.pushState()` 来保存滚动位置等状态
3. Edge 在 `visibilitychange` 事件处理函数中检测到 `history` API 调用时，会错误地触发"页面激活"机制
4. 导致最小化的窗口被立即强制恢复

找到问题就容易解决了。依据上述文档中的描述，采用最简单的方法，直接降低 Vue Router 版本来修复这个问题。

```
vue-router@4.5.0
```
