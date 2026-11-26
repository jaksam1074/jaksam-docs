---
title: "Schlüssel an Identifier geben"
description: "Gibt server-seitig Fahrzeugschlüssel an einen Spieler-Identifier."
icon: "key"
---

```lua Export
exports["vehicles_keys"]:giveVehicleKeysToIdentifier(identifier, plate, type)
```

### Parameter

| Name         | Datentyp         | Beschreibung                                                                                                  |
| ------------ | ------------------ | ------------------------------------------------------------------------------------------------------------- |
| `identifier` | string              | Der Identifier/die Lizenz des Ziel-Spielers                                                                            |
| `plate`      | string              | Das Fahrzeug-Kennzeichen                                                                                               |
| `type`       | string (optional)  | Der Fahrzeugtyp. Standardmäßig `"temporary"`. Verfügbare Typen: `"temporary"`, `"owned"`, `"other_player"`          |

## Beispiel

```lua
RegisterNetEvent("vehicle_shop:playerBoughtVehicle", function(playerId, plate)
    local xPlayer = ESX.GetPlayerFromId(playerId)
    local identifier = xPlayer.identifier

    exports["vehicles_keys"]:giveVehicleKeysToIdentifier(identifier, plate, "owned")
end)
```

### Schlüsseltypen

| Typ | Was der Spieler bekommt |
|---|---|
| `"temporary"` | Einen Schlüssel, der in der Schlüsselliste als **Temporär** angezeigt wird. Nach einem Neustart ist er weg |
| `"owned"` | Einen Schlüssel, der als **Eigenes** angezeigt wird: der Spieler kann Kopien geben und das Schloss wechseln. Er wird nicht gespeichert: nach einem Neustart kommt er nur zurück, wenn das Auto in `owned_vehicles` / `player_vehicles` steht |
| `"other_player"` | Einen Schlüssel, der als **Kopie** angezeigt wird, wie eine Kopie vom Besitzer. Nach einem Neustart ist er weg |

## Virtueller Schlüssel oder Item

Das gibt einen **virtuellen** Schlüssel, nie ein Schlüssel-Item, auch mit [Schlüssel sind Inventargegenstände](/de/vehicles-keys/guides/keys-as-items).
