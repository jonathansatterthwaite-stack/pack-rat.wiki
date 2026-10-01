
GM values are numbers the GM sets during a [[party|Party Play]] that change players' [[drawn icons|Drawn Icons]]: how cursed a blade is, how much fuel is left in a lantern, how close a bomb is to going off. Players see the change straight away.

## In the drawing: add a GM value

In the icon editor's **Variables** tab, **+ GM value** adds a variable whose name starts with `gm_`. Rename it, keeping the `gm_` at the start (e.g. `gm_curse`). Its slider sets the default and the range.

![A GM value in the Variables tab](images/icon-editor-variables.png)

Then bind layers to it like any other variable. The cursed blade in these pictures has a ring whose **opacity** is bound to `gm_curse`: at 0 there's no ring, at 1 it's solid.

You can also just use a `gm_` name in a formula without adding it (it starts at 0). The **Pack Rat item** list in the Variables tab explains GM values and lists every one Pack Rat knows of, so the same name can be used on several drawings.

## Before the session: starting values

Preparing a campaign as GM (see [[Running the Game]]), the **GM** tab's **GM values** sets each value's starting point for everyone. They go to the party when you load the campaign into it, and your own icons show them meanwhile.

## At the table: set the values

GMs set them on the **GM** tab → **GM values**.

![The GM values tab](images/gm-values.png)

It lists each GM value used by an item someone carries, then the players whose items use it, then those items. Set a value at any level:

- **Everyone**: the whole party.
- **A player**: all of that player's items.
- **One item**.

Each item uses the most specific value: its own, else its player's, else everyone's, else the drawing's default. A level without its own value says *inherited*; the **×** clears a value so the level above applies again.

Only GMs can set GM values (see [[Running the Game]] for who's a GM), and they're saved with the party's campaign.

![The cursed blade in a player's combat panel](images/gm-cursed-blade.png)

## Controls: drag pins to set values

Setting values with sliders is fine for a curse; for a ship's position on a map it's easier to drag it. **Controls**, at the top of the GM tab's GM values, are boards with pins you drag. Each pin sets up to two GM values from where it is: one across the board and one down it.

![Two controls: a sea chart with three pins, and a dial for one item's curse](images/gm-controls.png)

- **New control**: give it a name and a background: any picture (a map, a dial, a diagram) or a blank square.
- **Add pin**, as many as you like. For each pin choose:
  - a **label** and a **colour**;
  - the GM value it sets **across (x)** and **down (y)**. Leave one empty and the pin slides along one line;
  - what the **edges** are worth: 0 to 100, say, so the middle is 50. A range can run backwards (10 down to 0);
  - who it **sets the values for**: everyone, one player, or one of a player's items with a drawn icon.
- **Drag a pin**, or select it and use the arrow keys (Shift for bigger steps). Players' icons follow as it moves, and the list under the board shows the values.

![Editing a control](images/gm-control-editor.png)

A pin shows where its values are, so setting a value in the list below moves the pin too. A pin whose values haven't been set yet sits in the middle, drawn as a hollow ring.

Make as many controls as you like: a map for ships, a dial for a storm's strength, a square for a creature's mood. They belong to the campaign, on the GM's device (and in its backups), so they're ready for the next session. Outside a party, moving a pin sets the campaign's starting values.

**An example:** a player's compass icon has a needle, drawn pointing up, whose rotation is bound to `deg(atan2(gm_ship_x - 50, 50 - gm_ship_y))`. Drag the ship on the sea chart and every compass turns to point from the middle of the chart towards it.
