---
title: "Crafting Benches"
icon: "hammer"
description: "Place benches where players craft from recipes, with blueprints, tools and a queue"
---

Crafting benches let players turn materials into weapons, food or tools at a spot you choose. Crafts are queued: players can walk away and collect the results later, even after a server restart.

<Frame>
  ![A gunsmith bench with its recipes, queue and output](/images/crafting-benches.jpg)
</Frame>

## Create a bench

<Steps>
  <Step title="Open the Crafting tab">
    `/inventory` → **Crafting** → **Create bench**, or **Add preset** for a ready Gunsmith bench, Kitchen or Mechanic bench: the editor opens filled in, only the place is left to set.
  </Step>
  <Step title="Place it">
    In the **Generic** tab, add at least one coordinate: **Add where I stand** takes your position, **Choose coords** on a row places it in the world. In **What stands at the bench** choose nothing (only the marker), a prop or a ped.
  </Step>
  <Step title="Add recipes">
    In the **Recipes** tab, for each recipe pick the item made and the **Amount made**, the ingredients, the time, and optionally a category and a blueprint.
  </Step>
  <Step title="Save">
    Click **Create**. The bench appears in game right away, no restart needed.
  </Step>
</Steps>

## Recipes

| Option | What it does |
|---|---|
| Ingredients | Taken when the craft is queued, for every craft queued. Cancelling a craft gives them back |
| **Not used up (tool)** | The ingredient stays in the inventory and loses the **Durability lost per craft (%)** you set |
| **Time (seconds)** | How long one craft takes. One craft makes the **Amount made**, crafts run one after the other |
| Blueprint | The recipe stays locked until the player carries that item |

Blueprints are items of type `blueprint`. Put `uses` in their metadata for how many crafts they allow, without it they never run out. Or turn on **Settings** → **Crafting** → **Blueprints teach the recipe when used**: using a blueprint from the inventory then unlocks its recipe for that character for good, and consumes it.

## At the bench

Players press **E** at the bench (or use **Use crafting bench** with ox_target or qb-target, when the bench has a prop or a ped): the recipe list, the ingredients they have and need, a quantity, **Craft** and the queue. Finished items wait in the bench output, which is personal to each character. When the output is full, the next crafts wait until players take items out.

## Restrictions

The **Access** tab limits a bench to **Some jobs only** or **Some gangs only** (**Public** by default). The server checks distance, job and gang on every craft.

## Good to know

- **Settings** → **Crafting** → **Crafting benches** turns every bench off without deleting anything
- Deleting a bench gives back the ingredients of crafts still in the queue, but the items waiting in its outputs are lost
- **Output slots** (default 20) sets the size of each player's output

## For developers

Register the server hooks with `exports['jaksam_inventory']:registerHook(name, function(payload) ... end)`:

- `onPreCraft` runs before anything is taken. Return `false` (and optionally a message) to cancel. The payload has `playerId`, `identifier`, `benchId`, `recipeId`, `itemName`, `amount` (crafts queued), `outputAmount` and `inventoryId`
- `onPostCraft` runs once per finished craft, when it lands in the output, even if the player is offline (`playerId` is then nil). The payload has `identifier`, `benchId`, `recipeId`, `itemName`, `amount` (the Amount made) and `inventoryId` (the output)
