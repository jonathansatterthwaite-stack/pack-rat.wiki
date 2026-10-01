An item in an inventory can be in **states**: attuned, identified, cursed. Each state can change what the item is (a **layer**), and items can have **triggers**: things that happen by themselves.

The states come with the campaign's game system. D&D 5e has three:

| State | Who switches it | |
|---|---|---|
| **Attuned** | The player (a checkbox in the item's details) | Only items that need attunement. A limit per character: 3, unless the GM changes it (**Attunement slots** on the character's card in the GM tab). Going over warns. |
| **Identified** | The GM | |
| **Cursed** | The GM | |

The GM can set any state of any item to **On**, **Off** or the **player's choice**: the wand button on an item in **GM → Players**, or **States (GM)** in an item's details on a GM device. On and Off hold whatever the player does. See [[Running the Game]].

## What an item becomes: layers

An item can have a **layer** for each state: what changes while it's in that state. A plain silver ring could become a *Ring of Protection* (+1 AC, worth 3,500 gp) once identified, and weigh as much as an anvil once cursed.

- A layer can change any field (name, description, cost, weight, an AC bonus…), turn features on (*Charges*, while attuned), and **lock** other states: while it's on, only the GM can change them.
- Everything uses the item **as it is now**: its name, weight and your load, what it's worth and sells for, and the panels (its AC bonus counts once it's identified).
- Its details show the layers that aren't on below, faded: **Needs: Attuned** for the states you switch, so you can see what you could unlock. What the GM's states would bring (identified, cursed) isn't shown to players, since it would give the item away. The GM sees those too, marked *only the GM sees this*.
- A change takes effect at once, even with the item's details open: attune to a cursed ring and the curse takes hold (and locks Attuned) before you can untick it.

![An item's details on the GM's device, with its other states faded](images/item-states.png)

### Editing layers

When editing an item, the tabs across the top are **Basic**, one per state it has, and **Triggers**. **+ Add a state…** adds one.

![A state's tab in the item editor](images/item-state-tab.png)

On a state's tab, each field shows the item's own value greyed out. Leave it empty to keep it, or type what it becomes. Below are the features it **turns on**, the states **only the GM can change** while it's on, and **Remove the … state**.

Templates have a **States** list: the states their items start with a tab for.

## Triggers

A trigger is a rule: **when** something happens, **if** something is so, **then** turn a state on or off, with an optional message to the player.

- **When it…** enters the inventory (added, bought, given or traded to you), a state turns on or off (by you, the GM or another trigger), or it's equipped or unequipped.
- **If** (optional): a state is on, or off.
- **Then**: turn a state on or off, or only show the message.

![The Triggers tab](images/item-triggers.png)

Triggers run on the device of the character who has the item. Items from before triggers don't fire, and a chain of triggers stops after 10 steps.

## Examples

| | How |
|---|---|
| **Attuning** | You tick **Attuned**: its layer comes on. |
| **Identifying** | The GM switches **Identified** on when you've done what it takes: its name, description and powers appear. |
| **A cursed stone that doubles in weight** | A trigger: *when it enters the inventory, turn Cursed on*. Its Cursed layer sets its weight. |
| **A cursed ring disguised as a magic one** | A trigger: *when Attuned turns on, turn Cursed on*. Its Cursed layer locks Attuned: you can't end the attunement, only the GM can (by switching Cursed off). |

D&D 5e's **Cursed Item** example template is set up like the last one: Catalog → Templates → **Add to my templates**.
