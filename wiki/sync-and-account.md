<div v-pre>

# Sync and your account

Hollow stores everything on your computer first. Sync is optional and can be turned on at any
time without losing anything.

## The first screen

The first time you open Hollow it offers:

- **Log in**, with your email and password.
- **Create an account** and **Forgot password?**, under the form. While Hollow is in its private
  beta, only an invited email address can create an account; any other gets *Hollow is in a private
  beta*. See [Beta testing Hollow](beta-testing.md).
- **Use this device only for now**: no account, nothing leaves the computer. You can sign in
  later.

**Opening Hollow for the first time with no internet.** If you have never signed in on this
computer and Hollow can't reach the internet, it skips this screen and opens on this device
only, for this time. Nothing is decided for you: the next time you open Hollow online, the first
screen is back. If the connection returns while Hollow is open, a message offers **Sign in to
sync**. The phone does the same. On the phone, **Use this device only for now** is remembered the
same way as on the computer: the sign-in screen stays away, and no message asks you to sign in,
until you choose **Settings → Account & data → Sign in to sync**.

## The two modes

**Local mode.** Chosen with **Use this device only for now**. No account, no network use. The
account picture at the foot of the sidebar says *Account — local mode* when you hover it; click
it for **Sign in to sync (Settings → Account & data)**. Restoring a backup is only possible in this mode.

**Cloud mode.** You are signed in. Changes upload to your account and download to your other
signed-in devices. The account picture shows your initials; click it for **Account & settings**
and **Log out**.

## Turning sync on later

**Settings → Account & data → Sign in to sync.** The app returns to the sign-in screen. Log in or
create an account. Everything you made in local mode is moved into the account and uploaded, and
a message says how many items moved. Nothing is left behind.

**If the account already has notes** (you used it on another device), Hollow asks first:
*This account already has notes. Merge the notes and tasks on this device into it?*

- **Merge** keeps both sets. The two journal folders become one, and so do the two **Unfiled**
  folders. Where both have a journal page for the same day, the account's page stays. This
  device's page is removed if it was still empty, and otherwise kept beside it as an ordinary note
  named *… (from this device)*, so nothing you wrote is lost. The account keeps its own name,
  theme and settings.
- **Cancel** signs you out again. The notes on this computer stay exactly as they were, and you
  are back on the first screen.

Combining the folders and pages waits for the account's notes to download, so this sign-in can
take a moment.

The first upload after that can take a moment; hovering the sync dot at the foot of the sidebar
says **Syncing…** until it is done, and how many changes are left.

## The sync status

While you are signed in, a dot sits at the [foot of the sidebar](sidebar.md#the-foot-of-the-sidebar), between
the gear (Settings) and your account. While all is well (**Synced**, **Syncing…**) the dot is all there is; hover it for the
word. When something needs you (**Offline**, **Stalled**, **Not receiving**) the word shows beside
the dot too. It is there in the full sidebar and the icon one; with the sidebar hidden, a
stalled upload still pops up as a message. It is not shown in local mode, where there is nothing to sync.

| Status | Meaning | What to do |
|---|---|---|
| **Synced** | Connected, and nothing is waiting | Nothing |
| **Syncing…** | Changes are waiting to upload while connected | Nothing; it clears itself. Hover it for the count |
| **Offline** | Not connected. Changes are saved locally | Nothing; they upload when you are back online. Hover it to see how many are pending |
| **Stalled** (red) | An upload keeps failing and later changes are waiting behind it | Click it to open **Settings → About**, press **Copy sync diagnostics**, and report it with **Settings → Privacy → Send feedback…** |
| **Not receiving** (red) | Your changes upload, but nothing is coming down from your other devices | The same: **Copy sync diagnostics** and report it |

Hover the status for the reason in a sentence. Clicking it always opens **Settings → About**.

A brief network hiccup does not say **Stalled**. It reads **Syncing…** and clears itself once
the retry succeeds; the red status is for a queue that is genuinely stuck. When it does stall, a
message also pops up once to say so.

**Settings → About** always shows the full line: connection, items waiting, last synced time, and
any error.

### A note's, event's or task's own status

The dot is for the whole device. To see whether one item has reached your other devices, look at
the item itself: while it has changes still waiting, a note's header says so beside **Edited …**,
and an event's or task's tab says so at the top.

| It says | Meaning |
|---|---|
| **Not synced yet** | Saved on this device; you are offline, so it uploads when you are back online |
| **Syncing…** | Saved on this device and uploading now |
| **Upload failed** (red) | The upload of this item failed and is being retried. If it stays, report it as for **Stalled** |

Once it has synced, the word goes away: an item that says nothing is up to date. It can take a few
seconds after an edit for the word to appear or clear. Nothing shows in local mode.

### Reporting a sync problem

**Settings → About** has **Copy sync diagnostics**. It copies the current sync state and the last
few failures — including the reason the server gave, which is the part worth having — ready to
paste into a bug report. It contains status and error text only: never your notes, tasks or
projects.

Underneath it is the path to Hollow's sync log, where the same failures are written as they
happen. Attach that file if you are asked for it.

## Working offline

Cloud mode is fully usable offline. Edits are saved locally and queued. When the connection
returns, they upload in order.

If you open the app and your sign-in cannot be restored — you are offline, or it has expired —
the sign-in screen offers **Continue offline** in place of *Use this device only for now*. Choose
it to open your data as it was at last sync and keep working. The account picture gets a small
dot, and hovering it says *Offline · sign in to sync*; click it to open Settings. When you are
back online, sign in from **Settings → Account & data** and everything queued uploads.

## Signing out

**Log out** in the account menu, or **Sign out** in Settings → Account & data. Your local copy stays on
the machine so you can sign back in without a full download. Signing out also forgets the
**Continue offline** option until you next sign in.

If some of your changes haven't reached your account yet, Hollow asks first, with **Stay signed
in** and **Sign out anyway**. Those changes still upload if you sign back in on this computer with
the same account, but they are lost if someone signs in here with a different account first. To be
safe, wait until the sync indicator shows everything is up to date before you sign out.

## More than one device

Sign in with the same account on each device. Each device keeps a full local copy and they
converge through the account.

**The first sign-in on a new computer** waits for your data to download before Hollow opens. You
see a loading screen; if it takes more than a moment it says **Getting your data. The first
sign-in on a computer can take a moment.** Then your own desk opens: your name, your settings,
your pages. Later sign-ins on that computer open straight away.

Hollow does not merge two versions of the same thing. When two devices change the same thing
before they have seen each other's change, **the change that reaches the account last wins**, and
the other is replaced without a warning. Usually that is the device that comes back online
second, which is not always the one where you made the later edit. In practice:

- **A note** is one piece. If you edit the same note on two devices while one is offline, you
  end up with one device's version of the whole note, not a blend of both.
- **A task** mostly keeps its fields apart, so renaming a task on one device and changing its deadline
  on the other usually keeps both. Changing the same field on both keeps one.
- **A project's details** keep their parts apart too. Putting a project on ice on one device and
  moving it to an area on the other keeps both, and so does adding a milestone on each. Changing
  the *same* detail on both keeps one. The same goes for the settings of a task, an event, a task
  template and your account. A device still on a beta older than 1.0.0-beta.532 sends all of a
  project's details at once, so update every device you use.

To avoid surprises, let a device that has been offline finish syncing (the status reads **Synced**)
before you edit the same things somewhere else.

## Privacy note

Note bodies are scrambled before they leave the device and are stored that way in the account;
titles, dates and task fields are stored as they are so that sync and search can work on them.
The scrambling keeps note text from being read at a glance. It is not end-to-end encryption, so
do not rely on it for anything you would not store in an ordinary cloud service.

</div>
