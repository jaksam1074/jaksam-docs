---
title: "Key cloned"
description: "Se déclenche côté serveur quand un voleur copie la clé d'une voiture avec le programmateur de clé."
icon: "clone"
---

Se déclenche quand un voleur termine une copie avec le [programmateur de clé](/fr/vehicles-keys/guides/key-cloning). La clé vierge est déjà consommée et la copie est déjà donnée.

```lua Event
AddEventHandler("vehicles_keys:keyCloned", function(playerId, plate, vehicleNetId, isItem)

end)
```

### Paramètres

| Nom            | Type de donnée | Description                                                                                         |
| -------------- | --------- | --------------------------------------------------------------------------------------------------- |
| `playerId`     | integer   | ID serveur du voleur                                                                              |
| `plate`        | string    | Plaque de la voiture, sans espaces autour et en majuscules                                         |
| `vehicleNetId` | integer   | ID réseau de la voiture                                                                             |
| `isItem`       | boolean   | `true` : la copie est une clé en objet ([clés en objets](/fr/vehicles-keys/guides/keys-as-items) activées). `false` : une clé virtuelle |

## Exemple

```lua
AddEventHandler("vehicles_keys:keyCloned", function(playerId, plate, vehicleNetId, isItem)
    print(GetPlayerName(playerId) .. " copied the key of " .. plate .. (isItem and " (key item)" or " (virtual key)"))
end)
```

<Note>
  Une copie de la voiture d'un joueur marche jusqu'à ce que le propriétaire change la serrure. Une copie d'une voiture sans propriétaire marche jusqu'au prochain redémarrage.
</Note>
