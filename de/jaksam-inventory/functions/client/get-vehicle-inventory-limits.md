---
title: "Get vehicle inventory limits"
description: "Gibt die Kofferraum- oder Handschuhfach-Limits für ein Fahrzeug basierend auf dem Modell zurück."
icon: "car"
---

Gibt die Kofferraum- oder Handschuhfach-Limits für ein Fahrzeug basierend auf dem Modell zurück. Die erste gefundene Größe gewinnt: das Modell in `_data/vehicles.lua` (`trunkByModel`/`gloveboxByModel`), dann die Klasse unter **Einstellungen** → **Kofferraum und Handschuhfach nach Fahrzeugklasse**, dann die Klasse in `_data/vehicles.lua` (`trunkByClass`/`gloveboxByClass`). Gibt `0, 0` zurück, wenn das Fahrzeug oder seine Klasse keinen Kofferraum oder kein Handschuhfach hat (`noTrunkVehicles`, `noTrunkClasses` usw.) oder wenn dafür keine Größe festgelegt ist. Siehe [Kofferraum- und Handschuhfachgrößen nach Fahrzeugklasse](/de/jaksam-inventory/guides/vehicle-class-sizes).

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

-- Handschuhfach-Limits für das Fahrzeug 'adder' abrufen
local gloveboxSlots, gloveboxWeight = exports['jaksam_inventory']:getVehicleInventoryLimits('adder', "glovebox")
```

</CodeGroup>

### Parameter

| Name | Datentyp | Beschreibung |
| --- | --- | --- |
| `vehicleModel` | number \| string | Der Fahrzeugmodell-Hash (von `GetEntityModel`) oder der Modellname als String |
| `inventoryType` | string | Entweder `"trunk"` oder `"glovebox"` |

### Rückgabewert

| Name | Datentyp | Beschreibung |
| --- | --- | --- |
| `maxSlots` | number | Die maximale Slot-Anzahl für das Fahrzeuginventar, 0 wenn keine festgelegt ist |
| `maxWeight` | number | Das maximale Gewicht für das Fahrzeuginventar, 0 wenn keines festgelegt ist |
