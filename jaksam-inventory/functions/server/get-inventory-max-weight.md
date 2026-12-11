---
title: "Get inventory max weight"
description: "Returns the maximum weight an inventory can hold."
icon: "scale-balanced"
---

Returns the maximum weight an inventory can hold.

<CodeGroup>

```lua Export
exports['jaksam_inventory']:getInventoryMaxWeight(inventoryId)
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
| `maxWeight` | number | The maximum weight, 0 if the inventory was not found |

### Notes

The limit is taken in this order:

1. The limit set on that inventory with the set export or its stash options
2. For a trunk or glovebox, the limit of the vehicle model or class
3. The default of the inventory type in the config
4. 30 when none of them is set
