---
title: "Multi-cell items"
icon: "table-cells-large"
description: "Make big items, like rifles or toolboxes, take more than one cell of the inventory grid"
---

An item can take more than one cell of the grid: a rifle 3 cells wide, a toolbox 2 x 2. Players see one big item over its cells, drag it by any part, and see where it will land before they let it go.

Sizes count in the player inventory, trunks, gloveboxes, stashes and backpacks. Shops, the omnipack, items on the ground and dumpsters keep showing every item as one cell.

## Setting a size

### From the game

1. Open `/inventory` and go to **Items**
2. Click the item to edit it
3. In **Size in the grid**, click the cell where the item ends: the coloured area from the top-left corner is its size
4. Click **Save**

1 x 1 is a normal item. The change applies right away, also to the items players already have.

### From items.lua

Add `size` to the item in `jaksam_inventory_data/items.lua`:

```lua
['WEAPON_CARBINERIFLE'] = {
    label = 'Carbine Rifle',
    weight = 3.0,
    stackable = false,
    type = 'weapon',
    size = { w = 3, h = 1 }, -- 3 cells wide, 1 cell tall
},
```

### From another script

`registerItem` accepts `size` too:

```lua
exports['jaksam_inventory']:registerItem('big_crate', {
    label = 'Big Crate',
    weight = 10.0,
    stackable = false,
    size = { w = 2, h = 2 },
})
```

## How it plays

- **Dragging**: the item lands with its top-left cell where the top-left cell of the dragged item is, so the part under the cursor stays under it
- **Preview**: while dragging, a green area shows where the item would go, a red one that it does not fit there
- **Dropping on a big item**: any of its cells works like dropping on the item itself, to stack, swap, put something in a backpack or attach a weapon component
- **Swaps**: two items swap only if each one fits where the other was
- **Hotbar**: a big item in the first row of the player inventory works with the hotbar key of its top-left cell, the keys of the other cells it covers stay empty
- **Weight**: it counts as before, the size is an extra limit

## Good to know

- **Changing a size later**: items that no longer fit where they are move by themselves to the first free place. If there is no room, they stay in their slot shown as one cell and are never deleted, until the player moves them to a free area
- **Limits**: an item can be at most as wide as the grid (5 cells). Items do not rotate
- **Small inventories**: an item only fits in an inventory with enough rows. A backpack with 4 slots or a motorcycle trunk with 5 has one row, so nothing taller than 1 fits there: give them more slots or keep those items 1 tall
- **For developers**: an item is still stored in one slot, its top-left cell, so exports return the same data as before. `canCarryItem` counts the free room for the whole size, and `addItem` with a slot where the item does not fit puts it in the first place where it does
