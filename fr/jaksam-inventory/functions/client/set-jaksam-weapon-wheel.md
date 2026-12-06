---
title: "Set jaksam weapon wheel"
description: "Active ou désactive la roue des armes de jaksam au runtime."
icon: "circle-dot"
---

Active ou désactive la roue des armes de jaksam au runtime, pour le joueur qui l'exécute. Utile quand tu dois empêcher les joueurs de changer d'arme via la roue pendant certains scénarios (cinématiques, minijeux, etc.).

<CodeGroup>

```lua Export
exports['jaksam_inventory']:setJaksamWeaponWheel(state)
```

```lua Example
-- Désactive la roue des armes jaksam pendant une cinématique
exports['jaksam_inventory']:setJaksamWeaponWheel(false)
-- ... code de la cinématique ...
exports['jaksam_inventory']:setJaksamWeaponWheel(true) -- Réactive ensuite
```

</CodeGroup>

### Paramètres

| Nom | Type de donnée | Description |
| --- | --- | --- |
| `state` | boolean \| nil | Si true, la roue des armes jaksam est activée. Si false, elle est désactivée et fermée immédiatement si elle est ouverte. Si nil, utilise l'état interne actuel |

### Valeur de retour

Aucune.

## La roue des armes jaksam

La roue fonctionne comme celle de GTA : les joueurs **maintiennent TAB**, visent un secteur et relâchent pour prendre cette arme en main. Un **appui court** sur TAB affiche toujours la barre rapide.

- **Un secteur par classe** : Pistolets, Mitraillettes, Fusils, Fusils à pompe, Fusils de précision, Lourdes, Corps à corps, Lancer. Utilise la molette ou les flèches pour passer d'une arme à l'autre dans une classe
- **Le centre** affiche les balles dans le chargeur par rapport à sa vraie taille, la réserve que le joueur porte, la durabilité et les accessoires
- **Les poings** sont le premier choix du secteur Corps à corps : les choisir range l'arme
- Avec la [roue d'usage rapide](/fr/jaksam-inventory/guides/quick-use-wheel) activée, **Q** et **E** passent à un deuxième onglet avec la nourriture, les boissons et les objets de soin

Elle est **désactivée par défaut**. Active-la dans `/inventory` → **Paramètres** → **Armes** :

| Option | Par défaut | Ce qu'elle fait |
|---|---|---|
| **Activer la roue des armes** | Désactivé | Les joueurs maintiennent TAB pour choisir une arme dans la roue |
| **Regrouper les armes par classe, comme GTA** | Activé | Un secteur par classe. Désactivé : un secteur par arme |
| **Durée d'appui pour ouvrir la roue (millisecondes)** | 200 | Combien de temps les joueurs maintiennent la touche avant que la roue s'ouvre, de 100 à 1000. Un appui plus court affiche la barre rapide |

### Raccourcis clavier

Les joueurs peuvent changer les touches dans **Menu pause** → **Paramètres** → **Attribution des touches** → **FiveM** :

- **Roue des armes (maintenir)**, TAB par défaut. Ce raccourci a un nouveau nom depuis la version 2.0 : les joueurs qui avaient changé l'ancien « Open Weapon Wheel (Test) » attribuent une fois le nouveau
- **Revenir à l'arme précédente**, seulement quand la roue est activée. Il n'a pas de touche, sauf si tu règles `client.weaponWheel.quickSwapKey` dans `jaksam_inventory_data/current_config.json`, par exemple `"x"`

<Note>
  `setJaksamWeaponWheel(false)` arrête seulement la roue des armes. Un joueur qui a attribué une touche à la roue d'usage rapide peut toujours ouvrir celle-ci.
</Note>
