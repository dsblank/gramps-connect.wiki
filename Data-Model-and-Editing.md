<!-- wiki-i18n:available-in:start -->
🌐 *Also available in: [Deutsch](Data-Model-and-Editing.de) · [Español](Data-Model-and-Editing.es) · [Français](Data-Model-and-Editing.fr) · [Nederlands](Data-Model-and-Editing.nl) · [简体中文](Data-Model-and-Editing.zh_CN)*
<!-- wiki-i18n:available-in:end -->

# Data Model and Editing

Gramps Connect works with the same object model as Gramps itself. There
are ten record types, each with its own list view, its own searchable
(plain-text by default, or [GOQL](GOQL) via a checkbox) search box, and its
own REST endpoint on `gramps-web-api`:

| Type | List view | Query endpoint |
|---|---|---|
| Person | People | `/api/people/query/` |
| Family | Families | `/api/families/query/` |
| Event | Events | `/api/events/query/` |
| Place | Places | `/api/places/query/` |
| Repository | Repositories | `/api/repositories/query/` |
| Source | Sources | `/api/sources/query/` |
| Citation | Citations | `/api/citations/query/` |
| Media | Media | `/api/media/query/` |
| Note | Notes | `/api/notes/query/` |
| Tag | Tags | `/api/tags/query/` |

Because a tree can move freely between Gramps Desktop, gramps-web, and
Gramps Connect (see [Overview](Overview#part-of-the-gramps-family)), these
are exactly the record types and fields Gramps XML and GEDCOM already
carry — Gramps Connect doesn't add or remove any.

## Browsing

Pick a record from a list, and everything related to it — events, family,
photos, notes, sources — appears alongside it. Click into any of those and
its own details open below, while the list and your original selection
stay where they were, however deep you go (see
[Search and Filters](Search-and-Filters#drilling-down-without-losing-your-place)).

### Bookmarking a record

The star next to a record's name bookmarks it, in the tree's shared Gramps
bookmarks, which **View > Bookmarks** lists. Changing it needs permission
to edit the tree (see
[Search and Filters](Search-and-Filters#bookmarks)).

### Formatted citations

A selected Citation starts with **Formatted citation**: its source written
out as a reference, with the page, date and confidence on the line below,
the way Gramps prints a report's endnotes. A Source shows the first line
as **Formatted source**, and **Copy** puts the text on the clipboard.

Editors can choose a different template for a source's citations with
**Template**. A citation copied from a website can be pasted with
**Paste a citation…** and split into its source and citation fields.
Everything about how citations are written, including the tree's own
templates, is on the [Citations](Citations) page, which the (i) next to
Formatted citation opens.

### Citations on a record

**Citations**, in the pane beside a record, lists the record's own
citations and the citations on the things that belong to it. For a person
that means their names, events, addresses, attributes, associations, LDS
ordinances and photos. For a family it means its events and its children.
This is the same set Gramps desktop's Citations gramplet shows.

Citations are grouped under their source, so you can see which records
back up what you know. Sources are sorted by their repository, then by
title, with sources that have no repository after the rest. Under each
source, citations are sorted by date, then by page, with undated ones
last. A Gramplet's bibliography uses the same order.

Each citation shows its page, its date, and its
confidence unless that's Normal. A citation that isn't on the record
itself says where it is, for example "on Birth: 1850", and that link
opens the event. The **−** that removes a citation is only on the
record's own citations. To remove one from an event, open that event.

The section starts closed, showing only how many citations there are.
Opening it loads them. It stays open or closed for every record you view
afterwards, in this browser, until you change it.

### Citations grouped by repository

When any of a record's sources has a repository, **Citations** shows each
repository as a heading, with its sources and their citations below it.
This makes it easier to see where each piece of evidence is kept, and why
the sources come in the order they do. Click a repository's name to open
it.

A source is listed under its first repository only, the one the order
goes by. Sources with no repository come last, under **(no repository)**.
If none of the record's sources has a repository, the list shows just
sources and citations, with no repository headings.

### Other repositories for a source

When a source is kept in more than one repository, a short **Also at:**
line under its name lists the others. For example, a book you once read at
a library and now own a copy of can be listed under your own repository,
with **Also at:** naming the library. Click a name to open that
repository.

To choose which repository a source is listed under, open the source and
drag that repository to the top of its **Repositories** list. The first
one is also the repository a formatted citation names, so a good habit is
to put the archive holding the original first and any publisher (an
online service that copied it) after.

Each event under **Events** shows a count such as "2 citations, 1 note"
for what's on the event itself. Citations and notes on the person's or
family's link to it are counted separately, after a 🔗: "🔗 1 citation ·
2 citations, 1 note". Other rows, such as children and associations,
show 🔗 counts for their links the same way.

### Who an event is about, in Referenced by

**Referenced by**, at the bottom of the pane beside a record, lists the
records that point to it. Events in that list name the people the event
is about, after its type and date, for example "Birth: 1850 · Smith,
John". A family event names the couple, each by their own name. Witnesses
and others with a minor role aren't listed; open the event to see
everyone in it.

The names take a moment to appear: they are looked up for all the
events in the list at once, after the rest of the pane has loaded.

### Associations in Referenced by

When someone has an association with the person you're viewing, they
appear under **Referenced by** with what the association is in
parentheses, for example "Doe, Jane (Godmother)". An association with no
description shows just the name.

### Stories and case files in Referenced by

A [story](Stories-and-Photos#life-stories) counts as using the events and
photos on its slides, and an [Evidence Board](Evidence-Board) case file
as using every record pinned on it. Those records list the story or case
file under **Referenced by**, by its title. Click it to open the story,
or the case file.

This also keeps them from being treated as
[unused](Search-and-Filters#finding-unused-records), and it survives a
merge. If a record on a board or in a story is merged into another, the
board or story shows the record that was kept.

A story or case file made before this was added starts counting the next
time it's edited and saved.

### Searching other genealogy websites

A person's page has an **External Search** button next to Map, Timeline
and Graphs, and so does a person's sidebar on the
[Evidence Board](Evidence-Board#searching-other-websites). It opens a list of websites, each a link that opens that
site's own search results for this person in a new tab:

- record collections: FamilySearch, Ancestry, MyHeritage and Findmypast
- shared family trees: WikiTree, Geni and Geneanet
- graves: Find A Grave and BillionGraves
- books and the wider web: full-text searches of the Internet Archive and
  HathiTrust's scanned books (directories, local and family histories),
  and Google

Each site says whether its records are open to everyone, need a free
account, or need a subscription.

The top of the window shows what will be searched for: the person's given
name and surname, birth and death years, and birth place (or death place
if there's no birth place). Click **Edit** to change any of these for this
search only, for example to try another spelling or drop a wrong place.
The person's record isn't changed. Searching sends these details to the
site you click, as part of the link.

**Customize…** lets you switch off sites you don't use and add your own.
A custom search engine is a name plus a search URL with placeholders such
as `{{name_surname}}` or `{{birth_year}}`. Click a placeholder to insert
it, and use **Try it with this person** to check the link before adding
it. The placeholders are the same as Gramps Web's, so a custom URL from
there works here unchanged. These choices are saved in your browser only,
not shared with other users or other devices.

### Searching by a married name or other name

Records list people under the name they had at the time, so a woman's
records from after her marriage are usually under her married name. When a
person has more than one name recorded (a birth name and a married name,
say, or an alias), the External Search window shows each one as a chip
above what will be searched for, labeled with the name's type. Click a
chip to search under that name; every link changes to use it, and the
years and place stay the same.

Only names recorded on the person are offered. To search under a married
name, add it to the person as another name with the type Married Name.
Without that, **Edit** still lets you type any surname for one search.

### The External Search window

External Search opens in a floating window, like Conversations and
Gramplets, rather than a dialog that blocks the page. It stays open while
you move around the app, so you can keep the person's events and sources
in view, or look up a different person, while working through the sites.
Drag it by its title bar, resize it from any edge or corner, and double-click the
title to maximize it. Its position and size are remembered.

There is one External Search window. Clicking **External Search** on
another person's page switches it to that person, starting again from
their own details. The **▾** button minimizes it to a chip along the
bottom of the screen, next to minimized Gramplets and Conversations.
Click the chip to bring the window back.

### Suggested regional sites

The main list only has sites that cover the whole world. **Customize…**
also offers a few regional ones under **Suggested sites**: CompGen
(Germany), Open Archives (the Netherlands and Belgium) and Trove's family
notices (Australia). **Add** puts one into the list alongside your own
custom search engines, and removing it there makes it available to add
again.

## Editing

![Editing George VI in his full form: opening Details, adding a Wikipedia web link and saving, then opening History, where the newest entry shows the link that was added](images/editing.gif)

### Full editing forms

Clicking the edit button on any record opens its full editing form, for
that record's own details (a name, a date, a description) or its
connections to other records: exactly how a child relates to their
parents, for instance.

### Quick links with "+" and "−"

For smaller, everyday changes, the "+" and "−" buttons are a shortcut:
attach a citation, photo or person without opening a full form, or remove
one that's already linked. They only change what a record is connected
to, not the record's own details.

Each section's "+" sits right next to its heading (hover it to see what it
adds, e.g. "Add a child"), so a record with mostly empty sections stays
compact. Tags are shown on their heading's line too, next to their own
"+".

### Adding an attribute

An attribute is an extra fact about a record, with a type and a value,
such as Occupation and Farmer. To add one, click "+" next to
**Attributes** in the side panel, choose the type, fill in the value and
click **Save**. People, families, events, sources, citations and media
all have this. To change or remove an attribute, open the record's
editing form.

Clicking **Value** lists the values already used for that type on the
same kind of record, so you can pick one ("Original") or see how earlier
ones were written, such as the form of a FamilySearch ID. You can always
type something new. The list comes from the 500 most recently changed
records with that attribute. The editing form's Attributes list offers
the same values.

### Creating a new record from "+"

When what you want to add isn't in the tree yet, the "+" dialog's
**Create** button makes it. On a person's Notes, click "+" and then
**Create note**: a New Note dialog opens, and when you save it the note is
added to that person's notes, all in one step. The same works for
citations, events, people (associations, children, parents and event
participants), families, places (including enclosing places), sources,
repositories and tags. In Tags, whatever you typed in the search box
becomes the new tag's name.

Under Media, the button is **Upload files**. The files you choose are
uploaded and added to the record together.

Creating needs permission to add records, as well as to edit the one
you're on. Without it, "+" only offers records that already exist.

The new record is saved first, then linked, as two separate changes, so
each appears separately in History and can be undone separately. If the
link fails, the new record is still saved and a message says so; find it
in its list and add it with "+".

### Duplicating a source or citation

When several sources differ only in a detail or two, such as register
books from the same archive that cover different years, open one and
click **Duplicate** next to **Edit**. A New Source form opens with
everything already filled in: the title, author, repositories with their
call numbers, notes, media and tags. Change what's different (say, the
dates in the title and the call number) and save. You then go straight to
the new source.

Citations work the same way: a duplicated citation keeps its source,
page, date, confidence, attributes and tags. Its notes and media start
empty, because a citation's note is usually the transcription of that
page and its media the image of it, which won't fit the new page. Add the
new page's transcription and image, or pick an existing note from
**Recent** if you do want to share one.

The copy gets its own Gramps ID when you save it. A source's notes and
media are linked to the copy, not copied themselves, so both records
share the same note. Nothing is saved until you click **Save**, and the new record can be
undone from History like any other change. Duplicating needs permission
to add records.

### Choosing a type

The **Type** field of a place, event, note, repository or attribute is a
select-or-enter box, marked with the same up-and-down arrow as other
dropdowns. Clicking it lists Gramps' built-in types (Country,
State, County, City, … for a place), then any custom types already used
in this tree under **Used in this tree**. Typing narrows the list, and
anything that isn't on it is saved as a new custom type.

Built-in types are shown in the language you use the app in, and everyone
else sees the same type in theirs. If your language has one word for two
types, the second has its English name after it, such as "Distrito
(Borough)" in Spanish.

When you leave the field, a spelling that differs only in capitals or
spaces snaps to the existing one, so "county" becomes "County" instead of
a second, near-duplicate custom type. The Type boxes on the Wikidata
lookup's confirmation screen work the same way.

An attribute's type works the same way too. People, families, events and
media share Gramps' built-in attribute types (Age, Cause, Nickname,
Occupation, …), and **Used in this tree** lists only the custom types
already used on that kind of record. Sources and citations have their own
attribute types.

### Adding events to a person or family

In a person's or family's **Edit** dialog, open **Details** and scroll to
**Events**. Click **+ New Event** to make a new one, such as a graduation
or an occupation, or search the box to link an event that's already in
the tree, such as a census shared with other people.

Each event in the list has a **Role** dropdown showing how this person
or family took part. A new event starts as **Primary** for a person (it's
their own event) and **Family** for a family, which is what you want
almost every time. Change it on that row, for example to **Witness** or
**Informant** when linking someone to another person's event. The role
can be changed the same way on events added earlier.

### Typing a date

Every date box has a text field where you can type the date as you'd
write it. Click the **(i)** beside it for a short reminder of what it
understands.

- **A day, month or year:** `1850`, `Jan 1850`, `12 Jan 1850`,
  `January 12, 1850`. The form `1850-01-12` always works.
- **Numbers only,** like `12/1/1850`, are read in your tree's date format
  (set in Preferences), so check that the day and month came out the way
  you meant.
- **Unsure:** `about 1850`, `estimated 1850`, `calculated 1850`.
- **One side only:** `before 1850`, `after 1850`.
- **A range:** `between 1840 and 1850` means sometime in that span;
  `from 1840 to 1850` means the whole time, such as a residence.
- **A double date:** `1745/6` is for a date that was counted as 1745 then
  and as 1746 now.
- **Another calendar:** add it in brackets, as in `12 Jan 1850 (Julian)`.
  Hebrew, French Republican, Islamic and Persian dates work the same way.
- **Before year 1:** `44 BC`.

The words are those of the language you're using the app in, so with the
app in German you'd type `um 1850` for "about 1850". Text that can't be
read as a date, such as `Spring 1850` or `1850 or 1851`, isn't rejected:
it's kept exactly as you typed it, as a text-only date.
The **»** button beside the box opens every detail of the date, including the
calendar, quality and a separate text.

### Events listed by date

Under **Events** in the pane beside a person or family, events are
listed by date, earliest first, whatever order they were added in. A
baptism added after a death still shows before it.

An event with no date stays where it is in the list, between the dated
ones around it. Equal dates keep the order they were added. This only
changes how the list is shown: the order saved in the tree, which
Gramps shows in its own Events tab, isn't changed.

Under each event are its description and its place, if it has them, so
you can tell several censuses or jobs apart without opening each one.
The place is written in the
[place format](Administration-and-Settings) the tree uses, with the name it had
at the time of the event.

Click the **Events** heading to close the list, and again to open it. The
number beside the heading is how many events there are. The app remembers
whether you left it open or closed, for every person and family.

### Adding associations

**Associations** link a person to someone who isn't family but mattered
to them, such as a godparent, a teacher or a business partner. They're
in the same **Details** section of a person's **Edit** dialog, below the
web links. Search for the other person, or click **+ New Person** if
they aren't in the tree yet.

Each association then has its own **Relationship** box on its row.
Type how the two are connected, for example "Godfather". It's free
text, and you can change it later the same way.

### Adding parents, partners and children from a person

A person's page lets you add their family directly, without building a
family record first.

Under **Parents**, someone with no parents yet shows **Add a father**
and **Add a mother**. Each one lets you pick someone already in the tree
or create a new person (a new father starts as male, a new mother as
female). The family that joins them is made for you, with this person as
its child. When one parent is already there, the slot for the other
shows beside them, and fills in that same family. The **−** beside a
parent takes this person out of that family's children; the family and
the parents stay in the tree. A person who is a child in more than one
family (adopted, step, foster) shows each family's parents, each with
the same choices.

The **+** beside **Families** offers:

- **Add a partner…**: someone in the tree or a new person. They become a
  new family together, as father and mother by their genders; the
  family's **Edit** dialog can swap them.
- **Add a child…**: someone in the tree or a new person. **With** picks
  which partner's family the child joins, or **No one else yet** for a
  new family with this person as the only parent so far.
- **Add to an existing family…**: picks a family record that's already
  in the tree, or creates one in the full family editor, the way Gramps
  does.

Each family's children are listed under it.

Each of these is one change you can undo from the record's
**History**. Creating a new person first saves that person, then adds
them, so it's two changes.

### Adding children to a family

In a family's **Edit** dialog, the **Children** list sits below the
father and mother. Search for a child who's already in the tree, or
click **+ New Person** to add a new one.

A child is added as a **Birth** child of both parents. Under each
child's name are **Father** and **Mother** dropdowns. Change either one
for an adopted, step, foster or sponsored child, for example **Birth**
to the mother and **Stepchild** to the father.

### Citing a parent and child relationship

A citation can say how you know a person is a child of a family, and
whether by birth, adoption or something else. In Gramps this evidence
belongs to the relationship, not to the child or the family.

Click a child under **Children** on a family's page, or a family under
**Parents** on a person's page. The lower pane then starts with the
relationship itself, for example "**Mary Smith** as a child of **John
Smith & Anne Jones**", its type (Birth, Adopted, ...) and **Edit
relationship**. Any citations and notes the relationship already has are
listed below that; a relationship with none takes a single line.

**Edit relationship**, or the 🔗 button on the row, opens the dialog
described in [Editing a relationship](#editing-a-relationship), where
you set the type and add or remove its citations and notes. Saving
changes the family, so it can be undone from the family's History.

### Editing a relationship

A relationship (a child in a family, a person's part in an event, an
association, a person in a photo) is edited in one dialog: open it with
**Edit relationship** in the lower pane or the 🔗 button on the row.

At the top are the relationship's own fields: Birth or Adopted for each
parent, the role in an event, an association's description, or a
photo's region. Below them are **Citations for this relationship** and
**Notes on this relationship**, and for events and photos the
relationship's **Attributes**. Use **+** to add an existing citation or
note, create a new one, or paste a citation, and **−** to take one off.

Nothing is saved until you click **Save**, and then everything you
changed is saved together, as one change that can be undone from the
record's History. A citation or note you create from the dialog is
saved as its own record when you save it; only adding it to the
relationship waits for **Save**. **Cancel** asks before throwing changes
away.

### Citing an association

Associations work the same way. Click a person under **Associations**,
or, on the other person's page, the person under **Referenced by**. The
lower pane starts with "**Jane Doe**'s association with **John Doe**",
the association's description, and any citations and notes it has.
**Edit relationship** changes the description and its citations and
notes (see [Editing a relationship](#editing-a-relationship)). Changes
are saved to the person who holds the association, and can be undone
from their History.

### A person's part in an event

Each person or family in an event has a role, such as **Witness** or
**Godparent**, and can have citations, notes and attributes of its own.
For example, a baptism record can be cited as evidence that someone was a
godparent there. A common
attribute is the person's **Age** at the event, which GEDCOM imports
often bring in. These belong to that person's part in the event, not to
the person or the event.

Click an event under **Events** on a person's or family's page, or a
person or family under **Participants** on an event's page. The lower
pane starts with "**Mary Smith**'s part in **Baptism: 1890**" and the
role. Any citations, notes and attributes on that part are listed below;
most have none, so the event itself follows straight after.

**Edit relationship**, or the 🔗 button on the row, opens the role
together with its citations, notes and attributes (see [Editing a
relationship](#editing-a-relationship)).

Changes are saved to the person or family, and can be undone from its
History.

### Putting children in order

A family's children are kept in the order they're listed, usually
oldest first. New children are added at the end, so a child added
later may need moving. On a family's page, under **Children** in the
pane beside it, drag a child by the grip (⋮⋮) at the left of their row
and drop them in place. Each move is saved right away and can be undone
from the family's History.

The family's **Edit** dialog has the same grips on its **Children**
list; there the new order is kept when you **Save**. A child keeps
their **Father** and **Mother** relationships when moved.

### Dragging to reorder

Lists whose order matters (a record's photos and notes, a family's children, a
place's enclosing places, a source's repositories, the same lists in the edit dialogs, a
record's notes and citations in its edit dialog, and a story's slides
and each slide's photos) show a
grip (⋮⋮) at the left of each row when you can edit and there is more
than one row. Drag the grip up or down and drop the row where it
belongs; the rest of the row still works as before, so clicking a name
still opens it.

It works with a finger on a phone or tablet too. From the keyboard, Tab
to a grip, press Space to pick the row up, move it with the arrow keys,
and press Space again to drop it (Escape puts it back).

In the pane beside a record, the new order is saved as soon as you drop,
as one change you can undo from the record's History. If someone else
changed the list in the meantime, the row goes back and you're asked to
reload.

### Ordering notes and citations

A record's **Notes** and **Citations** are kept in the order they're
listed, which is the order Gramps' reports and exports print them in.
In any edit dialog (a person, a family, an event, a place, and so on),
drag a note or citation by its grip (⋮⋮) to move it. The new order is
kept when you **Save**.

Notes can also be reordered in the pane beside a record, under
**Notes**, **Discussions** and **Stories**. Each list is reordered on its
own, and each move is saved as soon as you drop it, like Children and
Media there. Citations can't be reordered in the pane, because it groups
them by source and also shows citations from the record's events and
names, so the list there isn't in the stored order.

A **Tags** field has no grips: a record's tags are always listed in tag
order (see below).

### Ordering tags

When a record has several tags, the one higher in the tag list wins,
for example for the record's color in charts. In a tag's **Edit**
dialog, under **Details**, **Order priority** lists every tag in that
order, with the tag you're editing highlighted. Drag it up or down by its
grip (⋮⋮) to where it belongs, then **Save**.

Each row shows the tag's number (Gramps' "priority"; 0 is the top).
Several tags can share a number. They're then listed by name. Once you
move a tag, every tag is renumbered 0, 1, 2, … in the new order, and a
row whose number changes shows the old and new number, for example
"5 → 1". This is how Gramps' own Organize Tags dialog renumbers them.

The tag and every renumbered tag are saved together as one change,
"Reorder tags", which can be undone in one step from History. If someone
else changed one of those tags in the meantime, nothing is saved and
you're asked to try again. Only editing a tag's name or color, without
moving it, leaves the other tags alone. A new tag goes at the bottom of
the list unless you move it. Only editors can change the order.

## What's fully editable today

**Person** and **Family** records are the most complete, with one notable
exception: LDS ordinances are fully read-only, with no edit, add or
detach.

### Place

Every Place field is editable, in both the full Place editor and the
smaller one that opens from an event's Place field.

#### Enclosing places from Wikidata

A place's enclosing (parent) hierarchy can be filled in with a Wikidata
lookup: search by name, confirm a match, and it creates or links the
city/county/state/country chain, each level with its own coordinates.
For dated history (a place that moved from one district to another),
see the next section. You can also edit the hierarchy by hand.

#### Dated history from GOV

For places in Central Europe, **Look up in GOV…** (next to **Look up on
Wikidata…** in a saved place's editor) brings in the place's history
from GOV, the Geschichtliches Orts-Verzeichnis of the Verein für
Computergenealogie: what it was called when, and which districts,
provinces and countries it was in, with the dates. Ohlau, for example,
was in Kreis Ohlau until 30 September 1932, in Kreis Brieg for a year,
then in Kreis Ohlau again.

Search by name, or paste a GOV link or id. If the place already links to
GOV or Wikidata, its GOV record is listed first. Towns and districts are
listed before church and court records, and places near the one you're
editing come first, with how far away each is. Picking one reads its
history from GOV (a few seconds for a typical place).

Then you see every place GOV has above this one, highest first, with
each one's other names and the years it was part of each of the others.
Places already in your tree are marked; a place matched only by its name
is a **Possible match**, which you can turn down. **Leave out** drops a
place you don't keep, and links the places around it directly for the
years both links held. Towns, villages, and the districts, provinces and
countries they were in are always included; church places, court
districts and civil registry offices can be added with the checkboxes.
Translations of big places' names (Germany in Danish or Russian) are left
out, but names in your place formats' languages, in the area's own
languages, and any name with dates are kept.

**Add to tree** adds the new places, with their dated links, other names,
coordinates and a link to their GOV page, as one change. Places already
in your tree only gain what they're missing: nothing they have is changed
or removed, and an undated link to the same place gets GOV's dates. The
place you're editing gets its additions in the editor, to save or cancel
as usual. A notice with **Undo** takes the whole change back, and so does
its entry in **History**.

GOV shares its data under the [CC BY-SA 4.0
licence](https://creativecommons.org/licenses/by-sa/4.0/). Every place
it adds to gets a citation of a "GOV – Geschichtliches Orts-Verzeichnis"
source, whose note gives the licence. If you pass this data on, credit
GOV and keep that licence on it.

#### Editing enclosing places by hand

A place's **Enclosing places** list in the side panel can be edited
directly. Click **+** and pick a place. If the place already has an
enclosing place, you choose where the new one goes: **between** this
place and an existing one, which adds a level (a city inside a state
becomes a city inside a county inside that state, with the county placed
inside the state for you), or **as another enclosing place** alongside
the current ones.

Each row has its own **−** to remove it, which doesn't delete the enclosing
place itself. A place with no enclosing places left becomes a top-level
place. The **📅** button sets when this place was inside that one ("from
1820 to 1850"), for places whose boundaries changed over time. When there
is more than one, drag them by their grips (⋮⋮) to reorder them. Titles
use the first one whose date fits, and an undated one always fits.

A place can't be put inside itself or inside a place that's already
within it. If a place's title was still following its name and hierarchy,
it's rebuilt for the new hierarchy. A title you typed yourself is kept.
Places further down whose titles were built from the hierarchy are
updated too (see [Titles inside a renamed
place](#titles-inside-a-renamed-place)).

#### Place hierarchy

When a place sits more than one level deep, the side panel shows a
**Place hierarchy** tree above the **Enclosing places** list. It goes from
the top-level place down to this one, indented one step per level, with
each level's type next to its name, so you can check a whole chain such
as country, state, county, city at a glance.

Click any level to open that place, so you can move up the hierarchy one
click at a time. The tree follows the first enclosing place at each
level. A place with more than one enclosing place shows only that first
branch here, and the full list stays in **Enclosing places** below.

#### Places as a hierarchy

The Places list can also be shown as a hierarchy, like folders in a file
manager. Switch with the buttons at the top right of the list: **Show as
hierarchy**, or **Show as a list**. The list is still the default, and your choice is remembered in this browser.

A place that has other places inside it is shown as a folder. The tree
on the left starts from the top-level places (countries, for example,
then states and counties) and lists every place: first the single
places, each with a pin, then the folders. The tiles are in the same
order. Click a folder to open it, or a single place to see it among the
places next to it. A level with a great many single places
lists the first 200 and a "more places" row that opens the folder.
Drag the line between the tree and the tiles to make the tree wider or
narrower, and double-click it to put it back. The
place itself comes first inside, marked "This place", followed by the
places inside it. Places with places of their own are folders again, and
the rest are tiles with a small map of where each one is (when it has
coordinates). The breadcrumbs above lead back up.

Clicking a place's tile shows it in the side panel, as clicking a row
does in the list. Opening a folder shows that place there too.

To pick several places, for example two to merge, hold Ctrl (Cmd on a
Mac) and click each one. This works on folders too, in the tiles and in
the tree: with Ctrl held, a folder is added to the selection instead of
opening. Shift-click picks a run of tiles, as in the list.

A place inside more than one place (a town in one county until 1850 and
another after) is listed under each one, with the dates of that link
under its name.

A search keeps the hierarchy: the places that match are shown inside
the places they're in, and the tree opens down to them. Enclosing
places that don't match are dimmed, since they're only there to show
where the matches are. Clear the search to see every place again.

If a place is stored inside a place that's inside it (a loop), it's
listed at the top level, marked "In a loop", so you can find it and fix
its enclosing places. If most of your places aren't inside any other
place yet, the tree says so. Adding enclosing places by hand, or with
the Wikidata lookup, builds the tree up.

When the open place has places inside it with coordinates, a map above
the tiles shows a pin for each (see
[Maps](Maps#a-map-of-the-places-inside-a-place)).

#### Places as they were in a year

Places get new names and move into other counties and countries. The
slider above the tiles shows the hierarchy as it was: drag it, or turn on
**Select time span** beside it. With both ends together it shows one year
("1900"); drag them apart for a range of years ("1900–1950"). The
hierarchy changes when you let go of the slider, or as you move it with
the arrow keys. Turn **Select time span** off to see every place at any
date again.

Each place is then listed only inside the places it was in during those
years, and is called by the name it had. The town of Ohlau inside Prussia
until 1945 and Oława inside Poland from 1945 is listed under Prussia in
1900, under Poland in 1960, and under both for 1900–1950. Over a range, a
place shows the name it had at the end of it, with its other names from
those years after it in grey: "Oława (Ohlau)". Where a place had names in
several languages, it uses the language of the place format chosen in
Settings, as place titles do. Set each name's language in the place
editor for this to work.

Names and enclosing places without a date always count. "Before 1945" and
"from 1945" reach back or forward with no limit; a year on its own
("1945") covers that whole year. A name dated "about 1850" (or estimated)
counts for the years either side set under **"About" dates reach** in
Settings: 50 by default, as in Gramps, so 1800 to 1900. Make it smaller
there if your "about" dates are closer than that.

Places with a hole in those years are also gathered into one folder at
the top, **Missing a name or enclosing place in 1900**: a place with no
name for those years (Gramps would write "?" in its title), or one that's
inside other places but in none of them then. Each tile says which. It's
a quick way to find a date that's missing or mistyped.

Some people date an enclosing place "1 January 1" on purpose, so it never
fits a real date and stays out of the place's title, as in Gramps:
Harvard kept under Cambridge but titled just "Harvard", or the oceans
gathered under an "Oceans" place. Any such date in year 1 or earlier
counts as always in effect here: the place stays inside that place for
every year, isn't counted as a hole, and doesn't stretch the slider back
to year 1. Its title still leaves that place out. For grouping places
(rather than hiding a place from a title), a [tag folder](#tag-folders)
does the same job without a made-up place or date.

While **Select time span** is on, moving a place records a boundary
change from a date (see [Recording a boundary change](#recording-a-boundary-change)).
**New place here** is off then. The slider's years are remembered, like
the open folder.

#### Moving places in the hierarchy

Drag places to move them: select one or more tiles (Ctrl/Cmd-click),
then drag them onto another place's tile (a folder, or a single place,
which then becomes a folder), a place in the tree on the left, or a
place in the breadcrumbs above the tiles. Drop on **Places** to make them
top-level places. Hover over a closed place in the tree for a moment and
it opens, so you can drop deeper down.

Moving changes each place's enclosing place: the one it was shown in is
replaced by the one you dropped it on, keeping that link's dates. Places
it's also inside stay as they are. Hold Ctrl (Cmd on a Mac) while
dropping to keep it where it is and add the new place as another
enclosing place instead.

**Move to place…** above the tiles does the same without dragging: pick
the place from a search, or choose the top level. **New place here**
opens a new place's editor already inside the open place.

A move is one change, however many places you move, with an **Undo**
right after it. A place can't be moved inside itself, or inside a place
that's inside it.

Titles follow the move. A moved place whose title was built from the
hierarchy, blank, or just its name gets a title built from its new
place, unless its name already lists its places, as imported names often
do ("17 Bruton St., London, England"); that one is left alone rather
than repeated. Below the moved places, titles that were built from the
hierarchy are rebuilt too (move a county, and its towns' titles name the
new state); a title you typed yourself, a blank one, or one that's just
the name is left alone there. The notice says how many titles below were
updated, and Undo puts them back too.
Moving needs Editor rights or above. You can also change where a place
belongs in its side panel's **Enclosing places** list.

#### Tag folders

Some groups of places aren't geography: the oceans, places that no
longer exist, the places of a one-name study, places still to check. To
keep them together without a made-up "Oceans" place to put them in, use
a tag whose name starts with **Places:** ("Places: Oceans"). Each such
tag is a folder at the top of the hierarchy, named after the rest of the
tag ("Oceans"), holding every place with that tag. Make the tag in a
place's side panel (**Tags**, then **+**) or in the Tags list.

Drag places onto a tag folder to give them its tag. That doesn't take
them out of the places they're in: a place inside a county, and in the
"To check" folder, is listed in both. Drag a place out of a tag folder
(onto a place, or onto **Places**) to take the tag off, and **New place
here** inside a tag folder makes a place with that tag. Each is one
change with an **Undo**.

A tag folder holds at every date, so it stays when **Select time span**
is on, but being in one doesn't count as being inside a place: a place
in a tag folder that's in no place during those years is still listed as
missing one. Tags never change a place's title. In Gramps on the
desktop, the same tags are there to filter the Places view by.

#### Recording a boundary change

Borders move: Holland split into North and South Holland in 1840, a
county breaks up into several, Greater London took in parts of
Middlesex, Kent, Surrey and Essex in 1965. Each town's enclosing place
changes on a date, and before, editing every town one at a time was
the only way to record that.

A move with a date does it for many places at once. Turn on **Select
time span**, open the old place, select the towns that moved (Ctrl/Cmd-
click, or Ctrl/Cmd+A for all of them), and drag them onto their new
place. **Starting when?** asks for the date, starting from the slider's
first year; type a month or a day if you know it ("1 April 1840").
From that date the towns are inside the new place, and their link to
the old one ends the day before. **Move to place…** has the same
**Starting** field, and with the time span off it's optional.

How the old link ends depends on its date. An undated link becomes "to
31 March 1840", and "from 1600" becomes "from 1600 to 31 March 1840". A
link that has an "about", "before", single or range date can't be cut
cleanly, so that place isn't changed at all: the notice says how many
were left like this, and they stay selected so you can open each one.
A link dated "1 January 1" is never ended.

When the places come from a [tag folder](#tag-folders) or the
**Missing** folder rather than from their old place, the link that ends
is the one to a place of the same type as the new one: county for
county, province for province. Church, court and other hierarchies of
another type aren't touched. A town that wasn't in a place of that type
then is just added, and the notice counts those too.

That makes tag folders the way to gather the places of a change that
crosses borders. Tag the towns "Places: To Greater London" as you find
them; when you're ready, open that folder, select them all, and drag
them onto Greater London with the date. They leave the folder, since
moving out of a tag folder takes its tag off.

Holding Ctrl (Cmd on a Mac) while dropping adds the new place from that
date and ends nothing. Dropping on **Places** ends the link to the old
place without adding one. Each boundary change is one change, with an
**Undo**, and titles that follow the hierarchy are updated as for any
move.

#### Place types

Each level's Type field is guessed from Wikidata too, from a table of
about 2700 administrative-division and settlement classes across most
countries (not just the U.S.-shaped city/county/state/country). An
unrecognized class leaves Type blank on the confirmation screen for you to
pick or type yourself.

#### Titles for looked-up places

Each level the lookup creates gets its own name and a title written in
the tree's active place format. See
[Maps](Maps#names-and-titles-from-wikidata) for how names, titles and
their languages are chosen.

#### Place titles you can search

A place has both a **Name** ("Indianapolis") and a stored **Title**
("Indianapolis, Marion County, Indiana, United States"). The place editor
shows both. The Places table shows the stored title, and its search box
matches it, so a search for "Marion" finds every place whose title says
Marion County, and the list shows why each one matched.

When the title differs from the one the active place format (see
**Preferences**) would build from the name and its enclosing places, two
choices appear under the Title field: **Your title**, and **From the name
and enclosing places**, each showing its full text. Pick either one, and
switch back if you change your mind before saving. This comes up after a
Wikidata lookup adds enclosing places to a place that already had a title,
after moving a place into a different enclosing place, for a title that
predates the place's hierarchy, or for a place saved with no title at all
(**Your title** then says so, and the Places list shows just its name). The
choice appears once the place's enclosing places have loaded, and not at
all when the two titles already match.

Typing a new name rebuilds the title for you, as long as the title was
still following the name: blank, the bare name, or a rebuilt title. A title
you've typed yourself is left alone. The name itself stays just the place's
own name, so automatic titles elsewhere don't repeat the enclosing places.

To give many places their built titles at once, select them in the Places
list and use **Titles** (see [Rebuilding many place
titles](#rebuilding-many-place-titles)).

#### Titles inside a renamed place

Renaming a place changes the titles of the places inside it: rename
"Illinois Territory" to "Illinois", and "Springfield, Sangamon County,
Illinois Territory" is out of date. When you save the rename, places inside
it whose stored title was built from the name and hierarchy get the new
built title. Changing a place's type, its alternate names or its enclosing
places does the same.

Titles you typed yourself, blank titles and titles that are just the
place's name are left alone. A notice says how many titles were updated,
with an **Undo** that puts just those titles back; the rename itself
stays, and can be undone from the place's **History**. This needs Editor
rights or above. If places are still loading when you save, the titles
inside are left as they were.

#### Alternate names

A place's **Details** list its **Alternate names**, which you can add,
edit and remove. Each one has a name, a language (such as `en`, `fr` or
`la`, or blank) and an optional date for when the name applied, e.g. an
older name and the era it was used. Each name sits in its own box with
its language and date, so it's clear which date goes with which name. The
detail pane lists them under
**Also Known As**, and they're kept for search.

Merging places and Wikidata's **Replace the name** add alternate names
for you: a merge keeps the merged-away place's names, and a replaced name
stays on as an alternate. That can leave near-duplicates, such as
"Indianapolis" in two languages or old full-title names like
"Indianapolis, Marion Co., IN", which you can now remove here.

A title uses the primary name first, then these in order: the first one
valid at the date, in the place format's language. See below for when an
alternate name ends up in titles instead of the primary one.

#### Fixing place name languages

A title uses each place's first name in the place format's language, as
Gramps desktop does, starting with the primary name. A place whose primary
name has a different language than one of its alternate names shows the
alternate one in titles instead. Earlier versions of Wikidata's **Replace
the name** left places like that: the new name got Wikidata's language
("en"), and the old name, kept with no language, kept winning.

**Tools > Fix Place Name Languages…** finds those places and lists what it
would change before changing anything. It gives each primary name the
place format's language. It also rebuilds stored titles that were
following the old names, including titles of places further down that
include a fixed place's name. A title you wrote yourself is left alone.

Each place is saved separately, so any one of them can be undone from its
**History**. Places changed by someone else after the list was shown keep
those changes.

#### Adding a new place

A brand-new place's editor asks up front whether to add it manually or
from Wikidata, rather than showing the lookup as just another field among
the manual ones. A saved place being edited again keeps the lookup as a
plain enrichment button instead.

#### Outlines from Wikidata

The same lookup can also fetch an outline from Wikidata (a checkbox on the
confirmation screen, on by default), for each newly created level *and*
for the place being added. The map then shows the place's actual boundary
rather than only a pin at its coordinates.

The outline is attached the same way a hand-drawn map shape is, so it can
be edited or removed from the Media view afterward like any other
attachment. It's colored by the place's type and Wikidata ID, so
different places don't all get the same fill. Levels of the hierarchy that
already existed, or were reused, don't get one added.

Looking the same place up again doesn't add a second copy of its outline:
if the place already has the outline for that Wikidata item, it's kept as
it is (including any edits you made to it) and no new one is fetched.

#### Dated place names

A place's own (primary) name can carry a date and a language, using the
same date editor as events and citations. This is what the map overlays'
date-based visibility reads (see [Maps](Maps#when-an-overlay-appears)).

#### Pasting coordinates from a map site

Pasting a "latitude, longitude" pair, as Google Maps or OpenStreetMap
copy it (`42.69861, 2.89556`), into either box fills in both. Anything
that isn't a pair pastes normally. A single value with a decimal comma
like `42,5` is left alone rather than split into latitude 42 and
longitude 5.

#### Place code

The Code box holds a short code for the place, such as a country code
(`GB`) or a postal code, the same field as Code in Gramps desktop's Place
editor.

#### Alternate locations

Alternate Locations lists older-style addresses for a place: street,
locality, city, parish, county, state, postal code, country and phone.
Gramps used these before places became a hierarchy, and keeps them to
record what a place belonged to at other times, such as an earlier parish
or county. Trees imported from GEDCOM or older Gramps versions often have
them.

Add one with "+ Add alternate location", fill in any of its fields, and
remove it with "−". It's the same list as Gramps desktop's Alternate
Locations tab, so changes show up there too.

### Note

Every Note field is editable: its text and formatting, type, privacy,
tags, and whether it's preformatted.

### Preformatted notes

The Preformatted switch in the note editor is the same setting as
Gramps desktop's Preformatted checkbox. Turn it on for a note laid out
with spaces and tabs, such as a census transcription set out as a table.
Gramps then keeps that spacing in reports instead of re-flowing the text.

While it's on, the editor uses a fixed-width font and doesn't wrap long
lines, so columns line up as you type, the same way the note is shown on
its record. The Tab key types a tab instead of moving to the next field;
Shift+Tab still moves back out of the editor.

### Formatting a note

A note's text is edited with a rich-text editor. The toolbar has bold,
italic, underline, strikethrough, superscript, subscript, highlight and
text color, plus a button that clears formatting, and undo/redo.
Ctrl/Cmd+B, I and U work as usual, Ctrl/Cmd+Shift+H highlights, and a few
shortcuts apply as you type: `**bold**`, `_italic_`, `~~struck~~` and
`==highlighted==`. A single `*` is left alone, so birth marks like
`*1850` stay as typed.

Formatting is stored the way Gramps stores it (the note's own styled
text), not as HTML or Markdown. A note formatted here looks the same in
Gramps desktop and in Gramps Web, and the other way round. Formatting
those apps support but this toolbar doesn't offer, such as font face and
font size, is shown and kept when you edit the text around it.

Notes are laid out line by line, as in Gramps: Enter starts a new line,
and a blank line is just an empty one. There are no headings or lists,
because a Gramps note has no way to store them.

### Links in a note

The link button turns the selected text into a link to a web page. The
person-and-arrow button next to it links to a record in the tree
instead: choose the record type (Person, Family, Event, Place, Source,
Citation, Repository, Media or Note) and search for it. With text
selected, that text becomes the link; with nothing selected, the
record's name is inserted as the link. These are the same record links
Gramps desktop's note editor makes.

Clicking a record link in a note opens that record. Web links open in a
new tab.

### Pictures in a note

The image button places a picture inside the text: pick an existing
media object or upload a new image. The picture sits in the line where
the cursor was, can be dragged elsewhere, and is removed like any
character.

The picture is stored the way Gramps Web stores it: as a link to the
media object, so Gramps desktop shows it as a link. Clicking a picture in
a note opens its media record.

## What's partially editable, by type

### Media

#### What you can edit

The **Edit** button opens the Edit media dialog, with the item's path,
description, date, privacy and attributes. The file's type and checksum
stay as the server worked them out from the upload. Citations, notes and
tags are editable through the same related-records sections every other
record type uses.

#### Media path

The path says where the file is stored, relative to the tree's media
folder, as in Gramps desktop. Changing it points the media item at a
different file; it doesn't move or rename the file itself. Use it to fix
an item whose file was moved or renamed on the server. If nothing is
stored at the new path, the item shows no picture.

#### Media attributes

Attributes are extra facts about the file as type/value pairs, such as a
photographer, a copyright or an archive reference. They show in the
Attributes section of the media item's side panel, where "+" adds one
(see [Adding an attribute](#adding-an-attribute)). Change or remove them in
the Edit media dialog.

#### Shrinking large images

When you add an image that's large, either over 5 MB or more than 5000
pixels on its longest side, gramps-connect asks before uploading it. You can
keep the original, or upload a smaller copy that's 4000, 2500 or 1600
pixels on its longest side. The dialog shows the size each choice gives.
This applies however you add the image: dropping it on the app, the file
picker, a record's media list, a note's **Insert image** or a story's
photos.

A smaller copy is plenty for anything viewed on screen, such as a map
overlay, a photo on a story slide or a picture in a note, and it loads
much faster everywhere it's shown. Keep the original when fine detail
matters, such as small print on a scanned document.

Resizing happens in your browser before anything is sent. The copy keeps
the image's format (a PNG keeps its transparency), and a JPEG keeps its
photo details, such as the date taken, camera and location. If you add
several large images at once, one question covers them all. The dialog
remembers your last choice, and **Cancel** uploads nothing. Ordinary phone
photos are small enough that you won't be asked.

#### The media date

A media item's date is when the photo was taken (or the document
written), as in Gramps desktop. The Edit media dialog says so under the
Date field.

For a scan, use the date of the original, not the day it was scanned.
When a photo shows something that happened at another time, such as a
later picture of an earlier wedding, keep the photo's own date here and
link the photo to that event instead. The event has its own date.

#### Viewing files in the browser

Photos open full-size on click. A Media (or Output) item whose file is a
PDF, video, audio clip, SVG or text-like format (HTML, JSON, plain text,
CSV, GEDCOM, KML/XML, ...) gets a View button instead, which opens the
file in the browser rather than requiring a download.

HTML previews render sandboxed (no scripts), so a generated report's
formatting shows without ever running anything in it. Any asset it links
by relative path won't load, though, since only that one file is
available, not a folder of siblings.

#### Zooming a photo

The full-screen photo viewer has zoom out (−) and zoom in (+) buttons in
the top-right corner, beside Download. Each click zooms by half again,
toward the middle of the screen, up to 8 times the fitted size.

You can also zoom with the mouse wheel or a pinch, which zooms toward
the spot you're pointing at, or double-click to zoom in and again to go
back. The + and − keys zoom too, and 0 fits the photo to the screen
again.

Once zoomed in, drag the photo (or use the arrow keys) to move around
it. It stops at the photo's edges, so you can't lose it off screen.

Click the dark area around the photo, the close button, or press Escape
to close the viewer. Clicking the photo itself doesn't close it.

#### Going through a record's photos

When you open a photo from a person, a citation or any other record that
has several, the full-screen viewer has arrow buttons at the left and
right for the previous and next photo. The left and right arrow keys do
the same. After the last photo comes the first again, and the top-left
corner shows where you are, such as "2 / 5".

Only photos are included. PDFs, videos and other files still open with
their own View button. A blog post's pictures work the same way.

While you're zoomed in, the arrow keys move around the photo instead;
press 0 to fit it to the screen again, or use the buttons. The buttons
are hidden while you're identifying someone in a photo.

#### Downloading a file

Every Media item has a Download button, on the same row as View (and
Map, for a map overlay). Files the browser can't show at all, such as a
zip, get it too, as the only way to get the file. Output items have
Download in the same place, beside View; after downloading it asks
whether to keep the generated file. Stories and blog posts put their
Download in that same row too, so it's always under the record's title,
next to the button that shows the record.

The full-screen photo viewer and file viewer also have a Download button
in the top-right corner, beside the close button. It saves the file
already on screen, so nothing is fetched twice.

The file is saved under its original name: the name a generated report
or export was given, otherwise the file's own name from its stored path
(without any folders), otherwise the record's handle.

## Working with many records

### Selecting several records

Click a row to select it. Ctrl/Cmd+click adds or removes one more row, and
Shift+click selects every row between the last one you clicked and this
one, however far apart they are. Hovering over the list for a moment shows
a reminder of these.

With two rows selected, the right-hand pane shows both side by side, with
Merge, Delete, Tag and Privacy above them. With three or more it lists
what's selected (the first 100, then how many more) with Delete, Tag and
Privacy. Each is named as in its own header: a person by name, an event by its type and
date (e.g. "Birth: 1990").

### How two selected people are related

On People, just below the buttons at the top of the right-hand pane, a
one-line sentence says how people are related, in the same words Gramps
uses. With one person selected it relates them to your
[home person](Search-and-Filters#relationship-to-your-home-person). Pick a
second one (Ctrl/Cmd+click) and the same line, below Merge, Delete and Tag,
says how the second one you picked is related to the first: "Xena Cousin
is Hal Home's first cousin once removed". **Graph** opens the
Relationship window on the two (see below).

The line is always the same height, so the buttons above it and the details
below it stay put as you move through the list. A sentence too long for the
pane is cut short; hover over it to read the whole thing.

The search runs on gramps-web-api and follows parents, children, siblings
and marriages up to 15 links, so in-laws and connections through marriages
count too. When there's nothing within that, the line says they aren't
related.

### The Relationship window

The chart of how two people are related opens in a floating window, like
External Search: the sentence, and below it the people in between, the
same chart as the [Relationship chart](Charts#relationship-chart), with page
buttons when they're connected more than one way.
Click anyone on the chart to open them, or to see them on the Map,
Timeline or Tree.

The window stays on the two people it was opened for while you move around
the app, so you can keep the connection in view while you look into the
people on it. There is one Relationship window: opening it for another
pair switches it to them. Drag it by its title bar, resize it from any edge or
corner, double-click the title to maximize it, or minimize it to a chip
along the bottom of the screen. Its position and size are remembered.

### Selecting everything a list shows

Ctrl/Cmd+A (while you're not typing in a box) selects every row in the
list: everything your current search or filter shows, or the whole list
when there's none. On a large list that's still loading, the pane shows
"Selecting… 12,000 of 48,000" and the selection completes once every row
is in.

This is how to delete, tag or make private everything a filter finds:
filter, press Ctrl/Cmd+A, then Delete, Tag or Privacy.

### Undoing a delete

After you delete a record with its **Delete** button, a notice at the
bottom of the screen says what was deleted, with an **Undo** link. It stays
for about 12 seconds. Undo brings the record back along with every link to
it that the delete cleaned up, and any record deleted with it (such as the
citations of a deleted source), all in one step.

Undoing a deleted place also puts back the places it enclosed, which the
delete had moved up to its parent. If someone changed one of those records
in the meantime, the undo doesn't go through and the notice says so.

Discussions and Outputs don't offer Undo: their messages and report notes
are deleted separately. Their delete dialog says so.

### Restoring deleted records

**View > Trash** lists the records that have been deleted, newest first,
with when and by whom. Click **Restore** to bring one back, along with the
links other records had to it. It's there for everyone who can edit the
tree, and nothing in it expires.

Records deleted together are one entry, and come back together: a source
and its citations, or everything in a bulk delete. A record that
disappeared in a merge, or because someone undid adding it, is listed too,
with the name of that change. Restoring it undoes the whole change.

The page first looks far enough back to find about twenty deletes. **Look
further back** at the bottom reads on through the tree's history.

You can restore a record long after deleting it. If the records around it
have changed since, those changes are kept: a father comes back into his
family even though a child was added to it later. Before you confirm, the
dialog names the records this applies to. It also says when it can't be
done:

- **Something else has taken its place**, for example the family has
  another father now. Change that first, then restore.
- **It has links to a record deleted after it**, such as a citation whose
  source was deleted later. Restore the source first.

If another record has been given the same Gramps ID in the meantime, the
restored one gets a new ID. A notice afterwards has an **Undo**, which
puts the record back in the Trash.

A few deletes aren't in the Trash:

- **Tools > Delete items...** with every kind of record selected keeps no
  history, so only a backup brings those back.
- Records deleted in Gramps desktop, or before the server kept history.
- Deleting a place moves the places inside it up to its parent. Restoring
  the place doesn't move them back; undo that move from one of those
  places' History.

### Deleting many records

The dialog says how many records it will delete. For more than 500, it
first asks for your password (unless you signed in within roughly the last
15 minutes) as a safeguard against deleting the wrong set by mistake, e.g. a
Ctrl/Cmd+A with the wrong filter.

A large delete shows its progress and can't be closed until it finishes.
On Gramps Web API 3.25.0 or later it runs on the server as one change. On
older servers it goes in batches of 500, so if something fails partway,
the dialog says how many were already deleted and the list shows what's
left.

Deleting places reattaches any place they enclosed to the nearest place
that's still there, however many are deleted at once.

To bring the records back, restore the delete from
[View > Trash](#restoring-deleted-records).

### Tagging many records

**Tag** adds a tag to every selected record, or, with **Remove tag**,
takes one off them. Adding also takes a new name, which creates the tag.
The whole selection is changed as one change on the server: it either all
happens or none of it does, and it shows as a single entry in the tree's
history. When it's done, a message says how many records changed and how
many already had (or didn't have) the tag.

For more than 500 records it runs on the server in the background, and the
dialog shows how far it has got. It can't be cancelled partway, since it's
one change.

### Making many records private or public

**Privacy**, beside Tag, makes every selected record private, or public, in
the same single change. Private records are hidden from users with the
Guest role. Only each record itself changes, not the references and other
details inside it, the same as the Private switch in a record's editor.

Tag and Privacy need Gramps Web API 3.26 or later, and aren't offered on the
Tags list, since a tag can't be tagged or private.

### Rebuilding many place titles

**Titles**, beside Privacy in the Places list, gives every selected place
the title built from its name and the places it's inside, in the place
format chosen in **Preferences**. It's the editor's **From the name and
enclosing places** choice, for hundreds of places at once: useful when
titles were typed by hand over the years, imported in mixed styles, or
written before the places had a hierarchy.

To fix a group, filter the Places list (for example to one country, or a
search), press Ctrl/Cmd+A to select them all, then **Titles**. A list
shows each place's title now and its new title before anything is
saved. Places that already have the built title, and places with no name,
are left out. Titles you typed yourself are replaced too, so look over the
list first.

All the titles are saved as one change, with an **Undo** right after it,
and Undo from the **History** of any of those places puts them all back.
If someone else changes one of the places while you're looking at the
list, nothing is saved and you can try again. Titles needs Editor rights
or above.

### Choosing a template for many sources

**Template**, beside Privacy in the Sources list, chooses the citation
template for every selected source, so all their citations are written
the same way. It's the **Template** on a source's Formatted citation, for
many sources at once: filter or search the Sources list (for example for
"Gazette"), press Ctrl/Cmd+A to select them all, then **Template**.

Pick a template and press **Apply**. It replaces any template those
sources chose before; a citation that chose its own keeps it. **No
template of their own** takes their choice away, so they use the template
for their kind of source, or else the tree's default (see
[A template for each kind of source](Citations#a-template-for-each-kind-of-source)).

All the sources are changed as one change, with an **Undo** right after
it, and Undo from the **History** of any of those sources puts every
template back. Sources that already have the template are left alone. If
someone else changes one of the sources meanwhile, nothing is saved and
you can try again. Template needs Editor rights or above.

## Merging duplicate records

Every record type except Tag can be merged: select two records of the same
type (ctrl/cmd+click in a list), then Merge.

### Which record survives

Pick which one survives. Its own defining fields (name, title, date, etc.,
depending on type) are kept and the other's are discarded, while
list-shaped things like notes, citations, media and attributes are
combined from both.

After the merge, the record that survived is selected, so its side
panel shows the merged result.

### Undoing a merge

A notice after the merge says what was merged into what, with an
**Undo** link. Undo puts both records back as they were, with everything
that pointed at the removed one pointing at it again, as one step. When
the merge also took the other place's name out of the alternate names,
that's undone with it.

If one of the records was changed after the merge (by you or someone
else), Undo stops and says so instead of overwriting that change.

### Telling two places apart

When merging places, each choice shows the place's stored Title exactly
as it is, not the title built from its enclosing places. Two duplicates
usually build the same title from their hierarchy, so the stored Title
(with the ID) is what tells them apart.

### The other place's name

Gramps keeps the name of the place that goes away as an alternate name
of the one that stays. That's right when it's a real other name for the
place, but not when it's a misspelling ("Kentuky") or the same name
written differently ("indiana", ", , Indiana"), which would then stay
for good.

So when the names differ, the merge dialog asks: **Keep "…" as an
alternate name**. It starts unticked when the two names are the same
apart from capitals, spaces and punctuation, and ticked otherwise.
Untick it and the name is taken back out of the alternate names straight
after the merge. That's a second change, so History lists it separately
from the merge.

### References to the merged record

Every other reference to the record that didn't survive is repointed to
the one that did, before it's deleted.

### Families with different parents

Family is the one type whose two records can disagree on a parent. When
that happens you're asked, per role (father/mother), which side to keep.

### Merging tags

Tags have no merge route in Gramps itself, so merging two tags is handled
in the app instead: everything tagged with the discarded tag is retagged
with the survivor, which is then deleted. It's still one change, done
all at once or not at all, with the same **Undo** as other merges.

## Viewing edit history

Every record has a History button alongside its Map/Timeline/Graph links.
It opens a log of that record's own changes (who made each one, when, and
whether it was an add, update or delete), newest first, a page at a time.

Click any entry to see exactly what changed: a field-by-field
before/after diff, not just the fact that something changed.

This is the after-the-fact complement to live sync (see
[Architecture](Architecture#live-sync)), which only shows edits as they
arrive. Both read from the same `gramps-web-api` transaction log.

### Undoing a change from History

Editors and above see an **Undo** button on each entry in a record's
History. It takes back the whole change that entry was part of, not only
this record's part of it: undoing "Move 15 places into London" from one
of those places puts all 15 back. Before anything happens, a short
dialog says what the change was, who made it and when, and how many
records it covered.

A change can only be undone while its records still hold what it left.
In one record's History that usually means the newest entry: every entry
below it changed the same record, and a newer change came after it. Undo
the newer ones first, newest first, and each one below becomes undoable
in turn. When a change can't be undone yet, the dialog names the records
that changed since and the Undo button stays off.

Undoing a change that added a record deletes that record again, so it's
refused when other records point at it by now, for example a family that
added the new person as a child. The dialog names them.

The undo is itself a change in History, and the notice after it has its
own Undo, which puts the change back again.

### Changes from before Gramps Connect

Records that came in through an import, such as a Gramps backup or a
GEDCOM file, have no entries in History for the import itself. Instead,
the last row of History shows when the record was last changed before
Gramps Connect started keeping track: "Last changed before Gramps
Connect history began", with the date.

For a Gramps backup this is the record's own last-changed date from the
file. If the file had no such date, it's the time of the import. The row
stays the same after later edits, so you can still see the date the
record had when it came in, and you don't need to show the Last changed
column to find it.

The row doesn't appear for records that were added in Gramps Connect,
because their history already begins with "Added".

### Added and removed items

When an edit adds a whole item to a list or removes one (a web link, an
attribute, an address, an event reference), the diff shows that item on one
line by its filled-in fields, for example `path: https://en.wikipedia.org/wiki/George_VI, desc: Wikipedia`.

Empty fields are left out, types and dates are shown by name, and a private
item is marked Private.

### What can't be undone yet

Most changes can be undone right after they're made, from the notice
that follows them, or later from a record's History (see
[Undoing a change from History](#undoing-a-change-from-history)). Deleted
records are in [View > Trash](#restoring-deleted-records). An import, and
deleting everything with **Tools > Delete items...**, can't be undone:
make a backup first.

## Cross-cutting gaps

### Some type dropdowns don't take custom values

Place, event, note, repository and attribute types suggest built-in and
in-use types and take your own (see [Choosing a type](#choosing-a-type)),
and so does a web link's type.
A family's relationship type, a name's type and origin, a child's
relationship to each parent, an event reference's role and a repository
reference's media type are dropdowns of Gramps' built-in values only, so a
custom value can't be entered there yet.

### Concurrent edits are caught, not merged

If a record changed on the server after you opened its edit form (someone
else, or another tab of your own), saving is refused with an error rather
than silently overwriting their change. There's still no way to see what
changed or merge the two edits; you have to reopen the form and redo
yours.

See [Roadmap and Known Limitations](Roadmap) for where these stand in
terms of active work.
