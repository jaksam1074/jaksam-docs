---
title: "Set weapons on body hidden"
description: "Cache ou affiche les armes et les objets visibles sur le corps du joueur, pour tous les joueurs autour."
icon: "eye-slash"
---

Cache ou affiche les armes et les objets que le joueur porte sur le corps (voir [Armes visibles sur le corps](/fr/jaksam-inventory/guides/weapons-on-body)), pour tous les joueurs autour. Ils restent cachés jusqu'à ce que tu les affiches de nouveau ou que le joueur se déconnecte, même après un respawn. Un objet porté dans les bras n'est pas concerné.

Pratique pour les cinématiques, les magasins de vêtements ou les scripts qui permettent à un joueur de cacher ce qu'il porte.

<CodeGroup>

```lua Export
exports['jaksam_inventory']:setWeaponsOnBodyHidden(hidden)
```

```lua Example
-- Les cacher pendant une cinématique
exports['jaksam_inventory']:setWeaponsOnBodyHidden(true)
-- ... code de la cinématique ...
exports['jaksam_inventory']:setWeaponsOnBodyHidden(false)

-- Passer de caché à visible avec une commande
RegisterCommand('conceal', function()
    local hidden = exports['jaksam_inventory']:setWeaponsOnBodyHidden()
    print(hidden and 'Weapons hidden' or 'Weapons shown')
end)
```

</CodeGroup>

### Paramètres

| Nom | Type de donnée | Description |
| --- | --- | --- |
| `hidden` | boolean \| nil | true les cache, false les affiche de nouveau. Laisse-le vide (nil) pour passer de l'un à l'autre |

### Valeur de retour

| Nom | Type de donnée | Description |
| --- | --- | --- |
| `hidden` | boolean | true si elles sont cachées après l'appel |

### Notes

Les joueurs dont le personnage est un animal n'affichent jamais d'armes sur le corps, sans appeler cet export.

Le même export existe côté serveur : [Set weapons on body hidden](/fr/jaksam-inventory/functions/server/set-weapons-on-body-hidden). Les deux changent la même valeur, donc un côté peut afficher ce que l'autre a caché.
