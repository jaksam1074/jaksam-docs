---
title: "Set inventory max weight"
description: "Sets the maximum weight capacity for an inventory."
icon: "weight-hanging"
---

Sets the maximum weight capacity for an inventory.

<CodeGroup>

```lua Export
exports['jaksam_inventory']:setInventoryMaxWeight(inventoryId, maxWeight)
```

```lua Example
-- Set player inventory max weight
exports['jaksam_inventory']:setInventoryMaxWeight(1, 100)

-- Set stash max weight
exports['jaksam_inventory']:setInventoryMaxWeight('police_stash_1', 500)

-- Set the trunk of a single vehicle, found by its plate
local trunkId = exports['jaksam_inventory']:getInventoryIdFromPlate("ABC 123", "trunk")
if trunkId then
    exports['jaksam_inventory']:setInventoryMaxWeight(trunkId, 200)
end
```

</CodeGroup>

### Parameters

| Name | Data Type | Description |
| --- | --- | --- |
| `inventoryId` | string \| number | The inventory ID (a player server ID, a stash ID or a vehicle inventory ID) |
| `maxWeight` | number | The new maximum weight capacity |

### Return value

| Name | Data Type | Description |
| --- | --- | --- |
| `success` | boolean | True if weight was set successfully |

### Notes

- Only the inventory you pass changes, every other inventory of the same type keeps its limit.
- The new limit is saved with the inventory and stays after a restart. It comes before the vehicle limits by model or class and before the default of the inventory type.
- For an owned vehicle the limit is permanent. For an NPC vehicle it lasts as long as the vehicle exists.
- A stash registered with [Register stash](/jaksam-inventory/functions/server/register-stash) gets the `maxWeight` and `maxSlots` of that call back every time it runs: set the limits there. A stash created in the in-game menu gets the values of the menu back when it is saved there.
