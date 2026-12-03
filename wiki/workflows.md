<div v-pre>

# Workflows

Step-by-step recipes for the things you will do most. Each one links to the page with the full
detail. Keys are shown for Windows; on a Mac, `Ctrl` is `⌘`.

## Start a day

1. Open Hollow. It lands on today's daily note.
2. Look at the margin beside the page: what is planned or due today, then your routines. (With
   the Journal in a split, open **Contents** in its header.)
3. Write in the page if you keep a journal. It saves as you go.
4. Add anything that came to mind with Quick capture (`Ctrl+Shift+N`), or open **Tasks** for
   what is late.

More: [Daily rhythm](daily-rhythm.md), [Notes](notes.md).

## Capture a task quickly

1. Press `N` anywhere outside a text field, or `Ctrl+Shift+N` from anywhere.
2. Type a title. Add a **Plan** date or project in the dialog if you want.
3. Press Enter. You stay where you were; the **Added:** message has **Undo** (or `Ctrl+Z`) if you
   change your mind. To add another straight away, press `Ctrl+Enter` instead.

To set more in one line, use the input at the top of **Tasks** instead. It reads
the shorthand:

- `Call the printer +Thesis #errands @fri !1` puts the task in the Thesis project, tags it
  **errands**, plans it for Friday and gives it P1. Write `by fri` instead of `@fri` to make Friday
  its deadline. (`+` is a project and `#` a tag; before
  1.0.0-beta.167 `#` was the project.)
- `^beta3` puts it in a milestone. It needs a project: the one you are in, or a `+project` in the
  same line.

Anything that doesn't match stays in the title, so a typo never loses words.

More: [Capturing tasks](capturing-tasks.md).

## Finish a day

1. On **Home**'s **Today's tasks**, or in today's journal margin, tick what you did and the
   routines you kept.
2. For each task still open, open **Tasks** on **Today**, right-click it and choose **Plan…** to
   give it another day, or **No date** to send it back to Unscheduled.

**Plan…** moves **Plan** dates only. If a deadline itself moved, change the task's **Deadline** in its
detail.

More: [Daily rhythm](daily-rhythm.md).

## Plan the week

1. Open **Schedule** and choose **Week**.
2. Click **Plan ▾ → Unscheduled** in Schedule's header. Tasks opens beside it showing **Overdue** and then
   **Unscheduled** (tasks with no day). Drag tasks from Unscheduled onto a day to make them due
   then, or onto an hour to give them a time. Drag a task from Schedule onto Unscheduled to take its day
   away.
3. Untick **Display ▾ → Hours off** to see the hour grid. A task with a time and a **Duration** fills its slot.
4. For a task you mean to work on but that has no deadline, set a **Plan** date instead. It shows
   with a dashed outline.
5. **Agenda** lists the next four weeks without a grid, which is a good last check.

Tasks groups tasks on the same days as Schedule, so either view works.

More: [Schedule](schedule.md).

## Deal with late tasks

1. Late tasks sit at the top of **Tasks** under **Overdue**. Schedule's **Plan ▾**
   shows how many are late, in red, and **Plan ▾ → Unscheduled** opens them beside Schedule.
2. For each one, do one of these:
   - Right-click it, choose **Deadline…** and pick a new day. (**Plan…** picks the day you'll work
     on it; the task stays late until its deadline moves.)
   - Drag it from Schedule onto another day, or drop it there from Tasks and choose **Move the
     deadline too** in the message that follows.
   - On the **Unscheduled** tab in Tasks, **park all →** sends everything overdue back to
     Unscheduled.
3. If you move one by mistake, click **Undo**, which appears for a few seconds after each move.

A task stops being late when you move its deadline or finish it. Planning it for a new day keeps it
late, reading **due Oct 14 · late**.

More: [Tasks](tasks.md).

## Run a project

1. Click **＋ New project** in the Projects view, or choose **New project…** in the command palette.
   Name it and press Enter.
2. On its **Overview**, follow **Get this project going**:
   - Set a **Focus**: one line saying what done looks like.
   - Add a few tasks under **Next tasks**.
   - If the project has stages, add a milestone (**Add a milestone**, optional). The card goes away
     once the focus is set, once the project has tasks and a project page, or when you press **Dismiss**.
3. On the **Tasks** tab, group by **Milestone**. Drag tasks between milestones. Each milestone's
   **⋯** moves its date or renames it.
4. **Notes** → **Write the project page** gives the project its own page. Once it is written, the
   project also shows in the Notes tree. **+ New note** files notes in the project.
5. The **Projects** view's **Timeline** shows every project's milestones across the months.
   **Needs attention** at the top of the list flags projects that are slipping.
6. Pausing: set the status to **Paused**. Choose **Pause due dates** so its tasks stop counting
   as overdue while it waits.
7. Finishing: set the status to **Done**. Choose what happens to open tasks, and keep **Write a
   close-out note** on for a summary of what happened.

More: [Projects and areas](projects-and-areas.md).

## Keep a routine

1. In **Tasks**, open the **Routines** tab. In **Add a routine** at the top, type its name and how
   often, such as *Stretch weekdays 7am*, and press **Enter**. To set more at once, use
   **＋ New routine**, type the same line and click **Create and open**: the editor opens, where
   **Cadence** is **Daily**, **Days** or **Every N**.
2. Break it into **Steps** if it has parts (**＋ Add a step…**).
3. Tick it each day:
   - on **Home**'s **Routines** card, where a chevron opens the steps,
   - in the margin beside your Journal page,
   - in the week strip on the Routines tab,
   - or in Schedule with **Routines** on.
4. Missed ticking a day you actually kept? Click that day in the editor's five-week grid. The
   streak recalculates.
5. Going away? **Pause** it, so it doesn't count against your streak.

More: [Routines](routines-and-events.md#routines).

## Write and file notes

1. Press `Ctrl+N` for a note next to the one you are reading, or right-click a folder in the
   Notes tree → **New note**.
2. To start from a template, choose **New from template** in the same menu, or press
   `Ctrl+Alt+T` in the empty note. A folder can have a default template that **New note** uses.
3. Link to another note by typing `@` and a few letters of its title. The other note lists the
   link in its **Properties** (`Ctrl+Alt+I`), under **Links → In**.
4. Move a note with right-click → **Move to…**, or drag it in the tree.
5. For something you want to reach from anywhere, click **Pin** at the top right of the note.

More: [Notes](notes.md), [Templates](templates.md).

## Work side by side

1. **Alt**-click almost anything in the sidebar to open it to the side (a note also has **Open to
   the side** on its right-click menu). For example, open Schedule next to today's journal page. Or use the split button at the end of a pane's tab strip:
   **Split right** or **Split down**.
2. Drag the line between the panes to change their widths. Right-click the line for **Swap
   panes** and **Equalise**.
3. Open the same note in both panes to see two parts of it at once. They are one note: type in
   either and it appears in the other.
4. The **+** at the end of a pane's tab strip opens Journal, Tasks, Schedule,
   Projects, History or a new note as a tab in that pane.
5. To go back to one pane, close a pane's last tab, or choose **Close pane** in its **⋯** menu to
   keep its tabs. For more room, click the sidebar button at the top of the sidebar to shrink it
   to icons.

A note's Properties and the task and routine editors open beside what you are looking at in
the same way, as **detail tabs**. `Ctrl+Shift+\` shows or hides them.

More: [Tabs and the split view](tabs-and-split.md#detail-tabs).

## Find anything

1. Press `Ctrl+K`.
2. Type part of a note's title or text, or a task's title or description.
3. Or type an action: **New task**, **New note**, **Open help** and so on.

More: [Search and the palette](search-and-palette.md).

## Use a second device

1. On the first computer: **Settings → Account & data → Sign in to sync**, and log in or create an
   account. Everything already on the computer moves into the account.
2. On the second device, install Hollow and log in with the same account. Give it a minute to
   download.
3. Watch the sync status at the foot of the sidebar. It reads **Syncing…** while changes are on
   their way and **Synced** when both devices are up to date; **Offline** and **Stalled** say
   when something is in the way.

Edit one project on one device at a time while either of them is offline. Two offline edits to the
same project's milestones or status can lose one of them.

More: [Sync and your account](sync-and-account.md).

## Keep a backup

1. Before installing an update, go to **Settings → Account & data → Export backup** and save it somewhere
   safe.
2. For a readable copy you can open elsewhere, use **Export everything** (a zip of Markdown files) or
   **Export as JSON**.
3. To get a backup back: **Settings → Account & data → Restore backup** (local mode only).

More: [Backup and your data](backup-and-data.md).

## Report a problem

1. Open **Settings → Privacy** and press **Send feedback…**; pick **Something broke**.
2. Give it a title and say what you did and what happened. Your recent activity is attached for you.
3. If it's about sync, signed in, the sync diagnostics are attached too; to see them first, open
   **Settings → About** and press **Copy sync diagnostics**.

More: [Privacy and feedback](privacy-and-diagnostics.md).

</div>
