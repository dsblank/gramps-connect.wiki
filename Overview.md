<!-- wiki-i18n:available-in:start -->
🌐 *Also available in: [Deutsch](Overview.de) · [Español](Overview.es) · [Français](Overview.fr) · [Nederlands](Overview.nl) · [简体中文](Overview.zh_CN)*
<!-- wiki-i18n:available-in:end -->

# Overview

Gramps Connect is an HTML-based way to work on a family tree built with
[Gramps](https://gramps-project.org/), the free genealogy software. It
follows the same layout and vocabulary as Gramps itself, so if you've used
Gramps before, it should feel familiar rather than like a different program
you have to relearn. Two things set it apart: it stays fast even on very
large trees, and it's built for more than one person to be working on the
same tree at the same time.

It comes in two forms. A standalone version runs entirely on your own
computer — a genuine alternative to Gramps Desktop for day-to-day work on
your own tree, not a limited preview of anything else, and nothing you do in
it is sent anywhere (see [Installing](Installing)). A shared, hosted
version lets a whole family log in and work on one tree together, which is
where the live collaboration features described below come into their own
(see [Deploying](Deploying)). Either way, the interface is the same — the
only difference is whether anyone else is in the tree with you.

## Working together

Several people can work on one tree at once. You see each other's changes
as they happen, every record keeps a history of who changed what, and
discussions can be attached to the records they're about.

See [Working Together](Working-Together) and [Messaging](Messaging).

## Telling the story

Generate an editable life story for any person or family, keep a family
blog, compare two photos, and tag the people in a photo so a click takes
you to them.

See [Stories and Photos](Stories-and-Photos).

## Working on a research question

The Evidence Board is a detective's corkboard for one question, such as
"Who were Ruth Carter's parents?". Pin the people and records it involves,
tie them together with yarn, turn a photo or document into records that
cite it, and save when the case holds up. Nothing goes into the tree
until then.

See [Evidence Board](Evidence-Board).

## Exploring your tree

- **Browse and search.** Drill down from a list into everything related to
  a record without losing your place, search the whole tree at once, and
  build filters by picking rules from a list instead of writing queries. See
  [Search and Filters](Search-and-Filters), and [GOQL](GOQL) for the query
  language behind them.
- **Charts.** Ancestor and descendant charts, a fan chart you can shade by
  lifespan and rotate, and a Generations chart that shows whole sibling
  rows. Export any of them as PNG, JPEG, SVG or PDF. See [Charts](Charts).
- **Maps.** See where events happened, switch to a historical map, draw
  boundaries and routes, lay old maps over the terrain, and look places up
  on Wikidata. See [Maps](Maps).

## Settings and administration

A tree's owner sets how dates, names and places are written for everyone,
manages users, and chooses Gramps ID formats; settings can be imported
from Gramps desktop. You can also create API keys for other programs, and
the Help menu has system information for bug reports and this wiki.

See [Administration and Settings](Administration-and-Settings).

## Editing

### Full editing forms

Clicking the edit button on any record opens its full editing form: a
person, family, event, and so on. Use it to change the record's own details
(a name, a date, a description) or its connections to other records, such
as exactly how a child relates to their parents.

### Creating new records

The button for creating a new record of the type you're browsing (a new
person, a new place, and so on) sits right next to the record's own
Edit/Delete buttons, so adding one and acting on the one you're looking at
are in the same place.

### Adding media

A new media item always starts from a file. The Media list's **Add media**
button, or **Add → Add Media…** from anywhere, opens your computer's file
picker, and each file you choose (you can pick several) becomes its own
media item.

You can also drop files anywhere on the app. They attach to the record you
have open or selected, or join the Media list if there isn't one.

### Quick links with "+" and "−"

For smaller, everyday changes, the "+" and "−" buttons attach a citation,
photo or person without opening a full form, or remove one that's already
linked. "+" can attach an existing record or create a new one. Either way,
it doesn't change the record's own details, only what it's connected to.

Each section's "+" sits next to its heading (hover it to see what it adds,
e.g. "Add a child"), so a record with mostly empty sections stays compact.
Tags are shown on their heading's line too, next to their own "+".

### Merging duplicates

Select two records of the same type and choose Merge. See
[Data Model and Editing](Data-Model-and-Editing#merging-duplicate-records)
for how conflicts are handled.

Not every field of every record type is editable yet. See
[Data Model and Editing](Data-Model-and-Editing) for exactly what's covered
today.

## Community add-ons, written and editable in Python

Alongside the built-in features is a catalog of small tools other people
have written and shared: relationship calculators, statistics, custom
lookups and more. Browse it from inside the app, and install, update or
remove any of them with a click.

Each add-on is an actual Python program that runs right in your browser,
with nothing installed and no server involved. You can open any add-on's
code inside the app and change it, or write a new one from scratch.

Some sit in a panel under a list and follow what you select there; others
run from the **Gramplets** menu in their own window, and can keep running
minimized while you work. See [Gramplets](Gramplets), and
[Writing Gramplets](Writing-Gramplets) to make your own.

## Speed

Once you've looked at part of your tree, the app remembers it, so browsing,
sorting and searching feel instant afterward, even on trees with tens of
thousands of people. See [Architecture](Architecture#local-first-cache)
for how the local cache makes this possible.

## Still growing

Gramps Connect is under active development, and some things aren't there
yet. See [Roadmap and Known Limitations](Roadmap) for the fuller picture.

## Part of the Gramps family

Gramps Connect reads and writes the same file formats as Gramps Desktop and
gramps-web (GEDCOM and Gramps XML), so a tree can move freely between all of
them.

![The Gramps ecosystem](images/gramps-repo-map.svg)
