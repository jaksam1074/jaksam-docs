---
title: "Get vehicle inventory limits"
description: "Renvoie les limites du coffre ou de la boîte à gants pour un véhicule en fonction du modèle."
icon: "car"
---

Renvoie les limites du coffre ou de la boîte à gants pour un véhicule en fonction du modèle. La première taille trouvée l'emporte : le modèle dans `_data/vehicles.lua` (`trunkByModel`/`gloveboxByModel`), puis la classe dans **Paramètres** → **Coffre et boîte à gants par classe de véhicule**, puis la classe dans `_data/vehicles.lua` (`trunkByClass`/`gloveboxByClass`). Renvoie `0, 0` si le véhicule ou sa classe n'a pas de coffre ou de boîte à gants (`noTrunkVehicles`, `noTrunkClasses`, etc.) ou quand aucune taille n'est définie pour lui. Vois [Taille du coffre et de la boîte à gants par classe de véhicule](/fr/jaksam-inventory/guides/vehicle-class-sizes).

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

-- Récupère les limites de la boîte à gants pour le véhicule 'adder'
local gloveboxSlots, gloveboxWeight = exports['jaksam_inventory']:getVehicleInventoryLimits('adder', "glovebox")
```

</CodeGroup>

### Paramètres

| Nom | Type de donnée | Description |
| --- | --- | --- |
| `vehicleModel` | number \| string | Le hash du modèle du véhicule (depuis `GetEntityModel`) ou le nom du modèle sous forme de string |
| `inventoryType` | string | Soit `"trunk"`, soit `"glovebox"` |

### Valeur de retour

| Nom | Type de donnée | Description |
| --- | --- | --- |
| `maxSlots` | number | Le nombre maximum de slots pour l'inventaire du véhicule, 0 si aucun n'est défini |
| `maxWeight` | number | Le poids maximum pour l'inventaire du véhicule, 0 si aucun n'est défini |
