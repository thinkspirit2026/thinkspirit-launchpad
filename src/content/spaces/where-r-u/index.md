---
title: "Where R U"
author: "airline233"
tagline: "WHERE R U？你现在在哪上课！"
stage: building
tags: [Next.js, TypeScript, Bootstrap, Prisma, SQLite]
accent: blue
updated: "2026-12-19"
example: false
cover: ./sketch.svg
repo: https://github.com/airline233/where-r-u
demo: https://where-r-u.nuist.al233.cn
---

## 我想解决什么问题

快速找到某人现在在上课的教室！

## 首版只做这些

根据学号，查本地库找到他的具体班级
教务全校课表，查班级课表
一般来说一个班，一个时间段都是同一门课。而教务又有教学班的选课名单导出...
那么遍历！

## 一条完整的使用路径

打开页面 -> 输入学号 -> 查询！

## 技术与数据

- 前端：Next.js、React、Bootstrap、Axios 异步请求
- 后端：Next.js
- 数据库：SQLite + Prisma
- 核心数据：学号-行政班
- 查询默认使用固定 mock 数据；显式设置 `mock=false` 后使用真实接口。

## 草图

[![草图](./sketch.svg)](./sketch.svg)

## 下一步与想问的问题

已完工。线上用的是 mock 数据。

## 说明

手写部分：后端所有代码（除mock部分是gpt干的）

前端为 100% gpt生成的简单表单查询单页，基于 Bootstrap