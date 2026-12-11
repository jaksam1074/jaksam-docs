---
title: "Set inventory max weight"
description: "Setzt die maximale Gewichtskapazität für ein Inventar."
icon: "weight-hanging"
---

Setzt die maximale Gewichtskapazität für ein Inventar.

<CodeGroup>

```lua Export
exports['jaksam_inventory']:setInventoryMaxWeight(inventoryId, maxWeight)
```

```lua Example
-- Maximales Gewicht des Spieler-Inventars setzen
exports['jaksam_inventory']:setInventoryMaxWeight(1, 100)

-- Maximales Gewicht eines Stashs setzen
exports['jaksam_inventory']:setInventoryMaxWeight('police_stash_1', 500)

-- Kofferraum eines einzelnen Fahrzeugs setzen, über sein Kennzeichen gefunden
local trunkId = exports['jaksam_inventory']:getInventoryIdFromPlate("ABC 123", "trunk")
if trunkId then
    exports['jaksam_inventory']:setInventoryMaxWeight(trunkId, 200)
end
```

</CodeGroup>

### Parameter

| Name | Datentyp | Beschreibung |
| --- | --- | --- |
| `inventoryId` | string \| number | Die Inventar-ID (Server-ID eines Spielers, ID eines Stashs oder eines Fahrzeuginventars) |
| `maxWeight` | number | Die neue maximale Gewichtskapazität |

### Rückgabewert

| Name | Datentyp | Beschreibung |
| --- | --- | --- |
| `success` | boolean | True, falls das Gewicht erfolgreich gesetzt wurde |

### Hinweise

- Nur das übergebene Inventar ändert sich, alle anderen Inventare desselben Typs behalten ihr Limit.
- Das neue Limit wird mit dem Inventar gespeichert und bleibt nach einem Neustart erhalten. Es hat Vorrang vor den Fahrzeuglimits nach Modell oder Klasse und vor dem Standardwert des Inventartyps.
- Bei einem Fahrzeug mit Besitzer ist das Limit dauerhaft. Bei einem NPC-Fahrzeug gilt es, solange das Fahrzeug existiert.
- Ein mit [Register stash](/de/jaksam-inventory/functions/server/register-stash) registrierter Stash bekommt bei jedem Aufruf wieder `maxWeight` und `maxSlots` dieses Aufrufs: Setze die Limits dort. Ein im Ingame-Menü erstellter Stash bekommt beim Speichern im Menü wieder die Werte des Menüs.
