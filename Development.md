<!-- wiki-i18n:available-in:start -->
🌐 *Also available in: [Deutsch](Development.de) · [Español](Development.es) · [Français](Development.fr) · [Nederlands](Development.nl) · [简体中文](Development.zh_CN)*
<!-- wiki-i18n:available-in:end -->

# Development

This page covers setting up a local development environment for `app/`
itself — as opposed to [Installing](Installing) (running the packaged
desktop build) or [Deploying](Deploying) (running the containerized
production shape). See [Architecture](Architecture) first for how the
pieces fit together.

## Getting started

```sh
git clone --recurse-submodules https://github.com/dsblank/gramps-connect.git
# (in an existing clone: git submodule update --init)
npm install                 # installs the workspace (app/ + packages/*)
cp app/.env.example app/.env.local   # points at a running gramps-web-api instance
npm run dev -w app          # starts the Vite dev server
```

`packages/story` is a git submodule of
[gramps-connect-stories](https://github.com/dsblank/gramps-connect-stories),
so the clone needs `--recurse-submodules` (see
[Architecture](Architecture#repo-layout)).

`app/` needs a real `gramps-web-api` backend to talk to — it's a pure
client, there's no mock-data mode. The lightest option is
`dev-fixtures/layer2-local-cache/api-fixture-example/setup.sh` (see
[Dev fixtures](#dev-fixtures) below).

Every fixture runs `gramps-web-api` from a source checkout in the *same*
Python environment as the fixture script, so that environment needs:

```sh
pip install -e ~/gramps/gramps --no-deps          # gramps itself
pip install -e ~/gramps/gramps-web-api --no-deps  # + its deps, see below
python3 deploy/webapi-requirements.py ~/gramps/gramps-web-api/pyproject.toml \
  | pip install -r /dev/stdin
```

`gramps-web-api`'s `const.py` does `gi.require_version("Gtk", "3.0")` at
import time, so real PyGObject *and* the GTK3 typelibs have to be present
(`apt install python3-gi gir1.2-gtk-3.0`, or
`conda install -c conda-forge pygobject gtk3`); `PyICU` is optional but
silences a localization warning and fixes name sorting.

`app/` needs `gramps-web-api` v3.22.0 or newer: the `/api/<type>/query/`
endpoints it is built on arrived in v3.21.0 (an older release, fork, or
branch 404s on every one of them), and per-object change history in
v3.22.0.

## Dev fixtures

`dev-fixtures/` holds real `gramps-web-api` backends for running `app/`
against locally. They're not part of the shipped product — just what makes
local development possible without hand-configuring a server of your own.
**Read a script before running it** — none of them are idempotent against
an already-populated tree. Every fixture logs in as `gramps`/`gramps`.

- **`layer2-local-cache/api-fixture-example/`** — the lightest option: a
  plain-SQLite instance on `:5002` loaded with Gramps' own official
  `example.gramps` sample database, useful for real date variety
  (modifiers, quality, ranges/spans). Set
  `VITE_API_BASE=http://localhost:5002` in `app/.env.local` to point at
  it. Live sync works against it too, since it's just a poll against
  `/api/transactions/history/`, not tied to Postgres.
- **`layer2-local-cache/api-fixture/`** — another plain-SQLite instance,
  loaded with `gramps-bench`-generated synthetic data instead, for scale
  testing against a large tree.
- **`layer3-sync/api-fixture/`** — a real Postgres (`SharedPostgreSQL`)
  -backed instance, useful for exercising genuinely concurrent
  multi-writer edits against the same tree. This is what
  `app/.env.example`'s default `VITE_API_BASE` points at, and it needs a
  running Postgres plus the `SharedPostgreSQL` addon in addition to
  everything the SQLite fixtures need.

### Fixture secrets

Each fixture's `SECRET_KEY` (and, for the Postgres ones, the database
password) isn't in its `config.cfg`. They come from the
`GRAMPSWEB_SECRET_KEY` and `GRAMPSWEB_POSTGRES_PASSWORD` environment
variables, which `config.cfg` fills in from an untracked `.env` next to
it. Before the first run, copy that fixture's `.env.example` to `.env`
and fill it in: any long random string for the key, and your local
Postgres role's password.

### Fixture media

`layer3-sync`'s uploaded media lives in its own `api-fixture/media/`
folder, one subfolder per tree. Without a `MEDIA_BASE_DIR`,
gramps-web-api would fall back to the tree's Gramps media path, which is
the desktop's Pictures folder when none is set.

## Sharing a database with Gramps Web

Instead of a `dev-fixtures/` backend, `app/` can talk to the
`gramps-web-api` inside a [Gramps Web](https://www.grampsweb.org/) Docker
container. Both frontends then read and write the same database. The
[Gramps Web quickstart](https://www.grampsweb.org/install_setup/quickstart/)
command keeps nothing across container restarts, so add volumes for its
state, and allow `app/`'s origin through CORS:

```sh
docker run -p 5055:5000 \
  -e GRAMPSWEB_TREE=new \
  -e GRAMPSWEB_CORS_ORIGINS=http://localhost:5173 \
  -v gramps_db:/root/.gramps/grampsdb \
  -v gramps_users:/app/users \
  -v gramps_media:/app/media \
  -v gramps_index:/app/indexdir \
  -v gramps_thumb_cache:/app/thumbnail_cache \
  -v gramps_cache:/app/cache \
  -v gramps_secret:/app/secret \
  ghcr.io/gramps-project/grampsweb:latest
```

Visit `http://localhost:5055` once to create the owner account in Gramps
Web, then set `VITE_API_BASE=http://localhost:5055` in `app/.env.local`,
restart `npm run dev -w app`, and sign in with that same account.
`GRAMPSWEB_CORS_ORIGINS` must match the URL you open `app/` at. The
quickstart's `-e TREE=new` still works but is deprecated in favor of
`GRAMPSWEB_TREE`. Gramps Web's own Deployment docs have a
`docker-compose.yml` with the same volumes plus Celery/Redis for
background jobs; add `GRAMPSWEB_CORS_ORIGINS` to its environment there.

Edits made in Gramps Web show up in `app/` through live sync. Gramps Web
shows `app/`'s edits on reload. This needs the same gramps-web-api v3.22.0
or newer as above. The current `grampsweb:latest` image works; Gramps Web
shows its API version under Settings → System Information.

## Building Gramplet wheels

[Gramplets](Gramplets) run Python in the browser under Pyodide, against
locally-built wheels that `npm install`'s postinstall step *skips* (with a
log line) when they aren't there yet — leaving Gramplets failing at run
time with `No known package with name 'gramps-gen-lib'`. Build them once:

```sh
python3 scripts/build-stub-wheels.py    # gi + orjson stand-ins for Pyodide
python3 scripts/build-gramps-wheel.py   # gramps.gen.lib as a Pyodide wheel
node app/scripts/copy-wasm.mjs          # registers them in public/pyodide/
```

## Testing

```sh
npm run test -w app         # Vitest: pure store/sync logic, not full-app rendering
npm run typecheck -w app    # tsc --noEmit
npm run test -w packages/gramps-date
pytest tests/               # GOQL built-in filter presets vs. real gramps-core rules
```

The `pytest` suite (`tests/gql_presets/`, see its own README) checks
every built-in Filters preset (`app/src/data/gqlFilterPresets.ts`)
against the real gramps-core `Rule` class it's meant to port, run
against gramps-core's own bundled example tree — catching not just
"does this compile" but "does it select the same rows the desktop rule
would." Needs `gramps`/`gramps-object-query-language` importable
(already true anywhere gramps-web-api itself runs); no separate step
needed to keep its own JSON snapshot of the presets in sync, that
happens automatically.

## Translations

`app/`'s UI strings go through `t()` (`app/src/i18n/i18n.ts`), which
mirrors [gramps-web](https://github.com/gramps-project/gramps-web)'s own
approach — a plain `{english: translated}` lookup, no i18n library —
merged from three sources per language, chosen at `setLanguage()` time and
cached in-memory until the next language switch. Later sources win:

- **gramps-web's own UI strings, and Gramps addons' strings** — bootstrapped
  as static `app/public/lang/{locale}.json` files (tracked in git, so the
  app works without a network connection) by
  `scripts/bootstrap-translations.py`. It downloads the Gramps Web
  component from [Weblate](https://hosted.weblate.org/projects/gramps-project/)
  (its read-only API is public; one zip per component, so a run costs two
  requests of the 100 a day an anonymous client gets) and adds each addon's
  strings from `../addons-source/*/po/*-local.po` when that checkout is
  there. Run it (`python3 scripts/bootstrap-translations.py --force`, needs
  `pip install polib`) whenever you want the static corpus refreshed; it's
  not wired into any build step. `--cache DIR` keeps the downloads so a
  second run doesn't ask Weblate again. It only ever overwrites files under
  `app/public/lang/`, and any bad result is a `git checkout` away from
  undone.
- **Gramps Connect's own strings** — `app/public/lang/app/{locale}.json`,
  written for this app: everything it says that isn't Gramps vocabulary
  (sentences, buttons, help text, Evidence Board words). The
  languages that are complete are listed in `COMPLETE_LANGUAGES`.
- **The Gramps desktop vocabulary** — the words the app shares with Gramps
  (`i18n.ts`'s `desktopStrings`: a hand-kept list plus every Gramps type
  name). Add a string there when it's real Gramps vocabulary rather than
  something gramps-connect-specific, spelled exactly as Gramps spells it
  (`node scripts/i18n-extract.mjs --where de "Home Person"` shows the
  match). Two sources, the newer winning:
  - `app/public/lang/gramps/{locale}.json`, written by the same bootstrap
    script from Gramps' latest catalog on Weblate (only the words in the
    list, so each file is small); and
  - *live*, by POSTing the list to `gramps-web-api`'s
    `GET/POST /api/translations/<lang>` endpoint, which runs it through the
    installed `gramps` package's catalog, so a word the latest catalog
    doesn't have yet still comes from whatever `gramps` the server has.

  Gramps keeps a few words (the calendar names, "Bookmarks") only under a
  gettext context, which a plain lookup misses. List them in
  `desktopContexts` and the app asks for `context␄text` (the separator is
  `\x04`), which the endpoint finds as it is.

### Writing translatable text

Write whole sentences, with `{name}` placeholders for the parts that
change: `t("Delete {count} objects?").replace("{count}", ...)`, never
`"Delete " + count + " " + t("objects")`. Word order differs between
languages, so a sentence built from pieces can't be translated. For a
sentence with a link or bold text inside it, use `tNodes()`
(`app/src/i18n/tNodes.tsx`), which fills `{name}` with React elements.
For "this person" / "this family" and similar per-type phrases, use the
whole-phrase tables in `app/src/i18n/typePhrases.ts`.

Text kept in a list or setting and translated later by `t(variable)` is
marked where it's written with `N_("...")`, which returns its argument
unchanged, as gettext's `N_()` does. Descriptions stored in the tree's
change history stay English, since everyone who reads the history sees
the same text.

### When one word means two things

The catalogs are keyed by the English text, so the same English can't have
two translations. Where a word means something else somewhere else, give
the other meaning a context, as Gramps does with gettext's `msgctxt`:
`tx("source code", "Code")` instead of `t("Code")`. Its catalog entry is
`context<EOT>text` (the character `\u0004` between them, which is how a
compiled gettext catalog stores it, so it shows as `\u0004` in the JSON
files). With no wording for that meaning, `tx()` uses the plain text's, but
never a Gramps word's, since Gramps' wording is for Gramps' meaning.

Two rules keep this simple:

- **The plain word keeps Gramps' meaning.** If the word is in
  `desktopStrings`, the app's other meaning gets the context, not the other
  way round. `Code` is Gramps' place code in the Place editor, and
  `tx("source code", "Code")` is a Gramplet's code.
- **Where Gramps has a context for the meaning, use its context.** The
  paper size "Letter" is `tx("paper size", "Letter")`, listed in
  `desktopStrings` as `"paper size\u0004Letter"`, so Gramps' own wording
  comes with it. A plain word Gramps keeps only under a context
  (`Bookmarks`, the calendar names, `To Do`) goes in `desktopContexts`
  instead.

`scripts/i18n-extract.mjs` finds `tx()` calls with literal arguments, so the
catalog test covers them too. **Help translate** lists each meaning
separately, with its context under the English, and its copied file has one
entry per text with an optional `context`.

### Checking a language is complete

`node scripts/i18n-extract.mjs` lists every string the app shows, found
by parsing `app/src` (`t("...")`, `N_("...")`, `tNodes("...")`) and the
story editor's word lists in `packages/story`. The story package brings its
own German, Spanish, French and Dutch, so a catalog doesn't have to have
the story editor's words, but in any other language they are used from it;
`--missing de` lists those with no German (Gramps' own words are left
out, since the server translates them), and `--calls` lists the
`t(variable)` calls whose text must be marked with `N_()`.
`--where de "Clear" "Code"` says which source each word's German comes
from and what it says, the thing to check before quoting a label in a
translated wiki page. For each
language in `COMPLETE_LANGUAGES`, `app/src/i18n/__tests__/appCatalogs.test.ts`
fails when a string has no translation, when the catalog holds one the
app no longer uses, or when a translation's `{placeholders}` don't match
the English, so a new string needs its German before it can be merged.

`app/public/lang/app/en.json` is the English template: every key a
language's catalog may hold (the app's own text, plus the Gramps words in
`desktopOverrides`), each with the English it shows. Translation tools
such as Weblate translate from it (as a "monolingual base language file",
with the catalogs as `app/public/lang/app/*.json`). The app loads
it only while **Help translate** is in use, to recognise text that has no
translation yet. `node scripts/i18n-extract.mjs --template` rewrites it, and the
catalog test fails when it no longer matches the app, so a change that
adds or removes text includes the rewritten template.

Suggestions from the app's **Help translate** panel (see "Helping with a
translation" in Administration and Settings) arrive as pasted text (save it as a
`.json` file) of English text and better wording. `node scripts/i18n-extract.mjs --merge FILE... de`
(one or several files) shows each change next to the wording it replaces (and the screen it was
made on, when the file says) and skips what can't go
in. Where two files word the same text differently, neither is taken: it
is listed as a conflict for you to settle. Also skipped: text the app no longer has, Gramps' own words, wording whose
`{placeholders}` differ, and what is already current. Nothing is written
until `--write` is added.

Translated text mustn't be lowercased for display (`t(label).toLowerCase()`
inside a sentence): German capitalises nouns. Use `lowerFirst()` from
`i18n.ts`, which leaves German alone. `--lowercased` lists the places
that do it, and `app/src/i18n/__tests__/lowercased.test.ts` fails on any;
lowercasing only to compare text, or as a Map or Set key, is fine.

### Translation status chart

`python3 scripts/translation-status.py` counts how much of each part every
language covers (the app's own text, Gramps' words, dates, the story
editor, the Gramplet Store and the wiki) and writes the chart in
Administration and Settings, `images/translation-status.svg` in the wiki,
printing the same numbers as a table. The app's figures come from
`node scripts/i18n-extract.mjs --status`; Gramps' words are counted from
its latest catalog plus a sibling `../gramps` checkout's po files, since
the catalog leaves out words a language spells as English does. The wiki
figure is words, not pages: each translation's `translated-from-sha` names
the English version it was made from, which the script finds in the wiki's
git history, and the paragraphs of today's English page unchanged since
that version count as translated. Run it
again after a translation lands, with `--wiki DIR` for a wiki checkout
other than `../gramps-connect.wiki`.

### German style and glossary

[`docs/Translating-German.md`](https://github.com/dsblank/gramps-connect/blob/main/docs/Translating-German.md)
holds the rules the German follows (it says "du", and uses Gramps' own
terms where Gramps has them) and a glossary of terms. Read it before
writing or reviewing German, and add to it when a review settles a new
term.

### Translated wiki pages

`python3 scripts/sync-wiki-translations.py report` lists every
translated wiki page that's stale against its English page, never
stamped, or has a different heading outline from it, and exits 1 if
any is. After updating a translation, `stamp PAGE LANG` records it.
`--wiki DIR` points either command at a wiki checkout other than
`../gramps-connect.wiki`, such as a worktree on a feature branch.

## Contributing

Discussion happens on the
[Gramps Discourse forum](https://gramps.discourse.group/); issues and pull
requests against the [gramps-connect repo](https://github.com/dsblank/gramps-connect)
are welcome.

## License

AGPL-3.0-or-later, matching `gramps-web-api` and `gramps-web`.
`packages/gramps-date` translates GPL-2.0-or-later Gramps core code into
this project's AGPL-3.0-or-later codebase — see its own README (and
[Architecture](Architecture#repo-layout)) for how those two licenses
combine.
