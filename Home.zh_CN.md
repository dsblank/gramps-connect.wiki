<!-- translated-from-sha: bfac47527170 -->
<!-- 本页是 Home.md 的简体中文译文。如果内容看起来已经过时，请与英文原文对照。 -->
<!-- wiki-i18n:available-in:start -->
🌐 *[English](Home) · [Deutsch](Home.de) · [Español](Home.es) · [Français](Home.fr) · [Nederlands](Home.nl)*
<!-- wiki-i18n:available-in:end -->

# Gramps Connect

Gramps Connect 是 [Gramps](https://gramps-project.org/)（自由的家谱软件）的一个更快、支持实时协作的网页前端，基于 [gramps-web-api](https://github.com/gramps-project/gramps-web-api) 服务器构建。它沿用 Gramps 本身的布局和术语，即使面对非常庞大的家谱也能保持快速，并且专为多人同时编辑同一棵家谱而设计。

它有两种形式：一个今天就能在自己电脑上运行的独立桌面版（**gramps-connect-desktop**），以及一个容器化的多用户部署，用于托管一棵全家人都能登录并共享的家谱。两种形式的界面完全相同——唯一的区别在于家谱里是否还有其他人和您一起工作。

![Gramps Connect 简短导览：从主页到某人的详细信息、家谱树和扇形图、生平地点地图，以及播放其生平故事](images/home-tour.gif)

本 wiki 介绍这个应用能做什么、它是如何构建的，以及如何运行或开发它。

## 使用应用 <a id="using-the-app"></a>

- **[概览](Overview.zh_CN)**——简要介绍 Gramps Connect 的功能，并链接到下面各页。
- **[协作](Working-Together.zh_CN)**——实时更改、编辑历史、讨论，以及共享的报告和导出。
- **[搜索与筛选](Search-and-Filters.zh_CN)**——查找记录、搜索整棵家谱，以及无需查询语言即可构建筛选器。
- **[图表](Charts.zh_CN)**——祖先图、后代图、扇形图和世代图，以及如何导出。
- **[地图](Maps.zh_CN)**——地图上的事件、历史地图、叠加层，以及在 Wikidata 上查询地点。
- **[故事与照片](Stories-and-Photos.zh_CN)**——人生故事、家庭博客、照片对比和照片标注。
- **[管理与设置](Administration-and-Settings.zh_CN)**——家谱的日期、姓名、地点和 ID 首选项、API 密钥以及帮助菜单。
- **[安装（gramps-connect-desktop）](Installing.zh_CN)**——在 Windows、macOS 或 Linux 上下载并运行单用户桌面版。
- **[部署](Deploying.zh_CN)**——运行真正的多用户、服务器托管版本，供一家人共享。
- **[消息](Messaging.zh_CN)**——讨论：带标题的讨论串，可选择关联任意数量的记录，用途从对某条记录的一句简短评论，到汇集其来源和引用的完整研究目标，不一而足。
- **[GOQL：搜索查询语言](GOQL.zh_CN)**——每个列表视图搜索框的可选高级模式（勾选一个复选框即可启用），可以用连接和反向链接来筛选家谱，这是纯文本搜索无法表达的。
- **[Gramplet 与插件商店](Gramplets.zh_CN)**——在浏览器中运行、用于扩展应用的可编辑小型 Python 程序。
- **[数据模型与编辑](Data-Model-and-Editing.zh_CN)**——Gramps Connect 处理的十种记录类型，以及如实说明哪些内容如今已经完全可编辑、哪些还不行。
- **[常见问题](FAQ.zh_CN)**——关于桌面版、数据安全，以及它与 Gramps 桌面版对比的常见问题。

## 开发与贡献 <a id="building-and-contributing"></a>

- **[架构](Architecture.zh_CN)**——本地优先缓存和实时同步究竟如何工作，以及仓库的组织结构。
- **[底层细节](Under-the-Hood.zh_CN)**——一些较小的实现说明和注意事项，比如浏览器中存储了什么、其作用范围如何。
- **[开发](Development.zh_CN)**——搭建开发环境、测试以及翻译。
- **[编写 Gramplet](Writing-Gramplets.zh_CN)**——Gramplet API，以及发布到商店。
- **[路线图与已知限制](Roadmap.zh_CN)**——还缺少什么，以及目前正在积极开发的内容。

## Gramps 大家庭的一员 <a id="part-of-the-gramps-family"></a>

Gramps Connect 读写与 Gramps 桌面版和 gramps-web 相同的文件格式（GEDCOM 和 Gramps XML），因此一棵家谱可以在它们之间自由迁移。

![Gramps 生态系统](images/gramps-repo-map.svg)
