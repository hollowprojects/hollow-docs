<div v-pre>

# Templates

## Start here

A template is something you start from again and again: a note, a project, a task or an event.
**Templates**, in the sidebar's views, lists every one.

### The three things most people do here

1. **Make something from one.** Open **Templates** in the sidebar, point at a template's row and
   click the button at its end: **New note**, **New project**, **New task** or **New event**.
2. **Make your own.** Click **＋ New template ▾** and pick **Note template**, **Project template**,
   **Task template** or **Event template**; it opens in a new tab. Or right-click a task and choose
   **Save as template…**.
3. **Fill an empty note from one.** In an empty note, click **Template ▾** in the header (or press
   `Ctrl+Alt+T`) and pick a template.

### The words it uses

- **Note template**: a note you reuse. One with **fields** is a note type, such as Assignment.
- **Project template**: the shape of a project or an area: its widgets, milestones, starting notes
  and tasks.
- **Task template** and **Event template**: a task, or an event, you make often.
- **Variable**: a word in double braces, such as `{{title}}`, filled in when a note is made. Type
  `{` to pick one.
- **Default template**: the one a folder's new notes start from; **★** marks the one new projects,
  or new areas, start from.

## Reference

A template is something you start from again and again. There are four kinds:

- A **note template** is a note you reuse: a character sheet, a meeting log, a weekly review, the
  page your journal starts from each day.
  A note template with **fields** is a note type, such as Assignment or Character: see
  [Note types and fields](note-types.md).
- A **project template** is the shape of a project, or of an area: its page's widgets, its
  milestones, the notes it starts with and the tasks it starts with.
- A **task template** is a task you make often: its title, description, priority, tags and steps.
- An **event template** is an event you put on your calendar often: a birthday, a client meeting.
  It keeps the event's title, whether it is all day or at a time, how long it lasts, how often it
  repeats, its colour and its notes.

## The Templates screen

**Templates** in the sidebar's views, under **History**, opens the screen that lists every
template. You can also get there with **Go to Templates** in the command palette, or **Templates** in a
new tab.

- The templates are grouped in the tabs' order: **Notes**, **Projects** (project and area templates),
  **Tasks**, **Events**. Each row says what the template makes. A note template says where its notes
  are filed (a folder, or a project) and how many fields it has, such as "Fantasy Writing · 4
  fields"; one filed in whatever folder you start it from says nothing there. A project template
  says how many projects were made from it (**used 4×**, once there is one), and an area template
  is marked **area**.
- **★ Default for new projects** marks the template a new project starts from, and **★ Default
  for new areas** the one a new area starts from. There is one of each.
- The tabs under the title, **All**, **Notes**, **Projects**, **Tasks** and **Events**, show one kind. **Search
  templates** finds a template by its name or its line; each result is marked with its kind.
- Click a row to open the template in a tab. `Ctrl`-click opens it in a new tab, `Alt`-click to the
  side, and a right-click offers every way to open it. That edits the *template*.
- To make something from a template, point at its row (or `Tab` to it) and click the button at the
  end of the row: **New note** on a note template (the note opens), **New project** or **New area**
  on a project template, **New task** on a task template (the task opens beside) and **New event**
  on an event template (it asks for the day). The right-click menu has the same thing as **New note
  from this**, **New project from this**, **New task from this** and **New event from this…**.
- The same menu has **Rename**, which names the template right in its row (`Enter` keeps the name,
  `Esc` leaves it as it was); a message says so, and **Undo** on it puts the old name back.
  **Duplicate** adds a copy named "… copy"; its message has **Open**, which opens the copy.
  **Delete template** deletes one of your own templates straight away; its message has **Undo**,
  which brings it back. Notes, tasks and projects already made from a template keep everything
  they have.
- **＋ New template ▾** makes a **Note template**, a **Project template**, a **Task template** or an
  **Event template** and opens it in a new tab.
- With no templates of your own yet, the screen lists the ones that come with Hollow.

### Templates that come with Hollow

Some templates come with Hollow and are marked **built in**, at the end of each group:

- **Notes**: *Meeting notes*, *Daily journal*, *Reading notes*, *Assignment*, *Character*, *Weekly
  review*, *Project brief*, *Decision record*, *1:1*, *Chapter* and *Lecture notes*.
- **Tasks**: *Weekly review* (repeats weekly), *Pay bills* (monthly), *Prepare a presentation*,
  *Draft a chapter*, *Assignment* and *Weekly reading*, each with its steps.
- **Events**: *Birthday*, *Client meeting*, *1:1* (30 minutes), *Appointment* and *Focus block*
  (90 minutes).

If one of your own templates has the same name as one of Hollow's (say you added the old starter
templates), only yours is listed.

You can change them like your own. Open one (click it, or **Edit** on its right-click menu) and
change anything: the first change saves your version, which takes the built-in's place everywhere
you pick a template, marked **built in · edited**. To go back, choose **Reset to Hollow's version**
on its right-click menu or on **⋯** in its tab; it asks first, then the version that comes with
Hollow is back. Notes and events already made from it keep what they have. **Duplicate** makes a
separate copy and keeps the built-in as it is.

A built-in you don't use can be deleted like your own: right-click it, or open it and use **⋯**, and
choose **Delete template**; it asks first. It leaves the Templates list and every place you pick a template from, on
all your devices; if you had changed it, your version is deleted too. Because it comes with Hollow,
it can always come back: **Deleted (2)**, under the list, shows the deleted ones again, faded;
right-click one and choose **Restore template**.

To put everything back at once, use **⋯** at the top of Templates → **Restore Hollow's templates…**.
**Bring back the ones I deleted** restores every deleted built-in; **Undo my changes to them** (off
unless you tick it) also resets every built-in you changed to the version that comes with Hollow.
Templates of your own are never touched.

If you arranged your sidebar before Templates came, it is not added for you: right-click the
sidebar → **Edit sidebar** → **+ Add view** → **Templates** puts it at the end of the views.

## Project templates

Every template's tab — project, note, task or event — has the same header. On the left of the
quiet line is what it is (**Project template**, **Template**, **Task template**, **Event
template**) and when it was last edited, or **built in** for one that comes with Hollow, then the
template's name as the title. On the right:

- **⋯**: **Rename** puts the caret in the name with it selected, so typing renames it; when you
  leave the name, a message says **Renamed** with **Undo**. **Duplicate** makes a copy named
  "… copy" and says so, with **Open** to open the copy. **Reset to Hollow's version** is there on a
  built-in you have changed. **Delete template** asks first; your own template's delete then says
  **Deleted**, with **Undo**, which makes the template again and opens it. Undo brings back the
  template itself, not what pointed at it: a note template is no longer the default where it was,
  and a project template no longer lists the projects made from it.
- One button for using it: **New project from this** (or **New area from this**), **New note from
  this**, **New task from this** or **New event from this**.

The fields under the name all look the same: a small label on the left, the value on its right. A
field that takes [variables](#variables-in-task-project-and-event-templates) has **{** at its end.

A project template's tab is laid out like a note: **Project template** (or **Area template**) on
the quiet line, then its name as the title. Under the name:

- **Kind**: **Project** or **Area**. An area has no milestones.
- **Default**: **Use as default for new projects** (or **new areas**). Turning it on for one
  template turns it off for the template that had it.
- **Used by**: the projects made from it. Click one to open it.
- **Widget layout**: the widgets a new project's page starts with. **Edit layout** lets you add,
  remove, move and resize them, as on a project's page; **Done** keeps the change, **Cancel**
  throws it away. **Reset to project defaults** goes back to the layout every new project has.
- **Milestones**: each one a name (it takes variables) and a date counted from the day the project starts —
  **start + 3 days**, **start + 2 weeks**. **＋ Add milestone** adds one; **×** removes one.
- **Starter notes**: notes made in the new project's folder, each with a title and the note
  template it starts from (**Empty note** for none).
- **Starter tasks**: tasks the project starts with, each picked from your task templates, with a
  plan date counted from the start, or **no date**. **Edit** opens that task template. With no task
  templates yet, **New task template** makes one.
- **New project from this** (or **New area from this**), at the right of the title line, asks
  for the new project's name and makes it from this template, starting today.
- **⋯** has **Rename**, **Duplicate** and **Delete template**.

Every change is saved as you make it. A change applies to projects made from now on: projects
already made from the template keep what they have.

### A template from a project

To start a template from a project you already have, open the project's **⋯** → **Save as
template…**, or right-click the project in the sidebar → **Save as template…**. The new template,
named after the project (*Short story collection template*), opens in a tab with its name selected,
so you can type a new one. It keeps the project's
widget layout, its milestones and its open tasks: each open task becomes a task template the
template starts a new project with, planned the same number of days from the start as it is from
today. Done tasks, notes and routines stay behind. (Up to 20 open tasks are kept.) The line at
the foot of the sidebar says what it made (*Saved as a template, with 5 task templates*), and its
**Undo** deletes the template and those task templates.

A template you make with **＋ New template** and close without changing anything isn't kept.

## Task templates

A task template's tab is laid out the same way, with **Task template** on the quiet line. Under its
name, the fields a new task takes from it: **Task title** (the new task's title; the template's
own name is the heading, and is used when this is left empty), **Priority**, **Tags** and
**Description**, then **Steps**: the task's checklist. The fields are rows, as in a task's detail:
one with nothing set reads **Empty**, and clicking **Empty** sets it there. **＋ Add step** adds a
step and **＋ Sub-step** a step under it. Task templates are for tasks, not routines: they have no
repeat.

**New task from this**, at the right of the title line, makes a task from the template as it is
now and opens it.

To make a task from one where you add tasks, use the **Template** chip:

- In the **Add a task** box at the top of **Tasks** (and a project's Tasks), type the task's name if
  you like, then pick a template from **Template**. The task is made at once: the template's
  priority, tags and steps, under the name you typed (or the template's title, when you typed none).
- In the **New task** box (the command palette's **New task**, or `N`), pick a template from
  **Template** beside the project, then **Save**. What you type and pick there — the name, project,
  plan date and tags — goes over the template's.

## Event templates

Two event templates come with Hollow, at the end of the **Events** group, marked **built in**:

- **Birthday**: all day, every year, in its own colour, with "Gift ideas:" in its notes.
- **Client meeting**: an hour long, with an Agenda / Notes / Follow-ups outline in its notes. It has
  no start time of its own, so using it asks for one.

An event template's tab has **Event template** on the quiet line and **New event from this** at
the right of the title line, for making an event from it. Under the name a line says you are
editing the template, so a change there applies to every new event made from it. Then the
template's fields, and a preview of next week under them:

- **Title**: the default title for new events. Left empty, the template's name is used.
- **Days**: the days of the week it falls on. Pick one or more and the template repeats weekly
  on them; pick none and it lands on the day you choose when you use it.
- **Starts at** and **Length**: the time it starts and how long it lasts. Type the time as you'd
  write it (*930a*, *14:00*). Leave **Starts at** empty and you are asked for the time each time
  you use the template. An all-day template has
  **Lasts (days)** instead.
- **All day**: on for an event with no time.
- **Repeats**: **Doesn't repeat**, **Daily**, **Weekly**, **Monthly** or **Yearly**, and **Every**
  how many. A weekly one with no **Days** repeats on the weekday of the day you pick.
- **Colour** and **Notes**: what every event made from it starts with.
- **⋯** has **Rename**, **Duplicate** and **Delete template** (on a built-in you have changed,
  **Reset to Hollow's version** too).

**Next week** is a small Schedule of the coming Monday to Sunday: the events the template would
make, in its colour, beside the events already on your calendar that week, shown faded. It
changes as you edit. Under it, any clash is named — "Wednesday's Standup overlaps Dentist" — or
it says why the template has no place yet (no **Days**, or no start time).

A built-in opens ready to change, like your own; see [Templates that come with
Hollow](#templates-that-come-with-hollow).

### Making an event from a template

**New event from template** asks for the template, its **Title**, the **Date**, and the **Time**
when the template has no start time of its own, or when you had already picked a time on
**Schedule** (that time is used over the template's, with the template's length). The **Title** starts on the template's and is
selected, so you can type over it: choose **Birthday**, type "Mum's birthday", and that is the
event's name. Leave it empty and the template's title is used. **Add event** puts it on your
calendar, with the template's length, repeat, colour and notes, and opens it beside, where you can
change any of them. It opens from:

- the new-event editor on **Schedule** and on **Tasks → Events**: **More…** keeps the day (and time)
  you had picked, and the title you had typed. The editor also shows your first three event
  templates as chips: clicking one fills the editor in from the template, and **Save** adds the
  event (**Cancel** adds nothing). A title, colour, notes or repeat you had set stays, and so does
  a time you clicked or dragged on. With no templates to show, the button reads **From template…**;
- a template's **New event** button on this screen, or its right-click menu: **New event from this…**;
- **New event from this** in the template's own tab;
- a new tab (**+**): **New event from template…**;
- the command palette: **New event from template…**.

To make a template from an event you already have, right-click it on **Schedule** and choose
**Save as template**. The template takes its title, time, length, repeat, colour and notes, and is
named after it.

## On the phone

The phone's sidebar has **Templates** too. It lists every template, but you can't edit one there:
templates are edited in Hollow on your computer. A project template's row has **New project from
template** (or **New area from template**), which asks for a name and makes the project. An event
template's row has **New event from this**, which asks for the day; the event it adds is shown on
**Schedule**, on its day.

## Where note templates live

In the note explorer, the **Templates** group near the bottom of the tree lists them, with a
count. It is closed by default; open it to see them. **Templates** in the command palette opens it
for you.

- Click a template to open it. It opens in a tab marked with a small page icon, like a note, and you can split,
  move and close that tab like any other.
- **+ New template** at the end of the group, **New template…** on the Notes heading's right-click menu, or **New
  template** in the command palette, starts one called *Untitled template*. If you close it
  without naming it or writing anything, it is removed again.
- Right-click a template for **Use**, **Edit template**, **Set as default for**, **Move to**,
  **Rename**, **Duplicate** and **Delete template**.
- Right-click the **Templates** heading for **New template…** and **New folder**. Folders only
  group the list. Right-click a folder to rename or delete it; deleting a folder keeps the
  templates that were in it.
- The template your journal uses is tagged **DAILY**.

You can also turn a note into a template: right-click the note → **Save as template**, the note's
**⋯** → **Save as template**, or **Save note as template** in the command palette. The new template
opens in a tab. The template takes the note's text and tags, and files
new notes in the note's folder.

## Editing a note template

A note template's tab is laid out like the note it makes: the same large title, the same width of
text, the same toolbar, and a status line under the text. Alone on screen its text has a note's
page width; beside another pane it fills the pane, as a note does. It has:

- The word **Template** on the quiet line above the name (with when it was last edited), then the
  template's **name** — what you pick it by.
- **New note from this** at the right of that line: a note from the template, in a new tab. Its
  **▾** has the other places and **Insert into focused note**, described below. **⋯** has
  **Rename**, **Duplicate** and **Delete template** (see [Project templates](#project-templates)).
- Under the name, a **Template settings** card with the template's own settings, one to a line.
  Click **Template settings** to fold it away or open it again. Folded, it is one line that
  says what is set — the project, where it files new notes, the title a note made today would get, the
  tags and how many fields — with **Edit** to open it. It starts folded once the template says
  where its notes go, and open on a new one; while Hollow is open it stays as you left it.
- **Files new notes in**: the folder new notes land in when you do not start from a folder. Left on
  **The folder it is started from**, such a note goes to Unfiled. When that folder belongs to a
  project, the project's name shows under it. On the journal's template this field is fixed to
  **Journal**, with the line "Journal pages always live in Journal": a note made from it always goes
  to the Journal folder, wherever you start it from.
- **This template lives in**, once you have template folders: which folder the template sits in.
- **Title pattern**: the title new notes get. Variables work here (**{** at the field's end picks
  one), so `New character {{date}}` gives
  *New character 2026-09-28*; the line under the field shows what it gives today. Left empty, a note gets an automatic title such as
  *2026-09-28 - Ad hoc 1*. If a note with that title already exists, the new one gets a number
  after it.
- **Default for**: where new notes start from this template — the journal, folders and projects;
  see [Default templates](#default-templates). It names them; click it to change them. (A built-in
  you have not changed has none yet.)
- **Tags** that new notes will carry. Type in **Add tag** and press Enter.
- **Fields**, across the card: what makes notes from this template a type (see [Note types and fields](note-types.md)).
- The **body**, with the same editor as a note. As in a note, its toolbar is always there when the
  template is the only pane, and shows when the pointer is over the text in a split.

Templates save as you type; the status line says **Saving…**, **Unsaved** or **Saved**.
Changes apply only to notes created afterwards.

## Variables

Put these in the body or the title and they are filled in when a note is created. In the body
they show as small tokens. Type `{` to pick one from a list, or pick one under **＋ Insert** on
the toolbar; both show what each variable gives right now, such as *date — 2026-11-05*.

| Variable | Becomes |
|---|---|
| `{{title}}` | The new note's title |
| `{{date}}` | The date, as `2026-09-28` — it does not follow the Date format setting |
| `{{longdate}}` | The date written out, such as *28 September 2026* |
| `{{weekday}}` | The day of the week, such as *Monday* |
| `{{week}}` | The ISO week number, as `W40` |
| `{{time}}` | The current time, 24-hour with seconds (`14:05:09`) |
| `{{project}}` | The project the note is filed in, or nothing if it is in none |
| `{{folder}}` | The folder the note is created in |
| `{{cursor}}` | Nothing: it marks where the caret starts in the new note |

On a journal page the date variables give that page's day, not today's. Anything else you write
in double braces is left exactly as written. `[[Note Title]]` in a template becomes an ordinary
link to that note.

### Variables in task, project and event templates

The same variables work in the other kinds of template, except `{{folder}}` and `{{cursor}}`,
which only mean something in a note. Click **{** at the end of a field to put one in that field,
where the caret was (at the end when the field didn't have the caret).

- **Task templates**: in the title, the description and the steps. The date variables give the
  task's do day when the template (or what you picked) sets one, and today otherwise.
  `{{title}}` in the description or a step is the task's title.
- **Project and area templates**: in the description and the milestone names, and in the starter
  tasks' own text. The date variables give the start day you pick; `{{project}}` and `{{title}}`
  are the new project's name. A starter task's dates are its own do day.
- **Event templates**: in the title and the notes. The date variables give the event's day.

## Using a template

- **New note from this** on the template's tab opens the new note in a new tab; its **▾**, or
  **Use** in the template's right-click menu, has **New note**, **New note in a new tab**, **New
  note to the side** and **New note below**. The note goes to the template's folder.
- Right-click a folder → **New from template** and pick one. The note goes into that folder.
  **Browse all…** opens a picker that also asks for a title and offers the built-in templates
  (*Meeting notes*, *Daily journal*, *Reading notes*), or your version of one you have changed.
- In an empty note, click **Template ▾** in the header or press `Ctrl+Alt+T`, and pick one. The
  note you are in is filled in; it keeps its place and its title, unless the title was the
  automatic one and the template names notes. The button is there only while the note is empty.
- **New note from this ▾ → Insert into focused note** puts the template's text at the caret of the note you were
  last writing in. That note has to be open in another pane.
- In the command palette, your templates are listed, marked **Template**; choosing one makes a
  note from it. **New note from template** (`Ctrl+Alt+N`) opens the picker.

## Default templates

A folder can have a default template. **New note** in that folder then starts from it — from the
folder's right-click menu, from `Ctrl+N` while you are reading a note in that folder, and from a
project's **+ New note**.

- Right-click a folder → **Default template** and choose a template, **Inherit** or **None**.
- **Inherit** is where every folder starts: it uses its parent folder's default, and failing that
  its project's (**Edit project… → Default note**). The menu shows which template that gives.
- **None** means no template in this folder, whatever its parent or project says.
- **Default for** in a template's **Template settings**, and **Set as default for** in its right-click menu, set
  the same thing from the template's side. Ticking a folder that is already ticked returns it to
  **Inherit**.
- When a default has been applied, a message says **Created from** *the template* with **Blank
  instead**. Click it to empty the note.
- **Blank note** in the same menus, and **New blank note** in the command palette, skip the
  default.
- Notes in **Unfiled** never get a default.

Deleting a template that is a default clears it from those folders and projects, and says how
many. Notes already made from it are not changed.

## The journal's template

New journal pages start from the journal's template.

- Set it with **Default for → Journal** in a template's **Template settings**, or under **Journal template** in
  **Settings → Writing**. Both are the same setting.
- If you have not set one, a template named *Daily* is used, as before. **Automatic** in the menu
  means exactly that. **None** means an empty page.
- A day you have not written yet shows the template in grey, with a line above it: **Journal
  template · applies when you start writing**. Click the page, or just start typing, to start the entry from it.
- **Change ▾** picks another template for that day only. **Start blank**, or holding `Alt` while
  you click the page, starts an empty page.

## Starter templates

The starter templates that **Add starter templates** used to add (for drafting a book or following a
course) now come with Hollow: *Chapter*, *Lecture notes*, *Draft a chapter*, *Assignment* and
*Weekly reading* are built in, listed with the others above. Ones you added before stay as your
own templates.

</div>
