---
title: "Get inventory max weight"
description: "Gibt das maximale Gewicht zurück, das ein Inventar tragen kann."
icon: "scale-balanced"
---

Gibt das maximale Gewicht zurück, das ein Inventar tragen kann.

<CodeGroup>

```lua Export
exports['jaksam_inventory']:getInventoryMaxWeight(inventoryId)
```

```lua Example
-- Aktuelle Limits eines Kofferraums lesen
local trunkId = exports['jaksam_inventory']:getInventoryIdFromPlate("ABC 123", "trunk")
if trunkId then
    local maxWeight = exports['jaksam_inventory']:getInventoryMaxWeight(trunkId)
    local maxSlots = exports['jaksam_inventory']:getInventoryMaxSlots(trunkId)
    print(maxWeight, maxSlots)
end
```

</CodeGroup>

### Welche Inventar-ID übergeben

| Inventar | ID | Woher du sie bekommst |
| --- | --- | --- |
| Spieler | `1` | Die Server-ID des Spielers, `source` in einem Server-Event oder Befehl |
| Stash aus deinem Script | `police_evidence` | Die `id`, die du an [Register stash](/de/jaksam-inventory/functions/server/register-stash) übergeben hast, oder der Wert, den es zurückgibt |
| Im Spiel erstellter Stash | `stash_42ABC` | Die Spalte `id` der Tabelle `jaksam_inventory_stashes` |
| Kofferraum oder Handschuhfach | `vehicle:abc_123:...:trunk` | [Get inventory ID from plate](/de/jaksam-inventory/functions/server/get-inventory-id-from-plate) mit dem Kennzeichen und `"trunk"` oder `"glovebox"` |

<Warning>
  Schreibe eine Fahrzeug-ID nicht von Hand: Sie enthält das Kennzeichen in gespeicherter Form und den Modell-Hash. Hole sie immer über das Kennzeichen mit Get inventory ID from plate, das funktioniert auch, wenn das Fahrzeug in einer Garage steht.
</Warning>

### Parameter

| Name | Datentyp | Beschreibung |
| --- | --- | --- |
| `inventoryId` | string \| number | Die Inventar-ID (Server-ID eines Spielers, ID eines Stashs oder eines Fahrzeuginventars) |

### Rückgabewert

| Name | Datentyp | Beschreibung |
| --- | --- | --- |
| `maxWeight` | number | Das maximale Gewicht, 0, falls das Inventar nicht gefunden wurde |

### Hinweise

Das Limit wird in dieser Reihenfolge bestimmt:

1. Das Limit, das für dieses Inventar mit dem Set-Export oder in den Stash-Optionen gesetzt wurde
2. Bei Kofferraum oder Handschuhfach das Limit des Fahrzeugmodells oder der Fahrzeugklasse
3. Der Standardwert des Inventartyps in der Config
4. 30, wenn nichts davon gesetzt ist
