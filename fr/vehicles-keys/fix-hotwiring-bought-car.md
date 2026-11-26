---
title: "Corriger le court-circuitage d'un véhicule acheté"
description: "Un joueur doit démarrer aux fils une voiture qu'il vient d'acheter : pourquoi ça arrive et la ligne à ajouter dans le magasin de véhicules"
icon: "wrench"
---

Un joueur achète une voiture et le script lui demande de la démarrer aux fils : Vehicles Keys ne sait pas encore que la voiture est à lui.

## Vérifie d'abord ces points

<Steps>
  <Step title="La surveillance automatique est-elle activée ?">
    Dans `vehicles_keys/integrations/sv_integrations.lua`, `CONTINUOUSLY_REFRESH_PLAYERS_OWNED_VEHICLES` doit être à `true` (par défaut). Alors chaque voiture qu'un magasin sauvegarde dans `owned_vehicles` ou `player_vehicles` reçoit ses clés en 1 à 3 secondes, sans aucune ligne à ajouter.
  </Step>
  <Step title="Le magasin sauvegarde-t-il la voiture dans la base de données ?">
    Une voiture qui n'est pas sauvegardée (une location, un essai) ne reçoit jamais de clés toute seule. Donne une clé temporaire, consulte [Garages et concessions](/fr/vehicles-keys/integrations/garages-and-dealerships#les-lignes).
  </Step>
  <Step title="Le magasin donne-t-il les clés d'un autre script ?">
    Les lignes avec `vehiclekeys`, `GiveKeys` ou `SetOwner` doivent être remplacées. Les recettes toutes prêtes pour **esx_vehicleshop**, **qb-vehicleshop**, **qb-garages**, **qbx_vehicleshop** et **qbx_garages** sont dans [Garages et concessions](/fr/vehicles-keys/integrations/garages-and-dealerships).
  </Step>
</Steps>

## Script générique

Si tu dois court-circuiter un véhicule juste après l'avoir acheté, ajoute [cette ligne](/fr/vehicles-keys/server/refresh-player-owned-vehicles) à ton script, après que le véhicule a été ajouté à la table `owned_vehicles` / `player_vehicles` (selon le framework) :

```lua
exports["vehicles_keys"]:refreshPlayerOwnedVehicles(playerId)
```

Côté client, l'équivalent est [cet event](/fr/vehicles-keys/client/refresh-self-owned-vehicles) :

```lua
TriggerServerEvent("vehicles_keys:refreshMineOwnedVehicles")
```

## Autres magasins

Les recettes ci-dessous ont été faites avec des captures d'écran de ces magasins. Si ton fichier est différent (une version plus récente), suis la [recette générique](#script-générique) : la ligne est toujours la même, seul son emplacement change.

## esx_advancedvehicleshop

Va dans `esx_advancedvehicleshop/server/main.lua` et recherche le code suivant :

<Frame>
  ![esx_advancedvehicleshop before](/images/esx_advancedvehicleshop_before.png)
</Frame>

Et ajoute cette ligne :

```lua
exports["vehicles_keys"]:refreshPlayerOwnedVehicles(source)
```

<Frame>
  ![esx_advancedvehicleshop after](/images/esx_advancedvehicleshop_after.png)
</Frame>

## okokVehicleShop

Va dans `okokVehicleShop/sv_utils.lua` et recherche le code suivant :

<Frame>
  ![okokVehicleShop before](/images/okokVehicleShop_before.png)
</Frame>

Et ajoute cette ligne :

```lua
exports["vehicles_keys"]:refreshPlayerOwnedVehicles(_source)
```

<Frame>
  ![okokVehicleShop after](/images/okokVehicleShop_after.png)
</Frame>

## s4-vehicleshop

Va dans `s4-vehicleshop/server.lua` et recherche le code suivant :

<Frame>
  ![s4-vehicleshop before](/images/s4-vehicleshop_before.png)
</Frame>

Et ajoute le code suivant :

```lua
SetTimeout(1000, function()
    exports["vehicles_keys"]:refreshPlayerOwnedVehicles(src)
end)
```

<Frame>
  ![s4-vehicleshop after](/images/s4-vehicleshop_after.png)
</Frame>

<Note>
  Ce code fonctionne aussi bien pour les versions _oxmysql_ que _ghmattimysql_.
</Note>

## t1ger_dealerships

### Première étape

Va dans `t1ger_dealerships/server/main.lua` et ajoute la ligne suivante en dessous de **toutes** les occurrences (il y en a plusieurs) du code montré dans l'exemple :

```lua
exports['t1ger_keys']:UpdateKeysToDatabase(props.plate, true)
```

<Frame>
  ![t1ger_dealerships before](/images/t1ger_dealerships_before.png)
</Frame>

Ajoute la ligne suivante :

```lua
exports["vehicles_keys"]:refreshPlayerOwnedVehicles(xPlayer.source)
```

<Frame>
  ![t1ger_dealerships after](/images/t1ger_dealerships_after.png)
</Frame>

### Deuxième étape

Va dans `t1ger_dealerships/server/main.lua` (le même fichier que précédemment) et recherche le code suivant :

<Frame>
  ![t1ger_dealerships2 before](/images/t1ger_dealerships2_before.png)
</Frame>

Ajoute la ligne suivante :

```lua
exports["vehicles_keys"]:refreshPlayerOwnedVehicles(xPlayer.source)
```

<Frame>
  ![t1ger_dealerships2 after](/images/t1ger_dealerships2_after.png)
</Frame>
