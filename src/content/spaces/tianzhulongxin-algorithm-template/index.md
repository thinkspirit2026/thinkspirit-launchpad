---
title: "ALGORITHM PROBLEM TEMPLATE"
author: "26计科林明睿"
tagline: "把自己默写过的 C++ 模板，做成能搜能复制的在线库"
stage: shipped
tags: [Node.js, TypeScript, NestJS, SQLite]
accent: blue
updated: "2026-11-30"
repo: https://github.com/tianzhulongxin/algo-templates
example: false
---

## 我想解决什么问题

现在算法选手的题目是越做越多，遇到这么多的模板，我有时会烦恼应该怎么把它们归纳起来呢？所以我决定给自己创建一个模板归纳平台，随时查看，随时记录。

## 首版只做这些

- 一个简洁的 UI 界面
- 新增一个模板记录，标题不能为空
- 能够删减模板记录
- 暂不做：多人使用

## 一条完整的使用路径

1. 用户打开页面 → 前端请求模板列表 → 页面渲染成卡片。
2. 用户输入标题和内容 → 点保存 → 前端校验标题非空 → 提交给后端 → 后端存库 → 页面把新记录插到列表顶部。
3. 删除：勾选记录 → 调用对应接口 → 后端处理 → 页面更新列表。

（接口名和数据格式还没定，见下节。）

## 技术与数据

- 前端：html,css,javascript。
- 后端：Node.js，nest.js。
- 数据库：SQLite。
- 核心字段：（ id、title、content、tags、category、description、createAT、source）。

## 下一步与想问的问题

- [ ] 加入自己默写过的 ACM 模板（并查集、Dijkstra、线段树等）
- [ ] 代码语法高亮
## 一点小总结
- 网站已经通过阿里云服务器部署完成，大家可以去网站上看看，比较简洁，这网站是我让DeepSeek给我一个从0开始构建网站方案我自己手敲出来的，代码都是DeepSeek给出来的，我没有直接复制，我只学了Javascript和Tyepscript，html也在里面有顺便学了一点。网站的数据是可持久化的，这也是我和DeepSeek改来改去的一点结果吧。这算是对这段时间的一点结尾吧，这个网站我可能以后还要继续进行优化改良，打算长久使用。服务器目前只开放了 HTTP（IP:3000），没有 HTTPS，所以展厅的 demo 字段留空。站点实际地址是 http://47.93.131.189:3000。
