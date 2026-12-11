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

### Qué ID de inventario pasar

| Inventario | ID | De dónde sacarlo |
| --- | --- | --- |
| Jugador | `1` | El ID de servidor del jugador, `source` en un evento o comando del servidor |
| Stash de tu script | `police_evidence` | El `id` que pasaste a [Register stash](/es/jaksam-inventory/functions/server/register-stash), o el valor que devuelve |
| Stash creado en el juego | `stash_42ABC` | La columna `id` de la tabla `jaksam_inventory_stashes` |
| Maletero o guantera | `vehicle:abc_123:...:trunk` | [Get inventory ID from plate](/es/jaksam-inventory/functions/server/get-inventory-id-from-plate) con la matrícula y `"trunk"` o `"glovebox"` |

<Warning>
  No escribas a mano el ID de un vehículo: contiene la matrícula en su forma guardada y el hash del modelo. Sácalo siempre de la matrícula con Get inventory ID from plate, funciona también cuando el vehículo está en un garaje.
</Warning>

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
