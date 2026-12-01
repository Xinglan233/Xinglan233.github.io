---
title: '明明保存了，为什么换个端口就读不到？'
description: '用本地预览的几个地址，说明浏览器按什么规则隔开 localStorage。'
publishDate: 2026-12-01T09:44:00+08:00
tags: ['JavaScript', '浏览器', '学习笔记']
language: '中文'
draft: false
comment: false
---

博客页头有个小细节：主题按钮会从浏览器的 `localStorage` 读取 `theme`。如果没读到值，按钮就显示「跟随系统」。[页头源码](https://github.com/Xinglan233/Xinglan233.github.io/blob/a1e4f4a23be079ba5e453a54195f848df4640250/src/components/Header.astro#L69-L99)

拿本地预览举个例子。假设我在 `http://localhost:8000/review` 保存了一项偏好。刷新还在，第二次预览换到8001端口，却只看到默认值。这不一定是没保存。浏览器按「来源」找本地存储，而HTTP地址的来源只看协议、主机和端口，不看路径、查询参数或页内锚点。[URL标准](https://url.spec.whatwg.org/#origin) · [Web Storage标准](https://html.spec.whatwg.org/multipage/webstorage.html#the-localstorage-getter)

如果在同一个浏览器配置里只给 `http://localhost:8000` 写过这个测试键，那么：

- 刷新 `/review`，或者打开同一地址下的 `/plan?tab=1#notes`，都能读到原值。
- 换成 `http://localhost:8001`，端口不同，读不到这个键。换成 `http://127.0.0.1:8000` 也一样，这次变的是主机。
- 再回到 `http://localhost:8000`，只要原来的存储还在，就能读回来。省略默认端口不算换来源，比如HTTPS显式写443和不写443是一回事。

![本地存储按来源隔开：换路径能读到原值，换端口或主机读不到原值，切回原地址可读回仍存在的原存储。](/images/blog/localstorage-origin-port/localstorage-origin-mindmap.png)

上面是按标准推导的例子，不是浏览器实测。排查时可以先看一眼 `location.origin`：要测保存和刷新，就固定原来的浏览器配置和来源。换了地址以后看到空白，先别当成数据丢了。
