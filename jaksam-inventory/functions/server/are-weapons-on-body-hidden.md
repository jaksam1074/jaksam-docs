---
title: "Are weapons on body hidden"
description: "Returns whether a player's weapons on the body are hidden by Set weapons on body hidden."
icon: "eye-slash"
---

Returns whether a player's weapons on the body are hidden by [Set weapons on body hidden](/jaksam-inventory/functions/server/set-weapons-on-body-hidden).

<CodeGroup>

```lua Export
exports['jaksam_inventory']:areWeaponsOnBodyHidden(playerId)
```

```lua Example
-- Check before showing a prompt
if exports['jaksam_inventory']:areWeaponsOnBodyHidden(playerId) then
    print('Weapons hidden')
end
```

</CodeGroup>

### Parameters

| Name | Data Type | Description |
| --- | --- | --- |
| `playerId` | number | The server ID of the player |

### Return value

| Name | Data Type | Description |
| --- | --- | --- |
| `hidden` | boolean | true if they are hidden, false otherwise |
