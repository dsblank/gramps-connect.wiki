<!-- wiki-i18n:available-in:start -->
🌐 *Also available in: [Deutsch](Architecture.de) · [Español](Architecture.es) · [Français](Architecture.fr) · [Nederlands](Architecture.nl) · [简体中文](Architecture.zh_CN)*
<!-- wiki-i18n:available-in:end -->

# Architecture

Gramps Connect is a React frontend (`app/`) talking to a `gramps-web-api`
backend over its REST API — it doesn't fork or replace `gramps-web-api`,
it's a different client for the same server. Two mechanisms make it
possible for that frontend to feel fast and collaborative at the same
time: a local-first cache, and a lightweight live-sync poll layered on top
of an endpoint `gramps-web-api` already ships.

## Local-first cache

A WASM build of SQLite runs inside the browser, mirroring server data into
local tables and persisting them to
[OPFS](https://developer.mozilla.org/en-US/docs/Web/API/File_System_API/Origin_private_file_system)
(the browser's own private filesystem) so a repeat visit can skip the
network entirely. Data is fetched via `gramps-web-api`'s fast,
SQL-pushed-down `/api/<type>/query/` endpoints — the same endpoints
[GOQL](GOQL) conditions and [Gramplet](Gramplets) `where=` clauses compile
down to — rather than paging through full per-object REST responses.

The payoff is what the [Overview](Overview#speed) describes: once you've
looked at part of your tree, browsing, sorting, and searching that part
again feel instant, even on trees with tens of thousands of people, where
this kind of searching can otherwise take well over a minute against a
plain unindexed REST backend.

This is also why the desktop build and a real
server deployment can share the exact same frontend code with no special
casing: the cache only cares that it's talking to a `gramps-web-api`-shaped
`/api/`, not who's hosting it.

**How the cache decides it's stale**: before using a view's cached rows,
the client checks them against the server (`cacheMeta.ts`): the backend
URL, tree, user and column layout it was built with; the database's name
and id; the number of rows, against `/api/metadata/`'s counts; and the
newest entry in the tree's change history, so an edit to that table since
the cache was written forces a refetch. Any mismatch throws the cached
copy away and fetches it again.

What it can't see is a change that leaves all of that the same: the tree's
data replaced on the server outside the API with the same number of rows,
for example. For that, **Tools > Update local cache…** throws away
this browser's copy of every list and fetches it again (see
[Administration and Settings](Administration-and-Settings#updating-the-local-cache)).

## Live sync

The client polls `gramps-web-api`'s existing
`GET /api/transactions/history/` endpoint (the object-edit audit/undo log
it already ships, not something added for this) on a short interval. For
each object that endpoint reports as changed, Gramps Connect refetches and
patches just that one row in the local cache.

This is deliberately simple: no persistent WebSocket-style connection and
no Postgres-specific change-data-capture is required, just a plain
authenticated `GET` on a timer — so it works against *any* `gramps-web-api`
backend, not only a Postgres-backed one. It's how "someone else corrects a
date and your screen updates on its own" (see
[Working Together](Working-Together#changes-appear-as-they-happen)) actually works, and it's also how
the [dev fixtures](Development#dev-fixtures) can exercise sync without
needing a real Postgres instance — even the plain-SQLite ones support it,
since it's just a poll.

What live sync does *not* do yet: there's no presence layer (who's
currently viewing or editing what) and no user-facing history browser —
see [Roadmap and Known Limitations](Roadmap).

## Repo layout

- **`app/`** — the production React client: all ten object-type views
  (person, family, event, place, repository, source, citation, media,
  note, tag — see [Data Model and Editing](Data-Model-and-Editing)),
  `where_expr`/GOQL filtering, an OPFS-persisted WASM SQLite cache, and
  live sync, behind a `useSyncExternalStore`-based store layer
  (`app/src/store/`) with `@tanstack/react-virtual` for scrolling.
- **`dev-fixtures/`** — real `gramps-web-api` backends to run `app/`
  against locally; not part of the shipped product, just what makes local
  development possible without hand-configuring a server. See
  [Development](Development#dev-fixtures) for the three flavors
  (`layer2-local-cache/api-fixture`, `api-fixture-example`, and
  `layer3-sync/api-fixture`) and what each is for.
- **`packages/gramps-date/`** — a TypeScript port of Gramps' `Date`
  model, calendar conversion, and locale-aware date display, used by
  `app/` so it can render, parse or build a Gramps `Date` struct without a
  slow per-object round trip through Gramps' own Python date displayer
  for every row in a table. It covers all ten Gramps calendars (with
  Gramps 6.2's Chinese, Korean and Vietnamese lunar calendars),
  structured date entry and validation, and Gramps' date display and
  parsing in all 43 of Gramps' date languages (English built in, the rest
  loaded on demand), with their strings generated from a live Gramps by
  its `scripts/generate_gramps_locales.py`. It's a translation of Gramps
  core's own `gramps/gen/lib/date.py`/`gcalendar.py`/`_datedisplay.py`/
  `_dateparser.py` from Python to TypeScript, cross-checked against
  Gramps' own output and unit-test date sets in its test suite; Gramps
  bugs it fixes rather than copies are listed in its `GRAMPS_BUGS.md`.
  See its own README for the full provenance and license
  story (it's GPL-2.0-or-later code folded into this AGPL-3.0-or-later
  project, the same way gramps-web's own `gcalendar.js` port already
  does).
- **`packages/story/`** — a git submodule of
  [gramps-connect-stories](https://github.com/dsblank/gramps-connect-stories):
  the portable `.story.zip` format for stories (spec, JSON Schema,
  examples) and the `@gramps-connect/story` package that reads, writes
  and validates it. Changes to it are committed in that repo, then picked
  up here by committing the updated submodule pointer. See
  [Stories and Photos](Stories-and-Photos).
- **`standalone/`** — the PyInstaller-based build of
  gramps-connect-desktop: a Python launcher (`launcher.py`) that bundles
  `app/`'s built frontend with `gramps-web-api` and SQLite into a single
  native-window (or browser-fallback) app. See [Installing](Installing).
- **`deploy/`** — the containerized deployments: the multi-user stack
  (`app/` + `gramps-web-api` + Postgres + Caddy + Redis/Celery) and
  tiny-host, everything in one container with SQLite. See
  [Deploying](Deploying).
- **`gramplet_examples/`** and **`gramplet-store/`** — example Gramplets
  and the source content for the in-app Gramplet Store catalog. See
  [Gramplets](Gramplets).

A root-level npm workspace (`packages/*`, `app`) ties `app/`,
`packages/gramps-date` and `packages/story` together as real workspace
dependencies. The fast
`/query/` endpoints `app/` depends on live in `gramps-web-api` itself (a
separate repo, extended in place, backward compatible) via
[gramps-object-query-language](https://github.com/dsblank/gramps-object-query-language),
GOQL's own implementation — not in this repo.

## Add-ons run Python in the browser

[Gramplets](Gramplets) — the app's add-ons — run under
[Pyodide](https://pyodide.org/) (CPython compiled to WebAssembly) directly
in the browser tab, against locally-built wheels of `gramps.gen.lib`
(Gramps' own data model, so a Gramplet's Python code sees real
`Person`/`Family`/... objects, not a reimplementation). No server-side
execution and nothing installed on your machine — see
[Development](Development#building-gramplet-wheels) for how those wheels
get built, and [Gramplets](Gramplets) for how the sandboxed API
(`people()`, `filter()`, `db`, `row()`, `html()`, ...) is put together.
