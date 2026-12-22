<!-- wiki-i18n:available-in:start -->
🌐 *Also available in: [Deutsch](Writing-Gramplets.de) · [Español](Writing-Gramplets.es) · [Français](Writing-Gramplets.fr) · [Nederlands](Writing-Gramplets.nl) · [简体中文](Writing-Gramplets.zh_CN)*
<!-- wiki-i18n:available-in:end -->

# Writing Gramplets

How to write your own [Gramplet](Gramplets) and publish it to the Gramplet
Store. Only a tree's Owner or a site Admin can create or edit Gramplets
(see [Who can use Gramplets](Gramplets#who-can-use-gramplets)).

## Getting started

A Gramplet's code runs in a sandbox with a set of functions and objects
already available, so no imports are needed to reach the tree.

The
[`gramplet_examples/`](https://github.com/dsblank/gramps-connect/tree/main/gramplet_examples)
directory in the repo is a numbered tour through the API, from simplest to
most advanced. The same reference is available inside the app, from the
(i) "Writing a Gramplet" help button in the Gramplet editor.

## The smallest useful Gramplet

```python
matches = people(
    "gender == Person.MALE and birth.date.sortval >= Date('Jan 1, 1900')",
    limit=25,
)

set_column_titles("Person")
for person in matches:
    row(person)
```

### Fetching records

**`people(where=None, what=None, order=None, limit=50)`** fetches People
matching a query, as full records, in one call. With
`what=["gramps_id", "primary_name"]` it fetches just those fields.

There's a `families()` / `events()` / `places()` / `repositories()` /
`sources()` / `citations()` / `media()` / `notes()` / `tags()` for every
other record type, with the same signature.

### Writing the query

`where=` is written in [GOQL](GOQL), the same syntax as the search box on
any list. It can reach across relationships (`birth.date.sortval`), even
when the field you're filtering on isn't one you're displaying.

No `await` is needed, even though this is a real network call under the
hood. It's inserted for you automatically.

### Sorting results

`order=` is a list of columns, most significant first. A leading `-`
sorts that column from highest to lowest:

```python
recent = people(order=["-change"], limit=10)
by_name = people(order=["surname", "given_name"])
oldest_first = people("birth.date.sortval > 0", order=["birth.date.sortval"])
```

A column can be anything `what=` accepts, including a path across a
relationship like `birth.date.sortval`. Sorting by a field inside a record
is slower on a large tree than sorting by a name or ID, so narrow the
results with `where=` first.

Gramplets written with the older `{"column": ..., "direction": ...}` form
still work.

### Where lookups can go

Lookups (`people()`, `get_object()`, `count()`, `db.…` and the rest) work
at the top level of your code, in list comprehensions, and in functions
you define with `def` and call by name. A generator expression works too
when it's passed straight to `any()`, `all()`, `sum()`, `min()`, `max()`,
`sorted()`, `list()`, `set()`, `tuple()`, `dict()` or a `", ".join()`:

```python
if any(get_object("Person", h).gender == 0 for h in handles):
    print("At least one woman")
```

A lookup can't go inside a lambda, a method of a class, a function with a
decorator, a function that uses `yield`, or a function passed around as a
value (such as `key=my_func`). If you try, the error names the lookup and
the line, says which of these is the reason, and suggests what to write
instead. Usually that means looking the data up first in a list
comprehension, then using the results:

```python
found = [get_object("Person", h) for h in handles]
found.sort(key=lambda p: p.gramps_id)
```

A generator expression that looks up data and is used anywhere else, such
as saved in a variable and looped over later, stops with a note saying to
use a list comprehension instead.

### Showing results

- **`row(*values)`** adds one row to the table. Passing a whole
  Person/Event/Place/... object, rather than one of its fields, renders it
  as a clickable link showing its full name or title and Gramps ID.
  Clicking it opens a popup to view that record in List, Map, Graph or
  Timeline.
- **`set_column_titles(*names)`** names the table's columns, for example
  `set_column_titles("Person", "Born")`. Without it, a column holding
  records of one kind is titled by that kind ("Person", "Family"), a
  column of dates "Date", and any other column "Column 1", "Column 2" and
  so on.
- **`name_of(person)`** is a person's name as text, given name then
  surnames ("Root Ancestor"), the way `row()` labels them, for a heading or
  a sentence. It also takes one of their names, e.g.
  `name_of(person.alternate_names[0])`.
- `row()`, `html()` and `print()` can each be called as many times as you
  like, in any order. Everything shows up in the order you added it.

Text your code writes, column titles included, appears exactly as you
wrote it. Only the titles Gramps Connect makes up for you ("Person",
"Date", "Column 1") are shown in the reader's language.

### Sorting a table

People can sort a `row()` table by clicking a column title. Numbers sort
as numbers. Dates sort by date, whether a Gramps date (`person.birth.date`)
or a Python `datetime`, such as a record's last-changed time:
`row(person, datetime.fromtimestamp(person.change))`, after
`from datetime import datetime`.

### Working with records

Every record returned by `people()`, `families()` and the rest is a Gramps
"DataDict": a plain dict of the record's fields, with dot access on top.
`person.primary_name.first_name` is the same value as
`person["primary_name"]["first_name"]`. Use it whenever you want to compute
something from a field, or show one that `row()` doesn't.

### Printing a record

Printing a record never fails. `print(person)` or `f"{person}"` shows a
whole record the way `row()` labels it ("Root Ancestor [I0001]"), a date as
a date, and anything else (a `filter()` result, `person.primary_name`) as
its plain fields.

## Counting without downloading the tree

```python
total_people = db.get_number_of_people()
women = db.get_number_of("person", where="gender == Person.FEMALE")
no_birth_date = db.get_number_of("person", where="birth.date.sortval is None")
```

`db.get_number_of_<type>()` is a cheap, whole-tree count. The total comes
back in a response header, so no records are downloaded.
`db.get_number_of(object_type, where=...)` is the same with a filter.

## Reaching across relationships

### In a query

A `where=` condition can reach across a relationship to filter on it: a
person's birth event, a family's father, an event's place.

```python
born_and_died_same_place = people(
    "birth.place.title == death.place.title and birth.place.title is not None",
    order=["surname"],
    limit=50,
)
```

### For display

`people()`, `families()` and the rest always hand back the record itself,
with no way to ask for a related record's field directly. Getting one back
for display is a separate lookup through `db`'s own methods, such as
`db.get_event_from_handle(...)`, following the same handles Gramps' own
data model uses.

### Collections

`any(c.given_name == 'Steve' for c in children)` matches a family if any
child satisfies a condition, and
`len([c for c in children if c.gender == Person.MALE]) > 1` counts just
the sons. See [GOQL](GOQL#collections-any-and-len) for more, including the
current limit: one hop into a collection, no further chaining past what's
inside it.

## Reacting to the selected record

```python
record = get_selected()
if record is not None:
    if isinstance(record, Person):
        ...
```

`get_selected()` returns whichever record is open in the view's detail
pane. It's `None` when nothing is selected, or when running from the
editor preview, which has no view. It makes one network fetch on its first
call in a run, then remembers the result for the rest of it.

`isinstance(record, Person)` (etc.) tells you what kind of record you got,
which matters for a Gramplet attached to "All" views.

### Several selected records

`get_selection()` returns every record selected in the list (with
Ctrl+click, Shift+click or Ctrl+A), in the order they were selected:

```python
for person in get_selection(limit=30):
    row(person)
```

It always includes the record `get_selected()` returns, so with one row
selected you get a list of just that record. It's an empty list when
nothing is selected, or in the editor preview.

A selection can be thousands of records, and `get_selection()` fetches
every one. Give `limit` to fetch only the first that many. To find out how
many are selected without fetching them, count them with a query:
`count("person", where="handle in Env.SELECTION")`.

### The selection, the home person and bookmarks in a query

A query can name the selected record, the ticked records, the home person
and your bookmarks with `Env`:

```python
people("handle in Env.BOOKMARKED_PEOPLE")
people("handle in ancestors(handle=Env.HOME_PERSON)")
people("handle in descendants(handle=Env.SELECTED, generations=1)")
```

- `Env.SELECTED`: the record open in the detail pane, the same one
  `get_selected()` returns. A query using it stops with an error when
  nothing is selected.
- `Env.SELECTION`: the records ticked in the list, as a list of handles.
- `Env.HOME_PERSON`: the home person. A query using it stops with an
  error when none is set.
- `Env.HOME_FAMILY`: the [home family](Search-and-Filters#the-home-family).
  It also stops with an error when there is none.
- `Env.BOOKMARKED_PEOPLE`, `Env.BOOKMARKED_FAMILIES` and so on, one per
  kind of bookmark: lists of handles.

Each is filled in when the query runs. `Env.SELECTED` and
`Env.SELECTION` are for Gramplets only; list searches and filters don't
have them, since a filter that changed with every click in its own list
would keep re-filtering it. The code editor's Tab completion offers all of
them after `Env.`.

### Updating as the selection changes

For the Gramplet to update live as you click through the list, turn on
"Re-run automatically when the selected record changes" in its editor.
It then also re-runs when you add rows to the selection or take them out,
so `get_selection()` stays current too. With that off (the default),
`get_selected()` and `get_selection()` still work, but only reflect
whatever was selected the last time the Gramplet ran.

## Reacting to the active filter

A Gramplet can layer its own query on top of the filter applied to the
view, whether typed into the search box or picked under Filters (a saved
filter or a custom rule). Filtering the list to one branch of the tree then
narrows the Gramplet's output the same way:

```python
rows = filter(
    "person",
    where=and_filters(get_filter(), "birth.date.sortval is not None and death.date.sortval is not None"),
)
```

This needs two manifest settings:

- `views: [...]`, since `get_filter()` only returns a `where_expr` that
  matches the view's own record type;
- `listensToFilter: true`, so the Gramplet re-runs when the filter changes.

## Charts

pygal, matplotlib and plotly are bundled, so a plain `import` (or, for
plotly, `from plotly.subplots import make_subplots`) works offline, with no
`%pip install`.

`print(fig)` on a plotly Figure, an SVG string from pygal, or a matplotlib
figure is recognized and drawn as a chart, with no manual `to_html()` or
embedding.

For chart data, pass `what=[...]` when you only need a field or two.
`people()` on its own downloads every field of every record, which is
wasteful for a chart that only plots, say, age at death.

## Side-by-side layout

```python
col1, col2 = st.columns([2, 1])
with col1:
    row("Wider column")
with col2:
    row("Narrower column")
```

`st.columns(spec)` lays out regions side by side: an int for that many
equal-width columns, or a list of weights (`st.columns([2, 1])`) for
proportional widths. It returns one region per column.

Anything written inside `with col:` (`row()`, `html()`, `print()`, or
another `st.*` call, including a nested `st.columns()`) lands in that
column. `col.write(x)` does the same without a `with` block.

## A Gramplet in its own window

**Gramplets → New Gramplet…** opens the Gramplet editor ready for this
kind. In an existing Gramplet, set **Kind** to *Gramplet — opens in a
window from the Gramplets menu*.

In place of the View Gramplet settings there's a **Category** field, which
groups it with others in the Gramplets menu (e.g. `chart`). Left blank, it
goes under *Other*.

### Asking for input

The code runs as soon as the window opens. To ask for input first, draw it
with the `st.*` widgets and do the real work behind an `st.button`. They
follow [Streamlit](https://docs.streamlit.io/develop/api-reference)'s names
and arguments, and work the same in View Gramplets:

- `st.button`, `st.text_input`, `st.number_input`, `st.checkbox`,
  `st.selectbox`, `st.radio`
- `st.columns`, `st.progress`
- the message boxes `st.info` / `st.success` / `st.warning` / `st.error`
- `st.session_state`

### Showing progress

For a long-running Gramplet, show a bar with `st.progress(value, text)`, as
in Streamlit. `value` is 0–100 (or 0.0–1.0). The returned bar's
`.progress(...)` moves it in place and `.empty()` removes it, cheap enough
to call once per row.

`people(..., limit=None)` (and the other list functions) return every
match rather than the first 50:

```python
surname = st.text_input("Surname", "Smith")
if st.button("Run"):
    everyone = people(f"primary_name.surname_list[0].surname == '{surname}'", limit=None)
    bar = st.progress(0, text="Checking people...")
    for i, person in enumerate(everyone):
        bar.progress((i + 1) / len(everyone))
        ...
    bar.empty()
```

### Long runs

A Gramplet can run for as long as it needs, and a page left open for hours
can still run them. Every request a Gramplet makes uses your current
sign-in, renewed in the background like the rest of the app. Only if the
sign-in itself has ended does a run stop, with *Your session has expired.
Sign in again, then rerun this Gramplet.*

## Installing a third-party package

```python
%pip install unidecode
from unidecode import unidecode
```

`%pip install` is Jupyter-style syntax, rewritten into a real
`await micropip.install([...])` call before your code runs. It must be on
its own line, at the top, as in a notebook; inside an `if`, for instance,
it won't work.

This only works for **pure-Python** packages with no compiled or C
extension code. Most small pure-Python utilities on PyPI install fine this
way.

## Changing data from code

A Gramplet (not a View Gramplet, which never changes data) can change and
delete records once **Allow data changes** is turned on in the Gramplet
editor. The API is the one Gram.py Script uses on Gramps desktop: change a
record the way you'd change any Python object.

```python
for person in people("len(citation_list) == 0", limit=None):
    person.private = True
```

### Examples in the Store

- **Mark Unsourced People Private** finds people cheaply with `filter()`
  first, then fetches and changes only the ones that need it, inside one
  named `begin_changes()` group.
- **Tag People** adds to a list (`person.tag_list.append(tag.handle)`;
  records store tags as handles, not names) and uses an `st.selectbox()`
  you must choose from before anything changes.
- **Islands** can make a new tag with `new("Tag", ...)` and tag people
  with it in the same group.

### Changing, deleting and grouping

- `record.field = value` changes a field, nested ones too
  (`person.primary_name.first_name = "Chris"`). So do list edits
  (`.append()`, `.pop()`, ...) and any `set_*()` method, e.g.
  `person.set_privacy(True)`.
- `delete(record)` deletes a record. It doesn't remove references to it
  from other records.
- `new("Tag", name="Strays")` makes a new record (see below).
- `begin_changes("message")` / `end_changes()` group the changes in
  between under that message. They're optional: without them the whole run
  is one group, named after the Gramplet.

### Making new records

`new(type, field=value, ...)` makes a new record of any type: `"Person"`,
`"Family"`, `"Event"`, `"Place"`, `"Source"`, `"Citation"`,
`"Repository"`, `"Media"`, `"Note"` or `"Tag"`. It starts out empty
except for the fields you give, and you change it like any other record:

```python
tag = new("Tag", name="Strays")
for person in people("len(family_list) == 0", limit=None):
    person.tag_list.append(tag.handle)
```

It's saved with the group it was made in, before that group's other
changes, so they can refer to it. It gets its Gramps ID when it's saved,
from the tree's own ID formats, so a dry run shows it without one. Undo
takes it back like any other change.

Until it's saved, searches (`filter()`, `count()`, `where=`) don't find it
and `get_object()` can't read it; use the record `new()` returned. Making
one and then deleting it before it's saved just never saves it.

A record is checked against its Gramps schema like any change, so one that
needs another record says so: a new `"Citation"` needs its
`source_handle`.

### Which records can be changed

Records from `people()` and the other plural functions, `get_raw_object()`,
`get_object()`, `get_selected()` and `db.*` can be changed. `filter()`
results can't, since they hold only some of a record's fields.

Asking for the same record twice in a run gives back the same object, with
your changes in it.

### Dry runs while you develop

In the Gramplet editor every run is a dry run. Each changed record is first
checked against its Gramps schema, the same check the server makes; an
invalid value stops the run and names the field.

One way a dry run can differ from the real thing: searches (`filter()`,
`count()`, `where=`) run on the server, so they still see the tree as it
was before the run's changes.

### When changes are saved

In a real run, started with **Save these changes**, each group is saved as the code closes it, at
`end_changes()` or when the run ends. See
[Changing data](Gramplets#changing-data) for what the user sees, including
Undo.

Widgets in the output (`st.button("Apply")` and so on) always rerun the
code as a dry run. **Save these changes** repeats the run on screen,
including the widget click that produced it, so work done behind an
`st.button` is saved too.

## Publishing to the Store

### Folder layout

One folder per Gramplet in
[`gramplet-store/source/`](https://github.com/dsblank/gramps-connect/tree/main/gramplet-store/source),
named by its `id`. The folder name and the manifest's own `id` field must
match.

```
gramplet-store/source/
  <slug>/
    manifest.json   # required
    gramplet.py     # required -- the Gramplet's Python source
    icon.png        # optional (png/jpg/jpeg/svg/webp)
    README.md       # optional -- its help, shown by its ? button
    README.de.md    # optional -- the same in another language
```

### README.md

`README.md` is the Gramplet's help, in Markdown: how to use it and how to
read what it shows. Every installed Gramplet's **?** button shows it under
the description (see
[Help for a Gramplet](Gramplets#help-for-a-gramplet)). Write it for
someone who has never seen the Gramplet: what the colours and marks
mean, and what to do when it shows nothing. Web links open in a new tab;
relative links and pictures don't work, because the help isn't shown
next to the folder's other files.

For other languages, add `README.<lang>.md` beside it, named like the
wiki's translated pages: `README.de.md`, `README.fr.md`,
`README.zh_CN.md`. Gramps Connect shows the one in its own language,
falling back to `README.md`.

The README files become part of the Gramplet's settings, not files of
their own, so a Gramplet that is only code stays a single file. Changing
one changes what's downloaded, so bump `version` too.

### manifest.json

| Field | Required | Meaning |
|---|---|---|
| `id` | yes | Must match the folder name. |
| `name` | yes | Shown as the entry's title in the Store. |
| `description` | yes | Shown under the name in the Store. |
| `translations` | no | The name and description in other languages, by language code: `{"de": {"name": "Inseln", "description": "..."}}`. Shown in the Store, the menus and the Gramplet's tab, title bar and help, in the app's language. A copy someone renamed after installing keeps their name. |
| `version` | yes | Plain semver, e.g. `"1.0.0"` — bump it whenever `gramplet.py`, a README or the manifest changes, so installed copies can detect an update is available. |
| `author` | yes | Shown in the Store. |
| `category` | yes | A short tag (`"example"`, `"detail"`, `"utility"`, `"chart"`, ...) used to group/filter entries. |
| `views` | no | Which object-type views (`"person"`, `"family"`, ...) this Gramplet can be added to. Omit for "every type". |
| `listensToSelection` | no | Whether this Gramplet should re-run when the selected record changes. |
| `listensToFilter` | no | Whether this Gramplet should re-run when the active filter changes (search box or Filters picker). |
| `kind` | no | `"view"` (the default) for a View Gramplet; `"window"` for a Gramplet run from the Gramplets menu. `views`/`listensTo*` only apply to View Gramplets. |
| `allowChanges` | no | `true` to install it with **Allow data changes** on (the Store shows a *Changes your data* badge). Only allowed with `"kind": "window"`. |

### Rebuilding the catalog

After adding or editing an entry, regenerate `catalog.json`, the single
file the app fetches:

```sh
npm --prefix app run build:gramplet-catalog
```

This checks every entry (required fields present, `id` matches its folder,
`version` looks like semver, `gramplet.py` not empty, `kind` valid) and fails
loudly on the first problem rather than publishing a broken catalog.
