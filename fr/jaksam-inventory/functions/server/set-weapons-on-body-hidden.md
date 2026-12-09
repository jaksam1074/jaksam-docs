---
title: "Set weapons on body hidden"
description: "Cache ou affiche les armes et les objets visibles sur le corps d'un joueur, pour tous les joueurs autour."
icon: "eye-slash"
---

Cache ou affiche les armes et les objets qu'un joueur porte sur le corps (voir [Armes visibles sur le corps](/fr/jaksam-inventory/guides/weapons-on-body)), pour tous les joueurs autour. Ils restent cachés jusqu'à ce que tu les affiches de nouveau ou que le joueur se déconnecte, même après un respawn. Un objet porté dans les bras n'est pas concerné.

Pratique quand c'est le serveur qui décide, par exemple pendant qu'un joueur est dans un magasin de vêtements ou un vestiaire d'uniformes.

<CodeGroup>

```lua Export
exports['jaksam_inventory']:setWeaponsOnBodyHidden(playerId, hidden)
```

```lua Example
-- Cacher les armes d'un joueur pendant qu'il est dans un magasin de vêtements
exports['jaksam_inventory']:setWeaponsOnBodyHidden(playerId, true)
-- ... le joueur quitte le magasin ...
exports['jaksam_inventory']:setWeaponsOnBodyHidden(playerId, false)

-- Passer de caché à visible
local hidden = exports['jaksam_inventory']:setWeaponsOnBodyHidden(playerId)
```

</CodeGroup>

### Paramètres

| Nom | Type de donnée | Description |
| --- | --- | --- |
| `playerId` | number | L'ID serveur du joueur |
| `hidden` | boolean \| nil | true les cache, false les affiche de nouveau. Laisse-le vide (nil) pour passer de l'un à l'autre |

### Valeur de retour

| Nom | Type de donnée | Description |
| --- | --- | --- |
| `hidden` | boolean | true si elles sont cachées après l'appel |

### Notes

Les joueurs dont le personnage est un animal n'affichent jamais d'armes sur le corps, sans appeler cet export.

Le même export existe côté client : [Set weapons on body hidden](/fr/jaksam-inventory/functions/client/set-weapons-on-body-hidden). Les deux changent la même valeur, donc un côté peut afficher ce que l'autre a caché.
