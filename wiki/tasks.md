<div v-pre>

# Tasks

## Start here

Tasks is every task you have, in one list. Each task can have a day you mean to do it and a day
it's due, and the chips at the top pick which ones you see.

### The three things most people do here

1. **Add a task.** Type in **Add a task** at the top of the list and press `Enter`. A day at the
   end of the title plans it: *Call mum friday* is planned for Friday (*by friday* would make
   Friday its deadline instead). From anywhere else, press `N` for Quick capture.
2. **Give it a day.** Click the date on its line (or the blank space where the date would be), or
   right-click the task and choose **Plan…**, then **Tomorrow**, **Next week** or **Pick a date…**.
   The message that follows has **Undo**.
3. **Finish it.** Click the box at the start of its line. It stays where it was, crossed out, with
   **Done** and **Undo** at the end of the line until you tick another task or leave the list;
   **Undo** opens it again.

### The words it uses

- **Plan**: the day you mean to work on it. Move it whenever you like.
- **Deadline**: the day it's due. It never moves on its own.
- **Late**: its deadline has passed.
- **Today**: what's overdue first, then what's due or planned for today.
- **To plan**: a day from today to the end of this week, but no time yet. It's the list to plan
  your week from, beside Schedule.
- **Unscheduled**: what's overdue, then work with no day yet.
- **Slipped**: what slipped this week: still late, or its deadline pushed back.
- **Carried**: planned for a day that has passed, with no deadline. It waits at the top of
  **To plan**.

## Reference

## Tasks: what the fields mean

- **Title**, optional **project** and **milestone**, optional **parent task**.
- **Plan** is when you mean to work on it, and **Plan…** always sets it. A task with only a plan
  date shows on that day in Schedule with a dashed outline. A drop on an hour in Schedule gives it a
  **planned time** too, which shows beside the plan date on the task's row and in its detail. The
  **Plan…** menu also offers **Next week** with no day; a task planned that way reads **Week of …**,
  sits under **Next 7 days** or **Later**, and is still listed by the **Unscheduled** chip until it has a day.
- **Deadline** is when it is due. It never moves on its own, and only a control named **Deadline**
  sets it. Plan a task for a day after its deadline (say **Tomorrow** on a task due today) and the
  message says **Still due today** with **Move the deadline too**, which moves the deadline to that
  day as well; the plan's own message keeps its **Undo**, and `Ctrl+Z` still takes the plan back. Each date has its own time beside it: **Plan**'s
  **at** (when you mean to do it, which is also when it reminds you; on the Plan day, today when it has
  none) and **Deadline**'s **by** (leave it empty for all day; it shows once the task has a deadline). Once
  either has a time, **Length** says how long it takes. The time shows next to the deadline
  on task rows, in your chosen 12-hour or 24-hour format (Settings).
- **Typing a time.** Every time field (a task's **at** and **by** times, an event's start and end,
  a routine's **At**, an event template's **Starts at**, and the times in **Settings →
  Notifications**) shows times in your format and takes them as you'd write them: *930p*, *9:30
  pm*, *21:30* or *noon*. A number on its own is on the 24-hour clock (*9* is 9:00 AM). It saves
  when you leave the field or press `Enter`, never halfway through typing. For a list of half
  hours, click in the field, click its **▾**, or press `↓`; `↑` and `↓` move through it, `Enter` or
  a click picks a time, and `Esc` closes it. If what you typed isn't a time, the field goes back to
  what it was.
- **Status** runs Backlog → Todo → Doing → Blocked → Done. Change it with the status chip on a
  row, or group Tasks by **Status** and drag the task. A Backlog task is parked: it sits under
  Unscheduled whatever dates it has, and giving it a date promotes it to Todo.
- **Priority** is None, P1, P2 or P3.
- **Late** means the deadline has passed. Planning a late task for a new day doesn't change
  that: it stays late, reading **due Oct 14 · late**, on Home, in the journal's margin and in Tasks,
  until you move its deadline or finish it. When you drop a late task on Schedule, the message
  after the drop offers **Move the deadline too**, which moves the deadline to the day you dropped it on.

## Tasks

A grouped list of your open tasks. The header has the title, then **Search**, **Display ▾** and
**＋ New task** on the right. Under them come two rows:

- the **tabs** — **Tasks**, **Events** and **Routines** (see [Tabs](#tabs));
- on the **Tasks** tab, the **When** switch — **All**, **Today**, **To plan**, **Unscheduled** and
  **Slipped**, each with how many tasks it lists (see [When](#when)) — then **Filter ▾** (see
  [Filters](#filters)) and **Views ▾**, your saved views (see [Saved views](#saved-views)), at the
  end of the row.

While a filter is set, a line of chips under the **When** row shows each one, with a **✕** to take
it off, and **Clear**.

**＋ New task** puts the cursor in the **Add a task** box at the top of the list. Its **Template**
chip (shown once you have a task template) makes the task from a template at once, named by what
you typed. Choose the
grouping in **Display ▾ → Group by**: **Date**, **Project or area**, **Status**, **Tag** or **None**
(one flat list, with done tasks folded at the end).

**One list, the details you choose.** Each task is one line: its box and its title, and at the right
the details you turn on in **Display ▾ → Show**: **When**, **Project or area**, **Priority**, **Tags** and
**Status**, each in a column of its own width so the lines line up. **Steps** puts the task's
subtasks under its line, indented. A detail a task doesn't have is left blank, so the columns still
line up. A task you're **Doing** or that's **Blocked** says so beside its title, even with **Status**
off (with **Status** on, it says it in that column instead). Tasks and each project's or area's Tasks
tab keep their own choice on this device; a saved view doesn't change it. On a computer they start with
**When** and **Project or area** only; turn on the rest in **Show**. (If you used the old **Detailed** view,
they start with every detail but Steps; if you used **Simple**, with Steps alone.)

- Click the box to tick a task (click it again to un-tick it); click a subtask to tick just that
  one. The **When** row says how many are left to tick, after its chips. A task you tick stays where it was, crossed
  out, with **Done** and **Undo** at the end of its line, until you tick another task, move one, or
  leave the list; **Undo** (or its box again) opens the task again. For a task that repeats, Undo
  also takes back the next copy the tick made, as long as you haven't changed that copy yet;
  un-ticking it later does the same.
  - Click the rest of a line to open the task **in place**, under its line: its title, then its
    fields as rows, the same as in its detail but a little shorter, then its notes, subtasks
    (**＋ Add a subtask…**) and tags, each changed right there. **Plan**, **Deadline** and
    **Project or area** are always rows; one with nothing set reads **Empty**, and a click on a
    date opens the date picker. **Priority**, **Status** and **Remind** are rows once they are set;
    until then they wait under **＋ Add a property** (a done task has no Status or Remind here).
    **Open in a tab ↗** shows the full detail; **Done**, `Esc` or another click on the line folds
    it. One task is open at a time.
  - To have a click open the task's detail beside Tasks instead, set **Display ▾ → Click a task**
    to **Open in a tab**. The choice is for this device and every task list on it, and the
    **Events** and **Routines** tabs follow it too: their **Display ▾** has the same choice, as
    **Click an event** and **Click a routine**, and changing it in any of the three changes it in all.
  - A task with more to it than its title — a date, notes, a project, tags, a priority, a repeat —
    has a small **↗** at the end of its line. Click it to open the task's detail beside Tasks. It
    doesn't tick the task. **Ctrl+click** a line (or its **↗**) opens its detail in a new tab,
    **Alt+click** to the side, and the right-click menu has both.
  - **↑** / **↓** move the selection; **Space** or **Enter** ticks the selected line;
    **Shift+Enter** opens its detail. Inside a task opened in place, keys type into its fields.
  - Click a group's heading to fold it. In a narrow pane, **Tags** and **Priority** fold away first,
    then **Status**, then **Project**, so **When** always has room for its whole date.
- **When** shows the task's plan date with **◇** and its planned time, such as **◇ Sun 11:30 AM**, or,
  with no plan date, its deadline in words, such as **due Fri**. A task with both shows the plan date
  and then the deadline, **◇ Sun · due Fri**, or **◇ Sun · due** when they are the same day. A missed
  deadline reads **due Oct 14 · late** in red. Point at the date to see it in full. **Sort by →
  When** sorts on the date it shows.
  - The date is a button: point at a line and its date is underlined. Click it to plan the task
    (or, when it shows only a deadline, to change the deadline).
  - A task under **Overdue** or **Slipped** (or the **Overdue** chip) has **Tomorrow** and **Plan…**
    at the end of its line when you point at it or select it: **Tomorrow** plans it for tomorrow,
    with **Undo** in the message, and **Plan…** opens the date menu. The right-click menu has both
    too.

**Only tasks here.** The **Tasks** tab lists tasks, never events. Your events are on the
**Events** tab beside it, and your routines on **Routines**. To see everything on a day together —
tasks, events and routines — open **Schedule** (its **Agenda** and **Day** views) or **Home**.

**Right-click** a task in either view for its menu: **Open detail**, **Open in ▸** (**New tab**,
**To the side** or **Below**), then **Done** (**Not done** on a ticked task), **Status ▸**,
**Plan…** (the day you mean to do it), **Deadline…** (when it is due), **Remind ▸** (once it has a date), **Move to project or area ▸** (a project, an area or
**No project or area**; the task leaves its milestone behind), **Priority ▸** (**P1**–**P3** or
**None**), **Milestone ▸** (for a project with milestones), **Save as template…**, **History** and
**Delete…** — and under **Unscheduled** and **Slipped**, **Drop**. **Save as template…** makes a task
template from the task — its title, description, priority, tags, project and steps, with every
step unticked — and the message it shows has **Open** to edit it. (Not on the phone.) A ✓ marks the current choice in each ▸ list.
**Delete…** asks "Delete task “…”?" first, as the task's own trash button does, and the message after it has **Undo**, which brings the task back with its steps, subtasks and linked notes.

### Tabs

The tabs under the title are the kinds of thing Tasks holds:

- **Tasks** — your tasks, narrowed by the **When** chips below. It comes first, and Tasks opens
  here, on **Today**.
- **Events** — your events by day, not tasks (see [The Events tab](routines-and-events.md#the-events-tab)). While it is
  in front the title reads **Events**.
- **Routines** — your routines and this week's days, not tasks (see [Routines](routines-and-events.md#routines)).

Coming back to **Tasks** from another tab puts back the **When** chip you were on.

- **Drag** a tab to move it, or select it and press **Alt+←** / **Alt+→**. Hollow remembers the
  order on this device.
- **Right-click** a tab for **Hide tab** (all but **Tasks**), **Show “Events”** and the other
  hidden tabs, and **Reset tab order**. A hidden tab that something else opens (**Go to Events** in
  the command palette) shows with a **✕** that goes back to **Tasks**.

### When

On the **Tasks** tab, a row of chips picks which tasks the list holds. Each chip shows how many
tasks it lists.

- **All** — every task.
- **Today** — today's work: what's overdue first, then what's due or planned for today (see
  [Today, and a day from Schedule](#today-and-a-day-from-schedule)). A task planned for a day that
  has passed, with no deadline, isn't here: it's **carried**, and waits in **To plan**.
- **To plan** — tasks with a day from today to the end of this week but no time yet: no due time,
  and not planned for a time on Schedule. Carried tasks are here too, at the top: planned for a day
  that has passed, with no deadline. One that was planned for a time says the time was missed, such
  as **◇ Today · 9:00 AM missed**. It's the list to plan your week from: open it beside
  Schedule and drag its tasks onto the hours (see
  [Dragging tasks onto Schedule](#dragging-tasks-onto-schedule)). On the last day of your week it
  runs to the end of **next** week instead, so a Sunday evening has the coming week to plan. Its heading
  says the rule and the last day it covers, such as **No time yet · through Sun, Nov 1**. It was
  called **This week** before.
- **Unscheduled** — what's overdue, then work with no day yet (see [Unscheduled](#unscheduled)).
- **Slipped** — what slipped this week: **Still late** (its due day has passed) and **Moved later**
  (its deadline was pushed back this week), each saying why, such as *moved twice*. A task you
  finish or drop leaves the list.

Under **Unscheduled** and **Slipped**, every task's right-click menu has **Plan…**, which gives it
a plan date from a menu, and **Drop**, which archives it (a line with **Undo** is left where it was).
A late task you plan stays under **Still late** until its deadline moves.
They list filed tasks too, whatever **Include filed tasks** says.

Some lists arrive from elsewhere and have no chip of their own: **Overdue** (when another screen
sends you to your overdue tasks) and a day picked in Schedule, such as **Oct 3**. They show as an
extra lit chip with **✕**; click the **✕** to see every task.

### Filters

**Filter ▾**, on the **When** row, narrows the list. It holds four filters, and every choice applies
as you make it:

- **Project or area** — one project's tasks, one area's, or **Not filed**. Projects and areas are listed
  under their own headings; a picked area shows as **Area: Health**, a project as **Project: …**.
  Picking one lists its tasks even if **Include filed tasks** is turned off. It also has
  **Include filed tasks** (see below).
- **Priority** — any of **P1**, **P2**, **P3** and **No priority**.
- **Tag** — **Any tag**, one of the tags on the tasks your other filters leave (each with how many
  carry it), or **No tag**. One tag lists every task carrying it, a project's too.
- **Status** — any of **Backlog**, **To do**, **Doing** and **Blocked**. To see done tasks, turn on
  **Show done** in **Display ▾**.

While any filter is set, **Filter ▾** shows how many, and a line of chips under the **When** row
shows what each is set to, such as **Project: Errands ✕**: click a chip to take that filter off, or
**Clear** at the end of the line to take them all off. With nothing set, the line isn't there.
Hollow remembers the filters on this device, so every Tasks pane shows the same ones.

**Group by**, in **Display ▾**, picks the grouping: **Date**, **Project or area**, **Status**, **Tag** or
**None**. It works under every **When** chip, and each chip remembers its own: **Today**, **To
plan**, **Unscheduled** and **Slipped** start grouped by **Date**, as they always were.

### Saved views

**Views ▾**, at the end of the **When** row, lists your saved views, each with a **★**. **Save
view…** at the bottom of the menu keeps what you see now under a name: the **When** chip, every
filter, the grouping, the view and the sort. Saving under a name
you already used replaces that view. Click a saved view to put all of it back; the button then shows
its name, such as **★ Errands**. If you change something while on it, a **•** shows beside the name;
right-click the view in the menu for **Save the current view here**. Right-click a saved view for
**Rename…** or **Delete**. A view saved with the **Done** status filter now opens with **Show done**
turned on. Saved views belong to your account, so they
follow you to another computer; you can keep up to 10. A view saved on the old **This week** tab
opens on **To plan**.

### Search and Display

**Search.** Type in **Search** at the top right to keep only the tasks whose title has every word
you type. **Esc** clears it. Search is not kept when you leave. When nothing matches, the list says
so and names the When chip it searched: *No task matches “rent”.* under **All**, *No task in Today
matches “rent”.* under **Today**.

**Display ▾** changes how the list looks:

- **Show** — the details each line carries: **When**, **Project or area**, **Priority**, **Tags**,
  **Status** and **Steps** (see above). On a computer only **When** and **Project or area** are on at
  first.
- **Group by** — how the list is grouped (see [Filters](#filters)).
- **Sort by** — **Default** keeps each group's own order (by day and time, or A–Z), **When** is the
  date the line shows and then its time, with undated tasks last, **Priority** puts **P1** first,
  then **P2** and **P3**, and tasks with no priority last, and **Title** is A–Z. It works inside
  each group and with the filters: pick a tag and **Priority** to see that tag's most important
  tasks first.
- **Show done** — on at first. Turn it off to leave out the **Done** group (and done tasks in
  every view), unless **Status** asks for **Done**.
- **Show week numbers** — the week's line (*This week · 12 done · 2 slipped · 9 added*) under the
  rows. Off at first.

Hollow remembers each choice on this device.

**In a narrow pane** (Tasks beside another pane at a half split), the header folds so it stays
short: **Search** becomes a **⌕** button that opens the box, and the lines drop the details that no
longer fit, keeping **When**. **Filter ▾** and the chips of the filters you set are the same as in a
wide pane.

**Include filed tasks.** Tasks lists every task at first, one filed under a project or an area too, so
**Tasks · Today** shows the same tasks as **Home**'s **Today's tasks**. Turn off **Include filed tasks**
under **Filter ▾ → Project or area** to list only the tasks outside any project or area; it then counts
as a filter and shows as a **Without filed tasks** chip under the **When** row. Hollow remembers your choice
on this device (the phone's Tasks screen has a **Filed tasks** chip for the same thing), and a device
where you had already turned it off keeps it off. A saved view keeps the choice it was saved with.
While it is off:

- **Group by** has no **Project or area**; if you had picked it, the list groups by **Date** until you turn
  project tasks back on.
- A task you add with `+project` stays in the list until you leave, and a message names the project
  it went to. **Open** goes to the project.
- A task you open from elsewhere (a note, Schedule) is listed even if it belongs to a project.

A project's own **Tasks** tab always lists all of its tasks, and Schedule shows every project.

Date groups, top to bottom: **Overdue**, **Today**, **Carried**, **Next 7 days**, **Later**, **Unscheduled**,
**Paused projects** (collapsed) and **Done** (the last two weeks, collapsed). A task sits on the
same day here as it does in Schedule: its deadline, or its plan date if it has no deadline. A
task whose plan date has passed without being done, and that has no deadline, is in **Carried**,
oldest first, until you finish it, give it another day or unschedule it. **Paused projects** holds
the tasks of paused projects whose deadlines are paused too: they keep their dates, but they are
not due, so they stay out of Overdue and Today.

- The **header input** captures a task with the shorthand described in
  [Capturing tasks](capturing-tasks.md). As you type, the end of the input previews what the
  shorthand will set — `plan Fri · due Mon · ◆ Beta.3 · P1`. Its hint reads *Add a task — try
  "Call mum friday +Home"*; hover the input for the whole shorthand. A day you type plans the task
  (*Call dentist friday*); **by** or **due** before a day makes it the deadline (*Pay rent by fri*).
  It is the one place to add a task here: the groups have no add row of their own. To put a task
  in a group, type its shorthand (`today`, `+project`, `#tag`, `^milestone`), or give it a date
  from its right-click menu afterwards.
- **Check** a task to complete it. A red check marks an overdue task.
- **Deadline…** in a task's right-click menu opens the date menu for the deadline: the next seven
  days, **Time…**, **Pick a date…** and **No date**; **Pick a date…** turns the menu into a month to
  pick any day from. **Plan…** opens the same menu for the plan date, with **Next week** in place of
  **Time…**.
- **Drag a task** from either view to another pane's **Schedule** to plan it there (see
  [Dragging tasks onto Schedule](#dragging-tasks-onto-schedule)). A drag starts once you move the
  mouse, so a click still opens the task. Done tasks don't drag.
- A task dragged in from **Schedule** (in the other pane), or from another group, can be dropped on a group to change what
  that group is about: its status, its project, or its deadline (Today, Next 7 days — tomorrow — or
  Later — two weeks out; **Unscheduled** clears it; **Done** completes it). While you drag, empty
  groups appear so you can drop into them. After a move, a line where the task was says where it
  went, with **Undo**. Overdue and Paused
  projects don't take drops.
- A task's **detail** opens beside Tasks, in a **Task** tab (a detail tab — see
  [Tabs and the split view](tabs-and-split.md#detail-tabs)): click its **↗**, press **Shift+Enter**,
  or set **Display ▾ → Click a task** to **Open in a tab**. If no Task is open yet, the main area splits and the
  Task opens in the other pane. Tasks keeps the focus, so **↑** / **↓** keep walking the tasks and
  an open Task follows the selection. Right-click a task for **Open detail** (the same), or
  **Open in ▸** for **New tab** (`Ctrl+click`), **To the side** (`Alt+click`) and **Below**.
- The detail has the title (once: the tab's header names the kind, and you edit the title right
  under it), then the task's fields as rows: a small icon and the field's name on the left, its value
  on the right. Click a value to change it; a field with nothing set reads **Empty**, and clicking
  **Empty** sets it there. The rows are **Plan**, with its time after **at** (when you mean to do it,
  which is also when it reminds you; not a deadline), **Deadline**, with its time after **by** (only
  once it has a date), **Project or area** (with **Open ›** to go to it), and **Tags**. These four are
  always there. **Status**, **Priority**, **Length**, **Remind**, **Repeat** and **Milestone** show as
  rows once they are set; until then they wait under **＋ Add a property**, at the end of the rows.
  Pick one there and its row opens ready to set, and it stays while the tab is open even if you leave
  it empty. **Status** counts as set once it is anything but **To do**, and a done task has none (tick
  the check to mark a task done); **Length** is offered once the task has a time; **Milestone** only
  for a project with milestones; **Repeat** set to **Custom…** adds an **Every N days** row.
- Under the rows come the description, on the page (**Add a note…** while it is empty), then
  **Subtasks** (a checklist — **＋ Add a subtask…**; each item can be promoted to a full task), whose
  heading counts what is done once there is a step (**Subtasks · 1 of 3**). The tasks promoted from
  its steps are listed under **Sub-tasks in this project**, and the notes it is linked to under
  **Connections**. A task captured beside a note shows a **from note** card for that page.
- The description (**Add a note…** under the rows) writes like a note: `- ` starts a list, `[] ` a
  checklist, `**bold**` turns bold, and selecting words shows the formatting bubble. Text pasted
  from an email or a document keeps its lists and links. It saves when you click away. A
  description written before this, line by line, opens with each line as its own paragraph.
- Click **Plan** or **Deadline** to open the
  date picker right beside it: **Today**, **Tomorrow**, **Next week** (the first day of next week)
  and **No date** across the top, and a month to pick any day from below. The arrow keys move
  through the days, **Enter** picks one, and **Esc** closes it without a change.

### Subtasks with their own subtasks

A subtask can have subtasks of its own, two levels down: "Clean house", then "Kitchen", then
"Sink", "Floor" and "Counters", and under "Counters", "Wipe" and "Oil the wood".

- Type the list as you would anywhere: press **Enter** for the next row, then **Tab** to tuck a row
  under the one above it. **Shift+Tab** brings it back out. **Enter** on a row with subtasks starts
  its first subtask.
- Or click a row's **⠿** for its menu: **Indent** (the same as **Tab**), **Outdent** (**Shift+Tab**),
  **Move up** and **Move down** (**Alt+↑** / **Alt+↓**), **Make it a task** (**↗**) and **Delete**
  (**×**). An action that can't apply to the row is greyed out: the first row has nothing to go
  under, a row can't go more than one level under the row above it, a third-level row can't go
  deeper, and the top and bottom rows can't move further.
  Moving or deleting a row with subtasks takes its subtasks along. Dragging the **⠿** still
  reorders the rows.
- On the phone, tap the **⠿** for the same menu, as a sheet from the bottom.
- A task's subtask count counts the bottom rows. With Sink and Floor ticked, Kitchen's three
  rows count as `2/3`, and Kitchen itself doesn't count.
- Kitchen ticks itself once all its subtasks are ticked. Ticking Kitchen ticks all of them, and
  their own subtasks, and unticking it unticks them. Unticking Wipe unticks Counters and Kitchen.
- In a task opened under its line in **Tasks**, hover a step for **←** and **→**: one level out or
  in, with its own subtasks.

### Folding steps

When **Display ▾ → Show → Steps** is on, a task's steps are listed under its line. Click the small
**▾** after the task's name to fold them away; folded, it says how many are done (**▸ 2 of 5**).
Click it again, or select the line and press **→**, to unfold (**←** folds). A step with steps of
its own has a **▾** too, which folds just those. **Display ▾ → Steps → Fold all** and **Unfold
all** fold or open every task at once. Hollow remembers what you folded on this device.
- **Promote to full task** (**↗**) on Kitchen makes a task called Kitchen whose subtasks are Sink,
  Floor and Counters.
- A routine's steps are a plain list and can't be nested: their **⠿** menu has no **Indent** or
  **Outdent**.

### Dragging tasks onto Schedule

Plan your day or week by dragging tasks onto **Schedule** from another pane — from any Tasks list
(any **When** chip, a saved view, a project's Tasks tab) or a project's **Next
up**. Open Tasks on **To plan** or **Unscheduled** beside Schedule and drag from one to the other.

- As soon as you start dragging a task, Schedule outlines the places it can go, even before the
  mouse reaches it. A label by the pointer says what the drop will do.
- **Drop on an hour or half hour** (Day, 3 days or Week, with hours on) to plan the task for that
  time: it gets that day as its plan date and a planned start at **:00** or **:30**, and shows as a
  dashed block. A task with no length of its own takes **30 minutes**; one with a length keeps it.
  Its **deadline is left alone** — planning a time isn't a deadline, so the task doesn't turn late
  when the block starts. Dropped on a day after its deadline, it keeps the deadline: the message after
  the drop says **Still due …** (**· late** once it is) and offers **Move the deadline too**.
- **Drop on a day** — the all-day row, a **Month** day or an **Agenda** day — to set only the plan
  date, with no time.
- A planned task due on another day shows its block on the planned day and a ◦ on its due day.
- **Undo** in the message after a drop puts the task back as it was. Drag a planned block to move
  it to another time (its length stays), drag its bottom edge to change its length, or drop it on
  the all-day row to keep the day but drop the time.

### Unscheduled

The **Unscheduled** tab in the Tasks header narrows Tasks to
work that has no day yet. With it on, Tasks shows two groups:

- **Overdue** — late tasks. **park all →** sends everything
  overdue back to Unscheduled as Backlog.
- **Unscheduled** — tasks with no day yet (parked, unscheduled, or planned only for a week or
  a month). A task added at the top with no day typed
  lands here.

Each task's right-click menu has **Plan…** and **Drop**, and each group has **plan all →**, which gives every task in it
the same plan date (one **Undo** puts them all back). Project tasks are listed here too.

Blocked tasks are left out until they unblock; a line at the foot says how many. Unscheduled
starts grouped by date; pick another **Display ▾ → Group by** to see the same tasks by project, status or tag.
Click **All** to see every task.

Open Unscheduled beside Schedule with Schedule's **Plan ▾ → Unscheduled**, or from the palette with
**Unscheduled to the side** / **Unscheduled below**. **Plan ▾ → To plan** opens Tasks on
**To plan** beside it the same way. When Tasks is already showing in the other pane, either one
switches its **When** chip instead of opening another tab.

### Today, and a day from Schedule

The **Today** chip narrows Tasks to today's work: **Overdue**, then **Today** (tasks due today and
tasks planned for today). A task whose deadline has passed stays here, under **Overdue**, until you
finish it or move it. A task planned for a day that has passed, with no deadline, is **carried**: it
leaves Today and waits in **To plan** until you finish it, give it another day or unschedule it.
Home's **Today's tasks** says how many with **3 carried · Plan**, which opens **To plan**. Schedule
still draws a carried task on today. The pane's tab reads **Tasks · Today** while it is on. Click **All** to see every task.

With Schedule and Tasks open side by side, clicking a day's heading in Schedule narrows Tasks to
that day. Schedule stays on the view it was on; to see just that day, pick **Day**. Tasks shows an extra chip with the date, such as **Oct 3 ✕**, beside the **When**
chips; click its **✕** to see every task again. The day is not kept when you close the window, or in a saved layout.

**Today** and a day from Schedule list tasks only. Your routines for the day are on **Home**'s
**Routines** card and in the **Routines** tab; tick them there.

A Tasks tab kept from an earlier version, or saved in a layout, may be on overdue tasks only. Tasks shows an **Overdue ×** chip; click it to see every task again.
The tab reads **Tasks · Overdue** while it is on.

## Where Tasks opens

**Tasks** opens on its **Today** chip when you open it from the sidebar, the command palette or a
new tab; a Tasks tab you already have open stays where it was, and a link to a task opens the list
with that task (on **All** if **Today** doesn't list it).

Tasks used to have an **Overview** tab, a page of counts. Its cards are on **Home** now: **Due this
week**, **Slipped**, **By project or area**, **Completed this week**, **Waiting / blocked** and **Next tasks**
are in Home's **Add widget** (see [Edit home](home.md#edit-home)), and Home's **Today's tasks**
and **Routines** list what its two counts counted. A tab that was on Overview opens on **Today**.

</div>
