---
title: "Are weapons on body hidden"
description: "Returns whether the player's weapons on the body are hidden by Set weapons on body hidden."
icon: "eye-slash"
---

Returns whether the player's weapons on the body are hidden by [Set weapons on body hidden](/jaksam-inventory/functions/client/set-weapons-on-body-hidden).

<CodeGroup>

```lua Export
exports['jaksam_inventory']:areWeaponsOnBodyHidden()
```

```lua Example
-- Check before showing a prompt
if exports['jaksam_inventory']:areWeaponsOnBodyHidden() then
    print('Weapons hidden')
end
```

</CodeGroup>

### Parameters

None.

### Return value

| Name | Data Type | Description |
| --- | --- | --- |
| `hidden` | boolean | true if they are hidden, false otherwise |
