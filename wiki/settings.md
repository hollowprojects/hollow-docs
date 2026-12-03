<div v-pre>

# Settings

Open with the **Settings** icon (the gear) at the foot of the sidebar, `Ctrl+,`, or **Account &
settings** in the account menu. On the phone, **Settings** is a row at the foot of the left drawer.
The groups are listed down the left, each with a line saying what is in it. On a phone, or in a
narrow window, they run across the top instead, on two rows if they need them. `Esc` closes the window.

Most settings follow your account to your other devices. The line beside the title says so, and the
few that stay on the device you set them on carry a small **THIS DEVICE** mark. If you are not
signed in, the line reads *Stored on this device* and nothing is marked, because everything is.

Choices with only a few options are shown side by side with their real values, so you can see what
you are picking: a date as it will be written, a font size in pixels. Anything you switch on or off
is a switch on its own row, with a line under its name saying what it does.

To go straight to one setting, type its name in the command palette (`Ctrl+K`): *when collapsed* finds
**Settings › Desk › When collapsed**, which opens Settings on that group, scrolled to the setting. Where a
setting has more to it than one line says, the line ends in **More ›**, which closes Settings and opens
this page at that group.

## Appearance

A preview at the top shows a day's title, a line of text, two tasks and two chips in the colours
you have chosen. It changes as you change the settings below it.

- **Theme**: seven palettes — Hollow, Ink, Cream · Teal, Paper · Violet, Sage, Carbon and High
  contrast. (Slate · Amber was retired: if you used it, the app shows Ink with the Amber accent,
  which is how it looked in light mode.) Carbon's dark mode is pure black, which suits OLED screens. High
  contrast pushes text and edges as far apart as they go.
- **Accent**: recolours links, selection and task chips without changing the rest of the
  palette. The first swatch, set apart by a short rule, puts back the theme's own accent.
  High contrast always uses its own accent, so the swatches are greyed out there.
- **Mode**: **Auto**, **Light** or **Dark**. Auto follows your system. To switch between light and
  dark in one step, use **Switch to dark theme** (or **light**) in the command palette (`Ctrl+K`).
- **Density**: how tightly rows stack in lists, the note tree, the sidebar and the routines table —
  **Compact**, **Comfortable** (the default) or **Spacious**. It changes the spacing, not the text
  size, so Compact fits more on screen without making anything harder to read. On a phone,
  Compact stays loose enough to tap.
- **Interface size** (*this device*, desktop only): scales the whole window — text, icons and
  spacing together — from 80% to 150%. Use this if Hollow reads too small or too large overall. It
  stays on this computer because it depends on the screen you are sitting at. To change note text
  only, use **Writing → Font size** instead.

## Writing

How note pages read and behave. The preview at the top is set in the same type as your notes, and
follows the size, line height and spacing as you change them.

- **Font size**: **Small 14**, **Medium 16** or **Large 18** (pixels).
- **Line height**: 1.5, 1.6 or 1.7.
- **Paragraph spacing** and **List spacing**: Compact, Default or Relaxed.
- **Typewriter scrolling**: **Off**, **In Focus only** or **Always**. When it is on, the line you
  are on stays near the middle of the page as you type, press `Enter` or paste (in Focus mode, a
  little above the middle, and the arrow keys move it too). Clicking and scrolling leave the page
  where it is. **Off** to begin with. **In Focus only** is set for this device; **Always** follows
  your account. On the phone, which has no Focus mode, the choice is **Off** or **Always**.
- **Limit line length**: keeps lines to a comfortable reading width.
- **Highlight active line**: shades the line the cursor is on.
- **Capitalize sentences**: capitalizes the first letter of a sentence, and `i` on its own, as
  you type. `Ctrl+Z` straight after puts back the small letter. **On** to begin with; on the phone
  it asks the keyboard for sentence capitals.
- **Show word count**: how many words the note has, beside the save state under the text, such
  as *1,204 words*. **Off** to begin with. Focus mode leaves it out. The phone always shows it.
- **Open notes from links in** (computer only): **Read**, the first setting, opens a note you reach
  by a link as a page to read; **Edit** opens it to edit, as any other note opens. See
  [Reading a note](notes.md#reading-a-note).
- **Dictionary** (*this device*, computer only): the words you added to the spelling dictionary, so
  they are no longer underlined as misspelled. Type a word and press **Add**, or click the **×** on
  one to take it out. Right-click an underlined word in a note and choose **Add to dictionary** to
  add it from there. The list stays on this computer.
- **Journal title** (*this device*): how new daily pages are titled. Each choice shows today's
  date written that way. Changing it does not touch the pages you already have. To bring those in
  line too, press **Apply to N existing** beside it; it asks before renaming. Note dates never
  change.
- **Journal template**: what a new day's page starts from. **Automatic** uses a template named
  *Daily* if you have one, and says which; **None** means an empty page; or
  pick one of your templates. It is the same setting as **Default template** on the **Journal**
  heading in the sidebar, and it follows your account. See
  [Templates](templates.md#the-journals-template).
- **Quick-capture folder**: where a note made with Quick capture lands. **None (root)** puts it at
  the top level. A folder's own template is set from its menu in the sidebar.

## Tasks & dates

- **Time format**: **12-hour** or **24-hour**. Used for task times (Schedule, the date column in
  Tasks and due labels on task rows) and for every other time Hollow shows: when a note was
  saved, created or last updated, the times in a project's activity and in History, the
  times beside the errors listed in a bug report's attached context, and the date-and-time
  stamps below.
- **Date format**: month first, day first, or year first. Each choice shows today's date written
  that way. It controls every date Hollow writes in numbers: journal days in the note tree, the
  day a routine's square stands for (its tooltip, on the Routines grid and in Schedule), and the exact date-and-time stamps (when you last synced, when a template or your cloud profile was
  last updated, the time a change in History was made, when you open it). Dates written with a month name, such
  as "Oct 5" or "Monday, October 5", are not changed by it: they follow your system language.
  The boxes you type or pick a date in also follow your system language. A date you type with
  slashes after `@`, or in the command palette, is read in this order too: see
  [Capturing tasks](capturing-tasks.md).
- **Start of week**: Monday or Sunday. This drives Schedule's week grid, the first column of
  a task's date picker, and which days count as the current week when you place or group work.
- **When a task is completed, append to**: **Nothing**, **Task log note** or **Project note**. With
  Task log note, a list appears beside it to choose which note gets the line.

## Notifications

On a computer, **Reminders** comes first: **Reminders on this computer**, **Keep Hollow running in
the tray when its window is closed**, **Quiet hours** and **Send a test reminder** (see
[Reminders](reminders.md)). The settings for messages follow under **Messages**. The times here
(quiet hours, **Morning reminders at**, **Journal reminder at**) are typed as anywhere else in
Hollow: *10p* or *22:00*, saved when you leave the field (see *Typing a time* in
[Tasks: what the fields mean](tasks.md#tasks-what-the-fields-mean)).

**Messages** are the small messages after you do something ("Saved", "Moved", "Deleted" with **Undo**). Most are
said quietly on one line at the foot of the sidebar, where **Recent** keeps the last ones (see
[The foot of the sidebar](sidebar.md#the-foot-of-the-sidebar)); on a phone, over the foot of the
screen. **Errors and warnings always pop up**, whatever you pick here. Everything in this group
stays on the device you set it on, and a change applies to the next message straight away.

- **Undo prompts**: always on, and greyed. Most things a message's **Undo** reverses, such as a
  delete, can't be undone any other way, so these messages always show.
- **Confirmations**: messages like "Saved" and "Moved". Turn it off and they are not shown at all.
  That includes a message with **Open**, such as **Task added · Open**. A message with another
  button, such as **What's new**, still shows.
- **Sync status**: **Toast** or **Pill only**. With **Pill only**, a stalled upload no longer pops
  up a message; the sync dot at the foot of the sidebar still says **Stalled**. Desktop only.
- **Position**: **Bottom right**, **Bottom centre** or **Top right** (the default): where errors pop
  up, and other messages while the sidebar is collapsed. Desktop only.
- **Duration**: **Short**, **Normal** or **Long**. Short halves the time each message stays
  before it settles into **Recent**, Long doubles it.

On the phone, the group has **Undo prompts**, **Confirmations** and **Duration**.

## Desk

Desktop only. Everything in this group stays on the computer you set it on.

- **Open on**: **Home** (the default) brings back the workspace you were in when you last quit,
  with [Home](home.md) in front. **Journal** does the same with today's journal page in front.
  **Last workspace** brings it back as you left it. **A workspace** opens on the workspace made from the
  [workspace template](tabs-and-split.md#workspace-templates) you choose, as you left it — or makes
  it from the template the first time — and keeps the workspace you were in as it was; a list
  appears beside it to choose which. The list has the four [setups](tabs-and-split.md#setups) too; a setup opens on its own default
  (today's page, or the project in front) without asking. If the template you chose is later
  deleted, Hollow opens the workspace you were last in. See
  [Tabs and the split view](tabs-and-split.md#what-hollow-remembers).
- **Workspace templates**: **Manage workspace templates…** closes Settings and opens the list of
  your workspace templates, where you open, rename and delete them. A workspace template is a
  starting point for a new [workspace](tabs-and-split.md#workspaces), and syncs to your other
  computers. Save the desk as one with **Save as workspace template…** in the workspace switcher in the
  top bar; **New workspace…** there starts from one. `Ctrl+1` to `Ctrl+6` switch workspaces.
- **Screen tips**: **Show screen tips again** brings back the short card Tasks, Schedule, Projects, a
  project, Templates and History each show the first time you open them, including any you put away
  with **Got it** or **Turn off tips**. See [Getting started](getting-started.md#screen-tips).
- **Sidebar**: **Full** or **Icons**, the same two sizes the sidebar button at the left end of the
  top bar switches between (`Ctrl+\`). In a narrow window the full sidebar shows as icons. See
  [The sidebar](sidebar.md#full-or-icons).
- **When collapsed**: what a collapsed sidebar leaves on screen. **Icons** keeps the column of
  icons; **Hidden** takes the sidebar away, leaving the **Expand sidebar** button at the left of the
  top bar; **Auto-hide** takes it away until you move the pointer to the window's left edge.
  See [The sidebar](sidebar.md#when-collapsed-icons-hidden-or-auto-hide).
- **Project mark**: what sits beside a project's name. **Progress ring** (the default) is a ring in
  the project's colour that fills as its tasks get done; **Icon or colour only** draws a project as an
  area is drawn, its icon or else a dot in its colour. It applies to every project, in the sidebar, the
  card that opens beside a project row, the Projects view, the project switcher and a project's page.
  How far along a project is still shows in the card and on the project's page. Remembered on each device.
- **Focus mode hides**: tick what goes when you turn on Focus mode (`Ctrl+.`) — **The sidebar**,
  **Tab strips**, **The taskbar** (on a Mac, **The menu bar and Dock**). The first two are ticked
  to begin with. The other panes always go: Focus mode makes the pane you are in fill the window.
  With **Tab strips** ticked, move the pointer to the top edge to bring the pane's tab strip back,
  with **Exit focus** and the window buttons.
  With **The taskbar** ticked, Focus mode fills the whole screen, and leaving it puts the window
  back as it was. The window's **Restore** button also leaves Focus mode then.
- **Show Projects**: shows or hides the Projects view and the sidebar's Projects and Areas sections.
  Hiding it never deletes anything; project and area pages stay reachable from links and search. To
  change the sidebar alone, right-click it and choose **Edit sidebar**.
- **Capture from any app** (*this computer*): `Ctrl+Shift+Space` (`⌘⇧Space` on a Mac) brings Hollow
  forward with Quick capture open, from whichever app you're in. **Off** to begin with, since those
  keys then stop working in other apps. If another app already uses them, the switch goes back off
  and a message says so.

## Calendars

Desktop only. Shows a calendar from Google, Outlook, iCloud or Fastmail on Schedule, in the
journal's margin and in Events, read-only (see [Events](schedule.md#events-from-google-calendar-and-other-calendars)).
Calendars stay on the computer you add them on.

- **Add calendar**: paste the calendar's address, give it a **Name** and a **Colour**, and press
  **Add calendar**.
  - In Google Calendar the address is in **Settings**, under your calendar, at **Integrate
    calendar → Secret address in iCal format**. Outlook, iCloud and Fastmail call it a published
    or shared calendar address. An address starting with `webcal://` works too.
  - Anyone with a secret address can read that calendar, so Hollow keeps it encrypted on this
    computer, never syncs it, and never shows it again: the list shows only the website it comes
    from.
- Each calendar shows **Last refreshed** and how many events it has. If the last try failed it
  says why, for example that the address wasn't found; Hollow keeps the events it had and tries
  again later.
- **Refresh now** checks that calendar straight away. Hollow also checks every calendar when it
  starts and then every hour.
- **Remove** asks first, then forgets the calendar, its address and its events.

## Phone

On a phone only, in place of Desk. It stays on the phone you set it on.

- **On launch, open**: what the app opens when you start it.
  - **Home** (the default): your day at a glance, in one tab. See [Home](home.md).
  - **A note**: **Journal · today** — today's journal page, whichever day it is — or one of your
    pinned notes, chosen in the list beside it.
  - **A layout**: a layout from a computer, as tabs: one for each of its panes, the first in front.
    Under the list, **Opens as** shows the tabs it becomes and what changes on a phone — the
    Journal is today's journal page, and a pane the phone has no screen for is left out.
  - **Last session**: the tabs you had when you last left the app. The first time, with nothing
    to bring back, it opens Home.

## Account & data

The card at the top shows how you are using Hollow:

- **Local mode**: *Everything is stored on this device only*, and **Sign in to sync**, which takes
  you to the sign-in screen. See [Sync and your account](sync-and-account.md).
- **Working offline without a sign-in** (after **Continue offline**): an **Email** and
  **Password** form with **Sign in**. **Sign up** switches it to **Create account**.
- **Signed in**: your email, and a line saying whether sync is on, when it last synced and how
  many changes are waiting. **Sync local profile** copies your display name and theme to the
  account. **Sign out** signs this device out.

Under the card, each row is something you can do, with its button at the right:

- **Keep a copy of every file on this device** (*this computer*; on to begin with): downloads every
  image and file in your notes, not only the ones you open, so they are here when you are offline.
  Off, each one downloads the first time a note shows it.
- **Export backup**: saves a backup folder with your whole local database, your preferences, and the
  images and files in your notes.
- **Export everything**: one zip of Markdown files — notes in their folders, journal pages, projects
  with their tasks, tasks, routines and your events. See [Backup and your data](backup-and-data.md).
- **Export as JSON**: a readable export of your notes, tasks, routines and projects.
- **Restore backup**: replaces local data from a backup. It only works while you are not signed
  in; while you are, the button is greyed out and the row says *Sign out first*. Afterwards, press
  **Restart now**.
- **Import database to cloud** (signed in only): uploads the contents of an old single-file backup
  (a `.db` file) into your account. It asks before uploading and shows what it found.

**History**, at the bottom: **Open History ›** closes Settings and opens **History** in
a tab, the full record of your changes. How long that record is kept is set there, with **Keep**.
**History ›** at the foot of the Settings list does the same, on the phone too. See
[History](history.md).

See [Backup and your data](backup-and-data.md).

## Privacy

- **Send crash and error reports** and **Share usage statistics**: what Hollow may send. Both follow
  your account. Usage statistics are not collected yet.
- **Send feedback…**: an idea, something confusing, or something that broke, in your own words.
- **What Hollow sends, in full** opens the guide's page on it.

See [Privacy and feedback](privacy-and-diagnostics.md).

## About

- **Open the user guide**, **What's new in** this version and **Keyboard shortcuts**.
- **Version** and **Build**. Quote both if you write to us from outside the app.
- **Account**: *Local mode — not syncing*, *Cloud — sync on*, or *Cloud — not signed in*.
- **Sync** (when signed in): connected or not, how many changes are waiting, when it last synced,
  and any error. **Copy sync diagnostics** is under it, with where the sync log file is.
- **Platform**, and the **Data folder** where everything is stored.

## What moved out of Settings

Two things that used to be sections here are now somewhere better suited to them. Both are linked
from the foot of the list of groups.

- **Keyboard shortcuts** is a page of this guide: [Keyboard shortcuts](keyboard-shortcuts.md).
  **Shortcuts are in Help ›** opens it, as does **Keyboard shortcuts** under **About**.
- **The activity log** is now [History](history.md), a view in the sidebar (see [Reading History](history.md#reading-history)):
  **History ›**, on the phone too. How long it is kept is set there.

You can jump straight to a group from the command palette (`Ctrl+K`): type **Settings:** and pick
one, or type the name of a setting, such as *density*.

## Debug

Only appears in development builds of the app, never in an installed one.

</div>
