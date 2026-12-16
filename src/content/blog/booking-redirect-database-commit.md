---
title: '页面说预约成功，就能确认数据库里有这条记录吗？'
description: '从跳转、成功提示和独立查询，区分一笔预约的三种验证结果。'
publishDate: 2026-12-16T17:50:00+08:00
tags: ['Java EE', 'HTTP', '数据库事务']
language: '中文'
draft: false
comment: false
---

做Java EE会议室预约时，从提交表单、看到提示，到在查询页找到刚才那条记录，这三件事很容易被当成一次检查。其实它们各自能说明的事不一样。

## 1. 跳转和写入是两件事

下面用一笔预约做示例：提交后，服务端可以返回`303 See Other`，通过`Location`让浏览器另发一次`GET`去看结果页。刷新结果页时，浏览器刷的是这次查询，不是刚才的提交。但`303`只说明下一步去哪里取页面，不证明数据库事务已经提交。

<table class="booking-proof" aria-label="对照：独立连接查到新编号才是已提交且可查的写入证据"><thead><tr><th scope="col">看到的结果</th><th scope="col">能确认什么</th></tr></thead><tbody><tr><td>跳到了查询页</td><td>浏览器完成了导航</td></tr><tr><td>显示“预约成功”</td><td>应用给出了成功提示</td></tr><tr><td>另一连接查到新编号</td><td>记录已提交且可查</td></tr></tbody></table>

<style>@font-face{font-family:TableSong;src:url(/fonts/booking-redirect-database-commit/table-song.woff)} .booking-proof{font-family:TableSong,serif;font-size:15px;line-height:1.55;background:#fcfcfb;color:#303236;border-radius:4px}.booking-proof th{color:#303236}.booking-proof th,.booking-proof td{padding:8px 9px}</style>

表里用的是同一个示例：最后一行指在同一个MySQL数据库里，用新的连接按预约唯一编号查询，隔离级别是常用的`READ COMMITTED`或`REPEATABLE READ`，不是允许读未提交数据的`READ UNCOMMITTED`。

## 2. 验收时按编号查一次

申请人姓名可以重复。我更愿意记下刚生成的预约编号，用独立连接查这一笔，再对照会议室、日期和时段。这样不会把同名申请人的旧记录，当成刚才提交的结果。应用没有显示编号时，可以在测试中用一组已知不重复的字段定位，并先确认提交前查不到。

如果只留三张课堂演示截图，我会选列表、填好的预约表单和查到新记录的结果页。截图用来讲清操作，独立连接的查询用来验证写入。这两件事不用挤进同一张图。

参考：[RFC 9110 §15.4.4：303 See Other](https://www.rfc-editor.org/rfc/rfc9110.html#section-15.4.4)、[MySQL 8.4：InnoDB事务隔离级别](https://dev.mysql.com/doc/refman/8.4/en/innodb-transaction-isolation-levels.html)。
