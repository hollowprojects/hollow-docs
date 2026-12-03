<div v-pre>

# The sidebar

The sidebar down the left is how you get around Hollow. From top to bottom it starts with the view rows —
**Home**, **Tasks**, **Schedule**, **Notes**, **Projects**, **History** and **Templates** — then your
**Projects**, your **Areas**, then your **Notes** list, and at the foot **Help**, **Settings**, the sync status and your
account. Nothing in it opens and closes in turn: everything is on show at once, and the Notes list takes whatever height
is left. Search and the workspace switcher are in the [top bar](#the-top-bar) above it.

Each of those parts is a **widget** you can move or remove, and more can be added: **Pinned notes**,
**Today's tasks**, **Routines**, **Events**, **Month** and **Quick capture**. See
[Arranging the sidebar](#arranging-the-sidebar).

## The top bar

One bar runs across the top of the window, over the sidebar and your pages. From left to right:

| Item | What it does | Shortcut |
|---|---|---|
| **Collapse sidebar** / **Expand sidebar** | Folds the sidebar to icons and back (see [Full or icons](#full-or-icons)) | **Ctrl+\\** (**⌘\\**) |
| The back and forward arrows | Back and forward in the tab you are working in | **Alt+←** / **Alt+→** |
| The workspace's letter and name | Opens the workspaces menu: switch, **New workspace…**, Rename, Manage and the pane shapes (see [Workspaces](tabs-and-split.md#workspaces)) | **Ctrl+1** to **Ctrl+6** switch directly |
| Today's date | Opens today's journal page | **Ctrl+Shift+T** |
| **Search or run a command** | Opens the command palette, in the middle of the bar | **Ctrl+K** (**⌘K**) |
| Your pinned notes | The first two as buttons, each with a pin; **+1**, **+2** … lists the rest. Absent when nothing is pinned | |
| **+** | Quick capture | **Ctrl+Shift+N** |
| The three window buttons at the right end | Minimise, maximise and close the window (Windows) | |

Drag the window by any empty part of the bar; double-click it to maximise. On a Mac the window's
own red, yellow and green buttons sit at the bar's left end instead of the three on the right.

When the window is narrow the bar makes room: the pinned notes go first, then the date, and then the
search box shrinks to its magnifier (it still opens the palette). In [Focus mode](tabs-and-split.md#focus-mode)
the bar keeps only the sidebar button and the window's buttons.

The light and dark theme, and the rest of the look, are in **Settings → Appearance**. To switch
between light and dark in one step, use **Switch to dark theme** (or **light**) in the command
palette (`Ctrl+K`).

## Full or icons

The sidebar has two sizes:

- **Full** — everything described on this page. Drag its inner edge to make it wider or narrower;
  double-click that edge to put it back.
- **Icons** — a narrow column of icons, leaving more room for your pages. See
  [The icon sidebar](#the-icon-sidebar) below.

The sidebar button at the left end of the [top bar](#the-top-bar) switches between
them: **Collapse sidebar** on the full sidebar, **Expand sidebar** otherwise. It stays in that one
place whatever the sidebar is showing and however your panes are split, so it never jumps as the
sidebar opens and closes. **Ctrl+\\** (**⌘\\**
on a Mac) does the same.

You can also pick a size from the command palette (`Ctrl+K`): **Sidebar: Full** or
**Sidebar: Icons**, or under **Sidebar** in **Settings → Desk**.

Hollow remembers the size for each device separately. Only when the window is too narrow for the
full sidebar and a page with a task open beside it — under about 960 pixels wide — is a full
sidebar shown as icons, and it comes back by itself when you widen the window. There, **Expand sidebar** (or **Ctrl+\\**) opens the full sidebar over your
pages for a moment, without moving them and without changing the size Hollow remembers. It closes
when you open something from it, press **Esc**, or click anywhere else. Focus mode hides the
sidebar until you leave it.

### When collapsed: icons, hidden or auto-hide

What a collapsed sidebar leaves on screen is up to you, under **When collapsed** in
**Settings → Desk**. It is remembered for each device.

- **Icons** (the default) — the narrow column of icons described above.
- **Hidden** — no sidebar at all: your pages run to the window's left edge. The **Expand sidebar**
  button is where it always is, at the left end of the top bar. Click it, or press
  **Ctrl+\\**, to bring the full sidebar back; **Ctrl+\\** hides it again.
- **Auto-hide** — no sidebar either, until you move the pointer to the window's left edge. The full
  sidebar then slides in over your pages without moving them, and slides away about a second after
  the pointer leaves it. The **Expand sidebar** button and **Ctrl+\\** keep it open for good.

## Views

The eight views at the top, in five groups with a thin line between them: **Home**; then **Journal**;
then **Tasks** and **Schedule**; then **Notes** and **Projects**; then **History** and **Templates**. Each is an
icon and its name. **Home** opens your day at a glance: today's
tasks and events, today's page, routines, pinned and recent notes and the week's numbers (see
[Home](home.md)). **Journal** opens today's journal page (`Ctrl+Shift+T` from anywhere). **Tasks**, **Schedule** and **History** open those views (see [Tasks](tasks.md), [Schedule](schedule.md) and [History](history.md); your events and your routines are tabs in **Tasks**); **Notes** opens
**All notes**, with your pinned notes, tags and the Unfiled, Untagged, Long untouched and Orphans
buttons at the top (see [Notes](notes.md#the-front-of-all-notes)); **Templates** lists every
note, project and task template (see [Templates](templates.md#the-templates-screen)); **Projects**
opens the Projects view, with every project and area in it. Beside it, a faint number such as **+4** says how
many projects and areas the **Projects** and **Areas** sections below leave out: those past the first five, and every paused
or done one. A click opens the
view in the pane you are in, and **Alt**-click in the other pane. Right-click a view for
**Open**, **Open in new tab**, **Open to the side** and **Open below**.

Click the **Views** heading (or the small arrow in front of it) to fold the rows away, to give Notes more room. Folded, the
heading shows the name of the view you are on, such as **Schedule**. Hollow remembers which, on
each device.

If you made one of the thin lines a fold line (see [Arranging the sidebar](#arranging-the-sidebar)), it
reads **More · 2 ›**, with the views after it tucked away. Click it to show them in place, and the
arrow turns down; click again to tuck them away. Hollow remembers which, on each device. The view you
are on always shows, even when it is tucked away. The icon sidebar shows every view.

**History** is where you look back at what you did, every change by day. To wrap up the day,
see [Daily rhythm](daily-rhythm.md#leaving-wrapping-up-the-day).

Today's journal page is the **Journal** row (hover it for its key), or `Ctrl+Shift+T` from anywhere. If
you arranged your sidebar before **Journal** came back to it, add it with **+ Add view** in **Edit
sidebar**. Its margin shows the day's tasks and routines (see [Notes](notes.md#beside-the-note)).
For today's journal, tasks and routines together, open **Home**; for a ready-made desk such as
Writing or Weekly planning, use **New workspace…** in the workspace switcher. The switcher in the top bar,
the square with a letter and the workspace's name, is where you switch: see [Workspaces](tabs-and-split.md#workspaces).

## Projects and Areas

Two sections, one under the other. **Projects** lists the projects you are working on now: your
**active** projects, up to five of them. **Areas** lists your active areas — projects that never
finish, such as your health (see [Areas](projects-and-areas.md#areas)) — up to five, each with a dot in its
colour instead of a ring. Neither shows the other's: a project that belongs to an area is listed
under **Projects** only. Projects and areas that are paused or done are not listed here; find them
in the Projects view.

Each section ends with its last row. The way to every project and area is the **Projects** view row
above, under **Notes**: its number, such as **+4**, counts the projects and areas these sections
leave out. It is highlighted while the Projects view is in front.

- Click anywhere on a section's heading to fold its rows away and bring them back. Folded, the
  **Projects** heading keeps each project's ring, so you can still see how far along they are, and
  **Areas** keeps their dots. Hollow remembers which, on each device. To see every project and area,
  click **Projects** in the views.
- Point at the **Projects** or **Areas** heading and an arrow appears at its right end: click it to
  open **Projects**, every project and area (`Ctrl`-click opens it in a new tab). On the phone the
  arrow is always there.
- Right-click the **Projects** heading for **New project…** and **Open Projects**, or the **Areas**
  heading for **New area…** and **Open Projects**. Type a name and press Enter. With none yet, the
  section says so and offers **New project…** or **New area…**.
- Each section is its own widget: you can move or remove one without the other (see below).
Each project row is a small ring in the project's colour, which fills as its tasks get done, and
its name. To draw projects as areas are, with only their icon or colour, choose **Icon or colour
only** under **Project mark** in **Settings → Desk**; the folded **Projects** heading then shows dots. When a project has tasks that are overdue, a red number at the end of its row says how
many. With nothing overdue, there is no number.

Rest the pointer on a project row (or move to it with Tab) and a card opens beside it: how far
along the project is, a line such as "4 of 10 done · 1 overdue · next Today", its next three
tasks, and the milestone it is working toward. Tick a task's box to complete it, click a task to
open it beside, or click the project's name to open the project. With the row focused, **→** moves
into the card; **Esc** closes it. The card doesn't open on the icon-only sidebar.
**Pinned projects come first**, so pin the
ones you want to keep in the five. Pin or unpin a project with
**Pin to sidebar** / **Unpin from sidebar** on its row's right-click menu (here, in the Projects view
or on Home's **Project progress**), in its page header, or from its folder's menu in the Notes
tree. Click a project row to open it; **Ctrl**-click, **Alt**-click and the right-click menu work as
described under *Opening things* below. A project's or an area's right-click menu also has **New
task in** *the project* (the quick-capture box, with the project already picked), **New note in**
*the project* (in its folder), **Open project page**, **Pin to sidebar** and, last, **Delete
project…** (**Delete area…** on an area), which asks first and lets you keep or delete what is in
it (see [Deleting a project or area](projects-and-areas.md#deleting-a-project-or-area)). A project's row has
this same menu in the Projects view and on Home's **Project progress** card.

To see what is due in a project, open it, or use the **filter** button in Schedule to show that
project alone (see [Schedule](schedule.md)).

To take this section off the sidebar alone, remove its widget (see
[Arranging the sidebar](#arranging-the-sidebar)). **Settings → Desk → Show Projects** turns Projects
off everywhere — the **Projects** view, this section and any **Projects** view row —
and back on. Projects and areas you already have stay reachable by link and through search.

## Notes

Your notes as one tree. It is as tall as its rows, and the sidebar scrolls as a whole when they
don't fit, with whatever sections are above it; the tree has no scrollbar of its own. From the top it reads **Pinned**,
**Recent**, a folder for each project, your own folders, **Unfiled** and **Archive**. To find a
note by name, press `Ctrl+P` (see [Find](#find)).

Click the **Notes** heading to fold the whole section away, leaving just the heading, and click it
again to bring it back. Folded, the space below the heading stays empty, so the foot of the
sidebar stays at the bottom. Hollow remembers which, on each computer. Folded, the heading names the
note you have open.

- **Pinned** — the notes you pinned, A to Z. Pin a note with **Pin** at the top right of it. It
  shows once something is pinned.
- **Recent** — the last eight notes you had open on this computer, newest first. It shows once
  you have opened a note, and starts folded: click it to see them.
- **Archive** shows once something is archived.

Click **Pinned** or **Recent** to fold it or open it; Hollow remembers which, on
each computer. Their pin and clock stand where a folder has its circle: folded, the icon dims and
a count after the name, such as **+3**, says how many notes are inside. Their notes are the same notes as in their folders: click one to open it,
right-click it for the same menu as anywhere in the tree, or drag it to a folder.

The tree has no **Journal** and no **Templates**: the **Journal** view (or `Ctrl+Shift+T`) opens
today's page, and its date arrows step through the days; **Templates** at the
top of the sidebar lists your templates. **All notes** still lists both (see below).

Click a folder to open or close it in place; its notes and folders show under it,
indented. Nothing else moves, and the list never swaps for another one:

- A project's folder starts with its project page, and ends with **Linked**: notes tagged to the
  project but filed somewhere else.
- The **Sort by** choice in the Notes heading's right-click menu decides the order. A folder's right-click menu has
  **Expand all** and **Collapse all**.
- Hollow remembers which folders are open and opens the folder of the note you are reading.

(Before beta.153 the tree showed one folder at a time under a path such as
**‹ Notes / Hollow beta / Specs**. Before beta.239 it was one of three tabs, **Recent**, **Browse**
and **Pinned**.)

**All notes** opens every note as a table in a pane, to sort and filter: point at the **Notes**
heading and click the arrow at its right end, right-click the heading and choose **Open All
notes**, or use **Go to Notes** in the palette. See
[Notes](notes.md#all-notes).

Everything works as it does in the explorer:

- Right-click a row for its menu — rename, move, pin, duplicate, export, properties and more (see
  [Notes](notes.md)). A project's folder has **Open project**, **Pin to sidebar** (or **Unpin from sidebar**), **New note in** *the
  project*, **Rename project**, **Pause project**, which asks about the project's deadlines the
  same way its status menu does, and **Delete project…** (**Delete area…** on an area).
- **Drag** a note or folder onto a folder to move it there.
- **Ctrl-click** and **Shift-click** select several notes; **Ctrl+X**, **Ctrl+C**, **Ctrl+V**,
  **F2** and **Delete** work as in the explorer. **→** opens a folder and **←** closes it.
- Right-click the **Notes** heading for **New note**, **New from template**, **New folder**,
  **Project…** and **New template…**, plus **Sort by**. A new note goes in the folder you last
  clicked in the tree, or **Unfiled**.
- **Ctrl+N** (**⌘N**) makes a new note in the folder of the note you are reading — or in
  **Unfiled** if you are not reading one — wherever you are in the app.
- **A project appears once it has a note**, and while it is active or paused: its project page, a note
  filed in its folder, or a note linked to it from elsewhere. A new project with no notes is a
  project with no folder here. To give it a page, open it, go to its **Notes** tab and
  click **Write the project page**. A paused project's folder comes after the active ones, dimmed
  and marked **Paused**, and **Move to…** marks it too; a new note made beside one of its notes
  (`Ctrl+N`) goes to Unfiled. Marking a project done takes its folder off the list; its notes stay filed and are still reachable from the project's page and through
  search.

### Find

Press `Ctrl+P` (**⌘P** on a Mac) from anywhere, whatever the sidebar is showing: the command
palette opens as **Find**, on **Notes and folders** only. On the phone, **Search** in the bottom bar
opens the whole palette (see [Search on the phone](search-and-palette.md#search-on-the-phone)).

- Type part of a title. **Folders** come first, each with where it is, then **Notes**, each with
  the folder it is in; then the notes whose text matches. Titles that start with what you typed
  come first, then the most recently changed. Archived notes are left out.
- Start with `#` to find a tag: the tags that match come first, the most used first, each with
  how many items carry it, and **Enter** opens the tag's page. Under them are the newest notes,
  tasks and routines carrying the best match. A bare `#` lists every tag, the most used first.
  See [Search → Tags](search-and-palette.md#tags).
- Use **↑** and **↓** to move, **Enter** to open, and **Ctrl+Enter** to open a note beside the one
  you are reading.
- Picking a folder shows it in the sidebar's Notes, with the folder open (in
  **All notes**, narrowed to that folder, when the sidebar is icons).
- **Notes and folders** at the start of the box says Find is on. Its **×**, or **Backspace** in an
  empty box, goes back to the whole palette and its commands.
- **Esc** closes it.

## Arranging the sidebar

The sidebar is made of widgets: **Views** (the view rows), **Projects**, **Notes**, and, if you add
them, **Pinned notes**, **Today's tasks**, **Routines**, **Events**, **Month** and **Quick capture**. Any of them can be moved or removed, **Views** too, and
each view row can be removed or added back on its own. Nothing is hidden: a widget or a row is
either on the sidebar or not.

Right-click an empty part of the sidebar — the space under the widgets, or the row with the name —
for **Edit sidebar**, **Add sidebar widget** and **Reset sidebar**. The **Projects** and **Notes** headings and
the view rows have **Edit sidebar** in their menus, and a view row also has **Remove from sidebar**.
Right-click one of the thin lines between the views for **Make fold line** and **Remove divider**.

In **Edit sidebar**, a bar at the top says **Editing sidebar**, with **Cancel** and **Done**:

- **×** on a widget removes it; **×** on a view row removes that row.
- Drag a widget by **⠿** to move it, or focus **⠿** and press **Alt+↑** / **Alt+↓**. Right-click a
  widget for **Move up**, **Move down** and **Remove**, and a view row for the same.
- Each view row and each thin line has its own **⠿** too: drag it up or down the views, and a line
  shows where it will land. **Alt+↑** / **Alt+↓** on its **⠿** move it one place.
- **+ Add view** under the view rows puts a removed one back in its usual place. Its last item,
  **Divider**, adds a thin line at the end of the views; drag it into place like a row, or use
  **Move up** and **Move down**. A divider's **×**, or **Remove divider** on its right-click menu,
  takes it away. Removing the only view between two lines takes one of the lines with it.
- A line never shows at the very top or bottom of the views, or twice in a row.
- **Make fold line** on a line's right-click menu turns it into a fold line: the views below it, up
  to the next line or the end, tuck away behind **More · 2 ›** (the number is how many). Keep your
  favourites above it and the rest behind it. **Make plain divider** turns it back.
- **+ Add sidebar widget** adds a widget at the end; **Add sidebar widget** on the right-click menu adds it
  near where you clicked.
- **Reset sidebar** puts back the sidebar Hollow started with.

Nothing changes until you press **Done**. **Cancel** or **Esc** throws your changes away.

Removing something from the sidebar only takes it off the sidebar. The command palette (`Ctrl+K`), the
keyboard shortcuts and links still open every view, and a project's page still opens from a link.
An empty sidebar says **Nothing in the sidebar**, with **Edit sidebar…** to fill it again.

The arrangement is kept for each device: your computer and your phone each have their own.
If you had already arranged your views before the lines came, they stay as you left them; add
dividers with **+ Add view** → **Divider**. **Reset sidebar** gives you the grouped views. Views you
never arranged follow the current default; views you arranged keep **Journal** where you had it.

On the phone, move a view row or a line with its **↑** / **↓** buttons.

### Pinned notes

The notes you pinned, A to Z, the same list as the **Pinned** tab of **Notes**: the first five, then
**Show N more**. Add it to keep your pins on the sidebar without the whole Notes list.

### Today's tasks

Today's tasks, to tick off from the sidebar: the slipped ones first, in red, then today's, then what
you finished today — up to six. The heading counts how many are done, such as **1 / 3**. Tick a box
to complete a task, click a task to open it, or click **Open in Tasks · Today ›** for the whole list.

### Routines

The routines due today, the same ones **Home** and today's journal page list. Click a row to keep the
routine; a routine you measure asks for its value first, and shows it on the row after. A routine
with steps shows how many are done, such as **0/2 ›**: click it to tick the steps for today. The
heading counts how many you kept, such as **1 / 3**. **Open Routines ›** opens **Tasks** on its
**Routines** tab.

### Events

Today's events, by time, the same ones **Home** lists. While one is still to come today, a line over
them says which, such as **Next: Lunch in 20 min**. Click an event to open it beside, or **Open
Schedule ›** for the calendar. The heading counts today's events.

### Month

This month at a glance. The week starts on your **Start of week** setting, as **Schedule** does, today
is marked, and a day with an event has a dot under it. **‹** and **›** go to the month before or
after. Click a day to open **Schedule** on it, or right-click the widget and choose **Open Home**
under **When you pick a day** to open [Home](home.md#another-day) on that day instead.

### Quick capture

One line to add something without leaving where you are. Pick **Task**, **Note** or **Journal**
over it, type, and press **Enter**:

- A task reads the same shortcuts as the **Tasks** bar: **+project**, **#tag**, a day to plan it
  and **by** / **due** a day for a deadline.
- A note is titled with what you typed, and goes to your **Quick-capture folder** (in **Settings**).
- A journal line goes at the end of today's journal page, as a paragraph of its own. If today has
  no page yet, it is started from your journal template first.

A message says **Task added**, **Note saved** or **Added to today's journal**, with **Open** to go
to it. **Esc** clears the line.

Click the heading of any of these widgets to fold it away; Hollow remembers which, on each device.
All of them work in the phone's sidebar too.

## Opening things

Every row in the sidebar opens these ways:

| What you do | What happens |
|---|---|
| Click | Opens in the pane you are in |
| **Ctrl**-click (**⌘**-click) | Opens in a new tab |
| **Alt**-click | Opens to the side, splitting the pane |
| Right-click | A menu: **Open**, **Open in new tab**, **Open to the side**, **Open below** |

That goes for the views (**Home**, **Tasks**, **Schedule**, **Notes**, **Projects**, **History**, **Templates**,
and **Journal** if you added it), the project rows and the icons of the icon sidebar. The notes and folders in the
Notes list have the same open choices in their menu, with note actions such as rename, pin and
move after them. The **Projects** heading folds its section; its right-click menu is described
under [Projects and Areas](#projects-and-areas).

In the Notes list, **Ctrl**-click and **Shift**-click select several notes instead. Use
**Alt**-click or the right-click menu there to open in a new tab or to the side.

A note in the Notes list that is already open in another tab or another pane is marked **OPEN**.
Clicking any row that is already open switches to its tab when that tab is in the pane you are in. When it is only open in another
pane, it opens in the pane you are in too, and the other pane stays as it was. The row for
whatever you are looking at now is highlighted instead.

Opening a note or a project from somewhere else — search, a link, another tab — never rearranges
the sidebar. It only highlights the row.

## The foot of the sidebar

**Messages.** Just above the foot is one quiet line where Hollow says what just happened: "Copied
the link", "Task added" with **Open**, "Deleted …" with **Undo**. A message stays there for a few
seconds (longer while the pointer is on it), then the line settles to **Recent · N**. Click
**Recent** to see the last 20 messages, newest first, each with its **Undo** or **Open** if it had
one; one you have already used reads **Done**. **Ctrl+Z**, when you are not typing in a text field,
undoes the newest change that offered **Undo**. Errors and warnings don't go here: they pop up, so
you see them. With the sidebar collapsed, messages pop up in the corner as before.

At the very foot is one row: **?** (Help, **F1**), the gear (**Settings**, **Ctrl+,**, **⌘,** on a Mac), the
sync status and your account. **?** opens this guide as a tab; **F1**, **Help** in your account menu and the
command palette do too, so it is still a key away when the sidebar is hidden. On a beta version, a
speech bubble sits between **?** and the gear: **Send feedback**, which opens the feedback form
(see [Privacy and feedback](privacy-and-diagnostics.md)).

### The sync status

**The sync status** is a dot at the foot of the sidebar. While all is well, the dot is all there is: hover it to see
**Synced** or **Syncing…**. When something needs you, a word appears beside it: **Offline**,
**Stalled** or **Not receiving**. It is there whenever you are signed in to sync, and absent when you are using
this device only. Hover it for the detail; click it to open **Settings → About**. See
[Sync and your account](sync-and-account.md#the-sync-status).

### Your account

The round button at the right end of the sidebar's foot is your account: your initials when you are signed in, with a menu
for **Account & settings**, **Help** and **Log out**. On this device only, it shows a person outline and a
menu explaining how to start syncing, with **Help** at the end. A small dot on it means you chose to work offline: nothing
syncs until you sign in, and clicking it opens Settings to do that.

## The icon sidebar

With the sidebar set to icons, you get one narrow column:

- The view rows of your **Views** widget as icons, in the same order —
  **Home**, **Tasks**, **Schedule**, **Notes**, **Projects**, **History** and **Templates** unless you changed them
  (**Journal** has no icon: it is `Ctrl+Shift+T`). Hover one for its name. They click, **Ctrl**-click, **Alt**-click and
  right-click exactly like the rows. **Notes** opens [All notes](notes.md#the-front-of-all-notes), and **Projects** the list
  of every project and area.
- At the bottom, **?** (Help), Settings, the sync status and your account. Search and the workspace
  switcher are in the top bar, whatever size the sidebar is.

Right-click an empty part of the icon sidebar for **Edit sidebar**, **Add sidebar widget** and **Reset
sidebar**: they open the full sidebar, where it is edited.

The icon sidebar has no project rows and no notes list of its own. Anything that would show a
folder in the sidebar — clicking a note's folder path, a folder picked in
Find, or **Templates** — opens **All notes** instead, narrowed to that folder (see
[Notes](notes.md#all-notes)).

The drag-to-resize edge belongs to the full sidebar only.

## On a short screen

If the window is very short the full sidebar scrolls as a whole rather than squeezing the Notes
list down to nothing.

## On the phone

The button at the top left opens the same sidebar as a drawer, always in full. It works the same
way, sized for a finger: **tap** a row to open it; **press and hold** a row for its menu (**Open**
  and **Open in new tab**, then a note's own actions). Press and hold the **Projects** or **Notes**
heading for the menu a right-click opens on a computer. Opening
something closes the drawer. **Home** opens your day at a glance, **Journal** opens today's journal page, and **Tasks** opens the task list. **Notes** opens
Notes home. See [The mobile app](mobile.md#the-left-drawer). The foot is
the same row of buttons as on a computer, with Help in your account's menu.

The phone shows the Projects and Areas sections and the **Projects** view row too, and a project opens its page, as
on a computer.

The drawer has its own arrangement, apart from your computer's. Press and hold an empty part of the
drawer for **Edit sidebar**; there each widget and view row has **↑** and **↓** to move it. You can
also press and hold a widget's name, then drag it; holding it still and letting go opens its menu.

---

Something wrong on this page? Say so with **Settings → Privacy → Send feedback…**.

</div>
