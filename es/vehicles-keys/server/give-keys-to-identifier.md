---
title: "Give keys to identifier"
description: "Da llaves de vehículo a un identifier de jugador del lado servidor."
icon: "key"
---

```lua Export
exports["vehicles_keys"]:giveVehicleKeysToIdentifier(identifier, plate, type)
```

### Parámetros

| Nombre         | Tipo de dato         | Descripción                                                                                                  |
| ------------ | ------------------ | ------------------------------------------------------------------------------------------------------------- |
| `identifier` | string              | El identifier/licencia del jugador objetivo                                                                            |
| `plate`      | string              | La placa del vehículo                                                                                               |
| `type`       | string (optional)  | El tipo de vehículo. Por defecto `"temporary"`. Tipos disponibles: `"temporary"`, `"owned"`, `"other_player"`          |

## Ejemplo

```lua
RegisterNetEvent("vehicle_shop:playerBoughtVehicle", function(playerId, plate)
    local xPlayer = ESX.GetPlayerFromId(playerId)
    local identifier = xPlayer.identifier

    exports["vehicles_keys"]:giveVehicleKeysToIdentifier(identifier, plate, "owned")
end)
```

### Tipos de llave

| Tipo | Qué recibe el jugador |
|---|---|
| `"temporary"` | Una llave que aparece como **Temporal** en la lista de llaves. Desaparece tras un reinicio |
| `"owned"` | Una llave que aparece como **Tuya**: el jugador puede dar copias y cambiar la cerradura. No se guarda: tras un reinicio solo vuelve si el coche está en `owned_vehicles` / `player_vehicles` |
| `"other_player"` | Una llave que aparece como **Copia**, como una copia dada por el dueño. Desaparece tras un reinicio |

## Llave virtual u objeto

Esto da una llave **virtual**, nunca un objeto llave, también con [Las llaves son objetos del inventario](/es/vehicles-keys/guides/keys-as-items) activado.
