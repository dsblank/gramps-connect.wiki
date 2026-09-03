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
[Overview](Overview#exploring-your-tree)).

## Editing

Clicking the edit button on any record opens its full editing form for
that record's own details (a name, a date, a description) or its
connections to other records — exactly how a child relates to their
parents, for instance.

For smaller, everyday changes, the "+" and "−" buttons are a shortcut:
attach an existing citation, photo, or person without opening a full form,
or remove one that's already linked. They only change what a record is
connected to, not the record's own details.

## What's fully editable today

**Person** and **Family** records are the most complete, with one notable
exception: LDS ordinances are fully read-only — no edit, add, or detach.

## What's partially editable, by type

- **Place** — missing: enclosing/parent place hierarchy, alternate names,
  historical locations, code, and a name's own language/date.
- **Source** — missing: repository links (there's no way yet to attach a
  Source to where it's physically held).
- **Note** — missing: text formatting/links (notes are plain text only),
  and the format flag (Flowed/Formatted).

## What's not editable at all

- **Media** — no edit dialog exists yet. Description and tags only change
  via a narrow internal path used when promoting report output to a media
  record, not a user-facing Edit button.

## Cross-cutting gaps

- **No merge tooling.** There's no way yet to find and merge duplicate
  records — the single biggest remaining structural gap in the editing
  story.
- **GrampsType fields are mostly free text.** Family's relationship type,
  and Attribute/Url's own `type`, have a real dropdown with autocomplete
  against Gramps' known list of values. Other GrampsType fields are
  functionally editable as plain text, just without that autocomplete or
  validation yet.
- **No edit history.** Live sync means you see other people's edits
  arrive in real time (see
  [Architecture](Architecture#live-sync)), but there's no user-facing way
  to browse "who changed what, when" after the fact — that data exists in
  `gramps-web-api`'s transaction log, but nothing in the UI surfaces it
  yet.

See [Roadmap and Known Limitations](Roadmap) for where these stand in
terms of active work.
