---
title: "Quick Use Wheel"
icon: "burger"
description: "Players eat, drink and heal from a wheel, without opening the inventory"
---

Players hold a key, point at a burger, a water or a bandage, and let go: the item is used with its normal animation, progress bar and cooldown, as if they pressed its hotbar key. Each item shows once, with how many the player carries.

<Frame>
  ![The quick use wheel with water, bread, a bandage and a medkit](/images/quick-use-wheel.jpg)
</Frame>

## How players open it

<CardGroup cols={2}>
  <Card title="A key of their own" icon="keyboard">
    In **Pause menu** → **Settings** → **Key Bindings** → **FiveM**, players give a key to **Quick use wheel (hold): eat, drink, heal** and hold it. There is no default key, so nobody gets a new binding they didn't ask for.
  </Card>
  <Card title="Inside the weapon wheel" icon="circle-dot">
    With the custom weapon wheel on (**Settings** → **Weapons** → **Enable weapon wheel**), the wheel has a second tab: players hold the weapon wheel key and press **Q** or **E** to switch between weapons and items. The wheel opens again on the last tab used, and on the items when the player has no weapon.
  </Card>
</CardGroup>

The wheel does not open while the inventory is open, or when the player can't use the inventory (dead, cuffed, or blocked by another script).

## Choose what appears

Open `/inventory` → **Settings** → **Quick use wheel**:

<ParamField path="Enable the quick use wheel" type="checkbox" default="on">
  When off, the key does nothing and the weapon wheel has no items tab.
</ParamField>

<ParamField path="Add food, drinks and healing items automatically" type="checkbox" default="on">
  Every item that changes hunger, thirst or health, or plays an animation when used. Weapons, ammo and bags are never added.
</ParamField>

<ParamField path="Maximum items in the wheel (1 to 12)" type="number" default="8">
  The items carried first in the inventory get the places.
</ParamField>

<ParamField path="Also in the wheel, when carried" type="item list" default="water, medkit, armour">
  These items appear when the player carries them, even without a use effect, for example items another script makes usable. Click **Add item** to add one.
</ParamField>

Click **Apply changes**. A player with nothing that fits sees "Nothing to eat, drink or heal with".

## For servers that update

The wheel is on as soon as the new version starts, but nobody notices it until they bind a key or open the weapon wheel. To hide it completely, untick **Enable the quick use wheel**.
