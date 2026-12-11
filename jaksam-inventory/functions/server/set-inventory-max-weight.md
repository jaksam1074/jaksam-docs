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

### Which inventory ID to pass

| Inventory | ID | Where to get it |
| --- | --- | --- |
| Player | `1` | The player's server ID, `source` in a server event or command |
| Stash from your script | `police_evidence` | The `id` you passed to [Register stash](/jaksam-inventory/functions/server/register-stash), or the value it returns |
| Stash created in game | `stash_42ABC` | The `id` column of the `jaksam_inventory_stashes` table |
| Vehicle trunk or glovebox | `vehicle:abc_123:...:trunk` | [Get inventory ID from plate](/jaksam-inventory/functions/server/get-inventory-id-from-plate) with the plate and `"trunk"` or `"glovebox"` |

<Warning>
  Do not write a vehicle ID by hand: it holds the plate in its saved form and the model hash. Always get it from the plate with Get inventory ID from plate, it also works when the vehicle is in a garage.
</Warning>

### Full example

An admin command that changes only the trunk of the vehicle you are sitting in. Every other vehicle keeps its trunk.

```lua
-- /trunksize 200 60: max weight 200 and 60 slots for this trunk only
RegisterCommand("trunksize", function(source, args)
    -- The vehicle the player is sitting in
    local vehicle = GetVehiclePedIsIn(GetPlayerPed(source), false)
    if vehicle == 0 then return end

    -- The trunk inventory ID, from the plate
    local plate = GetVehicleNumberPlateText(vehicle)
    local trunkId = exports['jaksam_inventory']:getInventoryIdFromPlate(plate, "trunk")
    if not trunkId then return end

    exports['jaksam_inventory']:setInventoryMaxWeight(trunkId, tonumber(args[1]))
    exports['jaksam_inventory']:setInventoryMaxSlots(trunkId, tonumber(args[2]))
end, true)
```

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
