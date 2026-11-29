---
title: '同一个Range，为什么GET是206，HEAD却是200？'
description: '用卫戍协议的一次静态资源修复，区分GET字节范围、HEAD元数据和ETag条件请求。'
publishDate: 2026-11-29T19:51:00+08:00
tags: ['HTTP', '计算机网络', '卫戍协议']
language: '中文'
draft: false
comment: false
---

之前给卫戍协议修静态资源接口时，我遇到了一个看起来挺合理的返回值：一个10字节的测试音频，请求头写了 `Range: bytes=0-0`，服务器就回了206。问题在于，我发的是HEAD，不是GET。

### 先看方法，再看Range

`bytes=0-0`指从第0字节取到第0字节，两端都算，所以正好是1字节。对支持字节范围的这个接口，GET返回206，带上 `Content-Range: bytes 0-0/10`，正文确实只有1字节。

HEAD看的是另一件事。它拿的是一次对应GET的响应信息，但不传正文。[RFC 9110的HEAD定义](https://www.rfc-editor.org/rfc/rfc9110.html#section-9.3.2)和[Range规则](https://www.rfc-editor.org/rfc/rfc9110.html#section-14.2)放在一起看就清楚了：这里只给GET定义了范围处理，HEAD上的Range应该忽略。这个例子里HEAD回200，`Content-Length: 10`描述的是不分段时对应的GET会返回多长的正文。这次HEAD实际传了多少正文？0字节。

### 修完之后，四个请求怎么看

以下是原PR里无压缩的10字节测试文件。前两行发的是同一个Range，区别只是方法：

| 请求 | 状态 | 正文字节数 |
| --- | --- | --- |
| GET + `Range: bytes=0-0` | 206 | 1 |
| HEAD + `Range: bytes=0-0` | 200 | 0 |
| GET + `Range: bytes=10-` | 416 | 不计入本例对照 |
| HEAD + `Range: bytes=10-` | 200 | 0 |

![同一个10字节文件在GET字节范围、HEAD字节范围和HEAD条件请求下的三种回应。](/images/blog/http-head-range/http-head-range-mindmap.png)

第10字节已经越界，因为10字节文件的最后一个字节下标是9。GET在这个接口会返回416，但HEAD既然不处理Range，就不会因为这个范围越界而报416。另一个容易混的地方是缓存：HEAD忽略Range，并不忽略[`If-None-Match`](https://www.rfc-editor.org/rfc/rfc9110.html#section-13.1.2)。ETag匹配时，这里的HEAD仍然可以返回304，而且一样没有正文。

这次[修复#649](https://github.com/sganggs/Stronghold-Protocol/pull/649)随v0.3.0发布。原PR补了7个回归用例，19项定向测试通过，完整CI当时并非全绿。这里说的是那次接口测试，不是新的浏览器播放测试。

记这个问题不用背一串状态码，可以把三个问题拆开：这是什么方法？这个请求头对它生效吗？响应里真的发了多少正文？按这个顺序看，`Content-Length: 10`和空正文就不矛盾了。
