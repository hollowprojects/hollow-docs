<div v-pre>

# Tabs and the split view

Every screen in Hollow opens as a **tab**, and the main area can be split into **up to four
panes**, so you can have several screens at once. For example: a note beside your schedule, two
notes, the same note twice, or your journal, Tasks, Schedule and History all together.

This page is about the desktop app. The phone has tabs too, but one pane and no strip: see
[The mobile app](mobile.md).

## Tabs

The strip of tabs above a pane lists what it has open. Every pane has its own strip, in the same
place whether you have one pane or four, so nothing moves when you split. The tabs look like a web
browser's: the one you are on takes the page's colour and joins the page below it, with a short
coloured line on top. Each tab shows a small marker so you can tell kinds apart at a glance:

- a gold dot for the **Journal**, and a grey dot for any other note;
- for a Tasks, Schedule, Projects or History tab, the same icon as its row in the sidebar — **Tasks**, **Schedule**,
  **Projects** or **History** (the tab is named after whichever of them it is showing; Tasks on its
  **Events** or **Routines** tab reads *Events* or *Routines*, by its kind alone);
- a dot in the project's own colour for a project;
- a page icon for a template;
- a question mark for this guide (see below);
- a **+** for a blank **New tab** (see below).

A tab or workspace template from an earlier version that had the Today dashboard or the Activity log in
it opens **History** in its place.

A detail tab (see [Detail tabs](#detail-tabs)) is named for what it is — **Properties**, **Task**,
**Routine** or **History** — and one that follows your selection carries a **⇄** label.

| To do this | Do that |
|---|---|
| Open something in place | Click it |
| Open it in a new tab | `Ctrl+click` it, or right-click → **Open in new tab** where it has a menu |
| Open a blank tab | Click **+** after the last tab, or press `Ctrl+T` |
| Switch tabs | Click the tab, or `Ctrl+Tab` / `Ctrl+Shift+Tab` |
| Go back or forward in a tab | **‹ ›** in the top bar, or `Alt+←` / `Alt+→` |
| Close a tab | Click its `×`, middle-click it, or press `Ctrl+W` |
| Reorder tabs | Drag one along the strip |
| Close everything else | Right-click a tab → **Close other tabs** |
| Open this tab's screen in another pane | Right-click a tab → **Split right** or **Split down** |
| Move a tab into a new pane | Drag it onto a pane's right or bottom edge (see [Layouts](#layouts-one-to-four-panes)) |

A plain click reuses the tab you are on, so clicking through ten notes leaves you with one tab
rather than ten. Nothing stacks up unless you ask it to.

A screen is open only once in a pane: clicking a link to a note that is already open in another
tab switches to that tab. **‹** then takes you back to the tab you clicked from, and **›** forward
again.

Closing the last tab opens the **Journal** rather than leaving you with an empty window.

**This guide is a tab too.** `F1`, **Help** in the account menu, the palette's **Open help** and
**What's new in this version**, and the Help buttons in **Settings** all open it as a tab in the pane
you are working in, so you can read it beside a note or move it to its own pane. Only one Help tab
opens: asking for another page turns the one you have to it. A link in a page, or a page picked from
the list on its left, moves the tab there, and **‹** (or `Alt+←`) takes you back.

### When there are more tabs than fit

Tabs get narrower as you open more, but only down to a minimum width that still shows each tab's
marker and the start of its name. The tab you are on always keeps its full name. Past that point
the strip scrolls:

- Turn the mouse wheel over the tabs to scroll them sideways.
- A fade at either end of the strip means there are more tabs that way.
- The tab you switch to always scrolls into view, including with `Ctrl+Tab`.
- To move a tab to a place that's out of view, drag it toward either end of the strip and the
  strip scrolls along.

While the tabs don't all fit, a **⌄** button with the number of tabs appears before **+**. Click
it for a list of every tab in that pane:

- Type to filter the list by name.
- Click a tab, or pick it with `↑` / `↓` and press `Enter`, to switch to it.
- Click a tab's **×** to close it, or press `Delete` on the highlighted tab. The list stays open.
- **Close tabs to the right** closes every tab after the one you are on, and **Close other tabs**
  closes all of them except the one you are on.
- `Esc` closes the list.

### New tab, and the two buttons at the end of a strip

**+** (**New tab**) sits right after the last tab, as in a web browser, and is always there. When
the tabs no longer fit and the strip scrolls, it stays at the strip's visible end, after the **⌄**
tab list. The pane you are
working in also has two small buttons at the far end of its tab strip; other panes show them when
you point at their strip, so a desk of four panes doesn't show eight. All of them act on the pane
whose strip they are in. Hover one for its name.

- **+** (**New tab**) — opens a blank tab in that pane (so does `Ctrl+T`), as a web browser does.
  Its page has a search box that finds what the command palette finds — notes, tasks, projects and
  tags, under the same headings, in place of your recent notes while you type (see
  [Search](search-and-palette.md#searching)). `↓` moves into the results and `Enter` opens the one
  you are on (the first, if you haven't moved); `Ctrl+Enter` opens it in a new tab, and
  **Ctrl+P** opens Find. Beside it are the rows **Journal**, **Tasks**, **Schedule**, **History**,
  **Projects** and **New note**, and your recent notes.
  Whatever you open from it takes the blank tab's place; if that screen is already open in the
  pane, the pane goes to it and the blank tab closes. You can have several blank tabs at once. They
  are not kept when you quit, and a workspace template never includes one. (**Projects** is missing when
  **Show Projects** is turned off in Settings.)
- The split button (**Split pane**) — **Split right** and **Split down**. The new pane starts on
  the tab you were looking at. A direction is greyed out when there is no room for it: **Split
  right** once there are two columns, **Split down** once that column holds two panes.
- **⋯** (**Pane menu**):
  - **Move all tabs to** — sends every tab to the pane you choose and closes this one. It appears
    when there is more than one pane.
  - **Show detail** / **Hide detail** — see [Detail tabs](#detail-tabs).
  - **Close other tabs** — keeps only the tab in front.
  - **Close pane** — closes the pane and **keeps its tabs**: they join the pane next to it.

A pane that has shrunk to just its strip in a small window doesn't show the buttons; click the
strip to open the pane first.

## Four ways to open anything

Right-click a note in the Notes tree, and the menu starts with the
same four options:

- **Open** — in place, in the pane you are working in.
- **Open in new tab** — same pane, new tab.
- **Open to the side** — opens it in a pane to the side. If the main area is one column, this adds
  a second column. If there are already two, it opens as a tab in the pane across from you.
- **Open below** — splits the pane you are in, top and bottom. If that side is already split, it
  opens as a tab in the other half.

Hollow never makes more than two columns, and never more than two panes in a column, so you end up
with four panes at most.

`Alt+click` is the shortcut for **Open to the side** anywhere those menus appear — every row of
the sidebar has one since beta.153: the views, the projects and the icon sidebar's icons. A plain
click opens a row in the pane you are in, and `Ctrl+click` in a new tab.

In the note explorer and in **All notes**, `Ctrl+click` and `Shift+click` select several notes at
once, so there they don't open a new tab. Use a middle click, `Alt+click` or the menu's **Open in
new tab** instead.

The same four are in the right-click menu of the rows on the **Events** tab, in **History** (the
table and an item's History tab), in a note's **Properties** (its tasks and links), on a project's
**Notes** tab, on an area's **Projects** tab and in **Deadlines · next 14 days**. With the keyboard,
select the row and press the menu key or `Shift+F10`.

## Workspaces

A workspace is a desk that stays as you left it. Each one keeps its own panes and tabs, the tab
in front of each pane, every tab's back and forward history, Schedule's day and its **Day** /
**Week** / **Month** view, which tab Tasks is on, History's period, and whether Focus mode is on.
Switching never closes anything: go to another workspace, come back, and everything is where you
left it — after closing Hollow, too.

Your notes, tasks, projects and routines are the same in every workspace: a task you tick in one
is ticked in all of them. Only the arrangement differs. The sidebar, [Home](home.md) and Settings
are shared as well.

### Switching

- **The switcher** sits in the [top bar](sidebar.md#the-top-bar), after **‹** and **›**: a
  square with the first letter of the workspace you are in, and the workspace's name beside it.
  Hover it for the name and key. Click it for the menu — your workspaces, with a dot by the one you are
  in and each one's key, then **New workspace…** (where the [setups](#setups) are), **Rename “name”…**, **Reset to its template** (for a
  workspace made from a [workspace template](#workspace-templates)), **Manage workspaces…** and
  **Manage workspace templates…**; below them **Arrange panes** (see
  [Layouts](#layouts-one-to-four-panes)) and **Save as workspace template…**. It stays in the top
  bar whatever the sidebar shows. A screen reader says the workspace's name when you switch.
- **`Ctrl+1` to `Ctrl+6`** switch to the first six workspaces, in the order they are listed. A
  seventh and later have no key.
- **The command palette** (`Ctrl+K`): type the workspace's name, **Workspace: Writing**.
  **Switch workspace…** there lists only your workspaces, and **New workspace…** makes one.

In Focus mode the top bar keeps only the sidebar button and the window's buttons, so the switcher
goes; `Ctrl+1` to `Ctrl+6` and the command palette still switch. A workspace you left in Focus mode is in Focus mode again when you come back
to it, and one you left out of it is not.

### Setups

A setup is a ready-made workspace for one kind of work. Four come with Hollow:

- **Writing** — one note on its own, in Focus mode, so the sidebar and tab strips are out of the way.
  It asks **Write in…** as it starts: **Today's page** is first, or type to find any note.
- **Weekly planning** — Tasks on **To plan** on the left, about a third of the width, and Schedule
  on its **Week** view on the right. Drag a task from the list onto an hour to plan it.
- **Review the week** — History on the left and today's journal page on the right, to look back and
  write about it.
- **Project desk** — one project's page. It asks **Work on…** as it starts: pick a project or an
  area. Type a name no project has and it offers **New project "…"**: Enter makes that project
  and opens the workspace on it (with no projects yet, the field is the new project's name). It was called Project focus; a workspace you made from it before keeps that name. It does
  not set the project's own **Focus**, which you write on the project's page.

Start one from **New workspace…** in the switcher's menu, under **Start from a setup**, or by
its name in the command palette (typing "setup" lists them). **New workspace…** always makes a new workspace, on the next key.
From the palette, the first time makes a workspace of that name on the next key; after that,
starting it again switches to that workspace, as you left it, and asks nothing. The note or
project a setup opens on is always as it is now, never a copy. To have a setup open on the same note
or project every time, arrange it and use **Save as workspace template…**: a template can keep
*This page* or *This project* (see [Workspace templates](#workspace-templates)).

### New workspace…

The **New workspace** box lists what the workspace can start from, each drawn as a small picture of
its panes:

- **Start from a setup** — **Writing**, **Weekly planning**, **Review the week** and **Project desk**,
  first, each with a line on what it is for (see [Setups](#setups)). Writing is picked to begin
  with. Writing and Project desk ask what to open on when you create them.
- **Start from a workspace template** — every workspace template you have saved (see
  [Workspace templates](#workspace-templates)). They sync, so one saved on another computer is here
  too.
- **Or** — **Blank** (Home, in one pane) or **Copy this desk** (the panes and tabs on screen, with
  their history).

Pick one and the right-hand side draws it larger, with a **Name** filled in for you — the name of
what you picked, until you type your own — and says which key the workspace will get: the next
one, since keys follow the list, or none if you already have six. **Create workspace** puts it at
the end of the list and switches to it.

### Reset to its template

A workspace made from a workspace template or a setup remembers where it came from.
**Reset to its template**, in the switcher's menu, lays that workspace out as the template again: its
panes, tabs and the lines between them. Only that workspace changes. **Undo** in the message at the
bottom puts back what you had. A workspace made blank, as a copy, or the **Desk** you started with
has nothing to reset to, so it has no **Reset to its template**.

### Manage workspaces…

Lists your workspaces in order, each with its key. **↑** and **↓** move one up or down, and its key
moves with it. **Rename** changes only the name. **Delete** has no confirm step: **Undo** in the
message at the bottom brings it back, panes and tabs and all. There is always one workspace, so the
last one cannot be deleted.

### Your first workspaces

The first time you open a version with workspaces, the desk you had becomes **Desk**, on `Ctrl+1`,
and each layout you had on `Ctrl+1` to `Ctrl+6` becomes a workspace of its own, on the same key
where it can be; Desk takes `Ctrl+1`, so the one that was there moves to the first key nothing had.
On a new computer that means **Desk** alone, on `Ctrl+1`; start a [setup](#setups) for more.

Workspaces are kept on each computer separately: they do not sync, and the phone has none.
Workspace templates still sync: on another computer they are starting points for its own workspaces.

## Layouts: one to four panes

The five shapes are under **Arrange panes** in the workspace switcher's menu, in the top bar (the
one with a ✓ is the shape you are in), and in the command palette (`Ctrl+K`):
**Layout: One pane**, **Layout: Side by side**, **Layout: Stacked**, **Layout: Three panes** and
**Layout: Four panes**.

| Layout | What you get |
|---|---|
| **One pane** | Everything in one strip |
| **Side by side** | Two panes, left and right |
| **Stacked** | Two panes, top and bottom |
| **Three panes** | One tall pane on the left, two stacked on the right |
| **Four panes** | Two by two |

Picking a shape rearranges the panes of the workspace you are in.

`Ctrl+Alt+\` splits one pane into two, or folds any layout back into one pane. To split just one
pane, use the split button at the end of its tab strip (see
[New tab, and the two buttons at the end of a strip](#new-tab-and-the-two-buttons-at-the-end-of-a-strip)).

- **New panes copy the tab you are on**, as splitting always has. Switch each one to what you want
  there.
- **Panes stay on their side.** Going from **Side by side** to **Four panes** keeps your left pane
  top left and your right pane top right.
- **Going to fewer panes merges tabs.** The panes that no longer fit fold their tabs into the pane
  above them, and a tab open in both is kept once. The same happens with **One pane** and
  `Ctrl+Alt+\`.
- **Dragging a tab to make a pane.** Drag a tab onto the right or bottom edge of a pane and let
  go: the tab opens in a new pane there. The half it will take lights up while you hold it over the
  edge. The right edge works while the main area is one column, and the bottom edge while that
  side holds one pane; where there is no room, nothing lights up.
- **Moving a tab.** Drag it onto another pane's strip, or right-click it. With two panes, choose
  **Move to other pane**. With more, choose **Move to** and then a pane by where it sits, for
  example **Top right pane**. A tab keeps its own back and forward history when it moves.
- **Resizing.** Drag the line between two panes. In a four-pane layout the left and right sides
  each have their own line, so they move separately.
  - A pane can be made as small as a fifth of the space, never so small it can't be used.
  - Double-click a line to put it back at half and half.
  - With a line selected, the arrow keys nudge it (hold `Shift` for bigger steps), `Home` and
    `End` push it as far as it will go, and `Enter` resets it.
  - A detail tab opens with the page taking about three quarters of the width. Drag the line and it
    stays where you put it while the detail tab is open, and Hollow brings it back with your tabs and
    in a workspace template you save. Close the detail tab and open it again, and it starts at three quarters again.
    Moving that line never changes where a split of two screens starts.
- **Right-click the line between panes** for more:
  - **Swap panes** — the two sides change places. On the line between the left and right sides
    the whole sides swap; on a line inside one side, its top and bottom panes swap.
  - **Reset to “name”** — shown in a workspace made from a workspace template. Every line goes back
    to where that template has it; the panes and tabs stay as they are.
  - **Equalise** — every line goes back to half and half, so all the panes are the same size.
  - **Close left pane** / **Close right pane** (or **Close upper pane** / **Close lower pane**) —
    shown when the line has exactly one pane on each side of it. The closed pane's tabs join the
    one that stays.
- **Closing the last tab in a pane closes that pane**, and the others close up around the gap. To
  close a pane and keep its tabs, use **Close pane** in its **⋯** menu.

### Workspace templates

A workspace template is an arrangement of panes and tabs to start a workspace from — say, the
Journal beside Tasks and Schedule. (Earlier versions called it a *saved layout*.) **Opening a
template never replaces what is on screen**: it switches to the workspace you made from that
template, as you left it, or, the first time, makes one from it (named after the template, on the
next key) and switches there. The workspace you were in stays as it was.

You can open a workspace template from:

- **New workspace…**, under **Start from a workspace template**;
- the command palette (`Ctrl+K`), by typing its name: it shows under **Workspace templates**;
- **Open** in **Manage workspace templates…**;
- **Settings → Desk → Open on → A workspace**, when Hollow starts (see [Settings](settings.md)).

Workspace templates have no key: `Ctrl+1` to `Ctrl+6` switch [workspaces](#workspaces).

#### Templates that used to come with Hollow

None comes with Hollow now: the [setups](#setups) are the ready-made starting points. **Start of day**
(the Journal beside Tasks · Today over History) was the last to go — [Home](home.md) does its job. A
workspace you made from it keeps its panes and tabs; it only has nothing to reset to. Earlier
versions also came with **Plan**, **Research**, **Review** and **Journal and Day**. To have one
again, arrange the panes and use **Save as workspace template…**:

| Template | What it was |
|---|---|
| **Start of day** | The Journal on the left; Tasks · Today over History on the right |
| **Plan** | Schedule, with Tasks beside it showing **Unscheduled** |
| **Research** | A note, with its **Properties** beside it (`Ctrl+Alt+I`) |
| **Review** | Four panes: the Journal and the Day above, Tasks and Schedule below |
| **Journal and Day** | The Journal with the Day beside it. The Day is gone: the Journal's margin shows the day ([Notes](notes.md#beside-the-note)) |

A copy of one that you had changed and saved is still there. The Day is left out of any template
that had it, and a column it had to itself goes with it.

#### Save as workspace template…

**Save as workspace template…** in the workspace switcher's menu, or `Ctrl+Alt+S`, saves the desk
on screen as a workspace template, a starting point for new workspaces on any of your computers. It
opens the **Save as workspace template** box:

- **A name**, such as *Morning*. Saving under a name you already use replaces that template, and the
  box says so.
- **Panes** — the panes you are saving and the tab in front of each. A pane showing a journal page
  that has been written offers **Journal** or **This page**:
  - **Journal** opens on whatever day it is when a workspace is made from the template.
  - **This page** always opens that exact page.

  A pane showing a project offers **This project** or **The project in front**:
  - **This project** always opens that project.
  - **The project in front** opens the project you were last looking at when a workspace is made
    from the template — so one template serves every project. If you have not opened a project yet, it
    opens the **Projects** list.

The button reads **Replace** when the name is in use, and **Save** otherwise.

A workspace template is a snapshot. It keeps the panes, the tabs in each (a note, a project, which of Tasks,
Schedule, Projects or History, a project filter in Schedule, the Unscheduled or Today filter in Tasks), which tab was in front, where
every line between the panes sits, and whether Focus mode was on: a workspace made from a template
saved in Focus mode opens in it. It does not keep back and forward history or the day Schedule was
on; Schedule opens on the current week. Saving does not change the workspace you are in, or what it
resets to.

#### Manage workspace templates…

**Manage workspace templates…**, in the workspace switcher's menu or **Settings → Desk**, opens the
**Workspace templates** box. It lists the templates you saved. Each row has the template's name, a
short description of its panes (*Journal | Tasks · Today*), and:

- **Open** — switches to the workspace made from it, or makes one;
- **Rename** and **Delete**. After a delete, **Undo** in the message at the
  bottom brings the template back. A workspace made from a template you delete keeps its panes and tabs;
  it only has nothing to reset to.

Changes apply as you make them; **Done** closes the box. Templates cannot be put in a different order.

#### On your other computers

Workspace templates sync to your other computers when you are signed in, and are starting points
there too. Workspaces do not sync.

- If a template names a note, project or task that isn't on this computer, or that has been deleted,
  that tab is left out and the rest opens. The template is not changed.
- A template saved by a newer version of Hollow is listed greyed out until you update.
- The phone keeps one pane, so it has no workspaces; **Settings → Phone → On launch, open → A
  layout** opens a template as tabs (see [Settings](settings.md)).

### In a small window

When the window is too small for your layout, Hollow shows it smaller without changing it:

- **Too narrow for two columns:** the panes are shown one above the other.
- **Too short for every pane:** all but one pane shrink to just their tab strip. Click a strip to
  open that pane; the one you were in shrinks instead.

Make the window bigger again and your layout comes back exactly as it was.

### The focused pane

One pane is always the focused one; its tab strip's active tab is underlined in the accent colour,
and the other panes' are a quieter grey. Clicking anywhere in a pane focuses it, and
`Ctrl+Alt+Shift+←` / `→` / `↑` / `↓` moves to the pane in that direction.

The focused pane is the one that acts:

- clicks in the sidebar open there,
- `Alt+←` and `Alt+→` walk *that* tab's history, and so do the **‹ ›** arrows in the top bar.
  Each pane keeps its own history: click into the other pane and the arrows follow it,
- and `Ctrl+N` makes a note in the folder that pane is looking at.

## The same note in both panes

You can open one note in both panes — split while a note is open, and you get it twice. The two are
**not two copies**: they are two views of one note. Type in either and it appears in the other
immediately, undo works across both, and there is only ever one version being saved. The note's
header says **Open in both panes · edits sync** while that is true (in a narrow pane the
notice is left out; the two tabs show it).

This is the way to write at the bottom of a long note while reading the top of it.

## Detail tabs

There is no right sidebar. The detail of what you are looking at opens as a tab of its own — a
**detail tab** — in the pane beside it:

- **Properties** — a note's outline, folder, project, tags, stats and links. `Ctrl+Alt+I`.
- **Task** — the task you clicked in Tasks, Schedule or a project's Tasks tab.
- **Routine** — the routine you clicked on the **Routines** tab in **Tasks**.
- **History** — everything that happened to one task, routine, note or project, opened from its
  Properties.

See [Notes](notes.md#properties), [Tasks](tasks.md) and [Routines and events](routines-and-events.md) for what each one holds.

Clicking a task or routine opens its detail tab beside the list. If none is open, the main area
splits and it opens in the other pane, while the list keeps the focus, so `↑` / `↓` keep walking
the rows.

**Side by side, it opens below.** When the main area is already split into two columns, a task,
routine or event you click opens its detail tab below the pane you clicked in, in the same column;
the other column stays as it is. If that column already has two panes, the other one of the two
shows it, in front of what it had. A detail tab that is already open stays where it is and shows
the new one. **Open to the side** and **Open below** (and `Alt`-click) still open where they say.

**Beside, it never covers Schedule or a page.** If the pane beside shows **Schedule**, a note or the Journal,
the detail tab opens below that pane, in the same column, and the divider between the columns stays
where you put it. If that column already has two panes, it uses the one that isn't Schedule or a page.
Schedule's **Plan ▾ → Unscheduled** opens Tasks the same way.

**Following.** A Task, Routine or Properties tab follows what you do: the Task shows whichever
task is selected in the list, Properties shows the note you are writing in. Its tab carries a
**⇄** label and its header says **⇄ follows**. Clicking into the detail tab itself doesn't change
what it shows.

**Pinning.** The **Pin** button in a detail tab's header, or **Pin to what it shows** in its tab's
right-click menu, turns it into an ordinary tab for that one task, routine or note — its title becomes,
say, *Task · Write the brief* — and it stops following.

**Showing and hiding.** `Ctrl+Shift+\` shows and hides the detail tab beside the screen. So does **Show detail** /
**Hide detail** in the **⋯** menu at the end of any pane's tab strip, and **Show or hide detail**
in the command palette. Where nothing can sit beside the screen, **Show detail** is greyed out.
Focus mode hides the detail tab too and brings it back when you leave. A note or the Journal has no
detail tab of its own: the day's tasks and routines are in the Journal's margin
([Notes](notes.md#beside-the-note)), and Properties is `Ctrl+Alt+I`.

Detail tabs are tabs like any other: move them, split them, close them. If a note and its Properties
are side by side and you open another note **to the side**, it opens as a new tab in the Properties'
pane, and Properties waits there as a background tab. To have both on screen, open the note
**below** instead, or pick a layout with more panes.

## The sidebar and the panes

The sidebar always shows the same things — **Tasks**, **Schedule**, **History**, your
projects and your notes — whatever is open in the panes. Opening a screen never rearranges it; it
only highlights the row. That way you can browse your notes while Tasks or Schedule is open in the pane.
See [The sidebar](sidebar.md).

The sidebar can be full, a narrow column of icons, or hidden. The button next to the back and
forward arrows steps through the three, and `Ctrl+\` hides and shows it. As icons or hidden it
leaves more width for your panes.

A note in the sidebar's Notes list that is already open in another tab or another pane is marked
**OPEN**. Clicking any sidebar row acts on the pane you are in: if that pane has a tab for it, you switch to that tab; if it is
only open in another pane, it opens here as well and the other pane is left as it is. So with
Tasks in one pane, clicking **Schedule** while you are in another pane puts Schedule
where you are.

To go to the Journal from the keyboard, press `Ctrl+Shift+T`. It acts on the focused pane. **Tasks**,
**Schedule** and **History** have no key of their own: use their rows in the sidebar, or the
command palette.
`Ctrl+1` to `Ctrl+6` switch [workspaces](#workspaces); nothing is replaced.


## Focus mode

`Ctrl+.` (or **Focus mode on or off** in the command palette) makes the pane you are in fill the window, whatever it shows: a note, Tasks,
Schedule, a project. The other panes, the sidebar and the tab strips go, and the top bar keeps only
the sidebar button and the window's buttons (change what goes in **Settings → Desk → Focus mode
hides**); nothing is closed, and leaving puts every pane
back as it was. While it is on, messages that need nothing from you wait; errors and **Undo** still show.

To leave: `Ctrl+.` again, `Esc`, or the **Exit focus** button — four arrows pointing inward, on
the end of the pane's tab strip. With the tab strips hidden, the strip comes back
with the button when you move the pointer to the top edge of the window. On a note, Focus mode is also
set up for writing: see [Notes](notes.md).

A workspace made from a workspace template saved while Focus mode is on opens in it. Each [workspace](#workspaces) keeps its own
Focus mode, so a "deep work" workspace can be one key away from your planning one.

## What Hollow remembers

- **Reopening the app brings back the workspace you were in**, as you left it when you quit:
  the same panes, the same tabs in each, the same tab in front and the same pane focused, and
  every other workspace as you left it too.
  - A **Journal** tab opens on the day you open the app, not the day you quit on.
  - **Schedule** keeps its day, its view and its project filter.
  - Back and forward keep their history in every tab.
  - Hollow opens out of Focus mode; a workspace you left in it is in it again when you switch to it.
  - A tab for a note, project, task or routine that has since been deleted is left out.
- To start on another workspace every time instead, set **Open on** to **A workspace** in
  **Settings → Desk** and choose its template: Hollow opens on the workspace made from it (making one the first
  time), and the workspace you were in stays as it was. If the template you chose is gone, Hollow
  opens the workspace you were last in.
- The very first time, with no tabs to bring back, Hollow opens [Home](home.md) on its own.
- If the window reloads while you're using it, you come back to where you were.

See also: [Keyboard shortcuts](keyboard-shortcuts.md), [Notes](notes.md), [Tasks](tasks.md), [Schedule](schedule.md).

</div>
