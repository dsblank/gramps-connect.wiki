# Citations

How Gramps Connect writes a citation out as text, where each choice about
that is made, and how to make your own formats. The circled (i) next to
a Citation's or Source's **Formatted citation** opens this page.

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
words. Dates follow the tree's date format (Preferences > Family tree >
Dates).

### Which format is used

Four things can decide how a citation reads. The first one that applies
wins:

1. **Pasted text** on the citation itself (see
   [Pasting a citation from a website](#pasting-a-citation-from-a-website)).
2. A format chosen for **only this citation**.
3. A format chosen for **all citations of its source**.
4. The tree's own **Citation formatter**, set in Preferences.

Steps 2 and 3 are set from the **Format** menu, step 4 in Preferences, as
the sections below describe. A short grey line under the text says when
a citation uses pasted text, or a format chosen for it or its source.

### Who can change it

Everyone who can see a citation sees its formatted text, **Copy** and
this (i). **Paste your own** and **Format** change records, so they only
appear for people who may edit them (Editors, Owners and Admins).
Choosing the tree's Citation formatter and editing its templates is a
tree setting, so it needs a tree Owner or Admin, like the other
Preferences on the Family tree tab.

## Choosing a format

### The tree's Citation formatter

Preferences > Family tree > **Citations** > **Citation formatter** sets
the format every citation uses unless it or its source chose another.
It matches Gramps desktop's own Citation formatter preference, which
Gramps uses for report endnotes, and **Import from Gramps desktop…**
reads it from your `gramps.ini`.

The choices are Legacy, Enhanced and any
[templates](#your-own-templates) the tree has. Below the choice, a few of
the tree's own citations are written out in it, so you can see the
difference before pressing **Save**.

### Legacy and Enhanced

**Legacy**, the default, is the format Gramps ships with:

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

### A format for one source's citations

A census, a parish register and a book are usually cited differently.
**Format** on a Citation's or Source's Formatted citation opens a list of
every format the tree has: its own (the default), Legacy, Enhanced and
any [templates](#your-own-templates). Each one is shown with the record
you're on already written out in it, so you can see exactly what you'd
get. Click one to select it, then **Apply**; **Cancel** changes nothing.

On a Citation, the top of the list chooses between **All citations of
this source** and **Only this citation**, for the rare citation that
needs its own format; **Same as its source** takes that back.

New formats aren't made here: they're the tree's, so they're made in
Preferences by a tree Owner or Admin (see
[Making a template](#making-a-template)). For them, the bottom of the
list has **Make one in Preferences**, which opens Preferences at
Citations; everyone else sees a note that a tree owner can add more.

The choice is kept as a **Citation template** attribute on the Source (or
the Citation) holding the format's name, so Gramps desktop keeps it and
you can see it among the record's attributes. Names match whatever their
capitals. If the tree has no format by that name any more (a template was
renamed or deleted), the tree's own format is used and the panel says
which name it couldn't find.

### Pasting a citation from a website

Many sites hand you a ready-made citation, such as FamilySearch's "Cite
this record" or Ancestry's source citation, and these are often better
than anything written from Gramps' fields. **Paste your own** on a
Citation's Formatted citation lets you paste that text in. From then on
it's shown, and copied, in place of the generated text, whatever format
is chosen.

The text is kept as the citation's **Citation text** attribute, so Gramps
desktop keeps it too. **Edit text** changes it, and **Use generated
text** removes it again.

Pasted text stays exactly as pasted: Gramps Connect doesn't try to read
the author, title or page back out of it, since every site writes
citations its own way.

### Undoing a change

Pasting text and choosing a format each change one record (the Citation,
or the Source for all its citations) in a single step, so each shows up
in that record's **History** and can be undone there like any other
edit. Templates and the tree's Citation formatter are Preferences: they
change when you press **Save**, and **Revert** before that drops your
changes, but saved Preferences have no history of their own.

## Your own templates

### Making a template

Preferences > Family tree > Citations > **New template** opens the
template editor. A template has a **name** and two lines:

- the **source line**, written for the Source, and
- the **citation line**, written for the Citation.

The editor starts from the format in use; **Start from** puts Legacy or
Enhanced in its place. While you type, it writes a few of the tree's own
citations with the template, and names any part the server can't read
(a misspelled field lists the fields that exist). **OK** waits until
both lines read cleanly. A new template becomes the tree's Citation
formatter; **Edit** and **Delete** sit next to each template. Deleting
the one in use goes back to Legacy, and any source that named it falls
back to the tree's format. Templates are kept when you press **Save**.

### How a template is written

A template is ordinary text, with a field to fill in between backticks.
Legacy, written as a template, is:

```
`author`[, "`title`"][, `pubinfo`][, (`abbrev`)]
`page`[ - `date`][ \[`confidence`\]]
```

- **`` `field` ``** is replaced by that field's value. What goes between
  the backticks is a [GOQL](GOQL) expression, the same as in a
  [list column](Search-and-Filters#adding-a-column-of-your-own), so it
  can follow links to other records. Tab completes inside backticks.
- **`[ ... ]`** is an optional part: it's left out when any field inside
  it is empty, so a missing author or page never leaves a stray comma or
  dash. Optional parts can sit inside each other; an inner part being
  empty doesn't remove the outer one.
- **Separators at the start of a part** (spaces, `,` `;` `:` `.` and
  dashes) are also left out when nothing comes before the part on its
  line. So `` `author`[, "`title`"] `` gives `"Title"`, not `, "Title"`,
  when there's no author. A `(` or a quotation mark is kept.
- **`*italic*` and `**bold**`** work as in Markdown: `` *`title`* ``
  writes the title in italics. Only the template's own text is read for
  these marks, never a field's value, and a mark opened inside a `[ ]`
  part must be closed in that same part.
- **A backslash** makes the next character plain text: `\[` and `\]` for
  square brackets, `` \` `` for a backtick, `\*` for an asterisk, `\\`
  for a backslash.

### Fields you can use

On the **source line**, fields belong to the Source:

| Field | What it is |
|---|---|
| `` `title` ``, `` `author` `` | the source's title and author |
| `` `pubinfo` `` | its publication info |
| `` `abbrev` `` | its abbreviation |
| `` `gramps_id` `` | its Gramps ID, e.g. S0012 |
| `` `repositories[0].name` `` | the name of the first repository holding it |
| `` `reporef_list[0].call_number` `` | its call number there |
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

### Example: a census

A template for census citations, chosen with **Format** for the census
sources:

```
`repositories[0].name`[, "`title`"][, `attribute_list['Film'].value`]
[`attribute_list['Piece'].value`, ]`page`[ (`date`)]
```

gives, for a source held at The National Archives with a "Film"
attribute, and a citation with a "Piece" attribute:

```
The National Archives, "1881 England Census", FHL 1341987
    RG11/1234, folio 56, page 7 (3 April 1881)
```

### Private data

A template can't show someone more than they may see. For a person who
can't see private records (a Guest), a private attribute, a private
repository or a private source is simply empty, so its part of the
template is left out.

### Speed

Templates are filled in by the server, so a citation's formatted text
appears a moment after the rest of its page; Legacy and Enhanced appear
at once. For a Guest on a very large tree this can take about a second.
Going back to a citation you've just seen shows its text right away while
it's checked again.

## Gramps desktop

Everything here is stored in ways Gramps desktop keeps:

- Pasted text is the citation's **Citation text** attribute.
- A chosen format is a **Citation template** attribute on the Source or
  Citation.
- The tree's formatter and templates are part of the tree's Preferences.

Gramps desktop doesn't use them to write its reports, though: its
reports follow desktop's own Citation formatter preference. The
attributes simply stay on the records, visible in desktop's editors, and
come back to Gramps Connect unchanged.
