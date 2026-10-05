<!-- translated-from-sha: f45b0134dbc7 -->
<!-- wiki-i18n:available-in:start -->
🌐 *[English](Gramplets) · [Deutsch](Gramplets.de) · [Español](Gramplets.es) · [Français](Gramplets.fr)*
<!-- wiki-i18n:available-in:end -->

# Gramplet 与插件商店

Gramplet 是 Gramps Connect 的插件系统：附加到某个视图（成员、家庭或任何其他对象类型——或“全部”）的小型 Python 程序，用于查询家谱并呈现结果——表格、图表、纯文本或 HTML。它们的不寻常之处在于运行的*位置*：每个 Gramplet 都是真正的 Python，直接在您的浏览器标签页中通过 [Pyodide](https://pyodide.org/)（编译为 WebAssembly 的 CPython）执行，使用本地构建的 Gramps 自己的 `gramps.gen.lib` 数据模型 wheel。不需要在您的电脑上安装任何东西，也不在服务器上运行任何东西——见[架构](Architecture.zh_CN#add-ons-run-python-in-the-browser)。

这也意味着每个 Gramplet 都是可编辑的。在应用的 Gramplet 编辑器中打开一个，您看到的（并且可以修改的）就是它真正的源代码——而不是藏在设置面板后面的黑盒。修改图表的样子、调整查询要搜索的内容，或者从头写一个新的，全都无需离开应用。

## 浏览与安装 <a id="browsing-and-installing"></a>

Gramplet 商店是应用内一个可浏览的目录。点击一下即可安装、更新或移除任意条目。它的发布独立于 Gramps Connect 自身的版本——目录是静态内容（仓库中的 [`gramplet-store/`](https://github.com/dsblank/gramps-connect/tree/main/gramplet-store)），由正在运行的应用在运行时获取，而不是打包进应用构建中，因此新的 Gramplet 可以出现在商店里，而无需任何人升级 Gramps Connect 本身。

目录中已有的示例包括：

| Gramplet | 功能 |
|---|---|
| Age-at-Death Histogram | 整棵家谱（或当前筛选后的列表）去世年龄的交互式 plotly 直方图 |
| All Relationships | 在整棵家谱中计算关系 |
| Attributes / Backlinks / Children / Citations / Coordinates / Events / Gallery / Notes | 针对所选记录、风格类似桌面版 Gramplet 的详情面板 |
| Born In | 按出生地查询 |
| Crossing Relationships | 找出以不寻常方式跨越世代的关系 |
| GOQL Query | 输入原始的 GOQL where 子句，并选择字段表达式作为列 |
| Hello Table | 最简单的入门示例 |
| Interactive Search | 边输入边搜索的实时搜索 Gramplet |
| People Explorer | 功能更丰富的成员浏览 Gramplet |
| Phonebook Surname Sort | 忽略重音的姓氏排序（例如“Müller”排在“Muller”旁边） |
| Relationship / Relationships | 两个选中的人是什么亲属关系 |
| Selected Record | 对当前打开的记录做出响应 |
| To-Do / Todo Tracker | 跟踪整棵家谱中的研究待办事项 |
| Tree Statistics | 显示记录数量及派生百分比的仪表板 |

在每个列表视图（成员、家庭、活动……）中，您添加到该视图的 Gramplet 会以标签页的形式出现在表格下方一个可折叠的 **Gramplet** 面板中。面板默认是折叠的，而且 Gramplet 只在面板展开时运行：展开它就会运行当前选中的标签页。一次会话中的第一次运行还会加载浏览器内的 Python 运行时，因此可能需要几秒钟；之后的运行就很快了。保持面板折叠不会有任何开销，因为在您打开它之前不会加载 Python。

## 编写 Gramplet <a id="writing-a-gramplet"></a>

Gramplet 的代码在一个沙箱中运行，其中已经提供了一组函数和对象——访问家谱不需要任何 import。仓库中的 [`gramplet_examples/`](https://github.com/dsblank/gramps-connect/tree/main/gramplet_examples) 目录是一份带编号的 API 导览，从最简单到最高级；同样的参考资料也可以在应用内通过 Gramplet 编辑器中的 (i)“Writing a Gramplet”帮助按钮查看。

### 最小的实用 Gramplet <a id="the-smallest-useful-gramplet"></a>

```python
matches = people(
    "gender == Person.MALE and birth.date.sortval >= Date('Jan 1, 1900')",
    limit=25,
)

columns("Person")
for person in matches:
    row(person)
```

- **`people(where=None, order=None, limit=50)`** 一次调用即可获取匹配查询的成员完整记录——其他每种对象类型也都有对应的 `families()`/`events()`/`places()`/`repositories()`/`sources()`/`citations()`/`media()`/`notes()`/`tags()`，签名相同，只是表不同。
- `where=` 用 [GOQL](GOQL.zh_CN) 编写——与任何列表视图搜索框*完全相同*的语法，包括跨越关系（`birth.date.sortval`），即使您用来筛选的字段并不是您要显示的字段。
- 虽然底层是一次真正的网络调用，但不需要写 `await`——它会自动为您插入。
- **`row(*values)`** 向表格添加一行。传入一个完整的成员/事件/地点/……对象（而不是手动挑出的某个字段）时，它会被渲染为一个可点击的链接，已经显示其完整的姓名/标题和 Gramps ID——点击它会弹出一个窗口，可以在列表、地图、图表或年谱中查看该记录。

`people()`/`families()` 等返回的每条记录都是 Gramps 的“DataDict”——一个包含对象字段的普通 dict，但额外支持点号访问：`person.primary_name.first_name` 与 `person["primary_name"]["first_name"]` 是同一个值。每当您想根据某个字段*计算*些什么，或者显示 `row()` 自身的渲染不会呈现的字段时，就可以用它。`row()`、`html()` 和 `print()` 都可以按任意顺序调用任意多次——所有内容都会按您添加的顺序显示。

### 无需下载家谱的低成本计数 <a id="cheap-counting-without-downloading-the-tree"></a>

```python
total_people = db.get_number_of_people()
women = db.get_number_of("person", where="gender == Person.FEMALE")
no_birth_date = db.get_number_of("person", where="birth.date.sortval is None")
```

`db.get_number_of_<type>()` 是对整棵家谱的低成本计数——总数通过响应头返回，实际上不会下载任何记录。`db.get_number_of(object_type, where=...)` 是它的带条件版本，用于计数本身需要筛选的情况。

### 在查询中跨越关系，再回来用于显示 <a id="reaching-across-relationships-in-a-query-and-back-out-for-display"></a>

`where=` 条件可以跨越一个关系来进行*筛选*——一个人的出生事件、一个家庭的父亲、一个事件的地点——尽管 `people()`/`families()` 等总是返回一个完整的、互不相关的对象，没有办法直接要求返回相关字段：

```python
born_and_died_same_place = people(
    "birth.place.title == death.place.title and birth.place.title is not None",
    order=[{"column": "surname", "direction": "asc"}],
    limit=50,
)
```

要取回一个相关字段用于*显示*（而不只是用它筛选），需要另外通过 `db` 自己的方法手动查找——`db.get_event_from_handle(...)` 等等——遵循 Gramps 自身数据模型内部使用的同样的 handle 间接引用。

集合同样可用：`any(c.given_name == 'Steve' for c in children)` 在任意一个子女满足条件时匹配该家庭，而 `len([c for c in children if c.gender == Person.MALE]) > 1` 只统计儿子。关于集合的完整说明，包括它目前的限制（进入集合只能跳一次，不能越过集合内部的内容继续连写），见 [GOQL](GOQL.zh_CN#collections-any-and-len)。

### 响应所选记录 <a id="reacting-to-the-selected-record"></a>

```python
record = get_selected()
if record is not None:
    if isinstance(record, Person):
        ...
```

`get_selected()` 返回视图自身详情窗格中当前打开的记录——没有选中任何内容时，或者从独立编辑器预览中运行时（它根本没有视图上下文），返回 `None`。每次运行中首次调用时进行一次网络获取，之后在本次运行剩余时间内都使用缓存结果。`isinstance(record, Person)`（等）可以告诉您拿到的是哪种记录，这对附加到“全部”视图的 Gramplet 很重要。要让它在您点击列表时实时更新，请在 Gramplet 自己的编辑器中打开“Re-run automatically when the selected record changes”——如果保持关闭（默认），`get_selected()` 仍然可用，但只会反映 Gramplet 上一次因其他原因运行时所选中的内容。

### 响应当前筛选器 <a id="reacting-to-the-active-filter"></a>

Gramplet 可以在视图当前应用的任何筛选器之上再叠加自己的查询——无论该筛选器是在视图自己的搜索框中输入的，还是通过“筛选器”选择器应用的（已保存的筛选器或自定义规则）——这样把列表筛选到家谱的某一支时，Gramplet 自己的输出也会以同样的方式缩小范围：

```python
rows = filter(
    "person",
    where=and_filters(get_filter(), "birth.date.sortval is not None and death.date.sortval is not None"),
)
```

这需要在清单中设置 `views: [...]`（`get_filter()` 只返回与视图自身对象类型相匹配的 `where_expr`），以及 `listensToFilter: true`，这样筛选器变化时 Gramplet 才会真正重新渲染。

### 图表 <a id="charts"></a>

pygal、matplotlib 和 plotly 都已预先打包——直接 `import`（对于 plotly 则是 `from plotly.subplots import make_subplots`）即可离线使用，不需要 `%pip install`。对 plotly Figure、来自 pygal 的 SVG 字符串或 matplotlib 图形调用 `print(fig)`，会被自动识别并渲染为图表——不需要手动 `to_html()` 或嵌入。

对于图表数据，如果只需要一两个字段，优先使用 `filter(object_type, what=[...], where=..., limit=...)` 而不是 `people()`/`families()` 等——`people()` 意味着对每条记录都进行一次完整对象的网络获取，这对于一个只绘制（比如）去世年龄的图表来说是一种浪费。

### 并排布局 <a id="side-by-side-layout"></a>

```python
col1, col2 = st.columns([2, 1])
with col1:
    row("Wider column")
with col2:
    row("Narrower column")
```

`st.columns(spec)` 把 `spec` 个区域并排排列——传入整数表示相应数量的等宽列，传入权重列表（`st.columns([2, 1])`）表示按比例分配宽度——并为每一列返回一个区域。在 `with col:` 内写入的任何内容（`row()`/`html()`/`print()`，或另一个 `st.*` 调用，包括嵌套的 `st.columns()`）都会落在该列中，而不是顶层；`col.write(x)` 的作用相同，只是不需要 `with` 块。

### 安装第三方包 <a id="installing-a-third-party-package"></a>

```python
%pip install unidecode
from unidecode import unidecode
```

`%pip install` 是 Jupyter 魔法命令语法，会在您的代码运行之前被改写为真正的 `await micropip.install([...])` 调用——它必须独占一行，并且位于顶部，就像在笔记本中一样（例如把它写在 `if` 里面是行不通的）。这只适用于**纯 Python** 包，即没有编译代码/C 扩展的包；pygal/matplotlib/plotly 不需要这样做，因为它们已经预先打包，但 PyPI 上大多数小型纯 Python 工具都可以这样顺利安装。

## 发布到商店 <a id="publishing-to-the-store"></a>

每个 Gramplet 在 [`gramplet-store/`](https://github.com/dsblank/gramps-connect/tree/main/gramplet-store) 中占一个文件夹，以其 `id` 命名（文件夹名必须与清单自身的 `id` 字段一致）：

```
gramplet-store/
  <slug>/
    manifest.json   # 必需
    code.py         # 必需 -- Gramplet 的 Python 源代码
    icon.png        # 可选（png/jpg/jpeg/svg/webp）
```

`manifest.json` 字段：

| 字段 | 必需 | 含义 |
|---|---|---|
| `id` | 是 | 必须与文件夹名一致。 |
| `name` | 是 | 作为该条目在商店中的标题显示。 |
| `description` | 是 | 显示在商店中名称的下方。 |
| `version` | 是 | 普通的 semver，例如 `"1.0.0"`——每当 `code.py` 或清单发生变化时都要递增，以便已安装的副本能检测到有可用更新。 |
| `author` | 是 | 在商店中显示。 |
| `category` | 是 | 一个简短标签（`"example"`、`"detail"`、`"utility"`、`"chart"`……），用于对条目分组/筛选。 |
| `views` | 否 | 该 Gramplet 可以添加到哪些对象类型视图（`"person"`、`"family"`……）。省略表示“所有类型”。 |
| `listensToSelection` | 否 | 所选记录变化时，该 Gramplet 是否应重新运行。 |
| `listensToFilter` | 否 | 当前筛选器（搜索框或筛选器选择器）变化时，该 Gramplet 是否应重新运行。 |

添加或编辑条目后，重新生成 `catalog.json`——应用实际获取的唯一文件：

```sh
npm --prefix app run build:gramplet-catalog
```

它会校验每个条目（必需字段齐全、`id` 与其文件夹一致、`version` 符合 semver 格式、`code.py` 非空），并在遇到第一个问题时明确报错，而不是发布一个有问题的目录。

## Gramplet 目前还做不到的事 <a id="what-gramplets-cant-do-yet"></a>

如今 Gramplet 对家谱是只读的——它们可以查询（`filter()`/`get_object()`），但不能编辑或创建对象。对于其他类型的 Gramps 插件（工具、报告），也还没有对应的机制。这些方面的现状见[路线图与已知限制](Roadmap.zh_CN)。
