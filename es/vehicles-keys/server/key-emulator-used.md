---
title: "Key emulator used"
description: "Se activa del lado servidor después de cada intento del emulador de llave, cuando abre un coche y cuando falla."
icon: "walkie-talkie"
---

Se activa después de cada intento del [emulador de llave](/es/vehicles-keys/guides/key-emulator): una vez con `success = true` cuando abre el coche, y una vez con `success = false` por cada fallo.

```lua Event
AddEventHandler("vehicles_keys:playerUsedKeyEmulator", function(playerId, vehicleNetId, success)

end)
```

### Parámetros

| Nombre         | Tipo de dato | Descripción                                                  |
| -------------- | --------- | ------------------------------------------------------------ |
| `playerId`     | integer   | ID de servidor del ladrón                                       |
| `vehicleNetId` | integer   | ID de red del coche                                        |
| `success`      | boolean   | `true`: las puertas se abrieron. `false`: un intento fallido              |

## Ejemplo

```lua
AddEventHandler("vehicles_keys:playerUsedKeyEmulator", function(playerId, vehicleNetId, success)
    if(not success) then return end

    local vehicle = NetworkGetEntityFromNetworkId(vehicleNetId)
    local plate = GetVehicleNumberPlateText(vehicle)

    print(GetPlayerName(playerId) .. " opened the car " .. plate .. " with a key emulator")
end)
```

<Note>
  El emulador solo abre las puertas: al coche todavía hay que hacerle el puente. Para saber cuándo pasa, consulta [Player hotwired a vehicle](/es/vehicles-keys/server/player-hotwired-a-vehicle).
</Note>
