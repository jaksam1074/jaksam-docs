---
title: "Are weapons on body hidden"
description: "Gibt zurück, ob die Waffen am Körper eines Spielers mit Set weapons on body hidden versteckt sind."
icon: "eye-slash"
---

Gibt zurück, ob die Waffen am Körper eines Spielers mit [Set weapons on body hidden](/de/jaksam-inventory/functions/server/set-weapons-on-body-hidden) versteckt sind.

<CodeGroup>

```lua Export
exports['jaksam_inventory']:areWeaponsOnBodyHidden(playerId)
```

```lua Example
-- Vor dem Anzeigen eines Hinweises prüfen
if exports['jaksam_inventory']:areWeaponsOnBodyHidden(playerId) then
    print('Weapons hidden')
end
```

</CodeGroup>

### Parameter

| Name | Datentyp | Beschreibung |
| --- | --- | --- |
| `playerId` | number | Die Server-ID des Spielers |

### Rückgabewert

| Name | Datentyp | Beschreibung |
| --- | --- | --- |
| `hidden` | boolean | true, falls sie versteckt sind, sonst false |
