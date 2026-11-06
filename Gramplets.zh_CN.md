<!-- translated-from-sha: cc9ab0f05462 -->
<!-- wiki-i18n:available-in:start -->
🌐 *[English](Gramplets) · [Deutsch](Gramplets.de) · [Español](Gramplets.es) · [Français](Gramplets.fr) · [Nederlands](Gramplets.nl)*
<!-- wiki-i18n:available-in:end -->

# Gramplet 与插件商店

Gramplet 是 Gramps Connect 的插件：查询家谱并显示结果的小型 Python 程序，结果可以是表格、图表、纯文本或 HTML。要编写自己的 Gramplet，见[编写 Gramplet](Writing-Gramplets.zh_CN)。

![从“Gramplet Store”安装“Age at Death by Decade”Gramplet，然后从“Gramplets”菜单运行它：它在自己的窗口中打开并绘制图表](images/gramplets.gif)

## 两种 Gramplet <a id="two-kinds-of-gramplet"></a>

- **Gramplet** 从 **Gramplets** 菜单运行，在自己的窗口中打开。
- **视图 Gramplet** 位于列表（人物、家庭或任何其他记录类型）下方的面板中，跟随您在那里的选择。

## 真正的 Python，运行在浏览器中 <a id="real-python-in-your-browser"></a>

每个 Gramplet 都是真正的 Python，借助 [Pyodide](https://pyodide.org/)（编译为 WebAssembly 的 CPython）直接在您的浏览器标签页中运行，使用本地构建的 Gramps 自身数据模型 `gramps.gen.lib` 的 wheel。您的电脑上不会安装任何东西，也没有任何东西在服务器上运行。见[架构](Architecture.zh_CN#add-ons-run-python-in-the-browser)。

这也意味着每个 Gramplet 都可以编辑。在应用的 Gramplet 编辑器中打开一个，您看到的就是它真实的源代码，可以随意修改：图表的外观、查询要找的内容，或者从头写一个新的 Gramplet，全都无需离开应用。

## 谁可以使用 Gramplet <a id="who-can-use-gramplets"></a>

任何登录到该家谱的人都可以 **运行** 其 Gramplet。只有家谱的 **所有者** 或站点 **管理员** 才能 **编写** 它们：创建、编辑代码，或通过商店安装、更新、移除。对其他人来说，商店、**新建 Gramplet…** 和编辑铅笔图标都不会显示。

| 角色 | 运行 Gramplet | 编写 / 安装 Gramplet |
|---|---|---|
| 访客 | ✓（私密的除外） | — |
| 成员 | ✓ | — |
| 贡献者 | ✓ | — |
| 编辑者 | ✓ | — |
| 所有者 | ✓ | ✓ |
| 管理员 | ✓ | ✓ |

### 为什么编写需要所有者权限 <a id="why-writing-needs-owner-rights"></a>

Gramplet 的代码在每个使用者的浏览器中运行，所以修改它会影响所有人的家谱，而不只是您自己的编辑。这需要比编辑者通常拥有的更多权限。

### 私有 Gramplet <a id="private-gramplets"></a>

Gramplet 以带 *Gramplet* 标签的普通媒体对象存储，因此适用通常的隐私规则：如果它被标为私有，访客就看不到。

### 会修改数据的 Gramplet <a id="gramplets-that-change-data"></a>

只有所有者或管理员才能为 Gramplet 开启 **允许修改数据**（见[修改数据](#changing-data)）。任何人都可以对这样的 Gramplet 进行 **试运行**，试运行不会保存任何内容。**保存** 其修改需要 **编辑者** 或更高权限（服务器自己的添加、编辑和删除权限），因此对访客、成员和贡献者来说，**运行** 按钮是禁用的。

## Gramplet 商店 <a id="the-gramplet-store"></a>

商店是应用内的目录：从 **Gramplets → Gramplet 商店…** 打开。它有两个标签页：**Gramplet** 和 **视图 Gramplet**。一键安装、更新或移除任意条目。

### 安装之后 <a id="after-installing"></a>

- 已安装的 Gramplet 会立即按类别分组出现在 Gramplets 菜单中。
- 已安装的视图 Gramplet 通过列表的视图 Gramplet 面板中的 **+** 添加到该列表。

### 无需升级即可获得新 Gramplet <a id="new-gramplets-without-upgrading"></a>

商店独立于 Gramps Connect 自身的版本发布。目录是静态内容（仓库中的 [`gramplet-store/`](https://github.com/dsblank/gramps-connect/tree/main/gramplet-store)），由运行中的应用获取，而不是打包进应用构建，因此无需任何人升级 Gramps Connect 就能出现新的 Gramplet。

### 商店中的 Gramplet <a id="gramplets-in-the-store"></a>

这些从 Gramplets 菜单运行：

| Gramplet | 功能 |
|---|---|
| Age at Death by Decade | 按出生或去世年代显示去世年龄中位数的图表 |
| Mark Unsourced People Private | 把所有完全没有来源的人标记为私密——它会修改数据，所以打开它时是一次试运行，列出哪些人会被修改，点击**运行**才会保存（见[修改数据](#changing-data)） |
| People Without Sources | 本人及其所有事件都没有任何引用的人（带进度条的全家谱扫描） |
| Possible Duplicate People | 同名且出生年份相差不多的人，供检查和合并 |
| Tag People | 给当前成员筛选器中的所有人添加一个您从列表中选择的标签——它会修改数据，所以在您点击**运行**之前都只是试运行 |

### 商店中的视图 Gramplet <a id="view-gramplets-in-the-store"></a>

这些位于列表下方：

| 视图 Gramplet | 功能 |
|---|---|
| Age-at-Death Histogram | 整棵家谱（或当前筛选后的列表）去世年龄的交互式 plotly 直方图 |
| All Relationships to Home Person | 所选人物与您的主人翁之间的每一种亲属关系，以及每种关系所经过的共同祖先 |
| Attributes / Backlinks / Children / Citations / Coordinates / Events / Gallery / Notes | 针对所选记录、风格类似桌面版 Gramplet 的详情面板 |
| Born In | 按出生地查询 |
| Crossing Relationships | 跨记录的查询：出生地和死亡地相同的人、来源充分但没有笔记的人、子女超过 4 个的家庭 |
| GOQL Query | 输入原始的 GOQL where 子句，并选择字段表达式作为列 |
| Hello Table | 最简单的入门示例 |
| People Search | 边输入边搜索成员的实时搜索，可按姓名、性别和去世日期筛选 |
| Phonebook Surname Sort | 忽略重音的姓氏排序（例如“Müller”排在“Muller”旁边） |
| Relationship to Home Person | 所选人物与您的主人翁是什么关系，并附有中间人物的图表（见下文） |
| Selected Record | 对当前打开的记录做出响应 |
| To-Do / Todo Tracker | 跟踪整棵家谱中的研究待办事项 |
| Tree Statistics | 显示记录数量及派生百分比的仪表板 |

### 亲属关系图 <a id="the-relationship-chart"></a>

**Relationship to Home Person** 会用与 Gramps 桌面版状态栏相同的措辞（例如“隔一代的从堂兄弟”）说明所选人物与您的主人翁是什么关系。在其下方，它会画出这段关系所经过的人。

该图是家谱学中常见的“倒 V 形”。共同祖先位于顶部，或者祖先夫妇并排位于顶部。您的主人翁一支沿左侧向下，所选人物一支沿右侧向下，每代一行。在隔代的关系中，一侧只是多出一行。每张卡片显示此人的姓名（使用您家谱的姓名格式）、生卒年份，以及与您的主人翁的关系；将鼠标悬停在卡片上可查看完整日期。点击卡片会出现与 Gramplet 表格中人物相同的选项：在“人物”中打开，或在地图、时间线或家谱图上显示。

配偶显示为并排相连的两张卡片，直系祖先或后代则是单独一列。

### 姻亲 <a id="in-laws"></a>

gramps-connect 用来获取措辞的 Gramps 亲属关系计算器只给出血亲（包括继亲和半血亲）以及配偶，所以 Gramps 桌面版的状态栏对您妻子的父亲什么也不显示。Gramps 桌面版只在其 **所有关系** 快速视图中找出姻亲。

该图以相同的方式找出姻亲：没有血缘关系时，它会通过一端或两端的婚姻来查找。这涵盖了您配偶的亲属（“妻子的父亲”）、您亲属的配偶（“兄弟的妻子”），以及您配偶的亲属的配偶（“妻子的兄弟的妻子”）。每位因婚姻加入的人都位于其配偶旁边，以戒指相连，婚姻另一侧的卡片会说明他们通过这段婚姻是什么关系。

### 在您自己的 Gramplet 中使用亲属关系图 <a id="relationship-charts-in-your-own-gramplets"></a>

该图是应用的一部分，而不是由 Gramplet 绘制的，因此任何 Gramplet 都可以显示它。`db.get_relationship_paths()` 会找出两个人之间的人物，每人都标注着与第一个人的关系，`relationship_chart(path)` 则画出其中一条路径。路径是普通数据，因此 Gramplet 可以先修改任意卡片的标签，或自行构建一条路径。见编辑器中的 **Writing a Gramplet** 帮助。

## 视图 Gramplet 面板 <a id="the-view-gramplets-panel"></a>

在每个列表（人物、家庭、事件……）中，您添加的视图 Gramplet 会作为标签页显示在表格下方可折叠的 **视图 Gramplet** 面板中。

面板默认折叠，视图 Gramplet 只在面板展开时运行：展开时会运行当前选中的标签页。保持面板折叠没有任何开销，因为在您打开它之前不会加载 Python。

每次会话的第一次运行还会加载浏览器内的 Python 运行环境，所以可能需要几秒钟。之后的运行都很快。

## 在独立窗口中运行的 Gramplet <a id="gramplets-in-their-own-window"></a>

Gramplet（区别于视图 Gramplet）不绑定任何列表。从 **Gramplets** 菜单中选择一个（类别多于一个时会按类别分成子菜单），它会在浮动窗口中打开。

### 运行 <a id="running"></a>

Gramplet 在窗口打开时即运行。需要先输入内容的 Gramplet（例如姓氏或世代数）会绘制自己的字段和一个 **运行** 按钮，与视图 Gramplet 使用的控件相同。

会修改数据的 Gramplet（菜单中标有 ✎）打开时会先试运行，并有 **试运行** / **运行** 按钮和 **撤销**。见[修改数据](#changing-data)。

### 它背后的列表 <a id="the-list-behind-it"></a>

如果主视图中打开了一个列表，Gramplet 会看到该列表的选中记录和当前筛选器，即运行开始时的状态。之后切换到别处不会改变正在进行的运行。

### 进度与取消 <a id="progress-and-cancel"></a>

较长的 Gramplet 工作时会显示进度条。**取消** 会立即停止它，并保留到那时为止已产生的结果。

### 运行时继续工作 <a id="working-while-it-runs"></a>

最小化窗口（▾）后，它会变成屏幕底部的一个小标签，显示运行进度；运行会继续。最小化的 Gramplet 完成时，您会收到一条带 **显示** 按钮的通知。

多个 Gramplet 可以同时运行（最多五个窗口），彼此独立，并且在您切换视图时保持打开。

### 移动与调整大小 <a id="moving-and-resizing"></a>

拖动窗口的标题栏来移动它，从角落调整大小，或将其最大化（⤢，或双击标题）。每个 Gramplet 都会在您的浏览器中记住其窗口的大小和位置。

### 编辑其代码 <a id="editing-its-code"></a>

对于家谱所有者或站点管理员，窗口标题栏上有一个铅笔图标（✎），用于打开 Gramplet 编辑器。保存后窗口会带着您的修改重新启动。

### 关闭 <a id="closing"></a>

要从头再次运行某个 Gramplet，请关闭其窗口，然后从菜单中重新选择。关闭仍在运行的窗口会先询问确认，离开或重新加载页面也会。关闭浏览器标签页会停止所有运行。

结果只在窗口中显示；目前还不会保存到任何地方。

## 修改数据 <a id="changing-data"></a>

开启 **允许修改数据** 后，Gramplet（视图 Gramplet 永远不会）可以修改和删除记录。这类 Gramplet 在菜单中标有 ✎，在您要求之前，它们所做的一切都不会保存。

### 先试运行 <a id="dry-run-first"></a>

打开窗口时会进行试运行。不会保存任何内容；输出下方的黄色 **试运行** 框会列出每条将被修改的记录（附每个被修改字段的旧值和新值），以及每条将被删除的记录（附仍引用它的其他记录数量）。

### 然后运行 <a id="then-run"></a>

**运行** 会保存修改，每一组作为一个事务，因此在家谱历史中显示为一条记录。显示真实运行的结果时，标题栏会显示 **正在保存修改**，输出下方的框变为绿色，并将每一组标记为 *已保存*。

如果服务器拒绝了某一组（最可能的原因是在 Gramplet 读取之后有别人修改了其中某条记录），该组的内容都不会保存，运行会报错停止，而在此之前已保存的组保持已保存状态。

### 撤销 <a id="undo"></a>

真实运行之后，窗口会显示已保存了多少组，以及一个 **撤销** 按钮，从最后一组开始逐一撤回。如果某组的记录在此之后被别人修改过，撤销会拒绝该组，而不是覆盖那些编辑。它只对窗口的当前结果有效：再次运行该 Gramplet 或关闭其窗口都会使其失效。

如何编写会修改数据的 Gramplet，见[编写 Gramplet](Writing-Gramplets.zh_CN#changing-data-from-code)。

## Gramplet 尚不能做的事 <a id="what-gramplets-cant-do-yet"></a>

Gramplet 可以修改和删除记录，但还不能创建新记录。其他类型的 Gramps 插件（工具、报告）也还没有对应功能。当前状态见[路线图与已知限制](Roadmap.zh_CN)。
