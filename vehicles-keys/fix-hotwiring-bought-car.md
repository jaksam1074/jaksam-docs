---
title: "Fix hotwiring bought car"
description: "A player has to hotwire a car they just bought: why it happens and the line to add to the vehicle shop"
icon: "wrench"
---

A player buys a car and the script asks them to hotwire it: Vehicles Keys does not know yet that the car is theirs.

## Check these first

<Steps>
  <Step title="Is the automatic watch on?">
    In `vehicles_keys/integrations/sv_integrations.lua`, `CONTINUOUSLY_REFRESH_PLAYERS_OWNED_VEHICLES` must be `true` (the default). Then every car a shop saves in `owned_vehicles` or `player_vehicles` gets its keys in 1 to 3 seconds, with no line to add.
  </Step>
  <Step title="Does the shop save the car in the database?">
    A car that is not saved (a rental, a test drive) never gets keys by itself. Give a temporary key, see [Garages and dealerships](/vehicles-keys/integrations/garages-and-dealerships#the-lines).
  </Step>
  <Step title="Does the shop give the keys of another script?">
    Lines with `vehiclekeys`, `GiveKeys` or `SetOwner` must be replaced. The ready recipes for **esx_vehicleshop**, **qb-vehicleshop**, **qb-garages**, **qbx_vehicleshop** and **qbx_garages** are in [Garages and dealerships](/vehicles-keys/integrations/garages-and-dealerships).
  </Step>
</Steps>

## Generic script

If you have to hotwire a vehicle right after purchasing it, add [this line](/vehicles-keys/server/refresh-player-owned-vehicles) to your script, after the vehicle has been added to the `owned_vehicles` / `player_vehicles` table (depending on the framework):

```lua
exports["vehicles_keys"]:refreshPlayerOwnedVehicles(playerId)
```

From the client side, the same is [this event](/vehicles-keys/client/refresh-self-owned-vehicles):

```lua
TriggerServerEvent("vehicles_keys:refreshMineOwnedVehicles")
```

## Other shops

The recipes below were made with screenshots of these shops. If your file looks different (a newer version), follow the [generic recipe](#generic-script): the line is always the same, only its place changes.

## esx_advancedvehicleshop

Go to `esx_advancedvehicleshop/server/main.lua` and search for the following code:

<Frame>
  ![esx_advancedvehicleshop before](/images/esx_advancedvehicleshop_before.png)
</Frame>

And add this line:

```lua
exports["vehicles_keys"]:refreshPlayerOwnedVehicles(source)
```

<Frame>
  ![esx_advancedvehicleshop after](/images/esx_advancedvehicleshop_after.png)
</Frame>

## okokVehicleShop

Go to `okokVehicleShop/sv_utils.lua` and search for the following code:

<Frame>
  ![okokVehicleShop before](/images/okokVehicleShop_before.png)
</Frame>

And add this line:

```lua
exports["vehicles_keys"]:refreshPlayerOwnedVehicles(_source)
```

<Frame>
  ![okokVehicleShop after](/images/okokVehicleShop_after.png)
</Frame>

## s4-vehicleshop

Go to `s4-vehicleshop/server.lua` and search for the following code:

<Frame>
  ![s4-vehicleshop before](/images/s4-vehicleshop_before.png)
</Frame>

And add the following code:

```lua
SetTimeout(1000, function()
    exports["vehicles_keys"]:refreshPlayerOwnedVehicles(src)
end)
```

<Frame>
  ![s4-vehicleshop after](/images/s4-vehicleshop_after.png)
</Frame>

<Note>
  This code works for both _oxmysql_ and _ghmattimysql_ versions.
</Note>

## t1ger_dealerships

### First step

Go to `t1ger_dealerships/server/main.lua` and add the following line below **all** occurrences (more than one) of the code shown in the example:

```lua
exports['t1ger_keys']:UpdateKeysToDatabase(props.plate, true)
```

<Frame>
  ![t1ger_dealerships before](/images/t1ger_dealerships_before.png)
</Frame>

Add the following line:

```lua
exports["vehicles_keys"]:refreshPlayerOwnedVehicles(xPlayer.source)
```

<Frame>
  ![t1ger_dealerships after](/images/t1ger_dealerships_after.png)
</Frame>

### Second step

Go to `t1ger_dealerships/server/main.lua` (the same file as before) and search for the following code:

<Frame>
  ![t1ger_dealerships2 before](/images/t1ger_dealerships2_before.png)
</Frame>

Add the following line:

```lua
exports["vehicles_keys"]:refreshPlayerOwnedVehicles(xPlayer.source)
```

<Frame>
  ![t1ger_dealerships2 after](/images/t1ger_dealerships2_after.png)
</Frame>
