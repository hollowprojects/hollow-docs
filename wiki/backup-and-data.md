<div v-pre>

# Backup and your data

## Where your data is

Everything lives in one folder in your Windows roaming profile, shown in **Settings → About**
under **Data folder**. For the beta it is `%APPDATA%\Hollow Beta`. It holds the database, your
preferences, a small file recording whether you chose local or cloud mode, an `attachments` folder
with the images and files you put in notes, and a `logs` folder with the sync log.

The installed app and this folder are independent: reinstalling, updating or deleting the app
leaves the folder alone, and deleting the folder gives you a fresh start with the same app.

## Exporting

**Settings → Account & data** has three exports.

- **Export backup** asks for a place to save, with **Save backup here**, and writes a dated backup
  *folder* there containing the whole local database, your preferences, and the images and files
  in your notes. Keep the folder as it is; restoring needs all of it. Make one before installing an update that changes how data is
  stored, and before anything you would want to undo.
- **Export everything** saves one `.zip` of plain Markdown files you can open in any notes app or
  text editor. Inside, under a folder named for the day:
  - `notes/`: your notes, in the same folders as your Notes list (a project's notes in its folder).
    Archived notes are in `archive/`, in their folders.
  - `journal/`: one file per journal page, in a folder per year and month.
  - `projects/`: a file per project or area, with its description and its tasks as a checklist.
  - `tasks.md`: every task, grouped by project or area; `routines.md`: your routines.
  - `events.ics`: your own events, which any calendar app can import. Events from a calendar you
    subscribe to are left out; they stay with that calendar.
  - `attachments/`: the images and files in your notes. Each note points at its files there, so
    opening the folder as an Obsidian vault shows the images at their size. A file that wasn't on
    this computer and couldn't be downloaded is listed in `attachments/MISSING.txt`.
  - `hollow.json`: all of it as data, for a tool that wants it.

  Each note keeps its text as it is, under a short header with its title, tags, project and dates.
  Like the JSON export, it can't be restored into Hollow.
- **Export as JSON** writes your notes, tasks, routines and projects as one readable JSON file, for
  keeping outside the app or moving elsewhere. It cannot be restored into Hollow.

The message under the buttons says where the file or folder went.

Single notes can be exported as Markdown from the note explorer's right-click menu.

## Bringing notes in from another app

Hollow imports Markdown notes: an Obsidian vault, a folder of `.md` or `.txt` files from any other app,
the files themselves, or a zip of them. Three ways to start:

- Drag the folder, files or zip from your computer and drop them anywhere on Hollow's window. **Drop to
  import** shows while you drag; dropping on the sidebar's notes list imports too. Dropping a file on a
  note's text still adds it to that note, as before.
- **Settings → Account & data → Import notes**, then **Choose a folder…** or **Choose files…**.
- Type **Import notes** in the palette (`Ctrl+K`).

Before anything changes, Hollow says what it found: how many notes, in how many folders, how many
pictures and files, and what it will leave out (Obsidian canvases, and files no note shows). Press
**Import** to bring them in, or **Cancel**.

- Everything goes into a new folder, **Imported from Obsidian** (or **Markdown**) and the day's date.
  Your folders inside it are kept. Nothing you already have changes.
- A note named for a day, like `2026-11-03`, becomes that day's journal page, tagged *imported*. If
  you already have a page for that day, the imported one goes in the import's own **Journal** folder
  instead.
- Each note keeps the dates it was made and last changed.
- Its tags (in the note's properties, or written as `#tag` in the text) become tags. Its other
  properties stay as the note's fields.
- Links between notes become Hollow's links, and pictures and files the notes show come in with them.
  A link goes to a note from the same import, even if you imported the same notes before. A link to a
  heading still lands on it. A link to a block (`[[Note#^abc123]]`) links to its note instead, since
  Hollow has no block links, and the block's `^abc123` mark is taken off the line; Hollow says how many
  links that was before you import.
- If the notes have a front page at the top, named `index`, `README`, `Home`, `Start here` or like the
  vault itself, Hollow offers to make it the new folder's home page. Clear the box to leave the folder
  without one.

When it's done, **Show folder** shows the new folder in the sidebar, and **Undo import** takes the whole
import back. With a home page, **Open home page** shows the folder and opens the page to read. After
you close Hollow, delete the folder to take it back.

Notion, Evernote and other apps' exports aren't read yet. Apple Notes has no export of its own: copy a
note's text into a new note.

## Restoring

**Settings → Account & data → Restore backup** asks you to confirm, then to choose a backup folder made by
**Export backup**. It replaces the local database with the one in the backup, and brings back the
backup's images and files (any you have added since stay too). When it finishes,
press **Restart now** (or quit and reopen the app) to load it.

Before it replaces anything, Hollow copies your current data into a folder named
`restore-safety-` followed by a number, inside Hollow's data folder (Settings → About shows where that
is). If the restore fails part way, your current data is put back as it was. If you later want the
data from before the restore, that folder holds it.

Restore only works in **local mode**. In cloud mode the account is the source of truth, so
restoring a local copy would immediately conflict with it, and you get a message saying so
instead. To put a backup into an account: start fresh (below), choose **Use this device only for
now**, restore, then use **Settings → Account & data → Sign in to sync** to move the restored data into
the account.

Older single-file backups (a `.db` file from early versions) can still be chosen, but they only
bring back part of the data. If you are signed in, **Settings → Account & data → Import database to
cloud** is the better way to bring one of those in.

A backup made by a newer version of Hollow whose data this version can't read safely is refused
with a message naming that version; nothing is changed. Install that version or newer to restore
it.

## Automatic backups before an update

The first time a new version of Hollow starts, before it changes anything, it saves a backup of
your data into the `backups` folder inside the data folder. Each one is a folder named `pre-`,
then the version being started, then the date and time, for example
`pre-1.0.0-beta.151-20261012-093000`. It is the same kind of backup as **Export backup**, so
**Restore backup** can use it, except that it leaves out the images and files in your notes: an
update never touches them, and three copies of them could fill a disk.

Hollow keeps the three newest automatic backups and deletes older ones. It never deletes backups
you exported yourself, even ones you saved in that folder. If an automatic backup can't be
written (for example, the disk is full), Hollow starts anyway and notes it in its log.

## Going back to an older version

1. Quit Hollow.
2. Install the older version and open it.

Most of the time that is all: the older version opens your data as it is. If you also want your
data back as it was before the update, go to **Settings → Account & data → Restore backup**
(it opens in the `backups` folder), choose the newest `pre-` folder named for the version you
updated *to*, and press **Restart now**. Restore works in local mode only (see above), and
anything you changed after the update is not in that backup.

Some updates change how data is stored in a way an older version can't read safely. After one
of those, opening an older version shows **This data needs a newer version of Hollow**, naming the
version that last opened your data, and nothing is changed. Choose **Quit** and install that
version or newer, or go back to a backup from that message:

1. Choose **Restore a backup…**. A folder picker opens in the `backups` folder.
2. Pick the newest `pre-` folder named for the version you updated *to*, then press **Restore**.
3. Hollow puts that backup back and starts again on it. Anything you changed after that backup was
   made is not in it.

Your data as it was is not deleted: it is copied first into a `restore-safety-` folder inside the
data folder. If the folder you picked isn't a backup, or was made by a newer version this one
can't read, Hollow says so, changes nothing, and shows the message again so you can pick another.
**Open backups folder** shows the folder and also brings the message back.

## Starting over

To return the installed app to its first-launch state:

1. Quit the app.
2. Delete the data folder shown in Settings → About.
3. Start the app. It asks again whether to work locally or sign in.

If you were signed in, your data is still in the account and downloads again when you sign in.

## What sync keeps and what it does not

- Notes, folders, tasks, routines and their completions, projects, templates, reminders, and the
  activity log all sync.
- Your theme, accent, density, editor settings, date and time formats and the other settings
  marked in [Settings](settings.md) follow your account.
- Interface size, window layout, the sidebar's width and whether it is full, icons or hidden,
  collapsed groups and similar preferences stay on each device.
- Bug reports are sent once and are not part of your data.

For what happens when two devices change the same thing, see
[Sync and your account](sync-and-account.md).

## On the phone

**Export backup** hands a copy of the database to your phone's share sheet, so you can save it
to files or send it to yourself. **Export everything** makes the same zip as on a computer and
hands it to the share sheet: save it to Files or send it on. **Export as JSON** and **Restore backup**
are not available on the phone yet.

</div>
