<!-- wiki-i18n:available-in:start -->
🌐 *Also available in: [Deutsch](Administration-and-Settings.de) · [Español](Administration-and-Settings.es) · [Français](Administration-and-Settings.fr) · [Nederlands](Administration-and-Settings.nl) · [简体中文](Administration-and-Settings.zh_CN)*
<!-- wiki-i18n:available-in:end -->

# Administration and Settings

This page covers your preferences, the settings a tree's owner manages,
backups, the keys that let other programs open your tree, and what's on
the Help menu.

## Administration (tree owners)

A tree's owner gets an **Administration** dialog from the user menu.

### My Tree

The **My Tree** tab shows the tree's name and its usage against any
configured people and media quotas.

### Users

The **Users** tab manages the accounts on that tree.

### Linking a user to a person

**Edit** on a user in the **Users** tab has **Person in the tree**: choose
the person that user is in the tree. That person becomes their
[home person](Search-and-Filters#the-person-linked-to-your-account) on
every computer and browser they sign in from, so a relative who is new to
the tree starts from themselves without having to find their own entry.
They can still choose a different home person in their own browser.

**Remove** takes the link away. Only owners can set or change it; users
can't link themselves. If the linked person is merged with someone in
Gramps Connect, the link moves to the person who remains; if they're
deleted (or merged in Gramps desktop), the link is dropped.

Site administrators can link the users of the tree they're signed in to.
Linking needs Gramps Web API server 3.27 or later; with an older server the
field isn't shown.

### Server-wide settings

Server-wide settings (e-mail/SMTP, `BASE_URL`, `FRONTEND_URL`) aren't
edited in the app. Set them in the server's environment variables or
config file (see [Installing](Installing) and [Deploying](Deploying)).

gramps-web-api is phasing out settings stored in its database. If any are
still there, Help → System Information lists them with a warning.

## Preferences

**Preferences** is the first item in the user menu, for everyone. It has
two tabs. **General** holds your own choices, just for you in this
browser. The second tab is named after the tree you have open and holds
that tree's shared settings (see [Tree preferences](#tree-preferences)).

Both tabs look and work the same way. Their parts are listed down the
left, and you see one part at a time. On **General** these are
**Appearance**, **Language**, **Notifications** and **Sidebar**. Last on
each tab, below a line, is the part for bringing settings in or out all at
once: **Import & export** on General, **Import** on the tree's tab. The
window stays the same size whichever tab you're
on, and a long part scrolls.

### Light/dark mode and language

On the **General** tab, **Appearance** chooses **Light**, **Dark** or
**Auto** mode, and **Language** picks the language Gramps Connect is shown
in. **Auto**, the starting choice,
follows your computer's own light or dark setting. Both take effect right
away, with no Save.

These are just for you, in this browser: someone else using the same tree
keeps their own.

### Helping with a translation

If a word in your language reads wrong, or is still in English, you can
fix it from inside the app. On the **General** tab, under **Language**,
turn on **Help translate** (it needs a language other than English). A
**Translate** switch then appears in the status bar at the bottom of the
window, on every screen. While a dialog is open, the same switch floats above
it, so you can translate the dialog's own texts too.

While **Translate** is on, clicking any text opens a panel instead of
doing what the text normally does; the pointer turns into a crosshair as a
reminder. Turn it off to use the app as usual, and on again for the next
text. Clicking a button that opens a menu or a list could mean "translate
this button" or "open it", so its panel has an **Open its menu** button:
press it and the menu opens as usual, and then you can click the texts
inside it. The panel shows the English original,
where the current translation comes from (the app's own, Gramps', Gramps
Web's, or none yet) and a box for your wording. **Save** uses it right
away, so you can see it in place; **Reset** goes back to the earlier
wording. Words that come from Gramps itself are fixed best in Gramps' own
translations, which helps everyone; the panel links there, and you can
still suggest a different wording for this app.

Some texts have a gap the app fills in, such as a name or a number. The
panel shows these with the gap in braces: "Written with the tree's
template ({name})." Keep `{name}` in your wording, wherever it belongs in
the sentence, and it works for every name. **Save** waits until it's there.

Your suggestions stay in this browser, and nothing is added to your tree.
Under **Language** in the settings, a table lists every suggestion with
the English text, the translation before, your wording, the screen you
were on when you saved it, and a **Reset** for each. The screen's name goes
into the copied text too, as a hint for whoever reads it when one
English word needs different wording in different places.
**Copy my suggestions**, under **Language** in the settings, puts them on
the clipboard as text to paste into an issue on GitHub or a post on the
Gramps forum, where each one is checked before it goes in. Turning **Help
translate** off hides the **Translate** switch and keeps your suggestions.

Your suggestions are shown in place of the app's own wording until you
reset them. **Reset all my suggestions**, beside the copy button, clears
every one in the current language at once, for example after a new version
brings a full translation. If you change your mind, **Undo** beside the
message puts them back; it is there until you close the settings.

When one English word means different things in different places, the
panel lists each meaning separately, with a short label under the English
saying which, so each can have its own wording. **Copy my suggestions**
includes the language, the label and the screen you were on with each one.

A Gramplet's name and description can be translated the same way: click
them while **Translate** is on. They aren't part of the app's own text
(they belong to the Gramplet Store entry), so your wording shows in the
Store and on the Gramplet, and when your suggestions are checked, it goes
into that entry, where every user gets it. A translation the entry already
has wins over a suggestion, and a Gramplet you renamed yourself keeps your
name.

A new version of Gramps Connect looks after your list. A suggestion that
the official translation now says exactly is removed, since it has been
taken in. One whose official wording has changed since you saved it stays,
with a note in the table giving the new wording, so you can decide whether
to keep yours or press **Reset**. The same goes for a text that has lost its
translation, which usually means the English was reworded.

### How complete each language is

Gramps Connect can be shown in every language Gramps has, but how much of
it is translated differs a lot. The chart below shows, for each language,
how much of each part is done:

- **App's own text**: everything Gramps Connect says itself, from buttons
  to help text.
- **Gramps words**: the words shared with Gramps, such as Person, Birth
  and Cancel. These come from Gramps' own translation, which is why most
  languages already have them. To fill the gaps, help translate Gramps on
  [Weblate](https://hosted.weblate.org/projects/gramps-project/): the
  words then improve in Gramps itself as well as here.
- **Dates**: whether dates can be typed and shown in the language, as
  Gramps does.
- **Story editor**: the words of the editor for stories.
- **Gramplet Store**: each Gramplet's name and description in the Store,
  and its help page.
- **Wiki**: how much of this documentation can be read in the language
  as it stands today. A translated paragraph counts once the English
  paragraph hasn't changed since it was translated; a new or reworded one
  doesn't yet, and neither does a page with no translation. Long pages
  count for more than short ones.

Anything not yet translated is shown in English. A language with only a
little of the app's own text done is a good place to start with **Help
translate**.

![A chart with a row for each language and a column for each part: German, French, Spanish and Dutch have the story editor and the wiki as well as the app's own text; nearly every language has most Gramps words and dates; the app's own text is complete in German, French, Spanish, Polish, Italian, Dutch, Brazilian Portuguese and Danish, and under 5% in every other language](images/translation-status.svg)

### Colors and text

Gramps Connect uses one set of colors, the same in the app, its stories,
the blog and the project's design system, chosen so text stays readable
in both Light and Dark mode.

- In Dark mode, buttons and the highlighted row use a brighter blue, so
  they stand out against the dark background.
- Secondary text such as dates, captions and hints is dark enough (light
  enough in Dark mode) to read comfortably, in stories too.
- Red buttons such as Delete use a deeper red, so their white text is easy
  to read. Colored buttons and badges pick black or white text to suit
  their color.
- Every blue in the app is the same blue, and headings use the same font
  as everything else.

### Desktop notifications

On the **General** tab's **Notifications** part, **Desktop notifications** shows alerts as
notifications from your computer as well as inside the page. These alerts
include a new message, an invitation to a discussion, or a finished report,
export or download.

Turning it on asks your browser for permission first. It only works while
Gramps Connect is open in a tab. The switch used to be in the user menu.

When notifications can't work, the switch says why: the browser has
blocked them for this site (allow them in the browser's site settings,
then turn the switch on again), or the page isn't on a secure `https://`
connection, where browsers don't offer them at all.

### Gramps Connect news

**Check for Gramps Connect news**, under **General → Notifications**, is on by
default. Once a day, Gramps Connect looks at the project's own sites and
lets you know what's new:

- New posts on the Gramps Connect blog, shown as a dot on the **Help**
  menu (see [The Gramps Connect blog and tours](#the-gramps-connect-blog-and-tours)).
- For Owners and Admins, who can install Gramplets: new Gramplets in the
  Store and updates to installed ones (see
  [Hearing about new Gramplets](Gramplets#hearing-about-new-gramplets)).

Switching it off stops both checks and hides their dots and counts. If
you had switched off the older **Check the Gramplet Store for news**, this
switch starts off too.

### Arranging the sidebar

The list under **General → Sidebar** sets the order of the icons
down the left side of the window. Drag an icon by its handle to move it,
for example to put Stories, Articles and Case Files near the top if those are
what you open most.

Untick an icon you don't use to hide it from the sidebar. A hidden part of
the app still works: links, menus and the Home page still take you there.
Every view in the sidebar is also in the **View** menu, so one you've
hidden is still a click away: the ordinary Gramps lists (People, Families,
Events and the rest) are under **View → Lists**, and Output, Stories,
Articles and the app's other lists follow below it.
**Reset sidebar** puts every icon back, in the usual order.

The choice is yours, in this browser, and it's the same for every tree you
open. Home always stays at the top of the sidebar, and it no longer scrolls
away when the window is too short for all the icons.

### Exporting, importing and resetting your settings

**General → Import & export** has three buttons. **Export settings**
saves your settings in this browser to a `.json` file. **Import
settings…** reads such a file back, for example to set up a second
computer the same way. **Reset settings…** puts
everything back to how it was when you first opened Gramps Connect.

The file covers light/dark mode, language, notifications, column widths
and pane sizes, where the map and floating windows were, your External
Search sites, chart export choices, the sidebar's order, which views show each Gramplet, your
home person, home family and any unsent blog post draft. It doesn't include your
sign-in, your Visited history, or the family tree's own preferences on the
other tabs, which are kept on the server.

Importing adds to what you have: a setting that isn't in the file stays
as it is. Both Import and Reset ask before changing anything, then reload the
page so every setting takes effect; you stay signed in.

## Tree preferences

Preferences' tab named after your tree sets how this tree's dates, names, places and
citations are written, for everyone using it in Gramps Connect, and the
IDs new records get. Everyone can see these settings, but only the tree's
owner (or a site admin) can change them; for anyone else they're
read-only, and each tab says so.

### One tab per part

Down the left side of the tree's tab is a tab for each part: **Dates**,
**Names**, **Places**, **Citations**, **Living People** and **New
records**, then **Import** for those who can change the settings. Naming
the tab after the tree makes it clear which tree you're changing, and
keeps these settings apart from your own on **General**, which has no
Save button because its choices apply right away.

Edits stay when you switch tabs, even to **General** and back. A tab with
unsaved changes shows a dot ("Citations •"), and so does the tree's tab.
The Save bar at the bottom of each tab lists them ("Unsaved changes:
Dates, Citations"), and one **Save** keeps them all together. The window
stays the same size whichever tab you're on: a long tab scrolls, and the
Save bar stays in view below it.

Closing Preferences with unsaved changes asks first, naming the tabs
they're on, so you can go back and save them. These tabs used to sit in
one row beside **General**, with Save showing on **General** too.

### Dates

Choose a date format. Dates follow it across the app: tables, details, the
Timeline, stories, search results, and the Tree, Fan and Family charts.
Date fields in edit dialogs show and accept the same format.

#### "About" dates

**"About" dates reach** is how many years either side a date written
"about 1850" (or "estimated 1850") counts for: 50 by default, as in
Gramps desktop's own "Date about range" preference, so 1800 to 1900. The
Places hierarchy's **Years** control uses it to decide which place names
and enclosing places were in effect (see
[Places as they were in a year](Data-Model-and-Editing#places-as-they-were-in-a-year)).
Imports from Gramps desktop bring it along.

#### Dates in your own language

Dates are written in your interface language, the way Gramps desktop
writes them in that language: its month names, its words for "about",
"between … and" and the like, and its own layouts (German "12. März 1854",
French "12 mars 1854", British English 12/3/1854). Date fields accept dates
typed in that language too.

The date format list is your language's own Gramps list, with an example of
each, as in Gramps desktop's Preferences. Most formats exist in every
language ("Day Month Year" and the like), and choosing one sets it for
everyone, each in their own language.

A format only your language has (German "Numerisch mit führenden Nullen",
French "JJ/MM/AAAA") applies only to people using that language. Everyone
else keeps the shared format, which the setting shows underneath.

#### Every language Gramps writes dates in

This covers all 43 languages Gramps writes dates in, including those whose
month names change form with the words around them. Russian writes
"март 1789" but "до 4 марта 1789", and Czech, Finnish, Croatian, Slovak,
Slovenian and Ukrainian work the same way.

Where Gramps desktop itself writes a date it can't read back, or fails on
one, Gramps Connect writes it correctly instead. Only your own language is
downloaded, when you first need it.

#### Lunar calendars

Dates in the Chinese, Korean and Vietnamese lunar calendars (new in Gramps
6.2) are shown and read too, written the traditional way in Chinese, Korean
and Vietnamese ("2024年正月1日", "2024년 정월 1일",
"Năm 2024 Tháng Giêng Ngày 1", with 闰/윤 for a leap month).

When the server runs Gramps 6.2 or later, a date's full editor offers those
calendars, with a "Leap month" switch beside the month. An older server
can't format or sort them, so there they're only offered for a date that
already uses one.

### Names

Choose a name format: the standard Gramps ones plus any custom formats
saved in the tree. The default is "Surname, Given Suffix", as in Gramps
desktop.

Names follow the format everywhere they're listed: the People list's Name
column, a family's father and mother, details, pickers, Home, search
results and the Map/Timeline subject. They follow Gramps desktop's rules
exactly, including dropping a comma or brackets next to a missing part.

A few things keep their own layout:

- The Tree, Fan and Family charts and story text keep their given-name-first
  layout.
- A family's parents, spouses and event participants in search results and
  in Home's Change Log card (and View > Change Log) use the server's own
  name format, since the server's search can't be asked for another one.
  Bookmarks and Visited follow yours. The people themselves
  still follow your format.

### Sorting people by the name format

The People list sorts by the name format too, as Gramps desktop does. With
"Surname, Given Suffix" it sorts by surname, then given name. With "Given"
or "Given Surname Suffix" it sorts by given name, then surname. Clicking
the Name column's header flips the same order. Person pickers in edit
dialogs list people in the same order.

The sort follows the name parts in the order the format writes them.
Surname and given name decide it. Other parts (suffix, title, nickname)
only count when a custom format starts with one, e.g. a nickname-first
format sorts by nickname. Sorting by those other parts is slower on a
large tree.

Changing the format in Preferences re-sorts the list right away, unless
you've clicked another column to sort by.

### A name's own display format

A single name can override the tree's name format. In a person's name
editor, open **Display & surname group** and pick **Display as**. For
example, choose "Given Surname Suffix" for one person whose name reads oddly
surname-first. "Default" means the tree's format, and the list also offers
the tree's custom formats. The section opens by itself when the name
already has its own format or a surname group.

As in Gramps desktop, that name then shows in its own format wherever the
tree's format would apply: lists, pickers, details, Home and the
Map/Timeline subject. A format that no longer exists, or a custom format
that was switched off in Gramps desktop, falls back to the tree's format.

Names the server formats ignore a name's own format: a person's parents and
spouses in the detail panels, plus the search results and Change Log
entries listed above.

The name editor has no **Sort as**: here everyone sorts by the tree's name
format. A Sort as set in Gramps desktop is kept unchanged when you save.

### Surname groups

Spelling variants of one family name can be grouped together, as in Gramps
desktop: Smyth and Smythe grouped as Smith, say. Searching the People list
for "Smith" then also finds the Smyths and Smythes. Searching for "Smyth"
still finds only the Smyths.

To group one name, open its name editor, expand **Display & surname group**, and
type the group in **Group as**. Editors (and above) also get **Group
everyone named Smyth as Smith**, which groups every Smyth in the tree at
once. A surname that's already grouped says so under the field, with a
button to stop grouping it.

Grouping everyone, or stopping, happens when you save the person. Until
then the name editor shows what will change, with an **Undo** button, and
cancelling the edit drops it. (Gramps desktop applies it as soon as the
name editor closes.) Once saved, it isn't in the change history, so it
can't be undone there.

A person's details show **Grouped as** when their name has a group other
than its own surname.

Groups someone else creates while you have the app open reach you when you
come back to the tab or open a name editor. Groups set on a single name
stay up to date on their own.

Person pickers in edit dialogs (choosing a spouse, say) follow groups the
same way the People list does. A search typed before the app has finished
looking up groups updates itself once they arrive.

### Name parts in a person's details

A person's details list the parts of their name that the name format
leaves out: **Title**, **Suffix**, **Call name**, **Nickname** and
**Family nickname**. With the default format ("Surname, Given Suffix"), a
nickname or call name shows up here instead of disappearing.

A part the format already shows isn't repeated. For example, a suffix only
appears here when the name is shown in a format without one, such as
"Given".

The name's type also appears when it isn't a Birth Name (e.g. "Married
Name"), and so does the name's date when it has one.

### Places

Gramps' place formats are here too:

- automatic place titles on or off,
- which format to use,
- a list of formats you can add to. Each one chooses which levels of the
  place hierarchy to show, a language, how a house number joins its
  street, and whether to reverse the order, with an example of each on a
  place from your tree.

Place titles follow the format in the Events table, details, the Map, the
Timeline, stories and search results. The Places table is the exception:
it shows each place's stored title, the text its search box matches (see
[Place titles you can search](Data-Model-and-Editing#place-titles-you-can-search)). An event's place is
named as it was on the event's date, using Gramps' dated place names and
enclosing places.

The Places table sorts by each place's own name, then by its stored title,
so it lines up with automatic titles that start with the place's name, as
the standard "Full" format does.

The first time places are shown with automatic titles, Gramps Connect
downloads the places list once more to pick up the extra information it
needs.

### Reports and exports

New reports start out with the same date and name formats. Exports, and a
report's place format, keep the server's own Gramps settings.

### Gramps IDs for new records

Under **New records**, set the Gramps ID format for each kind of record,
like Gramps' own `I%04d` (I0001, I0002, ...). **Use Gramps' default IDs**
fills in all nine.

Gramps Connect gives a new record the next number after the highest one
already in use. Unlike Gramps desktop, it doesn't go back to fill gaps. If
someone else takes the same ID at the same moment, it simply tries again.
A type left empty gets standard Gramps IDs (I0001, F0001, ...) from the
server.

These formats apply to records created in Gramps Connect, not to imported
files. Imports keep the IDs in the file (a GEDCOM's @I12@ becomes I0012),
and only an ID that's already taken is renumbered.

### Living age limit

Under **Living People**, the **Living age limit** (110 by default, as in
Gramps) is how long after their birth someone with no death recorded
still counts as living. The Home page's anniversaries use it for **Only
living**. It's the same setting as Gramps desktop's "Maximum age probably
alive", and imports from it below.

### Citation templates

The **Citations** tab has, in order:

- **Default display template**: how citations are written out at the top
  of each Citation and Source, unless one asks for another: **Legacy**
  (Gramps' own, the default), **Enhanced**, one of the tree's own, or one
  that comes with Gramps Connect (Find a Grave, FamilySearch, and general
  ones for online records, archives, books, newspapers and gravestones).
  A description of the chosen one, and a few of the tree's citations
  written out in it, sit below the choice.
- **Citation elements**: the names templates are written with, and that
  pasted citations are split into.
- **Templates**: every template with its two lines, the default marked
  **Default**, and **New template**.
- **Recognising pasted citations**: how sure a match must be before a
  pasted citation is split without asking.

How templates, elements and pasting work is on the
[Citations](Citations) page.

### Importing settings from Gramps desktop

The **Import** tab of the tree's settings, through **Import from Gramps
desktop…**, copies the same settings, ID formats, living age limit, "about" date
range and citation formatter included, from Gramps on your computer:

1. Choose its `gramps.ini` (Linux and macOS: `~/.config/gramps/gramps60/`;
   Windows: `%APPDATA%\gramps\gramps60\`).
2. If you've made your own place formats, add `place_formats.xml` from the
   folder above it.
3. Pick the language your desktop Gramps runs in, since Gramps numbers its
   date formats differently in each language.

A preview lists each setting found, what it would become and what it is
now. Settings you never changed on desktop are marked "Gramps default" and
left unticked. Nothing is saved until you press Save: after the import,
the tabs it changed are marked with a dot and the first of them opens, so
you can check them before saving.

## Your profile

**User menu → Profile** shows your name and email, and lets you change
your password.

### Changing your password

Enter your current password once and the new one twice. On Gramps Web API
3.25.0 or later, changing your password signs out every other place you're
logged in (other browsers, other devices, other windows of the app), but
this window stays signed in. On older servers your other sessions carry on.

## API keys

**User menu → API keys…** lists the keys that let Gramps on your computer,
or another program, open your family tree, with when each was created and
last used.

### Creating a key

Create one with a name like "Gramps on my laptop", copy it once, and paste
it where the program asks for a Gramps Web API key (`GRAMPS_WEB_API_KEY`).
A key can read and edit the tree but not change your account.

### Removing a key

Removing a key cuts off just that program or computer, e.g. a lost laptop.
Keys that Gramps Web Sync creates for itself show up here too.

### Older servers

On a server older than gramps-web-api 3.23.0, the dialog instead offers to
copy your current session's key. That key has full access, never expires
and can't be removed later; on those servers not even changing your
password ends it.

## Backups

### Make Backup

**Family Trees → Make Backup…** saves the whole tree as a Gramps XML
(`.gramps`) file, including private records and living people, whatever
the Export dialog was last set to. It's the file **Restore from Backup**
reads, and desktop Gramps can import it too. Like any export, the
finished file appears in Output, where you can download it.

### A backup before an import

An import can't be undone, so when you import a file into a tree that
already has records, the Import dialog offers **Back Up Tree** after the
preview. **Import** waits until the backup is made, so the imported records
can't end up in it. The file goes to your browser's downloads.

If the import turns out wrong, **Restore from Backup** with that file puts
the tree back as it was. That also removes every change made after the
backup, by anyone, so on a shared tree check the import soon, before others
have added to it.

### What a backup file leaves out

A `.gramps` file holds the tree's records, but not everything around them.
The Make Backup dialog lists what's missing, with a download button for
each part that can be downloaded:

- **Media files**: photos and documents, and also the contents of Saved
  Filters, Custom Rules, Gramplets and map overlays, which are kept as
  media files. **Download media** saves them all as one `.zip`.
- **Settings in this browser**: layout, column widths, window positions,
  search sites and drafts. **Export settings** saves the same file as
  Preferences → General → Import & export (see
  [Exporting, importing and resetting your settings](#exporting-importing-and-resetting-your-settings)).
- **The tree's Preferences** (date and place formats, citation templates)
  and **user accounts** are kept on the server and aren't in any download.

### Restore from Backup

**Family Trees → Restore from Backup…** resets the whole tree to match a
`.gramps` backup file: records not in the file are deleted, and the rest
are overwritten. It previews what would be added, overwritten and deleted
before anything changes, and it can't be undone. Media files come back
separately, with **Family Trees → Import → Media…** and the `.zip` from
Download media.

### Backing up Gramps Connect Desktop

On Gramps Connect Desktop, everything the app keeps on your computer is in
the `~/.gramps-connect-desktop` folder: the trees, media, user accounts
and each tree's Preferences. Copying that folder while the app is closed
is the most complete backup, and copying it back restores all of it.

The settings in your browser may not be in that folder (on Linux the app
opens in your normal browser, which keeps them in its own profile), so
also use **Export settings**. Together, the folder and the settings
file cover what desktop Gramps users back up as their database,
`custom_filters.xml` and `.ini` files.

## Updating the local cache

Gramps Connect keeps a copy of your tree in the browser so lists open
quickly, and checks it against the server each time you open a list. If a
list still looks out of date, for example after the tree was replaced or
moved on the server, **Tools > Update local cache…** throws away this
browser's copy and downloads the tree again.

Nothing on the server changes, so anyone can use it, whatever their role.
On a large tree the download takes a while, and the lists fill in as it
arrives.

## The Help menu

### Researcher information

**Help → Researcher** shows the tree's researcher contact info (name,
address, phone, email), the details GEDCOM export headers conventionally
carry. Anyone on the tree can view it; the Edit button only shows for the
tree's owner.

### System information for bug reports

**Help → System Information** shows the versions of everything involved
(Gramps, Gramps Web API, Gramps Connect, Gramps Object Query Language) and
the server features that affect what you see, such as whether email is set
up and which files get thumbnails. A Copy button copies it all for pasting
into a bug report.

A site admin, or the owner of a single-tree server, also sees a Warnings
section listing any deprecated server settings and what to use instead.

### Discussion forum

**Help → Discussion Forum** opens the gramps-connect category on the
[Gramps Discourse forum](https://gramps.discourse.group/c/gramps-connect/35)
in a new browser tab. That's the place to ask questions, share tips, or
talk over a problem before filing a bug report.

### The Gramps Connect blog and tours

**Help → Gramps Connect Blog & Tours** opens the
[Gramps Connect blog](https://dsblank.github.io/gramps-connect/blog/) in a
new browser tab. Release news and write-ups of new features are posted
there. This is the project's own blog, not your tree's Blog in the View
menu.

The blog's **Tours** link leads to the
[tours](https://dsblank.github.io/gramps-connect/tour/): narrated
walkthroughs that play by themselves, such as an overview of what Gramps
Connect can do and a tour of your first ten minutes with the desktop app.
Each tour has an **All tours** link back to the list.

When a new post comes out, a small dot appears on the **Help** menu and
**Gramps Connect Blog & Tours** shows how many posts you haven't seen. Opening the blog from
there clears it. Gramps Connect looks for new posts once a day. The first
time it looks, it only notes the posts already there, so you aren't told
about old ones. What you've seen is remembered in this browser.

To stop it, switch off **Check for Gramps Connect news** in
**Preferences → General → Notifications** (see [Gramps Connect news](#gramps-connect-news)).

### This wiki, inside the app

**Help → Documentation** opens this wiki's pages inside the app, with
sidebar navigation, links between pages and images, rather than switching
to a browser tab. An "Open on GitHub" link still reaches the real wiki page
for anyone who wants to edit or comment. Help → About's "Read the overview"
link opens this wiki directly in a new tab.

### Supporting Gramps Connect

**Help → About** ends with a link to the ways to support Gramps Connect's
development. It opens [How can I support Gramps Connect?](FAQ#how-can-i-support-gramps-connect)
in a new tab, which lists the current options, so they can change without
a new version of the app.

### Searching the wiki

The search box at the top of Documentation's sidebar searches every page
of this wiki, in the language you're reading it in. Results show the page
and section with the matching words highlighted; click one to jump
straight to that section, where the
matches stay highlighted until you follow a link or go back. Search ignores case and accents, so "eintrage"
finds "Einträge", and Chinese, Japanese and Korean phrases are matched as
written. Press Esc to clear it.

### Translated pages

If a page has a translation for the app's current language, Documentation
shows that instead, falling back to English for any page not yet
translated. Translations are ordinary sibling wiki pages, e.g.
`Home.de.md`. The sidebar is translated the same way.

The wiki has German, French, Spanish, Dutch and Simplified Chinese
translations; more languages are planned.
