# GM values

GM values are numbers the GM sets during a [[party|Party Play]] that change players' [[drawn icons|Drawn Icons]]: how cursed a blade is, how much fuel is left in a lantern, how close a bomb is to going off. Players see the change straight away.

## In the drawing: add a GM value

In the icon editor's **Variables** tab, **+ GM value** adds a variable whose name starts with `gm_`. Rename it, keeping the `gm_` at the start (e.g. `gm_curse`). Its slider sets the default and the range.

![A GM value in the Variables tab](images/icon-editor-variables.png)

Then bind layers to it like any other variable. The cursed blade in these pictures has a ring whose **opacity** is bound to `gm_curse`: at 0 there's no ring, at 1 it's solid.

You can also just use a `gm_` name in a formula without adding it (it starts at 0). The **Pack Rat item** list in the Variables tab explains GM values and lists every one Pack Rat knows of, so the same name can be used on several drawings.

## At the table: set the values

The host gets a **GM values** tab on the Party screen.

![The GM values tab](images/gm-values.png)

It lists each GM value used by an item someone carries, then the players whose items use it, then those items. Set a value at any level:

- **Everyone**: the whole party.
- **A player**: all of that player's items.
- **One item**.

Each item uses the most specific value: its own, else its player's, else everyone's, else the drawing's default. A level without its own value says *inherited*; the **×** clears a value so the level above applies again.

Only the host can set GM values, and they're saved with the party.

![The cursed blade in a player's combat panel](images/gm-cursed-blade.png)
