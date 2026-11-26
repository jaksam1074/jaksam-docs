---
title: "Garages et concessions"
icon: "warehouse"
description: "Fais en sorte que les garages et les magasins de véhicules donnent les bonnes clés : ce qui marche tout seul, et la ligne à ajouter dans esx_vehicleshop, qb-vehicleshop, qb-garages, qbx_vehicleshop et qbx_garages"
---

## Comment les voitures possédées reçoivent leurs clés

Les clés d'une voiture qu'un joueur **possède** viennent de la base de données : `owned_vehicles` sur ESX, `player_vehicles` sur QBCore et Qbox. Vehicles Keys lit cette table quand il démarre, puis **la surveille** : quand un magasin sauvegarde une nouvelle voiture pour un joueur, le joueur reçoit ses clés **en 1 à 3 secondes environ**, sans aucune ligne à ajouter.

Donc la plupart des garages et des magasins marchent sans changement :

- **Sortir une voiture d'un garage** : la voiture est déjà dans la base de données, ses clés existent déjà. Rien à faire
- **Acheter une voiture** : le magasin sauvegarde la voiture, les clés arrivent toutes seules

<Note>
  La surveillance est active quand `CONTINUOUSLY_REFRESH_PLAYERS_OWNED_VEHICLES = true` dans `vehicles_keys/integrations/sv_integrations.lua` (par défaut). Si tu l'as désactivée, ajoute les lignes de cette page dans chaque magasin.
</Note>

## Déjà intégrés

Ces scripts donnent les clés tout seuls, rien à faire :

| Script | Ce qu'il fait |
|---|---|
| **Jobs Creator** | Ses garages donnent les clés de chaque véhicule qu'ils font apparaître |
| **Dealerships Creator** | Donne les clés des voitures achetées, et désactive le démarrage aux fils dans le showroom |
| **Doors Creator** | Partage le crochet : c'est la porte ou la voiture la plus proche qui est crochetée |

## Quand il te faut une ligne

| Ton script... | Ce qui ne va pas | La solution |
|---|---|---|
| Envoie l'ancien event `vehiclekeys:client:SetOwner` | Vehicles Keys le comprend, mais il donne une clé **temporaire**. Sur une voiture que le joueur possède, la clé devient **Temporaire** jusqu'au prochain redémarrage : pas de copies à donner, pas de Changer la serrure | Remplace-le, voir plus bas |
| Appelle l'export d'un autre script de clés (par exemple `qbx_vehiclekeys`) | Une erreur dans la console, pas de clés | Remplace-le par une ligne de Vehicles Keys |
| Change le propriétaire d'une voiture qui existe déjà (une vente entre joueurs) | La surveillance voit seulement les voitures ajoutées ou retirées : l'acheteur n'a pas de clés, le vendeur les garde | Actualise les deux joueurs |
| Donne une voiture qui n'est pas sauvegardée (essai, location) | Pas de clés | Donne une clé temporaire |

### Les lignes

```lua Côté serveur
-- After a purchase or a change of owner: reloads the owned cars of that player from the database
exports["vehicles_keys"]:refreshPlayerOwnedVehicles(playerId)

-- A car that is not saved (test drive, rental): temporary key, gone at the next restart
exports["vehicles_keys"]:giveVehicleKeysToPlayerId(playerId, plate, "temporary")
```

```lua Côté client
-- In place of TriggerEvent('vehiclekeys:client:SetOwner', plate): a temporary key only if the player has no key yet
if not exports["vehicles_keys"]:doesPlayerOwnPlate(plate) then
    TriggerServerEvent("vehicles_keys:selfGiveVehicleKeys", plate)
end
```

Chaque clé donnée par ces lignes est **virtuelle**, aussi avec les [clés en objets](/fr/vehicles-keys/guides/keys-as-items) activées.

## esx_vehicleshop

**Rien à faire.** L'actuel `esx_vehicleshop` (ESX Legacy Addons) sauvegarde chaque voiture dans `owned_vehicles`, donc les clés arrivent toutes seules, aussi bien quand un joueur achète une voiture que quand un concessionnaire en vend une.

Seulement si tu as désactivé la surveillance automatique, ouvre `esx_vehicleshop/server/main.lua` :

<Steps>
  <Step title="Un joueur achète une voiture">
    Dans le callback `esx_vehicleshop:buyVehicle`, trouve :

    ```lua
    xPlayer.showNotification(TranslateCap('vehicle_belongs', plate))
    ```

    et ajoute cette ligne en dessous :

    ```lua
    exports["vehicles_keys"]:refreshPlayerOwnedVehicles(source)
    ```
  </Step>
  <Step title="Un concessionnaire vend une voiture">
    Dans l'event `esx_vehicleshop:setVehicleOwnedPlayerId`, trouve :

    ```lua
    xTarget.showNotification(TranslateCap('vehicle_belongs', plate))
    ```

    et ajoute cette ligne en dessous :

    ```lua
    exports["vehicles_keys"]:refreshPlayerOwnedVehicles(xTarget.source)
    ```
  </Step>
</Steps>

## qb-vehicleshop

Acheter une voiture marche tout seul. L'ancien event de clés et les ventes entre joueurs ont besoin d'un changement.

<Steps>
  <Step title="Achats et essais (client.lua)">
    Dans `qb-vehicleshop/client.lua`, il y a **3** lignes comme celle-ci (deux essais et l'achat dans le showroom) :

    ```lua
    TriggerEvent('vehiclekeys:client:SetOwner', vehPlate)
    ```

    Remplace **chacune** d'elles par :

    ```lua
    if not exports["vehicles_keys"]:doesPlayerOwnPlate(vehPlate) then
        TriggerServerEvent("vehicles_keys:selfGiveVehicleKeys", vehPlate)
    end
    ```
  </Step>
  <Step title="Ventes entre joueurs (server.lua)">
    Dans `qb-vehicleshop/server.lua`, dans la commande `transfervehicle`, il y a **3** lignes comme celle-ci :

    ```lua
    TriggerClientEvent('vehiclekeys:client:SetOwner', buyerId, plate)
    ```

    Remplace **chacune** d'elles par :

    ```lua
    exports["vehicles_keys"]:refreshPlayerOwnedVehicles(buyerId)
    exports["vehicles_keys"]:refreshPlayerOwnedVehicles(src)
    ```

    L'acheteur reçoit les clés, le vendeur les perd.
  </Step>
</Steps>

## qb-garages

Ouvre `qb-garages/client.lua` et, dans l'event `qb-garages:client:takeOutGarage`, trouve :

```lua
TriggerEvent('vehiclekeys:client:SetOwner', vehPlate)
```

Remplace-le par :

```lua
if not exports["vehicles_keys"]:doesPlayerOwnPlate(vehPlate) then
    TriggerServerEvent("vehicles_keys:selfGiveVehicleKeys", vehPlate)
end
```

Tes propres voitures gardent leur clé **À toi**. La voiture de quelqu'un d'autre sortie d'un garage partagé reçoit une clé temporaire.

## qbx_vehicleshop

`qbx_vehicleshop` donne les clés via `qbx_vehiclekeys`, que tu as retiré quand tu as installé Vehicles Keys.

<Steps>
  <Step title="La fonction des clés (config/server.lua)">
    Ouvre `qbx_vehicleshop/config/server.lua` et trouve :

    ```lua
    giveKeys = function(src, plate, vehicle)
        exports.qbx_vehiclekeys:GiveKeys(src, vehicle)
    end,
    ```

    Remplace-le par :

    ```lua
    giveKeys = function(src, plate, vehicle)
        if not exports.vehicles_keys:isPlayerOwnerOfVehiclePlate(src, plate) then
            exports.vehicles_keys:giveVehicleKeysToPlayerId(src, plate, "temporary")
        end
        exports.vehicles_keys:refreshPlayerOwnedVehicles(src)
    end,
    ```

    Les essais reçoivent une clé temporaire. Les voitures achetées reçoivent tout de suite la clé temporaire, et la clé **À toi** deux secondes plus tard.
  </Step>
  <Step title="Ventes entre joueurs (server/main.lua)">
    Dans la commande `transfervehicle` de `qbx_vehicleshop/server/main.lua`, trouve :

    ```lua
    config.giveKeys(buyerId, row.plate, vehicle)
    ```

    et ajoute cette ligne en dessous, pour que le vendeur perde les clés :

    ```lua
    exports.vehicles_keys:refreshPlayerOwnedVehicles(source)
    ```
  </Step>
</Steps>

## qbx_garages

Ouvre `qbx_garages/server/spawn-vehicle.lua` et trouve :

```lua
TriggerClientEvent('vehiclekeys:client:SetOwner', source, playerVehicle.props.plate)
```

Remplace-le par :

```lua
if not exports.vehicles_keys:isPlayerOwnerOfVehiclePlate(source, playerVehicle.props.plate) then
    exports.vehicles_keys:giveVehicleKeysToPlayerId(source, playerVehicle.props.plate, "temporary")
end
```

Les lignes au-dessus qui verrouillent les portes n'ont besoin d'aucun changement.

## N'importe quel autre script

Pour un script payant ou privé qu'on ne peut pas lire, l'idée est toujours la même :

<Steps>
  <Step title="Trouve où la voiture est donnée">
    Cherche dans les fichiers du serveur `INSERT INTO owned_vehicles` ou `INSERT INTO player_vehicles` (un achat), `UPDATE ... SET owner` ou `SET citizenid` (un changement de propriétaire), ou l'apparition de la voiture (un garage).
  </Step>
  <Step title="Cherche un autre script de clés">
    Cherche `vehiclekeys`, `GiveKeys`, `SetOwner` ou le nom de ton ancien script de clés. Ces lignes doivent partir : remplace-les par les lignes de [Les lignes](#les-lignes).
  </Step>
  <Step title="Ajoute la ligne">
    Après un achat ou un changement de propriétaire, `refreshPlayerOwnedVehicles` pour chaque joueur concerné. Pour une voiture qui n'est pas sauvegardée, `giveVehicleKeysToPlayerId` avec `"temporary"`.
  </Step>
</Steps>

D'autres exemples avec captures d'écran pour d'autres magasins sont dans [Corriger le court-circuitage d'un véhicule acheté](/fr/vehicles-keys/fix-hotwiring-bought-car). Pour la commande `/car`, consulte [Comment donner les clés avec la commande /car](/fr/vehicles-keys/how-to-give-keys-with-car-command).
