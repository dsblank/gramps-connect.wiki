<!-- wiki-i18n:available-in:start -->
🌐 *Also available in: [Deutsch](Maps.de) · [Español](Maps.es) · [Français](Maps.fr) · [Nederlands](Maps.nl) · [简体中文](Maps.zh_CN)*
<!-- wiki-i18n:available-in:end -->

# Maps

See where events took place, draw on the map, and lay old maps over the
real terrain.

![George VI's places on the map, then In context adding everyone else's, zoomed out to Europe, switched to Historical and dragged back from 1952 to 1553, when the borders show the Kingdom of France and the Polish Crown](images/maps.gif)

## Events on the map

The map shows where the events in your tree took place.

### Filtered lists don't hide anything

The map and the timeline always cover the whole tree. Searching or
filtering the Events, Places or Media list narrows that list only: the
map's markers and the timeline's events stay as they were, and clearing
the filter changes nothing on them.

The same holds for charts and the relationship chart. A person, family
or ancestor left out of a filtered People or Families list still shows
with their name and dates.

### Coordinates in any Gramps format

A place's latitude and longitude can be written in any of the forms
Gramps desktop accepts: decimal degrees (`42.6986`), degrees, minutes and
seconds (`42° 41′ 55″ N`, `N42º41'55"`), decimal minutes (`42°41.92'N`),
or colon notation (`42:41:55`). Each is placed exactly where Gramps puts
it, including the south and west signs.

The direction letters can also be your interface language's own, just as
Gramps desktop reads them in its language: `O` for west in French, `O`
for east in German, `С`/`Ю`/`В`/`З` in Russian, `北纬`/`东经` in Chinese,
and so on. Because the same letter can mean different things in different
languages, these are read in the language Gramps Connect is currently set
to. The English N, S, E and W always work, in every language.

### Show only the places from certain years

Turn on **Places with events in** above the map and drag both ends of its
slider to choose a range of years. Only places where something happened in
those years stay on the map. The map underneath doesn't change.

## Historical maps

Switch the map's appearance to look the way the area did during a
historical period, rather than a modern map.

Choose **Historical** above the map, then set the **Map year** with its
slider or by typing a year. The borders and roads become those of that
year, and so do any [overlays that have dates](#when-an-overlay-appears).
No places are hidden.

This is separate from **Places with events in**, so you can use both: the
places from 1850 to 1900, say, on a map of 1840.

The map year covers the years of the events on the map. When you select a
place whose overlays have earlier or later dates, it reaches those too.

## Map overlays

A map overlay is something drawn on the map: a family farm's boundary, a
route someone traveled, or an old survey map or photo laid over its real
location.

### Overlays belong to places

Every overlay belongs to at least one place, and is added from that
place's own **Map overlays** section. One button offers both drawing a new
overlay and attaching an existing one.

An overlay can belong to several places at once (a boundary or route that
covers more than one, say). It just can't be attached to the same place
twice.

### Starting from a map file

You can also start from a map file, such as a GPS track of a walk to a
family grave, or a parish boundary downloaded from a mapping site. In the
place's Map overlays section, **+ → Upload map file** picks one or more
`.kml`, `.kmz`, `.geojson` or `.gpx` files.

Each file is kept exactly as you uploaded it, in the place's ordinary Media
list, and a map overlay is made from it alongside. The overlay is what
draws on the map and what you edit. This needs Gramps Web API 3.24 or later
to recognize the file types.

#### Map files already in your tree

A map file that's already in your tree (uploaded as ordinary media, or
attached in Gramps desktop) has a **Make map overlay** button instead. It
adds the new overlay to every place the file is attached to.

#### What's kept from the file

Overlays keep everything the file had: names, descriptions, a GPS track's
times, multi-part shapes, and the file's own colours where it sets any.
Elevations aren't kept.

Pictures inside a `.kmz` file, such as a scanned map laid over the ground,
are left out, and a message tells you so. To show one on the map, add the
picture to your media and place it as an [image overlay](#image-overlays).

A shape the file gave no colour stays without one when you save in the
map overlay editor, so it's always drawn in the map's own colour (which
changes with light and dark mode) until you pick one for it. The editor
shows it in that colour too.

A shape the editor can't change, such as a region with a hole in it or one
whose outline crosses itself, is shown dashed and saved exactly as it was.

### Finding a place's outline

You can put the real boundary of a county, state, country or other place on
the map without looking for a map file. Open the place, and in its Map
overlays section choose **+ → Find an outline**.

It opens with the place's name already searched for, in two sources at once:

- **Atlas**: counties, states and territories of the United States, with
  every version of their boundaries. See
  [below](#us-county-and-state-outlines-over-time).
- **Wikidata**: places all over the world. These are usually today's
  boundaries, and say so. Counties, states and countries often have one, but
  most towns and townships don't.

Each result says which of the two it's from and when or where it is, and
those that match where your place is come first. If the one you want isn't
there, type another name, and add a state or country to narrow it down.

Pick a result to see it drawn, with a dot where the place's coordinates are.
**Add outline** puts it on the place, and the message that follows has an
**Undo**.

Before you add one, the window tells you:

- which overlays the place already has. An outline that came from the same
  source is marked **Already added** and can't be added twice.
- when an outline looks like another place's. Decatur Township, Indiana, is in
  Marion County, so choosing the outline of Decatur County, in another part of
  the state, gives a warning. You can still add it. This check only knows
  counties and states in the United States, and needs the place to be inside
  its county or state in your tree.
- when the place's coordinates aren't inside the outline.

If neither source has an outline, you can
[draw one](#drawing-and-editing) or upload a map file.

### US county and state outlines over time

Counties in the United States were split, merged and renamed, some of them
dozens of times, and states grew out of much larger territories. The Atlas
outlines in **Find an outline** have every version of a boundary, and change
with the historical map's year.

The one with the place's name is suggested, using the place's type, the state
it's in or its coordinates to tell the many Washingtons and Jeffersons apart.
If it's not the one you want, type a name; a former name works too, so "Cass,
Georgia" finds Bartow County.

The preview shows how the boundary changed. Move the slider to step through
its versions, each with its dates and what happened ("CASS renamed BARTOW").
**Add outline** then adds all of them to the place as one overlay.

To see it, open the place on the map, switch the map to Historical and move
the year. A map that isn't showing a particular year has the latest version.

A state's outline starts with the territory or republic it was before, so
Iowa begins as Iowa Territory, which reached to Canada. Territories that were
split up or renamed have outlines of their own: try "Dakota Territory",
"Northwest Territory", "Orleans Territory" or "Louisiana Purchase".

Good to know:

- States and territories start in 1783, at the end of the Revolutionary War.
  There are no outlines of the British colonies as a whole, but many colonial
  counties are included, some from the 1630s.
- The outlines come from the Newberry Library's
  [Atlas of Historical County Boundaries](https://publications.newberry.org/ahcb/).
  It ends in 2000, so newer changes and counties aren't included.
- They're simplified, and usually within about 80 meters of the Atlas's own
  detailed ones. That's fine for seeing which county a town was in, but not
  for deciding which side of a line a house stood on.
- They're downloaded from
  [a website on GitHub](https://github.com/dsblank/historical-county-outlines),
  which is only told which outline you're looking at.

### US land survey parcels

Land patents and many deeds in the United States don't give an address. They
describe a farm by its place in the government's land survey: "the NW¼ of the
SW¼ of Section 14, Township 5 North, Range 5 East of the 3rd Principal
Meridian". You can turn that into an outline on the map.

Open the farm's place, and in its Map overlays section choose
**+ → US land survey parcel**. Paste the description, or fill in the state,
township, range, section and part yourself. The state is filled in for you
when the farm's place is inside one. The drawing shows the parcel in its
section, with a dot where the place's coordinates are, and **Add outline**
puts it on the place.

- **Part** is a quarter or half, or several, as the deed writes them: "SE¼",
  "NW¼ SW¼" (the northwest quarter *of* the southwest quarter), "N½ SE¼" or
  "Lot 3". Leave it empty for the whole section, and leave the section empty
  too for the whole township.
- **Meridian** appears when a state has more than one township with the same
  numbers. If neither the description nor the place's coordinates say which
  one it is, you choose.
- **Add another parcel** is for a farm made up of several. They're added
  together as one overlay. A description that names more than one is read only
  as far as the first, so add the others one at a time.
- If the place has no coordinates, they're set to the middle of the first
  parcel, unless you untick that.

The message that follows has an **Undo**, which takes back the outline and the
coordinates it set. On the map, the Overlays panel shows each parcel with the
description you pasted.

Good to know:

- The outlines come from the
  [Bureau of Land Management](https://gis.blm.gov/arcgis/rest/services/Cadastral/BLM_Natl_PLSS_CadNSDI/MapServer),
  which is sent the township and section you're looking up, but nothing else
  from your tree.
- In many places it only has whole sections. A quarter or half is then worked
  out by dividing the section evenly, and is marked **Approximate**.
- A numbered lot is only found where the Bureau has its outline. Where it
  doesn't, you can add the whole section instead.
- It's the survey as it's mapped today, which can differ a little from the
  original one. Don't use it to settle a boundary.
- 30 states were surveyed this way. The original thirteen colonies, Texas,
  Kentucky, Tennessee and a few others weren't, and neither was land described
  by its corners and neighbors ("beginning at a white oak…").

### Drawing and editing

The drawing editor places lines, shapes and images. A description is
required before an overlay can be saved.

### Image overlays

Drag an image's four corners independently (free-transform warping) to line
it up with the real terrain. Each image overlay has its own opacity and
stacking order, which decides which one sits on top when several overlap,
like an old county map layered under a more detailed township survey.

A newly added image starts out named after its own media description, the
name the Overlays panel lists it under. Change or clear it in the
overlay's name box.

### The Overlays panel

Once saved, a live panel on the map lists every overlay, drawn region and
line (a route, or a GPS track) on the open place *and* on whatever it
encloses. Opening a state shows its own overlay alongside each of its
counties'.

If the next level down has no overlays of its own (say a country whose
regions carry no outline but whose smaller divisions do), the panel keeps
descending until it finds a reasonable number of overlays or runs out of
places.

In the panel you can:

- hide any overlay,
- preview a different opacity for the rest of this session, a quick way to
  compare a modern map against an old one without touching the saved
  settings,
- click an overlay to fly the map to fit its full extent.

Turning a drawn region's opacity all the way down to 0% leaves only its
outline, which helps when several outlines overlap (a country, its states
and their counties) and the fills would hide the map underneath.

Images are listed first, then drawn regions, then lines. Regions and lines
follow the order they're drawn on the map: the open place first, then the
places inside it, level by level (a country, then its states, then their
counties).

Each row shows the item's own name. Uploaded map files often have no
names on their shapes, so an unnamed item uses its overlay's media
description instead (say "Indiana 1817"). If one file has several unnamed
items, they are numbered: "Indiana 1817 (1)", "(2)" and so on.

A child place's shape or image draws on top of its parent's, so a smaller
overlay never disappears under a larger one that encloses it.

### When an overlay appears

Shapes and images follow the historical map's year in different ways:

- **A shape** (a region, line or point) can have years of its own. Select
  it in the drawing editor and fill in **Years it shows**: a year, or a
  range such as "from 1850 to 1880". Left empty, the shape always shows.
- **An image** follows the date on the name of the place it belongs to. An
  old map on a place whose name is dated 1850 to 1880 shows only in those
  years, and one on a place with no date always shows.

Images from different eras at the same spot need their own place records
(one for the county-era name, one for the township-era one, say), since the
date lives on the place's name.

The Overlays panel gives the years beside each item, and says "hidden now"
for one that's off the map because of them. All the versions of
[a boundary that changed](#a-boundary-that-changed-over-time) share one row,
which gives the years, and any former name, of the version on the map.

#### A boundary that changed over time

One overlay can hold every version of a boundary. Give each version the
same name and its own years, and the map shows the one for its year. In the
year a boundary changed, that's the new one. A map that isn't showing a
particular year has the latest version.

Map files that already have dates on their shapes, such as those from the
[Atlas of Historical County Boundaries](https://publications.newberry.org/ahcb/),
work this way as soon as you upload them. A whole state is a very large
overlay, so for US counties it's easier to
[add them one at a time](#us-county-and-state-outlines-over-time).

### Coordinates filled in for you

A place doesn't need a latitude and longitude before you give it an overlay.
Saving a drawing, uploading a map file, attaching an existing overlay or
adding an outline you found fills them in when the place has none, using the
center of the overlay. Adding [US land survey
parcels](#us-land-survey-parcels) uses the center of the first one. A place
created just to hold a farm boundary or a route ends up on the map without you
looking up where it is.

For a boundary that changed over time, it's the center of the latest
version. Taking an outline back with **Undo** clears the coordinates it
filled in, too.

When several places share one overlay, each is spread out slightly around
that center, so they still show as separate markers. Existing coordinates
are never overwritten.

## A map picture in a place's side panel

A place with coordinates shows a small map picture under its name in the
side panel, with a pin on the spot, so you can see where it is without
opening Maps. Click the
picture to open the place in Maps.

The picture is zoomed to suit the place's type, the same way as on the
Evidence Board: a country shows the whole country, a town its streets. A
place with no type, or a custom one, is shown at about a town's scale.
A place without coordinates is shown in the middle of its
[map overlays](#map-overlays). With neither, there's no picture.

### Pictures of a place with overlays

When the place has map overlays (an old map laid over it, or an outline
drawn around it), the picture shows them and is framed around them, zoomed
in or out as far as it takes to fit them, instead of using the place's type.
The pin stays at the place's own spot, in the middle, so an overlay that
sits well off to one side of it makes the picture zoom out a little more.

This applies to the same small maps wherever they appear: the side panel,
the Places hierarchy's tiles, Places in time, the Evidence Board, and the
map in a blog post or article. A picture is drawn once per visit, so after
changing an overlay, reload to see the new picture.

## A map of the places inside a place

A place with other places inside it shows a map of those places
instead: a pin for each one that has coordinates, with the place's own
spot (when it has one) as a blue ring. It's in the place's side panel,
and above the tiles when you open the place in the Places hierarchy.
The pins only show where the places are; click the picture to open the
place in Maps.

The map is fitted to the pins, but doesn't zoom in further than the
broadest of the places needs: a county with only one town that has
coordinates still shows the county's area, not one street.

A line under the map tells you what's missing or odd:

- how many of the places have no coordinates, so you know what to fill
  in;
- any place far from all the others, which is often a coordinate typed
  with the wrong sign (a town in Indiana that lands in China);
- with more than 300 places, the pins are left out and the map just
  shows the area they cover.

## Looking up a place on Wikidata

Adding a new place first asks how you want to add it: manually, or from
Wikidata. Picking Wikidata opens the search right away; picking manual goes
straight to the usual fields. Editing an *existing* place offers the
Wikidata lookup as a button instead.

### What a lookup fills in

Search by name and confirm a match. Gramps Connect fills in the place's
coordinates and creates or links its whole enclosing hierarchy at once
(city, county, state, country), each with its own coordinates, instead of
you creating and connecting every level by hand.

Coordinates the place already has are kept. When Wikidata's are different,
the confirmation screen offers a **Replace the coordinates …** checkbox under
the place, off by default.

### Finding the right place in the results

The search first looks for places whose name, or one of their alternate
names on Wikidata, *starts with* what you typed. Typing a Wikidata ID such
as `Q2161311` finds exactly that place.

When nothing that's a place starts with what you typed, as with
"Hamilton Indiana" (the town is just "Hamilton"), the search tries again
more broadly. It looks for places whose name *or description* mention
your words, so "town in Indiana" counts. A note above the results says
when this happened. This broader search only returns things Wikidata has
coordinates for, which leaves out people and films but also any place on
Wikidata without a location yet. It searches once you pause typing, not
on every letter.

Each search brings back up to 50 matches, most relevant first: places
named exactly what you typed come first, then other places. Words you typed beyond the
name that appear in a result's description move it up, too. Within each
group the results keep Wikidata's own order.

Matches that aren't places (people, surnames, films, sports teams) are
hidden, judged by how Wikidata describes them ("town in Indiana" is a
place, "British racing driver" isn't). The count below the list says how
many were hidden; **Show non-places** brings them back, in case a place
was described in a way that didn't look like one. This only works for
English descriptions: searching in another language hides nothing.

When Wikidata has more matches, a **More results** button below the list
fetches the next 50 and ranks them in with the ones already shown.

### Disambiguation pages

Some Wikidata matches are disambiguation pages rather than places, such as
"Richland Township, Indiana", which only says that thirteen Indiana
townships share that name. These are always listed, with a
**Disambiguation** badge, even while non-places are hidden.

Picking one doesn't build a place from it. Instead, the list switches to
the places that its Wikipedia page links to, each with its full article
name ("Richland Township, Benton County, Indiana") and a short
description, most relevant first. Pick the right one to carry on as
usual. **Open page** shows the Wikipedia page itself, and **Back to
results** returns to the search.

The Wikipedia page used is the one in the search language when there is
one, otherwise English. Links that point to a broader disambiguation page
are kept so you can open them in turn. Other links, like the state or
"U.S. state", fall to the bottom or are hidden with the other non-places.

### Names and titles from Wikidata

Each place gets just its own name ("Indianapolis"), never the whole
hierarchy, so automatic place titles show it correctly in any place format
under **Preferences**. Its stored title is written in the active place
format, so it reads the same when automatic titles are turned off.

Names come in the active place format's language, or the interface
language when that format has none. Every other language your place formats
use is added as an alternative name, when Wikidata has a different name in
that language, so switching to a German format shows "München" rather than
"Munich". Search also runs in that first language. A language Wikidata has
no name for falls back to a language-neutral or English one.

### Recognizing places already in your tree

Before anything is created, each level of the hierarchy is checked against
your tree. A place already linked to that Wikidata entry is marked
**Existing**. Otherwise a place with the same name is offered as a
**Possible match**, which you can accept or turn down with **Incorrect
match, create a new one**. Accepting it links the place to Wikidata, so
the next lookup finds it as Existing.

The names compared include Wikidata's other names for a place, such as
"KY" for Kentucky and "USA" for the United States, so a tree that uses
abbreviations still matches instead of getting a second Kentucky.

When the place you're looking up already sits inside other places, those
enclosing places are checked first, with their alternative names too, and
capitals and punctuation don't count: "Washington DC" matches
"Washington, D.C.". Only after that is the rest of the tree searched, and
there the name has to match exactly.

### Reused places get the confirmed parent first

A level marked **Existing** is reused as it is, but applying the lookup
makes sure it sits inside the level above it, and puts that enclosing
place *first* in its list. Titles follow the first undated enclosing
place, so this fixes an existing county that was also linked to the wrong
state ("Benton County, MO" for a town in Arkansas).

Any other enclosing places it had are kept after the confirmed one, not
removed, since they may be deliberate, such as a dated boundary change.
Remove an unwanted one from that place's **Enclosing places** list.

### Replacing a place's name from Wikidata

Looking up a place that already has a name never changes that name on its
own -- it may be deliberately different from Wikidata's ("Grandma's farm
near Indianapolis"). When the existing name differs from the place you
picked, the confirmation screen offers a **Replace the name "…" with "…"**
checkbox under the place itself (off by default).

Ticking it gives the place Wikidata's name and a fresh title in the active
place format. The old name isn't lost: it's kept as an alternative name, so
it still shows up in search and in the place's names list.

The new name takes the old name's language (usually none) rather than
Wikidata's, so titles show it instead of the old one. Wikidata's name is
also kept as an alternative name in its own language. Places replaced
before this worked that way can be fixed with **Tools > Fix Place Name
Languages…** (see
[Data Model and Editing](Data-Model-and-Editing#fixing-place-name-languages)).

### Outlines from Wikidata

When Wikidata has an outline for the place, the confirmation screen has an
**Add its outline to the map** checkbox under it, on by default. A state or
country added this way shows its actual boundary on the map instead of just a
pin, like a hand-drawn overlay. If enclosing places are being created too, and
have outlines, another checkbox adds theirs.

A place that already has a map overlay says which, and starts with the box
off, so you only get a second one if you want it. If it already has this same
outline, there's no box.

The place's outline is added when you save the place, and a line in the
editor says so until then, with **Don't add it** if you change your mind.
Canceling the edit adds nothing to that place. New enclosing places are
different: **Apply** creates them right away, with their outlines.

You don't have to look a place up again just for its outline: use
[Find an outline](#finding-a-places-outline).

Each outline is filled with a color: a hue per place type (country, state,
county, city, ...), so every county reads as the same family next to a
state's outline, shaded by the place's Wikidata ID so neighbouring places of
the same type still look distinct. The outline is labeled with the place's
name, both in the overlay's media description and in the Overlays panel.
