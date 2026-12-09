---
title: "Set weapons on body hidden"
description: "Hides or shows a player's weapons and items seen on the body, for every player around."
icon: "eye-slash"
---

Hides or shows the weapons and items a player carries on the body (see [Weapons seen on the body](/jaksam-inventory/guides/weapons-on-body)), for every player around. They stay hidden until you show them again or the player disconnects, also after a respawn. An item carried in the arms is not affected.

Useful when the server decides, for example while a player is inside a clothing shop or a job uniform room.

<CodeGroup>

```lua Export
exports['jaksam_inventory']:setWeaponsOnBodyHidden(playerId, hidden)
```

```lua Example
-- Hide a player's weapons while they are in a clothing shop
exports['jaksam_inventory']:setWeaponsOnBodyHidden(playerId, true)
-- ... the player leaves the shop ...
exports['jaksam_inventory']:setWeaponsOnBodyHidden(playerId, false)

-- Switch between hidden and shown
local hidden = exports['jaksam_inventory']:setWeaponsOnBodyHidden(playerId)
```

</CodeGroup>

### Parameters

| Name | Data Type | Description |
| --- | --- | --- |
| `playerId` | number | The server ID of the player |
| `hidden` | boolean \| nil | true hides them, false shows them again. Leave it out (nil) to switch between the two |

### Return value

| Name | Data Type | Description |
| --- | --- | --- |
| `hidden` | boolean | true if they are hidden after the call |

### Notes

Players whose character is an animal never show weapons on the body, without calling this export.

The same export exists on the client: [Set weapons on body hidden](/jaksam-inventory/functions/client/set-weapons-on-body-hidden). Both change the same value, so one side can show what the other hid.
