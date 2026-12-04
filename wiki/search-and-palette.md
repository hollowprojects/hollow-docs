<div v-pre>

# Search and the command palette

One box does both. Open it with **Search or run a command** in the middle of the top bar (the
magnifier when the window is narrow), or `Ctrl+K`.
`Ctrl+Shift+K` opens it too, and is the one to use while you write in a note, where `Ctrl+K` adds a link. `Ctrl+P` opens it as **Find**, on **Notes and folders** only, which
looks up notes and folders by title, or tags when you start with `#` (see [Tags](#tags)). See
[The sidebar](sidebar.md#find).

## Searching

Start typing. Results update as you type and come from:

- **Notes**, matched on title and full text, with the words around the match as plain text.
- **Tasks**, matched on title and description.
- **Events**, matched on title and place, from a year back to a year ahead. Each shows its date
  (a repeating one, its next date) and opens the event; on the phone, **Schedule** on that day.
- **Routines**, under their own heading.
- **Projects**, every project and area whose name has what you typed — pinned or not, finished
  or paused too — each marked **Project** or **Area**.
- **Tags**, whose name has what you typed, even without the `#`: *character* finds **#character**.
  They come last, under everything else, with how many items carry each.
- **Days**: type a date — `2026-10-03`, `10/3`, `10/3/26`, `today`, `tomorrow` or `yesterday` — and
  the palette offers **Go to Journal —** *that day* to jump to its journal page.

Results are listed under headings — **Projects** first, then the actions, then **Notes**, **Tasks**,
**Events**, **Routines** and **Tags**, and in Find **Folders**. Commands and settings match every
word you type in any order: *dark mode* finds the theme setting. Within each, a name that *is* what you typed comes first,
then names that start with it, then names that contain it, then notes and tasks that only mention
it in their text.

Use ↑ ↓ to move and Enter to open. Opening a task takes you to **Tasks** with the task
open beside it; opening a note takes you to it in Notes. `Ctrl+Enter` on a note opens it to the side, in a
second pane. A project or a tag opens its page in place of what you are looking at;
`Ctrl+Enter` (or `Ctrl`-click) opens it in a new tab, and `Alt+Enter` (or `Alt`-click) beside.
**Enter** on a tag opens [its page](notes.md#tag-pages).

With nothing typed, only your pinned projects are listed, under **Projects**.

### Search on the phone

**Search** in the bottom bar opens the same box, with the keyboard up. Before you type it lists
**Recent**: the notes, tasks and screens you opened lately on this phone, newest first, then any
other **Open tabs**. Nothing is picked, so **Return** does nothing until you type or tap a row. The
actions (**Create**, **Go to** and the rest) appear once you type. Recent starts empty each time the
app starts. **Cancel** closes it.

## Tags

Start with `#` to look up a tag, in the whole palette and in Find alike:

- **Tags** come first: those whose name starts with what you typed, then those that only contain
  it, the most used first within each, with how many items carry the tag. **Enter** on one opens
  the tag's page in a tab of its own (see [Notes → Tag pages](notes.md#tag-pages)).
- Under them are the newest notes, tasks and routines carrying the best-matching tag, up to eight,
  each under its own heading (**Notes**, **Tasks**, **Routines**). Finished tasks are left out. **Enter** opens the item as a search result would.
- A bare `#` lists every tag, the most used first.
- Text matches are not shown for a `#` search: they would match the word, not the tag.

When you have typed something, three buttons sit under the results: **New note from query** makes
a note titled with what you typed, **New task from query** opens Quick capture with it filled in,
and **New routine from query** makes a routine with that name and opens it. Its name is read as
the Routines tab's **Add a routine** reads it: *Stretch weekdays 7am* is Stretch, on weekdays, at
7:00 AM.
They are not shown for a `#` search.

## Actions

With the box empty, or when your text matches an action name, the palette lists actions, grouped
under headings: **This note** (while a note is open), **Create**, **Go to**, **Workspaces**,
**Workspace templates**, **Layout**, **Settings**, **Help**, and **Commands** for the rest. An action
with a keyboard shortcut shows it at the right of its row: **Go to Settings** shows `Ctrl+,`,
**New note** `Ctrl+N`.

| Action | What it does |
|---|---|
| New note | A note next to the one you are reading, from that folder's default template if it has one |
| New blank note | The same, without the template |
| New task | Quick capture in task mode |
| Quick capture | Quick capture, as `Ctrl+Shift+N` opens it |
| New project… | Asks for a name, then opens the new project on its Overview |
| New area… | The same, for an area: a project that is never finished |
| New template | Starts a template and opens it in a tab |
| New note from template | Asks for a title, then a template |
| New event from template… | Picks an event template, then a day, and adds the event (see [Templates](templates.md)) |
| Save note as template | Makes a template from the note you are reading |
| Add task for today | Quick capture dated today |
| Add to today's journal | Quick capture as a line for today's journal page |
| New routine… | Asks for the routine's name in the palette's field (*Stretch weekdays 7am* reads its cadence and time too), then makes it and opens it in a tab (on the phone, Tasks on its **Routines** tab). **Esc** makes nothing |
| Go to Home | Your day at a glance (see [Home](home.md)) |
| Go to Journal | Today's journal page |
| Go to Tasks | Tasks |
| Go to Tasks · Today / Go to Tasks · To plan | Tasks, on that **When** chip |
| Go to Schedule | Schedule |
| Go to Notes | **All notes**: every note as a table you can sort and filter, with your pinned notes and tags at the top (see [Notes](notes.md#the-front-of-all-notes); a **New note** button while you have no notes). Typing *all notes* or *notes home* finds it too |
| Find a note… | Turns the box into **Find**, on **Notes and folders** only, as `Ctrl+P` does |
| Random page | Opens a note picked at random to read, never a journal day or an archived note (see [Reading a note](notes.md#reading-a-note)) |
| Go to Routines | Tasks, on its **Routines** tab ("habits" finds it too) |
| Go to Projects | The Projects view: every project and area ("projects" or "areas" finds it too) |
| Go to History | [History](history.md): every change you made, by day (also found by "review", "recap", "weekly", "activity", "log" or "audit") |
| Go to Templates | The [Templates](templates.md#the-templates-screen) screen: every note, project and task template ("preset" finds it too) |
| Properties to the side / Properties below | The Properties of the note you are writing in, following it |
| Unscheduled to the side / Unscheduled below | Tasks narrowed to overdue work and tasks with no day |
| Layout: One pane / Side by side / Stacked / Three panes / Four panes | Rearranges the main area into that shape (see [Tabs and the split view](tabs-and-split.md#layouts-one-to-four-panes)) |
| Sidebar: Full / Sidebar: Icons | Sets the left sidebar to full or a column of icons (see [The sidebar](sidebar.md#full-or-icons)) |
| Show or hide detail | Shows or hides the detail tab beside the screen, like `Ctrl+Shift+\` |
| Focus mode on or off | [Focus mode](tabs-and-split.md), like `Ctrl+.` |
| Save as workspace template… | Saves the panes you have as a workspace template, like `Ctrl+Alt+S` (see [Workspace templates](tabs-and-split.md#workspace-templates)) |
| Switch to dark theme / Switch to light theme | The other theme, in one step (**Settings → Appearance** has the rest) |
| Go to Settings | Settings |
| Settings: Appearance / Writing / Tasks & dates / Desk / Account & data / About | Settings, on that group. Typing a setting's name finds its group: *density* finds **Settings: Appearance**, *backup* finds **Settings: Account & data** |
| Settings › *group* › *setting*, one for every setting | Listed when you type a setting's name, as Settings shows it: *open on* finds **Settings › Desk › Open on**, *keep a copy* finds **Settings › Account & data › Keep a copy of every file on this device**. Settings opens on that group, scrolled to the setting, with the setting lit for a moment and ready for the keyboard |
| Keyboard shortcuts | The [Keyboard shortcuts](keyboard-shortcuts.md) page of this guide |
| Open help | This guide |
| What's new in this version | The release notes for the version you are running |

Some actions appear only when they apply:

| Action | When |
|---|---|
| *project* | Under **Projects**, for each project you have pinned, while nothing is typed (typing a name lists every project that has it) |
| New note in *project* | For each active project |
| *workspace* | Under **Workspaces**, one for each of your [workspaces](tabs-and-split.md#workspaces); **Current** marks the one you are in, and the first six show their key (`Ctrl+1` to `Ctrl+6`). Switches to it, replacing nothing |
| Switch workspace… / New workspace… | **Switch workspace…** lists only your workspaces (Backspace in the empty box, or **×**, goes back to everything); **New workspace…** names a new one |
| Writing / Weekly planning / Review the week / Project desk | Under **Workspace templates**, the four [setups](tabs-and-split.md#setups) that come with Hollow ("setup" finds them). The first time it makes that workspace (Writing asks which note, Project desk which project); after that it switches to it. Not on the phone, which has no workspaces |
| *workspace template* | Under **Workspace templates**, one for each you have saved. One you saved under a setup's name is not listed twice: the row above is the one shown, and yours stays in **New workspace…**. Switches to the workspace made from it, or makes one from it; nothing on screen is replaced (see [Workspace templates](tabs-and-split.md#workspace-templates)) |
| Duplicate note | While a note is open — copies it |
| Markdown source on or off | While a note is open, on the computer — shows the note as Markdown text, or back, like `Ctrl+Shift+M` |
| File note under *folder* | While a note is open — one per folder, moves the note there |
| Attach a task / Link a note / New task from this note | While a note is open — the same as its **⋯** menu, for the note you were last writing in. Handy in Focus mode, which has no header |
| Add a task for this day | On a journal page, written or not — a task planned for that page's day |

Your note templates are listed too, under **Templates**: choosing one makes a new note from it.
With nothing typed the palette shows the first twelve; type to find the rest.

Actions can also be reached by their keywords, so `feedback` finds *Settings: Privacy*, `night` finds
*Switch to dark theme* (or light), and `changelog` finds *What's new in this version*.

## Naming a new project

**New project…** turns the box into a name field: type the name and press Enter. The **New
project…** items in the sidebar and on the Notes heading's right-click menu (**Project…**) open the palette
this way too.

Once you have areas, naming a project also shows **Area** under the name: **None**, then your areas
by name. Pick one and the new project is made in that area; press Enter to create it as before. A new
area has no **Area** field, since an area doesn't belong to another.

</div>
