---
title: "Give keys to player ID"
description: "Donne des clés de véhicule à un joueur connecté côté serveur."
icon: "key"
---

```lua Export
exports["vehicles_keys"]:giveVehicleKeysToPlayerId(playerId, plate, type)
```

### Paramètres

| Nom       | Type de donnée         | Description                                                                                                  |
| ---------- | ------------------ | ------------------------------------------------------------------------------------------------------------- |
| `playerId` | integer             | L'ID serveur du joueur cible                                                                                     |
| `plate`    | string              | La plaque du véhicule                                                                                               |
| `type`     | string (optional)  | Le type de véhicule. Par défaut `"temporary"`. Types disponibles : `"temporary"`, `"owned"`, `"other_player"`          |

## Exemple

```lua
RegisterNetEvent("vehicle_shop:playerBoughtVehicle", function(playerId, plate)
    exports["vehicles_keys"]:giveVehicleKeysToPlayerId(playerId, plate, "owned")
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
