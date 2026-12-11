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
