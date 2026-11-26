---
title: "Garagen und Autohäuser"
icon: "warehouse"
description: "Sorg dafür, dass Garagen und Autohäuser die richtigen Schlüssel geben: was von selbst funktioniert und die Zeile für esx_vehicleshop, qb-vehicleshop, qb-garages, qbx_vehicleshop und qbx_garages"
---

## Wie eigene Autos ihre Schlüssel bekommen

Die Schlüssel eines Autos, das einem Spieler **gehört**, kommen aus der Datenbank: `owned_vehicles` bei ESX, `player_vehicles` bei QBCore und Qbox. Vehicles Keys liest diese Tabelle beim Start und **beobachtet sie** danach: wenn ein Autohaus ein neues Auto für einen Spieler speichert, bekommt der Spieler die Schlüssel **in etwa 1 bis 3 Sekunden**, ohne dass du eine Zeile hinzufügen musst.

Deshalb funktionieren die meisten Garagen und Autohäuser ohne Änderungen:

- **Ein Auto aus der Garage holen**: das Auto ist schon in der Datenbank, seine Schlüssel gibt es schon. Nichts zu tun
- **Ein Auto kaufen**: das Autohaus speichert das Auto, die Schlüssel kommen von selbst

<Note>
  Die Beobachtung ist an, wenn `CONTINUOUSLY_REFRESH_PLAYERS_OWNED_VEHICLES = true` in `vehicles_keys/integrations/sv_integrations.lua` steht (der Standard). Wenn du sie ausgeschaltet hast, füge die Zeilen dieser Seite in jedes Autohaus ein.
</Note>

## Schon integriert

Diese Scripts geben die Schlüssel von selbst, nichts zu tun:

| Script | Was es macht |
|---|---|
| **Jobs Creator** | Seine Garagen geben die Schlüssel jedes Fahrzeugs, das sie spawnen |
| **Dealerships Creator** | Gibt die Schlüssel der gekauften Autos und schaltet das Kurzschließen im Ausstellungsraum aus |
| **Doors Creator** | Teilt sich den Dietrich: die nächste Tür oder das nächste Auto wird geknackt |

## Wann du eine Zeile brauchst

| Dein Script... | Was schiefgeht | Die Lösung |
|---|---|---|
| Schickt das alte Event `vehiclekeys:client:SetOwner` | Vehicles Keys versteht es, gibt aber einen **temporären** Schlüssel. Bei einem Auto, das dem Spieler gehört, wird der Schlüssel bis zum nächsten Neustart zu **Temporär**: keine Kopien zum Weitergeben, kein Schloss wechseln | Ersetze es, siehe unten |
| Ruft den Export eines anderen Schlüssel-Scripts auf (zum Beispiel `qbx_vehiclekeys`) | Ein Fehler in der Konsole, keine Schlüssel | Ersetze ihn durch eine Zeile von Vehicles Keys |
| Ändert den Besitzer eines Autos, das es schon gibt (ein Verkauf zwischen Spielern) | Die Beobachtung sieht nur Autos, die hinzugefügt oder entfernt werden: der Käufer hat keine Schlüssel, der Verkäufer behält sie | Aktualisiere beide Spieler |
| Gibt ein Auto, das nicht gespeichert wird (Probefahrt, Mietwagen) | Keine Schlüssel | Gib einen temporären Schlüssel |

### Die Zeilen

```lua Server-seitig
-- After a purchase or a change of owner: reloads the owned cars of that player from the database
exports["vehicles_keys"]:refreshPlayerOwnedVehicles(playerId)

-- A car that is not saved (test drive, rental): temporary key, gone at the next restart
exports["vehicles_keys"]:giveVehicleKeysToPlayerId(playerId, plate, "temporary")
```

```lua Client-seitig
-- In place of TriggerEvent('vehiclekeys:client:SetOwner', plate): a temporary key only if the player has no key yet
if not exports["vehicles_keys"]:doesPlayerOwnPlate(plate) then
    TriggerServerEvent("vehicles_keys:selfGiveVehicleKeys", plate)
end
```

Jeder Schlüssel, den diese Zeilen geben, ist **virtuell**, auch mit [Schlüssel als Items](/de/vehicles-keys/guides/keys-as-items).

## esx_vehicleshop

**Nichts zu tun.** Das aktuelle `esx_vehicleshop` (ESX Legacy Addons) speichert jedes Auto in `owned_vehicles`, also kommen die Schlüssel von selbst, sowohl wenn ein Spieler ein Auto kauft als auch wenn ein Autohändler eins verkauft.

Nur wenn du die automatische Beobachtung ausgeschaltet hast, öffne `esx_vehicleshop/server/main.lua`:

<Steps>
  <Step title="Ein Spieler kauft ein Auto">
    Such im Callback `esx_vehicleshop:buyVehicle` nach:

    ```lua
    xPlayer.showNotification(TranslateCap('vehicle_belongs', plate))
    ```

    und füge diese Zeile darunter ein:

    ```lua
    exports["vehicles_keys"]:refreshPlayerOwnedVehicles(source)
    ```
  </Step>
  <Step title="Ein Autohändler verkauft ein Auto">
    Such im Event `esx_vehicleshop:setVehicleOwnedPlayerId` nach:

    ```lua
    xTarget.showNotification(TranslateCap('vehicle_belongs', plate))
    ```

    und füge diese Zeile darunter ein:

    ```lua
    exports["vehicles_keys"]:refreshPlayerOwnedVehicles(xTarget.source)
    ```
  </Step>
</Steps>

## qb-vehicleshop

Ein Auto kaufen funktioniert von selbst. Das alte Schlüssel-Event und die Verkäufe zwischen Spielern brauchen eine Änderung.

<Steps>
  <Step title="Käufe und Probefahrten (client.lua)">
    In `qb-vehicleshop/client.lua` gibt es **3** Zeilen wie diese (zwei Probefahrten und der Kauf im Ausstellungsraum):

    ```lua
    TriggerEvent('vehiclekeys:client:SetOwner', vehPlate)
    ```

    Ersetze **jede** davon durch:

    ```lua
    if not exports["vehicles_keys"]:doesPlayerOwnPlate(vehPlate) then
        TriggerServerEvent("vehicles_keys:selfGiveVehicleKeys", vehPlate)
    end
    ```
  </Step>
  <Step title="Verkäufe zwischen Spielern (server.lua)">
    In `qb-vehicleshop/server.lua` gibt es im Befehl `transfervehicle` **3** Zeilen wie diese:

    ```lua
    TriggerClientEvent('vehiclekeys:client:SetOwner', buyerId, plate)
    ```

    Ersetze **jede** davon durch:

    ```lua
    exports["vehicles_keys"]:refreshPlayerOwnedVehicles(buyerId)
    exports["vehicles_keys"]:refreshPlayerOwnedVehicles(src)
    ```

    Der Käufer bekommt die Schlüssel, der Verkäufer verliert sie.
  </Step>
</Steps>

## qb-garages

Öffne `qb-garages/client.lua` und such im Event `qb-garages:client:takeOutGarage` nach:

```lua
TriggerEvent('vehiclekeys:client:SetOwner', vehPlate)
```

Ersetze es durch:

```lua
if not exports["vehicles_keys"]:doesPlayerOwnPlate(vehPlate) then
    TriggerServerEvent("vehicles_keys:selfGiveVehicleKeys", vehPlate)
end
```

Deine eigenen Autos behalten ihren Schlüssel **Eigenes**. Ein Auto von jemand anderem, das aus einer geteilten Garage geholt wird, bekommt einen temporären Schlüssel.

## qbx_vehicleshop

`qbx_vehicleshop` gibt die Schlüssel über `qbx_vehiclekeys`, das du bei der Installation von Vehicles Keys entfernt hast.

<Steps>
  <Step title="Die Schlüssel-Funktion (config/server.lua)">
    Öffne `qbx_vehicleshop/config/server.lua` und such nach:

    ```lua
    giveKeys = function(src, plate, vehicle)
        exports.qbx_vehiclekeys:GiveKeys(src, vehicle)
    end,
    ```

    Ersetze es durch:

    ```lua
    giveKeys = function(src, plate, vehicle)
        if not exports.vehicles_keys:isPlayerOwnerOfVehiclePlate(src, plate) then
            exports.vehicles_keys:giveVehicleKeysToPlayerId(src, plate, "temporary")
        end
        exports.vehicles_keys:refreshPlayerOwnedVehicles(src)
    end,
    ```

    Probefahrten bekommen einen temporären Schlüssel. Gekaufte Autos bekommen sofort den temporären Schlüssel und zwei Sekunden später den Schlüssel **Eigenes**.
  </Step>
  <Step title="Verkäufe zwischen Spielern (server/main.lua)">
    Such im Befehl `transfervehicle` von `qbx_vehicleshop/server/main.lua` nach:

    ```lua
    config.giveKeys(buyerId, row.plate, vehicle)
    ```

    und füge diese Zeile darunter ein, damit der Verkäufer die Schlüssel verliert:

    ```lua
    exports.vehicles_keys:refreshPlayerOwnedVehicles(source)
    ```
  </Step>
</Steps>

## qbx_garages

Öffne `qbx_garages/server/spawn-vehicle.lua` und such nach:

```lua
TriggerClientEvent('vehiclekeys:client:SetOwner', source, playerVehicle.props.plate)
```

Ersetze es durch:

```lua
if not exports.vehicles_keys:isPlayerOwnerOfVehiclePlate(source, playerVehicle.props.plate) then
    exports.vehicles_keys:giveVehicleKeysToPlayerId(source, playerVehicle.props.plate, "temporary")
end
```

Die Zeilen darüber, die die Türen abschließen, musst du nicht ändern.

## Jedes andere Script

Bei einem kostenpflichtigen oder privaten Script, das wir nicht lesen können, ist die Idee immer dieselbe:

<Steps>
  <Step title="Finde, wo das Auto vergeben wird">
    Durchsuche die Serverdateien nach `INSERT INTO owned_vehicles` oder `INSERT INTO player_vehicles` (ein Kauf), `UPDATE ... SET owner` oder `SET citizenid` (ein Besitzerwechsel) oder nach dem Spawnen des Autos (eine Garage).
  </Step>
  <Step title="Such nach einem anderen Schlüssel-Script">
    Such nach `vehiclekeys`, `GiveKeys`, `SetOwner` oder dem Namen deines alten Schlüssel-Scripts. Diese Zeilen müssen weg: ersetze sie durch die Zeilen unter [Die Zeilen](#die-zeilen).
  </Step>
  <Step title="Füge die Zeile hinzu">
    Nach einem Kauf oder einem Besitzerwechsel `refreshPlayerOwnedVehicles` für jeden beteiligten Spieler. Für ein Auto, das nicht gespeichert wird, `giveVehicleKeysToPlayerId` mit `"temporary"`.
  </Step>
</Steps>

Weitere Beispiele mit Screenshots für andere Autohäuser findest du unter [Kurzschließen bei gekauftem Fahrzeug beheben](/de/vehicles-keys/fix-hotwiring-bought-car). Für den Befehl `/car` sieh dir [Wie man Schlüssel mit dem /car-Befehl gibt](/de/vehicles-keys/how-to-give-keys-with-car-command) an.
