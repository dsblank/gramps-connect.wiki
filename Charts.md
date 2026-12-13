<!-- wiki-i18n:available-in:start -->
🌐 *Also available in: [Deutsch](Charts.de) · [Español](Charts.es) · [Français](Charts.fr) · [Nederlands](Charts.nl) · [简体中文](Charts.zh_CN)*
<!-- wiki-i18n:available-in:end -->

# Charts

Gramps Connect draws three kinds of family tree chart: ancestor and
descendant charts, a circular fan chart, and a Generations chart that shows
whole sibling rows. A fourth, the Relationship chart, shows how a person is
related to your home person. For places, the Places in time chart shows
what a place was part of, and what it contained, over the years.

![George VI in all three charts: the tree dragged along to his ancestors, the fan shaded by age at death and widened by a generation, and the Generations chart revealing his parents with its + button](images/charts.gif)

### Opening a chart

**View > Graphs, home person** opens the charts on your home person (see
[The home person](Search-and-Filters#the-home-person)). If you haven't set
one, it asks you to pick a person first. A person's or family's own Graphs
button opens the charts on that person, or on the family's father (its
mother if it has no father). A place's Graphs button opens the
[Places in time](#places-in-time) chart on that place.

## Ancestor and descendant charts

The classic tree layout, going up through a person's ancestors or down
through their descendants. Click and drag anywhere on the chart to pan
around. It can be exported like the fan chart (see
[Exporting a chart](#exporting-a-chart)).

### Expanding and collapsing branches

A box at the edge of what's shown, with more ancestors or descendants
beyond it, has a filled "+" on its outer side. Click it to show the next
generation of that branch.

A box that is showing its parents or children has an outlined "−" in the
same place. Click it to fold that branch back to a "+". Nothing is thrown
away: clicking the "+" again brings the branch back straight away, as
deep as it was before.

Collapsing only folds the box you clicked. If the same person shows up
twice in the tree (for example through a cousin marriage), the other copy
stays as it is.

### Adopted, step and foster children

Children who are adopted, stepchildren, or foster children are shown in
the tree like any other child. The line joining them to that parent is
dashed instead of solid, so you can tell them apart from birth children
at a glance. The same goes for an ancestor: if your link to a parent
isn't by birth, the line up to them is dashed.

Sometimes the same child is listed in two of a parent's families. For
example, a mother's son may be listed with his birth father and again
with the man she later married, who adopted him. He is still shown only
once under her, in the family where both parents are his birth parents,
with his own children and grandchildren below him. Starting from the
adoptive father instead shows the same son under him, on a dashed line.

### Coloring the boxes

The colored bar on the left edge of each box shows gender by default. The
**Color** menu in the status bar can switch it to **Tag**, **Attribute** or
**Filter**, which work as they do in the fan chart (see
[Coloring by tag or attribute](#coloring-by-tag-or-attribute) and
[Coloring by a filter](#coloring-by-a-filter)): the bar takes the
person's tag color, attribute value or filter match, and a legend appears
above the controls. The rest of the box stays as it is, so photos and
names are as easy to read as before.

If you've picked an attribute or filter in one chart, switching between
Tree, Fan and Generations keeps it. Each chart's Color choice is also
remembered in this browser, so it's still there the next time you open
Graphs.

## Fan chart

A circular "fan" of a person's ancestors.

### Shading by lifespan

An option shades each person's slice by how long they actually lived, so
long and short lives are visible at a glance.

### Coloring by tag or attribute

The **Color** menu in the status bar can also color each person by
something recorded about them. **Tag** uses each person's tag color, so
people you've tagged "ToDo" or "Brick wall" stand out. If someone has
several tags, the one highest in the tag order wins (see
[Ordering tags](Data-Model-and-Editing#ordering-tags)), as in Gramps,
and hovering a wedge lists all of them. A tag with no color of its own
(such as Gramps' ToDo) shows as dark grey, so its people still stand out
from the untagged ones.

**Attribute** colors people by one of their attributes; a second menu
picks which type, from the ones people in the fan actually have. Types
that only hold an ID, a different text value for every person (like an
imported _UID or RIN), aren't offered, since there's nothing to compare.
Numbers shade from light to dark, which suits a research level such as 1 to 6 for
how fully each ancestor has been researched. Other values, such as an
occupation, each get their own color: the eight most common ones, with the
rest shown as "Other".

A legend above the controls shows each color and how many people in the
fan have it, plus a grey "No tag" or "Not recorded" for everyone else. The
names in each wedge switch between dark and light text to stay readable on
whatever color a tag uses.

### Coloring by a filter

**Filter** in the **Color** menu highlights the people a filter matches:
they turn blue and everyone else grey, with a legend counting
"Matches" and "Others". A second menu lists the tree's saved Person
filters and the built-in ones, such as "Research gaps" (see [Search and
Filters](Search-and-Filters)), so any filter you've built for the People
list, such as "no birth date" or "born in Ohio", can be shown on the chart
as well. A filter that can't be used
right now (for example, one using a rule that has since been deleted) is
greyed out in the menu.

The last choice in that menu, **GOQL…**, opens a box for typing a query
instead, such as `birth.date.sortval < Date('1850')` for everyone born
before 1850. <Tab> completes field names as in the list search box. The
chart updates when you press Enter or leave the box. If the query has a
mistake, the box says what's wrong and the chart keeps its last good
coloring.

The chart only asks the server about the people it's showing, and asks
again when you show more generations.

### More or fewer generations

The status bar has "+" and "−" buttons to grow or shrink how many
generations are shown. Shrinking never re-fetches anything, so growing back
out is instant.

### Names and dates in each wedge

Each wedge shows the person's name with their birth and death dates
underneath, as much as fits, each line curved along its ring.

- A name too long for one line splits onto two: given names, then surname.
- Where only one line fits, the given name is kept, since that's what tells
  generations apart.
- In the narrow wedges of distant generations, the text turns to run
  outward from the center, fitting far more of each name.

With **Flip labels** on (the default), text that would otherwise read
upside down, in the lower half of the fan or wherever you've rotated it to,
is turned to read the right way up.

### Rotating the fan

Ctrl+drag (or Cmd+drag) anywhere on the fan, in either shading mode, spins
it around its own center, to bring a particular branch to the top.

- Hold Shift as well to turn it in 15° steps.
- A drag released within a few degrees of upright lands exactly upright.
- While the fan is turned, a small compass button in its top-right corner
  shows which way it's pointing. Click it to spin the fan smoothly back to
  its original orientation.

## Generations chart

The Generations chart shows a person's parents and their full sibling row,
including half, step and adopted siblings, which the ordinary ancestor
chart has no room to show. A horizontal divider marks the boundary between
generations.

Besides the scrollbars, you can click and drag anywhere on the diagram to
pan it, as on the other charts.

### Expanding and folding

A "+" keeps expanding outward. A full sibling row appears at every
generation you expand to, not just the person you started from.

A muted gray "−" appears next to any "+" whose branch has been revealed, to
fold it back down. The data stays loaded, so expanding it again is
instant.

### Half and step siblings

Full siblings are grouped together with one shared "+", since they always
expand into the same parents. A half- or step-sibling branch gets its own
group and label, each with its own line drawn up to its own father and
mother, rather than one ambiguous line in the middle.

A group is labeled "half" only when it shares one parent by birth. A group
that shares no parent by birth (e.g. a later spouse's own children from an
earlier marriage) is labeled "step", even though that later marriage's
family record otherwise looks just like a half-sibling one.

### Spouses

Select a person and choose **Show spouses** from their detail card to
show their spouse(s) beside their own card, wherever it appears in the
graph. Each spouse is shown as their own full sibling group, with their own
"+" to keep expanding.

Once a person's spouses are shown, the same button reads **Hide spouses**.
Choose it to take those spouse cards away again and get back to the chart
you had before.

Once the spouse is expanded, their children's line connects to both
parents, rather than just the person originally shown.

A spouse who already has a card on the chart, for example a first wife
who is already shown as one of the parents above, isn't shown a second
time. Only the spouses not yet on the chart are added.

### Children from several marriages

A person with children from more than one marriage gets a separate
children box per marriage, each with its own connector line drawn up to
that marriage's two parents.

### Children listed in more than one family

Sometimes the same child is listed in two of a parent's families. A common
case is a widower who remarries and adds his children to the new family as
his second wife's stepchildren. Each child is still shown only once, under
the family where they were born (both parents by birth), with their own
children and grandchildren below them.

The other family's box names them in a short note instead, for example
"Also listed here (Stepchild): John Smith". Click the note to select them.

### Who the other parent is

When only one of a couple's cards is on the chart, the line runs from that
person down to the children's box. The box then says who the other parent
is across its top, for example "with Jane Brown \*1850 †1910", so you can
tell several marriages apart without expanding anyone's spouses.

Once you use **Show spouses** and the other parent gets a card of their
own, the caption goes away, since both lines now lead to the box.

### The details card

Clicking a card opens that person's details in the lower left. When moving
around the chart takes that person off it, for example by making someone
else the root or folding their branch with "−", the details card closes
too, so it never shows someone who's no longer on the chart.

### Relationship badges

Any card whose tie to its parent isn't a plain birth relationship, sibling
or child alike, carries a small badge naming it: Adopted, Stepchild,
Foster, Sponsored or Unknown. These are the same Gramps relationship terms
used everywhere else in the app.

### Compact layout

A **Compact** checkbox, next to the chart's instructions, is on by
default:

- drops each card's photo,
- puts birth and death dates beside the name instead of below it,
- lists a sibling or children group as a vertical stack instead of side by
  side.

This keeps a wide sibling row manageable. Uncheck it for the larger
cards with photos.

### Coloring the cards

Generations cards are plain by default. The **Color** menu next to
**Compact** can add a thin colored bar to the left edge of every card,
by **Tag**, **Attribute** or **Filter**, the same choices as the fan chart
(see [Coloring by tag or attribute](#coloring-by-tag-or-attribute) and
[Coloring by a filter](#coloring-by-a-filter)), with a legend above the
controls. Hovering a card says why it has its color. Set it back to
**None** for plain cards.

## Relationship chart

**Relationship**, the fourth choice beside Tree, Fan and Generations, shows
how two people are related: a sentence such as "Mary Flora is Douglas
Blank's first cousin-in-law five times removed", and below it the people in
between, drawn as a family tree. It's the same chart the
[Relationship to Home Person](Gramplets#the-relationship-chart) Gramplet
shows.

### Picking the two people

Two boxes across the top hold the people being compared. The first starts
on your [home person](Search-and-Filters#the-home-person), the second on
the person the chart is on. Click either box to search for someone else.

The sentence describes the second person in terms of the first. The swap
button between the boxes turns it around, so you can read the relationship
from either side.

Picking someone here only changes this chart; the Tree, Fan and
Generations charts stay on their person. The first box keeps its choice
while you move the chart to someone new, so you can check one person
against several. The second box goes back to the chart's new person.

### Comparing from someone in the chart

Click a person in the chart for **Use as first person** or **Use as second
person**. This puts them in that box and redraws the chart, so you can
follow a connection one person at a time without searching for each.

### Names for distant in-laws

When Gramps has no single word for someone, for example someone related
through two marriages, the sentence and the cards name them from the
last person Gramps could name: "granduncle-in-law's third cousin twice
removed". Each marriage after that adds one step, so the name stays
short however many generations the line goes through.

### More than one connection

When the two are connected more than one way (up to five), page buttons
above the chart step through them, each with what it makes the chart's
person. The search runs on gramps-web-api and follows parents, children,
siblings and marriages up to 15 links.

## Places in time

Borders move, places are renamed, and a town can belong to one county for a
century and another one after that. The Places in time chart shows all
of that for one place. Open a place and choose **Graphs**.

The place you started from sits in the middle. The places it was inside
are above it, all the way up, and the places inside it are below. Each
line is labeled with the dates of that link, such as "before 1945" or
"from 1945". A card shows the place's name, its other names in brackets,
a small map when the place has coordinates, its type and its Gramps ID.

### Seeing one year, or a few

The slider above the chart picks a time span. Drag it, or turn on
**Select time span**, and the chart shows the place as it was in those
years: the name it had then and the places it was inside then. Drag the
two handles apart for a range of years. Turn **Select time span** off to
see every link again, at any date. The marks on the
slider are the years something on the chart changes, and ◀ and ▶ jump to
the previous or next one. Dates follow the same rules as the time span in
the Places hierarchy (see
[Places as they were in a year](Data-Model-and-Editing#places-as-they-were-in-a-year)).

### Showing more or less

The round **+** and **−** on a card's top and bottom edges show or hide the
places above and below it; the chart moves, zooming out a little if it
needs to, so the places it brings in are on screen. A place with very many
places inside shows the
first few dozen; click the "more places" card for the rest.

When a place contains many places, they're arranged in rows under it, like
the shelves of a bookcase, all hanging from one line, so the chart doesn't
stretch far off the sides of the screen. A place in those rows that you open
further, or that's also inside another place on the chart, moves out of the
rows to sit beside them.

Click a card for a details card, in the same corner as the other charts'.
It lists all the place's names, the places it was inside and the places it
contained, each with its dates; a link there takes you to that place on
the chart. Double-click a card, or choose **Make this place the root**, to
put that place in the middle instead. **Open in Places** goes to it in
Places.

Drag to move around, and scroll or pinch to zoom. Zoomed far out, the
cards shrink to just their names. **Export image** saves the chart, as for
the other charts (see [Exporting a chart](#exporting-a-chart)).

## Exporting a chart

Every chart in the Graphs view (Tree, Fan, Generations and Relationship)
has an export icon (⭳) that saves the chart as PNG, JPEG, SVG or PDF,
like Gramps desktop's own chart export. The dialog remembers your last
choices.

### Generations and Relationship charts

These two charts are often bigger than the screen, so exporting is the
easiest way to see one all at once or print it. As on the other charts,
the icon is at the right end of the row under the chart.

The image looks like the chart on screen: the same cards, names, dates,
photos and lines, without the "+" and "−" buttons. When two people are
connected more than one way, the export shows the connection currently
on screen.

### What gets exported

By default it exports the whole chart, however far you've zoomed or panned
on screen. You can choose just the current view instead. Exports use light,
print-friendly colors, even in dark mode.

When a chart is colored by tag or attribute, its legend goes along: a row
of colors and labels under the chart, so a printed copy still says what
the colors mean.

### Size and paper

- PNG and JPEG are saved at a pixel size you choose.
- SVG and PDF stay sharp at any size.
- PDF lets you pick the paper size (A0–A5, B3–B5, Letter, Legal, Tabloid,
  ANSI C/D), orientation and margin.

### Rotated fans

A rotated fan can be exported as shown or upright. An upright export flips
its labels to read the right way up in the upright view.

### Names in other scripts

Names in Latin, Greek or Cyrillic script stay real, selectable text in the
PDF. A chart with names in other scripts (Chinese, Arabic, Hebrew, …) is
saved as a high-resolution picture inside the PDF instead.
