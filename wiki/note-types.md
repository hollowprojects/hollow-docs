<div v-pre>

# Note types and fields

A note type is a note template with **fields**: things every note of that kind has, such as an
assignment's course and due date or a character's faction. A note made from the template gets them
at its top.

## The built-in types

Two come with Hollow, in **Templates** with the other note templates:

- **Assignment**: Course, Due, Weight, Grade and Status (Not started, In progress, Submitted,
  Graded; new assignments start as Not started).
- **Character**: Status (Alive, Dead or Unknown; new characters start as Alive), Faction and Home
  (each a link to another note) and Age.

Change either by opening it in **Templates**: your version takes its place, as with any built-in
template.

## Adding fields to a template

Open a note template from **Templates**. In its **Template settings** card (click **Edit** if it
is folded), **Fields** lists its fields. Click
**+ Add field**, type the field's name, and pick its kind:

| Kind | Holds |
|---|---|
| Text | Any words |
| Number | A number |
| Date | A day |
| Choice | One of a list of options |
| Choices | Any of a list of options |
| Checkbox | Yes or no |
| Link to a note | Another note, as a link |

For a Choice or Choices field, type the options separated by commas. A field can also have a
**default**, the value a new note starts with. A text or date default can use the template
variables: `{{date}}` makes a date field start as the day the note is made.

Each name must be different, and a few names are kept for Hollow and Obsidian's own use: title,
tags, aliases, cssclasses, id, date, project, note_type, type, archived, bookmarked, created_at,
updated_at and folder_id. If a name can't be used, a line under the field says why, and the fields
aren't saved until it's fixed.

**↑** and **↓** change the order, and **Remove** takes a field out of the template. Changing a
template's fields changes the notes you make from then on.

## In a note

A note of a type shows its fields in a **Fields** box at the top of the page, with the type's name
beside the word Fields. Each field is filled in where it is:

- **Text** and **Number**: type, then press `Enter` or click elsewhere.
- **Date**: pick a day from the date box.
- **Choice**: pick one from its list; **Choices**: click each option you want, and again to take
  it away.
- **Checkbox**: tick it.
- **Link to a note**: type a note's title (titles from your notes are suggested), then **Open**
  opens it. The linked note lists this one under **Linked from**, as with any link.

The fields are written at the top of the note's text, in the form Obsidian uses for its properties,
so an exported note, or the same file opened in Obsidian, shows them too. A value that doesn't fit
its field, such as words in a Number field, is kept as written and outlined in red.

Fields the type doesn't have, such as one taken out of the template or properties from an Obsidian
note, show under **Other fields**, as they are written. **Remove** takes one out of the note.

## Giving a note a type

A note made from a template with fields has that type. To give any note a type, or change it, open
the note's **⋯** and choose **Note type**, then the type. The type's fields are added at the top,
with their defaults, and any the note already has under the same names keep their values.
**Note type → None** takes the type away and keeps the fields, which then show under Other fields.

## Seeing a note's type

- On the note, the type's name sits on the line above the title, after where the note is filed
  and before its tags: *Fantasy Writing › Lore · Character · #character*.
- In **All notes**, a typed note has its type beside its title, and **Note type ▾** lists
  the notes of one type.
- On a tag's page (see [Tag pages](notes.md#tag-pages)), the tag's notes are listed under their
  types' names.
- In **Templates**, a note template's second line ends with how many fields it has, such as
  *· 5 fields*: the templates that are note types are the ones with fields.
- While a note is read (see [Reading a note](notes.md#reading-a-note)), its fields that have a
  value show in a box at the top right, the type first, with the note's first picture when it has
  one. Fields with no value are left out. To change a field, switch the note to **Edit**.

## Renaming a field

Rename a field in its template, then click out of the name. If notes of that type use the old name,
Hollow asks **Rename "Due" in 12 notes?**. **Rename** changes it in each of them, keeping each
value. **Leave them** keeps the old name in those notes, where it shows under Other fields.

Renaming a note updates the links to it in other notes' link fields too, as it does for links in
the text.

</div>
