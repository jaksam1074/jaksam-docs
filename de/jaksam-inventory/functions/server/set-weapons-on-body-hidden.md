---
title: "Set weapons on body hidden"
description: "Versteckt oder zeigt die am Körper sichtbaren Waffen und Gegenstände eines Spielers, für alle Spieler in der Nähe."
icon: "eye-slash"
---

Versteckt oder zeigt die Waffen und Gegenstände, die ein Spieler am Körper trägt (siehe [Waffen am Körper sichtbar](/de/jaksam-inventory/guides/weapons-on-body)), für alle Spieler in der Nähe. Sie bleiben versteckt, bis du sie wieder zeigst oder der Spieler den Server verlässt, auch nach einem Respawn. Ein Gegenstand, der in den Armen getragen wird, ist nicht betroffen.

Praktisch, wenn der Server entscheidet, zum Beispiel solange ein Spieler in einem Kleidungsladen oder einer Umkleide für Dienstkleidung ist.

<CodeGroup>

```lua Export
exports['jaksam_inventory']:setWeaponsOnBodyHidden(playerId, hidden)
```

```lua Example
-- Die Waffen eines Spielers verstecken, solange er in einem Kleidungsladen ist
exports['jaksam_inventory']:setWeaponsOnBodyHidden(playerId, true)
-- ... der Spieler verlässt den Laden ...
exports['jaksam_inventory']:setWeaponsOnBodyHidden(playerId, false)

-- Zwischen versteckt und sichtbar wechseln
local hidden = exports['jaksam_inventory']:setWeaponsOnBodyHidden(playerId)
```

</CodeGroup>

### Parameter

| Name | Datentyp | Beschreibung |
| --- | --- | --- |
| `playerId` | number | Die Server-ID des Spielers |
| `hidden` | boolean \| nil | true versteckt sie, false zeigt sie wieder. Weglassen (nil), um zwischen beiden zu wechseln |

### Rückgabewert

| Name | Datentyp | Beschreibung |
| --- | --- | --- |
| `hidden` | boolean | true, falls sie nach dem Aufruf versteckt sind |

### Hinweise

Spieler, deren Charakter ein Tier ist, zeigen nie Waffen am Körper, auch ohne diesen Export.

Den gleichen Export gibt es auf dem Client: [Set weapons on body hidden](/de/jaksam-inventory/functions/client/set-weapons-on-body-hidden). Beide ändern denselben Wert, eine Seite kann also zeigen, was die andere versteckt hat.
