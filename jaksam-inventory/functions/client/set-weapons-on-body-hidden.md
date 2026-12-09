---
title: "Set weapons on body hidden"
description: "Hides or shows the player's weapons and items seen on the body, for every player around."
icon: "eye-slash"
---

Hides or shows the weapons and items the player carries on the body (see [Weapons seen on the body](/jaksam-inventory/guides/weapons-on-body)), for every player around. They stay hidden until you show them again or the player disconnects, also after a respawn. An item carried in the arms is not affected.

Useful for cutscenes, clothing shops, or scripts that let a player conceal what they carry.

<CodeGroup>

```lua Export
exports['jaksam_inventory']:setWeaponsOnBodyHidden(hidden)
```

```lua Example
-- Hide them during a cutscene
exports['jaksam_inventory']:setWeaponsOnBodyHidden(true)
-- ... cutscene code ...
exports['jaksam_inventory']:setWeaponsOnBodyHidden(false)

-- Switch between hidden and shown from a command
RegisterCommand('conceal', function()
    local hidden = exports['jaksam_inventory']:setWeaponsOnBodyHidden()
    print(hidden and 'Weapons hidden' or 'Weapons shown')
end)
```

</CodeGroup>

### Parameters

| Name | Data Type | Description |
| --- | --- | --- |
| `hidden` | boolean \| nil | true hides them, false shows them again. Leave it out (nil) to switch between the two |

### Return value

| Name | Data Type | Description |
| --- | --- | --- |
| `hidden` | boolean | true if they are hidden after the call |

### Notes

Players whose character is an animal never show weapons on the body, without calling this export.

The same export exists on the server: [Set weapons on body hidden](/jaksam-inventory/functions/server/set-weapons-on-body-hidden). Both change the same value, so one side can show what the other hid.
