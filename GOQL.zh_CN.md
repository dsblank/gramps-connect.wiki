<!-- translated-from-sha: d91343c316e0 -->
<!-- wiki-i18n:available-in:start -->
🌐 *[English](GOQL) · [Deutsch](GOQL.de) · [Español](GOQL.es) · [Français](GOQL.fr) · [Nederlands](GOQL.nl)*
<!-- wiki-i18n:available-in:end -->

# GOQL

Gramps Connect 中的每个列表视图——成员、家庭、活动等等——都有一个搜索框。默认情况下，在其中输入内容会对该视图的几个常用字段做一次快速的纯文本匹配（成员视图：Gramps ID 和姓名；地点视图：ID、标题和地名；依此类推）——足以应付大多数日常搜索，之所以作为默认，是因为它比查询语言更简单。

搜索框旁边有一个复选框：**“Use Gramps Object Query Language”（使用 Gramps 对象查询语言）。** 勾选它后，同一个搜索框就改为接受一个完整的 GOQL（gramps-object-query-language）条件——这是一种专门为查询 Gramps 记录而构建的小型语言，能做到纯文本匹配完全无法企及的事情：跨越关系进行查询（用数据库术语说就是连接——“父母同姓的所有家庭”），甚至可以反向跨越关系（“不再被任何东西指向的所有摘录”）。本页写给任何想要编写这类条件的人——不需要编程经验。

![在人物列表的搜索框中开启 GOQL，输入 'London' in birth.place.title，从每个人跨到其出生事件的地点：列表缩小为在伦敦出生的 18 人](images/goql.gif)

GOQL 也是 [Gramplet](Gramplets.zh_CN) 中 `filter()`/`db.get_number_of()` 调用以及 `people()`/`families()` 等函数的 `where=` 参数背后的机制——勾选复选框后在搜索框中输入的语法，同样可以在插件的 Python 代码中使用。（`db.get_number_of()` 和较旧的单独 `count()` 是 Gramplet API 中用于统计匹配记录数量的函数，而不是下文介绍的 GOQL 自己的 `any`/`len`——名字相近，用途不同。）

完全不想手写？每个列表标题旁的**“筛选器”按钮**以普通复选框的形式提供了几十条常用规则——可以用 AND/OR 组合、嵌套和取反——并在底层生成完全相同的 GOQL，以只读方式显示出来，让您看到它写了什么。详见概览页的功能列表。其中的“+ 新建自定义规则…”是该对话框中唯一仍需手写原始 GOQL 条件的地方，语法与本页完全相同——一旦保存并命名，此后就作为一个普通复选框重复使用，再也不用重新输入。

## 基本思路 <a id="the-basic-idea"></a>

查询总是在某个视图（成员、家庭、事件等）的上下文中编写，并且只是一个条件：

```python
surname == 'Smith'
```

它的含义是：*在成员视图中，查找姓氏等于 'Smith' 的记录*。您所搜索的视图决定了条件作用于哪种记录。

有几个符号会反复出现：

| 符号 | 含义 |
|--------|-------|
| `==`、`!=` | 等于 / 不等于 |
| `<`、`<=`、`>`、`>=` | 小于、至多、大于、至少（更早/更晚、更小/更大） |
| `and`、`or`、`not` | 组合多个条件，或对一个条件取反 |
| `in [ ... ]` | 与列表中的任意一个值匹配 |
| `'text' in field` | 只要 `field` 中任何位置包含 `'text'` 就匹配 |
| `like(field, 'pattern')` | 匹配一个文本模式，其中 `%` 代表“任意内容” |
| `regex(field, 'pattern')` | 匹配一个正则表达式，适合已经熟悉它的人 |

文本值放在单引号中（`'Smith'`）；数字则不用（`1968`）。

## 组合条件 <a id="combining-conditions"></a>

`and` 要求两边都为真；`or` 只需其中一边为真。两者读起来都很自然：`gender == Person.MALE and surname == 'Smith'` 找出所有姓 Smith 的男性，而 `given_name == 'John' or surname == 'Doyle'` 找出所有名叫 John 的人，*或者*任何姓 Doyle 的人。两者混用时与普通算术一样，乘法先于加法——`and` 先于 `or` 计算——但无论如何，括号都能让意图一目了然：`(gender == Person.MALE and surname == 'Smith') or given_name == 'Mary'` 找出所有姓 Smith 的男性，外加任何名叫 Mary 的人，不论性别。

`not` 对一个条件取反，只要括号里的内容*不*成立就匹配：`not (surname == 'Smith')` 是所有姓氏不是 Smith 的人。比较也可以像真正的 Python 那样连写——`Date('Jan 1, 1900') < birth.date.sortval < Date('Jan 1, 1950')` 找出所有严格出生在这两个日期之间的人，一行搞定，而不必写成用 `and` 连接的两个条件。

## 匹配文本 <a id="matching-text"></a>

除了普通的 `==`，还有几种更宽松的文本匹配方式，足以覆盖大多数日常搜索。`given_name in ['John', 'Jane']` 匹配列表中的任意一个名字——想加多少都可以。`'an' in given_name` 匹配名字中任何位置（Jane、Alexander、Susan……），不需要通配符。`like(field, 'J%')` 匹配一个模式，其中 `%` 代表“任意内容”，所以 `like(given_name, 'J%')` 会匹配 John、Jane、James 等。对于已经熟悉正则表达式的人，`regex(field, 'pattern')` 更加强大——`regex(surname, '^[SD]')` 一次就能找出所有的 Smith 和 Doyle，而 `like(...)` 必须为每个首字母单独写一个条件才能表达。

## 访问相关记录 <a id="reaching-related-records"></a>

字段不必直接位于您正在搜索的记录上。`birth` 和 `death` 从一个人指向其出生或死亡事件，所以 `birth.date.sortval` 就是该事件的日期，而 `birth.place.title` 再往前一步，到达该事件的地点。同样的思路也适用于其他记录类型：`father` 和 `mother` 从一个家庭指向每位父母自己的成员记录（`father.surname == 'Smith'`），`source` 从一条引用指向它所引用的来源，`enclosed_by` 从一个地点指向包含它的地点（比如一座城市所在的县——而且它可以自我连写，所以 `enclosed_by.enclosed_by.title` 会向上两级）。

比较的两边都可以是这样的路径，而不只是一个固定值，正是这一点让“父母同姓的家庭”这样的查询成为可能：`father.surname == mother.surname`。连写和比较可以自由组合——`father.birth.date.sortval < Date('Jan 1, 1850')` 从一个家庭出发前进两步（到父亲，再到*他的*出生事件），无需事先知道他们是谁，就能找出更早的世代。

一条路径能跨越多少跳没有限制，而且每一跳都可以落在完全不同类型的记录上。从家庭视图开始，`father.birth.place.title == 'Chicago, Cook, Illinois, USA'` 从家庭到达父亲自己的成员记录，从那里到他的出生事件，再从那里到该事件的地点——跨越三种不同类型的记录跳了三次，最终落在地点的名称上，全部写在一行里。同样的连写可以在任何视图中使用，只要符合上述关系所允许的组合即可。

## 集合：`any` 和 `len` <a id="collections-any-and-len"></a>

一个人只有一个出生事件，但可以有任意数量的子女、摘录、引用或附加的媒体——这些需要另一种检查方式。`any(c.given_name == 'Steve' for c in children)` 只要*任意一个*子女满足条件，就匹配该家庭；省略条件（`any(n for n in notes)`）则只是询问是否附加了任何东西，这就是 `not any(n for n in notes)` 找出没有记录任何摘录的人的方式。`len(...)` 问的是“有多少个”而不是“至少一个”——`len([c for c in children]) > 2` 找出有两个以上子女的家庭，而 `len([c for c in children if c.gender == Person.MALE]) > 1` 则把范围缩小到只数儿子。

两个计数可以相互比较：`len([c for c in child_ref_list if c.frel.value == ChildRefType.BIRTH and c.mrel.value == ChildRefType.BIRTH]) == len(children)` 会找出每个子女都是父母双方亲生子女的家庭。

列表也可以收集每个条目的某个字段，再用 `distinct(...)` 包住，每个不同的值只计一次：`len(distinct([f.father for f in parent_families])) > 1` 会找出在其各个父母家庭中有不止一位父亲的人（同一个人在其中两个家庭里都是父亲，只计一次），`len(distinct([e.place for e in events])) > 1` 则找出事件发生在不止一个地点的人。字段为空的条目会被略去，所以 `len([f.father for f in parent_families])` 统计的是有父亲的家庭数。目前 `distinct` 只能用于计数，并且需要服务器上的 GOQL 为 0.5.19 或更新版本。

要沿着集合中的某一个条目继续，给出它的位置即可：`parent_families[0]` 是一个人的第一个父母家庭，Gramps 将其视为此人的主要父母，路径可以像在 `father` 或 `birth` 之后那样继续。`parent_families[0].father.primary_name` 就是一个人的父亲；在家庭视图中，`father.parent_families[0].father.birth.place.title == father.birth.place.title` 会找出父亲与其本人父亲出生在同一地点的家庭。`families[0]`、`children[0]`、`citations[0]` 以及记录的其他集合同样适用。没有父母家庭的人在这里就没有值。

若要按条件而不是按位置挑选，就取列表推导式中的一个条目：`[a.value for a in attribute_list if a.type.value == AttributeType.OCCUPATION][0] == 'Farmer'` 会找出第一个“职业”属性为 Farmer 的人，`[f for f in parent_families if f.father.surname == 'Smith'][0].mother.primary_name` 则以同样的方式进入所选的家庭。

属性有一种简写：`attribute_list['Occupation'].value == 'Farmer'` 与上面的推导式含义相同。它适用于 Gramps 自带的属性类型，也适用于您自己创建的类型（“Film”、“发色”），可以用在记录本身，也可以隔一个链接使用（在引用中用 `source.attribute_list['Film'].value`）。

## 反向引用：`backlinks` <a id="reverse-references-backlinks"></a>

上面的每个集合都是*向外*延伸的——一个家庭自己的子女，一个人自己的摘录。`backlinks` 是唯一一个反向延伸的集合：家谱中是否有其他东西指向*这条*记录？它在全部十种记录类型中都可用，即使是那些自身没有向外集合的类型（标签没有自己的子女或摘录，但很多记录都可以被打上标签，所以 `Tag` 自己的 `backlinks` 条件可以找出没有被任何东西使用的标签）：

```python
not any(bl for bl in backlinks)                                    # 没有任何东西引用这条记录
any(bl._class == 'Person' for bl in backlinks)                     # 至少有一个成员引用它
any(bl for bl in backlinks) and len([bl for bl in backlinks]) > 1  # 被不止一个对象引用
```

正是这一点让“不再被任何人引用的所有来源”或“没有在此记录任何事件的所有地点”这类查询成为可能——在来源或地点视图中运行 `not any(bl for bl in backlinks)` 即可。

`_class` 是 `backlinks` 条件唯一可以检查的字段——引用者自身的记录类型（`'Person'`、`'Family'`……）。由于反向链接的引用者可以同时是十种记录类型中的任何一种，`_class` 无法像普通关系那样继续深入——不存在 `_class.primary_name`——但它确实支持对列表使用 `in`/`not in`：

```python
any(bl._class in ['Person', 'Family'] for bl in backlinks)
any(bl._class != 'Media' for bl in backlinks)
```

`len([bl for bl in backlinks])` 的用法与上面的 `len(...)` 完全相同。

## 算术 <a id="arithmetic"></a>

数字可以相加、相减、相乘和相除：`+`、`-`、`*`、`/`，以及向下取整的 `//`。`death.date.dateval[2] - birth.date.dateval[2] > 90` 会找出在出生年份之后 90 多年才去世的人；`(death.date.sortval - birth.date.sortval) // 365` 则计算两个确切日期之间的整年数（`sortval` 以天计）。在家庭视图中，`mother.birth.date.dateval[2] > father.birth.date.dateval[2] + 10` 会找出比父亲年轻十岁以上的母亲。

日期本身不是数字，所以要用它的 `.sortval` 或 `.dateval[2]`（年份）。当某个值缺失时，例如没有记录死亡，或出生事件没有填写日期，结果为空，而不会是错误的数值。

## 日期 <a id="dates"></a>

`Date('...')` 能理解普通的日期文本，所以 `birth.date.sortval >= Date('Jan 1, 1968')` 会找出所有在那一天或之后出生的人。有一点值得了解：`sortval` 始终是单一的时间点，不附带任何“大约”“之前”或“估计”之类的限定——输入为“1968 年之前”的出生日期与普通的“Jan 1, 1968”具有*相同*的 `sortval`，所以 `>=` 比较会把这个人算作在截止日期当天或之后出生，尽管“之前”的意思恰恰相反。当这种区别很重要时，请改为将 `birth.date.modifier` 与一个命名常量（例如 `Date.MOD_ABOUT`）进行比较。

## 命名常量 <a id="named-constants"></a>

有些字段，比如一个人的性别或一条引用的可信度，是与命名常量而不是原始数字进行比较——`gender == Person.MALE` 或 `confidence >= Citation.CONF_HIGH`——这些常量直接取自 Gramps 本身，因此永远不会与 Gramps 实际存储的内容脱节。

## 将值显示为一列 <a id="showing-a-value-as-a-column"></a>

用来筛选的路径同样可以显示出来：列表的“列”对话框（标题旁的齿轮）可以为任意表达式添加一列，例如 `birth.place.title` 或 `len(citations)`。参见[列表的列](Search-and-Filters.zh_CN#a-lists-columns)。

## GOQL 做不到的事 <a id="things-goql-cant-do"></a>

GOQL 是一小套固定的构建块，而不是一门完整的编程语言——任何超出上述模式的内容都会被报错拒绝，而不是去猜测其含义。

## 了解更多 <a id="learning-more"></a>

本页介绍的是日常用法；每个视图搜索框旁边的“i”按钮会列出*该*视图中可用的确切字段和关系。完整的语法参考——每个运算符、关系、集合和边界情况，以及各自背后的设计考虑——请参阅 [gramps-object-query-language](https://github.com/dsblank/gramps-object-query-language) 仓库（GOQL 所基于的项目）中的 [`where_expr.md`](https://github.com/dsblank/gramps-object-query-language/blob/main/docs/where_expr.md)。
