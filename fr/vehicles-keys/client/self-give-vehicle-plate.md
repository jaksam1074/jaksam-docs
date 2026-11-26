---
title: "Self give vehicle plate"
description: "Donne-toi les clés d'une plaque de véhicule spécifique."
icon: "key"
---

Tu peux utiliser cet event pour te donner toi-même une plaque de véhicule, par exemple dans les events où ton framework fait apparaître un véhicule avec la commande `/car`.

```lua Event
TriggerServerEvent("vehicles_keys:selfGiveVehicleKeys", plate)
```

### Note

Si tu veux un moyen plus simple de te donner les clés du véhicule que tu conduis actuellement, consulte [cette page](/fr/vehicles-keys/client/self-give-current-vehicle-plate).

## Clé virtuelle ou objet

Il donne une clé **virtuelle temporaire**, jamais une clé en objet. Si le joueur a déjà une clé de cette plaque, elle est remplacée par la clé temporaire : sur une voiture qu'il possède, vérifie d'abord avec [Get if local player owns a plate](/fr/vehicles-keys/client/get-if-local-player-owns-a-plate).

```lua
if not exports["vehicles_keys"]:doesPlayerOwnPlate(plate) then
    TriggerServerEvent("vehicles_keys:selfGiveVehicleKeys", plate)
end
```
