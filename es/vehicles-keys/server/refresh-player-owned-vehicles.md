---
title: "Refresh player owned vehicles"
description: "Actualiza la lista de vehículos propios de un jugador del lado servidor, por ejemplo después de una compra."
icon: "rotate"
---

Usar este export (desde el lado servidor) actualizará la lista de vehículos propios del jugador (desde `owned_vehicles` en ESX o `player_vehicles` en QBCore).

```lua Export
exports["vehicles_keys"]:refreshPlayerOwnedVehicles(playerId, instantly)
```

### Parámetros

| Nombre        | Tipo de dato | Descripción                                                                                                                    |
| ----------- | --------- | ---------------------------------------------------------------------------------------------------------------------------------- |
| `playerId`  | integer   | El ID de servidor del jugador                                                                                                                  |
| `instantly` | boolean   | Opcional. Por defecto, espera 2 segundos antes de actualizar. Si sabes con certeza que lo necesitas al instante, pasa `true`, de lo contrario puede omitirse. |

### Ejemplo

```lua
RegisterNetEvent("vehicle_shop:playerBoughtVehicle", function(playerId, plate)
    -- Esto actualizará los vehículos propios del jugador después de comprar un vehículo (solo un ejemplo)

    exports["vehicles_keys"]:refreshPlayerOwnedVehicles(playerId)
end)
```

## Llave virtual u objeto

Las llaves de los coches propios siempre son **virtuales**, también con [Las llaves son objetos del inventario](/es/vehicles-keys/guides/keys-as-items) activado. Nadie las puede robar.

<Tip>
  Con `CONTINUOUSLY_REFRESH_PLAYERS_OWNED_VEHICLES = true` (por defecto, en `integrations/sv_integrations.lua`) un coche añadido a la tabla recibe sus llaves solo en 1 a 3 segundos. Este export sigue haciendo falta cuando un coche cambia de dueño, porque la fila de la tabla se cambia, no se añade. Consulta [Garajes y concesionarios](/es/vehicles-keys/integrations/garages-and-dealerships).
</Tip>
