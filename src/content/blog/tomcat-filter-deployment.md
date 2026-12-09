---
title: '编译明明通过了，为什么Tomcat连页面都打不开？'
description: '从一个过滤器部署报错，区分Java编译依赖和Tomcat运行时提供的接口。'
publishDate: 2026-12-09T19:37:00+08:00
tags: ['Java EE', 'Tomcat', 'Servlet', '类加载']
language: '中文'
draft: false
comment: false
---

## 1. Tomcat启动了，应用却没部署

旧教程里的过滤器能编译，浏览器却打不开应用里的页面。往部署日志里看，比404更有用的一行是 `NoClassDefFoundError: javax/servlet/Filter`。这是精简后的示意，只保留了关键异常。Tomcat进程启动和这个Web应用部署成功，是两件事。

## 2. 编译器和容器看到的类不同

编译时，项目依赖里有旧Servlet API，编译器认得 `javax.servlet.Filter`，就可以生成字节码。部署时，Tomcat 11提供的是Jakarta Servlet API。旧过滤器的字节码仍引用原来的接口，容器加载它时找不到那个类。Servlet规范要求应用启动时就初始化配置的过滤器，所以还没等到第一条请求，错误就出现了。

## 3. 两个Filter同名，不是同一个接口

对Java来说，`javax.servlet.Filter` 和 `jakarta.servlet.Filter` 是两个类型。把旧JAR塞进服务器，也不会让旧接口的实现变成新接口的实现。这个例子中，应把过滤器用到的Servlet类型迁到 `jakarta.servlet`，让项目编译依赖与容器版本一致，再重新构建和部署。不要顺手替换所有 `javax.*`，比如 `javax.sql` 不在这次迁移范围里。

![思维导图：从Tomcat部署现象、编译与运行时依赖、Filter接口到页面验证。](/images/blog/tomcat-filter-deployment/tomcat-filter-mindmap.png)

## 4. 先看部署，再测页面

先确认应用部署成功，再打开JSP，提交一段中文看看能不能原样回显。这一步能确认页面跑通，但不能单凭回显断定是过滤器设对了编码。比如GET表单的查询参数，Tomcat 11默认就用UTF-8解码。若要验证过滤器对请求体编码的作用，可以用同一个POST表单做对照，只切换过滤器是否启用，并确保启用时在首次读取参数前设置编码。[Tomcat 11配置参考](https://tomcat.apache.org/tomcat-11.0-doc/config/http.html#Common_Attributes)

参考：[Tomcat迁移指南](https://tomcat.apache.org/migration-10.html#Specification_APIs)、[Tomcat 11类加载文档](https://tomcat.apache.org/tomcat-11.0-doc/class-loader-howto.html)、[Servlet 6.1部署规范](https://jakarta.ee/specifications/servlet/6.1/jakarta-servlet-spec-6.1#web-application-deployment)。
