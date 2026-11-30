---
title: '同样的键值，为什么读档后的哈希会变？'
description: '用AUE的一次存档恢复修复，看看对象属性的键序如何改变状态哈希。'
publishDate: 2026-11-30T10:54:00+08:00
tags: ['JavaScript', '开源', 'AUE']
language: '中文'
draft: false
comment: false
---

读档前后，两个对象都存着 `slide: 3` 和 `drift: 2`，状态哈希却不同。AUE的[一次存档恢复修复](https://github.com/ArknightsDevs/Arknights-Universal-Engine/pull/91)让我注意到，问题其实发生在更早的时候：把一个属性设成 `undefined`，并不等于把它删掉。

### 1. 看起来没有值，其实属性还在

先建一个对象 `live = { slide: 1 }`，再设 `live.slide = undefined`。这时 `Object.keys(live)` 仍能看到 `slide`。但是用JSON保存再读回来，恢复侧拿到的是空对象，因为JSON会省略对象里值为 `undefined` 的属性。

下面用[AUE v0.1.4的状态哈希函数](https://github.com/ArknightsDevs/Arknights-Universal-Engine/blob/v0.1.4/packages/sim/src/hash.js#L48)跑了一个缩小版例子。它会跳过值为 `undefined` 的字段，所以在这个例子里，两边刚恢复时的哈希一样，都是 `3506336529`。只看这一步，问题还看不出来。

### 2. 再写两次，顺序就不同了

在两个对象上都先写 `drift = 2`，再写 `slide = 3`。运行侧的 `slide` 一直在，重新赋值不挪位置。恢复侧原本没有 `slide`，它是在 `drift` 之后新增的。

| 对象 | Object.keys顺序 | 状态哈希 |
| --- | --- | --- |
| 运行侧 | `[slide, drift]` | `1596441695` |
| 恢复侧 | `[drift, slide]` | `931497483` |

![运行侧和恢复侧的键序与哈希对照，以及删除属性后的结果。](/images/blog/aue-snapshot-key-order/aue-snapshot-mindmap.png)

这里用的是普通字符串键。这个状态哈希按枚举顺序处理字段的键和值，不是直接对JSON字符串求哈希，也不是仓库里会排序的内容哈希。两边的键值没变，但送进哈希函数的次序变了。

### 3. 真要清掉，就删掉属性

如果清理时用 `delete live.slide`，两边从同样的空对象状态出发。再依次写入 `drift` 和 `slide`，键序都变成 `[drift, slide]`，哈希也都得到 `931497483`。

这次只实跑了原版本的哈希函数和合成对象，不是重跑整场模拟。原PR在推移结束时删除`slide`，没有改推移数值或结算时机，也没有承诺跨版本复播兼容。真正的位移场景可以看[AUE v0.1.4的回归测试](https://github.com/ArknightsDevs/Arknights-Universal-Engine/blob/v0.1.4/packages/sim/test/snapshot-displacement.test.js)。我记下的一点是：测存档恢复，不光要比较读回来那一刻，还得让两边按相同顺序再走几步。
