---
title: "Get vehicle inventory limits"
description: "Devuelve los límites del maletero o la guantera de un vehículo según el modelo."
icon: "car"
---

Devuelve los límites del maletero o la guantera de un vehículo según el modelo. Gana el primer tamaño que se encuentra: el modelo en `_data/vehicles.lua` (`trunkByModel`/`gloveboxByModel`), después la clase en **Ajustes** → **Maletero y guantera por clase de vehículo**, después la clase en `_data/vehicles.lua` (`trunkByClass`/`gloveboxByClass`). Devuelve `0, 0` si el vehículo o su clase no tiene maletero o guantera (`noTrunkVehicles`, `noTrunkClasses`, etc.) o cuando no hay ningún tamaño configurado para él. Consulta [Tamaño del maletero y la guantera por clase de vehículo](/es/jaksam-inventory/guides/vehicle-class-sizes).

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

-- Obtiene los límites de la guantera para el vehículo 'adder'
local gloveboxSlots, gloveboxWeight = exports['jaksam_inventory']:getVehicleInventoryLimits('adder', "glovebox")
```

</CodeGroup>

### Parámetros

| Nombre | Tipo de dato | Descripción |
| --- | --- | --- |
| `vehicleModel` | number \| string | El hash del modelo del vehículo (de `GetEntityModel`) o el nombre del modelo como string |
| `inventoryType` | string | Puede ser `"trunk"` o `"glovebox"` |

### Valor de retorno

| Nombre | Tipo de dato | Descripción |
| --- | --- | --- |
| `maxSlots` | number | El número máximo de slots del inventario del vehículo, 0 si no hay ninguno configurado |
| `maxWeight` | number | El peso máximo del inventario del vehículo, 0 si no hay ninguno configurado |
