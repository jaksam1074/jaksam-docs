---
title: "Set jaksam weapon wheel"
description: "Aktiviert oder deaktiviert das jaksam-Waffenrad zur Laufzeit."
icon: "circle-dot"
---

Aktiviert oder deaktiviert das jaksam-Waffenrad zur Laufzeit, für den Spieler, bei dem es ausgeführt wird. Nützlich, wenn Spieler in bestimmten Situationen (Cutscenes, Minigames usw.) nicht über das Rad die Waffe wechseln können sollen.

<CodeGroup>

```lua Export
exports['jaksam_inventory']:setJaksamWeaponWheel(state)
```

```lua Example
-- jaksam-Waffenrad während einer Cutscene deaktivieren
exports['jaksam_inventory']:setJaksamWeaponWheel(false)
-- ... Cutscene-Code ...
exports['jaksam_inventory']:setJaksamWeaponWheel(true) -- Danach wieder aktivieren
```

</CodeGroup>

### Parameter

| Name | Datentyp | Beschreibung |
| --- | --- | --- |
| `state` | boolean \| nil | Bei true wird das jaksam-Waffenrad aktiviert. Bei false wird es deaktiviert und sofort geschlossen, falls es offen ist. Bei nil wird der aktuelle interne Zustand verwendet |

### Rückgabewert

Keiner.

## Das jaksam-Waffenrad

Das Rad funktioniert wie das von GTA: Spieler **halten TAB**, zeigen auf einen Sektor und lassen los, um diese Waffe in die Hand zu nehmen. Ein **kurzes Tippen** auf TAB zeigt weiterhin die Hotbar.

- **Ein Sektor pro Klasse**: Pistolen, MPs, Gewehre, Schrotflinten, Scharfschützen, Schwer, Nahkampf, Wurfwaffen. Mit dem Mausrad oder den Pfeiltasten wechseln Spieler zwischen den Waffen einer Klasse
- **Die Mitte** zeigt die Patronen im Magazin im Verhältnis zu seiner echten Größe, die Reserve, die der Spieler dabeihat, die Haltbarkeit und die Aufsätze
- **Fäuste** sind die erste Wahl im Sektor Nahkampf: wer sie wählt, steckt die Waffe weg
- Mit eingeschaltetem [Schnellnutzungsrad](/de/jaksam-inventory/guides/quick-use-wheel) wechseln **Q** und **E** zu einem zweiten Tab mit Essen, Getränken und Heilgegenständen

Es ist **standardmäßig aus**. Schalte es unter `/inventory` → **Einstellungen** → **Waffen** ein:

| Option | Standard | Was sie macht |
|---|---|---|
| **Waffenrad aktivieren** | Aus | Spieler halten TAB, um eine Waffe aus dem Rad zu wählen |
| **Waffen nach Klasse gruppieren, wie in GTA** | An | Ein Sektor pro Klasse. Aus: ein Sektor pro Waffe |
| **Haltezeit zum Öffnen des Rads (Millisekunden)** | 200 | Wie lange Spieler die Taste halten, bevor sich das Rad öffnet, von 100 bis 1000. Ein kürzerer Druck zeigt die Hotbar |

### Tastenbelegung

Spieler können die Tasten unter **Pausenmenü** → **Einstellungen** → **Tastenbelegung** → **FiveM** ändern:

- **Waffenrad (halten)**, standardmäßig TAB. Die Belegung hat seit Version 2.0 einen neuen Namen: Spieler, die das alte "Open Weapon Wheel (Test)" geändert hatten, belegen die neue einmal neu
- **Zur vorherigen Waffe wechseln**, nur solange das Rad aktiviert ist. Es hat keine Taste, außer du setzt `client.weaponWheel.quickSwapKey` in `jaksam_inventory_data/current_config.json`, zum Beispiel `"x"`

<Note>
  `setJaksamWeaponWheel(false)` stoppt nur das Waffenrad. Ein Spieler, der eine Taste auf das Schnellnutzungsrad gelegt hat, kann dieses weiterhin öffnen.
</Note>
