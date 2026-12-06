---
title: "Hotbar as a Belt"
icon: "grip-lines"
description: "Move slots 1-5 out of the backpack into a belt of their own, without losing space"
---

With the belt on, the five hotbar slots leave the backpack grid and become a strip of their own under the player inventory. The backpack gets a full row back, so no space is lost. Keys 1-5 keep using the belt slots as before.

<Frame>
  ![The belt under the player inventory, with a rifle and a pistol](/images/hotbar-as-belt.jpg)
</Frame>

## Turn it on

Open `/inventory` → **Settings** → **Hotbar**:

<ParamField path="Hotbar as a belt" type="checkbox" default="off">
  Slots 1-5 become a belt drawn under the player inventory, and the inventory gets one more row.
</ParamField>

<ParamField path="Weapons only from the belt" type="checkbox" default="off">
  A weapon can be taken in hand only from the belt. The weapon wheel shows only the weapons on the belt. Needs **Hotbar as a belt** turned on.
</ParamField>

Click **Apply changes**. Players see the belt the next time they open the inventory.

## How it plays

- **What players put on the belt stays theirs to manage.** Shops, jobs, crafting and other scripts never put items there, and when a script takes an item away, it takes it from the backpack first
- **One-slot items only.** A bigger item can't go on the belt: "Only items that take one slot go on the belt". Big items already in slots 1-5 when you turn it on move to the backpack by themselves
- **Weapons only from the belt**: a player who tries to equip a gun from the backpack is told "Weapons can only be taken from the belt"
- **Searches, robberies and staff** see the belt with the rest of the inventory, and can take from it as usual

## For servers that update

Nothing changes until you tick **Hotbar as a belt**. Turning it on or off later is safe: items are never deleted, the inventories of online players update right away.
