<!-- translated-from-sha: f13b9a633713 -->
<!-- wiki-i18n:available-in:start -->
🌐 *[English](Overview) · [Deutsch](Overview.de) · [Español](Overview.es) · [Français](Overview.fr) · [Nederlands](Overview.nl)*
<!-- wiki-i18n:available-in:end -->

# 概览

Gramps Connect 是一种基于 HTML 的方式，用来编辑由 [Gramps](https://gramps-project.org/)（自由的家谱软件）创建的家谱。它沿用 Gramps 本身的布局和术语，所以如果您用过 Gramps，它应该让您感到熟悉，而不像一个需要重新学习的另一个程序。它有两点与众不同：即使面对非常庞大的家谱也能保持快速，并且专为多人同时编辑同一棵家谱而设计。

它有两种形式。独立版本完全在您自己的电脑上运行——在自己的家谱上进行日常工作时，它是 Gramps 桌面版的真正替代品，而不是其他什么东西的受限预览版，并且您在其中所做的任何事情都不会被发送到任何地方（见[安装](Installing.zh_CN)）。共享的托管版本让全家人都能登录并一起编辑一棵家谱，下文描述的实时协作功能在这里才真正大显身手（见[部署](Deploying.zh_CN)）。无论哪种形式，界面都是一样的——唯一的区别在于家谱里是否还有其他人和您一起工作。

## 协作 <a id="working-together"></a>

多人可以同时编辑同一棵家谱。您能在别人修改时即时看到变化，每条记录都保存着谁改了什么的历史，讨论也可以关联到它所涉及的记录。

见[协作](Working-Together.zh_CN)和[消息](Messaging.zh_CN)。

## 讲述故事 <a id="telling-the-story"></a>

为任何人物或家庭生成可编辑的人生故事，经营家庭博客，对比两张照片，并标注照片中的人物，点击即可跳转到他们。

见[故事与照片](Stories-and-Photos.zh_CN)。

## 探索您的家谱 <a id="exploring-your-tree"></a>

- **浏览与搜索。** 从列表深入查看与某条记录相关的一切而不迷失位置，一次搜索整棵家谱，并通过从列表中选择规则而不是编写查询来构建筛选器。见[搜索与筛选](Search-and-Filters.zh_CN)，以及背后的查询语言 [GOQL](GOQL.zh_CN)。
- **图表。** 祖先图和后代图、可按寿命着色并可旋转的扇形图，以及显示完整兄弟姐妹行的世代图。任何图表都可导出为 PNG、JPEG、SVG 或 PDF。见[图表](Charts.zh_CN)。
- **地图。** 查看事件发生的地点，切换到历史地图，绘制边界和路线，把旧地图叠加到地形上，并在 Wikidata 上查询地点。见[地图](Maps.zh_CN)。

## 设置与管理 <a id="settings-and-administration"></a>

家谱所有者为所有人设定日期、姓名和地点的书写方式，管理用户，并选择 Gramps ID 格式；设置可以从 Gramps 桌面版导入。您还可以为其他程序创建 API 密钥，“帮助”菜单中有用于问题报告的系统信息和本 wiki。

见[管理与设置](Administration-and-Settings.zh_CN)。

## 编辑 <a id="editing"></a>

### 完整的编辑表单 <a id="full-editing-forms"></a>

点击任意记录的编辑按钮，会打开其完整的编辑表单：人物、家庭、事件等。用它来修改记录本身的信息（姓名、日期、描述），或它与其他记录的关联，例如孩子与父母之间的确切关系。

### 创建新记录 <a id="creating-new-records"></a>

用于创建所浏览类型新记录（新人物、新地点等）的按钮就在该记录的“编辑/删除”按钮旁边，因此添加新记录和操作当前记录都在同一处。

### 添加媒体 <a id="adding-media"></a>

新的媒体项总是从一个文件开始。媒体列表的 **添加媒体** 按钮，或在任何地方使用 **添加 → 添加媒体…**，都会打开电脑的文件选择器，您选择的每个文件（可多选）都会成为一个独立的媒体项。

您也可以把文件拖放到应用的任意位置。它们会附加到您打开或选中的记录上，如果没有，则加入媒体列表。

### 用“+”和“−”快速关联 <a id="quick-links-with--and-"></a>

对于日常的小改动，“+”和“−”按钮可以在不打开完整表单的情况下附加已有的引用、照片或人物，或移除已关联的项。它们只改变记录与什么相关联，而不改变记录本身的信息。

每个部分的“+”都在其标题旁（悬停可查看它添加什么，例如“添加孩子”），因此大部分部分为空的记录依然紧凑。标签也显示在其标题行上，旁边是它自己的“+”。

### 合并重复记录 <a id="merging-duplicates"></a>

选择两条同类型的记录，然后选择“合并”。冲突如何处理见[数据模型与编辑](Data-Model-and-Editing.zh_CN#merging-duplicate-records)。

并非每种记录类型的每个字段目前都可编辑。目前具体涵盖哪些内容见[数据模型与编辑](Data-Model-and-Editing.zh_CN)。

## 社区插件：用 Python 编写，可随意修改 <a id="community-add-ons-written-and-editable-in-python"></a>

除了内置功能，还有一个由其他人编写和分享的小工具目录：亲属关系计算器、统计、自定义查询等。在应用内浏览它，一键安装、更新或移除其中任何一个。

每个插件都是真正的 Python 程序，直接在您的浏览器中运行，无需安装，也不经过服务器。您可以在应用内打开任何插件的代码进行修改，或从头编写一个新插件。

有些插件位于列表下方的面板中，跟随您在那里的选择；另一些从 **Gramplets** 菜单在自己的窗口中运行，并可以在您工作时最小化继续运行。见 [Gramplet](Gramplets.zh_CN)，以及用于编写自己插件的[编写 Gramplet](Writing-Gramplets.zh_CN)。

## 速度 <a id="speed"></a>

一旦您查看过家谱的某一部分，应用就会记住它，因此之后的浏览、排序和搜索都是即时的，即使家谱有数万人也是如此。本地缓存如何做到这一点见[架构](Architecture.zh_CN#local-first-cache)。

## 仍在成长 <a id="still-growing"></a>

Gramps Connect 正在积极开发中，有些功能还没有。更完整的情况见[路线图与已知限制](Roadmap.zh_CN)。

## Gramps 大家庭的一员 <a id="part-of-the-gramps-family"></a>

Gramps Connect 读写与 Gramps 桌面版和 gramps-web 相同的文件格式（GEDCOM 和 Gramps XML），因此一棵家谱可以在它们之间自由迁移。

![Gramps 生态系统](images/gramps-repo-map.svg)
