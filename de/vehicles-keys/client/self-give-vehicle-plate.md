---
title: "Fahrzeug-Kennzeichen selbst geben"
description: "Gib dir selbst die Schlüssel eines bestimmten Fahrzeug-Kennzeichens."
icon: "key"
---

Du kannst dieses Event nutzen, um dir selbst ein Fahrzeug-Kennzeichen zu geben, zum Beispiel bei Events, bei denen dein Framework ein Fahrzeug mit dem `/car`-Befehl spawnt.

```lua Event
TriggerServerEvent("vehicles_keys:selfGiveVehicleKeys", plate)
```

### Hinweis

Wenn du einen einfacheren Weg möchtest, dir selbst die Schlüssel des Fahrzeugs zu geben, das du gerade fährst, sieh dir [diese Seite](/de/vehicles-keys/client/self-give-current-vehicle-plate) an.

## Virtueller Schlüssel oder Item

Es gibt einen **temporären virtuellen** Schlüssel, nie ein Schlüssel-Item. Wenn der Spieler schon einen Schlüssel dieses Kennzeichens hat, wird er durch den temporären ersetzt: bei einem Auto, das ihm gehört, prüf es vorher mit [Prüfen, ob lokaler Spieler Kennzeichen besitzt](/de/vehicles-keys/client/get-if-local-player-owns-a-plate).

```lua
if not exports["vehicles_keys"]:doesPlayerOwnPlate(plate) then
    TriggerServerEvent("vehicles_keys:selfGiveVehicleKeys", plate)
end
```
