
**Settings → Files** shows everything you've made, by kind, with its size and where it's used. Export, copy, move or delete any of it, and import any Pack Rat file.

![Files](images/files.png)

| Kind | What it is | Actions |
|---|---|---|
| **Campaigns** | Your games (see [[Campaigns]]). | Edit, export, copy, delete. |
| **Characters** | Every character, in every campaign. | Export, **move to another campaign**, copy, delete. |
| **Game systems** | What a campaign plays: its templates, groups, features and catalog. D&D 5e (SRD 5.1) is built in; others are files to import. | Export; delete one you imported (once no campaign plays it). |
| **Rule packages** | Custom items and templates, shared by the campaigns that use them. | Rename, export, copy, delete, and **New**. |
| **Drawings** | Icons drawn in the icon editor, kept as SVG (see [[Drawn Icons]]). | Export, delete. |
| **Shops** | Each campaign's shops. | Delete. |
| **GM controls** | Each campaign's controls (see [[GM Values]]). | Delete. |
| **Pictures** | Pictures in documents, item images, set pieces and control backgrounds. | **Clear unused pictures**. |

Characters playing in a party can't be moved to another campaign while they're in it.

## Importing

**Import a file** takes any Pack Rat file and works out what it is:

- a whole backup (**Export everything**, or **Export all** in Settings) restores everything, with Undo;
- a campaign, a character, a rule package or a drawing is added to what you have;
- a game system is added (or updated, if you have it already); choose it for a campaign in the campaign's **Edit**;
- a backup from before campaigns becomes a campaign of its own, named after the file.

Exports carry the pictures they use, so a character's maps and card faces come along.

## Where it's kept

The size at the top is your data, not counting pictures. On the Windows app it's kept in `%APPDATA%\PackRat\my-data`; see [[Settings and Backups]] for the others.
