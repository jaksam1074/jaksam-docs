---
title: "Get inventory max slots"
description: "Returns the number of slots of an inventory."
icon: "grip"
---

Returns the number of slots of an inventory.

<CodeGroup>

```lua Export
exports['jaksam_inventory']:getInventoryMaxSlots(inventoryId)
```

```lua Example
-- Read the current limits of a vehicle trunk
local trunkId = exports['jaksam_inventory']:getInventoryIdFromPlate("ABC 123", "trunk")
if trunkId then
    local maxWeight = exports['jaksam_inventory']:getInventoryMaxWeight(trunkId)
    local maxSlots = exports['jaksam_inventory']:getInventoryMaxSlots(trunkId)
    print(maxWeight, maxSlots)
end
```

</CodeGroup>

### Parameters

| Name | Data Type | Description |
| --- | --- | --- |
| `inventoryId` | string \| number | The inventory ID (a player server ID, a stash ID or a vehicle inventory ID) |

### Return value

| Name | Data Type | Description |
| --- | --- | --- |
| `maxSlots` | number \| nil | The number of slots, nil if the inventory was not found |

### Notes

The number is taken in this order:

1. The limit set on that inventory with the set export or its stash options
2. For a trunk or glovebox, the limit of the vehicle model or class
3. The default of the inventory type in the config
4. 20 when none of them is set
