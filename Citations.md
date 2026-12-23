<!-- wiki-i18n:available-in:start -->
🌐 *Also available in: [Deutsch](Citations.de) · [Español](Citations.es) · [Français](Citations.fr) · [Nederlands](Citations.nl)*
<!-- wiki-i18n:available-in:end -->

# Citations

How Gramps Connect writes a citation out as text, how a citation copied
from a website becomes a Source and a Citation, and how to make your own
templates. The circled (i) next to a Citation's or Source's **Formatted
citation** opens this page.

A **citation template** does two jobs. It *writes* a citation from the
Source's and Citation's fields, and it *reads* a citation pasted from a
website back into those fields. One template per website does both, so
adding one teaches Gramps Connect to show and to recognise that site's
citations.

## What you see

### Formatted citation

A selected Citation starts with **Formatted citation**: its source
written out as a reference, with the page, date and confidence on the
line below, the way Gramps prints a report's endnotes:

```
Smith, John, "Parish Registers", London, 1890, (PR)
    p. 12 - 1 May 1890 [High]
```

A Source shows the same first line as **Formatted source**. **Copy** puts
the text on the clipboard, ready to paste into a story, a note or an
email. It copies formatted text and plain text together: a word processor
or email keeps any italics and bold, and anywhere else gets the plain
words. Dates follow the tree's date format (Preferences > **Dates**).

### Written with a template, or as pasted

A citation's text comes about in one of two ways:

- **With a template**: written from the source's and citation's fields.
  It follows any later edit to those fields.
- **As pasted**: the text the citation was pasted from, shown exactly as
  it was (see [As pasted](#as-pasted)).

The first of these that applies decides which:

1. A choice made for **only this citation** (a template, or As pasted).
2. A template chosen for **this source**, and so for all its citations.
3. A citation that has pasted text and nothing chosen is shown **as
   pasted**.
4. The template set for the source's **kind**, its repository's media
   type, in Preferences (see
   [A template for each kind of source](#a-template-for-each-kind-of-source)).
5. The tree's **Default display template**, in Preferences.

A short grey line under the text always says which it is:

| The line says | Meaning |
|---|---|
| As pasted: shown exactly as entered, for this citation only. | the citation is shown as its pasted text |
| Written with the tree's template (Legacy). | nothing was chosen for it or its source |
| Written with the Find a Grave template, set for this source. | its source chose a template |
| Written with the Newspaper template, set for Newspaper sources. | nothing was chosen, and the tree sets a template for its source's kind |
| Written with the Find a Grave template, set for this citation only. | this citation chose its own |
| Set to "…" for this source, which this tree doesn't have, … | the template named there was renamed or deleted, so the one for its kind, or else the tree's, is used |

### Citation dates in lists

The Citations list has a **Date** column, the date recorded on each
citation (for example the date of the entry in a register), shown in the
tree's date format. Click its header to sort by it.

A Source's **Referenced by** lists its citations with their page and
date, so several citations of the same source are easy to tell apart. The
source's own title is left off those rows, since it's the record you are
looking at. Citations listed under **Referenced by** elsewhere (on a Note
or a Media item) show their date after the source title and page.

### Confidence

When editing a citation, **Confidence** is a list of Gramps' five levels:
Very Low, Low, Normal, High and Very High. A new citation starts at
Normal, as in Gramps desktop. Normal is left out of the formatted text,
and any other level is shown in brackets after the page and date.

### Who can change it

Everyone who can see a citation sees its formatted text, **Copy** and
this (i). **Template**, **Paste its text** and pasting a new citation
change records, so they only appear for people who may edit them
(Editors, Owners and Admins). The default display template, the tree's
own templates, the citation elements and how pasted citations are
recognised, and the templates for kinds of source, are tree settings,
on the **Citations** tab of Preferences:
everyone can see them, and a tree Owner or Admin can change them.

## Pasting a citation from a website

### Paste a citation

Websites such as FamilySearch and Find a Grave hand you a ready-made
citation ("Copy Citation"). To turn one into a Source and a Citation:

- In a new citation's editor, click **Paste a citation…** at the top
  ("Copied one from a website? Paste it to fill this in."). The editor
  opens from **Add a Citation** on the Citations list, from the Add menu,
  or from a record's Citations **+** > **Create citation**.
- Or, in a record's Citations **+**, choose **Paste a citation…** next to
  **Create citation**.

Paste the citation into the box. Nothing is marked yet; the line under
the box says what it looks like (see below).

### Marking its elements

The pasted text works like a highlighter: you mark each piece with the
[citation element](#citation-elements) it is, such as **Title**, **Web
address** or **What the record is**. Marks on the Source are blue, and
marks on the Citation orange, each with its element's name above it.

- **Mark a piece**: select it, then click its element in the toolbar.
  Spaces and commas at either end of the selection are left out.
- **Change a mark**: click inside it, then choose another element or
  **Remove mark**. Each element holds one piece, so marking it again
  moves it.
- **Edit the text** right in the box. Marks follow: typing inside a mark
  grows it, typing before one moves it, and an edit across a mark's edge
  removes that mark.
- **Clear marks** starts over.

### Looks like, and Split into elements

As you paste or type, the line under the box says which template the text
looks like, for example **Looks like Find a Grave 23%**. The percentage is
how much of the text that template's own words match. Nothing is marked
until you click **Split into elements**, which marks the text the way that
template reads it. Clicking it again after editing marks it afresh.

The list has up to three groups:

- **From your earlier citations**: **Like** an earlier citation of yours,
  when there is one that fits (see below). It's chosen first, before any
  template.
- **Recognised**: the template it was recognised as (at most one), and
  **Plain Text**. Plain text is chosen when no template is recognised: you
  mark the pieces by hand. Choosing it and clicking Split into elements
  removes a template's marks.
- **Also fits**: every other template the text fits, to choose by hand
  when the guess is wrong or missing. The tree's own default display
  template comes first here; for text copied from a Gramps report, that's
  usually Legacy.

When the text has a line break, as text copied from a report often does,
it's taken as where the source ends and the citation begins.

### Marked like an earlier citation

Text copied from one archive's website is laid out the same way every
time, but its pieces often have commas of their own ("Drents Archief,
Assen, access number 1100.18, inventory number 1862, ..."), so no
template can tell where one ends and the next begins. Once you've marked
one such citation by hand and saved it, the next one doesn't need it.

When the pasted text starts the same way as an earlier pasted citation
(up to its first comma), and both split into the same number of pieces
at their commas and semicolons, **Looks like** offers **Like Drents
Archief, Assen** (named after the earlier citation's archive, or its
source). **Split into elements** then marks each element over as many
pieces as it covered last time. The newest such citation is used; if its
marks started or ended part-way into a piece, it can't be followed and
the usual templates are offered instead.

### How a template is recognised

Almost any text fits some template loosely, because commas, quotes and
brackets count as a template's own words. A template is recognised, and
chosen without asking, only when all three hold:

1. its own words are at least **5%** of the text (**Fixed words needed**);
2. that's at least **3 times** the share of the next template that splits
   the text differently (**Ahead of the next template**): a template
   written for a citation stands far above the rest, while one that only
   fits loosely has close rivals;
3. it splits the text only one way.

Both numbers are on the Citations tab of Preferences. Templates that fit
but aren't recognised are still offered under **Also fits**.

### Saving it

Below the text, two boxes show where things go: the **Source** and the
**Citation**. If the tree already has a source with the marked title
(ignoring capitals), it says **Already in your tree** with its ID, and the
new citation is added to it; nothing on that source changes. **Make a new
source instead** keeps them apart. Paste ten Find a Grave citations and
you get one "Find a Grave" source with ten citations.

The same goes for the marked **Website or archive**: when the tree has a
repository of that name, the source box says **already in your tree**
with its ID, and a new source is linked to it rather than to a second
repository of the same name.

**Continue** fills in the citation editor: the source (an existing one,
or a new one shown as its new source), the page, date and attributes.
The pasted text is kept on the citation as its **Citation text**. Saving
the editor creates the citation, and any new source and repository, in
one change that History can undo. A citation started from a record's
**+** is linked to that record too.

### Fixing a pasted citation later

On a citation with pasted text, **Edit pasted text** opens the same
dialog with its saved elements marked again (only the text is kept; the
marks are found again from the saved fields). A field edited since, and
so no longer in the text, simply isn't marked. **Paste its text** does the
same on a citation without any.

**Save** writes the changes as one step, with an Undo notice:

- An element you unmark is cleared; a field the text never had (edited
  since, or added by hand) is left alone.
- Marking a different source title moves the citation to that source, or
  to a new one. The old source never changes, since other citations may
  use it.
- Emptying the text removes it, and the citation goes back to its
  source's template.

### When a template writes it exactly

Under a citation shown as pasted, when a template writes the very same
text from the citation's fields, a line says so: "**Find a Grave** writes
this citation exactly as pasted." **Use it for all citations of …** sets
that template for the source and makes this citation follow it, as one
change with an Undo; **only this citation** sets it for this one. The
pasted text stays on the citation either way.

## Choosing a template

### The default display template

Preferences > **Citations** > **Default display template** sets the
template every citation uses unless it or its source chose another. It
only decides how citations are shown: reading a pasted citation tries
every template. It matches Gramps desktop's own Citation formatter
preference, which Gramps uses for report endnotes, and **Import from
Gramps desktop…** reads it from your `gramps.ini`.

The choices are grouped: **Gramps' own** (Legacy, Enhanced), **This
tree's** templates, **Websites** and **General**. The description below
the choice says what the chosen one is, and a few of the tree's own
citations are written out in it, so you can see the difference before
pressing **Save**.

### Legacy and Enhanced

**Legacy**, the default, is the template Gramps ships with:

```
Author, "Title", Publication info, (Abbreviation)
    Page - Date [Confidence]
```

Empty fields are left out with their commas, and the confidence only
appears when it isn't Normal.

**Enhanced**, from Gramps' CiteEnhanced addon, is the same but starts with
the source's first repository and its call number:

```
Repository [Call number], Author, "Title", Publication info, (Abbreviation)
```

Both are written from the record already on screen, so they appear at
once, and they use Gramps' own translations of their punctuation (French
quotation marks in French, for example).

### Templates that come with Gramps Connect

Besides Legacy and Enhanced, Gramps Connect comes with templates for
websites and for common kinds of record. They're always available, in the
Default display template, the **Template** dialog and when reading pasted
citations, with nothing to add to the tree first:

- **Websites**: **Find a Grave** and **FamilySearch**, each written from
  real citations copied from that site, so they write citations the way
  the site does and recognise them when pasted.
- **General**: the [starter templates](#starter-templates), for records
  seen online, in an archive, in a book, in a newspaper or on a
  gravestone.

They can improve with new versions of Gramps Connect, and citations using
them change too. To change one for this tree, make a **New template** that
starts from it, with the same name: the tree's own template takes its
place, and deleting it brings the built-in one back.

### A template for one source's citations

A census, a parish register and a book are usually cited differently.
**Template** on a Citation's or Source's Formatted citation opens a list
of every template: the tree's default, **As pasted**, the tree's own,
Legacy, Enhanced, and the website and general ones. Each is shown with
the record you're on already written out in it. Click one to select it,
then **Apply**; **Cancel** changes nothing.

On a Citation, the top of the list chooses between **All citations of
this source** and **Only this citation**, for the rare citation that
needs its own; **Same as its source** takes that back. **As pasted** is
only offered for one citation, since the text belongs to it.

New templates aren't made here: they're the tree's, so they're made in
Preferences by a tree Owner or Admin (see
[Making a template](#making-a-template)). For them, the bottom of the
list has **Make one in Preferences**, which opens Preferences at
Citations; everyone else sees a note that a tree owner can add more.

The choice is kept as a **Citation template** attribute on the Source (or
the Citation) holding the template's name, so Gramps desktop keeps it and
you can see it among the record's attributes. Names match whatever their
capitals. If the tree has no template by that name any more, the tree's
default is used and the grey line says which name it couldn't find.

To choose a template for many sources at once, select them in the
Sources list and use **Template** in the pane beside it (see
[Choosing a template for many sources](Data-Model-and-Editing#choosing-a-template-for-many-sources)).

### A template for each kind of source

Most of a tree's newspapers are cited the same way, and so are its books
and its gravestones. Rather than choosing a template for each source,
Preferences > **Citations** > **Templates for kinds of source** sets one
for each kind, and every source of that kind uses it unless it, or one of
its citations, chose another.

A source's kind is its **media type**: Book, Newspaper, Tombstone,
Electronic, Film, Manuscript and so on, the list Gramps desktop offers,
or a name of your own, such as "Probate file". It's set on the source's
repository: in the source's **Repositories** list, open the repository's
reference and choose or type a **Media type**. Gramps desktop shows the
same field, so a tree that already records it needs no other change. When a source has more than one repository, the first one
counts, the same one a formatted citation names. A source with no
repository has no media type, and uses the tree's default.

In **Add a media type**, choose a kind or type its name, press **Add**,
then choose its template. The list offers Gramps' own media types and
the ones your tree already uses, and a name typed in other capitals
takes the existing spelling. A kind
that suits one of the [starter templates](#starter-templates) starts with
it (a Newspaper with Newspaper, a Tombstone with Gravestone, a Book with
Book, Electronic with Online record, Film and Manuscript with Archive
record), and you can change it right away. **✕** takes a kind out of the
list, and deleting a template takes out the kinds that used it, so
their sources go back to the tree's default.

In a source's **Template** list, the first choice then names the
template for its kind, for example **The template for Newspaper sources
(Newspaper)**, instead of the tree's template.

### As pasted

A citation's pasted text is kept as its **Citation text** attribute, so
Gramps desktop keeps it too. Choosing **As pasted** shows it exactly as
entered, instead of writing it from the fields: it doesn't change when
the source or citation is edited. A citation that has pasted text and
nothing chosen is shown as pasted, as citations with manual text were
before.

Choosing **Same as its source** or another template keeps the text on the
citation, so it can be split again or shown as pasted later.

### Undoing a change

Pasting a citation, editing its pasted text and choosing a template each
change records in a single step, so each shows up in **History** and can
be undone there like any other edit, and so does choosing a template for
many sources at once. Templates, citation elements, the templates for
kinds of source and the default display template are Preferences: they change when you press
**Save**, and **Revert** before that drops your changes, but saved
Preferences have no history of their own.

## Your own templates

### Making a template

Preferences > **Citations** > **New template** opens the template editor.
A template has a **name** and two lines, in a bordered box:

- the **source line**, written for the Source, and
- the **citation line**, written for the Citation.

**Start from** fills both lines with Legacy, Enhanced, a starter or a
website template; a starter or website template also gives its name if
the template has none yet. At the top of the box, "<Tab> completes inside
backticks." has an (i) that opens a short list of how a template is
written. While you type, it writes a few of the tree's own citations with
the template, and names any part the server can't read. **OK** waits until
both lines read cleanly. A new template becomes the tree's default
display template; **Edit** and **Delete** sit next to each of the tree's
templates. Deleting the default goes back to Legacy. Templates are kept
when you press **Save**.

### Trying it on a pasted citation

Below the examples, **Try it on a pasted citation** takes a citation
copied from a website and shows how the template reads it: the text with
its elements marked, and whether the template writes the text back
exactly. If it doesn't fit, it says why: its own words aren't all in the
text, or it fits only by putting nearly all of the text in one element.
A template whose blank calculates something (a function, for example)
still writes citations, but can't read pasted ones, and it says which
blank. Writing a template for a website is easiest from three or four of
that site's real citations, adjusting the template until each splits the
way you want.

### How a template is written

A template is ordinary text, with a citation element to fill in between
backticks. The Online record starter's citation line, for example, is:

```
[`What the record is`][ (`Web address`[ : accessed `Date looked at`])][; citing `Where the original is`][, `Page or number`]
```

- **`` `Element name` ``** is replaced by that element's value: any name
  listed under [Citation elements](#citation-elements). Tab completes the
  names, each shown with where it's kept.
- **Anything else** between backticks is a [GOQL](GOQL) expression, the
  same as in a [list column](Search-and-Filters#adding-a-column-of-your-own),
  so it can follow links to other records: an attribute with no element
  name, such as `` `attribute_list['Film'].value` ``, or a function such
  as `` `len(notes)` `` (see [Fields you can use](#fields-you-can-use)).
- **Templates are stored with field paths**, not element names, so older
  versions of Gramps Connect and the server read them unchanged, and
  renaming an element never breaks a template.
- **`[ ... ]`** is an optional part: it's left out when any field inside
  it is empty, so a missing author or page never leaves a stray comma or
  dash. Optional parts can sit inside each other; an inner part being
  empty doesn't remove the outer one.
- **Separators at the start of a part** (spaces, `,` `;` `:` `.` and
  dashes) are also left out when nothing comes before the part on its
  line. So `` `author`[, "`title`"] `` gives `"Title"`, not `, "Title"`,
  when there's no author. A `(` or a quotation mark is kept.
- **Leftover punctuation is tidied** once the line is written, so an empty
  field outside `[ ]` doesn't leave stray marks either: a comma, semicolon
  or colon right after another one, at the very end of the line (even just
  inside a closing quote), or next to a bracket is left out; empty `()`,
  `[]` and `""` go; and double spaces become one. So `"Title,"` with
  nothing after it becomes `"Title"`, and `"Local News," , p. 3` becomes
  `"Local News," p. 3`. Only punctuation the template wrote is tidied,
  never anything in a field's own value.
- **`*italic*` and `**bold**`** work as in Markdown: `` *`title`* ``
  writes the title in italics. Only the template's own text is read for
  these marks, never a field's value, and a mark opened inside a `[ ]`
  part must be closed in that same part.
- **A backslash** makes the next character plain text: `\[` and `\]` for
  square brackets, `` \` `` for a backtick, `\*` for an asterisk, `\\`
  for a backslash.

### Citation elements

The pieces a citation is made of, as Evidence Explained calls them:
templates are written with their names, and pasted citations are split
into them. Preferences > **Citations** > **Citation elements** lists each
with where it's kept. Blue elements are on the Source, shared by all its
citations; orange ones on the Citation.

| Element | Kept in |
|---|---|
| Title | the Source's title |
| Author | the Source's author |
| Publisher, year | the Source's pub. info |
| Short title | the Source's abbreviation |
| Kind of record | the Source's **Medium** attribute |
| Website or archive | the name of the Source's first Repository |
| Call number | its call number there |
| Where the original is | the Source's **Original** attribute |
| What the record is | the Citation's **Item** attribute |
| Page or number | the Citation's Volume/Page |
| Web address | the Citation's **URL** attribute |
| Date looked at | the Citation's **Accessed** attribute |
| Date of the record | the Citation's date |
| Original record | the Citation's **Original** attribute |
| Contributor | the Citation's **Contributor** attribute |
| Confidence | the Citation's confidence |

Rename them, change their order (the marking toolbar follows it), remove
them, or **Add an element** for another attribute, such as "Cemetery".
**Reset to the defaults** puts the list back. An attribute without a name
here is shown by its own name.

### Fields you can use

Besides element names, a template can use any field by its path. On the
**source line**, fields belong to the Source:

| Field | What it is |
|---|---|
| `` `title` ``, `` `author` `` | the source's title and author |
| `` `pubinfo` `` | its publication info |
| `` `abbrev` `` | its abbreviation |
| `` `gramps_id` `` | its Gramps ID, e.g. S0012 |
| `` `repositories[0].name` `` | the name of the first repository holding it |
| `` `reporef_list[0].call_number` `` | its call number there |
| `` `reporef_list[0].media_type` `` | its media type there (Book, Film, Electronic, ...) |
| `` `attribute_list['Film'].value` `` | the value of its "Film" attribute |

On the **citation line**, fields belong to the Citation:

| Field | What it is |
|---|---|
| `` `page` `` | the citation's Volume/Page |
| `` `date` `` | its date, in the tree's date format |
| `` `confidence` `` | its confidence, by name (Very Low ... Very High); Normal shows nothing |
| `` `gramps_id` `` | its Gramps ID |
| `` `attribute_list['URL'].value` `` | the value of one of its attributes |
| `` `source.title` `` | a field of its source: `source.` then any source field |

`[1]` instead of `[0]` reaches the second repository, and so on. An
attribute's type is spelled as Gramps shows it, either a type of your own
("Film") or one of Gramps' built-in types; see
[An attribute by its type](Search-and-Filters#an-attribute-by-its-type).

### Starter templates

Gramps Connect comes with five templates for common kinds of record,
written in the layered style genealogists use for source citations (the
style described in Elizabeth Shown Mills' books). Choose one with
**Template** for the sources it suits, or start a template of your own
from it with **Start from**.

| Starter | For | Example |
|---|---|---|
| **Online record** | a record seen on a website: FamilySearch, Ancestry, FindMyPast, FreeBMD, Find a Grave, an online index | "England and Wales Census, 1881," database with images, *FamilySearch*<br>John Smith household, Leeds, Yorkshire (https://… : accessed 22 November 2026); citing The National Archives, Kew, RG11/4321, folio 56, page 7 |
| **Archive record** | a census, parish register or civil register seen in an archive or on microfilm | St Peter's Parish, Baptisms 1810-1840, Leeds, Yorkshire; West Yorkshire Archive Service, RDP68/3/1<br>John Smith baptism, p. 12, no. 96 (3 May 1820); microfilm 1,234,567 |
| **Book** | a printed book | Jane Doe, *A History of Leeds* (London: Smith & Co., 1890)<br>p. 45 |
| **Newspaper** | an article, in print or in an online archive | *Leeds Mercury* (Leeds, Yorkshire)<br>"Local News," 4 May 1890, p. 3, col. 2 |
| **Gravestone** | a gravestone or memorial | Beckett Street Cemetery, Leeds, Yorkshire<br>John Smith gravestone, section B, grave 412, photographed 12 June 2019 |

Any part with nothing recorded is left out, so a source without a
repository or a citation without a URL still reads properly.

### Where each part goes

The starters use Gramps' own fields wherever there is one:

| Part of the citation | Where it's kept |
|---|---|
| Database, register, book or newspaper title | the Source's **Title** |
| Author | the Source's **Author** |
| Publisher, place and year ("London: Smith & Co., 1890") | the Source's **Pub. info** |
| Website or archive | a **Repository** (its name) |
| Archive reference or film for the whole source | the repository reference's **Call number** |
| Volume, page, folio, entry, enumeration district | the Citation's **Volume/Page** |
| Date of the record (for a gravestone, when photographed) | the Citation's **Date** |
| A transcription | a **Note** on the Citation |

For what Gramps has no field for, they read these attributes, which you
add in the Source's or Citation's own Attributes:

| Attribute | On | What it holds | Example |
|---|---|---|---|
| **Place** | Source | the place the collection covers, or where a newspaper or cemetery is | Leeds, Yorkshire |
| **Medium** | Source | the form it takes | database with images |
| **Original** | Source | the original records an online database was made from | The National Archives, Kew |
| **Item** | Citation | which record it is | John Smith household |
| **URL** | Citation | the record's own web address | https://www.familysearch.org/ark:/… |
| **Accessed** | Citation | when you viewed it online, as you'd write it | 22 November 2026 |
| **Film** | Citation | a film number, when it differs from record to record | 1,234,567 |

Attributes are kept as written, and Gramps desktop keeps them too. Your
own templates can use any attribute names you like; these are simply the
ones the starters read.

### Private data

A template can't show someone more than they may see. For a person who
can't see private records (a Guest), a private attribute, a private
repository or a private source is simply empty, so its part of the
template is left out.

### Speed

Templates are filled in by the server, so a citation's formatted text
appears a moment after the rest of its page; Legacy and Enhanced appear
at once.

Some places fill templates in themselves, in the browser, so they show
at once:

- The **Template** dialog writes this record out in every template as
  soon as it opens.
- The template editor's **Examples from this tree** change as you type.
  The server still checks the template when you stop typing, and names
  any part it can't read.
- The Evidence Board and **Got a lead?** fill templates in from the
  records on the board, so citations that aren't saved yet show in the
  tree's own template too.

These read the same fields, `[0]` positions, `['Name']` attributes,
`source.` and `repositories[0].` that the server does. A template that
uses anything more (a GOQL function such as `len()`) is still filled in
by the server. For a Guest on a very large tree this can take about a second.
Going back to a citation you've just seen shows its text right away while
it's checked again.

## A bibliography of a record's sources

The **Bibliography** View Gramplet (from the Gramplet Store, for People,
Families, Events, Places, Media, Sources and Citations) lists every source
behind the selected record as a numbered bibliography: each source once,
with its citations lettered below, each written in its own format, and a
**Copy** for the whole list. Click a number to open its source, or a
letter to open that citation. For a person it gathers their own citations
and those on their names, events and families. Gramplet authors can draw
the same list with `bibliography()`; see
[Gramplets](Gramplets#bibliographies-in-your-own-gramplets).

## Gramps desktop

Everything here is stored in ways Gramps desktop keeps:

- Pasted text is the citation's **Citation text** attribute.
- A chosen template, or As pasted, is a **Citation template** attribute
  on the Source or Citation.
- The tree's default display template, templates and citation elements
  are part of the tree's Preferences.

Gramps desktop doesn't use them to write its reports, though: its
reports follow desktop's own Citation formatter preference. The
attributes simply stay on the records, visible in desktop's editors, and
come back to Gramps Connect unchanged.
