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
