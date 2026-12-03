<div v-pre>

# Capturing tasks

There are several ways to add a task. Most of them understand the same shorthand; the table at
the end of *Where to capture* says which parts each one reads.

## Where to capture

- **Quick capture**: press `N` anywhere outside a text field, or `Ctrl+Shift+N` anywhere. With
  **Settings → Desk → Capture from any app** on, `Ctrl+Shift+Space` opens it from any other app too,
  bringing Hollow forward. A
  small dialog takes one line: type the task, with a day, `+project` or `#tag` in it if you
  like (*Call mum friday +Home*), and press **Enter**. Everything else is under **Options**: a **Plan** date, a project or
  area, and a task template. **Options** is shut to begin with; it opens by itself when Quick
  capture was opened for a day or a project, and while shut it names what is set inside it
  (**Options · Project**). As you type, the words it reads
  as shorthand are tinted, and a **Will save:** line under the title lists the task's name and
  what each one set, such as *plan Fri 3:00 PM*, *due Mon* or *+House*. A word it can't read stays plain and
  stays in the name. Switch it from
  **Task** to **Note** to capture a note instead: a title and its text, with the project or area
  and the folder under **Options**. Switch it to **Journal** to add a line to today's journal page
  without opening it: one box, no options; **Enter** adds it at the end of the page (starting
  today's page from your journal template if there is none), **Shift+Enter** starts a new line.
  If the page is open, the line appears on it straight away. Quick capture opens on the kind you
  used last. **Project or area** lists your active projects
  and areas under their own headings. A note given one is filed in that project's or area's folder,
  so it doesn't ask for a folder. (On a project page, `N` goes to the project's own input.)

  Capturing never takes you anywhere: whatever you were looking at stays in front. When you save,
  a message says **Added:** and the task's name, **Saved:** and the note's name, or **Added to today's journal**,
  with **Undo** (or press `Ctrl+Z` straight after). **Undo** deletes the task or the note,
  or takes the line back off today's page. If you have written on the page after
  it, the line stays, and the message says so with **Open**. To capture several things in a row,
  click **Save and add another** (or press `Ctrl+Enter`): it saves, and the dialog stays open and
  empty for the next one, keeping the date or project it was opened with.

  Closed without saving (`Esc`, **Cancel** or **×**), Quick capture keeps what you typed until you
  close Hollow. The next time you open it, it starts from there, with the line selected: type to
  replace it, or press `Backspace` then `Esc` to let it go. Opened from somewhere with its own
  title or a different kind (the palette's **New note**, say), it starts empty and keeps your
  draft for later; opened for a day or a project, it uses that day or project.
- **Tasks**: the input at the top of the list. Its hint reads *Add a task — try "Call mum friday
  +Home"*; hover it for the whole shorthand. Groups have no add row of their own; type a day,
  `+project` or `^milestone` to say where the task goes. The list scrolls to each task
  you add. One the view you're on wouldn't list, such as a task with no date added on **Today**,
  waits under **Just added** at the top until you switch views.
- **A project's Tasks tab**, or the input under **Next tasks** on its Overview: the same input,
  already inside the project — no `+project` needed. Press `N` on a project page to jump to it.
- **Schedule**: click an hour, or drag down the hours for a longer block; click empty
  space in a day (or its **+**) in Day, Week or Month; the **+** beside a day in Agenda. Each opens
  a **New event** box first: click **Task** at its top for a **New task** box with the same date,
  time and title, plus duration and project. A task added on a day is planned for that day; on
  an hour, planned for that time. A day you type in the title is the plan instead, and *by fri* or
  *due mon* gives it a deadline. With Schedule filtered to a project, the task goes into that project.
- **Command palette**: **New task** opens Quick capture, with whatever you typed as the title;
  **Add task for today** opens it with today as the plan date.

| Shorthand | Tasks, project pages | Schedule | Quick capture |
|---|---|---|---|
| `+project`, `#tag`, a day, `by` / `due` a day | yes | yes | yes |
| `!1`–`!3` | yes | yes | yes |
| `>parent`, `^milestone` | yes | no | no |

A token a place does not read stays in the title as typed.

## The shorthand

Type the title, then any of these tokens anywhere in the line:

| Token | Meaning | Examples |
|---|---|---|
| `+project` | Put the task in a project or an area | `+thesis`, `+Home renovation`, `+Health` |
| `#tag` | Tag the task; type as many as you like | `#health`, `#people/Sam` |
| `@date` | **Plan** the task for a day, and a time if you add one | `@tomorrow`, `@fri`, `@2026-10-03`, `@10/3`, `@next tue`, `@in 3 days`, `@fri 3pm`, `@tomorrow at 9:30am`, `@3pm` |
| `by` or `due` and a day | Set the **deadline**, and a time if you add one | `by fri`, `due mon 5pm`, `by @10/3`, `due:fri` |
| `>parent` | Make it a subtask of a task in the list | `>Draft chapter 2` |
| `^milestone` | Put it in one of the project's milestones | `^beta3` for "Beta.3" |
| `!1` – `!3` | Set its priority to P1, P2 or P3 | `!1 Ship it`, `Call mom !2 soon` |

**A day or time at the end, without `@`.** Type it the way you'd say it, *Call dentist tuesday 3pm*,
and the words at the end plan the task as `@` would: it is called *Call dentist* and planned for
Tuesday at 3 PM, with no deadline. Put **by** or **due** before the day, *Pay rent by friday*, and
it is the deadline instead. A line can have both: *Draft report fri due mon* is planned for Friday
and due Monday. The words read are underlined as you type, and the line under the field says what
will be saved (*plan Fri · due Mon*). To keep them as part of the title instead, tap **Keep "…" as
words**. Only the end of the line counts, so *Read Friday's notes* stays as it is. Short forms such
as *sat* or *wed*, and dates such as *10/3*, need the `@` or a **by** / **due** in front.

Rules that keep this safe:

- A token that does not match anything is **left in the title exactly as typed**. A typo never
  deletes part of what you wrote.
- Each kind of token counts once per line: one project, one plan day and one deadline. A second
  `+`, or a second day of the same kind, stays in the title. Tags are the
  exception: every `#tag` counts, and a tag nobody uses yet is created as you type it.
- `+` and `#` only count at the start of a word, so "C++" and "bug#12" stay in the title. A bare
  number such as `#42` stays in the title too.
- Project and parent names match the longest name that starts at the token, so multi-word names
  work without quotes. Failing that, the first name that starts with the word you typed wins.
- `>parent` looks at the task you have selected first, then the rest of the list you are in.
- A day you type wins over the day of the place you are adding in. A **by** / **due** day
  leaves the task planned there, with that deadline.
- After `@` you can write the day in words:
  - `@in 3 days`, `@in 2 weeks`, `@in a week`, `@in 1 month`;
  - `@next tue` (the Tuesday of next week, by your **Start of week** setting), `@next week`
    (the first day of next week), `@next month` (its 1st);
  - `@end of week`, `@end of month`.
  A time can follow the day, with or without "at": `@fri 3pm`, `@fri at 3:30pm`,
  `@tomorrow 15:00`, `@next tue 9 am`, `@mon noon`. A time on its own, such as `@3pm`, means
  today. A bare number is not a time, so in `@fri 3 chapters` the "3 chapters" stays in the
  title. The words after the date and time stay in the title as usual.
- `^milestone` matches the start of a milestone's name, ignoring capitals, spaces and
  punctuation, and picks the earliest-dated match. It needs a project: the one you are in, or a
  `+project` in the same line.
- `!1`, `!2` and `!3` must stand alone — `!12` or `!1!` stay in the title.

## Date vocabulary

Accepted after `@`, **by** or **due**, and in the command palette when you type a date to jump
to a day:

- `today`, `tomorrow`, `yesterday`
- Weekday names and their three-letter forms: `monday` … `sunday`, `mon` … `sun`. A weekday
  means its **next** occurrence after today; on a Friday, `@fri` is next Friday. Say `@today` for
  today. (The command palette does not take weekday names.)
- A month name and a day, with or without a year: `jan 20`, `january 20th`, `dec 1, 2027`. Without a
  year it means the next time that date comes round. (The command palette does not take month names.)
- `YYYY-MM-DD`, or a date with slashes, with or without a year: `10/3`, `10/3/26`, `10/3/2026`.
  A slashed date is read in the order of your **Date format** setting (Settings → Tasks & dates): month
  first reads `10/3` as 3 October, day first reads it as 10 March. A date that only makes sense
  one way round, such as `25/12`, is read that way under either setting.
- After `@`, a slashed date without a year means the next time that date comes round: with month
  first, `@1/5` typed in September is next January. In the command palette it means this year, so
  you can jump back to a past day.

## Plan versus Deadline

A day you type sets the **Plan**: the day you intend to work on it, which is what **Today**,
**To plan**, Schedule and Home go by. *Call dentist friday* shows under Friday with ◇ and has no
deadline. A day after **by** or **due** sets the **Deadline**: the day it is due, shown as **due Fri**
on Tasks.
*Pay rent by fri* is due Friday. Type both to set both. In Quick capture, a day you type wins
over the **Plan** field under **Options**; on the phone, **Deadline** under **Options** sets a
deadline too.

A task you type with no day is **planned for the day you are looking at**: on **Home**,
**Tasks · Today** or a day of the journal or of Schedule it gets that day as its plan date (Quick
capture opens with it under **Options**); on **All**, **To plan**, **Unscheduled**, **Slipped**, a
project, or the sidebar's **Quick capture** it has no day. A **by** / **due** day keeps that plan
and adds the deadline. The deadline is only ever what you type after **by** or **due**, or pick.
A done task shows on the day you finished it. Late is
judged against the deadline, so a task with only a plan date in the past is never Late; it simply
appears under Today until you move it.

## Subtasks

There are two kinds:

- **Checklist subtasks** live inside a task. Add them in the task's detail with **＋ Add a
  subtask…**. Rows show a count such as `2/5`; tick them off in the task's detail. Each one can be promoted to a full task.
- **Child tasks** are full tasks with a parent: `>parent` at capture, or a promoted checklist
  item. They are listed under **Subtasks** in the parent's detail. Completing the parent does not
  complete them.

</div>
