---
title: "Set inventory max slots"
description: "Setzt die maximale Anzahl an Slots für ein einzelnes Inventar."
icon: "table-cells"
---

Setzt die maximale Anzahl an Slots für ein einzelnes Inventar.

<CodeGroup>

```lua Export
exports['jaksam_inventory']:setInventoryMaxSlots(inventoryId, maxSlots)
```

```lua Example
-- Slots des Spieler-Inventars setzen
exports['jaksam_inventory']:setInventoryMaxSlots(1, 40)

-- Slots eines Stashs setzen
exports['jaksam_inventory']:setInventoryMaxSlots('police_stash_1', 80)

-- Kofferraum eines einzelnen Fahrzeugs setzen, über sein Kennzeichen gefunden
local trunkId = exports['jaksam_inventory']:getInventoryIdFromPlate("ABC 123", "trunk")
if trunkId then
    exports['jaksam_inventory']:setInventoryMaxSlots(trunkId, 60)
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

### Vollständiges Beispiel

Ein Admin-Befehl, der nur den Kofferraum des Fahrzeugs ändert, in dem du sitzt. Alle anderen Fahrzeuge behalten ihren Kofferraum.

```lua
-- /trunksize 200 60: maximales Gewicht 200 und 60 Slots nur für diesen Kofferraum
RegisterCommand("trunksize", function(source, args)
    -- Das Fahrzeug, in dem der Spieler sitzt
    local vehicle = GetVehiclePedIsIn(GetPlayerPed(source), false)
    if vehicle == 0 then return end

    -- Die Inventar-ID des Kofferraums, über das Kennzeichen
    local plate = GetVehicleNumberPlateText(vehicle)
    local trunkId = exports['jaksam_inventory']:getInventoryIdFromPlate(plate, "trunk")
    if not trunkId then return end

    exports['jaksam_inventory']:setInventoryMaxWeight(trunkId, tonumber(args[1]))
    exports['jaksam_inventory']:setInventoryMaxSlots(trunkId, tonumber(args[2]))
end, true)
```

### Parameter

| Name | Datentyp | Beschreibung |
| --- | --- | --- |
| `inventoryId` | string \| number | Die Inventar-ID (Server-ID eines Spielers, ID eines Stashs oder eines Fahrzeuginventars) |
| `maxSlots` | number | Die neue Anzahl an Slots, mindestens 1 |

### Rückgabewert

| Name | Datentyp | Beschreibung |
| --- | --- | --- |
| `success` | boolean | True, falls die Slots gesetzt wurden, false, falls das Inventar nicht gefunden wurde oder die Zahl ungültig ist |

### Hinweise

- Nur das übergebene Inventar ändert sich, alle anderen Inventare desselben Typs behalten ihr Limit.
- Das neue Limit wird mit dem Inventar gespeichert und bleibt nach einem Neustart erhalten. Es hat Vorrang vor den Fahrzeuglimits nach Modell oder Klasse und vor dem Standardwert des Inventartyps.
- Bei einem Fahrzeug mit Besitzer ist das Limit dauerhaft. Bei einem NPC-Fahrzeug gilt es, solange das Fahrzeug existiert.
- Ein mit [Register stash](/de/jaksam-inventory/functions/server/register-stash) registrierter Stash bekommt bei jedem Aufruf wieder `maxWeight` und `maxSlots` dieses Aufrufs: Setze die Limits dort. Ein im Ingame-Menü erstellter Stash bekommt beim Speichern im Menü wieder die Werte des Menüs.
- Wenn die Hotbar als Gürtel benutzt wird, zählt die Zahl die Gürtelreihe mit, wie der Wert von [Get inventory max slots](/de/jaksam-inventory/functions/server/get-inventory-max-slots).
