<div v-pre>

# Privacy and feedback

What Hollow may send, how to change it, and how to tell us something in your own words. All of it
is in **Settings → Privacy**.

## What Hollow may send

Hollow asks once, the first time you open this version: *Help make Hollow better*. You choose:

- **Crash and error reports** (ticked when the question first appears). When something breaks,
  Hollow may send what failed, where in the app, and which version on which system. It never sends
  the words in your notes, their titles, your task names or your project names.
- **Usage statistics** (not ticked). Weekly counts of the screens and features you use. Hollow
  does not collect these yet; the switch is there so your answer is ready when it does.

Press **Save my choice** to keep what is ticked, or **Send nothing** to turn both off. Closing the
question also counts as **Send nothing**, and it is not asked again.

Your answer belongs to your account: a phone or another computer you sign in on uses the same
answer and does not ask. Change it any time with the two switches in **Settings → Privacy**. In local
mode the answer is kept on this computer.

Until a box is ticked, nothing is sent.

## Crash and error reports

On the computer, Hollow notes when something breaks: an error in a screen, its window or one of its
helper processes dying, the window freezing for five seconds or more, or Hollow not quitting
normally. On the phone it notes an error in a screen, and Hollow closing while it was on screen.
Each is kept on the device first, in a small file beside Hollow's log. What is kept:

- what kind of failure it was, and in which part of Hollow;
- the error's name and message, with anything in quotes, any link, any folder path and any long
  number taken out;
- the top few lines of where in Hollow's code it happened (file names and line numbers only);
- the version, and how many times it happened.

With **Send crash and error reports** on and while you are signed in, Hollow sends what it kept a
little after it opens and every 15 minutes after that. The same error is sent once per version, with
a count, and at most 20 different ones a day. Off, or in local mode, it stays on the device; if
you sign in later with the switch on, it is sent then.

**See what was sent**, under the switch, lists the last reports this device sent, and says how
many are waiting. A crash inside the phone's own system code is not caught.

## Sending feedback

**Settings → Privacy → Send feedback…** opens the feedback form. On a beta version of Hollow it is
also a button at the foot of the sidebar (the speech bubble beside Help), **Send feedback** in the
command palette, and a **Send feedback** link at the foot of every Help page. Those three go away
when Hollow leaves the beta; the one in Settings stays.

- **Type**: **Idea**, **Confusing**, **Hard to do** or **Something broke**. Pick **Hard to do** when
  something worked but took too long, or you couldn't find the way to it. **Something broke** also
  asks for a **Severity**: Low, Medium (the default), High or Blocker.
- **Title**: one line. This is the only field you must fill in; **Send** stays greyed out until
  you do.
- **What happened**, **What you expected**, **Steps to reproduce**: free text, as short or as long
  as you like; leave what you do not know blank.

Press **Send**, or **Cancel** to throw it away (if you've written anything, it asks first).

**Show attached context** (it also counts the console entries, activity and log lines it will
attach) reveals exactly what goes with it: the app version and build, your platform, the account
mode and sync state, the last few console errors, your last 40 actions in the app, which screens
you had open, the last lines of Hollow's log and, when you are signed in, the sync diagnostics.
Your actions are listed by kind and time only — *Task updated — dueDate, status* — never a title,
a name or what you typed; an open note is named by an id, never its title.

If you want to point to something older, open [History](history.md) on the day it happened and
say in your feedback what you saw there — on the phone too.

### Where it goes

- Signed in: it is sent under your account, and a message says *Feedback sent. Thank you.*
- Local mode, offline, or a failed send: the same text is saved as a note in a **Beta feedback**
  folder in your notes, and copied to the clipboard, ready to paste into an email. The message says
  so and why. Nothing is lost.

## When something breaks

- If a screen fails to draw, it shows what failed with **Send details**, which opens the feedback
  form with the error already filled in.
- On the computer, Hollow notices when it did not end the way it should have. If it crashed, or
  froze and was closed from Task Manager, the next time it opens a message says *Hollow closed
  unexpectedly last time*. If its window stops working, the window reloads itself and the message
  says *Hollow's window crashed and was reloaded*. Press **Send details** to open the form with what
  Hollow recorded, add what you were doing just before, and send. The message is shown once.
- On the phone, the same message shows if Hollow closed while it was on screen. Closing Hollow from
  the app switcher after leaving it does not count.

## The logs folder

Hollow keeps a log on your computer: when it started and quit, and any error or crash along the
way. It holds error messages and the names of things, never the words in your notes. Its last lines
go with feedback you send.

**Settings → About → Open logs folder** opens it. If Hollow will not open far enough to send
feedback, send `app.log` from that folder (and `sync.log`, for a sync problem) some other way. If
Hollow stops at a screen that says *Failed to start*, **Copy details** copies what it knows.

The phone keeps the same kind of log, and its last lines go with feedback you send from it. There
is no folder to open on the phone.

## Writing useful feedback

- Say what you did right before, even if it seems unrelated. If you cannot remember,
  [History](history.md) will.
- If the sync status at the foot of the sidebar said anything other than **Synced**, say what.
  Signed in, the sync diagnostics are attached for you; to look at them yourself, use
  **Settings → About → Copy sync diagnostics**. See [Sync and your account](sync-and-account.md).
- Quote the version and build from **Settings → About** if you are writing from outside the app.

</div>
