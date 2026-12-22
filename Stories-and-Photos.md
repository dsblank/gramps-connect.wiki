<!-- wiki-i18n:available-in:start -->
🌐 *Also available in: [Deutsch](Stories-and-Photos.de) · [Español](Stories-and-Photos.es) · [Français](Stories-and-Photos.fr) · [Nederlands](Stories-and-Photos.nl) · [简体中文](Stories-and-Photos.zh_CN)*
<!-- wiki-i18n:available-in:end -->

# Stories and Photos

Ways to tell your family's story: generated life stories, a family blog,
and photos you can compare and tag.

## Life stories

For any person or family, the app puts together a narrative slideshow of
their lives: their events, the places they happened, and any related
photos, with a short written description for each moment. These are
editable, not fixed.

![Editing George VI's story: picking the slide for his birth, adding a sentence to its text, then playing it full screen with Present, where the new sentence shows under the photo of York Cottage](images/stories.gif)

### Starting a new story

There are two ways to start one:

- **From the Stories page:** click **New story**, choose **A person** or
  **A family**, and find them by name or Gramps ID.
- **From the person or family:** use the **+** in the Stories section of
  their details.

Either way, the story is made from their events and is added to their
Stories, so it's listed both on the Stories page and with them. **New
story** is offered to anyone who can add to and edit the tree.

### Options when generating a story

Generating a story offers a couple of options first:

- **For a person:** whether to pull in their families too (spouse,
  children, parents, siblings), not just their own events.
- **For a family:** which members' own births and deaths to include.

### What a generated story says

Each slide starts with one sentence, which you can then rewrite. The
sentences are written in English, whatever language the app is in, so
rewrite them in your own words if you write in another. People
are named the way you'd say them, given names first ("George V
Windsor"), with no ID. A suffix such as "Jr" or "III" is kept, but a
title that a GEDCOM import stored as a suffix ("King of England") is
left out.

When a moment belongs to a relative, the sentence says who they are:
"His father, George V Windsor, was born…", "Her parents, … were
married…", "Their daughter, … died…". The opening slide counts the
moments and gives the person's years, for example "13 moments from the
life of George VI Windsor (1895–1952)."

Places in the sentences leave out empty parts of the place's name, codes
such as postcodes, and a part that only repeats the one before it, so
", Florence, , Florence, Italy" reads "Florence, Italy". An event's own
description is added after the sentence, without the footnote markers
("[124]") that text copied from Wikipedia carries, and cut to its first
sentence when it's long. It starts with a capital letter even when the
description doesn't.

### Events without a ready-made sentence

Common events have a sentence of their own ("was born", "were married",
"retired"). Any other event is named instead, followed by who it belongs
to: "Cause of death of Abraham Lincoln on 14 Apr 1865 in Ford's Theater,
Washington DC, USA." Gramps' own event types are written in ordinary
sentence case there ("Cause of death", not "Cause Of Death"). A custom
event type keeps the capitals you gave it, since it may contain a name or
an abbreviation.

Record-keeping that a GEDCOM import leaves behind as events, such as
"_UPD" (when the record was last changed), an ancestor number, or a
"Reference Number" with no date or place, doesn't get a slide.

### Photos on a generated story

A slide shows the event's own photo if it has one. Otherwise it shows
the portrait of whoever the moment is about, and for a couple's event,
such as a marriage, both spouses' portraits. Failing that, it shows a
photo of the place. The person's own events don't repeat their
portrait on every slide: like any slide left with no photo, they show
the opening slide's photo.

### Editing a story

Editing a story is laid out like the editor for downloaded stories (see
[Changing a downloaded story](#changing-a-downloaded-story)): the
slides as a list on the left, the chosen slide's fields in the middle,
and the story itself playing on the right. On a narrow screen the three
are stacked instead.

Each row in the list shows the slide's first photo, and its title, or its
event when it has no title of its own. Click a slide to edit it, and
drag the grip (⋮⋮) at its left up or down the list to move it (see
[Dragging to reorder](Data-Model-and-Editing#dragging-to-reorder) for
touch and the keyboard). **Story**, at the top of the list, holds the
story's own settings (see below).

A slide has a title, an event, its text and its photos. The event decides
the slide's date and place, and those come from the tree each time the
story is shown. Beside the slide's heading, **Duplicate** makes a copy
right after it, and **Delete** removes it.
**Add slide**, under the list, puts a new, empty slide right after the
one you're editing.

### Story settings

**Story**, at the top of the slide list, has the story's title and two
settings:

- **Language**: the language the story is written in, as a short code
  such as `en`, `de` or `fr-CA`. A downloaded story records it, so the
  viewer's buttons are in that language where it has them.
  Left empty, a download uses the language Gramps Connect is set to.
- **Map**: how the map starts when the story plays. **Viewer's choice**
  (the default) and **Today's map** start on the present-day map,
  **Historical maps for each slide's year** starts on the map of each
  slide's era, and **No map** plays the story without one. Readers can
  still switch between today's and historical maps while watching.

Both apply to Present, to the preview beside the editor, and to
downloads.

### Several photos on a slide

A slide can show several photos. **Select existing…** picks one from
your tree's media, and **Upload photo** adds new ones from your
computer (they become media in your tree straight away, even if you
then cancel the story). Drag a photo by its grip (⋮⋮) to put them in
order, and **Remove** takes one off the slide, leaving it in your tree.

When the story plays, the slide shows its first photo, with a small
thumbnail of each photo underneath: click one to show it instead. Downloaded stories
keep every photo, except any left out by the privacy options, which
are checked photo by photo. Only images appear on a slide: a PDF or
other file can be added but isn't shown. A slide with no photos of its
own shows the opening slide's first photo, as before.

### Presenting a story

**Present**, under the story's title, plays it full screen, one slide at a time. Use the
arrow keys or swipe to move between slides. When the story has places,
a map fills the background and moves to each slide's place. A place
with only a point is shown with its region around it (Le Havre with
Paris and London in view), so you can tell where it is. A place with a
shape or historical map overlay is framed around it, but never closer
than the town it's in. Shapes keep the
color and fill opacity they were given in the map overlay editor, as on
the Map view.

The opening slide shows where the whole story happens: the map takes in
all of its places at once, with a dot on each. From the first moment on,
a pin marks the current slide's place, and a slide without a place
leaves the map where it was, with the pin dimmed.

### Formatting a slide's text

A slide's text can use **bold** and *italic* (the buttons above the text
field, or `**bold**` and `*italic*` typed directly). Line breaks you type
are kept when presenting, and a blank line starts a new paragraph.
Nothing else is treated as formatting, so the text looks the same in a
downloaded story as it does here.

### Downloading a story

**Download**, next to **Present** on a story, saves it as a single
`.story.zip` file: every slide's text, dates and places, its photos, and
any map shapes and historical map overlays. The file needs nothing else
to open: no Gramps Connect, no server, no account. It's a snapshot, so
later edits to your tree don't change a story you've already downloaded.

Photos are resized for viewing on screen and saved in a compact format.
Their hidden metadata, such as camera details and GPS location, is
removed. Your originals in the tree aren't touched.

The format is open and documented, so other programs can make and show
stories too. The specification and examples are in the
[gramps-connect-stories](https://github.com/dsblank/gramps-connect-stories)
project.

### Privacy options when downloading

A downloaded file leaves your tree's access controls behind, so the
Download dialog asks what to include:

- **Include data marked private** (off by default). Off leaves out slides
  about private events or people, private photos and map overlays, and the
  place of any slide whose place is private. Only shown if you can see
  private records; if you can't, they were never sent to you.
- **Include living people** (off by default). Off leaves out slides about
  anyone who may still be living, and any photo they appear in, using the
  same rule as Gramps' own exports.
- **Include record IDs** (off by default). Adds the Gramps IDs of the
  story's events and photos, so someone with access to your tree can find
  the records again.

As you change the switches, the dialog shows how many slides and photos
will be included and what's being left out. Text written into a slide is
never changed, so check it doesn't mention anyone you're leaving out. A
story that's itself about a living or private person can't be downloaded
until you turn the matching switch on.

### Sharing a downloaded story

A downloaded `.story.zip` is a single file you can email, put on a USB
stick, or share through any file-sharing service. Whoever gets it can
open it in the [Gramps Connect Story Viewer](https://dsblank.github.io/gramps-connect-stories/),
a free web page that plays it exactly as **Present** does: pick or drop
the file, then use the arrow keys or swipe between slides. The story is
never uploaded; it stays on their computer.

To show a story on a blog or family website, the Story Viewer page has a
short snippet to paste in.

### Sharing a story by link

If you keep the file on a website, the Story Viewer can open it from
there. Paste the file's address into **or paste a link to a .story.zip**
under **Open a story…** and choose **Open link**. The story opens, and
the page's own address becomes a link straight to it: the viewer's
address with `?src=` and the file's address added.

While a story opened this way is playing, **Copy link** in the bar along
the top copies that link, including the slide you're on, so whoever
opens it starts there. A story opened from a file on your computer has
no link to share, so the button isn't shown.

The website holding the file has to allow other sites to fetch it.
GitHub and GitHub Pages do; share links from Dropbox, Google Drive and
OneDrive usually don't, because they lead to a preview page rather than
the file. If it can't be fetched, the viewer says so.

### Changing a downloaded story

A downloaded story can be changed without Gramps Connect, in the
[Story Editor](https://dsblank.github.io/gramps-connect-stories/edit.html),
or with **Edit** while a story is open in the Story Viewer. You can
change titles, dates and text, add or swap photos, set or move each
slide's place on a map, draw shapes and lay scans of old maps over it,
and add, remove or reorder slides. The preview beside the form shows
each slide as readers will see it.

The Story Editor is in your browser's language when it's German,
Spanish, French or Dutch, and in English otherwise.

**Save** writes the changes back into the file you opened in Chrome and
Edge; other browsers download a new copy. Unsaved work is kept in the
browser, so closing the tab doesn't lose it. Like the viewer, the editor
works entirely in your browser: the story is never uploaded. The one
exception is **Find on Wikidata**, which sends a place's name to Wikidata
when you click it.

Changes made there stay in that file and never go back to your tree.
Downloading the story again makes a new file from your tree as it is
then, without them.

### Photo captions and credits

When a story plays, each photo's caption and credit appear under it,
joined by a dot, and the credit is shown exactly as written. Earlier
versions put a "©" in front of every credit, which was wrong for
public-domain and freely licensed photos.

In Gramps Connect, both come from the photo's Media record, each time
the story is shown or downloaded:

- **Caption:** the media's description. One that's really a file name,
  like `York_Cottage.jpg`, is tidied to "York Cottage"; a camera's file
  name, like `IMG_2041`, gives no caption.
- **Credit:** Gramps has no field for this, so it's read from the
  media's attributes by name. A **Credit** attribute is used as it's
  written. Otherwise the credit is built from **Author**,
  **Photographer**, **Creator**, **Artist** or **Copyright**, then
  **License**, then **Source**, for example "John Fielding · CC BY 2.0 ·
  Wikimedia Commons".

In the Story Editor, you can type each photo's caption and credit
yourself. Write the credit the way the photo's licence asks: for example
"Jane Smith · CC BY-SA 4.0 · Wikimedia Commons" for a freely licensed
photo, or "© Jane Smith" for one you have permission to use.

## Articles and the family blog

Write your own articles, with a title, author, a formatted body and photos,
and download them as PDFs. An article you want the family to see can also be
shown in the blog.

The **Articles** view in the sidebar lists every article, newest first. Click
View to see one full-screen. A checkmark in the **In the blog** column
marks the ones shown in the blog, and only those show up in the Blog
section on Home.

Under the hood, an article is an ordinary Source tagged "Article" with its
body as an attached Note, so it's searchable and editable like any other
record. One shown in the blog is also tagged "Blog". Posts written before
there were articles have only that tag, and show up in the same list, as do
any tagged "Report" while articles were called reports.

### Showing an article in the blog

At the top of the writing page is a **Show in the blog** box. Tick it to
make the article a blog post, and clear it to take it back out of the blog
without deleting anything. The same box is there when you edit.

### Articles in the Sources list

A source tagged "Article" or "Blog" is an article wherever you meet it, not
only in the Articles list. In the Sources list, or after following a link
to it, its details have the same **View**, **Download** and **Edit**
buttons, and **Edit** opens the article editor.

The standard Source editor is still there as **Edit as a source** at the
top, for the fields an article doesn't use, like publication details and
repositories. Articles has it too.

### A post's details

Selecting a post shows its text, written out in full with the note's
Gramps ID, type and when it last changed, above its tags, photos and
notes. Click the note's ID to open it in the Notes list.

### Writing a post

**New article** in the Articles view opens a full-screen page made for
writing a whole story: a large title, the author, the post's photos, and
a wide writing area. The text is written with the same editor as any
note, so it can have bold, italics, highlights, colored text, links to
people and other records, and pictures placed in the text (see
[Formatting a note](Data-Model-and-Editing#formatting-a-note)).

The first photo under **Media** is shown large at the top of the post and
the others as a row of thumbnails under the text; drag a photo by the
grip (⋮⋮) at its left to change the order. For a picture in the middle of the story, use
the editor's image button instead.

### Showing part of a picture

A picture placed in the text doesn't have to be the whole photo. To show
just a detail, such as one line of a census page or one face in a group,
click the picture in the editor and choose **Crop**. The list shows the
boxes already drawn on that photo, on the people, citations and other
records that use it, each with a small preview. Choose one and the text
shows that part, enlarged, in the post and in its PDF.

The note doesn't keep a copy of the box, only which record it comes from.
Change the box where it's drawn, in that record's Media section, and every
post using it shows the new part. If that box or record is later removed,
the whole picture is shown instead. To make a new box, draw it in the
Media section of the record it belongs to, then choose it here. **Show the
whole picture** in the same list undoes the crop.

The photo itself is never changed.

### Putting a map in a post

To show where something happened, click **Map** in the editor's toolbar
and pick a place; only places with coordinates are listed. A picture of the map around that place, with its pin
and name, is added to the text. It shows in the post, where clicking it
opens the place in Maps, and in the PDF.

The post only remembers which place, so if the place's coordinates are
corrected, every post with that map follows. The map is zoomed for the
kind of place it is, closer for a house than for a country. A place that has
been deleted, or whose coordinates were removed later, shows no map. In the PDF, a
place marked private is left out unless you choose to include private data.

If the place has map overlays, they are drawn on the map, and the map is
zoomed to fit them (see [Maps](Maps#pictures-of-a-place-with-overlays)).

### Choosing where the sources go

When a post links to citations or sources, its PDF numbers them in the
text (1a, 2b…) and lists them under a **Sources** heading at the end.
To put that list somewhere else, such as before a closing paragraph or
ahead of the photos, click the **Bibliography** button in the editor's toolbar.
It adds a line reading `{{bibliography}}`, and the list is written there
instead of at the end. Move or delete the line like any other.

While reading the post on screen, that line shows as a note that the
sources are listed in the PDF. A post with no such line keeps its list
at the end.

### Writing with a live preview

On a wide window, the writing page is split in two: the writing on the
left and the post as it will read on the right, updating as you type. It
shows the lead photo, pictures and their crops, the map, and where the
sources will go. On a narrower window, the **Write** and **Preview**
switch at the top shows one at a time instead.

### Editing a post

Select an article in the Articles view and click **Edit**, next to **View**. The
post opens in the same full-screen page used for writing it, with its
title, author, photos and text as they are now. **Save** puts your
changes back into the same post; a photo you keep stays as it was,
including any crop.

An edit isn't kept as a draft the way a new post is. **Close** with
unsaved changes asks before throwing them away. **Edit** is only offered
to someone who's allowed to edit the tree.

### Drafts of a post

What you write is kept in your browser as you go, so **Close**, a reload
or a closed tab doesn't lose it: the next **New article** picks up
where you left off. The draft is cleared when you **Save**, or when
you choose **Discard**. It's kept separately for each tree and user, and
only in that browser.

Escape doesn't close this page, so an Escape meant for a toolbar menu
can't close the post by accident.

### Downloading a post as a PDF

Select an article in the Articles view and click **Download**, next to **View**, to
save it as a PDF you can keep, print, or send to relatives who don't use
Gramps Connect. While reading a post full screen, the download arrow at
the top right, beside the close button, does the same. The PDF has the title, author and date, the lead photo,
the text with its formatting and pictures, and the other photos two to a
row with their descriptions.

Choose **A4** or **Letter** paper; the choice starts at whichever is usual
where you are. The PDF is made in your browser (or the desktop app), so
nothing is sent anywhere.

### Sources in a downloaded post

Links can't be clicked on paper, so the PDF writes out the sources
instead. Each link in the text to a citation or a source gets a small
number after it, and **Sources** at the end lists them in the order the
post first mentions them, the way Gramps' reports print endnotes: each
source once, with the citations of it lettered below (so a mark reads
"1a"). Each one is written in the same format its own Citation panel
uses. To have a fact's source written out, link the words to the
citation when you write the post.

A link to a web page stays clickable, with its address printed after it.
A link to a person, place or other record is just its text.

### Privacy when downloading a post

If you can see data marked private, **Include data marked private** is
offered, and is off to begin with. Off leaves out photos and citations
marked private, and citations of a private source, and the dialog says
how many it leaves out. A post that's itself marked private can only be
downloaded with the switch on, since its text can't be left out. Text
written into the post isn't changed, so check it doesn't mention anything
you'd rather not share.

## Photos on a record

### Choosing which photo comes first

A person, family, place or other record can have several photos, and
the first one is the picture used for that record: it's a person's photo
in the boxes on the charts and on the Home page, the photo a generated
story uses, and the picture Gramps itself shows for them.

To change which comes first, open the record and, under **Media** in the
pane beside it, drag a photo by the grip (⋮⋮) at its left and drop it at
the top. The grips appear when you can edit and the record has more than
one item under **Media** (see
[Dragging to reorder](Data-Model-and-Editing#dragging-to-reorder)).

The record's edit form has the same grips on its **Media** list; there
the new order is kept when you **Save**. Moving a photo keeps its
selected region (the crop used for a face), and each move can be undone
from the record's History like any other change.

### Citations and notes on a photo's link

The link between a record and a photo or document can carry its own
citations, notes and attributes. For example, a note can say who
identified the person in a group photo, or a citation can give where a
copy of a certificate came from. In Gramps these belong to the link,
not to the record or the photo.

Click a photo under **Media** on a record's page, or a record under
**Referenced by** on a photo's page. The lower pane starts with
"**Mary Smith** in **Wedding photo 1920**", a small picture of the
selected region and **Edit relationship**, followed by any citations,
notes and attributes the link has.

**Edit relationship** opens one dialog for the link: **Change region**
picks a different part of the image (as the ✂ button on the row does),
and below it are the link's citations, notes and attributes, each with
**+** to add. **Save** keeps everything at once (see [Editing a
relationship](Data-Model-and-Editing#editing-a-relationship)).

Changes are saved to the record that holds the photo, and can be undone
from its History.

### Photos on the Home page

The Home page shows each record's first photo beside it: your home
person, and the people, families, places and other records listed under
Recently visited, Change Log, Bookmarks, Anniversaries and Blog. A photo
uses the same region (the crop chosen for a face) as on the charts. A
record without a photo shows its usual icon instead, as do discussions
and stories.

Clicking the photo opens the record, just like clicking its name. From
there you can go on to its charts, map and so on.

## Photo comparisons

Place two photos on top of each other. This is useful for "then and now"
pairs, or comparing photos of the same person at different ages.

### Adding a photo to compare

On a photo's page, click "+" next to **Comparisons**. Search for another
photo already in the tree, or click **Upload image** to add one from your
computer, such as a better scan, a restored copy or the same house today.

The uploaded image becomes a new item in the Media list, linked to this
photo as a comparison and ready for the slider. It isn't added to the
people or places the original photo is attached to; use "+" on their
pages if it belongs there too.

## Tagging photos

Draw a region on a photo to mark who or what's in that part of it. Open the
photo full-screen and click a tagged face or object to jump straight to
that person's or record's page.

### Identifying people in a photo

In the full-size view of a photo, the round button beside the zoom
buttons, **Identify someone in this photo**, lets you mark who's in it. It's
there for anyone who can change the tree.

With it on, the button turns yellow and dragging draws a box instead of
moving the photo. You can still zoom in first to reach a small face. Draw a
box around someone's face, and **Who is this?** opens under it. Type a name
to find them in the tree, or choose **New Person** to add someone who isn't
in it yet; their first name and surname are filled in from what you typed,
and you can change them before adding.

It stays on, so you can box several people in a row. Esc drops the box
you're drawing, then turns it off, then closes the photo.

Each person is saved as soon as you name them, with a notice that has
**Undo**. On the [Evidence Board](Evidence-Board#photos-and-the-people-in-them)
it waits as a loose end until the board is saved instead.

## Folders for photos and documents

The Media list shows your photos and documents in folders, the way a file
manager on your computer does. Folders are kept in the family tree, so
everyone working on it sees the same ones.

### Showing media as folders

The folder tree is on the left, with **Media** at the top holding every
other folder. The open folder's folders and files are in the middle, as
pictures.

Opening a folder shows its details in the pane on the right: how many
files are in it, how many folders are inside it and how many files there
are in all, and what kinds of files they are. **Add media here** adds
files to it, and **Select the files** selects every file in it, ready to
move together. Click a file to see that file in the pane instead.

The switch at the top right of the Media list changes between folders and
a list with columns, like the other lists; **Columns** is there while it
shows the list. The app remembers which way you left it, and which
folders you had open.

Going to a file from somewhere else, such as a person's photos or
History, opens the folder it's in and shows it.

Click a folder to open it; the arrow beside a folder opens or closes it
without leaving the folder you're in. With the folder tree focused, the
arrow keys move around it and Enter opens a folder.

Drag the line between the folder tree and the files to make the tree
wider or narrower. Double-click the line to put it back. The width is
remembered in this browser, separately from the Places tree's.

A file is in a folder because someone put it there. Files that came from
Gramps on a computer with their own folders show up in those folders, and
new uploads start in **Media** at the top.

Searching or filtering the list shows the matches in the open folder and
the folders inside it. Open **Media** to search everywhere.

### The System folder

Some media records aren't family photos or documents: they're things the
app keeps for you, such as Gramplets, saved filters, custom rules, list
columns, map overlays, and reports and exports. These go in **System**, in
a folder for each kind, each with its own small picture, so they stay out
of the way of the family's files. Each kind is still used from its usual
place (the Gramplets menu, the Filters dialog, the Output list and so on).

Files in System can't be moved, and nothing can be moved into it. In the
list view they're shown as before.

### Moving files into folders

Drag a file onto a folder: in the folder tree, in the path above the
files, or a folder among the files. Dragging one of several selected files
moves them all. While you drag, a closed folder opens if you hold the
files over it for a moment.

You can also select files and use **Move to folder…**, which works
without a mouse and on a phone or tablet. Click one file, Ctrl-click (Cmd
on a Mac) to add more, Shift-click to take every file in between, or press
Ctrl+A (Cmd+A) to take every file in the folder.

The pane on the right shows a file's **Folder** under its date, in the
list as well as in folders. **Move…** beside it moves just that file,
without switching to folders.

A move is saved as one change with a notice that has **Undo**, however
many files it moved. Moving needs Editor rights or above.

### Adding files to a folder

While the Media list shows folders, new files go into the open folder:
**Add media** in the pane on the right, **Add → Media…**, and files
dragged onto the window from your computer all land there, and the notice
says which folder they went to. Files added while **System** is open go
to the top, **Media**, instead.

On the Evidence Board, **Got a lead?** asks which folder a new scan or
photo goes in, under **Put it in folder**, and remembers it for the next
one.
A file that's already here can start one too: select it and click **Got
a lead?** above its details (see
[Starting from a file already in the tree](Evidence-Board#starting-from-a-file-already-in-the-tree)).

Every file you add keeps its own name, such as *grandma 1923.jpg*, as its
title and as an attribute called **File name**, even though the server
stores it under a name of its own. Downloading the file later gives it
back that original name. A file added before names were kept downloads
under its title instead, such as *Grandma 1923.jpg*, rather than the
string of letters and numbers the server stored it as.

In a family tree [used straight from desktop Gramps](Installing#adding-photos-to-a-tree-from-gramps),
the file on your computer keeps its own name too, in a matching folder.

### New folders

**New folder** makes a folder inside the open one. **Move to folder…**
can also make one: pick a folder, then type a name for a new folder inside
it. A new folder is only kept once you move files into it.

### Renaming and removing folders

With a folder open, the pane on the right has **Rename folder…** and
**Remove folder…** for anyone who can change the tree.

Renaming keeps everything inside the folder in its place, folders inside
it included. If a folder with the new name is already there, the files are
put together with its files.

Removing a folder doesn't delete any files: what was in it moves up into
the folder above, and so do the folders inside it. Either way it's saved
as one change with a notice that has **Undo**.

### What a folder changes

Putting a file in a folder doesn't move the file on the server or on
anyone's computer, and the file stays attached to the same people, places
and events. Gramps keeps the folder as an attribute on the media record
called **Folder**, so it also shows in the media editor's attributes, in
Gramps Connect and in Gramps.

### Checking media files

**Tools → Check Media Files…** looks over every media record, like
Gramps' Media Verify tool, and lists what needs attention, each with a way
to fix it. It's for anyone who can change the tree, and it only checks when
you open it, since finding missing files means looking for every file.

- **Files that can't be found**: the record is there but the server has
  no file for it. **Upload the file** puts the same file back where the
  record expects it; a different file is refused. **Restore several from a
  ZIP…** does many at once.
- **Files saved with a full computer location**, such as
  *C:\Users\…*, which the server can't reach. If the files were copied
  into the tree's media folder, or a folder of files has moved, give the
  start of their locations and what it should become: **Change N
  records** changes them all as one change, then checks again and says
  how many files are now found, with **Undo**. Files that aren't in a
  folder of their own then show in the folder their new location names.
- **The same file added twice**: records holding exactly the same file.
  **Compare and merge** keeps one record and moves everything attached to
  the other onto it.

Click a record's title to go to it in the Media list. A file that can't be
found also says so in the pane on the right, with a link to this check.
