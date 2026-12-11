---
title: "Set inventory max slots"
description: "Sets the maximum number of slots for a single inventory."
icon: "table-cells"
---

Sets the maximum number of slots for a single inventory.

<CodeGroup>

```lua Export
exports['jaksam_inventory']:setInventoryMaxSlots(inventoryId, maxSlots)
```

```lua Example
-- Set player inventory slots
exports['jaksam_inventory']:setInventoryMaxSlots(1, 40)

-- Set stash slots
exports['jaksam_inventory']:setInventoryMaxSlots('police_stash_1', 80)

-- Set the trunk of a single vehicle, found by its plate
local trunkId = exports['jaksam_inventory']:getInventoryIdFromPlate("ABC 123", "trunk")
if trunkId then
    exports['jaksam_inventory']:setInventoryMaxSlots(trunkId, 60)
end
```

</CodeGroup>

### Parameters

| Name | Data Type | Description |
| --- | --- | --- |
| `inventoryId` | string \| number | The inventory ID (a player server ID, a stash ID or a vehicle inventory ID) |
| `maxSlots` | number | The new number of slots, at least 1 |

### Return value

| Name | Data Type | Description |
| --- | --- | --- |
| `success` | boolean | True if the slots were set successfully, false if the inventory was not found or the number is not valid |

### Notes

- Only the inventory you pass changes, every other inventory of the same type keeps its limit.
- The new limit is saved with the inventory and stays after a restart. It comes before the vehicle limits by model or class and before the default of the inventory type.
- For an owned vehicle the limit is permanent. For an NPC vehicle it lasts as long as the vehicle exists.
- A stash registered with [Register stash](/jaksam-inventory/functions/server/register-stash) gets the `maxWeight` and `maxSlots` of that call back every time it runs: set the limits there. A stash created in the in-game menu gets the values of the menu back when it is saved there.
- When the hotbar is used as a belt, the number counts the belt row too, like the value returned by [Get inventory max slots](/jaksam-inventory/functions/server/get-inventory-max-slots).
