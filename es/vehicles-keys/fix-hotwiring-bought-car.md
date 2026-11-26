---
title: "Arreglar el puenteo de un coche comprado"
description: "Un jugador tiene que hacerle el puente a un coche que acaba de comprar: por qué pasa y la línea que hay que añadir a la tienda de vehículos"
icon: "wrench"
---

Un jugador compra un coche y el script le pide que le haga el puente: Vehicles Keys todavía no sabe que el coche es suyo.

## Revisa esto primero

<Steps>
  <Step title="¿Está activada la vigilancia automática?">
    En `vehicles_keys/integrations/sv_integrations.lua`, `CONTINUOUSLY_REFRESH_PLAYERS_OWNED_VEHICLES` tiene que estar en `true` (por defecto). Así cada coche que una tienda guarda en `owned_vehicles` o `player_vehicles` recibe sus llaves en 1 a 3 segundos, sin añadir ninguna línea.
  </Step>
  <Step title="¿La tienda guarda el coche en la base de datos?">
    Un coche que no se guarda (un alquiler, una prueba de conducción) nunca recibe llaves solo. Da una llave temporal, consulta [Garajes y concesionarios](/es/vehicles-keys/integrations/garages-and-dealerships#las-líneas).
  </Step>
  <Step title="¿La tienda da las llaves de otro script?">
    Las líneas con `vehiclekeys`, `GiveKeys` o `SetOwner` hay que sustituirlas. Las instrucciones ya listas para **esx_vehicleshop**, **qb-vehicleshop**, **qb-garages**, **qbx_vehicleshop** y **qbx_garages** están en [Garajes y concesionarios](/es/vehicles-keys/integrations/garages-and-dealerships).
  </Step>
</Steps>

## Script genérico

Si tienes que puentear un vehículo justo después de comprarlo, añade [esta línea](/es/vehicles-keys/server/refresh-player-owned-vehicles) a tu script, después de que el vehículo haya sido añadido a la tabla `owned_vehicles` / `player_vehicles` (dependiendo del framework):

```lua
exports["vehicles_keys"]:refreshPlayerOwnedVehicles(playerId)
```

Desde el lado cliente, lo mismo es [este evento](/es/vehicles-keys/client/refresh-self-owned-vehicles):

```lua
TriggerServerEvent("vehicles_keys:refreshMineOwnedVehicles")
```

## Otras tiendas

Las instrucciones de abajo se hicieron con capturas de estas tiendas. Si tu archivo es distinto (una versión más nueva), sigue las [instrucciones genéricas](#script-genérico): la línea es siempre la misma, solo cambia su sitio.

## esx_advancedvehicleshop

Ve a `esx_advancedvehicleshop/server/main.lua` y busca el siguiente código:

<Frame>
  ![esx_advancedvehicleshop before](/images/esx_advancedvehicleshop_before.png)
</Frame>

Y añade esta línea:

```lua
exports["vehicles_keys"]:refreshPlayerOwnedVehicles(source)
```

<Frame>
  ![esx_advancedvehicleshop after](/images/esx_advancedvehicleshop_after.png)
</Frame>

## okokVehicleShop

Ve a `okokVehicleShop/sv_utils.lua` y busca el siguiente código:

<Frame>
  ![okokVehicleShop before](/images/okokVehicleShop_before.png)
</Frame>

Y añade esta línea:

```lua
exports["vehicles_keys"]:refreshPlayerOwnedVehicles(_source)
```

<Frame>
  ![okokVehicleShop after](/images/okokVehicleShop_after.png)
</Frame>

## s4-vehicleshop

Ve a `s4-vehicleshop/server.lua` y busca el siguiente código:

<Frame>
  ![s4-vehicleshop before](/images/s4-vehicleshop_before.png)
</Frame>

Y añade el siguiente código:

```lua
SetTimeout(1000, function()
    exports["vehicles_keys"]:refreshPlayerOwnedVehicles(src)
end)
```

<Frame>
  ![s4-vehicleshop after](/images/s4-vehicleshop_after.png)
</Frame>

<Note>
  Este código funciona tanto para la versión de _oxmysql_ como para la de _ghmattimysql_.
</Note>

## t1ger_dealerships

### Primer paso

Ve a `t1ger_dealerships/server/main.lua` y añade la siguiente línea debajo de **todas** las apariciones (más de una) del código mostrado en el ejemplo:

```lua
exports['t1ger_keys']:UpdateKeysToDatabase(props.plate, true)
```

<Frame>
  ![t1ger_dealerships before](/images/t1ger_dealerships_before.png)
</Frame>

Añade la siguiente línea:

```lua
exports["vehicles_keys"]:refreshPlayerOwnedVehicles(xPlayer.source)
```

<Frame>
  ![t1ger_dealerships after](/images/t1ger_dealerships_after.png)
</Frame>

### Segundo paso

Ve a `t1ger_dealerships/server/main.lua` (el mismo archivo que antes) y busca el siguiente código:

<Frame>
  ![t1ger_dealerships2 before](/images/t1ger_dealerships2_before.png)
</Frame>

Añade la siguiente línea:

```lua
exports["vehicles_keys"]:refreshPlayerOwnedVehicles(xPlayer.source)
```

<Frame>
  ![t1ger_dealerships2 after](/images/t1ger_dealerships2_after.png)
</Frame>
