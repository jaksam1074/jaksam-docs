---
title: "Real Items on the Ground"
icon: "box-open"
description: "Dropped items lie on the ground as themselves: a pistol is a pistol, a burger is a burger"
---

When a player drops a pistol, a pistol lies on the ground instead of the usual box. Thrown items land as themselves too. Players pick them up exactly as before.

<Frame>
  ![A dropped pistol lying on the ground](/images/item-on-ground.jpg)
</Frame>

<Note>
  **Off on servers that update, on for new installs.** A server that updates keeps the box until you turn it on.
</Note>

## Turn it on

Open `/inventory` → **Settings** → **Ground container**:

<ParamField path="Show the item on the ground" type="checkbox" default="on for new installs">
  A drop with one kind of item shows that item instead of the box.
</ParamField>

<ParamField path="Mixed ground containers show their heaviest item" type="checkbox" default="off">
  A drop with different items shows the heaviest one. When off, it stays the box.
</ParamField>

Click **Apply changes**. New drops use the new look, and a drop changes model when its content changes: take the pistol out of a mixed drop and it can become the item left inside.

## Which model is used

| Item | Model on the ground |
|---|---|
| Weapons | The weapon itself, nothing to set |
| Items with a **Model on the ground** | That prop |
| Items without one | The box set in **Settings** → **Ground container** → **Model** |

## Set the model of an item

1. Open `/inventory` → **Items** and click the item
2. Go to the **World** tab
3. Write a prop name in **Model on the ground**, for example `prop_cs_burger_01`
4. Click **Save**

Leave the field empty to keep the box for that item.

## Good to know

- Only the look changes: the drop is still a ground container, opened and kicked as before
- The item lies flat on the floor, also under a roof
- A prop name that doesn't exist in the game shows the box, nothing breaks
- Weapons always use their own model: **Model on the ground** is for the other items
- Turned off, every drop goes back to the box at once
