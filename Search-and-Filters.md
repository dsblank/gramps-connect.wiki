<!-- wiki-i18n:available-in:start -->
🌐 *Also available in: [Deutsch](Search-and-Filters.de) · [Español](Search-and-Filters.es) · [Français](Search-and-Filters.fr) · [Nederlands](Search-and-Filters.nl) · [简体中文](Search-and-Filters.zh_CN)*
<!-- wiki-i18n:available-in:end -->

# Search and Filters

How to find things in your tree: browsing related records, searching, and
building filters without learning a query language.

## Drilling down without losing your place

Pick a person (or family, place, event...) from a list, and everything
related to them appears alongside it: their events, family, photos, notes
and sources. Click into any of those and its own details open below, while
the list and your original selection stay exactly where they were, however
deep you go.

### What the lower pane offers

The lower pane shows a record you reached by following a link, so it
has no **Add** button. To add a new person, family, event or other
record, use the **Add a …** button in the upper pane or the **Add** menu. **Edit**,
**Delete** and the record's other buttons are still there.

### Back and Forward

The two arrows next to the Gramps Connect name at the top of every page
step back and forward through where you've been: each record you picked,
each list you switched to, and each map, timeline, chart or search page you
opened. They're greyed out when there's nowhere to go.

They follow the same history as the browser's own Back and Forward buttons,
so either works. The difference is that the app's Back arrow stops at the
first page you opened in Gramps Connect instead of taking you off the site.
In the desktop app, which has no browser toolbar, these arrows are the way
to go back.

### Links name their tree

Every page's address includes the tree it belongs to, as `#/t/<tree ID>/`
before the rest of the address. A link you copy and send to someone points
to that tree, not to whichever tree the person reading it happens to be
signed in to. Older links without a tree still work: they open in your
current tree, and the address gets the tree added.

If you open a link made in a different tree, Gramps Connect doesn't follow
it, because its records don't exist in the tree you're signed in to.
Instead, a message says the link is for another tree. A site administrator
also sees that tree's name. **Stay here** closes the message.
**Sign in to that tree** signs you out and keeps the link, so it opens
once you sign in with an account for that tree.

## Searching the whole tree

One search box looks through every kind of record (people, families,
events, places, sources) together. Results are laid out like a search
engine's, ranked by how well each one matches, with a snippet of context.

### The search box at the top

A **Search all** box sits at the top right of every page. Type what you're looking for and press Enter to see what matches
across the whole tree. It's the same search as **View > Search all**, and
is hidden on that page, which has its own box.

On a narrow window the box isn't shown; use **View > Search all** there.

### The View menu

**View > Search all** is the first item in the View menu. Below it are the
ways back to records you already know about: **Bookmarks**, **Visited** and
**Change Log**. **Trash**, for people who can edit the tree, has the
[deleted records](Data-Model-and-Editing#restoring-deleted-records).

After a divider come the whole-tree pictures. **Map all** and **Timeline
all** show every record, unlike the Map and Timeline buttons on a single
record, which show just that one. **Graphs, home person** opens the family
tree charts on your [home person](#the-home-person), or asks you to pick
someone if you haven't set one.

A last group, after another divider, opens the app's own lists: **Output**,
**Discussions**, **Stories** and **Blog**, the same lists as in the side
rail.

### Searching in your language

The search uses the language you've picked for the app. The details under
each result (dates, event types) are written in that language. On Gramps
Web API 3.25.0 or later you can also search for standard types by their
name in your language: with the app in German, "Taufe" finds baptisms.

### When the search index isn't built yet

The whole-tree search needs the server's search index, which is built
separately from the tree itself. A server with a background task queue
builds it on its own. Without one, it stays empty until someone builds it,
for example after upgrading to Gramps Web API 3.25.0, which replaced the
old index with a new one.

When the index is empty, the search page says so instead of just finding
nothing. Tree owners and admins get a **Build search index** button right
there; once it finishes, the search you typed runs again. Everyone else is
told to ask the tree's owner, who can also build it from **Tools > Rebuild
Search Index**. While the server is building the index by itself, the page
says that too and asks you to try again in a few minutes.

### When the search index is missing most records

An index can also be only partly filled. Every record you save in
Gramps Connect is added to the index, even when the index was never
built. So a tree with an unbuilt index can still hold a few records, such
as a case you saved on the Evidence Board. Searches then find those few
records and miss everything else.

When the index holds less than half of the tree's records, the search
page shows a notice saying so. Tree owners and admins get a
**Rebuild search index** button right there; everyone else is told to
ask the tree's owner. The board's **Add to the board** box and
**View > Change Log** show the same notice.

### Recently changed records

**View > Change Log** lists every record in the tree with the most recently
changed first, whoever changed it, grouped under Today, Yesterday, Last 7
days, Last 30 days and Older. Each one looks like a search result, with a
thumbnail and a line of detail, and clicking it opens that record. The tabs
along the top narrow the list to one kind of record, such as just people or
just places.

Three columns to the right of each record say more about its latest change:

- **When:** the date and time, and how long ago that was.
- **Who:** the person who made it.
- **What:** whether the record was added or updated, which fields changed,
  and how many changes it has had in all.

The Who and What columns come from the record's change history, the same
one its **History** button shows. A record last changed before the server
kept history, or only from Gramps desktop, shows "Not recorded" there. On a
narrow window, the columns move underneath each record.

The page shows twenty at a time; **Load more** at the bottom brings the
next twenty. Discussions, stories and chat messages are left out, since they
have their own pages. It's the full version of the **Change Log** card on
the Home page, whose **See all changes** link opens it.

It reads the same search index as the whole-tree search, so it shows the
same notice and **Build search index** button when the index hasn't been
built.

### Records you've visited

**View > Visited** lists the records you've opened, the most recent first,
grouped under Today, Yesterday, Last 7 days, Last 30 days and Older. Each
one looks like a search result and shows when you last opened it and when
it last changed. Opening a record again moves it back to the top rather
than listing it twice. The tabs along the top narrow the list to one kind
of record.

A record counts as visited when you pick it in a list and stay on it for a
second, so stepping quickly through a list with the arrow keys doesn't fill
the page up. Following a link to a record, a search result, or Back and
Forward counts too. The first record a list selects by itself when you open
it doesn't.

The list is kept in your browser, not on the server, so it's yours alone
and only on that computer: the desktop app and a web browser each keep
their own. It holds your last 200 records, with a separate list for each
tree and each person signed in. Records deleted since you opened them drop
out of the list. **Clear history** at the top empties it.

The **Recently visited** card on the Home page shows your last eight, with
**See all visited** to open this page.

The list above is the **Records** tab. The **Activity** tab, next to it at
the top of the page, shows your research step by step instead.

### Your research activity

**View > Visited > Activity** lists every step of your research in the
order you took it, the newest first. It includes the records you open, the
lists, maps, timelines and graphs you look at, searches in a list or in
Search all, filters you apply, the sites you open from External Search,
the Relationship window, reports, Gramplets, and your own edits. Unlike
the Records tab, a record you open three times shows up three times.

Steps are grouped into sessions. A break of half an hour or more starts a
new one. Each session's heading shows its day, start and end time, how long
it lasted, and how many steps it had. Each step shows the time you took it,
and on the right, roughly how long you spent on it: the time until your
next step. Time while the app's tab was in the background isn't counted.

Click a step to go back to it. A record or chart opens again, a search runs
again with the same words, a filter is applied again, and an external site
opens again with the same search. Reports and Gramplets are listed but
can't be repeated from here. A record that has since been deleted shows as
"(deleted)".

Several records of the same kind opened in a row fold into one line, like
"Opened 5 People", and several edits to one record fold into "Edited ...
3 changes". Click the line to see each step.

Your steps are kept in this browser only, like the Records tab, with a
separate list per tree and person signed in. It keeps your last 3,000
steps. Your edits are different: they come from the tree's own change
history, so edits you made on another computer show here too. Someone with
the Guest role sees no edits. **Clear activity** empties the list of steps
but leaves your edits in the tree's history.

The **Recent activity** card on the Home page shows your last eight steps,
each with how long ago it was. It leaves out records you opened, since the
**Recently visited** card already shows those. Click one to go back to it, the same as on
this page. **See all activity** opens the Activity tab.

### Bookmarks

The star next to a record's name in its details marks it as a bookmark;
click it again to remove the bookmark. **View > Bookmarks** lists them all,
with a section for each kind of record (people, families, places and so on)
in the order they were added, and when each record last changed. The tabs
along the top show just one kind.

These are Gramps' own bookmarks, kept in the tree itself, so everyone
working on the tree sees the same list, and so does Gramps desktop if it
opens the same database. Adding or removing one needs permission to edit
the tree. Anyone else sees the star only on records that are already
bookmarked, and can't change it. Tags can't be bookmarked, since Gramps has
no bookmarks for them.

The page loads the list fresh each time you open it, so it picks up
bookmarks other people have added since. A bookmark whose record has been
deleted isn't shown, but stays in the shared list; the line at the bottom
of the page counts any of those.

The **Bookmarks** card on the Home page shows the first eight, with
**See all bookmarks** to open this page.

### Anniversaries

The **Anniversaries** card on the Home page shows the births, marriages
and deaths whose day and month fall in the next 7 days, soonest first, with
the dates it covers ("Nov 4 – 10") in the card's corner. Each row shows the event
and who it belongs to, the original date, how many years it marks, and how
soon: "today", "tomorrow", "in 5 days". Click a row to open that person,
or the couple for a marriage.

### Earlier and later anniversaries

The **‹** and **›** arrows step the card back or forward a week at a
time. **‹** from the start shows the week you just missed, with
"yesterday" or "5 days ago" and the years each one marked then. The arrows
go a year either way.

Windows you've already seen come back at once. A new one shows the
current list faded, with a small spinner by the arrows, until it arrives.

### Only living

Tick **Only living** under the card's title to leave out anyone who has
died. Deaths disappear, a birth shows only when that person is living, and
a marriage only when both spouses are. An event that isn't attached to
anyone is left out too.

Someone counts as having died when a death is recorded for them (a burial
or cremation counts too), or when they were born longer ago than the tree's
**Living age limit**, 110 years unless changed in
[Preferences](Administration-and-Settings#living-age-limit). A baptism or
christening stands in for a missing birth. Someone with neither a death
nor a birth year recorded counts as living.

The same limit applies to the event itself: a marriage from longer ago
than the living age limit is left out even when neither spouse's birth
or death is recorded, since they can't both still be living.

The box is remembered in this browser. With it ticked, the card may say
"…and maybe more" instead of an exact count, since it stops checking once
it has eight.

### Which dates count

Only exact dates count. A date marked about, before, after or estimated,
a range or span, one missing its day or month, or one in a calendar other
than Gregorian is left out. A date with a day and month but no year is
included, just without the number of years.

The card covers everyone in the tree, living or not. Private events show
only to people allowed to see private records.

The card loads separately from the rest of the Home page, showing "Looking
for anniversaries…" until its list arrives, so the other cards don't wait
for it. On a very large tree that can take several seconds for someone
signed in as a Guest.

## Searching one list

Each list also has its own search box.

### Plain-text search

By default, the box does a fast plain-text match against that record
type's common fields.

On the People list, a word also matches a surname's group, so searching
for "Smith" finds a Smyth grouped as Smith. See [Surname
groups](Administration-and-Settings#surname-groups).

On the Events list, a word matches the event's place by its title or by
its own name. Trees using Gramps' "Automate Place Format" leave place
titles empty, so the name is what finds them, the same way the Places
list's search does. Only the place's own name is matched: searching for a
state doesn't find events in that state's towns.

### Searching by type

On lists whose records have a type, the box also matches the type by
name: Events (Census, Birth), Places (City, County), Families (Married,
Civil Union), Repositories (Library, Archive), Notes (Research,
Transcript) and Media (Image, Document, Gramplet, Map file). Typing
"census" on the Events list finds every census event, along with any
event whose description or place mentions it.

The type has to be named in whole words, in English or in the language
the app shows: "marriage" finds Marriage, Marriage Banns and the other
marriage types, and "service" finds Military Service, but "mar" matches
no type. That keeps a search for a name, such as Margaret, from also
bringing every Married family.

A type of your own (one you typed in Gramps instead of choosing from its
list, such as "Tax list") is found when you type its whole name, in any
mix of capitals.

On the Media list, the types are the ones its Type column shows, so
"image" finds pictures and "gramplet" finds Gramplets.

### GOQL search

A checkbox next to the box switches it into [GOQL](GOQL), a small query
language for much more specific questions: everyone with a given surname
born in a certain place before a certain year, say, or every family where
the mother died before the father.

### Using a column's name in GOQL

Instead of writing out the GOQL behind a column, you can name the column
in backticks. On Families, `` "Fred" in `Father` `` finds every family whose
father's name contains "Fred". On People, with a column titled
"Grandchildren", `` `Grandchildren` > 5 `` finds people with more than five.
Names ignore upper and lower case.

Any column of the list works: the built-in ones (`Father`, `Birth`,
`Gramps ID`), the tree's shared columns even if your list doesn't show
them, and columns kept in this browser. Just before the search runs, each
name is replaced with that column's GOQL, so a search always uses the
column as it is now. When the column is a plain path, you can read on
from it: `` `Birth`.sortval `` is `birth.date.sortval`.

A name that matches no column stops the search and says which one. Tab
completion offers the list's column names wherever a field could go, and
after a backtick it offers only column names.

### The home person, home family and bookmarks in GOQL

A search can name the home person, the [home family](#the-home-family) and
your bookmarks instead of listing handles: `handle == Env.HOME_PERSON`
finds the home person, on Families `handle == Env.HOME_FAMILY` finds the
home family, and
`handle in Env.BOOKMARKED_PEOPLE` finds the people you've bookmarked.
There's one name for each kind of bookmark: `Env.BOOKMARKED_FAMILIES`,
`Env.BOOKMARKED_EVENTS`, `Env.BOOKMARKED_PLACES`, `Env.BOOKMARKED_SOURCES`,
`Env.BOOKMARKED_CITATIONS`, `Env.BOOKMARKED_REPOSITORIES`,
`Env.BOOKMARKED_MEDIA` and `Env.BOOKMARKED_NOTES`.

They're filled in each time the search runs, so a saved filter or a list
column that uses them follows your bookmarks as they change. They work
inside the family functions too: `handle in
ancestors(handle=Env.BOOKMARKED_PEOPLE)` finds the ancestors of everyone
you've bookmarked. With no home person set, a search using
`Env.HOME_PERSON` stops and says so, and the same goes for
`Env.HOME_FAMILY` with no home family.

Tab completion offers these names after `Env.`, and offers `Env` after
`handle in` and wherever a value should be a record.

### Tab completion in GOQL search

In GOQL mode, the empty box's hint ends with "<Tab> completes" as a
reminder. Press Tab to finish the word you're typing. If only one
word fits, it's filled in. If several fit, the box fills in the part they
share and lists them. Keep typing to narrow the list, use the arrow keys
to move through it, and press Tab or Enter to pick one. Escape closes the
list.

Suggestions fit where you are in the expression. At the start, or after
`and`, `or`, `not` or `(`, you get fields and functions. After a field,
you get what can follow it: `==`, `<`, `in`, `and`, and so on. After
`==` or another comparison, you get values: fields, `None`, `True`,
`Date(...)` and named values like `Person.MALE`. A half-typed `<` offers
`<` and `<=`.

Inside a function, you get only what that argument can be. `Date(`
offers just `"`, since a date is always written in quotes. `like(` and
`regex(` offer fields, then `"` for the pattern after the comma.
`len(` offers `[` to start a list comprehension, as well as the lists a
record has. After `for e in` you get things that can be gone through one
by one, like `events`, `children` or `alternate_names`. After `gender in` you get `[` to start a list of values. After a list
field followed by `[`, such as `address_list[`, you get `0` for the first
item; anything that isn't a list offers nothing there.

If the word you've typed is already complete but something always
follows it, Tab adds that for you and lists what can come next:

- a `.` after a record, an object or a named-value group:
  `primary_name.date` + Tab becomes `primary_name.date.` with the date's
  fields listed.
- a `[` after a list: `address_list` + Tab becomes `address_list[`.
- a `(` after a function: `any` + Tab becomes `any(`.
- a space after `and`, `or`, `not`, `in`, `is` or a comparison like `==`.

`Date` after `==` can be either `Date(` (a date you write out) or
`Date.` (a named value like `Date.MOD_ABOUT`), so both are listed.

### Values that fit the field

Some fields store a code rather than text: a person's gender, a
citation's confidence, a date's modifier or quality. After
`==` (or inside `in [...]`) on one of these, Tab offers only the matching
group of named values. `gender == ` + Tab becomes
`gender == Person.` and lists the genders (`MALE`, `FEMALE`, ...).
`birth.date.modifier == ` + Tab becomes `Date.` with only the
modifiers listed (`MOD_ABOUT`, `MOD_BEFORE`, ...), not the date's other
named values.

Text and yes/no fields work the same way. After `surname == ` (or any
other text field), Tab adds the opening `"`, since text is almost always
compared with something in quotes. Type a letter first if you mean to
compare with another field instead (`father.surname == mother.su`). After
`private == `, Tab offers `True` and `False`.

A type can also be compared with its name (see
[Comparing a type with its name](GOQL#comparing-a-type-with-its-name)).
After `type == ` or `type in [`, Tab offers the opening `"`, and inside
the quotes it lists that type's names, matching what you've typed whatever
the capitals: `type == "cen` + Tab becomes `type == "Census"`. The
closing quote is added unless it's already there. This works for every
field that holds a type: `birth.type`, `primary_name.type`, or `c.frel`
inside `any(... for c in child_ref_list)`.

Inside `any(...)`, the variable's type is only known once the
`for e in events` part has been typed.

Completion knows what comes after a dot. After `birth.` it offers the
event's fields, after `primary_name.surname_list[0].` a surname's fields,
and after `Person.` or `EventType.` the named values (`MALE`, `BIRTH`, ...).
Inside `any(e.date.sortval > 0 for e in events)`, `e.` offers an event's
fields once the `for e in events` part has been typed. Each suggestion
says what it is: a field's type, where a relationship leads (`→ Event`),
or what a list holds (`[Event]`).

Apart from a type's names, nothing is suggested inside quoted text. In GOQL mode Tab always stays in
the box, even when there's nothing to complete; use Shift+Tab to move
out of it. Plain-text search doesn't use completion, so Tab works
normally there.

### Completing ancestors() and descendants()

`ancestors(...)` and `descendants(...)` find a person's whole line in a
search: `handle in ancestors(gramps_id='I0001')` in the People list
shows everyone above that person, and in the Families list
`father in descendants(gramps_id='I0001')` shows the families a
descendant fathered. Tab completion knows them. After `in`, Tab offers
them next to `[` wherever the word before `in` stands for a person:
`handle` in the People list, or `father`, `mother` or
`parent_families[0].father`.

Inside the parentheses, Tab first offers the two ways to name the
starting person, `gramps_id=` and `handle=`, then the settings you
haven't given yet: `generations=` (how far to go; every generation if
left out), `min_generations=` (the nearest generation to keep, so
`min_generations=2` starts at the grandparents) and `blood_only=` (follow
only birth links, not adoptions, step- or foster links).
`descendants(...)` also takes `with_spouses=`, which adds the spouses and
partners of everyone found. After `blood_only=` or `with_spouses=`, Tab
offers `True` and `False`.

Two more functions go one step: `spouses_of(...)`, everyone in a family
with the person, and `siblings_of(...)`, the other children of the
person's families. `siblings_of(..., half=True)` adds the children who
share only one parent; after `half=`, Tab offers `True` and `False` too. Their names end in `_of` because `siblings` on its
own is already each person's list of brothers and sisters, as in
`len(siblings) > 3`.

All four can start from several people at once. Put their IDs in square
brackets: `handle in descendants(gramps_id=['I0001', 'I0002'])` shows
everyone descended from either of them. After `gramps_id=`, Tab offers
`[` as well as `'`. One search can start from up to 1,000 people. This
is quicker than joining one search per person with `or`, because the
family they share is looked up only once.

A link like `father` or `birth` can also be used on its own, as that
record's handle, so `father` + Tab lists both `father` and `father.`.

### Completing enclosed_by() and encloses()

`enclosed_by(...)` and `encloses(...)` do the same for places.
`enclosed_by(gramps_id='P0042')` is every place inside P0042, however
deep (a county's towns, and the villages in those towns), and
`encloses(...)` is every place around one (its county, state and
country). In the Events list, `place in enclosed_by(gramps_id='P0042')`
finds every event that happened anywhere in that county, and in the
People list `birth.place in enclosed_by(gramps_id='P0042')` finds
everyone born there.

After `in`, Tab offers them next to `[` wherever the word before `in`
stands for a place: `handle` in the Places list, `place` in the Events
list, or `birth.place` in the People list. Inside the parentheses, Tab
offers `gramps_id=` and `handle=`; there are no other settings.

A place also has an `enclosed_by` field: the one place directly above it,
as in `enclosed_by.title == 'Cook County'`. Typed on its own, Tab still
completes that field. With the parentheses it's the search for every
place inside. If you leave the parentheses off after `in`
(`handle in enclosed_by`), the search says to add them.

### Completion for loops inside loops

After `for x in`, Tab also follows a path down to a list, not just the
lists a record has itself. In the Families list, `for s in father.`
offers what leads to a list from the father, and
`father.primary_name.` then offers `surname_list`. `[` is offered too,
since a loop can go over a list comprehension:
`any(s.given_name == "Ann" for s in [c for c in children if ...])`.

When one loop follows another, the second goes over something belonging
to the first. In `any(... for f in parent_families for c in f.`, Tab
offers only `f`'s lists, such as `children`, and after that `c.` offers a
person's fields.

Tab only suggests the loop variable you can use at that spot. Inside the
part before `for`, that's the last loop's variable. Inside an `if`, it's
the variable of the `for` just before it. Outside every loop, no loop
variable is suggested.

`backlinks[` offers `"`, and inside the quotes it lists the kinds of
record: `backlinks["Pe` + Tab becomes `backlinks["Person"]`.

### Completion for an event's people and a child's family

In the Events list, `event_refs` is the people and families an event
belongs to, each with a role. After `for r in event_refs`, `r.` offers
the role and the link's other fields, plus `referrer`, the person or
family itself. After `r.referrer.`, Tab lists what a person or a family
has (`primary_name`, `birth`, `father`, `children[`, ...), and the next
dot follows whichever of the two the name belongs to:
`r.referrer.primary_name.` offers a name's fields.

Values fit here too. `r.role == "` lists the roles (`Primary`, `Witness`,
`Family`, ...), and `r.referrer.gender == ` offers `Person.`. In the
People list, `child_refs` works the same way, and its `c.referrer.` is
the family the person is a child in.

A loop over one type of entry completes as well: after
`for a in attribute_list['Occupation']`, `a.` offers an attribute's
fields, and `for r in event_refs['Primary']` offers what `event_refs`
does.

`backlinks['Person']` is the people pointing at a record (a note, a
source, an event, ...), and any other kind of record works the same way
in the brackets. After `for p in backlinks['Person']`, `p.` offers a
person's fields, and so does `backlinks['Person'].`, which reads one of
them.

## A list's columns

The gear at the far right of a list's title row opens its Columns dialog.
Which columns a list shows, their order and which are hidden are saved in
this browser, separately for each tree and each list, so other people's
lists stay as they were. The columns you add are shared with the tree
(see [Columns shared with the tree](#columns-shared-with-the-tree)).

### Reordering and hiding columns

The dialog lists every column of the list, built-in and your own, in the
order the list shows them. Each row shows the column's name and how
clicking its header sorts the list ("Sorts by Birth, then Name").

Drag a column's grip to move it, and untick it to hide it. At least one
column has to stay visible. Hiding the column the list is sorted by keeps
that order; you just can't click its header until you show it again.

Reordering and hiding take effect as soon as you save, with nothing
reloaded.

### A column's details

Click a column's row to open its details under it; click again to close
them. Several can be open at once.

The details show the column's **Title**, its **Value** (the
[GOQL](GOQL) it reads) and its **Then sort by** (see
[Sorting by two things at once](#sorting-by-two-things-at-once)). Below
them are **Duplicate as a new column** and, for your own columns, a
button to take the column off the list.

A built-in column's title and value can't be changed. To get one that
reads a little differently, use **Duplicate as a new column**: the copy
appears just below it with the same value, ready to edit, and the
original is hidden. Its "Then sort by" can be changed directly.

If saving finds a problem with a column, such as a typo in its value,
its row says "Needs fixing" and its details open on the error.

### Columns that start hidden

**Gramps ID** and **Last changed** are hidden at first in the lists of
people, families, events, places, sources, citations, repositories, media,
notes and tags. That leaves more room for names, dates and places. A
record's Gramps ID is still shown in the pane on the right when you select
it.

To show either column, tick it in the Columns dialog. **Reset to
defaults** hides them again. Lists where the date is the point, such as
Blog, Topics, Stories, Case files and Generated items, still show **Last
changed**.

### Adding a column of your own

**Add column** adds a row at the end with its details open: a
**Title**, a **Value** (a [GOQL](GOQL) expression) and a **Then sort by**
(see [Sorting by two things at once](#sorting-by-two-things-at-once)). The
value can be anything this list can show for a record, such as `birth.place.title`, `primary_name.nick` or
`len(citations)` (how many citations are on the person themself). Tab
completes field names, as in the search box. With no title, the column's
header is the expression itself. A row left without a value is dropped
when you save.

Because a column's name can be used in GOQL (see
[Using a column's name in GOQL](#using-a-columns-name-in-goql)), two
columns of a list can't have the same name, and a title or expression
can't contain a backtick (`` ` ``). Saving says which name is taken.

Saving checks each new or changed expression against the server first,
so a typo shows its error in that column's details instead of breaking
the list.
Then the list reloads from the server to fetch the new column; on a large
tree that takes as long as the list's first load did.

A column shows one value per row: text, a number or a yes/no. Dates
(`birth.date`) and names (`primary_name`) show in the tree's display
format, and types such as an event's type show their name. A path ending
in `.change` (`birth.place.change`) shows like the Last changed column:
how long ago, with the exact time when you hover.

An expression that reaches a whole record (`birth`), a list (`tag_list`)
or another group of values (`address_list[0]`) isn't accepted, since it
could only show as raw data. The dialog says why and suggests a single
value instead: one of its fields, one item of a list (`tag_list[0]`), or
a count (`len(tag_list)`).

### Columns shared with the tree

A column you add is saved in the tree, for everyone on it, if you can edit
the tree. Other people don't see it in their lists straight away: it
appears under "Add column" in their Columns dialog, below "New column…",
and they pick it if they want it. Your own list keeps exactly the columns
you chose.

Changing a shared column's value, title or "Then sort by" changes it for
everyone who shows it; its details say so as soon as you change it. Their
lists pick up the change on their own, a few seconds later. To change it
only for yourself, duplicate it instead and change the copy. **Remove
from this list (it stays in the tree)** only takes it off your list; it
stays in the tree for others.

Each shared column is a Media object tagged "List Column", so it appears in
the Media list, with "List Column" as its Type. Deleting it there removes it from the tree and from
everyone's lists, and like any other change it can be undone from History.

If you can't edit the tree, columns you add are kept in this browser only,
as the top of the dialog says, and the tree's columns are shown but can't
be changed (duplicate one to make a copy of your own). Columns made in a browser before columns
were shared are added to the tree the next time someone who can edit it
saves that list's Columns dialog in that browser.

### Columns from linked records

A column can show a value from another record by following a link:
`birth.place.title` from a person's birth event, `father.primary_name`
from a family's father. One entry of a list of links works the same way
when you give its position: `parent_families[0]` is a person's main
parents (Gramps' first parent family), so `parent_families[0].father.primary_name`
and `parent_families[0].mother.primary_name` add their father and
mother to the People list. `families[0].children[0].primary_name` is the
first child in their first family, and `citations[0].source.title` is
the source of a record's first citation. Tab offers these lists after a
`.` and `0` after their `[`.

To pick an entry by what it holds rather than by its position, write a
list comprehension and take an entry of it:
`[a.value for a in attribute_list if a.type == "Occupation"][0]`
shows a person's first Occupation attribute, and
`[f for f in parent_families if f.father.surname == "Smith"][0].mother.primary_name`
the mother in their first parent family whose father is a Smith. When
nothing matches, the cell is empty. Tab offers the entry's fields after
`][0].`.

A column can also calculate: `death.date.dateval[2] - birth.date.dateval[2]`
shows each person's age at death by year, and `(death.date.sortval -
birth.date.sortval) // 365` the whole years between the exact dates. It's
empty for anyone without a dated birth and death, and, like any number
column, it can be sorted. See [Arithmetic](GOQL#arithmetic).

A count can have a condition, written as a comprehension. On the
Families list, `len([c for c in child_ref_list if c.frel ==
"Birth" and c.mrel == "Birth"])` counts the
children who are a birth child of both parents, leaving out adopted and
step children.

### Counting different values

`distinct(...)` counts each different value once. On the People list,
`len(distinct([f.father for f in parent_families]))` is how many
different fathers a person has across their parent families. A man
recorded as father in two of them counts once, and a family with no
father recorded doesn't count at all. Subtract one,
`len(distinct([f.father for f in parent_families])) - 1`, for "other
fathers" besides one; it shows -1 for someone with no father recorded.

The same works for any field: `len(distinct([e.place for e in events]))`
is how many different places a person's events happened in. Without
`distinct`, `len([f.father for f in parent_families])` counts the
families that have a father, so subtracting the two,
`len([f.father for f in parent_families]) - len(distinct([f.father for f in parent_families]))`,
finds a father recorded in more than one of someone's parent families,
which is often a duplicate family. Both work in a search too, e.g.
`len(distinct([f.father for f in parent_families])) > 1`.

`distinct` needs a field to compare (`f.father`, not just `f`), and so
far it can only be counted, inside `len(...)`. Tab offers `distinct`
after `len(`. It needs a server with GOQL 0.5.19 or newer; an older one
shows an error for the column.

### An event's people

An event doesn't store who it belongs to: each person or family lists
the event, with a role (Primary, Witness, Family, ...). In the Events
list, `event_refs` turns that around, and `referrer` is the person or
family on each link. `event_refs['Primary'].referrer.primary_name` is
the event's main person, the same person Gramps shows as Main
Participants.

That makes a column for the person's age at the event:
`(date.sortval - event_refs['Primary'].referrer.birth.date.sortval) // 365`.
Search for `type == 'Death'` to see it as age at death, or add
`and (date.sortval - event_refs['Primary'].referrer.birth.date.sortval) // 365 > 90`
to find everyone who died over 90. The age counts 365-day years, so
near a birthday it can be a year high; dividing by `365.25` is closer.
The cell is empty when the person has no dated birth, or when the event
belongs to a family.

With several Primary people, the column picks one of them, always the
same one. Use `event_refs`, not `backlinks['Person']`, for this:
`backlinks` includes witnesses and anyone else linked to the event,
without telling them apart. It needs a server with GOQL 0.5.21 or
newer; an older one shows an error for the column.

### An attribute by its type

Attributes have a shorthand: put the type's name in the brackets.
`attribute_list['Occupation'].value` shows a person's first Occupation,
and in the Citations list `source.attribute_list['Film'].value` shows
the cited source's "Film" attribute. Gramps' own types (Occupation, Age,
Nickname, ...) and ones you made up yourself both work, spelled as Gramps
shows them. The same works in a search, e.g.
`attribute_list['Occupation'].value == 'Farmer'`. Tab offers the
attribute's fields after `['Occupation'].`.

### Sorting a list

Click any column's header to sort the list by it, and click again to
reverse the order. That works for your own columns too.

Dates sort by date. Events with no date, and people with no birth or
death event, come first in ascending order. Names sort the way the People
list's Name column does: by surname then given name, or the other way
round, following the tree's name format. That covers the Families list's
Father and Mother columns and any name column of your own. An event's
Place sorts the way the Places list does, by the place's own name and
then its title.

A few columns can't be sorted, and clicking their header does nothing.
Types, such as an event's type, are among them. Gramps stores a type as a
number, and those numbers aren't in alphabetical order (Marriage comes
before Birth), so sorting by them would look wrong. The same goes for
the Media list's Type column and the titles of discussions and stories.
In the Columns dialog, a column that shows a type says "Can't be sorted".

### Sorting by two things at once

Every column that can be sorted has a **Then sort by** in its details in
the Columns dialog. Clicking the column's header sorts by the column
first, and rows with the same value by what you pick there. That's how
you group records by one thing and order each group by another. On the
People list, a `birth.place.title` column with **Birth** as its "Then
sort by" lists everyone born in each place together, oldest first. An
"Age at death" column with **Name** lists people by age, alphabetically
within each age.

Pick another of the list's columns, or **Custom expression…** to type a
GOQL expression of your own, such as `len(citations)`; Tab completes field
names, as in the value box. **Nothing more** leaves only the list's usual
order. Under it, **Full order** spells out the whole sort, ending with the
list's usual order ("Birth place, then Birth, then Name"), which settles
whatever is still tied.

Dates sort by date and names follow the tree's name format, as they do in
a column. The second sort runs the same way as the column: reversing the
column reverses it too.

For your own columns, "Then sort by" is part of the column, so a shared
column's is shared too. For a built-in column it's kept in this browser,
like the list's order, and **Reset to defaults** puts it back. Some
built-in columns come with one: the Events list's Date column sorts
events on the same date by their description, and the Citations list's
Source column by page.

Types can't be used, for the same reason they can't be sorted, and
neither can a whole record or a list; the box says why when you save. If
the expression reads something no column shows yet, such as
`birth.place.title`, saving reloads the list to fetch it.

### Sorting big lists

Sorting by a value inside each record means the server reading every
record in the list for each page it sends, which on a large tree takes
minutes and slows the server down for everyone else. So columns such as
dates, parents, an event's place, a citation's source, a note's text and
most of your own columns only sort while the list has at most 5,000 rows. On a
bigger list the header doesn't respond, and hovering over it says why;
search or filter the list down first. If a sorted list grows past that,
for example when you clear the search, it goes back to its usual order
and says so.

Columns stored as their own field on each record, such as Gramps ID,
Description, Page or Last changed, sort at any size, and so does the
column a list is normally in order by (People's Name, Places' Title).

### Keeping your columns up to date

A column that reads another record, such as `birth.place.title`, updates
when that record is edited, the same way the built-in Birth column
follows an edited birth event, and `parent_families[0].father.primary_name`
follows an edit to the father. So does a count over a record's own
events, citations, children and so on: `len([e for e in events if
e.type == "Burial"])` changes when one of the person's
events is edited.

If the list is sorted by such a value (Birth, Father, or a column of
your own), an edit to the linked record also moves the row to its new
place in the list.

A few expressions read records the list can't watch: references from
other records (`backlinks`), and a link inside a count's condition, such
as `len([e for e in events if e.place.title == "Chicago"])` (the events are watched,
their places aren't). Counting `f.father` across parent families is
watched (it's stored on the families), but
`len(distinct([f.father.primary_name.first_name for f in parent_families]))`
reads the fathers' own records, which aren't. The dialog marks these. After those records are
edited, the column can stay out of date, even after reloading the page,
until the list is next fetched from the server: when you search, sort or
save the Columns dialog, or when that row's own record changes.

## Filters

A **Filters** button next to every primary list's title (People, Families,
Events, Places, Repositories, Sources, Citations, Media, Notes; every list
except Tags) opens a dialog for narrowing the list down.

A filter is made of **rules**, such as "Females", "People with media" or
"Birth date between". Every rule works as a filter on its own: pick it and
press Apply. When one rule isn't enough, a filter can combine several with
AND, OR and NOT, and you can save that combination under a name to use
again.

![Building a filter on the People list from two rules, Females and People with media: applying it narrows the list to 34 people and the header names the filter, and clearing it brings the whole list back](images/filters.gif)

### Picking a filter

**Choose a filter…** at the top of the dialog lists everything you can
apply to the list you're on:

- **Saved filters**: the combinations saved on this tree
- **Built-in filters**: ready-made combinations that come with Gramps
  Connect
- every **rule** for this list, grouped by category (Relationships on
  People, then Dates, Properties, Associations, Tags, Privacy)
- **Custom Rules**: rules written for this tree

Type a few letters in the box to find one, pick it, and press Apply. Nothing
changes in the list until you press Apply. The first entry, "New Filter",
starts over with nothing picked.

A rule that needs something from you, such as "Birth date between" or
"Tagged", shows its boxes right under the list, ready for typing. Fill them
in, then press Apply.

The rest of the dialog stays tucked behind a collapsed **▸ Edit options**
toggle, so picking something and pressing Apply is all most people need.
The full editor for combining rules is one click away.

### Filtering by relatives

To see someone's family in the People list, select them and use
**Filter by relatives ▾** in the lower pane. It's there for one person and
for a selection of several, up to 1,000 people. The menu offers
**Ancestors**, **Descendants**, **Parents**, **Children**, **Spouses and
partners** and **Brothers and sisters**.

Picking one opens the Filters dialog with that rule filled in for the
people you selected, highlighted for a moment so you can see what was
added. Press Apply to see them. Nothing changes in the list until you do.

The new rule is added to the filter you already have, joined with AND. If
the list shows only women and you pick Descendants, you get the women
among those descendants. To get everyone the two rules find between them
instead, switch the group to OR in the Filter Builder. To start over from
just the relatives, remove the other rules.

The rule names the people you selected, not the relatives found, so the
filter stays up to date: apply it again after adding a child to the tree
and the child is included. It can be saved like any other filter. The
rules and their options are described under
[Relationship rules](#relationship-rules).

The menu's heading names the people it starts from: "Relatives of Thomas
Hale:", or "Relatives of Thomas Hale and 2 others:" for a selection. A long
name is cut short; hold the pointer over it to read it all.

### Relatives of the people a list shows

When the People list is filtered by a single rule that says who it shows,
**Filter by relatives ▾** has a second section that starts from those
people instead of the ones selected. That rule can be **Bookmarked**,
**Home Person** or one of the relationship rules. With the list filtered
by Bookmarked, the section is "Relatives of bookmarked people:"; with it
filtered by Ancestors of the home person, "Relatives of ancestors of the
home person:".

Picking from this section replaces the list's rule instead of adding to
it, and the new rule keeps the old one inside it. Its chip reads
"Bookmarked people", or "Ancestors of the home person", and it's worked
out again each time the filter runs: bookmark someone else and their
relatives are found next time.

Step by step, this walks the tree as far as you like. Filter by your
bookmarks, pick Ancestors with From generation 2 to get the grandparents,
then Children from the second section to get their children: the aunts
and uncles, and your parents. A chain can be up to four rules deep.

A rule kept inside another can't have **Include these people** ticked,
and it has to start from one thing: people chosen one by one, a group, or
another rule. When the list's rule doesn't fit, or the filter has more
than one rule, the second section doesn't appear. To change the options
of the rule inside, remove its chip and build the chain again.

### Built-in filters

Every tree starts with a few ready-made filters, under "Built-in filters"
in **Choose a filter…**:

- **Research gaps**: people with no birth date, missing a parent, or with
  no sources
- **People without sources**
- **Incomplete people**: people with an incomplete name, no birth date, or
  an event missing its date or place
- **Families without sources** and **Events without sources**, on those
  lists

They come with the app rather than being stored in your tree, so everyone
sees them, including guests, and they can improve in later versions.

### Changing a built-in filter

Pick a built-in filter, change its rules under **Edit options**, and press
**Save**. That saves your version in the tree, where it takes the
built-in's place for everyone. It's listed as "(edited)" after its name.
Anything that uses it, such as a "Matches saved filter" rule, uses your
version from then on.

**Restore original**, at the bottom of the dialog, deletes your version
and brings back the one that came with the app. A notice offers **Undo**
right afterwards, in case you change your mind.

If a later version of Gramps Connect changes a built-in filter you've
edited, picking it shows a note saying so. **Keep mine** keeps your
version and the note goes away; **Use the new version** restores the
original.

To start a separate filter from a built-in instead, use **Copy…**.

### Hiding a built-in filter

A built-in filter can't be deleted, but **Hide** (where Delete usually is)
takes it out of the list. Hiding is only for you, in this browser, and
doesn't change the tree. **Show hidden built-in filters**, next to the
list, brings them all back. A filter that uses a hidden one keeps working.

### The built-in rules

There are dozens of built-in rules, matching the desktop app's Custom
Filter rules. Examples for People:

- Females / Males
- no recorded birth date
- missing parents
- has media
- tagged with a name you type in (any tag on the tree)
- born or died between two dates you type in (any date Gramps understands,
  not just a bare year)

#### Relationship rules

On the People list, the **Relationships** rules find people by how they're
related to people you choose: **Ancestors of**, **Descendants of**,
**Parents of**, **Children of**, **Spouses and partners of** and **Brothers
and sisters of**. **Add a person…** searches for someone to add. Each
person shows as a name chip with their Gramps ID, and one rule can start
from up to 1,000 people. A person who has since been deleted shows as "Not
found".

Above the search, **The home person** and **Bookmarked people** add a
group instead of one person. A group is worked out each time the filter
runs, so the rule follows a change of home person or bookmarks. Groups
don't count toward the 1,000.

Each rule has a few options:

- **Generations** (Ancestors and Descendants): how far to go. Left at
  "All", every generation.
- **From generation** (Ancestors and Descendants): the nearest generation
  to keep. 1, the parents or children, unless you change it; 2 starts at
  the grandparents or grandchildren. Someone related in two ways counts by
  the nearer one.
- **Birth parents only** (Ancestors and Parents): leaves out adoptive,
  step and foster parents.
- **With their spouses** (Descendants and Children): adds the spouses and
  partners of everyone found.
- **Include half-brothers and sisters** (Brothers and sisters): off, it
  finds children of the same parents, as in Gramps; on, it adds children
  who share only one parent.
- **Include these people**: adds the people you chose to the result.
  Without it they're left out, unless one of them is related to another
  in the same rule, such as two siblings chosen together in Brothers and
  sisters.

A filter can find at most 10,000 people through these rules. Past that, the
dialog says so and suggests fewer generations or fewer people.

A guest sees only people who aren't private, so for a guest these rules stop
at a private person: no ancestors are found through a private parent.

#### Built-in rules on every list

Every list with a Filters button (all but Tags) has a basic set of
built-in rules. Each list gets the ones that make sense for that type:

- **Tagged** (with a tag name you type in), **Private** and **Not private**,
  on every list
- **with notes**, on all but Notes
- **with media**, on Families, Events, Places, Sources and Citations
- **with sources**, on Families, Events, Places and Media
- **with attributes**, on People, Families, Events, Sources, Citations
  and Media
- **Unused people**, **Unused families**, **Unused events** and so on, one
  on each list (see [Finding unused records](#finding-unused-records))

#### Rules for each type

Every list except People also has most of the desktop app's own rules
for its type, with a value to fill in:

- **Families:** given name contains, surname contains, and Gramps ID
  matches a regular expression, each for the father, the mother or any
  child;
  Relationship type is; Number of children; Has a family event of type
  (optionally between two dates); Has a family event with place name or
  description containing; Has attribute; Cites the source with Gramps ID;
  Has a citation with Volume/Page containing; Number of LDS ordinances
- **Events:** Event type is, Event date between, Description contains,
  Has attribute (an attribute type and part of its value)
- **Places:** Place type is, Name contains (the place's own name or an
  alternative name), Code contains, Places without coordinates
- **Sources:** Title, Author, Abbreviation or Publication info contains,
  Number of repositories, Repository call number contains, Has attribute
- **Citations:** Volume/Page contains, Confidence at least, Date between,
  Source's Gramps ID is or matches a regular expression, Source title or
  author contains, Has attribute
- **Media:** Title, Media type or Path contains, Date between, Has
  attribute, Cites the source with Gramps ID, Has a citation with
  Volume/Page containing
- **Repositories:** Name contains, Repository type is, Address contains,
  Web address contains
- **Notes:** Text contains, Text matches a regular expression, Note type is

#### Rules shared by those lists

Those eight lists also share these rules:

- **Gramps ID is**, **Gramps ID matches a regular expression**,
  **Changed since** and **Number of references** (more than, fewer than
  or exactly a count), on all eight
- **Notes contain text**, **Notes match a regular expression** and **Has a
  note of type**, on all but Notes
- **Has a citation with confidence at least**, on Families, Events, Places
  and Media

#### Filling in values

A type value (event, place, note, repository, relationship or attribute
type) offers Gramps' standard types as you type, and also takes the name
of a custom type. Source and citation attributes are always custom in Gramps, so just
type the name. Text and regular-expression matches ignore upper and lower
case, as in the desktop app. **Changed since** takes a date like
2024-05-01, with an optional time like 2024-05-01 14:30, in your own time
zone.

#### Differences from the desktop app

A few desktop rules work differently here:

- The **date between** rules use a plain date range. The desktop's date
  rule also counts "about" and "before" dates as overlapping.
- **Name contains** for Places, and **place name containing** for family
  events, don't search the full place title built from the places that
  enclose it.
- The family member name rules look at each name's first surname. That's
  its primary surname unless a person with several surnames has marked a
  later one primary.
- **Address contains** for Repositories looks in each part of an address
  (street, city, country, ...) separately, so text that runs across two
  parts, like "Main St, Springfield", won't match.
- **Source's Gramps ID is** for Citations finds what it says. The same
  rule in the desktop app (Gramps 6.0) never matches anything.
- The **Relationships** rules start from people you choose, up to 1,000
  in one rule. The desktop's ancestor and descendant rules start from one
  person. Its parents, children, spouses and siblings rules start only from
  the people another filter matches, so finding one person's brothers and
  sisters there means making a filter for that person first.
- **Brothers and sisters of** looks at every family a person is a child
  in, and can include half-brothers and sisters. The desktop's siblings
  rule looks only at a person's first parent family.
- **From generation** counts each person by their nearest relationship.
  The desktop's "at least <N> generations away" rules count every way
  someone is related, so with cousins who married, someone who is both a
  grandparent and a great-grandparent matches "from generation 3" there
  but not here.

People have their own rules, described above. Their remaining desktop
rules aren't here yet; until they are, you can write your own as Custom
Rules.

#### Bookmarks, home person and saved filters

Three rules use what's already set up in the app instead of a value you
type:

- **Bookmarked**, on every list, matches the records starred as
  [bookmarks](#bookmarks). The bookmarks are the tree's shared ones, so it
  finds the same records for everyone.
- **Home Person**, on People, matches your [home person](#the-home-person).
  It's greyed out until you've set one. The desktop app's version of this
  rule uses the database's default person instead, which can be someone
  else.
- **Matches saved filter "…"** appears in **+ Add rule** under **Saved
  filters**, once for each saved filter of the same kind. It matches whatever that filter
  matches, so you can build on a filter you've already saved, or use NOT
  to find everyone it leaves out. A saved filter can use another one. The
  filter you're editing is greyed out in the list, since a filter can't
  use itself.

These rules use the bookmarks, home person and saved filters as they are
when you click **Apply**. If a bookmark or a saved filter changes later,
apply the filter again to pick that up.

### Combining rules into a filter

Open **Edit options** to see the **Filter Builder**. Whatever you picked in
**Choose a filter…** is already there, so you can start from one rule and
add more.

**+ Add rule** opens a searchable list of the same rules, grouped the same
way; click one to add it. When the filter is empty the list is already
open.

Combine several rules with AND or OR, and nest a rule group inside another
to mix the two. Negate any single rule or whole group with its own **NOT**
checkbox. There's no separate "not" filter to create, unlike the desktop
app.

Under the hood the dialog builds the same GOQL the search box's GOQL mode
uses, shown read-only underneath the Filter Builder.

#### When there are no rules to add

If a list ever has nothing to pick, with no built-in rules and no Custom
Rules for it, **+ Add rule** doesn't show an empty search box. It says
there are no rules for this list yet and points you to the **Custom
Rules** button just above the Filter Builder. Once you save a Custom Rule
there, it appears in **+ Add rule** with the usual search box.

### Changing a saved filter

To change a saved filter, pick it and edit its rules inside Edit options.
An "Unsaved changes" note appears next to the dropdown while you do.

Picking something else from **Choose a filter…** while that note is
showing asks you to confirm first, so an edit in progress is never thrown
away. Switching from one single rule to another doesn't ask, since picking
the rule again is one click.

### Saving a filter

- **Save** (enabled once you've changed something) saves your changes back
  to the loaded filter.
- **Copy…** leaves the original untouched and makes a separate filter,
  named "that filter's name (copy)" to start with.
- **Save…** (when no saved filter is picked) names a new filter for the
  first time, so a single rule with its values filled in can be saved
  too.

Copy and Save reject a name already used by another saved filter in the
same list, right in the naming dialog, so a second filter can't shadow the
first.

### Deleting a filter

**Delete** removes the picked saved filter and empties the Filter Builder.
It sits in the button row at the bottom, next to Clear, Save and Apply, and
is disabled unless a saved filter is picked. Built-in rules and Custom
Rules can't be deleted from here. For a built-in filter the button is
**Hide** instead, or **Restore original** if it has been edited (see
[Built-in filters](#built-in-filters)).

### Custom rules

Need a rule that's not in the built-in list? **Custom Rules**, inside Edit
options, opens a small manager where you name and save a raw GOQL snippet.
This is the one place in Filters that accepts raw query text. A circled
"i" next to it opens the same GOQL syntax reference the search box uses.

The snippet runs against your tree in the background as you type, so
**Create** and **Save** only enable once it's valid. A typo is caught right
there, not the next time the rule gets used.

The snippet box has the same Tab completion as the GOQL search box (see
[Tab completion in GOQL search](#tab-completion-in-goql-search)). A
parameter like `{minAge}` counts as a value, so
`birth.date.sortval < {minAge} ` + Tab still offers `and` and `or`.

Edit or delete any rule you've made. From then on it's in **Choose a
filter…**, under Custom Rules, to use on its own, and in **+ Add rule** to
combine with others.

#### Column names in rules

A rule can name a column in backticks, as in the search box (see
[Using a column's name in GOQL](#using-a-columns-name-in-goql)). The rule
stays linked to the column: change the column's expression, and every
rule that names it, and every saved filter using those rules, follows the
next time it runs. Renaming the column doesn't break the rule; editing
the rule shows the new name.

Rules are shared with everyone on the tree, so a rule can only name
built-in columns and columns shared with the tree, not ones kept in your
browser only. If a column a rule names is deleted from the tree, using
the rule says which rule and which column.

#### Rules with parameters

A custom rule can take its own named, typed parameters, as the built-in
tag and date rules do. Add one or more parameters (String or Integer) and
reference each as `{name}` in the GOQL. Once saved, picking the rule
shows a box for each value, the same as a built-in rule that needs one.

### Where filters and rules are kept

Saved filters and Custom Rules are kept in the tree, so everyone on it
can use them. Each one is a Media item, tagged "Saved Filter" or
"Custom Rule", which is how it appears in the Media list. Its Type column
says "Saved Filter" or "Custom Rule" rather than "Document", so they're
easy to tell apart from real documents.

Change them in Filters, as described above, not from the Media list.
Deleting one in the Media list removes it for everyone, and like any other
change it can be undone from History.

### Finding unused records

Every list has a built-in rule that finds the records nothing else in the
tree uses: **Unused people**, **Unused families**, **Unused events**,
**Unused places**, **Unused repositories**, **Unused sources**, **Unused
citations**, **Unused media** and **Unused notes**. They're under
**Associations** in **+ Add rule**. Together they do the job of the
desktop app's Remove Unused Objects tool, which shows them all in one
window.

A record counts as unused when nothing points to it. An event belongs to
no one, a note is attached to nothing, a source has no citations, a place
has no events and no places inside it. An unused family has no one in it.
An unused person belongs to no family and has no associations, to or from
anyone. A note that links to a record, like an image placed in a note's
text, counts as using it.

Some records are meant to stand alone, so these rules leave them out:
To Do and Link notes (as the desktop tool does), discussions, messages,
stories, Evidence Board case files and write-ups, blog posts, and the
app's own media: Gramplets, saved filters, custom rules, list columns, map
overlays and generated reports and exports.

A photo or event used in a story, and a record pinned on an Evidence
Board, counts as used (see
[Stories and case files in Referenced by](Data-Model-and-Editing#stories-and-case-files-in-referenced-by)).
A story or case file saved before that was added counts only once it's
edited and saved again. Until then, what it shows can be listed as unused.

Deleting unused records can make others unused. Once you've deleted
unused citations, their sources may have none left, so run **Unused
sources** again afterwards. The desktop tool works the same way.

To delete what a rule finds, see
[Acting on everything a filter finds](#acting-on-everything-a-filter-finds).
A delete can be undone: see
[Undoing a delete](Data-Model-and-Editing#undoing-a-delete).

### Acting on everything a filter finds

To delete or tag every record a filter or search finds, press Ctrl/Cmd+A
in the list to select them all, then use Delete or Tag. See
[Selecting everything a list shows](Data-Model-and-Editing#selecting-everything-a-list-shows).

## The home person

Set a particular person as your own point of reference in the tree. The
Home page and some community add-ons build on it.

Opening the People list for the first time in a session starts with the
home person selected instead of the first row, unless you arrived with a
specific person already chosen.

### Changing or clearing the home person

In the Home page's **Home Person & Family** card, the pencil next to your home person's name picks someone
else. The same dialog has **No Home Person**, which clears it, leaving the
Home page, the charts and the People list as they are for someone who
never set one.

Your choice is kept in this browser, so another computer or browser starts
without it, unless the tree's owner has linked your account to a person
(see below).

### The person linked to your account

The tree's owner can link your account to the person who is you in the
tree (see [Linking a user to a person](Administration-and-Settings#linking-a-user-to-a-person)).
That person is then your home person on every computer and browser you
sign in from, without your setting anything.

You can still pick someone else, or choose **No Home Person**; that choice
applies in that browser only. When it differs from the person linked to
your account, the same dialog has **Back to me**, which goes back to that
person.

Only the owner can set or change the link, so if it's wrong, ask them. It
needs Gramps Web API server 3.27 or later.

### The tree's own Home Person

A tree can also have a Home Person of its own: the one set in Gramps with
**Edit → Set Home Person**, which comes along when you open a tree from
Gramps or import a Gramps backup. When you haven't picked anyone in this
browser and your account isn't linked to a person, that person is your
home person. Picking someone else doesn't change the tree's own Home
Person, which Gramps still shows.

### Going to the home person

The house button at the far right of the People list's header, across from
**Filters**, jumps straight to your home person: it selects them in the list
and shows their details, wherever you are in the list.

If you haven't set a home person yet, the button makes the selected person
your home person instead, like **Edit → Set Home Person** in Gramps. With
no one selected, it's greyed out.

### The home family

A home family is a bookmark with a name: one family you come back to
often, such as the couple a project's cousins all descend from. It's on
the Home page, in the **Home Person & Family** card.

It starts out as your home person's own family (the first, if they have
several), or their parents' family if they have none of their own. After
that it stays as it is, even if you change your home person.

The pencil next to it picks another family, or choose **Use the home
person's family** in the same dialog to set it from your home person as
they are now. Like the home person, it's kept in this browser, separately
for each tree, and nobody else sees a difference.

The house button at the far right of the Families list's header jumps to
it, as the one on People does for the home person. If there's no home
family, the button makes the selected family the home family instead.

Searches, filters and Gramplets can use it by name (see
[The home person, home family and bookmarks in GOQL](#the-home-person-home-family-and-bookmarks-in-goql)).

### Relationship to your home person

When you select one person on People, a line just below the buttons at the
top of the right-hand pane says how they're related to your home person, e.g. "Xena Cousin is Hal Home's
second cousin" or "... father-in-law". **Graph** shows the
people in between in the
[Relationship window](Data-Model-and-Editing#the-relationship-window). With
two people selected, the same sentence relates them to each other instead (see
[How two selected people are related](Data-Model-and-Editing#how-two-selected-people-are-related)).

The search follows parents, children, siblings and marriages up to 15
links; past that, the line says they aren't related. For the home person
themselves it says so. It waits a moment after you select
someone, so moving quickly through the list doesn't search for every row on
the way.
