---
title: "Ranger, Déposer, Tout prendre et aperçu des sacs"
icon: "wand-magic-sparkles"
description: "Les outils en un clic des panneaux de l'inventaire et l'aperçu du contenu des sacs"
---

Quatre petits outils qui évitent aux joueurs beaucoup de glisser-déposer. Ils sont tous **activés par défaut** et peuvent être désactivés un par un dans `/inventory` → **Paramètres** → **Général**.

| Option dans Paramètres → Général | Par défaut |
|---|---|
| **Afficher au survol ce que contient un objet conteneur** | Activé |
| **Bouton Déposer sur les caches et les coffres** | Activé |
| **Bouton Tout prendre sur le butin** | Activé |
| **Bouton Ranger sur les grilles** | Activé |
| **Ranger pour faire de la place aux nouveaux objets** | Désactivé |

## Aperçu des sacs

En passant la souris sur un sac, un portefeuille, une caisse à outils ou n'importe quel autre objet conteneur, tu vois les icônes de ce qu'il contient et son poids, sans l'ouvrir.

<Frame>
  ![Passer la souris sur un sac montre ce qu'il contient](/images/backpack-preview.jpg)
</Frame>

## Déposer pareils

Sur les caches, les coffres, les boîtes à gants, les sacs, les dépôts au sol et les bennes, le bouton déposer range sur ses piles chaque objet que tu portes et que l'autre inventaire contient déjà. La ligne de la barre rapide, l'arme en main, l'armure que tu portes, l'argent et les sacs restent toujours sur toi.

## Tout prendre

Met tout ce qui se trouve dans un dépôt au sol, une benne, un coffre, une boîte à gants, une cache ou un sac dans ton inventaire, jusqu'à ce que le poids ou la place manque, puis te dit combien d'objets il reste. Les objets encore cachés par une fouille ou une benne ne sont jamais pris.

Les joueurs fouillés ne sont pas inclus par défaut, pour que les braquages gardent leur rythme. Pour l'autoriser, ajoute `"player"` à `shared.quickActions.takeAllTypes` dans `jaksam_inventory_data/current_config.json`.

## Ranger

Le bouton ranger réorganise ton propre inventaire, un coffre, une boîte à gants, une cache ou un sac : les piles identiques se regroupent, les plus gros objets passent en premier et la place libre se retrouve en un seul bloc, pour qu'une arme longue rentre à nouveau. La ligne de la barre rapide, l'arme en main et les emplacements qui ont leurs propres règles ne bougent jamais.

**Ranger pour faire de la place aux nouveaux objets** : quand un achat, un don ou un script ajoute un objet qui ne rentre qu'après un rangement, l'inventaire se range d'abord tout seul, et chaque arme reste à sa place. Ça ne fonctionne que si **Bouton Ranger sur les grilles** est activé.
