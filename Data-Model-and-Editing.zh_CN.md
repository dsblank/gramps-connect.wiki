<!-- translated-from-sha: 7390e6de6388 -->
<!-- wiki-i18n:available-in:start -->
🌐 *[English](Data-Model-and-Editing) · [Deutsch](Data-Model-and-Editing.de) · [Español](Data-Model-and-Editing.es) · [Français](Data-Model-and-Editing.fr) · [Nederlands](Data-Model-and-Editing.nl)*
<!-- wiki-i18n:available-in:end -->

# 数据模型与编辑

Gramps Connect 使用与 Gramps 本身相同的对象模型。共有十种记录类型，每种都有自己的列表视图、自己的可搜索搜索框（默认为纯文本，或通过一个复选框切换为 [GOQL](GOQL.zh_CN)），以及自己在 `gramps-web-api` 上的 REST 端点：

| 类型 | 列表视图 | 查询端点 |
|---|---|---|
| 成员（Person） | 成员 | `/api/people/query/` |
| 家庭（Family） | 家庭 | `/api/families/query/` |
| 事件（Event） | 活动 | `/api/events/query/` |
| 地点（Place） | 地点 | `/api/places/query/` |
| 文库（Repository） | 文库 | `/api/repositories/query/` |
| 来源（Source） | 来源 | `/api/sources/query/` |
| 引用（Citation） | 引用 | `/api/citations/query/` |
| 媒体（Media） | 媒体 | `/api/media/query/` |
| 摘录（Note） | 摘录 | `/api/notes/query/` |
| 标签（Tag） | 标签 | `/api/tags/query/` |

由于一棵家谱可以在 Gramps 桌面版、gramps-web 和 Gramps Connect 之间自由迁移（见[概览](Overview.zh_CN#part-of-the-gramps-family)），这些正是 Gramps XML 和 GEDCOM 本来就承载的记录类型和字段——Gramps Connect 没有增加或删除任何一个。

## 浏览 <a id="browsing"></a>

从列表中选择一条记录，与它相关的一切——事件、家庭、照片、摘录、来源——都会出现在旁边。点击其中任何一项，它自己的详情会在下方打开，而列表和您最初的选择都留在原处，无论您深入多少层（见[搜索与筛选](Search-and-Filters.zh_CN#drilling-down-without-losing-your-place)）。

## 编辑 <a id="editing"></a>

![在完整表单中编辑乔治六世：打开“Details”，添加一个维基百科网页链接并保存，然后打开“History”，最新一条记录显示所添加的链接](images/editing.gif)

### 完整的编辑表单 <a id="full-editing-forms"></a>

点击任意记录的编辑按钮，会打开其完整的编辑表单，用于修改记录本身的信息（姓名、日期、描述），或它与其他记录的关联：例如孩子与父母之间的确切关系。

### 用“+”和“−”快速关联 <a id="quick-links-with--and-"></a>

对于日常的小改动，“+”和“−”按钮是一种捷径：无需打开完整表单即可附加已有的引用、照片或人物，或移除已关联的项。它们只改变记录与什么相关联，而不改变记录本身的信息。

每个部分的“+”就在其标题旁边（悬停可查看它添加什么，例如“添加孩子”），因此大部分部分为空的记录依然紧凑。标签也显示在其标题行上，旁边是它自己的“+”。

### 网页链接类型 <a id="web-link-types"></a>

网页链接的“类型”框会提示 Gramps 内置的链接类型：“E-mail”、“Web Home”、“Web Search”和“FTP”。点击空框可看到全部类型，开始输入则会缩小范围。

你仍然可以输入自己的标签，它会保存为自定义类型。如果框留空，链接会保存为“Unknown”，即 Gramps 自身的默认值。

## 目前完全可编辑的内容 <a id="whats-fully-editable-today"></a>

**人物** 和 **家庭** 记录最为完整，但有一个明显的例外：LDS 教仪完全只读，无法编辑、添加或解除关联。

## 部分可编辑的内容（按类型） <a id="whats-partially-editable-by-type"></a>

### 地点 <a id="place"></a>

#### 来自 Wikidata 的上级地点 <a id="enclosing-places-from-wikidata"></a>

地点的上级层级可以通过 Wikidata 查询来填写：按名称搜索、确认匹配项后，就会创建或关联城市/县/州/国家这一链条，每一级都有自己的坐标。目前仍无法脱离 Wikidata 手动添加、移除或重新排列上级地点。

#### 地点类型 <a id="place-types"></a>

每一级的“类型”字段也会根据 Wikidata 推测，依据的是一张覆盖大多数国家约 2700 种行政区划和聚落类别的表（而不只是美国式的城市/县/州/国家）。无法识别的类别会在确认界面上把“类型”留空，供您手动填写。

#### 查询所得地点的标题 <a id="titles-for-looked-up-places"></a>

查询创建的每一级都会获得自己的名称，以及按家谱当前地点格式书写的标题。名称、标题及其语言如何选择，见[地图](Maps.zh_CN#names-and-titles-from-wikidata)。

#### 添加新地点 <a id="adding-a-new-place"></a>

全新地点的编辑器会先询问是手动添加还是从 Wikidata 添加，而不是把查询作为又一个字段与手动字段并列显示。重新编辑一个已保存的地点时，查询则保留为一个普通的补充信息按钮。

#### 来自 Wikidata 的轮廓 <a id="outlines-from-wikidata"></a>

同一个查询还可以从 Wikidata 获取轮廓（确认界面上的一个复选框，默认勾选），用于每个新创建的层级 *以及* 正在添加的地点本身。这样地图上显示的是地点的实际边界，而不只是其坐标处的一个图钉。

轮廓的附加方式与手绘的地图形状相同，因此之后可以像其他附件一样在“媒体”视图中编辑或移除。它会按地点类型和 Wikidata ID 着色，使不同地点不会都使用相同的填充色。层级中已有或复用的级别不会被补上轮廓。

#### 带日期的地点名称 <a id="dated-place-names"></a>

地点自己的（主）名称可以带有日期和语言，使用与事件和引用相同的日期编辑器。地图叠加层按日期决定是否显示时读取的就是它（见[地图](Maps.zh_CN#when-an-overlay-appears)）。

#### 仍然缺少 <a id="still-missing"></a>

- 备用名称：地点的 `alt_names` 列表以只读方式显示，无法添加、编辑或移除条目。每个条目都是带有自己日期和语言的名称，例如用于记录旧名称及其使用的年代。
- 历史位置。
- 代码。

### 摘录 <a id="note"></a>

缺少：文本格式和链接（摘录只能是纯文本），以及格式标志（流式/已格式化）。

### 媒体 <a id="media"></a>

#### 可以编辑的内容 <a id="what-you-can-edit"></a>

描述、日期和隐私可以通过“编辑”按钮修改。文件本身、其类型和校验和保持服务器从上传中得出的值。属性、引用、摘录和标签可以通过与其他所有记录类型相同的相关记录部分进行编辑。

#### 在浏览器中查看文件 <a id="viewing-files-in-the-browser"></a>

照片点击即可以原尺寸打开。文件为 PDF、视频、音频、SVG 或文本类格式（HTML、JSON、纯文本、CSV、GEDCOM、KML/XML……）的媒体（或输出）项会改为显示一个“查看”按钮，在浏览器中打开该文件，而不必下载。

HTML 预览在隔离环境中渲染（不运行脚本），因此生成的报告的格式能够显示，而其中的任何内容都绝不会被执行。不过，通过相对路径链接的资源不会加载，因为只有这一个文件可用，而不是包含其同级文件的整个文件夹。

## 合并重复记录 <a id="merging-duplicate-records"></a>

除标签外的每种记录类型都可以合并：选择两条同类型的记录（在列表中按 ctrl/cmd 并点击），然后选择“合并”。

### 保留哪条记录 <a id="which-record-survives"></a>

选择保留哪一条。它自身的决定性字段（姓名、标题、日期等，视类型而定）会被保留，另一条的则被丢弃；而列表类的内容，例如摘录、引用、媒体和属性，会合并两者。

### 对被合并记录的引用 <a id="references-to-the-merged-record"></a>

对未保留记录的所有其他引用，都会在其被删除之前重新指向保留的那条记录。

### 父母不一致的家庭 <a id="families-with-different-parents"></a>

家庭是唯一一种两条记录可能在某位父母上不一致的类型。出现这种情况时，会按角色（父亲/母亲）询问您保留哪一方。

### 合并标签 <a id="merging-tags"></a>

Gramps 本身无法合并标签，因此由应用自行处理：所有带有被丢弃标签的内容都会改用保留的标签，之后被丢弃的标签会被删除。

## 查看编辑历史 <a id="viewing-edit-history"></a>

每条记录在其地图/时间线/关系图链接旁都有一个“历史”按钮。它会打开该记录自身的修改日志（每次修改由谁、在何时进行，以及是添加、更新还是删除），最新的在前，分页显示。

点击任意条目即可看到具体改了什么：逐字段的前后对比，而不只是“有东西改了”这一事实。

这是实时同步（见[架构](Architecture.zh_CN#live-sync)）的事后补充，实时同步只在编辑到达时显示它们。两者都读取同一个 `gramps-web-api` 事务日志。

### 添加和删除的条目 <a id="added-and-removed-items"></a>

当一次编辑向列表中添加或从中删除一整个条目（网页链接、属性、地址、事件引用）时，对比会把该条目显示为一行，只列出已填写的字段，例如 `path: https://en.wikipedia.org/wiki/George_VI, desc: Wikipedia`。

空字段会被省略，类型和日期按名称显示，私有条目会标记为私有。

### 尚不支持撤销 <a id="no-undo-yet"></a>

撤回一次修改意味着手动把记录改回去。进展情况见[路线图与已知限制](Roadmap.zh_CN)。

## 共通的不足 <a id="cross-cutting-gaps"></a>

### GrampsType 字段大多是自由文本 <a id="grampstype-fields-are-mostly-free-text"></a>

家庭的关系类型以及姓名的类型和来源有一个 Gramps 内置取值的下拉列表；网页链接的类型会提示其内置类型，同时仍可输入自己的标签（见[网页链接类型](#web-link-types)）。其他 GrampsType 字段（包括属性的类型）是纯文本，还没有提示或校验。

### 并发编辑会被发现，但不会被合并 <a id="concurrent-edits-are-caught-not-merged"></a>

如果在您打开某条记录的编辑表单之后，它在服务器上被修改了（由别人，或您自己的另一个标签页），保存会报错并被拒绝，而不会悄悄覆盖对方的修改。目前仍无法查看改了什么，也无法合并两次编辑；您需要重新打开表单并重做您的修改。

这些问题的工作进展见[路线图与已知限制](Roadmap.zh_CN)。
