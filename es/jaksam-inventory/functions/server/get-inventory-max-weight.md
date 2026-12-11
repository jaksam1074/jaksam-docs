---
title: "Get inventory max weight"
description: "Devuelve el peso máximo que puede llevar un inventario."
icon: "scale-balanced"
---

Devuelve el peso máximo que puede llevar un inventario.

<CodeGroup>

```lua Export
exports['jaksam_inventory']:getInventoryMaxWeight(inventoryId)
```

```lua Example
-- Lee los límites actuales del maletero de un vehículo
local trunkId = exports['jaksam_inventory']:getInventoryIdFromPlate("ABC 123", "trunk")
if trunkId then
    local maxWeight = exports['jaksam_inventory']:getInventoryMaxWeight(trunkId)
    local maxSlots = exports['jaksam_inventory']:getInventoryMaxSlots(trunkId)
    print(maxWeight, maxSlots)
end
```

</CodeGroup>

### Parámetros

| Nombre | Tipo de dato | Descripción |
| --- | --- | --- |
| `inventoryId` | string \| number | El ID del inventario (ID de servidor de un jugador, ID de un stash o de un inventario de vehículo) |

### Valor de retorno

| Nombre | Tipo de dato | Descripción |
| --- | --- | --- |
| `maxWeight` | number | El peso máximo, 0 si no se encontró el inventario |

### Notas

El límite se toma en este orden:

1. El límite puesto en ese inventario con el export set o en las opciones de su stash
2. Para un maletero o una guantera, el límite del modelo o de la clase del vehículo
3. El valor por defecto del tipo de inventario en la config
4. 30 si no hay ninguno
