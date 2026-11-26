---
title: "Schlüssel kopiert"
description: "Wird server-seitig ausgelöst, wenn ein Dieb den Schlüssel eines Autos mit dem Schlüssel-Programmierer kopiert."
icon: "clone"
---

Wird ausgelöst, wenn ein Dieb eine Kopie mit dem [Schlüssel-Programmierer](/de/vehicles-keys/guides/key-cloning) fertigstellt. Der Rohling ist schon verbraucht und die Kopie schon gegeben.

```lua Event
AddEventHandler("vehicles_keys:keyCloned", function(playerId, plate, vehicleNetId, isItem)

end)
```

### Parameter

| Name           | Datentyp | Beschreibung                                                                                        |
| -------------- | --------- | --------------------------------------------------------------------------------------------------- |
| `playerId`     | integer   | Server-ID des Diebs                                                                                 |
| `plate`        | string    | Kennzeichen des Autos, ohne Leerzeichen am Rand und in Großbuchstaben                               |
| `vehicleNetId` | integer   | Netzwerk-ID des Autos                                                                               |
| `isItem`       | boolean   | `true`: die Kopie ist ein Schlüssel-Item ([Schlüssel als Items](/de/vehicles-keys/guides/keys-as-items) an). `false`: ein virtueller Schlüssel |

## Beispiel

```lua
AddEventHandler("vehicles_keys:keyCloned", function(playerId, plate, vehicleNetId, isItem)
    print(GetPlayerName(playerId) .. " copied the key of " .. plate .. (isItem and " (key item)" or " (virtual key)"))
end)
```

<Note>
  Eine Kopie eines Spielerautos funktioniert, bis der Besitzer das Schloss wechselt. Eine Kopie eines Autos ohne Besitzer funktioniert bis zum nächsten Neustart.
</Note>
