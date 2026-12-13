<!-- wiki-i18n:available-in:start -->
🌐 *Also available in: [Deutsch](Under-the-Hood.de) · [Español](Under-the-Hood.es) · [Français](Under-the-Hood.fr) · [Nederlands](Under-the-Hood.nl) · [简体中文](Under-the-Hood.zh_CN)*
<!-- wiki-i18n:available-in:end -->

# Under the Hood

Implementation notes that don't fit the narrative arc of
[Architecture](Architecture) — details worth knowing if you're debugging
something, auditing what the app stores where, or wondering why it behaves
a certain way.

## Browser storage: `sessionStorage` vs `localStorage`

Both are scoped to the **browser profile + origin**, not to whoever is
logged in. If User A signs out and User B signs in on the same browser
(same machine, same browser profile), User B's tab starts from whatever
that origin's storage already held — unless the app explicitly clears or
namespaces it. Gramps Connect splits its client-side storage across the
two APIs along exactly that line:

**`sessionStorage`** (`app/src/auth/auth.ts`) holds the access token,
refresh token, username, and how far the server's clock is from the
browser's. `logout()` explicitly clears all four, and `sessionStorage`
itself doesn't survive a closed tab — so a fresh login always starts
clean, and nothing here leaks between users.

Access tokens last 15 minutes. The app renews one shortly before it
expires, judging expiry by the server's clock (measured from each new
token) so a browser whose clock is off doesn't send expired tokens. A
request that still goes out with an expired token — typically one
started just before the computer went to sleep — is sent again once with
a renewed token (`apiFetch()`), and an image that fails to load retries
with the current token, so waking the computer doesn't leave parts of
the page failed.

**`localStorage`** holds UI preferences, and — unlike the auth tokens —
**none of it is cleared on logout**.

Every key, in both storages, is defined in one file,
`app/src/store/storageKeys.ts`, and follows one pattern:
`gramps-connect:<camelCaseName>`, with `:`-separated parts for keys built
at runtime (`gramps-connect:blogDraft:<treeId>:<username>`). A test fails
if any other file spells out a key, so a new one has to be added there and
marked as either a setting (covered by Preferences' Export / Import /
Reset settings) or excluded (sign-in, per-tab state, Visited and Activity
history).
Mantine's light/dark choice is moved there too, as
`gramps-connect:colorScheme`.

Some examples:

| Key | Scope | File |
|---|---|---|
| `gramps-connect:homePerson` | per-tree (keyed by `getTreeId()`) | `app/src/store/homePersonPreference.ts` |
| `gramps-connect:columnWidths` | global | `app/src/store/columnWidths.ts` |
| `gramps-connect:treeManualExpand` | global | `app/src/store/treeExpandPreference.ts` |
| `gramps-connect:asideWidths` | global | `app/src/App.tsx` |
| `gramps-connect:mapViewport` | global | `app/src/components/visuals/MapCanvas.tsx` |
| `gramps-connect:browserNotifications` | global | `app/src/store/browserNotifications.ts` |

Older versions used mixed names (`gramps-connect_column_widths`,
`gramps-connect.lang`, `mantine-color-scheme-value`, ...).
`app/src/store/storageMigration.ts` moves them to the new names once, at
startup, before anything reads them, including the sign-in keys, so
nobody is signed out by the upgrade.

None of these are namespaced by user, and only `homePerson` is namespaced
by tree. Practical effect: on a shared machine, the next person to log in
(even into a different tree, for the global keys) inherits the previous
user's column widths, pane sizes, map viewport, and notification toggle —
and, if it's the same tree, their home-person pick too. Nothing sensitive
is exposed (no tree data or credentials live here, only display
preferences), but it's a real behavior a user could notice and ask about.

If per-user isolation is ever wanted, the fix is the same pattern
`homePersonPreference.ts` already uses for per-tree scoping — key the
stored object by user id (or username) instead of, or in addition to,
tree id.

## Related/detail pane: instant repaint on revisit

The upper-right (and bottom "Reference detail") pane's per-record fetch
(`fetchObjectExtended`, `app/src/store/objectDetail.ts`) is backed by a
small in-memory, stale-while-revalidate cache, keyed by view + handle and
capped at 50 entries (LRU-evicted). Navigating away from a record and back
to it repaints the last-known detail immediately instead of showing a
loading spinner — the underlying list views (`DataTable`) already did this
via their persistent `ViewStore`/SQLite cache (see
[Architecture](Architecture)); this closes the same gap for the detail
pane, which previously refetched from scratch on every single mount.

It's not a real cache in the "skip the fetch" sense: every mount still
calls `fetchObjectExtended` exactly as before and overwrites the cache
entry with the fresh result. Like the `localStorage` keys above, it's a
module-level cache — not cleared on logout or tree switch.

The pane also refetches whenever [live sync](Architecture#live-sync)
reports *any* tree change, not only a change to its own (view, handle).
Live sync's normal path only bumps a `ViewStore`'s revision for a change
matching that store's own table/handle, which is precise for list views
but not enough here: an edit made to some *other* record embedded in this
one's resolved refs (a Note's text, an Event's date pulled in via
`extend=all`/backlinks) wouldn't otherwise trigger a refetch, so it would
stay stale until the pane was remounted. Refetching on every tree change
trades a little extra polling traffic for correctness, rather than
re-deriving which handles are embedded — that shape varies by object type
(see [Data Model and Editing](Data-Model-and-Editing)).
