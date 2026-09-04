# FAQ

## How does gramps-connect-desktop differ from the server-based deployment?

gramps-connect-desktop is the standalone build (see [Installing](Installing)).
One file bundles [`app/`](Architecture)'s frontend and `gramps-web-api`'s
backend together with SQLite, runs entirely on your own machine, and only
listens on `127.0.0.1` — nothing about it is reachable over a network, and
it always has exactly one hardcoded user (`admin`/`admin`). It's for trying
Gramps Connect on your own machine, not for sharing a tree with anyone
else.

[`deploy/`](Deploying) is the real multi-user shape: a containerized
`app/` + `gramps-web-api` backed by real Postgres, fronted by Caddy for
TLS, meant to actually be hosted somewhere — real secrets, a real
domain/certificate, and multiple users each with their own login. It's
also the only way to see live collaboration in action — the standalone
build is single-user by design, so there's no one else's edits to watch
appear.

## How does gramps-connect-desktop compare to Gramps Desktop?

Closer than "server-based deployment" above might suggest — both are
single-user, local-only apps built on the same underlying Gramps database.
Today, Desktop is far ahead on functionality: decades of native tools,
gramplets, and reports that `gramps-web-api`'s REST layer doesn't (yet)
cover, so this isn't a drop-in replacement. But a faster, browser-based UI
over the same data is a real candidate to eventually rival Desktop for
day-to-day use.

## Will my data or anything I do in gramps-connect-desktop get sent anywhere?

No. It only listens on `127.0.0.1`, telemetry is disabled, and everything
it stores lives in `~/.gramps-connect-desktop` on your own machine. The one
opt-in exception is outbound e-mail (password reset, etc.) — see
[Installing#configuration](Installing#configuration) — which is off unless
you deliberately set it up.

## Can I import my real family tree into gramps-connect-desktop?

Yes — Family Trees → Import... takes a Gramps XML (`.gramps`) or GEDCOM
(`.ged`) file, same as the real deployment. Just don't treat it as your
only copy — keep a backup regardless, the way you should for any tool
still under active development.

## Does upgrading gramps-connect-desktop wipe my data?

No — `~/.gramps-connect-desktop` is separate from the app binary, so
installing a newer version reuses whatever's already there. Delete that
folder yourself if you want a clean slate.

## Can gramps-web (the other Gramps web frontend) run against the same backend?

Yes, for the server deployment. The backend in [Deploying](Deploying) is a
plain, unmodified `gramps-web-api` instance, so `gramps-project/gramps-web`
can point at it too — same data, same trees/users, just a different UI on
a different port. See [Deploying#running-gramps-web-alongside-gramps-connect](Deploying#running-gramps-web-alongside-gramps-connect)
for how to wire that up.

## What genealogy file formats does Gramps Connect support?

Gramps XML (`.gramps`) and GEDCOM (`.ged`) — the same formats Gramps
Desktop and gramps-web use, so a tree can move freely between all three.

## Where do I ask questions or report a problem?

Discussion happens on the
[Gramps Discourse forum](https://gramps.discourse.group/); issues and pull
requests against the [gramps-connect repo](https://github.com/dsblank/gramps-connect)
are welcome. See [Development](Development#contributing).
