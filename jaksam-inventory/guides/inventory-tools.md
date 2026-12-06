---
title: "Tidy, Deposit, Take All and Backpack Preview"
icon: "wand-magic-sparkles"
description: "One-click tools in the inventory panels and the backpack contents preview"
---

Four small tools that save players a lot of dragging. All of them are **on by default** and can be turned off one by one in `/inventory` → **Settings** → **Generic**.

| Option in Settings → Generic | Default |
|---|---|
| **Show what a container item holds on hover** | On |
| **Deposit button on stashes and trunks** | On |
| **Take all button on loot** | On |
| **Tidy button on grids** | On |
| **Tidy to make room for new items** | Off |

## Backpack preview

Hovering over a backpack, a wallet, a toolbox or any other container item shows the icons of what is inside and how much it weighs, without opening it.

<Frame>
  ![Hovering a backpack shows what is inside](/images/backpack-preview.jpg)
</Frame>

## Deposit matching

On stashes, trunks, gloveboxes, backpacks, ground drops and dumpsters, the deposit button moves every item you carry that the other inventory already holds onto its stacks. The hotbar row, the weapon in hand, the armour you wear, money and backpacks always stay with you.

## Take all

Moves everything from a ground drop, a dumpster, a trunk, a glovebox, a stash or a backpack into your inventory until weight or room runs out, then tells you how many items are left. Items still hidden by a search or a dumpster are never taken.

Searched players are not included by default, so robberies keep their pace. To allow it, add `"player"` to `shared.quickActions.takeAllTypes` in `jaksam_inventory_data/current_config.json`.

## Tidy

The tidy button repacks your own inventory, a trunk, a glovebox, a stash or a backpack: matching stacks merge, the biggest items go first and the free space ends up in one block, so a long weapon fits again. The hotbar row, the weapon in hand and slots with their own rules never move.

**Tidy to make room for new items**: when a purchase, a give or a script adds an item that only fits after repacking, the inventory tidies itself first, and every weapon stays where it is. It only works while **Tidy button on grids** is on.
