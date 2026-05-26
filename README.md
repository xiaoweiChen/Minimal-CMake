# CMake 极简指南

*掌握 CMake 精髓，打造属于自己的库与应用程序*

<a href=""><img src="cover.png" height="256px" align="right"></a>

* 作者：Tom Hulton-Harrop
* 译者：陈晓伟
* 版本: 2024年9月

> [!IMPORTANT]
> 翻译是译者用自己的思想，换一种语言，对原作者想法的重新阐释。鉴于我的学识所限，误解和错译在所难免。如果你能买到本书的原版，且有能力阅读英文，请直接去读原文。因为与之相较，我的译文可能根本不值得一读。
>
> — 云风，开发者修炼之道第2版译者

## 本书概述

《CMake 极简指南》将带你一步步地创建 CMake 项目。作者凭借自己在游戏和引擎开发领域的独到经验，精心打造了多个引人入胜的示例，向你展示如何利用 CMake 构建复杂的软件。本书的各个章节循序渐进地引入新概念，每一章都建立在前一章的基础上。在阅读过程中，你将从一个简单的控制台应用程序开始，最终完成一个功能完备的窗口化应用。

这本书将帮助你打下坚实的 CMake 基础，并让你在未来的项目中受益匪浅。你将学会如何集成现有的软件库来增强应用程序的功能，如何构建可复用的库与他人分享，以及如何同时管理跨 macOS、Windows 和 Linux 等多个平台的开发工作。此外，你还会了解到 CMake 如何协助进行测试，以及如何打包你的应用程序以便分发。

本书的宗旨是不用 CMake 的所有庞杂知识把你“淹没”，而是专注于最相关、最重要的部分，帮助你快速上手并投入实际开发。

读完本书后，你将成为一名自信的 CMake 使用者，并获得构建与分享属于你自己的库及应用程序所需的技能与经验。

### 主要内容

* 通过精简高效的 CMake 配置，轻松实现跨平台构建

* 跟随经验丰富的游戏与引擎开发者，学习 CMake 最强大的功能，让软件开发事半功倍

* 结合循序渐进的指导、实战示例和可运行的代码，从零开始创建并分发你的应用程序

### 学习要点

- 搭建项目环境，实现无缝的跨平台开发

- 集成外部库，为你的项目增添更多功能

- 创建并分享可复用的代码库

- 管理复杂的软件依赖项，提升项目的可维护性

- 高效地打包和分发应用程序

- 利用顶尖工具来优化你的 CMake 工作流

- 探索各类资源，保持持续学习和进步

## 适读人群

如果你是精通 C、C++、Swift、Objective-C 或 C# 的程序员，并且对跨平台开发和开源软件充满热情，那么这本书就是为你量身打造的。扎实掌握 CMake 能帮助你更高效地利用和创建开源库及应用程序。

阅读本书不需要你事先了解 CMake，但如果你熟悉命令式编程语言（尤其是 C 和 C++），将会大有裨益。此外，虽然具备基本的终端操作基础会更有优势，但书中也提供了详尽的环境搭建指南，手把手带你搞定 Windows、macOS 和 Linux (Ubuntu) 系统上的配置工作。

## 作者简介

Tom Hulton-Harrop 是一位拥有超过 10 年游戏及引擎开发经验的软件开发人员。他的职业生涯始于 2011 年，当时他在艺电（Electronic Arts）参与《极品飞车》系列赛车游戏的开发工作。2014 年，他加入了 Fireproof Games，期间参与了《迷室3》（The Room Three）以及一款鲜为人知的 VR 游戏《欧米茄特工》（Omega Agent）的开发。在一家名为 Glowmade 的小型初创公司短暂工作后，Tom 加入了亚马逊，成为 Lumberyard 游戏引擎团队的一员（该团队后来演变为 Open 3D Engine）。在此期间，Tom 对开源开发产生了浓厚的兴趣，并开始在 GitHub 上分享多个业余项目。正是这段经历让 Tom 接触到了 CMake，他也逐渐开始领略到这款工具的强大与简洁。目前，Tom 在一家名为 Amutri 的初创公司工作，致力于为工程、制造和照明领域的客户提供 3D 体验解决方案。

## 本书相关

* Github翻译地址：https://github.com/xiaoweiChen/Minimal-CMake

> [!NOTE]
> 译版在Release中提供生成好的PDF文件以供下载，若需要其他格式请自行安装第三方工具(比如：Calibre)进行转换

> [!TIP]
> 译文的LaTeX 环境配置：https://www.cnblogs.com/1625--H/p/11524968.html
>
>  * 禁用拼写检查：https://blog.csdn.net/weixin_39278265/article/details/87931348
>
>  * 使用xelatex构建时需要添加`-shell-escape`和`-8bit`选项，例如：
>
>    `xelatex -synctex=1 -interaction=nonstopmode -shell-escape -8bit "book".tex`
>
>  * 为了内容中表格和目录索引能正常生成，至少需要连续构建两次
>
>  * Latex中的中文字体([思源宋体](https://github.com/notofonts/noto-cjk/releases))和英文字体([Hack](https://github.com/source-foundry/Hack-windows-installer/releases/tag/v1.6.0))，需要安装后自行配置。如何配置请参考主book/css.tex顶部关于字体的信息。
>
> vscode中配置LaTeX：https://blog.csdn.net/Ruins_LEE/article/details/123555016
