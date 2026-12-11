---
title: "Set inventory max weight"
description: "Establece la capacidad máxima de peso de un inventario."
icon: "weight-hanging"
---

Establece la capacidad máxima de peso de un inventario.

<CodeGroup>

```lua Export
exports['jaksam_inventory']:setInventoryMaxWeight(inventoryId, maxWeight)
```

```lua Example
-- Establece el peso máximo del inventario del jugador
exports['jaksam_inventory']:setInventoryMaxWeight(1, 100)

-- Establece el peso máximo de un stash
exports['jaksam_inventory']:setInventoryMaxWeight('police_stash_1', 500)

-- Establece el maletero de un solo vehículo, encontrado por su matrícula
local trunkId = exports['jaksam_inventory']:getInventoryIdFromPlate("ABC 123", "trunk")
if trunkId then
    exports['jaksam_inventory']:setInventoryMaxWeight(trunkId, 200)
end
```

</CodeGroup>

### Parámetros

| Nombre | Tipo de dato | Descripción |
| --- | --- | --- |
| `inventoryId` | string \| number | El ID del inventario (ID de servidor de un jugador, ID de un stash o de un inventario de vehículo) |
| `maxWeight` | number | La nueva capacidad máxima de peso |

### Valor de retorno

| Nombre | Tipo de dato | Descripción |
| --- | --- | --- |
| `success` | boolean | True si el peso se estableció correctamente |

### Notas

- Solo cambia el inventario que pasas, los demás inventarios del mismo tipo mantienen su límite.
- El nuevo límite se guarda con el inventario y se mantiene después de un reinicio. Tiene prioridad sobre los límites del vehículo por modelo o clase y sobre el valor por defecto del tipo de inventario.
- En un vehículo con dueño el límite es permanente. En un vehículo de NPC dura mientras exista el vehículo.
- Un stash registrado con [Register stash](/es/jaksam-inventory/functions/server/register-stash) recibe de nuevo el `maxWeight` y el `maxSlots` de esa llamada cada vez que se ejecuta: pon los límites ahí. Un stash creado en el menú del juego recibe de nuevo los valores del menú cuando se guarda ahí.
