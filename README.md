# Minimal CMake

*Learn the best bits of CMake to create and share your own libraries and applications*

<a href=""><img src="cover.png" height="256px" align="right"></a>

* 作者：Tom Hulton-Harrop
* 译者：陈晓伟
* 版本: 2024年9月

> [!IMPORTANT]
> 翻译是译者用自己的思想，换一种语言，对原作者想法的重新阐释。鉴于我的学识所限，误解和错译在所难免。如果你能买到本书的原版，且有能力阅读英文，请直接去读原文。因为与之相较，我的译文可能根本不值得一读。
>
> — 云风，开发者修炼之道第2版译者

## 本书概述

Minimal CMake guides you through creating a CMake project one step at a time. The book utilizes the author's unique expertise in game and engine development to craft compelling examples of how CMake can be used to build complex software. The chapters introduce concepts gradually, each one building on the last. Throughout the course of the book, you will progress from a simple console application all the way through to a full windowed app.

The book will help you build a strong foundation in CMake that will translate to future projects. You'll learn how to integrate existing software libraries to enhance your app's functionality, how to build reusable libraries to share with others, and how to manage developing for multiple platforms simultaneously, including macOS, Windows, and Linux. You'll also find out how CMake facilitates testing and how to package your application ready for distribution.

The book aims to not overwhelm you with everything there is to know about CMake. Instead, it focuses on the most relevant and important parts that will help you become productive quickly.

By the end of this book, you will be a confident CMake user and will have gained the skills and experience to build and share your own libraries and applications.

### 主要内容

* Unlock efficient cross-platform builds with streamlined CMake setups

* Learn CMake's most powerful features for streamlined software development from a seasoned game and engine developer

* Create and distribute an application with step-by-step instructions, practical examples, and working code

### 学习要点

- Set up projects for seamless cross-platform development

- Integrate external libraries to enhance your project's functionality

- Create and share reusable libraries

- Manage complex software dependencies for improved maintainability

- Package and distribute applications efficiently

- Utilize top tools to streamline your CMake workflow

- Explore resources for continuous learning

## 适读人群

If you are a programmer skilled in C, C++, Swift, Objective-C, or C#, and keen on cross-platform development and open-source software, this book is for you. A solid grasp of CMake helps you to effectively utilize and create open-source libraries and applications. No prior knowledge of CMake is necessary, though familiarity with an imperative programming language (especially C and C++) is beneficial. While a basic understanding of the terminal is advantageous, comprehensive setup instructions will guide you across Windows, macOS, and Linux (Ubuntu).

## 作者简介

Tom Hulton-Harrop is a software developer with over 10 years of experience in game and engine
development. Tom started his career in 2011 at Electronic Arts working on the Need for Speed series
of racing games. In 2014, he joined Fireproof Games where he worked on The Room Three and a
little-known VR game called Omega Agent. After a stint at a small start-up called Glowmade, Tom
joined Amazon as part of the Lumberyard Game Engine team (later becoming Open 3D Engine).
During this time, Tom became interested in open source development and started sharing multiple
hobby projects on GitHub. It was this experience that led Tom to CMake, where he slowly came to
appreciate the power and simplicity of the tool. Tom now works at a start-up called Amutri, helping
deliver 3D experiences to engineering, manufacturing, and lighting customers.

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
