
Draw your own icons from shapes, and make them **live**: a waterskin that shows how much water is left, a clock that tells the time, a blade that glows as the GM raises its curse.

The icon editor is [svg-lay-tool](https://github.com/jonathansatterthwaite-stack/Svg-lay-tool).

## Drawing an icon

When editing an item, **Draw…** next to its icon opens the editor. **Edit drawing…** changes an item's existing drawing. You can also start one in **Catalog → Drawings → New drawing**.

![The icon editor](images/icon-editor.png)

- **Shapes** (left): tap one to add it. Polygons, ellipses and arcs, gears, arrows, hearts, shields and more; most have settings like the number of sides.
- The **strip** beside the canvas lists the layers: tap one to select it.
- On the canvas, press and hold a shape to move it, and drag its handles to resize or rotate it.
- **Layers** (right) orders, hides, locks and groups them.
- **Modifiers** add outlines, fills, effects (glow, shadow, blur…), rounded corners, warps, and **masks**, which cut or clip the layers below them.
- **Start from…** copies one of your drawings to start from.

Icons are drawn in one colour; Pack Rat colours them like its other icons. **Use this icon** saves it. Every drawing also goes into your **Drawings** library.

## Live icons

In the editor's **Variables** tab, a layer can be **bound** to a formula: its position, size, rotation, opacity, visibility, or a modifier's setting. Pack Rat fills in values for each item, listed under **Pack Rat item**:

| Value | What it is |
|---|---|
| `fill` | How full a container (or its liquid) is: 0 empty, 1 full, over 1 overfilled. |
| `used`, `capacity` | How much is in it and how much it holds: pounds, pieces for a quiver, pints of liquid. |
| `qty` | How many are in the stack. |
| `charges`, `maxCharges` | Charges left, and the most it can have. |
| `pieces`, `piecesTotal` | A set's pieces still in it, and all of them. |
| `equipped`, `attuned` | 1 when equipped or attuned, else 0. |
| `worth`, `weight` | In gp and lb, with anything inside. |
| `dt` | Seconds since the icon was last drawn (0 the first time). |

The time is always there too: `hours12`, `minutes`, `seconds`, `time` and more, so a clock keeps the real time. Icons that use the time animate while they're on screen, as smoothly as the **Animations** setting allows (see [[Settings and Backups]]); ones showing only whole hours, minutes or seconds redraw once a second. Icons reading a value that's changing over time move with it (see [[GM Controls]]). Formulas can use `+ - * /`, comparisons, `a ? b : c`, and functions like `min`, `max`, `clamp`, `lerp`, `map` and `sin`. The **Functions** list in the tab explains each one.

Examples:

- A waterskin's water: a rectangle's **height** bound to `fill * 200`, anchored at the bottom, and clipped by a mask to the inside of the skin.
- A clock hand: a group's **rotation** bound to `seconds * 6`, anchored at its base.
- Arrows in a quiver: each arrow's **visible** bound to `qty >= 1`, `qty >= 2` and so on.

![Live icons in the drawings library: a cursed blade, a clock and a waterskin](images/catalog-drawings.png)

A variable can also be a formula of its own (press **ƒ** on its card), e.g. `angle = seconds * 6`.

Live icons show the item's real values in your inventory, and keep updating in an item's open details (whose header switch shows the icon on its own). The catalog and the library show the drawing's own slider values.

## Global and Local values

Variables named `global_…` and `local_…` follow values the GM sets: **+ Global value** and **+ Local value** in the Variables tab add one (rename it, keeping the start; its slider is the default and range). A Global is the same for everyone (`global_storm`); a Local is the item's own, else its character's (`local_curse`). See [[GM Controls]].

![The Variables tab: Pack Rat's item values and the Global and Local values](images/icon-editor-variables.png)

Older drawings' `gm_` names still work.

## The drawings library

**Catalog → Drawings** keeps every drawing, shared by all your campaigns.

- Give one to any item with **Choose…** next to its icon (your drawings come first).
- **Edit** a drawing and the items using it update too. Editing one that other items share, from an item, asks whether to change it everywhere or just there.
- **Use as template** starts a new drawing from a copy.
- **Rename** or **Delete** (items keep their icon).

Items carry their own copy of their drawing, so they keep it when traded, sold or exported.
