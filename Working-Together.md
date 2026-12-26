<!-- wiki-i18n:available-in:start -->
🌐 *Also available in: [Deutsch](Working-Together.de) · [Español](Working-Together.es) · [Français](Working-Together.fr) · [Nederlands](Working-Together.nl) · [简体中文](Working-Together.zh_CN)*
<!-- wiki-i18n:available-in:end -->

# Working Together

Gramps Connect is built for more than one person to work on the same tree
at the same time. Most of this page matters on a shared, hosted instance
(see [Deploying](Deploying)), where a whole family logs in to one tree. Edit
history and shared results are useful on the standalone version too.

## Seeing each other's changes

### Changes appear as they happen

When someone else corrects a date or adds a person, your screen updates on
its own. There's no reloading, and no risk of working from a copy of the
tree that's already gone stale. See [Architecture](Architecture#live-sync)
for how this works under the hood.

### Who's working right now

Anyone who's changed something in the last few minutes shows up as an
avatar next to the user menu, so you can see who else is actively working
in the tree with you.

![Someone else tags George VI while you're looking at him: the tag appears on your screen without reloading, and their avatar shows up beside the user menu](images/working-together.gif)

## Looking back: edit history

Every record has a History button. Open it for a log of that record's own
edits (who, when, added/updated/deleted), newest first. Click any entry for
a field-by-field before/after diff.

Live changes show you edits as they happen; History lets you look back
later. See
[Data Model and Editing](Data-Model-and-Editing#viewing-edit-history) for
more.

## Discussions and messages

Discuss a specific record with one click, and keep chatting in a floating
window while you browse. It never takes over the page you were on.

You can also open the Discussions view and start a discussion from scratch,
linking in whatever People, Sources, Citations and Repositories a research
question turns on. A discussion can grow into a real gathering point for
one line of research, not just a comment thread.

One-on-one messages work the same way, just not linked to anything. See
[Messaging](Messaging) for details.

## Shared reports and exports

When someone runs a report or exports the tree, the finished file shows up
where everyone can find and download it, not just in that person's own
folder.

### Downloading a file

Clicking Download confirms with an in-app toast once the save hands off to
the browser or operating system. This helps on desktop, where the native
save dialog it opens can be easy to miss.

### Keeping the file in the tree

After a download, Gramps Connect asks whether to keep the generated file as
a media object in the tree (green **Save**) or not (plain **Don't Save**).
Save, or just dismissing the dialog, is the safe default. Either way the
file is a quick regenerate away, so the choice isn't a big deal.

### Deleting an Output item later

Any Output item can be deleted at any time with the **Delete** button at
the top of its panel, the same one every other view has. It asks for
confirmation first, and an export's "left out" note (see below) goes with
it. Like Don't Save, this can't be undone, but the file can always be
generated again from the tree.

### Viewing instead of downloading

Most generated files, like any other Media item, can be viewed in the
browser with a View button. See
[Data Model and Editing](Data-Model-and-Editing#whats-partially-editable-by-type)
for which formats.

### Guests and Members get the file directly

Saving a finished file into the tree means adding a record, which Guests
and Members can't do. When one of them runs a report or an export, the
file goes straight to their downloads instead, and the dialog says so
before they start. A guest's report leaves out private records, as the
server does for anyone who can't see them.

Like a saved one, the download survives moving to another page or
closing the tab. If the tab closes before the file is ready, it downloads
the next time that person opens Gramps Connect, within a day.

### Exports that had to leave something out

Some exports can't hold everything in the tree. The GEDCOM 7 export, for
example, reports data GEDCOM 7 has no place for. When that happens, a
yellow "Export ready" notice says so, and the full list is attached to the
exported file as a note, so anyone who opens it in the Output view sees
what's missing. Choosing Don't Save, or deleting the item later, removes that note along with the file.
This needs gramps-web-api v3.23.0 or later. For a file that goes straight to someone's
downloads (see above), the notice lists what was left out instead.

### Exporting part of the tree

**Family Trees → Export…** exports everyone in the tree unless you choose
otherwise under **What to export**:

- **Descendants**: a person and everyone descended from them.
- **Descendants and their spouses**: the same, plus each descendant's
  spouses.
- **Ancestors**: a person and all their ancestors.
- **People who share an ancestor**: everyone related to a person through
  a common ancestor.

Each choice starts from one person, shown under **Starting from**, and
includes that person. It starts as your home person; **Change…** picks
someone else. These are the same choices desktop Gramps' export offers for
the active person.

Choosing one of these also turns on **Exclude records nothing links to**
under **Options**, so the file holds the chosen people with their families,
and only the events, places, sources, notes and media they link to.
Without it, every one of those in the tree would still be exported. Turn
it off under Options if you want them all.

### Exporting the people a filter finds

**What to export** also lists your **Saved filters** for People: the ones
saved on this tree, and the built-in ones such as **Research gaps**. Choose
one to export only the people it finds. To export any other group of people,
make a filter for it on the People list first, and save it: see
[Search and Filters](Search-and-Filters).

The filter runs when you export, so the file has whoever it finds at that
moment, using your home person and bookmarks as they are now. As with the
choices above, **Exclude records nothing links to** is turned on for you.

If you also leave out private records or limit living people under
**Options**, that happens first, and the filter then looks at what is left.
A filter on given names, for example, won't find living people whose given
names are being replaced.

If a filter can't be used, the dialog says why, for example because no home
person is set. A filter that lists a few hundred people one by one, or uses
that many bookmarks, is too long to send with an export.

### Copying the places to another tree

When you start a new tree, it helps to have the places in it already, for
example every parish in the country. In the tree that has them, open
**Family Trees → Export…**, choose the **Gramps XML** format, and choose
**Places only** under **What to export**. Then open the new tree and import
the file with **Family Trees → Import → Family Tree…**.

To take only some of them, change **Which places**:

- **Places with a tag** takes the places that have the tag you choose. To
  pick places one by one, select them on the Places list, give them a tag,
  and choose that tag here.
- **A place and everything in it** takes one place, such as Denmark, and
  every place inside it, at any depth.
- Your **Saved filters** for Places are listed too. Choose one to take the
  places it finds when you export. If a filter can't be used, the dialog says
  why, and nothing is exported.

The dialog shows how many places that finds. The places they're in come
along too, so a tagged village brings its county and country.

The file holds each place with the places it's in, its other names, notes,
links, tags, citations and sources, but no people, families or events. If a
note links to a person or anything else that isn't in the file, the text
stays and the link goes.

It has the records of the places' photos and other media, but not the files.
To bring those too, use **Family Trees → Export → Media…** in the old tree and
**Import → Media…** in the new one, after importing the places.

It works best in a new tree. Importing never changes the places a tree
already has, but adds the ones in the file as new places, so a place that was
there already is then there twice. An import can't be undone, so
[make a backup first](Administration-and-Settings#a-backup-before-an-import)
if the tree has anything in it.

**Places only** is there when the server is new enough to make such a file.

### Importing a CSV file

**Family Trees → Import → Family Tree…** also reads CSV files (a
spreadsheet saved as text), for example to start a new tree with the places
from another one. In Gramps desktop, make the file with **Family Trees →
Export…**, choose the CSV format, and tick only what you want, such as
**Include places**. **Export View…** makes a different kind of file, which
can't be imported.

The column headings, place types and genders can be in any language Gramps is
translated into, even when the headings are in English and the types are not.
A file saved from a spreadsheet with semicolons works too. If nothing in the
file can be read, the preview says so and there is no **Import** button.

Import into an empty tree when you can. If the tree already has a record
with the same Gramps ID as one in the file, the file's details are written
over it, and this can't be undone. For a place, CSV holds the name, type,
code, coordinates and the places it's in, but not its other names, notes or links.

## Knowing where you are

### Links made for Gramps Web

Links written for Gramps Web, such as `https://your-site/media/O0123` or
`/person/I0044`, also work here. Gramps Connect opens the record with that
Gramps ID, after you sign in if you need to. This covers links you saved
from Gramps Web and links other tools write, such as the "Gramps URL" that
Bifrost puts on Paperless documents.

People, families, events, places, sources, citations, repositories, notes
and media all work this way. If the tree has no record with that ID, a
short notice says so and you stay on Home.
