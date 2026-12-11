---
title: "Set inventory max slots"
description: "Establece el número máximo de slots de un solo inventario."
icon: "table-cells"
---

Establece el número máximo de slots de un solo inventario.

<CodeGroup>

```lua Export
exports['jaksam_inventory']:setInventoryMaxSlots(inventoryId, maxSlots)
```

```lua Example
-- Establece los slots del inventario del jugador
exports['jaksam_inventory']:setInventoryMaxSlots(1, 40)

-- Establece los slots de un stash
exports['jaksam_inventory']:setInventoryMaxSlots('police_stash_1', 80)

-- Establece el maletero de un solo vehículo, encontrado por su matrícula
local trunkId = exports['jaksam_inventory']:getInventoryIdFromPlate("ABC 123", "trunk")
if trunkId then
    exports['jaksam_inventory']:setInventoryMaxSlots(trunkId, 60)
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

### Ejemplo completo

Un comando de admin que cambia solo el maletero del vehículo en el que estás sentado. Los demás vehículos mantienen su maletero.

```lua
-- /trunksize 200 60: peso máximo 200 y 60 slots solo para este maletero
RegisterCommand("trunksize", function(source, args)
    -- El vehículo en el que está sentado el jugador
    local vehicle = GetVehiclePedIsIn(GetPlayerPed(source), false)
    if vehicle == 0 then return end

    -- El ID del inventario del maletero, a partir de la matrícula
    local plate = GetVehicleNumberPlateText(vehicle)
    local trunkId = exports['jaksam_inventory']:getInventoryIdFromPlate(plate, "trunk")
    if not trunkId then return end

    exports['jaksam_inventory']:setInventoryMaxWeight(trunkId, tonumber(args[1]))
    exports['jaksam_inventory']:setInventoryMaxSlots(trunkId, tonumber(args[2]))
end, true)
```

### Parámetros

| Nombre | Tipo de dato | Descripción |
| --- | --- | --- |
| `inventoryId` | string \| number | El ID del inventario (ID de servidor de un jugador, ID de un stash o de un inventario de vehículo) |
| `maxSlots` | number | El nuevo número de slots, como mínimo 1 |

### Valor de retorno

| Nombre | Tipo de dato | Descripción |
| --- | --- | --- |
| `success` | boolean | True si los slots se establecieron, false si no se encontró el inventario o el número no es válido |

### Notas

- Solo cambia el inventario que pasas, los demás inventarios del mismo tipo mantienen su límite.
- El nuevo límite se guarda con el inventario y se mantiene después de un reinicio. Tiene prioridad sobre los límites del vehículo por modelo o clase y sobre el valor por defecto del tipo de inventario.
- En un vehículo con dueño el límite es permanente. En un vehículo de NPC dura mientras exista el vehículo.
- Un stash registrado con [Register stash](/es/jaksam-inventory/functions/server/register-stash) recibe de nuevo el `maxWeight` y el `maxSlots` de esa llamada cada vez que se ejecuta: pon los límites ahí. Un stash creado en el menú del juego recibe de nuevo los valores del menú cuando se guarda ahí.
- Cuando la hotbar se usa como cinturón, el número cuenta también la fila del cinturón, como el valor que devuelve [Get inventory max slots](/es/jaksam-inventory/functions/server/get-inventory-max-slots).
