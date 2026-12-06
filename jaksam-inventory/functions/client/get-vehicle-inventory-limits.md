---
title: "Get vehicle inventory limits"
description: "Returns the trunk or glovebox limits for a vehicle based on model."
icon: "car"
---

Returns the trunk or glovebox limits for a vehicle based on model. The first size found wins: the model in `_data/vehicles.lua` (`trunkByModel`/`gloveboxByModel`), then the class in **Settings** → **Trunk and glovebox by vehicle class**, then the class in `_data/vehicles.lua` (`trunkByClass`/`gloveboxByClass`). Returns `0, 0` if the vehicle or its class has no trunk or glovebox (`noTrunkVehicles`, `noTrunkClasses`, etc.) or when no size is set for it. See [Trunk and glovebox sizes per vehicle class](/jaksam-inventory/guides/vehicle-class-sizes).

<CodeGroup>

```lua Export
exports['jaksam_inventory']:getVehicleInventoryLimits(vehicleModel, inventoryType)
```

```lua Example
local vehicle = GetVehiclePedIsIn(PlayerPedId(), false)
local maxSlots, maxWeight = exports['jaksam_inventory']:getVehicleInventoryLimits(GetEntityModel(vehicle), "trunk")

if maxWeight and maxWeight > 0 then
    print("Trunk max weight: " .. maxWeight)
else
    print("No specific config for this vehicle model/class")
end

-- Get glovebox limits for 'adder' vehicle
local gloveboxSlots, gloveboxWeight = exports['jaksam_inventory']:getVehicleInventoryLimits('adder', "glovebox")
```

</CodeGroup>

### Parameters

| Name | Data Type | Description |
| --- | --- | --- |
| `vehicleModel` | number \| string | The vehicle model hash (from `GetEntityModel`) or the model name as string |
| `inventoryType` | string | Either `"trunk"` or `"glovebox"` |

### Return value

| Name | Data Type | Description |
| --- | --- | --- |
| `maxSlots` | number | The maximum slots for the vehicle inventory, 0 if none is set |
| `maxWeight` | number | The maximum weight for the vehicle inventory, 0 if none is set |
