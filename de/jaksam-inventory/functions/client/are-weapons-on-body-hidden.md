---
title: "Are weapons on body hidden"
description: "Gibt zurück, ob die Waffen am Körper des Spielers mit Set weapons on body hidden versteckt sind."
icon: "eye-slash"
---

Gibt zurück, ob die Waffen am Körper des Spielers mit [Set weapons on body hidden](/de/jaksam-inventory/functions/client/set-weapons-on-body-hidden) versteckt sind.

<CodeGroup>

```lua Export
exports['jaksam_inventory']:areWeaponsOnBodyHidden()
```

```lua Example
-- Vor dem Anzeigen eines Hinweises prüfen
if exports['jaksam_inventory']:areWeaponsOnBodyHidden() then
    print('Weapons hidden')
end
```

</CodeGroup>

### Parameter

Keine.

### Rückgabewert

| Name | Datentyp | Beschreibung |
| --- | --- | --- |
| `hidden` | boolean | true, falls sie versteckt sind, sonst false |
