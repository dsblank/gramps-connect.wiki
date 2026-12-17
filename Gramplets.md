<!-- wiki-i18n:available-in:start -->
🌐 *Also available in: [Deutsch](Gramplets.de) · [Español](Gramplets.es) · [Français](Gramplets.fr) · [Nederlands](Gramplets.nl) · [简体中文](Gramplets.zh_CN)*
<!-- wiki-i18n:available-in:end -->

# Gramplets and the Add-on Store

Gramplets are Gramps Connect's add-ons: small Python programs that query
the tree and show a result, such as a table, a chart, plain text or HTML.
To write your own, see [Writing Gramplets](Writing-Gramplets).

![Installing the Age at Death by Decade Gramplet from the Gramplet Store, then running it from the Gramplets menu: it opens in a window of its own and draws its chart](images/gramplets.gif)

## Two kinds of Gramplet

- **Gramplets** run from the **Gramplets** menu, in a window of their own.
- **View Gramplets** sit in a panel under a list (People, Families, or any
  other record type) and follow what you select there.

## Real Python, in your browser

Each Gramplet is real Python, running directly in your browser tab under
[Pyodide](https://pyodide.org/) (CPython compiled to WebAssembly), against
locally built wheels of Gramps' own `gramps.gen.lib` data model. Nothing is
installed on your machine, and nothing runs on a server. See
[Architecture](Architecture#add-ons-run-python-in-the-browser).

That also means every Gramplet is editable. Open one in the app's Gramplet
editor and you're looking at its actual source, which you can change: how
a chart looks, what a lookup searches for, or a new Gramplet from scratch,
all without leaving the app.

## Who can use Gramplets

Anyone logged in to the tree can **run** its Gramplets. Only the tree's
**Owner** or a site **Admin** can **write** them: create one, edit its
code, or install, update or remove one through the Store. For everyone
else, the Store, **New Gramplet…** and the edit pencils don't appear.

| Role | Run Gramplets | Write / install Gramplets |
|---|---|---|
| Guest | ✓ (except private ones) | — |
| Member | ✓ | — |
| Contributor | ✓ | — |
| Editor | ✓ | — |
| Owner | ✓ | ✓ |
| Admin | ✓ | ✓ |

### Why writing needs Owner rights

A Gramplet's code runs in the browser of everyone who uses it, so changing
it affects the tree for everyone, not just your own edits. That takes more
than an Editor's usual rights.

### Private Gramplets

A Gramplet is stored as an ordinary Media object tagged *Gramplet*, so the
usual privacy rules apply: if it's marked private, Guests won't see it.

### Gramplets that change data

Only an Owner or Admin can turn on **Allow data changes** for a Gramplet
(see [Changing data](#changing-data)). Anyone can open such a Gramplet
and see a **preview** of what it would change, which saves nothing.
**Saving** its changes takes **Editor** rights or above (the server's own
add, edit and delete permissions), so for Guests, Members and Contributors
the **Save these changes** button is disabled.

## The Gramplet Store

The Store is a catalog inside the app: open it from
**Gramplets → Gramplet Store…**. It has two tabs, **Gramplets** and **View
Gramplets**. Install, update or remove any entry with a click.

The Store shows each entry's description, not its code. A Gramplet is
downloaded only when you install or update it, and is checked against the
Store's listing first, so what's installed is exactly what was published.
To read a Gramplet's code, install it and open it in the Gramplet editor.

A Gramplet installed from the Store keeps the name of whoever wrote it,
shown under its name in the Gramplet editor.

Each entry also shows its license, a Help link to a page on how to use
it, and a link to its homepage, where its code lives and problems are
reported, when it has them. An installed Gramplet with a help page has a
**?** button, on its tab or in its window's title bar, that opens it. An entry that
carries code kept in someone else's repository says which repository,
and which exact version of it (a commit), so it's clear the code is
theirs and what was packaged. An entry that needs a newer Gramps Connect
says so, and can't be installed or updated until you upgrade.

Removing or updating a Gramplet can be undone from History, like any
other change.

### After installing

- An installed Gramplet appears straight away in the Gramplets menu,
  grouped by its category.
- An installed View Gramplet is added to a list with the **+** in that
  list's View Gramplets panel.

### New Gramplets without upgrading

The Store is published separately from Gramps Connect's own releases. The
catalog is static content
([`gramplet-store/`](https://github.com/dsblank/gramps-connect/tree/main/gramplet-store)
in the repo) that the running app fetches, not part of the app build, so
new Gramplets can appear without anyone upgrading Gramps Connect.

### Hearing about new Gramplets

Gramps Connect checks the Store in the background shortly after it starts,
then once a day while it stays open. It looks for Gramplets added since
you last opened the Store, and for newer versions of
the ones installed in this tree. Only people who can install Gramplets
(Owners and Admins) are told.

When there's something new, a small notice says so, with an **Open**
button that goes straight to the Store. A dot also appears on the
**Gramplets** menu, with a count next to **Gramplet Store…**. Opening the
Store clears them.

What you've already seen is remembered by each computer (and by each
browser on it). So the first check on a computer can't tell what you've
seen elsewhere. It counts the Gramplets added to the Store in the last 30
days as new, and treats everything older as already known, so you aren't
told about every Gramplet at once.

To turn the check off, switch off **Check for Gramps Connect news** in
**Preferences → General**. It also turns off the blog check on the Help
menu, and is a setting for this browser only.

### Gramplets in the Store

These run from the Gramplets menu:

| Gramplet | What it does |
|---|---|
| Age at Death by Decade | Chart of the median age at death for each decade of birth or death |
| Attribute Usage | A table of the attribute types in use in the tree: one row per type, with how many people, families, events, media, sources and citations have it, and how many links to events (a person's part in an event, such as their age at it) and to media. Click a count to list those records below the table, with their values and links to them (and, for links, to the event or photo); click a Total to list them all. Click a column title in that list to sort |
| Islands | The groups of people in the tree that aren't connected to each other, largest first; open one to see who's in it and when each was last changed, or tag them all (see [Finding islands](#finding-islands)) |
| Mark Unsourced People Private | Marks everyone with no source at all as private — changes data, so opening it previews who would change, and **Save these changes** saves it (see [Changing data](#changing-data)) |
| People Without Sources | Everyone with no citation anywhere: not on themselves, their names, attributes, addresses, associations or photos, their events or their part in them, or their link to their parents' family (a whole-tree scan with a progress bar) |
| Possible Duplicate People | Same-named people born within a few years of each other, to check and merge |
| Tag People | Adds a tag you pick from a list to everyone in the current People filter — changes data, so nothing is saved until you click **Save these changes** |

### Finding islands

The Islands Gramplet finds the parts of a tree that aren't connected to
each other. An island is a group of people linked through families, and
through associations unless you untick **Count associations as
connections**, with no link to anyone outside the group. Most trees are
one large island plus a few strays: a branch that was imported but never
attached, or a couple entered on their own.

Click **Find islands** to scan the tree. A bar shows how far it has got;
on a tree of 100,000 people it takes about 20 seconds. The islands are
listed largest first. Each is named after its most common surnames and,
for islands of up to 1,000 people, its earliest-born person. The island
with your [home person](Search-and-Filters#the-home-person) says so. People
with no family and no associations are listed together as **On their
own**, and families with no one in them as **Empty families**.

Pick an island under **Open an island** to list its people and families.
Click any of them to open it.

### When an island's people were entered

Next to each person and family in an opened island, **Last changed** shows
when that record was last changed: the latest entry for it in History.
Click the column title to sort by it. People entered in one sitting sort
together, and the date can point you to your notes from that day, which
helps to work out where a stray group belongs.

### Tagging an island

To work with everyone in a small island, choose a tag under **Tag everyone
in this island**: the window shows who would get it, and **Save these changes** saves it
(see [Changing data](#changing-data)). Then filter the People list by that
tag.

To use a tag that doesn't exist yet, choose **New tag...** and type its
name. **Save these changes** then makes the tag and tags everyone in one change, so
**Undo** takes back both. A name that's already a tag just uses that tag.

### View Gramplets in the Store

These sit under a list:

| View Gramplet | What it does |
|---|---|
| Age-at-Death Histogram | Interactive plotly histogram of age at death across the tree (or the current filtered list) |
| All Relationships to Home Person | Every way the selected person is related to your Home person, with the common ancestors each one goes through |
| Attributes / Backlinks / Children / Citations / Coordinates / Events / Gallery / Notes | Desktop-Gramplet-style detail panels for the selected record |
| Bibliography | Every source behind the selected record (its own citations, its names', events' and families', and a person's link to their parents), as a numbered list in the tree's citation formats, with Copy (see [Bibliographies in your own Gramplets](#bibliographies-in-your-own-gramplets)) |
| Born In | Lookup by birthplace |
| Contextual Family Trees | The selected person's family drawn in context, with each couple's own families around them; click a person to see their birth, marriages and death, double-click to move to them. By José Luís Cabral de Moura Borges, whose code it carries (see [Gramplets with several files](#gramplets-with-several-files)) |
| Crossing Relationships | Queries that reach across records: people born and died in the same place, well-sourced people with no notes, families with more than 4 children |
| Family Timeline | A family's lives as bars on one time line: the parents' homes and marriage, everyone's age at each family event, and each child's own partners and children (see [The family timeline](#the-family-timeline)) |
| GOQL Query | Type a raw GOQL where clause, and pick field expressions as columns |
| Hello Table | The minimal starting example |
| People Search | A live, as-you-type search of People by name, gender and death date |
| Phonebook Surname Sort | Accent-folding surname sort (e.g. "Müller" sorts next to "Muller") |
| Relationship to Home Person | How the selected person is related to your Home person, with a chart of the people in between (see below) |
| Selected Record | Reacts to whichever record is currently open |
| To-Do / Todo Tracker | Tracks research to-do items across the tree |
| Tree Statistics | A dashboard of record counts and derived percentages |

### Which lists a View Gramplet is for

Each View Gramplet says which lists it can be added under: one (most are
for People), a few, or all of them. The Store shows this beside its name,
for example **Person** or **Person, Family**, or **All**.

When you write your own, choose them under **Views** in the Gramplet
editor. Pick as many as it makes sense for, or leave it empty for every
list.

### The family timeline

**Family Timeline** draws a family's lives as bars on one time line, from
birth to death. The parents are at the top, with the homes they lived in
before they married inside their bars. The marriage is a blue line with
its date and place, and the homes the family moved to are labelled along
the top. Under every bar is that person's age at each family event: a
child's birth, a move, a death. Inside each child's bar are the people
they married and the children they had. Click anyone to open them.

Select a family to draw it. Select a person to draw one of their families:
their own first, then the one they were born into, with a **Family** menu
under the chart to switch. With nothing selected it draws your Home
person's.

Select several families (Ctrl+click or Shift+click) to draw them one under
another, oldest first. They share one time line, so the same year is in
the same place in each, and you can see, for example, which of a couple's
children were raising families at the same time. Up to 10 are drawn.

Select several people to compare their lives: a bar each, oldest first,
with everyone's age at the others' births and deaths. It works for people
who aren't related too. Up to 30 are drawn.

Someone with no death recorded is drawn up to today if they were born
less than the **Living age limit** ago (under **Living people** in
[Preferences](Administration-and-Settings)). Otherwise their bar ends at
the last thing known about them and trails off with a dashed outline.
People with no dates at all are named under the title instead.

The design follows José Luís Borges'
[nuclear family timeline](https://revealinginformation.blogspot.com/p/nuclear-familys-timeline.html).

### Partners in a family timeline bar

Inside each child's bar (and each person's, when you compare people) a
solid line marks each marriage, with the partner's name and their age at
the wedding in parentheses, for example **Loma (20)**. A divorce is a dotted
line labelled **div. Carl (40)**, and a partner's death a thin grey line
labelled **† Loma (40)**, with the partner's age then. Divorces and deaths
are shown only if they happened during that person's own life, and they
count as events for the ages under the bar. When labels would run into
each other, the later one moves up a row.

Each child is drawn once, under the partner they were born to. A child
who is also listed in a parent's later family, say with a step-parent,
isn't repeated there. Gramps Connect picks the family where the child is
a birth child of both partners, and if that doesn't settle it, the one
that had begun by the time they were born.

### The relationship chart

**Relationship to Home Person** says how the selected person is related to
your Home person, in the same words Gramps Desktop uses ("second cousin
once removed", "father-in-law"). Below that it draws the people the
relationship goes through.

The chart is drawn the way a family tree would show it. For an ordinary
relationship that's the genealogist's "inverted V": the common ancestor is
at the top, or the ancestor couple side by side. Your Home person's line
runs down the left and the selected person's down the right, one row per
generation. In a "removed" relationship one side is simply a row longer.
Each card shows the person's name (in your tree's name format), their years
and how they're related to your Home person; hover over a card for their
full dates. Click a card for the same choices as a person in a Gramplet
table: open them in People, or show them on the Map, Timeline or Tree.

A spouse shows as two cards joined by rings, and a direct ancestor or
descendant is a single column.

### Finding the connection

gramps-web-api (3.26 or later) searches for the shortest chain of parents,
children, siblings and marriages between the two people. It only looks at
the people near them, so the answer comes in about a second even on a tree
of 100,000 people. A chain can be up to 15 links long, which reaches about
seventh cousins; past that, the Gramplet says no relationship was found.

The same connection taken the long way round, such as "my father's son"
for "my brother", isn't counted as another one.

### More than one connection

Two people can be connected several ways: cousins who married, or descent
from one ancestor down two lines. The sentence and the chart start with the
shortest, and when there are others (up to five), page buttons above the
chart step through them. Next to the buttons is what each one makes the
selected person, so you can see at a glance whether it's the same
relationship by another route or a different one.

### In-laws

The search goes through marriages as well as blood lines, so it finds your
spouse's relatives ("father-in-law"), your relatives' spouses
("sister-in-law") and their relatives. Each person who married in sits
beside their spouse, joined by rings.

Gramps has no word for some of these, such as your brother-in-law's wife.
Those cards build the name from the last person Gramps did name, in your
language: "brother-in-law's wife".

Past that person, blood relatives are named the way Gramps would name
them from there, so a long line reads "granduncle-in-law's third cousin
twice removed" rather than "granduncle-in-law's father's mother's ...
son's son". Each further marriage adds one more step to the name:
"daughter-in-law's brother's partner's grandfather".

### Connections through several marriages

Some people are connected through a marriage in the middle of the chain,
such as your sister-in-law's cousin. The chart draws each family on either
side of the marriage the usual way and puts them side by side, joined by
the rings: your family on the left, down to your brother; his wife beside
him; her family on the right, up to the grandparents she shares with her
cousin and down to the cousin.

Where two people are siblings, their parents are drawn above them, as in
any family tree. In the rare chain that would draw two cards on top of each
other, the chart gives everyone a column of their own instead, as a
staircase.

### Relationship charts in your own Gramplets

The chart is part of the app, not drawn by the Gramplet, so any Gramplet can
show one. `db.get_relationship_paths()` finds the chains between two
people. Each chain lists every person on it, how they're linked to the
person before them, and a label saying how they're related to the first
person. `relationship_chart(paths)` draws a chain, or several with page
buttons. Options limit the search to blood relatives (`blood_only=True`),
to fewer links (`depth`), or to fewer chains (`max_paths`). A path is plain
data, so a Gramplet can change any card's label first, or build a path of
its own. See the editor's **Writing a Gramplet** help.

### Clicking a person in a drawing

In a Gramplet's drawing, such as Contextual Family Trees, clicking a
person opens a small popup beside them. It shows their recorded birth,
marriages and death, with dates and places, and two buttons: **Edit
person** opens their editor, and **Make this person the root** selects
them, so a Gramplet that follows the selection redraws around them.

Double-clicking a person makes them the root straight away. A click
anywhere else, or Escape, closes the popup.

### Drawings fill their window

In a Gramplet's window, a drawing such as Contextual Family Trees fills the
window and stays centered. Make the window bigger, or maximize it, and the
drawing grows with it; make it smaller and the drawing shrinks, always
keeping its shape so all of it stays in view. Anything below the drawing,
such as its settings, is reached by scrolling down.

In the panel below a list, a drawing keeps its usual size.

### Saving a drawing as an image

A Gramplet's drawing, such as Contextual Family Trees, has an **Export
image** button (⭳) next to its zoom buttons, the same one the tree and fan
charts have. It saves the drawing as SVG, PNG, JPEG or PDF.

Choose **Whole chart** to save the entire drawing however it is zoomed or
panned on screen, or **Current view** to save just what you see.

### Your own popups and dialogs

A Gramplet can show its own content when a person in its drawing is
clicked. Give the drawing a key, `html(svg, key="chart")`; on the run
the click starts, that call returns the clicked person's handle instead
of the app showing its popup.

To show something in a dialog, decorate a function with
`@st.dialog("Title")`, as in Streamlit. Whatever the function writes
(`print()`, `html()`, tables, buttons and other controls) appears in a
dialog when it is called:

```python
@st.dialog("Person")
def show(handle):
    person = sync_db.get_person_from_handle(handle)
    print(person.get_primary_name().get_name())

clicked = html(svg, key="chart")
if clicked:
    show(clicked)
```

### Bibliographies in your own Gramplets

Like the relationship chart, a bibliography is drawn by the app, so any
Gramplet can show one: `bibliography(citations, title=None)` takes a
citation or a list of them (Citation objects, records from
`citations()`, or their handles) and lists them the way Gramps' reports
print endnotes. Each source appears once, numbered, with its citations
lettered below it:

```
1. "St Peter's Parish Register", Leeds
   a. p. 12, no. 96 - 3 May 1820
   b. p. 40, no. 311 - 9 June 1823 [High]
2. Jane Doe, "A History of Leeds", London: Smith & Co., 1890
   a. p. 45
```

Every citation is written exactly as its own Formatted citation shows it:
its manual text, or the format chosen for it, for its source, or for the
tree (see [Citations](Citations)). A citation with manual text is an entry
of its own, since its text already names the source.

The list is sorted the same way as **Citations** beside a record: sources
by their repository, then by title, and each source's citations by date,
then by page. A source with no repository comes after those that have
one, and an undated citation after the dated ones. A call number can
appear in the written-out citation, but it doesn't change the order, and
neither does the order the Gramplet passes the citations in. Repeats are listed
once, a citation the viewer can't see is left out, and **Copy** copies
the whole list, italics included. A source's number and a citation's
letter are links: click one for the same menu a record in a Gramplet's
table offers, e.g. **Open in Sources** or **Open in Citations**. The **Bibliography** View Gramplet in
the Store is a complete example.

### Charts in your own Gramplets

A Gramplet can show charts, and the app draws them for you. For an
interactive chart, build a [Plotly](https://plotly.com/python/) figure and
`print()` it:

```python
import plotly.graph_objects as go
fig = go.Figure(go.Bar(x=["Births", "Marriages", "Deaths"], y=[42, 18, 37]))
fig.update_layout(title="Events by type")
print(fig)
```

The chart appears with Plotly's usual zoom, pan and hover, and it resizes to
fit its window. For a still image, `print()` a
[Matplotlib](https://matplotlib.org/) figure the same way, or pass a
[pygal](https://www.pygal.org/) chart's own SVG to `html()`:

```python
import pygal
chart = pygal.Bar()
chart.title = "Events by type"
chart.add("count", [42, 18, 37])
html(chart.render(is_unicode=True))
```

Alongside charts, `html(markup)` shows your own formatted HTML or SVG, and
images (including ones you build in the Gramplet and pass as a data URL).
Links in that markup work too: a link to a record (`#/person/…`) opens it in
the app, and a link to an outside page (a source's web address or DOI, say)
opens in a new tab. The **Pygal Charts** Gramplet in the Store is a complete
example.

### Your Preferences in your own Gramplets

A Gramplet that uses Gramps' own code shows names and places, and
decides who may still be living, the way the rest of the app does. Before
every run, the tree's Preferences are handed to Gramps as its own settings:

- **Living people**: the living age limit, which Gramps code reads as
  `config.get("behavior.max-age-prob-alive")`.
- **Names**: the name format, so Gramps' name displayer
  (`gramps.gen.display.name.displayer`) writes names the same way. The
  tree's own name formats come too, so a name set to display a particular
  way still does.
- **Places**: whether places are written from their hierarchy, and which
  place format, so Gramps' place displayer
  (`gramps.gen.display.place.displayer`) matches the app's place titles.
- **Dates**: how far an "about" date reaches
  (`config.get("behavior.date-about-range")`). The chosen date format can
  be read as `config.get("preferences.date-format")`, but Gramps' own
  date display isn't available in Gramplets yet.

Desktop Gramps reads the same settings from its own Preferences, so
Gramplet code written this way behaves the same in both.

## Result tables

Many Gramplets show their result as a table. These work the same in a
View Gramplet tab and in a Gramplet's own window.

### Links to records

A record in a table is a link, labeled the same way as everywhere else in
the app, for example in a record's **Referenced by** list: its Gramps ID
first, then a person's name, a family's parents, an event's type and date,
or a citation's source and page. Names and dates follow the tree's
**Preferences**.

A family link shows its parents' names even when the Gramplet only looked up
the family itself. The app finds the names when the Gramplet finishes, so a
long run's partial results may show just "Family" until then.

Click the link for a menu that opens the record in its list, or shows it on
the Map, Timeline or Tree.

### Sorting

Click a column title to sort the table by that column. Click it again to
reverse the order, and a third time to go back to the order the Gramplet
gave. A ▲ or ▼ marks the column the table is sorted by.

Rows that match in that column are put in order by the other columns, left
to right. Numbers sort as numbers (9 before 10), records sort by name rather
than by Gramps ID, and empty cells go last.

## The View Gramplets panel

On each list (People, Families, Events, …), the View Gramplets you've added
show up as tabs in a collapsible **View Gramplets** panel under the table.

The panel starts collapsed, and a View Gramplet only runs while the panel
is open: expanding it runs the selected tab. Keeping the panel collapsed
costs nothing, since no Python is loaded until you open it.

The first run in a session also loads the in-browser Python runtime, so it
can take a few seconds. Later runs are quick.

### A bigger view of a View Gramplet

Click ⤢, at the right end of the row of View Gramplet tabs, to open the
selected one in its own floating window, the same kind a Gramplet gets: drag it by its title bar,
resize it from any edge or corner, or maximize it. Your browser remembers
each View Gramplet's window size and position separately.

Minimize it (▾) and it becomes a chip at the bottom of the screen, next to
any minimized Gramplet windows. Click the chip to bring it back.

### Several View Gramplets open at once

Each View Gramplet gets its own window, so you can have several up side by
side. The window stays on its View Gramplet: switching to another tab
leaves it open and shows the new tab in the panel, where you can open that
one in a window of its own too. Each window updates whenever its View
Gramplet would in the panel, for example when you pick another row in the
list.

You can collapse the panel to give the list its room back and keep the
windows up. Close a window, or click **Show here** on its tab, to put its
result back in the panel. A window also closes when you go to a list that
View Gramplet isn't added to, or remove it from the list.

## Gramplets in their own window

A Gramplet (as opposed to a View Gramplet) isn't tied to any list. Pick one
from the **Gramplets** menu, grouped into submenus by category once there's
more than one, and it opens in a floating window.

### Running

A Gramplet runs as soon as its window opens. One that needs input first,
such as a surname or a number of generations, draws its own fields and a
**Run** button, the same widgets View Gramplets use.

Gramplets that change data (marked ✎ in the menu) only show a preview
until you click **Save these changes** below it. See [Changing
data](#changing-data).

### The list behind it

If a list is open in the main view, the Gramplet sees its selected record
and its current filter, as they were when the run started. Navigating
elsewhere afterwards doesn't change a run in progress.

### Progress and Cancel

A longer Gramplet shows a progress bar while it works. **Cancel** stops it
right away and keeps whatever it had produced so far.

### Working while it runs

Minimize a window (▾) and it becomes a small chip at the bottom of the
screen showing how far along it is; the run carries on. When a minimized
Gramplet finishes you get a notification with a **Show** button.

Several Gramplets can run at the same time (up to five windows), each
independently, and they stay open as you move between views.

### Moving and resizing

Drag a window by its title bar, resize it from any edge or corner, or maximize it
(⤢, or double-click the title). Each Gramplet remembers its window's size
and position in your browser.

### Editing its code

For the tree's Owner or a site Admin, the window's title bar has a pencil
(✎) that opens the Gramplet editor. Saving restarts the window with your
changes.

### Tab completion in queries

In the Gramplet editor, the query strings you pass to `people()`,
`families()` and the other record functions, and to `filter("Person",
...)`, `count(...)` and `db.get_number_of(...)`, get the same Tab
completion as the GOQL search box (see [Search and
Filters](Search-and-Filters#tab-completion-in-goql-search)). The
record type comes from the function, or from `filter()`'s first
argument. The list opens right at the cursor.

Everywhere else in the code, Tab indents as usual. Inside a `"..."`
string, a suggested quote comes out as `'`, so it doesn't end your Python
string. f-string parts like `{surname}` are treated as values.

### Closing

To run a Gramplet again from the start, close its window and pick it from
the menu again. Closing a window that's still running asks first, and so
does leaving or reloading the page. Closing the browser tab stops every
run.

Results are shown in the window only; they aren't saved anywhere yet.

## Changing data

A Gramplet (never a View Gramplet) can change and delete records once
**Allow data changes** is turned on for it. These Gramplets are marked ✎
in the menu, and nothing they do is saved until you ask.

### Preview first

Opening the window shows a preview. Nothing is saved; below the output, a
yellow **Preview** box lists each record that would be added or changed,
with every changed field's old and new value, and each record that would
be deleted, with how many other records still refer to it. A field that
points to another record, such as a tag or a place, shows that record's
name, even when it's a record the same run is making (a new tag, say).

Changing one of the Gramplet's own fields or buttons (a tag to use, a
name to look for) updates the preview. That never saves anything, even
right after a save.

### Save these changes

Once you've read the preview, **Save these changes**, below it, saves
exactly that: the Gramplet runs again with the same choices and the same
list behind it, this time for real. If the preview wouldn't change
anything, there's no button.

Each group of changes is saved as one transaction, so it shows up as one
entry in the tree's history. While a saving run's result is shown, the
title bar says **Saving changes**, and the box below the output turns
green and marks each group *saved*.

If the server refuses a group, most likely because someone else changed
one of its records after the Gramplet read it, none of that group is
saved, the run stops with an error, and groups saved before it stay saved.

### Undo

After a save, the window shows how many groups it saved and an **Undo**
button below the output, which takes them back, last first. Undo refuses a group
whose records someone has changed since, rather than overwriting those
edits. It's only offered for the window's current result: changing one of the
Gramplet's fields, or closing its window, ends it.

For how to write a Gramplet that changes data, see
[Writing Gramplets](Writing-Gramplets#changing-data-from-code).

## Gramplets with several files

Most Gramplets are a single piece of code, written and changed right in
the Gramplet editor. A larger one can come as several Python files, the
way a desktop Gramps add-on is a folder of files. Its code can then
import its own files by name.

### Adding one

Such a Gramplet is a zip file holding `gramplet.json` (its name, kind,
views and other settings), `gramplet.py` (the code that runs), and its
other files. The tree's Owner or a site Admin adds it with
**Gramplets → Upload Gramplet Zip…**. It's stored in the tree like any
other Gramplet, so everyone using the tree has it, and nothing is
downloaded from elsewhere when it runs. Undo it from History like any
other change.

If its `gramplet.json` doesn't name an `author`, you become its author,
the same as for a Gramplet you write in the editor.

### Changing one

The Gramplet editor changes its name, description, views and other
settings, and its own code (`gramplet.py`) the same as any Gramplet's:
edit it, try it with **Dry run**, and save. Saving writes the change
back into the zip.

A **File** list picks which of its files to look at. The other files are
shown but can't be changed in the editor. To change one of those, change
the files and upload a new zip.

Two Gramplets can both have a file of the same name, such as
`utils.py`. Each one only sees its own.

## What Gramplets can't do yet

There's no equivalent yet for other Gramps add-on types (tools,
reports). See [Roadmap and Known Limitations](Roadmap) for the current
state of these.
