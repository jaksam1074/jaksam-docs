---
title: "Switch vehicle lock"
description: "Change le verrou d'un véhicule, en révoquant les clés précédemment partagées par le propriétaire."
icon: "key"
---

Déclencher cet event (depuis le côté client) changera le verrou du véhicule ayant cette plaque, comme **Changer la serrure** dans la liste des clés. Seul le propriétaire de la voiture peut le faire.

Toutes les copies ne marchent plus : les copies que le propriétaire a données (temporaires et permanentes), les [clés en objet](/fr/vehicles-keys/guides/keys-as-items) de cette plaque et les copies faites avec le [programmateur de clé](/fr/vehicles-keys/guides/key-cloning). Le propriétaire garde sa clé.

```lua Event
TriggerServerEvent("vehicles_keys:switchLock", plate)
```

### Paramètres

| Nom    | Type de donnée | Description                |
| ------- | --------- | ------------------------------ |
| `plate` | string    | La plaque du véhicule          |
