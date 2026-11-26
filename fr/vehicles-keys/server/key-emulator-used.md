---
title: "Key emulator used"
description: "Se déclenche côté serveur après chaque essai de l'émulateur de clé, quand il ouvre une voiture et quand il rate."
icon: "walkie-talkie"
---

Se déclenche après chaque essai de l'[émulateur de clé](/fr/vehicles-keys/guides/key-emulator) : une fois avec `success = true` quand il ouvre la voiture, et une fois avec `success = false` pour chaque raté.

```lua Event
AddEventHandler("vehicles_keys:playerUsedKeyEmulator", function(playerId, vehicleNetId, success)

end)
```

### Paramètres

| Nom            | Type de donnée | Description                                                  |
| -------------- | --------- | ------------------------------------------------------------ |
| `playerId`     | integer   | ID serveur du voleur                                         |
| `vehicleNetId` | integer   | ID réseau de la voiture                                      |
| `success`      | boolean   | `true` : les portes se sont ouvertes. `false` : un essai raté |

## Exemple

```lua
AddEventHandler("vehicles_keys:playerUsedKeyEmulator", function(playerId, vehicleNetId, success)
    if(not success) then return end

    local vehicle = NetworkGetEntityFromNetworkId(vehicleNetId)
    local plate = GetVehicleNumberPlateText(vehicle)

    print(GetPlayerName(playerId) .. " opened the car " .. plate .. " with a key emulator")
end)
```

<Note>
  L'émulateur ouvre seulement les portes : le voleur doit encore démarrer la voiture aux fils. Pour savoir quand ça arrive, consulte [Player hotwired a vehicle](/fr/vehicles-keys/server/player-hotwired-a-vehicle).
</Note>
