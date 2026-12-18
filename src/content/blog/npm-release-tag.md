---
title: 'GitHub已经发版，为什么npm还要查一次？'
description: 'GitHub Release、npm上的具体版本和latest标签回答的是三个不同的问题。拿rea-agents 7.2.0走一遍。'
publishDate: 2026-12-18T17:12:00+08:00
tags: ['npm', '开源', '版本发布']
language: '中文'
draft: false
comment: false
---

12月17日核对rea-agents的新版本时，[GitHub发布页](https://github.com/morluto/rea/releases/tag/rea-agents-7.2.0)上已经有7.2.0。这个数字能回答“GitHub上发了哪个版本”，但npm会不会默认选中它，还得去npm看一眼。

## 1. 三处都能看到版本号，但含义不同

GitHub Release关联的是仓库里的Git标签。npm注册表单独保存包和各个已发布版本，`latest`只是指向其中一个版本的标签。要查“这个版本发了吗”和“默认会选到它吗”，不是查同一个字段。

<table class="release-check" aria-label="12月17日的核对结果：GitHub已有7.2.0的发布记录，npm上可查到7.2.0，npm的latest也指向7.2.0"><caption>12月17日核对结果</caption><thead><tr><th scope="col">查询入口</th><th scope="col">能确认什么</th><th scope="col">结果</th></tr></thead><tbody><tr><th scope="row">GitHub Release</th><td>仓库有该版本的发布记录</td><td>7.2.0</td></tr><tr><th scope="row">npm指定版本</th><td>注册表能查到该版本</td><td>7.2.0</td></tr><tr><th scope="row">npm的latest</th><td>默认标签当前选中哪版</td><td>7.2.0</td></tr></tbody></table>

<style>@font-face{font-family:ReleaseSong;src:url(/fonts/npm-release-tag/release-song.woff) format('woff');font-display:swap}table.release-check{display:table;width:100%;table-layout:fixed;border-collapse:collapse;background:#fdfdfb;color:#303236;font:16px/1.55 ReleaseSong,serif;font-variant-numeric:tabular-nums}table.release-check caption{font:inherit;color:#303236;background:#fdfdfb;text-align:left;padding:12px 10px 6px}table.release-check th,table.release-check td{color:inherit;font:inherit;padding:9px 5px;text-align:left;vertical-align:middle;border-bottom:1px solid #d5dade}table.release-check th:first-child{width:32%;padding-left:10px}table.release-check th:last-child,table.release-check td:last-child{width:24%;text-align:right;padding-right:10px}table.release-check thead th{border-bottom-color:#8b999f}table.release-check tbody tr:last-child{background:#eef4f6}</style>

## 2. 指定版本查得到，不代表默认会选到

举个例子：包的7.2.0已经发布，但维护者暂时让`latest`停在7.1.0。此时，指定7.2.0能在注册表查到；按npm的默认标签选版本，拿到的却还是7.1.0。这里没有矛盾。前者查的是“有这个版本吗”，后者查的是“标签现在指到哪”。

`latest`也不是把所有版本号排序后自动取最大的那个。npm允许给版本另设标签，例如把还在试用的新版本指给`next`，而把`latest`留在稳定版本。

## 3. 不安装，先查两次

这两个命令只查询版本元数据，不安装包：

- 查指定版本：`npm view rea-agents@7.2.0 version`。
- 查默认标签：`npm view rea-agents@latest version`。

也可以直接对照[指定版本](https://registry.npmjs.org/rea-agents/7.2.0)和[默认标签](https://registry.npmjs.org/rea-agents/latest)返回的`version`字段。12月17日这两处都显示7.2.0，所以能确认当时npm既有该版本，也把`latest`指向了它。**这项检查只确认注册表的选择，不等于在本机安装或运行过。**

参考：[npm view](https://docs.npmjs.com/cli/v11/commands/npm-view/)、[npm dist-tag](https://docs.npmjs.com/cli/v11/commands/npm-dist-tag/)。
