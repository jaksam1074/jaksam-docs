---
title: "Set weapons on body hidden"
description: "Versteckt oder zeigt die am Körper sichtbaren Waffen und Gegenstände des Spielers, für alle Spieler in der Nähe."
icon: "eye-slash"
---

Versteckt oder zeigt die Waffen und Gegenstände, die der Spieler am Körper trägt (siehe [Waffen am Körper sichtbar](/de/jaksam-inventory/guides/weapons-on-body)), für alle Spieler in der Nähe. Sie bleiben versteckt, bis du sie wieder zeigst oder der Spieler den Server verlässt, auch nach einem Respawn. Ein Gegenstand, der in den Armen getragen wird, ist nicht betroffen.

Praktisch für Zwischensequenzen, Kleidungsläden oder Skripte, mit denen ein Spieler verbergen kann, was er dabei hat.

<CodeGroup>

```lua Export
exports['jaksam_inventory']:setWeaponsOnBodyHidden(hidden)
```

```lua Example
-- Während einer Zwischensequenz verstecken
exports['jaksam_inventory']:setWeaponsOnBodyHidden(true)
-- ... Code der Zwischensequenz ...
exports['jaksam_inventory']:setWeaponsOnBodyHidden(false)

-- Mit einem Befehl zwischen versteckt und sichtbar wechseln
RegisterCommand('conceal', function()
    local hidden = exports['jaksam_inventory']:setWeaponsOnBodyHidden()
    print(hidden and 'Weapons hidden' or 'Weapons shown')
end)
```

</CodeGroup>

### Parameter

| Name | Datentyp | Beschreibung |
| --- | --- | --- |
| `hidden` | boolean \| nil | true versteckt sie, false zeigt sie wieder. Weglassen (nil), um zwischen beiden zu wechseln |

### Rückgabewert

| Name | Datentyp | Beschreibung |
| --- | --- | --- |
| `hidden` | boolean | true, falls sie nach dem Aufruf versteckt sind |

### Hinweise

Spieler, deren Charakter ein Tier ist, zeigen nie Waffen am Körper, auch ohne diesen Export.

Den gleichen Export gibt es auf dem Server: [Set weapons on body hidden](/de/jaksam-inventory/functions/server/set-weapons-on-body-hidden). Beide ändern denselben Wert, eine Seite kann also zeigen, was die andere versteckt hat.
