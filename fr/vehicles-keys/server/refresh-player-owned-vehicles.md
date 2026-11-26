---
title: "Refresh player owned vehicles"
description: "Actualise la liste des véhicules possédés par un joueur côté serveur, par exemple après un achat."
icon: "rotate"
---

Utiliser cet export (côté serveur) actualisera la liste des véhicules possédés par le joueur (depuis `owned_vehicles` sur ESX ou `player_vehicles` sur QBCore).

```lua Export
exports["vehicles_keys"]:refreshPlayerOwnedVehicles(playerId, instantly)
```

### Paramètres

| Nom        | Type de donnée | Description                                                                                                                    |
| ----------- | --------- | ---------------------------------------------------------------------------------------------------------------------------------- |
| `playerId`  | integer   | L'ID serveur du joueur                                                                                                                  |
| `instantly` | boolean   | Optionnel. Par défaut, il attend 2 secondes avant d'actualiser. Si tu es sûr d'en avoir besoin instantanément, passe `true`, sinon il peut être omis. |

### Exemple

```lua
RegisterNetEvent("vehicle_shop:playerBoughtVehicle", function(playerId, plate)
    -- Ceci actualisera les véhicules possédés par le joueur après qu'il ait acheté un véhicule (juste un exemple)

    exports["vehicles_keys"]:refreshPlayerOwnedVehicles(playerId)
end)
```

## Clé virtuelle ou objet

Les clés des voitures possédées sont toujours **virtuelles**, aussi avec [Les clés sont des objets d'inventaire](/fr/vehicles-keys/guides/keys-as-items) activé. Personne ne peut les voler.

<Tip>
  Avec `CONTINUOUSLY_REFRESH_PLAYERS_OWNED_VEHICLES = true` (par défaut, dans `integrations/sv_integrations.lua`), une voiture ajoutée à la table reçoit ses clés toute seule en 1 à 3 secondes. Cet export reste nécessaire quand une voiture change de propriétaire, parce que la ligne de la table est modifiée, pas ajoutée. Consulte [Garages et concessions](/fr/vehicles-keys/integrations/garages-and-dealerships).
</Tip>
