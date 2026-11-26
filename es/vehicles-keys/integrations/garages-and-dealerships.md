---
title: "Garajes y concesionarios"
icon: "warehouse"
description: "Haz que los garajes y las tiendas de vehículos den las llaves correctas: lo que funciona solo, y la línea que hay que añadir a esx_vehicleshop, qb-vehicleshop, qb-garages, qbx_vehicleshop y qbx_garages"
---

## Cómo reciben sus llaves los coches propios

Las llaves de un coche que un jugador **tiene en propiedad** vienen de la base de datos: `owned_vehicles` en ESX, `player_vehicles` en QBCore y Qbox. Vehicles Keys lee esa tabla al arrancar, y luego **la vigila**: cuando una tienda guarda un coche nuevo para un jugador, el jugador recibe sus llaves **en 1 a 3 segundos más o menos**, sin añadir ninguna línea.

Por eso la mayoría de garajes y tiendas funcionan sin cambios:

- **Sacar un coche de un garaje**: el coche ya está en la base de datos, sus llaves ya existen. No hay nada que hacer
- **Comprar un coche**: la tienda guarda el coche, las llaves llegan solas

<Note>
  La vigilancia está activa cuando `CONTINUOUSLY_REFRESH_PLAYERS_OWNED_VEHICLES = true` en `vehicles_keys/integrations/sv_integrations.lua` (por defecto). Si la desactivaste, añade las líneas de esta página a cada tienda.
</Note>

## Ya integrados

Estos scripts dan las llaves solos, no hay nada que hacer:

| Script | Qué hace |
|---|---|
| **Jobs Creator** | Sus garajes dan las llaves de cada vehículo que generan |
| **Dealerships Creator** | Da las llaves de los coches comprados, y desactiva el puente dentro de la sala de exposición |
| **Doors Creator** | Comparte la ganzúa: se elige la puerta o el coche más cercano |

## Cuándo necesitas una línea

| Tu script... | Qué falla | La solución |
|---|---|---|
| Envía el viejo evento `vehiclekeys:client:SetOwner` | Vehicles Keys lo entiende, pero da una llave **temporal**. En un coche que el jugador tiene en propiedad, la llave pasa a **Temporal** hasta el próximo reinicio: no se pueden dar copias, no hay Cambiar la cerradura | Sustitúyelo, mira más abajo |
| Llama al export de otro script de llaves (por ejemplo `qbx_vehiclekeys`) | Un error en la consola, sin llaves | Sustitúyelo por una línea de Vehicles Keys |
| Cambia el dueño de un coche que ya existe (una venta entre jugadores) | La vigilancia solo ve los coches que se añaden o se quitan: el comprador no tiene llaves, el vendedor se las queda | Actualiza a los dos jugadores |
| Da un coche que no se guarda (prueba de conducción, alquiler) | Sin llaves | Da una llave temporal |

### Las líneas

```lua Lado servidor
-- After a purchase or a change of owner: reloads the owned cars of that player from the database
exports["vehicles_keys"]:refreshPlayerOwnedVehicles(playerId)

-- A car that is not saved (test drive, rental): temporary key, gone at the next restart
exports["vehicles_keys"]:giveVehicleKeysToPlayerId(playerId, plate, "temporary")
```

```lua Lado cliente
-- In place of TriggerEvent('vehiclekeys:client:SetOwner', plate): a temporary key only if the player has no key yet
if not exports["vehicles_keys"]:doesPlayerOwnPlate(plate) then
    TriggerServerEvent("vehicles_keys:selfGiveVehicleKeys", plate)
end
```

Todas las llaves que dan estas líneas son **virtuales**, también con las [llaves como objetos](/es/vehicles-keys/guides/keys-as-items) activado.

## esx_vehicleshop

**No hay nada que hacer.** El `esx_vehicleshop` actual (ESX Legacy Addons) guarda cada coche en `owned_vehicles`, así que las llaves llegan solas, tanto cuando un jugador compra un coche como cuando un vendedor de coches vende uno.

Solo si desactivaste la vigilancia automática, abre `esx_vehicleshop/server/main.lua`:

<Steps>
  <Step title="Un jugador compra un coche">
    En el callback `esx_vehicleshop:buyVehicle`, busca:

    ```lua
    xPlayer.showNotification(TranslateCap('vehicle_belongs', plate))
    ```

    y añade esta línea debajo:

    ```lua
    exports["vehicles_keys"]:refreshPlayerOwnedVehicles(source)
    ```
  </Step>
  <Step title="Un vendedor de coches vende un coche">
    En el evento `esx_vehicleshop:setVehicleOwnedPlayerId`, busca:

    ```lua
    xTarget.showNotification(TranslateCap('vehicle_belongs', plate))
    ```

    y añade esta línea debajo:

    ```lua
    exports["vehicles_keys"]:refreshPlayerOwnedVehicles(xTarget.source)
    ```
  </Step>
</Steps>

## qb-vehicleshop

Comprar un coche funciona solo. El viejo evento de llaves y las ventas entre jugadores necesitan un cambio.

<Steps>
  <Step title="Compras y pruebas de conducción (client.lua)">
    En `qb-vehicleshop/client.lua` hay **3** líneas como esta (dos pruebas de conducción y la compra en la sala de exposición):

    ```lua
    TriggerEvent('vehiclekeys:client:SetOwner', vehPlate)
    ```

    Sustituye **cada una** por:

    ```lua
    if not exports["vehicles_keys"]:doesPlayerOwnPlate(vehPlate) then
        TriggerServerEvent("vehicles_keys:selfGiveVehicleKeys", vehPlate)
    end
    ```
  </Step>
  <Step title="Ventas entre jugadores (server.lua)">
    En `qb-vehicleshop/server.lua`, en el comando `transfervehicle`, hay **3** líneas como esta:

    ```lua
    TriggerClientEvent('vehiclekeys:client:SetOwner', buyerId, plate)
    ```

    Sustituye **cada una** por:

    ```lua
    exports["vehicles_keys"]:refreshPlayerOwnedVehicles(buyerId)
    exports["vehicles_keys"]:refreshPlayerOwnedVehicles(src)
    ```

    El comprador recibe las llaves, el vendedor las pierde.
  </Step>
</Steps>

## qb-garages

Abre `qb-garages/client.lua` y, en el evento `qb-garages:client:takeOutGarage`, busca:

```lua
TriggerEvent('vehiclekeys:client:SetOwner', vehPlate)
```

Sustitúyelo por:

```lua
if not exports["vehicles_keys"]:doesPlayerOwnPlate(vehPlate) then
    TriggerServerEvent("vehicles_keys:selfGiveVehicleKeys", vehPlate)
end
```

Tus propios coches mantienen su llave **Tuya**. Un coche de otra persona sacado de un garaje compartido recibe una llave temporal.

## qbx_vehicleshop

`qbx_vehicleshop` da las llaves a través de `qbx_vehiclekeys`, que quitaste al instalar Vehicles Keys.

<Steps>
  <Step title="La función de las llaves (config/server.lua)">
    Abre `qbx_vehicleshop/config/server.lua` y busca:

    ```lua
    giveKeys = function(src, plate, vehicle)
        exports.qbx_vehiclekeys:GiveKeys(src, vehicle)
    end,
    ```

    Sustitúyelo por:

    ```lua
    giveKeys = function(src, plate, vehicle)
        if not exports.vehicles_keys:isPlayerOwnerOfVehiclePlate(src, plate) then
            exports.vehicles_keys:giveVehicleKeysToPlayerId(src, plate, "temporary")
        end
        exports.vehicles_keys:refreshPlayerOwnedVehicles(src)
    end,
    ```

    Las pruebas de conducción reciben una llave temporal. Los coches comprados reciben la llave temporal al momento, y la llave **Tuya** dos segundos después.
  </Step>
  <Step title="Ventas entre jugadores (server/main.lua)">
    En el comando `transfervehicle` de `qbx_vehicleshop/server/main.lua`, busca:

    ```lua
    config.giveKeys(buyerId, row.plate, vehicle)
    ```

    y añade esta línea debajo, para que el vendedor pierda las llaves:

    ```lua
    exports.vehicles_keys:refreshPlayerOwnedVehicles(source)
    ```
  </Step>
</Steps>

## qbx_garages

Abre `qbx_garages/server/spawn-vehicle.lua` y busca:

```lua
TriggerClientEvent('vehiclekeys:client:SetOwner', source, playerVehicle.props.plate)
```

Sustitúyelo por:

```lua
if not exports.vehicles_keys:isPlayerOwnerOfVehiclePlate(source, playerVehicle.props.plate) then
    exports.vehicles_keys:giveVehicleKeysToPlayerId(source, playerVehicle.props.plate, "temporary")
end
```

Las líneas de encima que cierran las puertas no necesitan cambios.

## Cualquier otro script

Para un script de pago o privado que no podemos leer, la idea es siempre la misma:

<Steps>
  <Step title="Busca dónde se da el coche">
    Busca en los archivos del servidor `INSERT INTO owned_vehicles` o `INSERT INTO player_vehicles` (una compra), `UPDATE ... SET owner` o `SET citizenid` (un cambio de dueño), o el spawn del coche (un garaje).
  </Step>
  <Step title="Busca otro script de llaves">
    Busca `vehiclekeys`, `GiveKeys`, `SetOwner` o el nombre de tu antiguo script de llaves. Esas líneas tienen que irse: sustitúyelas por las líneas de [Las líneas](#las-líneas).
  </Step>
  <Step title="Añade la línea">
    Después de una compra o de un cambio de dueño, `refreshPlayerOwnedVehicles` para cada jugador implicado. Para un coche que no se guarda, `giveVehicleKeysToPlayerId` con `"temporary"`.
  </Step>
</Steps>

Hay más ejemplos con capturas para otras tiendas en [Arreglar el puenteo de un coche comprado](/es/vehicles-keys/fix-hotwiring-bought-car). Para el comando `/car`, consulta [Cómo dar llaves con el comando /car](/es/vehicles-keys/how-to-give-keys-with-car-command).
