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
refresh token, and username. `logout()` explicitly clears all three, and
`sessionStorage` itself doesn't survive a closed tab — so a fresh login
always starts clean, and nothing here leaks between users.

**`localStorage`** holds UI preferences, and — unlike the auth tokens —
**none of it is cleared on logout**:

| Key | Scope | File |
|---|---|---|
| `gramps-connect_home_person` | per-tree (keyed by `getTreeId()`) | `app/src/store/homePersonPreference.ts` |
| `gramps-connect_column_widths` | global | `app/src/store/columnWidths.ts` |
| `gramps-connect_tree_manual_expand` | global | `app/src/store/treeExpandPreference.ts` |
| `gramps-connect_aside_widths` | global | `app/src/App.tsx` |
| `gramps-connect:map-viewport` | global | `app/src/components/visuals/MapCanvas.tsx` |
| `gramps-connect_browser_notifications_enabled` | global | `app/src/store/browserNotifications.ts` |

None of these are namespaced by user, and only `home_person` is namespaced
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
