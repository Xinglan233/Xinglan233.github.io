---
title: '写入超了配额，为什么还留下一个文件？'
description: '从一次Linux磁盘配额报错，区分磁盘剩余空间、账号配额和没有写完的文件。'
publishDate: 2026-12-10T16:04:00+08:00
tags: ['操作系统', '文件系统', '磁盘配额']
language: '中文'
draft: false
comment: false
---

## 1. 60 MiB没写完
做操作系统实验时，账号的磁盘配额上限是50 MiB。我试着写一个60 MiB的文件，终端报了 `Disk quota exceeded`。再看目录，文件还在，大小约49 MiB。

## 2. 磁盘空间和个人配额
`df`看的是文件系统还剩多少空间，`quota`看的是账号用了多少、还能用多少。分区就算还有空间，账号的配额到了，写入也可能失败。Linux用 `EDQUOT` 表示磁盘块配额用尽，用 `ENOSPC` 表示设备没有空间供这次写入。

## 3. 前面写进去的不会自动撤销
一个大文件通常分多次写。前几次写进去了，后面才撞到配额，失败不会自动撤销前面的写入。约49 MiB是这次留下的文件大小，不等于账号正好只用了49 MiB。

![思维导图：写入现象、磁盘空间与配额、残留文件和排查顺序。](/images/blog/disk-quota-partial-write/disk-quota-partial-write-mindmap.png)

## 4. 别只看文件在不在
我会先看命令有没有成功，再核对输出大小。碰到配额报错就查 `quota`，怀疑分区空间不足就查 `df`。确认输出只是没写完的残留，再清理或重写，别把它当成一份完整的结果。

参考：[Linux write(2)](https://man7.org/linux/man-pages/man2/write.2.html) · [quota(1)](https://man7.org/linux/man-pages/man1/quota.1.html) · [df(1)](https://www.man7.org/linux/man-pages/man1/df.1.html)
