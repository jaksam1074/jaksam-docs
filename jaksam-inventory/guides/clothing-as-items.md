---
title: "Clothing as Items"
icon: "shirt"
description: "Turn what players wear into items, dressed by dragging them onto the character"
---

With **Clothing as items** on, every piece a character wears is a real item. Players see their character between the inventory panels, with the worn pieces beside it, and dress by dragging.

<Frame>
  ![Clothing as items](/images/clothing-as-items.png)
</Frame>

## Turn it on

Open `/inventory` → **Settings** → **Generic** → tick **Clothing as items** → **Apply changes**.

It is **off by default**, so a server that updates sees no change until you turn it on.

<Note>
  The first time a character spawns with the option on, the clothes saved for it become items, so nothing is lost. Bags and vests are not turned into items and stay as they are.
</Note>

## How players use it

<CardGroup cols={2}>
  <Card title="Put on a piece" icon="arrow-right-to-bracket">
    Drag a jacket, a hat or shoes from the inventory onto the character.
  </Card>
  <Card title="Take a piece off" icon="arrow-right-from-bracket">
    Drag its icon from beside the character back into the grid.
  </Card>
  <Card title="Change outfit" icon="shirt">
    Drop an **Outfit** item onto the character: every piece it holds is put on in one go, and the pieces worn in those places go into that outfit. An outfit holding only a hat and glasses changes just those two.
  </Card>
  <Card title="Make an outfit" icon="box-open">
    Drop one piece of clothing onto another to make an Outfit (it takes 2 x 2 slots), then drag more clothes into it. An empty outfit can't be worn.
  </Card>
</CardGroup>

The camera frames the real character on foot. In a vehicle, in front of a wall, in water, or when the player picks the compact view (button at the bottom right of the character), a drawn figure takes its place and everything works the same. Each player's choice of view is remembered.

## Good to know

- Clothes have a weight, can be traded, stolen and lost like any item
- A piece remembers the body it was made for: a man's jacket can't be worn by a female character
- Clothes bought in a clothing shop become items the next time the player opens the inventory or spawns, and the piece they replace goes in the pockets
- Job uniforms put on from a cloakroom stay on: only the piece you move changes
- Supported today: **skinchanger** with **esx_skin** (ESX). Other clothing scripts keep working as before while the option is off
