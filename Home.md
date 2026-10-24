<!-- wiki-i18n:available-in:start -->
🌐 *Also available in: [Deutsch](Home.de) · [Español](Home.es) · [Français](Home.fr) · [Nederlands](Home.nl) · [简体中文](Home.zh_CN)*
<!-- wiki-i18n:available-in:end -->

# Gramps Connect

Gramps Connect is a faster, real-time-collaborative web frontend for
[Gramps](https://gramps-project.org/), the free genealogy software, built
against the [gramps-web-api](https://github.com/gramps-project/gramps-web-api)
server. It follows the same layout and vocabulary as Gramps itself, stays
fast even on very large trees, and is built for more than one person to work
on the same tree at the same time.

It comes in two forms: a standalone desktop build you can run on your own
machine today (**gramps-connect-desktop**), and a containerized,
multi-user deployment for hosting a tree a whole family logs into and
shares. The interface is identical either way — the only difference is
whether anyone else is in the tree with you.

![A short tour of Gramps Connect: from the home page to a person's details, their family tree and fan chart, a map of where they lived, and their life story playing](images/home-tour.gif)

This wiki covers what the app does, how it's put together, and how to run
or develop it.

## Using the app

- **[Overview](Overview)** — a short tour of what Gramps Connect does,
  with links to the pages below.
- **[Working Together](Working-Together)** — live changes, edit history,
  discussions, and shared reports and exports.
- **[Search and Filters](Search-and-Filters)** — finding records, searching
  the whole tree, and building filters without a query language.
- **[Charts](Charts)** — ancestor, descendant, fan and Generations charts,
  and exporting them.
- **[Maps](Maps)** — events on the map, historical maps, overlays, and
  Wikidata place lookup.
- **[Stories and Photos](Stories-and-Photos)** — life stories, the family
  blog, photo comparisons and photo tagging.
- **[Administration and Settings](Administration-and-Settings)** — tree
  preferences for dates, names, places and IDs, API keys, and the Help menu.
- **[Installing (gramps-connect-desktop)](Installing)** — download and run
  the single-user desktop build on Windows, macOS, or Linux.
- **[Deploying](Deploying)** — run the real multi-user, server-hosted
  version for a family to share.
- **[Messaging](Messaging)** — Discussions: threads with a title, optionally
  linked to any number of records, for anything from a quick comment on one
  record to a full research goal gathering its sources and citations.
- **[GOQL: the search query language](GOQL)** — the optional, more powerful
  mode (a checkbox away) for every list view's search box, for filtering
  the tree with joins and backlinks a plain-text search can't express.
- **[Gramplets and the Add-on Store](Gramplets)** — small, editable Python
  programs that run in your browser and extend the app.
- **[Data Model and Editing](Data-Model-and-Editing)** — the ten record
  types Gramps Connect works with, and an honest account of what's fully
  editable today versus what isn't yet.
- **[FAQ](FAQ)** — common questions about the desktop build, data safety,
  and how it compares to Gramps Desktop.

## Building and contributing

- **[Architecture](Architecture)** — how the local-first cache and live
  sync actually work, and how the repo is laid out.
- **[Under the Hood](Under-the-Hood)** — smaller implementation notes and
  gotchas, like what's stored in the browser and how it's scoped.
- **[Development](Development)** — getting a dev environment running,
  testing, and translations.
- **[Writing Gramplets](Writing-Gramplets)** — the Gramplet API, and
  publishing to the Store.
- **[Roadmap and Known Limitations](Roadmap)** — what's still missing and
  what's actively being worked on.

## Part of the Gramps family

Gramps Connect reads and writes the same file formats as Gramps Desktop and
gramps-web (GEDCOM and Gramps XML), so a tree can move freely between all of
them.

![The Gramps ecosystem](images/gramps-repo-map.svg)
