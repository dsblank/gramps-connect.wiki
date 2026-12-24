<!-- wiki-i18n:available-in:start -->
🌐 *Also available in: [Deutsch](Deploying.de) · [Español](Deploying.es) · [Français](Deploying.fr) · [Nederlands](Deploying.nl) · [简体中文](Deploying.zh_CN)*
<!-- wiki-i18n:available-in:end -->

# Deploying

`deploy/` is the real multi-user shape of Gramps Connect: a containerized
[`app/`](Architecture) frontend + `gramps-web-api` backend, backed by real
Postgres (via the `SharedPostgreSQL` addon), fronted by Caddy for TLS,
meant to actually be hosted somewhere — real secrets, a real
domain/certificate, and multiple users each with their own login. It's
also the only way to see live collaboration in action; the
[standalone desktop build](Installing) is single-user by design, so
there's no one else's edits to watch appear.

The backend is the official, unmodified `dmstraub/gramps-webapi` image —
the same one `gramps-project/gramps-web-api`'s own CI publishes on every
release, and the one `gramps-project/gramps-web` itself builds on — not a
from-source build this repo maintains. That keeps this deployment a plain,
standard `gramps-web-api` instance any compatible client can talk to, not
just Gramps Connect's own frontend. `SharedPostgreSQL`/PostgreSQL/
FilterRules/JSON addons, multi-tree support, and compiled translations all
come from that image already; the only thing `deploy/Dockerfile` adds is
`app/`'s frontend, layered on top as static files. The trade-off: that
upstream image is ~1.9GB (opencv, AI chat clients, OCR and its language
packs, ffmpeg), with those extras installed unconditionally, since there's
no official slim variant to pull instead. For a much smaller setup, see
[One container for a small server](#one-container-for-a-small-server-tiny-host).

Frontend and backend share one container/origin by default (`gramps_webapi`
serves the built SPA via `STATIC_PATH` and handles `/api/*` in the same
process), so Gramps Connect itself needs no CORS configuration — that's
only relevant for a *different*, separately-hosted frontend calling in (set
`GRAMPSWEB_CORS_ORIGINS` in `deploy/.env` for that case).

**Services**: `caddy` (TLS termination, the only published entrypoint),
`app` (gunicorn, serves the frontend + `/api/*`), `worker` (Celery, runs
import/media/search-reindex jobs), `postgres` (tree data via
SharedPostgreSQL), `redis` (Celery broker).

## Running it locally

```sh
cp deploy/.env.example deploy/.env    # then edit it -- see the file's comments
docker compose -f deploy/docker-compose.yml --env-file deploy/.env up -d --build
```

Then visit `https://localhost` (Caddy issues itself a local, self-signed
certificate automatically — accept the browser warning).

## Running it on a real host

Build once on GitHub's runners instead of on the host
(`gh workflow run build-docker.yml`, or trigger it from the Actions tab),
which pushes `ghcr.io/<owner>/gramps-connect:latest`, then on the host:

```sh
cp deploy/.env.example deploy/.env    # real secrets/domain this time
docker compose -f deploy/docker-compose.yml --env-file deploy/.env pull
docker compose -f deploy/docker-compose.yml --env-file deploy/.env up -d
```

Point a domain at the host and edit `deploy/Caddyfile` (see [TLS](#tls)
below) to get a real certificate instead of the self-signed one.

## One container for a small server (tiny-host)

`deploy/Dockerfile.tiny-host` packs all of Gramps Connect into a single
container with a single volume: no Postgres, Redis or Caddy. It's meant
for a small server, a NAS or a home-server app store, for one family's
trees. Trees are stored as SQLite files, as in the desktop app. Imports,
exports and reports still run in the background with a progress bar, on
a worker inside the same container.

For very large trees or many simultaneous users, the full five-service
stack above is the better choice.

### What it needs

- **Memory:** 768 MB at least, 1 GB recommended. With two 7,000-person
  trees it uses about 400 MB idle and up to about 700 MB while an import
  runs. With 512 MB, importing a 7,000-person GEDCOM file fails.
- **Processor:** one core is enough. Jobs ran only 5–10% slower on one
  core than on two.
- **Disk:** about 650 MB for the image, plus your data. Two 7,000-person
  trees with their search index took 320 MB, before any photos.

### Starting it

```sh
cd deploy
docker compose -f docker-compose.tiny-host.yml up -d
```

That downloads the ready-made image, `ghcr.io/dsblank/gramps-connect:tiny-host`,
which runs on ordinary PCs and servers (x86_64) and on 64-bit ARM, such as
a Raspberry Pi 4 or 5 running a 64-bit system. Without Compose, the same
thing is:

```sh
docker run -d --name gramps-connect --restart unless-stopped \
  -p 5000:5000 -v gramps-connect-data:/data \
  ghcr.io/dsblank/gramps-connect:tiny-host
```

Then open `http://<server>:5000` right away: the first visit asks you to
create the administrator account (see [The first account](#the-first-account)),
and the Home page then offers to create your first tree. The container
serves plain HTTP: before opening it to the internet,
put an HTTPS proxy in front of it (app stores and NAS systems usually
provide one). `PUBLIC_URL`, `PUID`/`PGID` and the email settings are
listed in `deploy/docker-compose.tiny-host.yml`.

### Where your data lives

Everything (trees, user accounts, media files, the search index, the
background-job queue) is in the volume mounted at `/data`. Back it up by
stopping the container and copying the volume.

Keep `/data` on a disk in the same machine. SQLite can't lock its files
reliably on a network share (NFS or SMB), which can damage a tree.

### Moving a tree out

Each tree is a folder under `/data/trees`. Trees are kept in SQLite's
WAL mode, so that pages keep loading while an import writes. While the
container runs, recent changes can sit in a separate `sqlite.db-wal`
file next to the tree, so stop the container before copying a tree
folder, for example to open it in Gramps on your own computer. Gramps
opens WAL trees normally. Don't keep such a tree in a cloud-synced
folder; switch it back with `PRAGMA journal_mode=DELETE` first, or export
it to a `.gramps` file instead.

### Updating

Pull the new image and start the container again:

```sh
docker compose -f docker-compose.tiny-host.yml pull
docker compose -f docker-compose.tiny-host.yml up -d
```

`tiny-host` is always the latest build. To stay on one version, use its
own tag instead, such as `tiny-host-1.17.0`. Updating the user database
happens automatically on start. Jobs that were waiting in
the queue are kept and run once it's back.

#### Updating without Compose

If you started it with `docker run`, remove the old container and create a
new one from the new image:

```sh
docker pull ghcr.io/dsblank/gramps-connect:tiny-host
docker stop gramps-connect
docker rm gramps-connect
docker run -d --name gramps-connect --restart unless-stopped \
  -p 5000:5000 -v gramps-connect-data:/data \
  ghcr.io/dsblank/gramps-connect:tiny-host
```

If you added options of your own, such as another port, use the same ones
again. Removing the container doesn't touch your trees, accounts or
photos: they're in the `gramps-connect-data` volume, which is kept.

`docker run` always creates a new container. If it says the name
`/gramps-connect` "is already in use", you already have one, perhaps from
an earlier try. Start it with `docker start gramps-connect`, or replace it
with the commands above.

### Limits

Background jobs run one at a time, so a long report makes the next import
wait. `CELERY_CONCURRENCY=2` lets two run at once, for about 250 MB more
memory.

If a job runs out of memory, it shows as running for about five minutes
and then as failed. The tree is left as it was before the job started.

This image runs Gramps 6.0.8 with one small change: the SQLite settings
proposed for Gramps 6.1 in
[gramps-project/gramps#2613](https://github.com/gramps-project/gramps/pull/2613),
which let it turn on WAL for every tree. Without those settings it
behaves like stock Gramps.

### On Umbrel

[Umbrel](https://umbrel.com) is a home-server system with an app store,
run on a spare PC, a Raspberry Pi 4 or 5, or Umbrel's own hardware.
Gramps Connect isn't in Umbrel's own App Store yet, but you can install
it from its own small store, which runs the tiny-host image above:

1. In umbrelOS, open the **App Store**, open its **⋯** menu and choose
   **Community App Stores**.
2. Paste `https://github.com/dsblank/gramps-connect-umbrel` and click
   **Add**.
3. Open **Gramps Connect** from the new store and click **Install**.

The first time you open it, create the administrator account, then your
first tree, as described in [The first account](#the-first-account).
When a new version comes out, Umbrel offers an **Update** button.

By default Umbrel asks for its own password before it shows any app, so
only people who can sign in to your Umbrel can reach Gramps Connect. To
let relatives in with just their Gramps Connect account, turn off
**Require Umbrel login** in the app's settings in umbrelOS. They also
need to be able to reach your Umbrel: it's on your home network unless
you set up remote access, for example with Tailscale.

Umbrel opens apps over plain `http://`, which some browser features
normally require HTTPS for. Gramps Connect works around that, so
everything works there, including copying text and installing Gramplets
from the Gramplet Store.

### On YunoHost

[YunoHost](https://yunohost.org) is a Debian-based system for running
your own server, with a web admin page, user accounts, HTTPS
certificates and backups built in. Gramps Connect isn't in YunoHost's
app catalog yet, but you can install it from its package on GitHub,
which runs the tiny-host image above in Docker:

1. Give it a domain or subdomain of its own, such as
   `family.example.com`. Gramps Connect can't be installed under a path
   such as `example.com/gramps`. In the admin page, open **Domains** and
   add it if it isn't there yet.
2. Open **Applications → Install**, scroll to the bottom, paste
   `https://github.com/dsblank/gramps_connect_ynh` into the box for
   installing a custom app, and confirm the warning that it isn't from
   the catalog.
3. Choose the domain, and leave the app open to **Visitors** so that
   relatives can reach it. They sign in with their own Gramps Connect
   accounts, not YunoHost ones.

From a terminal, the same install is
`sudo yunohost app install https://github.com/dsblank/gramps_connect_ynh`.

Open the app's address right away and create the administrator account,
then your first tree, as described in [The first account](#the-first-account).
Until you do, whoever opens the page first can take that role.

The server needs about 1 GB of free memory. If Docker isn't installed,
the package installs it, and removing the app removes it again; a Docker
you already had is used and left alone.

YunoHost's own backups include all of Gramps Connect's trees, accounts
and photos, and restoring one brings them back as they were. To update
to a newer package, run
`sudo yunohost app upgrade gramps_connect -u https://github.com/dsblank/gramps_connect_ynh`.

Password resets and invitations by email go out through YunoHost's own
mail server, from an address like `gramps_connect@family.example.com`,
with nothing to set up.

## Example: hosting on a DigitalOcean droplet

A walkthrough from an empty account to a live site on a small cloud
server (DigitalOcean calls these "droplets"). Any VPS provider works the
same way once you have a Linux server with Docker on it.

### 1. Create the droplet

In the DigitalOcean console, **Create → Droplets**:

- **Image**: *Marketplace* → **Docker on Ubuntu** (Docker preinstalled).
- **Size**: Basic, **1 vCPU / 2 GB RAM** (`s-1vcpu-2gb`) is the smallest
  that works well. The backend image is large (~4 GB, see above), so don't
  go smaller.
- **Region**: whichever is closest to your users.
- **Authentication**: an SSH key (safer than a password).

Then **Networking → Firewalls → Create Firewall**: allow inbound **22,
80, and 443** only, and apply it to the droplet.

### 2. Add swap

2 GB of RAM is tight during imports and startup, so add a 2 GB swap file
(SSH in as `root`):

```sh
fallocate -l 2G /swapfile && chmod 600 /swapfile && mkswap /swapfile && swapon /swapfile
echo '/swapfile none swap sw 0 0' >> /etc/fstab
```

### 3. Point a domain at it

Optional but recommended, since it's what gets you a real HTTPS
certificate. A free [DuckDNS](https://www.duckdns.org/) name works, as
does an `A` record on a domain you own. Either way, point it at the
droplet's public IP.

### 4. Install and start Gramps Connect

```sh
git clone https://github.com/dsblank/gramps-connect /opt/gramps-connect
cd /opt/gramps-connect/deploy
cp .env.example .env
# edit .env: PUBLIC_URL=https://your.domain and the email settings
# (see below)
docker compose pull
docker compose up -d
```

This pulls the prebuilt, public `ghcr.io/dsblank/gramps-connect:latest`
image, so nothing is built on the droplet itself.

### 5. Turn on HTTPS

Edit `deploy/Caddyfile` as described under [TLS](#tls): replace the
`:443 { tls internal ... }` block with a `your.domain { ... }` block holding
`import ratelimit.caddy` and `reverse_proxy app:5000` (one per line),
and delete the `:80` block, then `docker compose up -d` again. Caddy
requests and renews a Let's Encrypt certificate on its own.

### 6. Create your account and the first tree

Open `https://your.domain` and create the administrator account (see
[The first account](#the-first-account)), then create a tree from the
Home page (see [First-time setup](#first-time-setup)). Do this right
away: until the account exists, whoever opens the site first can create
it.

### Email (password resets, invitations)

- New DigitalOcean accounts **block outbound SMTP**. Use a relay on port
  587 (e.g. [Brevo](https://www.brevo.com/), SendGrid, Mailgun) and, if
  mail still doesn't go out, open a DigitalOcean support ticket (category
  *Networking*) to have the block lifted.
- `GRAMPSWEB_EMAIL_USE_STARTTLS` must be lowercase `true`. `True` is
  silently read as a string and the connection fails.
- Brevo's SMTP login is a generated address (like `xxxx@smtp-brevo.com`),
  not the email address you signed up with.

### Updating later

See [Updating a hosted server](#updating-a-hosted-server) below.

## Updating a hosted server

These steps apply to any host running the `deploy/` stack, a droplet or
otherwise. Commands assume the repo is cloned at `/opt/gramps-connect`
and that you're in its `deploy/` directory.

### 1. Back up

```sh
cd /opt/gramps-connect/deploy
# Tree data (Postgres)
docker compose exec -T postgres sh -c 'pg_dumpall -U "$POSTGRES_USER"' > backup-$(date +%F).sql
# User accounts (sqlite) and media files
docker compose cp app:/app/users  ./backup-users-$(date +%F)
docker compose cp app:/app/media  ./backup-media-$(date +%F)
```

Updates can run database migrations on startup that don't run backwards,
so a backup is the only way to fully undo one.

### 2. Make sure the new image is built

The server pulls `ghcr.io/dsblank/gramps-connect:latest`, which only
changes when the `build-docker.yml` workflow runs. Right after a release
is tagged, check that the Docker build has finished (the repo's
**Actions** tab) before updating, or you'll pull the previous version.

### 3. Update

```sh
cd /opt/gramps-connect && git pull       # updated deploy/ config
cd deploy
docker compose pull app caddy            # the new images
docker compose up -d                     # recreate what changed
docker compose restart caddy             # only if deploy/ratelimit.caddy changed
```

Usually only `app` and `worker` are recreated (`caddy` too when its image
changed). `postgres` and `redis` keep running, and all data stays in
Docker volumes.

`app` migrates the user database as it starts, and `worker` waits until
`app` is up and answering ("healthy") before it starts. That way no
background task runs against the old database layout while an update is
migrating it. `up -d` can sit on "Waiting" for a minute or so while that
happens. Caddy doesn't notice edits to its config files on its
own, hence the restart. Never add `-v` to
`docker compose down` unless you mean to delete everything (see
[Notes](#notes)).

**If `git pull` refuses** because of local changes: a real-domain host
has an edited `deploy/Caddyfile` (see [TLS](#tls)) that is never
committed, so an update that changes the repo's copy conflicts with it.
Keep your edits with:

```sh
git stash && git pull && git stash pop    # then fix any conflict in deploy/Caddyfile
```

`deploy/.env` is gitignored, so it's never affected.

### 4. Check for new settings

```sh
diff .env.example .env
```

Copy any newly added settings from `.env.example` into `.env`, then run
`docker compose up -d` again if you changed anything.

### 5. Verify

```sh
docker compose ps                  # app "Up ... (healthy)", worker recently created
docker compose logs --tail 50 app  # gunicorn "Booting worker" lines, no tracebacks
```

Then load the site and log in. One `Gtk-CRITICAL ...
gtk_icon_theme_get_for_screen` line per gunicorn worker is normal and
harmless: the server has GTK installed but no display.

### Rolling back

Every image is also tagged with the commit it was built from,
`ghcr.io/dsblank/gramps-connect:<commit-sha>` (see the repo's
**Packages** page for the list). To go back, change the `image:` line
under `x-app-image` at the top of `deploy/docker-compose.yml` to that
tag, then:

```sh
docker compose up -d
```

If the newer version migrated the database, also restore the backup from
step 1.

### Running your own fork

A fork publishes its own image. Run `build-docker.yml` in your fork
(pushes `ghcr.io/<your-user>/gramps-connect`) and set the `image:` line
above to it, or build on the server with `docker compose up -d --build`.
Building on the server needs more disk and memory than the 2 GB droplet
above, since the base image alone is around 4 GB.

## Docker commands

All commands below assume you're in the repo root. `docker compose` is the
plugin form; if your Docker install only has the standalone binary, use
`docker-compose` instead (same flags either way).

```sh
# Status of all five services
docker compose -f deploy/docker-compose.yml ps

# Logs (add -f to follow, --tail=100 to limit)
docker compose -f deploy/docker-compose.yml logs app
docker compose -f deploy/docker-compose.yml logs worker

# Restart one service (e.g. after an env change in deploy/.env)
docker compose -f deploy/docker-compose.yml up -d
# ^ recreates any service whose config (image, env, volumes) changed;
#   add --build first if you edited deploy/Dockerfile or app/backend source.

# Stop everything, keep data (volumes survive)
docker compose -f deploy/docker-compose.yml down

# Stop and delete all data (careful -- drops Postgres, media, users, etc.)
docker compose -f deploy/docker-compose.yml down -v

# Shell into a running container
docker compose -f deploy/docker-compose.yml exec app sh
```

### The first account

There's no built-in login. On a new server, the first person to open the
site sees **Create the administrator account** instead of the sign-in
form: username, name, email and password. That account becomes the site
administrator and is signed in right away. Once any account exists, the
page only offers sign-in.

Because whoever opens the site first gets that account, open it yourself
right after the first start, before you tell anyone the address. To have
the account created at startup instead (for scripted installs), set both
`GRAMPSWEB_ADMIN_USER` and `GRAMPSWEB_ADMIN_PASSWORD` in `deploy/.env`
before the first boot.

## First-time setup

On first boot (first time the `app-users`/`app-db` volumes are empty), the
entrypoint:

- generates and persists a Flask secret key if `GRAMPSWEB_SECRET_KEY` was
  left blank
- runs user-database migrations (on every start, not just the first:
  that's how an update's migrations run)
- creates a **site admin** (role 5, not in any tree) only if
  `GRAMPSWEB_ADMIN_USER` and `GRAMPSWEB_ADMIN_PASSWORD` are both set;
  otherwise the first visitor creates it, as described above

A site admin starts without a tree. Their Home page says so, with a
**Create a family tree…** button that opens **Family Trees → Manage
Family Trees…**: click **New…**, name the tree, **Create**, then **Select
Family Tree** to open it. From there, **Family Trees → Import** loads a
GEDCOM or Gramps file, and **Administration** invites other people.

`role` values, for anyone scripting the API (`gramps_webapi.auth.const`):

| Role        | Value | Notes                                       |
|-------------|-------|----------------------------------------------|
| ADMIN       | 5     | Site admin; only role allowed to be treeless  |
| OWNER       | 4     | Full control of their tree                    |
| EDITOR      | 3     | Can edit tree data                            |
| CONTRIBUTOR | 2     | Can add data                                  |
| MEMBER      | 1     | Read access                                   |
| GUEST       | 0     | Minimal read access                           |

## Importing data (e.g. `example.gramps`, with media)

```sh
TOKEN=$(curl -sk -X POST https://localhost/api/token/ \
  -H 'Content-Type: application/json' \
  -d '{"username":"<owner>","password":"<password>"}' \
  | python3 -c "import sys,json;print(json.load(sys.stdin)['access_token'])")

# 1. Import the .gramps XML file. IMPORTANT: this endpoint reads the raw
#    request body and writes it straight to disk -- it does NOT parse
#    multipart/form-data, so use --data-binary, not curl's -F/--form (a
#    multipart upload silently corrupts the file with boundary/header
#    bytes, and Gramps' importer then fails with a generic, unhelpful
#    "Import failed" and no further detail).
curl -sk -X POST https://localhost/api/importers/gramps/file \
  -H "Authorization: Bearer $TOKEN" --data-binary @example.gramps

# Response is a task handle (import runs on the `worker` service via
# Celery) -- poll it until "state":"SUCCESS" (or "FAILURE"):
curl -sk https://localhost/api/tasks/<task_id> -H "Authorization: Bearer $TOKEN"

# 2. Media: zip up the referenced media files (any subset/superset is fine
#    -- files are matched by checksum, unreferenced ones are ignored) and
#    upload the archive, again as a raw body:
curl -sk -X POST https://localhost/api/media/archive/upload/zip \
  -H "Authorization: Bearer $TOKEN" --data-binary @media.zip

# 3. Verify: object counts for the logged-in user's tree.
curl -sk https://localhost/api/metadata/ -H "Authorization: Bearer $TOKEN" \
  | python3 -m json.tool
```

**Known gotcha**: with `GRAMPSWEB_MEDIA_PREFIX_TREE=True` (set by default in
this compose file), media is stored under `MEDIA_BASE_DIR/<tree_id>/`, but
nothing creates that per-tree subdirectory automatically — neither
`POST /api/trees/` nor the media-archive-upload task. Uploading media for a
tree fails with `Directory /app/media/<tree_id> does not exist` until it's
created once:

```sh
docker compose -f deploy/docker-compose.yml exec app mkdir -p /app/media/<tree_id>
```

**Large media uploads timing out**: both the single-file (`POST
/api/media/`) and ZIP-archive (`POST /api/media/archive/upload/zip`)
upload endpoints read the request body synchronously inside `app`'s
gunicorn worker before handing off to Celery, so a large file or a slow
connection can outlast gunicorn's per-request timeout — the browser then
sees a bare `Internal Server Error` with no JSON body (from gunicorn/Caddy,
not from Gramps). `deploy/docker-compose.yml` sets `GUNICORN_TIMEOUT` to
600s by default; raise it further via `GUNICORN_TIMEOUT` in `deploy/.env`
(see that file's comments) if uploads still fail.

## TLS

`caddy` is the only service with published ports (80/443) and terminates
TLS in front of `app`. With no domain configured, it generates and
persists its own local CA and issues a self-signed certificate from it
automatically (`deploy/Caddyfile`'s `tls internal`) — browsers will show a
trust warning the first time; accept it to proceed (or add the generated
CA to your system/browser trust store if you want the warning gone without
a real domain). Port 80 redirects to 443.

**Once a real domain points at this server**, edit `deploy/Caddyfile`:
replace the `:443 { tls internal ... }` block with
an `example.com { ... }` block holding two lines,
`import ratelimit.caddy` and `reverse_proxy app:5000`, and delete the `:80` block —
Caddy handles ACME issuance, renewal, and the port-80 redirect
automatically for a real domain, no `tls` directive needed. Also update
`PUBLIC_URL` in `deploy/.env` to the real `https://` domain, then
`docker compose -f deploy/docker-compose.yml up -d` to pick up both
changes.

## Rate limiting

`caddy` limits how many `/api/*` requests any one client IP can make
(`deploy/ratelimit.caddy`), so a single misbehaving browser tab, script,
or user can't saturate the server and stall everyone else. Requests over
the limit get `429 Too Many Requests` with a `Retry-After` header; static
frontend files are never limited. Gramps Connect itself waits
and retries a 429 automatically (and keeps at most 6 API requests in
flight at once), so a user who hits a limit sees things slow down rather
than errors.

| Zone | Applies to | Limit per IP |
|---|---|---|
| `api_burst` / `api_sustained` | `/api/*` except images | 100 per 10s / 600 per 2 min |
| `images_burst` / `images_sustained` | media thumbnails, crops, zoom tiles | 400 per 10s / 2000 per 2 min |

Normal use stays well under these. To change them, edit
`deploy/ratelimit.caddy`, then `docker compose restart caddy`.

**Behind another proxy or CDN** (Cloudflare, a cloud load balancer,
Traefik in front of Caddy, ...), every request reaches Caddy from the
proxy's own addresses, so all users would share one limit and the site
would throttle almost at once. Tell Caddy to trust that proxy by adding
`servers { trusted_proxies static <its address ranges> }` to the global
options block at the top of `deploy/Caddyfile` (there's a commented
example there); the limits then apply per real client, read from
`X-Forwarded-For`. Don't set it when Caddy faces the internet directly:
clients could then fake that header to get around the limits.

The stock Caddy image doesn't include rate limiting, so `caddy` runs
`ghcr.io/<owner>/gramps-connect-caddy`, built from
`deploy/Dockerfile.caddy` by the same `build-docker.yml` workflow as the
app image. If you replace `deploy/Caddyfile` with your own (a real
domain, see [TLS](#tls)), keep the `import ratelimit.caddy` line inside
each site block, or the limits silently stop applying.

## Running gramps-web alongside Gramps Connect

Not wired up by default (no `grampsweb` service in `docker-compose.yml`),
but worth knowing: since the backend is a plain, unmodified
`gramps-web-api` instance, `gramps-project/gramps-web` (the other official
Gramps frontend) can run against this same backend too — same data, same
trees/users, just a different UI on a different port.

`gramps-web` publishes `ghcr.io/gramps-project/grampsjs:latest` for
exactly this: nginx serving its static build only, no backend baked in.
Its nginx config reverse-proxies `/api` to an `API_HOST` env var at
container startup, so from the browser's perspective it's same-origin — no
`GRAMPSWEB_CORS_ORIGINS` needed for this path specifically (that setting
is for a gramps-web instance hosted somewhere else entirely, calling in
cross-origin instead of through this proxy).

To add it, a `docker-compose.yml` service along these lines:

```yaml
grampsweb:
  image: ghcr.io/gramps-project/grampsjs:latest
  environment:
    API_HOST: http://app:5000
    # Docker's embedded DNS resolver -- default.conf.template's `resolver`
    # directive requires this to be set explicitly.
    NAME_SERVER: 127.0.0.11
  depends_on:
    - app
  restart: unless-stopped
```

published on its own port (either directly, e.g. `ports: ["8081:80"]`, or
fronted by Caddy with a second `:8443 { reverse_proxy grampsweb:80 }`-style
block in `deploy/Caddyfile` for TLS to match the `app` service).

## Notes

- Data persists in named Docker volumes (`app-db`, `app-media`,
  `app-indexdir`, `app-users`, `app-secret`, `app-cache`, `app-tmp`,
  `postgres-data`, `caddy-data`, `caddy-config`). `docker compose down`
  (without `-v`) keeps them; `docker compose down -v` deletes everything
  (including the generated CA — that's a new browser trust warning next
  boot, not just data loss).
- `redis` (Celery broker/result backend) is required for background tasks
  (search indexing, large import/export jobs) — not optional. So is the
  `worker` service: import, media-archive-upload, and search reindexing
  all dispatch through Celery once `GRAMPSWEB_CELERY_CONFIG__*` is set, and
  sit forever as an unfulfilled task without something consuming the
  queue. `app-cache` (`/app/cache`) must be a volume shared between `app`
  and `worker` for the same reason: the app container's request handler
  writes the uploaded file there, then the worker container's Celery task
  reads it back.
- The `worker` service runs with `--pool=solo` (no forking), out of
  caution around Celery's default prefork pool forking a process that has
  already touched real PyGObject/GTK state (Gramps' `gi.repository.GLib`
  import). A single worker instance doesn't need the concurrency
  `--pool=solo` gives up, but this is worth revisiting if worker
  throughput ever becomes a bottleneck.
- `app/`'s browser-side local cache (sql.js, OPFS) is keyed by a fixed
  filename per view, not by backend URL or tree ID — see
  [Architecture](Architecture#local-first-cache) for the gotcha this
  causes and how to clear it.
- `.github/workflows/build-docker.yml` (manual trigger — `gh workflow run
  build-docker.yml`, or the Actions tab) builds `deploy/Dockerfile` and
  pushes `ghcr.io/<owner>/gramps-connect:latest`.
  `docker compose -f deploy/docker-compose.yml --env-file deploy/.env pull`
  grabs that instead of building locally; `up -d --build` remains there
  for local iteration on the Dockerfile itself.
