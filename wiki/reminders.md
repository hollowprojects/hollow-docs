<div v-pre>

# Reminders

Hollow can remind you of a routine, a task or an event at its time: a notification from Windows, or
from your phone. A routine reminds on the days it is due, until you keep it; a task on its day, until it
is done; an event on each of its days.

## A reminder to write your journal

Turn on **Journal reminder** in **Settings → Notifications → Reminders**, pick a time (an evening time
works well) and the days. On those days Hollow shows **Journal · Write today's page** at that time,
unless you've already started today's page. Click it to open the page.

## Turn on a routine's reminder

1. Open the routine: click its name in **Tasks → Routines**, or open its tab.
2. In **Edit**, give it a time in **At** (for example 18:00) if it has none.
3. Under **Remind me**, pick **At the time**, or **5**, **15**, **30** or **60 min before**.

That's all. On each day the routine is due, Hollow shows a notification at that moment, such as
**Evening walk · In 15 min · 18:00**. Click the notification to open the routine.

On your computer, the line at the foot of the sidebar says it too (**Reminder: Evening walk**), with
**Open**, and keeps it in **Recent**. So a reminder you missed, or one Windows hid, can still be
found there. It doesn't count as something you did: `Ctrl+Z` still undoes your last change.

- A routine you have already kept that day, skipped, or paused doesn't remind you.
- Change the routine's **At** and its reminder moves with it.
- **Remind me** is greyed out until the routine has an **At** time.
- In the **Week grid**, a routine that reminds you says **reminds** after its time.
- You can also set **Remind me** in the short editor that opens under a routine's row.
- Or right-click the routine (press and hold on a phone) in **Tasks → Routines** or in the
  **Routines** widget on **Home** and choose **Remind me**, then a time. It is greyed out, with **Set an
  At time first** under it, until the routine has an **At** time.

## Remind me to…

The quickest reminder: open the command palette (`Ctrl+K`), choose **Remind me…**, and finish the
line, for example *Remind me to call Mum friday 6pm*. Press **Enter**. It makes a task called **Call
Mum**, planned for Friday at 6:00 PM, that reminds you then. It has no deadline. With a day and no
time (*Remind me to water the plants saturday*) it reminds you the morning of that day. Any Quick
capture line that starts with **Remind me** works the same way, and the line under it says
**reminds Fri 6:00 PM** before you save. Changed your mind? Click **Undo** on the line that says
**Reminder set**, or press `Ctrl+Z` straight after, and the reminder is gone.

Reminders on a computer come while Hollow is running. With **Keep Hollow running in the tray**
off, the first reminder that goes off in a session says **Hollow was open, so this came**, with
**Keep it running** to turn the tray on, so reminders still come after you close the window.

## Turn on a task's reminder

1. Open the task: its tab, or the short editor under its row.
2. Give it a date, and a time if you want one: the time after **at** beside **Plan** (when you mean to
   do it), or the time after **by** beside **Deadline**.
3. Under **Remind**, pick **At its time**, **5 min**, **15 min** or **1 hour before**, or **The morning of**.
   The line at the foot of the sidebar says what you set, with **Undo**.

Or right-click the task's row in **Tasks** and choose **Remind**, then the same choices. It is there
once the task has a date.

A task with a planned time reminds of that; otherwise of its due time. **The morning of** reminds on
its day at the time set in Settings (09:00 unless you change it), and works for a task with only a date.

- **Default** follows the setting **Tasks with a time remind at their time** (below): on, a task with
  a time reminds at its time unless you set it otherwise; off, it doesn't remind. It is on for a new
  install on a computer.
- **Off** never reminds, whatever the setting.
- The before-its-time choices are greyed out until the task has a time; **Remind** is greyed out until
  it has a date.
- A task marked done, archived, or in the Backlog doesn't remind you.
- In the task list, a task set to remind says **reminds** after its name.

## Events

An event reminds you **15 min before** it starts, or **the morning of** an all-day one, as a calendar
does. You don't have to set anything.

- To change one, open the event and pick under **Remind**: **Off**, **At its time**, **5 min**, **15 min**
  or **1 hour before**, or **The morning of**. **Default** goes back to the usual.
- A repeating event reminds on each of its days.
- An all-day event can only remind the morning of.
- Events from a calendar you added (**Settings → Calendars**) don't remind unless you turn on
  **Calendars you added remind** below. They have no **Remind** of their own.

## On the phone

The phone reminds you too, even with Hollow closed: it hands the next week's reminders to the phone
whenever you open Hollow or change something, and the phone shows them on time.

- The first time there is something to remind you of, the phone asks whether Hollow may send
  notifications. Choose **Allow**. If you said no, turn them on for Hollow in the phone's own Settings.
- In a routine's sheet, set **At**, then **Remind me**. In a task's or an event's sheet, use **Remind**,
  as on the computer.
- Tap a reminder to open its routine or task. An event's opens **Home** on its day.
- Calendars you added are the computer's only, so the phone never reminds of them.
- Each device reminds you on its own, with its own settings. Tick something on one, and the other
  stops reminding once the change has synced to it.
- A reminder set on another device comes on the phone once Hollow has been opened there since.

## Settings

**Settings → Notifications → Reminders** holds the switches for this device (on the phone, without
the tray):

- **Reminders on this computer**: turn them all off here, and each routine keeps its setting for
  when you turn them back on.
- **Keep Hollow running in the tray when its window is closed**: reminders only come while Hollow is
  running. With this on, closing the window keeps Hollow running, with its icon by the clock.
  Click the icon, or open Hollow again, to bring the window back; right-click it and choose **Quit
  Hollow** to close it for good. With it off, closing the window quits Hollow, as before.
- **Quiet hours**: no reminders between two times, such as 22:00 to 07:00. Anything due then still
  shows in Hollow as usual.
- **Tasks with a time remind at their time**: for tasks whose **Remind** is **Default**.
- **Events remind by default**: on to start. Off, only an event you set to remind does.
- **Calendars you added remind** (the computer only): their events remind by that default.
- **Morning reminders at**: when **The morning of** reminds, for a task or an event.
- **Journal reminder**: a reminder to write today's journal page. Turn it on, then pick the time in
  **Journal reminder at** (it starts at 21:00) and the days it comes on. It doesn't come on a day
  you've already started your page. Click it to open today's page.
- **Send a test reminder** shows one now, so you can check that Windows lets them through.

## If no reminder appears

- Check that **Reminders on this computer** is on, and that the routine has an **At** time and
  **Remind me** set, or the task has a date (and a time) and **Remind** set.
- Windows' **Focus assist** (or **Do not disturb**) hides notifications; turn it off, or let
  Hollow's through, in Windows' **Settings → System → Notifications**. A reminder Windows hid is
  still in **Recent**, at the foot of the sidebar.
- Hollow has to be running: keep its window open, or turn on the tray setting above.
- A reminder missed while the computer was asleep shows when it wakes, if that is within half an
  hour; later than that it is dropped.

## Not yet

- Notifications on Windows have no **Done** or **Snooze** buttons yet: click one to open the routine
  or task, then tick it there.
- On the phone, a notification has no **Done** button either: tap it, then tick the item.

</div>
