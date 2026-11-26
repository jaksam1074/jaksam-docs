---
title: "Kurzschließen bei gekauftem Fahrzeug beheben"
description: "Ein Spieler muss ein Auto kurzschließen, das er gerade gekauft hat: warum das passiert und die Zeile für das Autohaus"
icon: "wrench"
---

Ein Spieler kauft ein Auto und das Script verlangt, dass er es kurzschließt: Vehicles Keys weiß noch nicht, dass das Auto ihm gehört.

## Prüf zuerst das hier

<Steps>
  <Step title="Ist die automatische Beobachtung an?">
    In `vehicles_keys/integrations/sv_integrations.lua` muss `CONTINUOUSLY_REFRESH_PLAYERS_OWNED_VEHICLES` auf `true` stehen (der Standard). Dann bekommt jedes Auto, das ein Autohaus in `owned_vehicles` oder `player_vehicles` speichert, seine Schlüssel in 1 bis 3 Sekunden, ohne dass du eine Zeile hinzufügen musst.
  </Step>
  <Step title="Speichert das Autohaus das Auto in der Datenbank?">
    Ein Auto, das nicht gespeichert wird (ein Mietwagen, eine Probefahrt), bekommt nie von selbst Schlüssel. Gib einen temporären Schlüssel, siehe [Garagen und Autohäuser](/de/vehicles-keys/integrations/garages-and-dealerships#die-zeilen).
  </Step>
  <Step title="Gibt das Autohaus die Schlüssel eines anderen Scripts?">
    Zeilen mit `vehiclekeys`, `GiveKeys` oder `SetOwner` müssen ersetzt werden. Die fertigen Anleitungen für **esx_vehicleshop**, **qb-vehicleshop**, **qb-garages**, **qbx_vehicleshop** und **qbx_garages** stehen unter [Garagen und Autohäuser](/de/vehicles-keys/integrations/garages-and-dealerships).
  </Step>
</Steps>

## Generisches Script

Musst du ein Fahrzeug direkt nach dem Kauf kurzschließen, füge [diese Zeile](/de/vehicles-keys/server/refresh-player-owned-vehicles) zu deinem Script hinzu, nachdem das Fahrzeug zur Tabelle `owned_vehicles` / `player_vehicles` (je nach Framework) hinzugefügt wurde:

```lua
exports["vehicles_keys"]:refreshPlayerOwnedVehicles(playerId)
```

Client-seitig macht [dieses Event](/de/vehicles-keys/client/refresh-self-owned-vehicles) dasselbe:

```lua
TriggerServerEvent("vehicles_keys:refreshMineOwnedVehicles")
```

## Andere Autohäuser

Die Anleitungen unten wurden mit Screenshots dieser Autohäuser gemacht. Wenn deine Datei anders aussieht (eine neuere Version), folge der [generischen Anleitung](#generisches-script): die Zeile ist immer dieselbe, nur ihre Stelle ändert sich.

## esx_advancedvehicleshop

Gehe zu `esx_advancedvehicleshop/server/main.lua` und suche nach folgendem Code:

<Frame>
  ![esx_advancedvehicleshop before](/images/esx_advancedvehicleshop_before.png)
</Frame>

Und füge diese Zeile hinzu:

```lua
exports["vehicles_keys"]:refreshPlayerOwnedVehicles(source)
```

<Frame>
  ![esx_advancedvehicleshop after](/images/esx_advancedvehicleshop_after.png)
</Frame>

## okokVehicleShop

Gehe zu `okokVehicleShop/sv_utils.lua` und suche nach folgendem Code:

<Frame>
  ![okokVehicleShop before](/images/okokVehicleShop_before.png)
</Frame>

Und füge diese Zeile hinzu:

```lua
exports["vehicles_keys"]:refreshPlayerOwnedVehicles(_source)
```

<Frame>
  ![okokVehicleShop after](/images/okokVehicleShop_after.png)
</Frame>

## s4-vehicleshop

Gehe zu `s4-vehicleshop/server.lua` und suche nach folgendem Code:

<Frame>
  ![s4-vehicleshop before](/images/s4-vehicleshop_before.png)
</Frame>

Und füge folgenden Code hinzu:

```lua
SetTimeout(1000, function()
    exports["vehicles_keys"]:refreshPlayerOwnedVehicles(src)
end)
```

<Frame>
  ![s4-vehicleshop after](/images/s4-vehicleshop_after.png)
</Frame>

<Note>
  Dieser Code funktioniert sowohl für _oxmysql_ als auch für _ghmattimysql_.
</Note>

## t1ger_dealerships

### Erster Schritt

Gehe zu `t1ger_dealerships/server/main.lua` und füge folgende Zeile unterhalb **aller** Vorkommen (mehr als eins) des im Beispiel gezeigten Codes hinzu:

```lua
exports['t1ger_keys']:UpdateKeysToDatabase(props.plate, true)
```

<Frame>
  ![t1ger_dealerships before](/images/t1ger_dealerships_before.png)
</Frame>

Füge folgende Zeile hinzu:

```lua
exports["vehicles_keys"]:refreshPlayerOwnedVehicles(xPlayer.source)
```

<Frame>
  ![t1ger_dealerships after](/images/t1ger_dealerships_after.png)
</Frame>

### Zweiter Schritt

Gehe zu `t1ger_dealerships/server/main.lua` (die gleiche Datei wie zuvor) und suche nach folgendem Code:

<Frame>
  ![t1ger_dealerships2 before](/images/t1ger_dealerships2_before.png)
</Frame>

Füge folgende Zeile hinzu:

```lua
exports["vehicles_keys"]:refreshPlayerOwnedVehicles(xPlayer.source)
```

<Frame>
  ![t1ger_dealerships2 after](/images/t1ger_dealerships2_after.png)
</Frame>
