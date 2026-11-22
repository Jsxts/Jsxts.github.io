---
title: '仓库上传与打tag'
date: 2026-11-22T19:37:43+08:00
draft: false
math: true
author: "Jsxts"
description: ""
summary: ""
tags: []
categories: []
showToc: true
TocOpen: false
hidemeta: false
comments: false
---

记录如何上传多个版本到仓库。（上传到 blog 的方法在第一篇博客里已经有了）

## 仓库创建

先在 github 里面新建一个仓库。

然后在本地找到要上传的文件夹（比如叫做 `folder`），最好单独开一个文件夹包住这个文件夹方便上传之后是一整个文件夹（现在变成 `tmp/folder`）。

在 `tmp` 位置打开 cmd，依次执行以下指令：

- `git init`。

- `git add ./folder`。

- `git commit -m "你想为这个版本写的注释"`。

-  `git remote add origin （你的 github 仓库网址.git，例如https://github.com/Jsxts/codes.git）`

- `git push origin main`。

这样就完成了第一次推送。

## 后续日常推送

在 `tmp` 位置打开 cmd，依次执行以下指令：

- `git add ./folder`。

- `git commit -m "你想为这个版本写的注释"`。

- `git push`。

## 打 tag

在有多个版本的时候使用打 tag。

在 `tmp` 位置打开 cmd，依次执行以下指令：

- `git tag -a v1.0.0 -m "tag注释"`。

- `git push origin v1.0.0`。

之后到 github 上面点 tags 就可以看到自己不同版本的内容。

## 一些指令

在 `tmp` 位置打开 cmd：

- `git tag`：列出所有 tag。

- `git show (tag 名字)`：查看该 tag 的信息。

- `git remote -v`：显示关联的远程仓库网址。

以后对 github 有更深入的了解之后再加更。
