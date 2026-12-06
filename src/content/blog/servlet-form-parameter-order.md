---
title: '表单明明选了完整，为什么收到的是精简？'
description: '同名参数同时出现在提交地址和表单时，Servlet按什么顺序读取？'
publishDate: 2026-12-06T16:30:00+08:00
tags: ['Java EE', 'Servlet', '表单参数']
language: '中文'
draft: false
comment: false
---

一个预览页有「精简」和「完整」两种布局。表单里选了完整，服务端用 `request.getParameter("layout")` 读出来的却是 `compact`。先别改下拉框，看看提交地址上有没有也写了一个 `layout`。

## 1. 同一个名字出现了两次

假设表单这样提交：

```http
POST /preview?layout=compact HTTP/1.1
Content-Type: application/x-www-form-urlencoded

layout=full
```

一次请求确实带了两个值。地址末尾的 `layout=compact` 在查询字符串里，表单选中的 `layout=full` 在请求体里。这里先不考虑提前读取请求体的代码，只看Servlet正常解析这次表单提交的结果。

## 2. Servlet先放地址里的值

按[Servlet 6.1规范](https://jakarta.ee/specifications/servlet/6.1/jakarta-servlet-spec-6.1#http-protocol-parameters)，解析这种表单POST时，查询字符串和表单请求体的参数会合在一起，查询字符串的值排在前面。这里的 `layout` 得到的是 `["compact", "full"]`，并不是后一个值把前一个覆盖掉了。

## 3. 读一个和读全部是两回事

```java
request.getParameter("layout");       // "compact"
request.getParameterValues("layout"); // ["compact", "full"]
```

`getParameter` 只取第一个。换成 `getParameterValues` 能把两个都看见，却不会替你决定哪个才是表单真正想传的值。我对照了[Tomcat 11.0.27源码](https://github.com/apache/tomcat/blob/11.0.27/java/org/apache/catalina/connector/Request.java#L2861-L2895)，它也先解析查询参数，再处理这种表单请求体。上面的结果是按规范和源码推出来的，不是这次运行Tomcat的实测输出。

![思维导图：查询参数排在表单参数前，getParameter取第一个值，getParameterValues返回全部。](/images/blog/servlet-form-parameter-order/servlet-form-parameter-order.png)

## 4. 只让一个地方决定布局

如果布局只由下拉框决定，直接把提交地址改成 `/preview`，不要在地址上再写一份默认值。这样表单选择完整时，`layout` 就只有 `full`。如果有意让用户多选，比如一次勾选多个栏目，再用 `getParameterValues` 读整组。排查这类问题时，我会先看提交地址和请求体各传了什么，再看读取的方法。
