<!-- wiki-i18n:available-in:start -->
🌐 *Also available in: [Deutsch](Installing.de) · [Español](Installing.es) · [Français](Installing.fr) · [Nederlands](Installing.nl) · [简体中文](Installing.zh_CN)*
<!-- wiki-i18n:available-in:end -->

# Installing (gramps-connect-desktop)

**gramps-connect-desktop** is the standalone build of Gramps Connect: one
downloadable app that bundles the [`app/`](Architecture) frontend and
`gramps-web-api`'s backend together with SQLite, and runs entirely on your
own machine. It's the easiest way to try Gramps Connect today, and a real
alternative to Gramps Desktop for day-to-day work on your own tree — not a
limited preview of anything else.

It's single-user by design: by default it only listens on `127.0.0.1`, so
nothing about it is reachable over a network (see
[Configuration](#choosing-the-port-or-reaching-it-from-another-computer)
to change that). The first time it starts, it asks you to create your
own account (see [Your account](#your-account)). If you want a whole family logged into
one shared tree, or to see the live-collaboration features in action, see
[Deploying](Deploying) instead — the standalone build has no one else's
edits to watch appear.

If someone else hosts your family's tree, you don't need to install
anything; you can still
[install the site as an app](#installing-a-family-tree-site-as-an-app)
from your browser.

Every current download lives on the
**[latest release](https://github.com/dsblank/gramps-connect/releases/latest)**.
All of them start with an empty tree called "Family Tree" (see
[Getting started](#getting-started) below for the ways to fill it).

First run creates a small data directory in your home folder
(`.gramps-connect-desktop`) holding that tree; later runs reuse it. Delete
that folder to reset back to a blank slate. These are unsigned, x86_64-only
builds, hence the OS warnings described below — not a sign anything is
wrong.

## Windows

1. Download `gramps-connect-desktop-windows.zip` from the
   [latest release](https://github.com/dsblank/gramps-connect/releases/latest)
   and unzip it (right-click → Extract All).
2. Open the extracted folder and double-click `gramps-connect-desktop.exe`.
3. Windows will likely show a **SmartScreen** warning ("Windows protected
   your PC") because this isn't a signed executable. Click **More info**,
   then **Run anyway**.
4. A window opens automatically, running the app. The first time, create
   your account; after that, sign in with it.

## macOS (Apple Silicon)

For M1/M2/M3/M4 Macs.

1. Download `gramps-connect-desktop-macos-arm64.zip` from the
   [latest release](https://github.com/dsblank/gramps-connect/releases/latest)
   and unzip it (double-click, or right-click → Open, depending on your
   Mac's settings) to get `gramps-connect-desktop.app`.
2. Double-click `gramps-connect-desktop.app`. This build is signed with a
   Developer ID and notarized by Apple, so it should open normally with no
   Gatekeeper warning at all. If you see one anyway, see Troubleshooting
   below.
3. A window opens automatically, running the app. The first time, create
   your account; after that, sign in with it.

## macOS (Intel)

For older Intel-based Macs (pre-Apple Silicon). Same steps as Apple Silicon
above, but download `gramps-connect-desktop-macos-intel.zip` instead.

## Linux (.deb — Debian, Ubuntu, and derivatives)

Needs a Linux release from about 2019 or later: Ubuntu 20.04, Debian 10,
Linux Mint 20, or newer (more exactly, glibc 2.28 or newer, which you can
check with `ldd --version`). Older releases such as Ubuntu 18.04 can't run
it. apt will refuse to install it there (see Troubleshooting).

1. Download the `.deb` file (`gramps-connect-desktop_*_amd64.deb`) from the
   [latest release](https://github.com/dsblank/gramps-connect/releases/latest).
2. Install it: `sudo apt install ./gramps-connect-desktop_*_amd64.deb`
   (installing from a local file rather than a repo, so apt will likely
   warn that the package isn't signed — expected, see Troubleshooting).
3. Run `gramps-connect-desktop` from a terminal, or find "Gramps Connect
   Desktop" in your applications menu.
4. It opens in a tab of your **default web browser**. On Linux it always
   does: there's no separate app window, because the window Linux could
   offer has fallen behind current browsers and broke parts of the app.
   The first time, create your account; after that, sign in with it.
5. To uninstall: `sudo apt remove gramps-connect-desktop`.

## Linux (.rpm — Fedora, RHEL, AlmaLinux, and derivatives)

Needs Fedora 29, RHEL/AlmaLinux/Rocky 8, or newer
(glibc 2.28 or newer; check with `ldd --version`).

1. Download the `.rpm` file (`gramps-connect-desktop-*.x86_64.rpm`) from the
   [latest release](https://github.com/dsblank/gramps-connect/releases/latest).
2. Install it: `sudo dnf install ./gramps-connect-desktop-*.x86_64.rpm` (on a
   system without `dnf`, `sudo rpm -i gramps-connect-desktop-*.x86_64.rpm`
   works too, just without automatic dependency resolution). As with the
   `.deb` above, installing from a local file means dnf/rpm will likely
   warn that the package isn't signed — expected.
3. Run `gramps-connect-desktop` from a terminal, or find "Gramps Connect
   Desktop" in your applications menu.
4. It opens in a tab of your **default web browser**, the same as the
   `.deb` above. The first time, create your account.
5. To uninstall: `sudo dnf remove gramps-connect-desktop`.

## Installing a family tree site as an app

You don't need any download to use a tree someone else hosts: it's a web
site. But in Chrome or Edge you can install it as an app on your computer
or phone, with its own icon and its own window, so it feels like a
program instead of one more browser tab.

### In Chrome or Edge

Open the site and look at the right-hand end of the address bar for the
install icon (a small screen with a down arrow). Click it, check the
name and address in the box that appears, and choose **Install**. If
the icon isn't there yet, click around the site for half a minute
first, or use the browser's menu: **Cast, save, and share → Install
page as app** in Chrome, **Apps → Install this site as an app** in Edge.

The app opens on the site's front page, signed in as you were in the
browser. To remove it, open its window's menu and choose **Uninstall**.

### On iPhone, iPad, and Mac Safari

Use the Share button and choose **Add to Home Screen** (iPhone and
iPad) or **Add to Dock** (Mac).

### When there's no install option

The site has to be reached over `https://` (or be on your own computer
at `localhost`). A tree served over plain `http://` on a home network
can still be used in a tab, but browsers won't offer to install it.
Firefox on a computer doesn't install sites as apps.

## Your account

There's no built-in login. The first time the app starts, it asks you
to make up a username and password, and optionally your name. It doesn't
ask for an email address: nothing on your own computer sends mail. That
account is the site administrator of the desktop's tree, and you're
signed in straight away. After that, the app shows the normal sign-in
form.

## Getting started

While a tree has no people in it, the Home page starts with a
**Get started** card offering the ways to begin:

- **Use my family tree from Gramps…** opens a tree you already keep in
  Gramps on this computer, as it is (see
  [Using a family tree from desktop Gramps](#using-a-family-tree-from-desktop-gramps)).
- **Import a file…** brings in a GEDCOM file from another program or
  website, or a Gramps backup (`.gramps`), the same as **Family Trees →
  Import… → Family Tree…**.
- **Add the first person…** starts from scratch, and opens that person
  once saved. They also become the Home Person, the one the Home Person
  card and the People list's house button go to, unless you've already
  chosen one.

Until then it's the only thing on the Home page, since the other cards
would all be empty. Each choice only shows for someone allowed to do it
(someone who can do none of them sees the usual cards), and the card goes
away once the tree has a person. It shows on a hosted server's empty
trees too, without the Gramps choice, which is for the desktop app only.

The [Getting started tour](https://dsblank.github.io/gramps-connect/tour/?tour=getting-started)
plays through both paths, a tree from Gramps and a new one from nothing,
with the words read aloud.

If you started the app with `--host` so other computers can reach it,
create your account before anyone else opens it: until an account exists,
whoever opens the app first creates it.

Versions before this one created a fixed `admin` account with the
password `admin`. Installs that already have it keep it; while it still
has that password, the terminal says so when the app starts. Change it
from your user menu → **Profile**, especially if other computers can
reach the app.

## More than one tree

The desktop app can hold several family trees, not just the one it
starts with. Your account is the site administrator, so
**Family Trees → Manage Family Trees…** can create more trees, rename
them, and turn them on or off. Each tree keeps its photos and other media
in its own folder (`media/<tree ID>/` inside `.gramps-connect-desktop`),
so trees never see each other's files.

### Deleting a family tree

In **Family Trees → Manage Family Trees…**, select the tree and click
**Delete…**. Gramps Connect says how many people and media files it has
and how much space it takes, and asks first. The tree then goes to your
computer's Trash (the Recycle Bin on Windows) as one folder with the
tree's name, holding its database and its media.

To get it back, open the Trash, choose **Put Back** or **Restore** on that
folder, and start Gramps Connect again. The tree returns with its people,
media and history, and accounts that belong to it can sign in again. If
your Trash doesn't offer to put it back, move the folder into
`.gramps-connect-desktop/deleted-trees` in your home folder yourself, then
start Gramps Connect. Once you empty the Trash, the tree is gone for good.

You can't delete the tree you're using: switch to another one first. A
tree marked **Gramps** belongs to desktop Gramps, so it has **Stop
using…** instead, which leaves its files alone. If you
[keep a tree's media somewhere else](#keeping-a-trees-media-somewhere-else),
that folder stays where it is too.

Windows erases a folder that is too big for the Recycle Bin instead of
keeping it. Gramps Connect checks for that and leaves the tree in place.
**Disable** still takes such a tree out of use.

Only the desktop app can delete a tree, and only on the computer it runs
on. On a hosted site a tree can be disabled, which erases nothing.

### Upgrading from an earlier version

Earlier versions ran with exactly one tree, set up differently. The first
time a newer version starts, it converts your data folder automatically,
with nothing for you to do. The `admin` login of those versions becomes
a site administrator of your existing tree, any other accounts you added stay on
that tree with the same roles, and your media files move into the tree's
own folder. The terminal prints one line saying what was converted. It
only does this once. If it gets interrupted, it finishes the next time
you start the app.

### Using a family tree from desktop Gramps

If you already keep your family tree in Gramps 6.0, Gramps Connect Desktop
can use it as it is: the same database and the same media folder, with
nothing exported, imported or copied. Changes you make in either program
are in the other one too.

Sign in as the site administrator and click **Use my family tree from
Gramps…** on the Home page's [Get started](#getting-started) card, or open
**Family Trees → Manage Family Trees…** and click **From Gramps…**. The list shows the trees Gramps keeps in its usual place.
For a tree kept somewhere else, click **Choose…** beside **Family tree
folder** and pick the folder Gramps keeps it in (the one holding
`sqlite.db`), or type its path. The media folder starts as the tree's own "Base path
for relative media paths" from Gramps, and its own **Choose…** button
changes it. **Choose…** opens your computer's folder dialog, so it only
appears on the computer Gramps Connect Desktop runs on. On Linux it needs
`zenity` or `kdialog`, which most desktops already have; without them, type
the path. Before anything is done, the dialog says how many of the tree's
media files can be shown. If the media folder can't be found, or the tree
has none, you can still use the tree; its photos and documents just show as
missing. Click **Use this tree** and Gramps Connect switches to it. In
**Manage Family Trees**, a **Gramps** label marks the trees used this way,
and the People column shows how many people each has.

If you set a Home Person in Gramps (**Edit → Set Home Person**), it's your
[home person](Search-and-Filters#the-home-person) here too, until you
pick another.

**Use this tree** also builds the tree's search index, which search and the
Evidence Board's **Add…** need to find anything. On a large tree this takes
a minute or two. It works even while Gramps has the tree open. A tree you
started using in an earlier version has no index yet: search and **Add…**
say so, with a **Build search index** button.

Only one program can change the tree at a time. While Gramps has the tree
open, it locks it, and Gramps Connect shows **Read-only: locked by Gramps**
at the top; nothing can be changed there. Close the tree in Gramps (or quit
Gramps) to make changes in Gramps Connect again.

Sometimes a lock is left behind: when Gramps, or a script, stopped without
closing the tree. Gramps Connect can't tell that apart from Gramps really
having it open, so such a tree stays **Locked** in the **From Gramps…** list
and read-only in use. Opening and closing the tree in Gramps clears the
lock. The site administrator can also click **Unlock…** (in the list, or
on the read-only label at the top), which says who locked the tree and
when, and asks first, like Gramps' own "break lock". Only unlock a tree
Gramps isn't using: otherwise both programs could change it at once.

When you change the tree in
Gramps, Gramps Connect notices once Gramps closes it, brings its search
up to date, and offers to reload so you see the changes. Changes made in
Gramps don't appear in Gramps Connect's **History**, and can't be undone
there; use Gramps' own Undo for those.

The tree has to be stored in SQLite, the Gramps 6 default, and made by the
same version of Gramps that Gramps Connect uses (6.0). Gramps Connect never
upgrades your tree. If Gramps later upgrades it, for example after you
install a newer Gramps, Gramps Connect shows **Can't open this tree** and
says why, and you can keep using it in Gramps.

Photos and other files appear when their path in Gramps is relative to the
media folder, such as `photos\grandma.jpg`. Files stored with a full path
(`D:\media\grandma.jpg`), and files outside the media folder, show as
missing. Gramps Connect doesn't change your paths. If you want those files
to appear, Gramps' **Tools → Utilities → Media Manager → Convert paths from
absolute to relative** rewrites full paths inside the media folder; it
changes only the paths stored in the tree, and moves no files.

Gramps Connect adds one file of its own, `undo.db` in the tree's folder
(its History), which Gramps ignores. **Stop using…** in the same dialog removes
the tree from Gramps Connect and leaves every file exactly as it is. If
the tree's folder is on a drive that isn't connected, the app still
starts and the tree shows as unavailable until the drive is back.

### Adding photos to a tree from Gramps

A photo or document you add in Gramps Connect is copied into the tree's
media folder under its own name, and Gramps finds it there. To choose where
it goes, open a folder in the Media list first (see
[Adding files to a folder](Stories-and-Photos#adding-files-to-a-folder)):
adding `cutting.jpg` while *newspapers / some paper* is open stores it as
`newspapers/some paper/cutting.jpg`, and makes those folders on your
computer if they aren't there yet. Files added anywhere else, such as on a
person's page, go at the top of the media folder.

Gramps links to a file wherever it already is. Gramps Connect can't,
because a browser never says where on your computer a file came from. But
if the file is already in the media folder, open the same folder in the
Media list and add it from there: Gramps Connect sees it's the same file
and uses it, without making a copy. (If it offers to make a large photo
smaller, keep the original size, or it's no longer the same file.) A
different file with the same name is never replaced; the new one is stored
as `cutting (2).jpg`.

Moving a file to another folder in Gramps Connect, or renaming a folder,
changes only where it shows in Gramps Connect. The file on your computer
stays where it is, so Gramps still finds it. To move the file itself, move
it on your computer and then change its path in Gramps.

Adding files this way needs Editor rights or above. For someone who may
only add, the file goes at the top of the media folder under a name made
of letters and numbers; Gramps finds it there too.

### Keeping a tree's media somewhere else

Like desktop Gramps' "Base path for relative media paths", each tree can
use its own media folder anywhere on your computer, for example the
folder desktop Gramps already uses for that tree. Replace the tree's
folder inside `.gramps-connect-desktop/media/` with a link to the folder
you want:

1. Close the app.
2. In `.gramps-connect-desktop/media/`, find the tree's folder. Each
   folder there is named after a tree's ID (in a browser, the ID also
   shows in the address after `#/t/`). Move anything in it into your
   other folder, then delete the empty folder.
3. Make a link with the same name. On Linux or macOS:
   `ln -s /path/to/your/media ~/.gramps-connect-desktop/media/<tree ID>`.
   On Windows, in a Command Prompt:
   `mklink /J "%USERPROFILE%\.gramps-connect-desktop\media\<tree ID>" "D:\Your\Media"`.
4. Start the app again.

The link has to be the tree's folder itself. Links to other places
*inside* the tree's folder don't work: for safety, the server refuses to
open files that turn out to be outside the tree's folder. Media paths
in the tree must be relative to the linked folder, as they are when desktop
Gramps' base path points there. If yours are absolute paths, change them
first in desktop Gramps with **Tools → Utilities → Media Manager →
Convert paths from absolute to relative**.

Anything you add in Gramps Connect (photos, saved filters, gramplets,
reports) is saved in the linked folder too, as files with long
checksum names. If the folder is on a drive that isn't connected, the
app still starts. It prints a warning, and the tree's media shows as
missing until the drive is back.

## Configuration

gramps-connect-desktop works with no configuration at all. The one optional
knob is outbound e-mail: by default, anything that would send mail
(password reset, e-mail confirmation, new-user notification — not that
there's anyone to notify on a single-user build) just fails with
"Connection was refused," since there's no mail server on your machine for
it to talk to. To actually send those e-mails, set these environment
variables before launching the app:

| Variable | Purpose |
| --- | --- |
| `GRAMPSWEB_EMAIL_HOST` | SMTP server hostname |
| `GRAMPSWEB_EMAIL_PORT` | SMTP server port (default `465`) |
| `GRAMPSWEB_EMAIL_HOST_USER` | SMTP login username |
| `GRAMPSWEB_EMAIL_HOST_PASSWORD` | SMTP login password |
| `GRAMPSWEB_DEFAULT_FROM_EMAIL` | "From" address on sent e-mails |
| `GRAMPSWEB_EMAIL_USE_SSL` | `true`/`false` — implicit TLS/SSL connection |
| `GRAMPSWEB_EMAIL_USE_STARTTLS` | `true`/`false` — plain connection upgraded via STARTTLS |
| `GRAMPSWEB_EMAIL_USE_TLS` | `true`/`false` — older alias; prefer the two above (default `true`, i.e. implicit TLS) |

Only the variables you set take effect; anything left unset falls back to
gramps-web-api's own default for that option. For example, to send through
Gmail with an [app password](https://support.google.com/accounts/answer/185833):

```bash
GRAMPSWEB_EMAIL_HOST=smtp.gmail.com \
GRAMPSWEB_EMAIL_PORT=587 \
GRAMPSWEB_EMAIL_HOST_USER=you@gmail.com \
GRAMPSWEB_EMAIL_HOST_PASSWORD=your-app-password \
GRAMPSWEB_EMAIL_USE_STARTTLS=true \
GRAMPSWEB_DEFAULT_FROM_EMAIL=you@gmail.com \
./gramps-connect-desktop
```

Run from a terminal, `--browser` skips the native window on macOS/Windows
and always opens in your default browser instead — the way Linux always
opens it, just chosen rather than automatic. Handy if you'd rather use your own
browser's devtools/extensions (a password manager such as KeePassXC, say),
or want to rule out the native webview when
something looks wrong:

```bash
./gramps-connect-desktop --browser
```

### Keeping the app's data somewhere else

Everything gramps-connect-desktop stores lives in
`.gramps-connect-desktop` in your home folder. To keep it somewhere else,
for example to try a new version without touching your own data, set
`GRAMPS_CONNECT_DESKTOP_DIR` to another folder before starting the app:
`GRAMPS_CONNECT_DESKTOP_DIR=~/gc-test gramps-connect-desktop`. Folder
dialogs and the search for desktop Gramps' trees still use your home
folder.

### Choosing the port, or reaching it from another computer

By default the app listens on `127.0.0.1:5050`, so only the computer it's
running on can open it. `--port` picks a different port, for example
when something else already uses 5050:

```bash
./gramps-connect-desktop --port 8080
```

`--host 0.0.0.0` also accepts connections from other machines on your
network, for example to run it on your main PC and use it from a laptop in
another room. The terminal then prints the address to open on the other
machine, such as `http://192.168.1.20:5050`. Your firewall may need to
allow that port. Nothing needs to be installed on the other machine: it
only needs a web browser, so a tablet or phone works too.

The other machine can use that IP address or this computer's own name
(such as `http://mypc.local:5050`). Any other name is refused, so a web
page can't trick a browser into reaching Gramps Connect under a name of
its own. If your router gives this computer another name, add it with
`--allow-host`, for example
`./gramps-connect-desktop --host 0.0.0.0 --allow-host genealogy.home`.

Create your account before you do this: until an account exists, whoever
opens the app first creates it. If you still have the `admin` account of
earlier versions with its password `admin`, change that password first
(user menu → **Profile**). Only do this on a network you
trust. The connection is plain HTTP, and a laptop on public Wi-Fi isn't a
safe place for it. To share a tree properly, see [Deploying](Deploying).

## Troubleshooting

- **Windows SmartScreen ("Windows protected your PC")** — expected, since
  this build isn't code-signed. Click **More info** → **Run anyway**.
- **macOS Gatekeeper ("cannot be opened because Apple cannot check it for
  malicious software")** — this build is signed with a Developer ID and
  notarized by Apple, so this shouldn't happen. If it does, first try
  clearing the quarantine flag from the whole `.app` at once:
  `xattr -cr gramps-connect-desktop.app` (run from Terminal, in the folder
  you unzipped it into). Please also report it — it likely means the
  notarization ticket didn't survive being downloaded/unzipped as expected,
  or the build wasn't notarized correctly.
- **apt/dnf warns the `.deb`/`.rpm` isn't signed, or skips an OpenPGP
  check** — expected. These packages are built by this repo's own CI, not
  published to a signed distro repository, so installing them from a local
  file always looks this way; it doesn't mean anything is wrong.
- **apt/dnf says the package needs a newer `libc6` or `glibc`, or the app
  stops at launch with ``GLIBC_2.28' not found``** — your Linux release
  is older than the app supports (glibc 2.28, from about 2019: Ubuntu
  20.04, Debian 10, Fedora 29, RHEL 8). The fix is to upgrade to a newer
  release of your distribution. Until then, Gramps Connect can still run
  on a server or in Docker (see [Deploying](Deploying)) and be used from
  a browser on this computer. Packages from version 1.17.0 and earlier
  install anyway and only fail when started.
- **`dnf: command not found` / `rpm: command not found`** — your distro is
  Debian/Ubuntu-based (or otherwise doesn't ship `rpm`), so the `.rpm`
  package is the wrong download. Grab the `.deb` file instead and install
  it with `sudo apt install ./gramps-connect-desktop_*_amd64.deb` (see the
  `.deb` section above).
- **No window or browser tab appears on any platform** — the app always
  tries to open one automatically once its server is up; if that somehow
  fails, open `http://127.0.0.1:5050` yourself (or the port you passed with `--port`). If nothing is listening
  there either, something crashed before reaching that point — check the
  terminal output (Windows: run `gramps-connect-desktop.exe` from a `cmd`/
  PowerShell window instead of double-clicking, so you can see it) for an
  error, and consider opening an issue with that output.
- **The app won't start / port already in use** — the app says so and
  stops (a message box on Windows and macOS). Only one instance can run
  per port (`5050` unless you passed `--port`). Close any other running
  copy, or anything else using that port, and try again, or start this one
  on another port with `--port`.
- **A browser tab opens instead of a native window** — on Linux that's
  how the app always opens. On Windows and macOS it tries its own window
  first and falls back to the browser if it can't open one: WebView2 on
  Windows (present by default on Windows 10/11) or WKWebView on macOS
  (always present) couldn't be reached. On Windows a message box then says
  why (see [below](#when-windows-cant-open-the-apps-own-window)). The app
  works fully in the browser tab either way; this only affects how it's
  presented, not what it can do.
- **Start over from a blank tree** — delete the `.gramps-connect-desktop`
  folder in your home directory, then relaunch.
- **Looking for a real multi-user deployment instead of this single-user
  local build?** See [Deploying](Deploying).

### Going back to an older version

A newer version sometimes updates `users.sqlite`, the file in the
`.gramps-connect-desktop` folder that holds your account and password.
It copies the file to `users.sqlite.bak-<date and time>` first. Your
family trees aren't changed by this.

An older version can't read the updated file. If you go back to one, it
stops at start-up with a message saying so (a message box on Windows and
macOS) instead of opening. It changes nothing. To fix it, either install
the newer version again, or, to keep the older one, replace `users.sqlite`
with the newest `users.sqlite.bak-…` copy and start again. The message
names that copy and the folder it's in. Account or password changes made
since the copy was taken are lost.

### When Windows can't open the app's own window

On Windows the app's window needs Microsoft .NET Framework 4.7.2 or newer
and the Microsoft Edge WebView2 Runtime, which most Windows 10 and 11
computers already have. If one is missing, the app opens in your web
browser instead and a message box says which one, offering to open
Microsoft's download page. Install it and start the app again to get its
own window. The message box appears once for each problem, not on every
start.

The window also can't open when the app is run from a network drive. The
message box then asks you to copy the `gramps-connect-desktop` folder to
this computer, for example into Documents, and run it from there.

Files unzipped with **Extract All** are marked as downloaded from the
internet, which used to stop the window from opening. The app now clears
that mark from its own files when it starts, so there's nothing to do.

### The log file

Everything the app prints while it runs is also saved in
`gramps-connect-desktop.log`, in the `.gramps-connect-desktop` folder in
your home folder (on Windows, `C:\Users\<your name>\.gramps-connect-desktop`).
The log from the time before is kept beside it as
`gramps-connect-desktop.previous.log`. If something goes wrong, including
the app's own window not opening, attach that file when you report it: it
has the details of what happened.

See also [FAQ](FAQ) for questions about data safety and how
gramps-connect-desktop compares to Gramps Desktop and the server
deployment.
