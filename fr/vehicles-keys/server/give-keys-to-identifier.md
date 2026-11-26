---
title: "Give keys to identifier"
description: "Donne des clés de véhicule à un identifier de joueur côté serveur."
icon: "key"
---

```lua Export
exports["vehicles_keys"]:giveVehicleKeysToIdentifier(identifier, plate, type)
```

### Paramètres

| Nom         | Type de donnée         | Description                                                                                                  |
| ------------ | ------------------ | ------------------------------------------------------------------------------------------------------------- |
| `identifier` | string              | L'identifier/la licence du joueur cible                                                                            |
| `plate`      | string              | La plaque du véhicule                                                                                               |
| `type`       | string (optional)  | Le type de véhicule. Par défaut `"temporary"`. Types disponibles : `"temporary"`, `"owned"`, `"other_player"`          |

## Exemple

```lua
RegisterNetEvent("vehicle_shop:playerBoughtVehicle", function(playerId, plate)
    local xPlayer = ESX.GetPlayerFromId(playerId)
    local identifier = xPlayer.identifier

    exports["vehicles_keys"]:giveVehicleKeysToIdentifier(identifier, plate, "owned")
end)
```

### Types de clés

| Type | Ce que reçoit le joueur |
|---|---|
| `"temporary"` | Une clé affichée comme **Temporaire** dans la liste des clés. Elle disparaît après un redémarrage |
| `"owned"` | Une clé affichée comme **À toi** : le joueur peut donner des copies et changer la serrure. Elle n'est pas sauvegardée : après un redémarrage, elle revient seulement si la voiture est dans `owned_vehicles` / `player_vehicles` |
| `"other_player"` | Une clé affichée comme **Copie**, comme une copie donnée par le propriétaire. Elle disparaît après un redémarrage |

## Clé virtuelle ou objet

Ceci donne une clé **virtuelle**, jamais une clé en objet, aussi avec [Les clés sont des objets d'inventaire](/fr/vehicles-keys/guides/keys-as-items) activé.
