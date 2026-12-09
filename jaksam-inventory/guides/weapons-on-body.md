---
title: "Weapons Seen on the Body"
icon: "person-rifle"
description: "Show the weapons players carry but don't hold: long guns on the back, a pistol on the thigh, and any item where you want it"
---

<Warning>
  **This is on by default after the update.** To turn it off: `/inventory` → **Settings** → **Seen on the character** → untick **Show weapons and gear on the body** → **Apply changes**.
</Warning>

Weapons a player carries but is not holding are seen by everyone around: long guns on the back, the first pistol on the thigh. The weapon in hand is never drawn twice, and nothing is drawn while the player sits in a vehicle.

<Frame>
  ![A rifle on the back and a pistol on the thigh](/images/weapons-on-body.jpg)
</Frame>

## Settings

Open `/inventory` → **Settings** → **Seen on the character**:

<ParamField path="Show weapons and gear on the body" type="checkbox" default="on">
  Turns the whole feature on or off. Items you placed on the body from the item editor follow this option too.
</ParamField>

<ParamField path="Long guns on the back" type="None, 1 or 2" default="2">
  How many rifles, shotguns, SMGs, sniper rifles and machine guns show on the back. The others stay hidden.
</ParamField>

<ParamField path="Jobs that show nothing on the body" type="jobs">
  Players with one of these jobs show nothing on the body, for example police officers on duty. Pick the jobs with the briefcase button, and the grade they start from.
</ParamField>

Click **Apply changes** to save. Players see the change right away.

## What shows where

| Carried | Where it shows |
|---|---|
| Rifles, shotguns, SMGs, sniper rifles, machine guns | On the back, up to the number set in **Long guns on the back** |
| The first pistol | On the right thigh |
| Other pistols, melee weapons, throwables | Nowhere, unless you give them a spot |
| An item with a spot set in the item editor | Where you set it |

Only what is in the player's own inventory shows. Weapons inside a backpack stay hidden.

## Give an item its own spot on the body

Any item can show on the body, a weapon to move it somewhere else or a normal item like a radio or a bag:

1. Open `/inventory` → **Items** and click the item
2. Go to the **World** tab
3. Under **Seen on the character**, tick **Show it on the body**
4. Fill **Prop model** (for example `prop_cs_hand_radio`), pick **Where** (Back, Chest, Belt, Right thigh, Left thigh) and adjust position (meters) and rotation (degrees)
5. Click **Preview**: your own character shows the prop for a few seconds
6. Click **Save**

<Note>
  An item with its own spot no longer follows the back and thigh rules above: it always goes where you set it, also when it is a weapon.
</Note>

## Animals and your own scripts

Players whose character is an animal show nothing on the body.

To hide a player's weapons from another script, for example during a cutscene or inside a clothing shop, use the export [Set weapons on body hidden](/jaksam-inventory/functions/client/set-weapons-on-body-hidden) on the client or [its server version](/jaksam-inventory/functions/server/set-weapons-on-body-hidden).

## For servers that update

The feature is on as soon as the new version starts, with 2 long guns on the back. If your server already shows weapons on the body with another script, untick **Show weapons and gear on the body** so players don't see them twice.
