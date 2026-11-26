---
title: "Schlüssel-Emulator benutzt"
description: "Wird server-seitig nach jedem Versuch mit dem Schlüssel-Emulator ausgelöst, wenn er ein Auto öffnet und wenn er scheitert."
icon: "walkie-talkie"
---

Wird nach jedem Versuch mit dem [Schlüssel-Emulator](/de/vehicles-keys/guides/key-emulator) ausgelöst: einmal mit `success = true`, wenn er das Auto öffnet, und einmal mit `success = false` für jeden Fehlversuch.

```lua Event
AddEventHandler("vehicles_keys:playerUsedKeyEmulator", function(playerId, vehicleNetId, success)

end)
```

### Parameter

| Name           | Datentyp | Beschreibung                                                 |
| -------------- | --------- | ------------------------------------------------------------ |
| `playerId`     | integer   | Server-ID des Diebs                                          |
| `vehicleNetId` | integer   | Netzwerk-ID des Autos                                        |
| `success`      | boolean   | `true`: die Türen sind aufgegangen. `false`: ein Fehlversuch |

## Beispiel

```lua
AddEventHandler("vehicles_keys:playerUsedKeyEmulator", function(playerId, vehicleNetId, success)
    if(not success) then return end

    local vehicle = NetworkGetEntityFromNetworkId(vehicleNetId)
    local plate = GetVehicleNumberPlateText(vehicle)

    print(GetPlayerName(playerId) .. " opened the car " .. plate .. " with a key emulator")
end)
```

<Note>
  Der Emulator öffnet nur die Türen: der Dieb muss das Auto danach noch kurzschließen. Wann das passiert, erfährst du unter [Spieler hat Fahrzeug kurzgeschlossen](/de/vehicles-keys/server/player-hotwired-a-vehicle).
</Note>
