<div v-pre>

# History

## Start here

History is the record of what you did: every change to your tasks, notes, routines and projects,
by day, newest first, from all your devices. Use it to find something you changed, or to put a
change back.

### The three things most people do here

1. **Find a change.** Click **History** in the sidebar. Type in **Search**, or tick a **Type** or a
   **Project or area** under **Filter**. **Day**, **7 days** and **30 days** set how long a stretch
   you look at, and **‹ ›** step back and forward.
2. **Put a change back.** Point at its line and click **Undo** at the end of it. When a change
   can't be undone, **Undo** is greyed, and pointing at it says why.
3. **See one item's record.** At the foot of a task or a routine, or at the end of a note's
   **Properties**, click **Open History ›**. Right-clicking a note, a task or a routine and choosing
   **History** does the same.

### The words it uses

- **Change**: one line in History: what happened to an item, and when.
- **Source**: **Desktop** or **Phone**, where the change was made.
- **Day strip**: the bars above the list, a day each: how many changes, and how many tasks done.
- **Slipped**: tasks that went late or moved later this week. **N slipped this week ›** opens them
  in Tasks.
- **Keep history for**: under **⋯**, how long History is kept, for all your devices.

## Reference

Hollow keeps a record of what you have done to your stuff: every task, routine, note, folder and
project you created, edited, moved, completed, linked, archived or deleted, across every one of your
devices. That record is **History**.

Open it from **History** in the sidebar, one of the views at the top (it was called **Review**
until this version). You can also choose **Go to History** in the command palette (`Ctrl+K`);
typing *history*, *activity*, *log*, *audit* or *review* finds it. **History ›** at the foot of the
Settings list and **Open History ›** in **Settings → Account & data** open it too, in a tab of its
own. On the phone, open **History** from the drawer: it opens in full, each change on two lines.

A project opens History kept to that project (the project, its tasks and its notes, and tasks moved
out of it since): see [One item's History](#one-items-history).

## What it is for

- **Finding something you changed.** You remember renaming a note on Tuesday but not what you
  renamed it to, or you want to know when a task was moved out of a project.
- **Reporting a bug well.** When something goes wrong, the record shows exactly what happened in the
  seconds before.

You do not have to do anything to file a good bug report: your recent activity is attached to every
report automatically. See [Privacy and feedback](privacy-and-diagnostics.md).

Note text is never recorded. An edit to a note's body shows as *edited* with a word count like
**+30 words**, never the words themselves. The same is true of task and project descriptions.

## Reading History

History covers **Day**, **7 days** or **30 days**, ending on the day the header shows. **‹** and
**›** step back and forward, and **Today** brings you back. Click the dates in the header (they end
with the week number, such as **W40**) to pick a day from a calendar: History then ends on that day.
The tab's title says the length when it isn't 7 days, such as **History · 30 days**.

For **7 days** and **30 days**, a block above the table has two bars for each day: how many changes,
and how many tasks you completed. Click a day's bars to jump the table to that day. Beside the bars
are the period's totals: tasks done, notes written and routine check-ins, and, when tasks slipped
this week, **N slipped this week ›**, which opens **Tasks** on its **Slipped** chip.

**Display ▾** in the header has two ticks, kept on this device: **Show day strip** for that block,
and **Show year** for the year, a square for every day of the year, darker on the days you got more
done. The year is off until you tick it. When it shows, the days History is showing are outlined
and it opens scrolled to them; click a day to move History there; point at one to read what it
held. On a phone it is twelve small months, and tapping one shows that month. The year comes from
your tasks, routines and journal, so it stays full however long you keep History.

The changes are a table, headed **Every change** with how many there are, under a heading for each
day, such as **Today · 3 changes**, newest first. Each day's heading has **Open this day's page**,
which opens that day's journal page in place of History. Ctrl-click opens it in a new tab,
Alt-click to the side. Its columns are:

- **Time**: when it happened.
- **Item**: a mark for what happened and the item's name. Click the name to open the item
  (**Alt**-click to open it beside History, middle-click for a new tab). Folders, and items deleted
  since, have nothing to open.
- **Type**: Task, Event, Routine, Note, Folder or Project.
- **Change**: what happened to it, with what it was and became where History knows, such as
  **updated Deadline: Oct 2 → Oct 6**.
- **Project or area** (**Project** in a narrow pane), and **Source** (**Desktop** or **Phone**: where
  the change was made). **Source** shows only when the period has changes made on the phone.

Click **Time** to sort oldest first, and again for newest first. **Item**, **Type** and **Project**
sort the lines within each day, A to Z and then Z to A; the days stay in order. In a narrow pane,
such as half a split, **Source** goes first, then **Type**, then **Project**; **Time**, **Item** and
**Change** always stay.

Several saves to one note in one sitting are one line, with **×3** for three saves. When you edit
the same item several times in a row, the edits are one line too, such as **Note Atlas brief edited
×6** with the times they ran from and to; click it to see each edit on its own line beneath it.

Point at a line, or move to it with **Tab**, and **Undo** appears at the end of its change. Click it
to put the change back (see **Undo this change** below). When the change can't be undone, **Undo**
is greyed, and pointing at it says why. Right-click a line (or press **Shift+F10**) for **Open**,
**Open in new tab**, **Open to the side** and **Open below**, then **Undo this change** and **Copy as
Markdown**.

Click anywhere else on a line, or its **▸** at the end, to open it. It shows the date and time, on
which device, and what changed in full, for example **Deadline: Oct 2 → Oct 6** or **+61 words**.
With the table selected, **↑** and **↓** move between lines and **Enter** opens one. Then:

- **Open** opens the item. **Alt**-click it, or choose **Open to the side**, to open it beside
  History. Folders have nothing to open.
- **Copy as Markdown** copies that one line, dated, to paste somewhere else.
- **Undo this change** puts back what the line changed: a task's deadline, time, status or
  project, a routine's pause, a note's title, folder, project, tags or archiving, a project's name,
  colour or status, a folder's name or place. On a completed task it opens the task again, and on a
  routine's check-in it takes that day's check-in off, as unticking it would. The undo is a change
  of its own, so it appears in History as well, and the message that appears has **Undo** to put it
  back again. It is off, with the reason, when the item has been changed again since (on this
  device or another), such as a task opened again or a day unticked, or deleted; for an edit to a
  note's text (text is never recorded); for an old value too long to record whole; and for a
  status change away from done (mark it done again from the task). Creating, linking and deleting
  have no Undo here.
- A deleted item says **Deleted · can't be restored**, and its earlier lines say **Since deleted**.
  The way back is the **Undo** on the message right after you delete a task, a note or a project;
  once that message has gone, so has the item. Archive a note or task instead if you might want it
  back later.

**In a small pane** — under Tasks in a split, say — History shows the last three days, a line and a
bar each with how many changes and tasks done, the totals under them, and **Open ›**. Click a day
to open History on that day in the pane beside it. A very short pane shows only today.

## One item's History

Every note, task, routine and project can show its own record. At the end of a note's **Properties**,
at the foot of a task or routine, and at the foot of a project's **Overview**, a **History** line says
how many changes it had today and what the last one was. **Open History ›** opens that item's History
as a tab beside it; asking again brings the same tab forward. On the phone it opens History on that
item instead. The same is in each one's menu: right-click a note, a task or a routine and choose
**History**, or choose **⋯** → **History** at the top of a project.

The tab lists the item's changes by day, the same way History does, with a few buttons to
narrow it: for a note **Edits**, **Links** and **Linked tasks** (links made to it, from other notes or
tasks, are part of its record); for a task **Status**, **Dates** and **Subtasks**; for a routine
**Check-ins** and **Changes**. A line about another item, like a task linked to the note, has
**Open**. **Copy** copies what the tab shows. **Open in History ›** opens History on the item,
30 days at a time, where you can step back further and use every filter; the item's name is a chip
there, and its **×** shows everything again.

A project's record is History itself, kept to the project: its line, **⋯** → **History** and the
**Activity** widget's **All activity ›** open History with the project's chip in place, on the last
7 days, and its line counts its tasks' and notes' changes too. The chip's **×** shows everything
again. (Projects had an **Activity** tab until this version; it is gone, and a project that was
left on it opens on **Overview**.) Folders have no History of their own: tick **Folder** under
**Type** in History.

## Finding a change

The header narrows the list:

- **Search** keeps the lines whose item has those words in its name.
- **Filter** opens **Type**, **Action**, **Project or area** and, when the period has changes made
  on the phone, **Source**, each with a tick per kind and a count beside it. **Type** tells
  **Event** from **Task**.
  Tick more than one to see any of them. The count beside each tick is how many lines ticking it
  would show, given your other ticks.
- **Action** groups what happened: **Created**, **Edited** (a note or description written in),
  **Changed** (a name, date, status or place), **Done** (a task completed or a routine kept),
  **Linked**, **Archived** and **Deleted**.
- **Project or area** keeps a project's whole record: its own changes, its
  tasks' and notes', and those of tasks moved out of it since. A task moved from one project to
  another counts under both. **No project or area** keeps the changes that belong to none.
- **Source** is **Desktop** or **Phone**: where the change was made.
- **Clear all**, at the foot of **Filter**, shows everything again.

What you have ticked shows as chips under the header, such as **Type: Note**. A chip's **×**
removes it, and **Clear** removes them all. History opened on one item or one project has a chip for
it too.

**Copy as Markdown**, under **⋯** at the end of the header, copies everything the list is showing,
under your filters, for the whole period.

If a period holds more changes than History can show at once, it says so and leaves out the oldest;
pick a shorter period to see them.

## How long it is kept

**Keep history for**, under **⋯** at the end of History's header, sets how long it is kept: 30 days, 90 days (the default), 6 months,
1 year or **Keep forever**. It is one setting for all your devices. Shortening it removes older
entries everywhere straight away. Removed entries are gone for good.

## What Review used to show

History used to be called **Review**, and opened on a week page; that page is gone. Its **Slipped**
and **Unscheduled** lists are now **When** chips in [Tasks](tasks.md#when).

The numbers Review used to show across its top are a line under the title of the screens they
belong to: **This week · 12 done · 2 slipped · 9 added** under **Tasks**, **This week · 81% kept ·
22 of 27** under **Routines**, and **This week · 5 notes edited · 2 new · journal 4/6** under
**Notes** on the phone (the journal counts the days of the week so far).

</div>
