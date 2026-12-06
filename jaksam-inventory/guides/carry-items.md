---
title: "Carry Big Items in the Arms"
icon: "box"
description: "Big items are carried in the arms with a real pose, one at a time, and put down with one key"
---

Some items are too big for the pockets: a storage crate, a briefcase, a box of goods. With this option on, a player who has one holds it in the arms with a real pose, and everyone sees it. They put it down with one key.

<Frame>
  ![A player carrying a storage crate, with the key to put it down above it](/images/carry-items.jpg)
</Frame>

## Turn it on

Open `/inventory` → **Settings** → **Seen on the character** → tick **Carry big items in the arms** → **Apply changes**.

It is **off by default**, also for servers that update.

## What players can and can't do

| Style | While carrying |
|---|---|
| **Box in both arms** | No running, no jumping, no getting into vehicles, no weapons |
| **Bag in one hand** | Walking and running as usual, no weapons |

- **Only one at a time**, checked by the server. A second one is refused with "You are already carrying something, put it down first", and a stack of them can't be picked up at once
- A carried item can't go into a backpack the player wears: "It is too big for a bag, carry it in your arms"
- **To put it down**, players press **G**: the key shows above the item, and the item is dropped on the ground where they stand. They can't put it down while dead, cuffed, in a vehicle or with the inventory open
- Giving, dropping or storing it from the inventory works as with any item, and the arms are free again

## Items that come with it

| Item | Style | Inside |
|---|---|---|
| **Storage Crate** (`storage_crate`) | Box in both arms | 16 slots, 40 kg |
| **Briefcase** (`storage_briefcase`) | Bag in one hand | 4 slots, 10 kg |

Both are containers: players open them like a backpack. Servers that update get them too.

## Make any item carried

1. Open `/inventory` → **Items** and click the item
2. Go to the **World** tab
3. Under **Seen on the character**, tick **Carried in the arms**
4. Pick the style, **Box in both arms** or **Bag in one hand**, and the **Prop model** held
5. Leave position and rotation empty to use the style's own, or adjust them, then click **Preview** to see it on your character
6. Click **Save**

<Tip>
  Give big carried items a size in the grid too (**Size in the grid** in the same editor), so they also fill the inventory as they should. See [Multi-cell items](/jaksam-inventory/guides/multi-cell-items).
</Tip>

## Change the key

The put down key is in **Settings** → **Controls** → **Key to put down a carried item**. Click it to pick another key. It is a GTA control, shown as a number (**47** is G), so players can't change it in their own key bindings.
