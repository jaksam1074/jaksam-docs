---
title: "Set jaksam weapon wheel"
description: "Enables or disables the jaksam weapon wheel at runtime."
icon: "circle-dot"
---

Enables or disables the jaksam weapon wheel at runtime, for the player running it. Useful when you need to prevent players from switching weapons through the wheel during specific scenarios (cutscenes, minigames, etc.).

<CodeGroup>

```lua Export
exports['jaksam_inventory']:setJaksamWeaponWheel(state)
```

```lua Example
-- Disable jaksam weapon wheel during a cutscene
exports['jaksam_inventory']:setJaksamWeaponWheel(false)
-- ... cutscene code ...
exports['jaksam_inventory']:setJaksamWeaponWheel(true) -- Re-enable after
```

</CodeGroup>

### Parameters

| Name | Data Type | Description |
| --- | --- | --- |
| `state` | boolean \| nil | If true, the jaksam weapon wheel is enabled. If false, it is disabled and closed immediately if open. If nil, uses the current internal state |

### Return value

None.

## The jaksam weapon wheel

The wheel works like GTA's: players **hold TAB**, point at a sector and let go to take that weapon in hand. A **tap** of TAB still shows the hotbar.

- **One sector per class**: Pistols, SMGs, Rifles, Shotguns, Sniper rifles, Heavy weapons, Melee weapons, Throwables. Scroll or use the arrow keys to switch between the weapons of a class
- **The centre** shows the rounds in the magazine over its real size, the reserve the player carries, durability and attachments
- **Fists** are the first pick of the Melee weapons sector: picking them puts the weapon away
- With the [quick use wheel](/jaksam-inventory/guides/quick-use-wheel) on, **Q** and **E** switch to a second tab with food, drinks and healing items

It is **off by default**. Turn it on in `/inventory` → **Settings** → **Weapons**:

| Option | Default | What it does |
|---|---|---|
| **Enable weapon wheel** | Off | Players hold TAB to pick a weapon from the wheel |
| **Group weapons by class, like GTA** | On | One sector per class. Off: one sector per weapon |
| **Hold time to open the wheel (milliseconds)** | 200 | How long players hold the key before the wheel opens, from 100 to 1000. A shorter press shows the hotbar |

### Key bindings

Players can change the keys in **Pause menu** → **Settings** → **Key Bindings** → **FiveM**:

- **Weapon wheel (hold)**, TAB by default. The binding has a new name since version 2.0: players who had changed the old "Open Weapon Wheel (Test)" bind the new one once
- **Swap to the previous weapon**, only while the wheel is enabled. It has no key unless you set `client.weaponWheel.quickSwapKey` in `jaksam_inventory_data/current_config.json`, for example `"x"`

<Note>
  `setJaksamWeaponWheel(false)` only stops the weapon wheel. A player who bound a key to the quick use wheel can still open that one.
</Note>
