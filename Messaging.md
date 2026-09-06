# Messaging

Gramps Connect has a built-in way to leave notes for the other people
working on the tree with you, without leaving the app or attaching a
sticky note to a printout. There are two flavors of it: a message about
one specific record, and a general note or to-do that isn't about
anything in particular.

## Message about a record

Most record types — People, Families, Events, Places, Repositories,
Sources, Citations — have a **Message** button in their detail panel.
Clicking it opens a chat-style thread: everything anyone has already said
about that record, oldest message first, each bubble showing who wrote it
and when, with your own messages aligned to the right. Type a reply and
send it, and it's added to the thread immediately — no need to wait for
the next sync tick to see your own message appear, though everyone else's
tab picks it up the normal live-sync way.

The thread is also visible from the record's own **Messages** section,
alongside its Notes and Stories, so it's easy to find again later without
having to remember to click the Message button.

## General messages and to-dos

The sidebar's **Messages** view is a tree-wide list, independent of any
one record — a running conversation attached to the tree itself rather
than to a particular person or place. Starting a message here from its own
"Add" button, rather than from a record's Message button, leaves it
unattached to anything.

An unattached message behaves like a to-do: it gets a **Mark done** button
instead of showing up in a conversation, and the Home page's To-Do panel
lists whichever of these are still open. A message attached to a record
instead shows up grouped into Home's Messages panel, one row per record
with unread activity — a glance at Home shows where the conversation is
happening, not a flat list of every message ever sent.

Anyone with edit permissions can mark a message done (or reopen it), and
anyone with delete permissions can remove one outright — there's no undo,
so deleting asks for confirmation first.

## Real names, not usernames

A message shows the real name of whoever sent it, not their login
username, whenever that name is available — resolved from a background
lookup similar to a user directory. Your own name always resolves (no
special permission needed to know who you are); seeing everyone else's
real name depends on your role having visibility into the user list. A
username with no resolvable name just displays as-is, same as it always
did.

## Under the hood

A message is an ordinary Gramps `Note`, marked with a custom note type
("message") so it can be told apart from a regular note or an
auto-generated [life story](Overview#telling-the-story) — the same
trick used to keep those two out of each other's way. Because `Note` has
no author field of its own, the sender's username is folded into the
note's own text ("username: the message itself") and split back apart for
display — so a Gramps Connect message still round-trips cleanly through
Gramps Desktop or gramps-web as a perfectly ordinary note, just with a
name-like prefix if you look at its raw text there. "Done" is tracked the
same way regular to-do notes always have been in Gramps: a tag, not a
field of its own.

Attaching a message to a record uses Gramps' own `note_list` mechanism —
the same list a record's ordinary notes live in — so there's nothing
proprietary underneath a per-record conversation either; it's exactly as
portable as the rest of the tree.
