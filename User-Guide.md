# User Guide

> The screenshots come from the project's UI test harness (the real macro UI and handlers running in a browser with an
> in-memory store), not from a live Confluence site. The layout inside Confluence is the same.

## 1. Add a protected section

1. Edit a page and type `/Secure Section`.
2. Choose **Set up secure section**. You become its administrator.

![Setup wizard](https://raw.githubusercontent.com/ianido/ConfluenceSecZone/main/docs/screenshots/01-setup-wizard.png)

The wizard also offers:

- **Use an existing section here**: attach a section you administer (for example after a page copy).
- **Copy content from another section**: create a new independent section with a copy of one you can view.

A copied or moved page shows this card, not the content. That is intentional.

## 2. Write the content

Open the **Content** tab, choose **Edit**, write, then **Save**. The editor supports bold, italic, strike-through,
inline code, headings, bullet and numbered lists, quotes, code blocks, links, tables and horizontal rules, with undo and redo.

![Editor](https://raw.githubusercontent.com/ianido/ConfluenceSecZone/main/docs/screenshots/02-content-view.png)

Nothing is saved until you press **Save**. If someone else changed the section meanwhile, you can load their version
or deliberately overwrite it.

## 3. Choose who can read it

Open the **Permissions** tab, pick **Person** or **Group**, search, choose a role and add.

![Permissions](https://raw.githubusercontent.com/ianido/ConfluenceSecZone/main/docs/screenshots/04-permissions.png)

| Role | Can |
| --- | --- |
| Can view | Read the content |
| Can edit | View, edit (also needs edit permission on the page), see history, restore versions |
| Administrator | Everything above plus manage permissions, see activity, delete the section, share references |

Your effective role is the highest of your own grant and your groups' grants. There are no deny rules, and the last
individual administrator cannot be removed. Page permissions are always checked as well.

## 4. What other people see

People without access see this card and no content, even if they can edit the page.

![Access denied](https://raw.githubusercontent.com/ianido/ConfluenceSecZone/main/docs/screenshots/03-denied.png)

## 5. If something goes wrong

If Confluence or storage cannot be reached, the section is not shown and nothing is changed. Press **Try again**.

![Temporarily unavailable](https://raw.githubusercontent.com/ianido/ConfluenceSecZone/main/docs/screenshots/05-unavailable.png)

| You see | Meaning | What to do |
| --- | --- | --- |
| "This section is protected" | You have no access | Ask a section administrator |
| "Your access was removed" | A grant changed | Ask an administrator; reload |
| "Temporarily unavailable" | Storage or Confluence could not be reached | Try again; nothing was changed |
| "Needs attention" / corrupted | Stored content failed integrity checks | Contact an administrator; restore an earlier version |
| "Also requires permission to edit this page" | You can edit the section but not the page | Ask for page edit permission |

## 6. History and activity

- **History** lists versions. Restoring one creates a new version and never deletes the old one.
- **Activity** (administrators) lists who changed what, without showing content.
- **Help** explains the states and gives the section reference.

## 7. Reusing a section on another page

Copying a page does not copy access to the protected content. On the new page choose **Copy content from another
section** (you need View access to it), or ask an administrator of the original for its reference to attach it.

## 8. Language, theme and keyboard

English and Spanish are supported and follow your Confluence language. The interface follows the Confluence
light or dark theme. Tabs work with the arrow keys, the toolbar is reachable with Tab, and dialogs ask for explicit
confirmation.

![Spanish setup wizard](https://raw.githubusercontent.com/ianido/ConfluenceSecZone/main/docs/screenshots/06-es-wizard.png)
