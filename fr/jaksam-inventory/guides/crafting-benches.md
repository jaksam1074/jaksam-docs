---
title: "Établis de fabrication"
icon: "hammer"
description: "Place des établis où les joueurs fabriquent à partir de recettes, avec des plans, des outils et une file d'attente"
---

Les établis permettent aux joueurs de transformer des matériaux en armes, nourriture ou outils, à l'endroit que tu choisis. Les fabrications passent dans une file d'attente : les joueurs peuvent partir et récupérer les résultats plus tard, même après un redémarrage du serveur.

<Frame>
  ![Un établi d'armurier avec ses recettes, sa file d'attente et sa sortie](/images/crafting-benches.jpg)
</Frame>

## Créer un établi

<Steps>
  <Step title="Ouvre l'onglet Fabrication">
    `/inventory` → **Fabrication** → **Créer un établi**, ou **Ajouter un modèle** pour un établi prêt à l'emploi (Gunsmith bench, Kitchen ou Mechanic bench) : l'éditeur s'ouvre déjà rempli, il ne reste qu'à choisir l'endroit.
  </Step>
  <Step title="Place-le">
    Dans l'onglet **Général**, ajoute au moins une coordonnée : **Ajouter là où je suis** prend ta position, **Choisir les coords** sur une ligne le place dans le monde. Dans **Ce qui se trouve à l'établi**, choisis rien (seulement le marqueur), un prop ou un ped.
  </Step>
  <Step title="Ajoute des recettes">
    Dans l'onglet **Recettes**, pour chaque recette, choisis l'objet fabriqué et la **Quantité produite**, les ingrédients, le temps et, si tu veux, une catégorie et un plan.
  </Step>
  <Step title="Enregistre">
    Clique sur **Créer**. L'établi apparaît tout de suite en jeu, sans redémarrage.
  </Step>
</Steps>

## Recettes

| Option | Ce qu'elle fait |
|---|---|
| Ingrédients | Retirés quand la fabrication entre dans la file, pour chaque fabrication mise en file. Annuler une fabrication les rend |
| **Outil, conservé** | L'ingrédient reste dans l'inventaire et perd l'**Usure par fabrication (%)** que tu définis |
| **Temps (secondes)** | La durée d'une fabrication. Une fabrication produit la **Quantité produite**, les fabrications se font l'une après l'autre |
| Plan | La recette reste bloquée tant que le joueur n'a pas cet objet sur lui |

Les plans sont des objets de type `blueprint`. Mets `uses` dans leurs métadonnées pour le nombre de fabrications qu'ils permettent, sans ça ils ne s'épuisent jamais. Ou active **Paramètres** → **Fabrication** → **Les plans apprennent la recette à l'utilisation** : utiliser un plan depuis l'inventaire débloque alors sa recette pour ce personnage définitivement, et le consomme.

## À l'établi

Les joueurs appuient sur **E** à l'établi (ou utilisent **Utiliser l'établi** avec ox_target ou qb-target, quand l'établi a un prop ou un ped) : ils voient la liste des recettes, les ingrédients qu'ils ont et ceux qu'il faut, une quantité, **Fabriquer** et la file d'attente. Les objets terminés attendent dans la sortie de l'établi, qui est personnelle à chaque personnage. Quand la sortie est pleine, les fabrications suivantes attendent que les joueurs en retirent des objets.

## Restrictions

L'onglet **Accès** limite un établi à **Certains métiers seulement** ou **Certains gangs seulement** (**Public** par défaut). Le serveur vérifie la distance, le métier et le gang à chaque fabrication.

## Bon à savoir

- **Paramètres** → **Fabrication** → **Établis** désactive tous les établis sans rien supprimer
- Supprimer un établi rend les ingrédients des fabrications encore dans la file, mais les objets qui attendent dans ses sorties sont perdus
- **Emplacements de sortie** (20 par défaut) règle la taille de la sortie de chaque joueur

## Pour les développeurs

Enregistre les hooks serveur avec `exports['jaksam_inventory']:registerHook(name, function(payload) ... end)` :

- `onPreCraft` s'exécute avant que quoi que ce soit soit retiré. Renvoie `false` (et, si tu veux, un message) pour annuler. Le payload contient `playerId`, `identifier`, `benchId`, `recipeId`, `itemName`, `amount` (fabrications mises en file), `outputAmount` et `inventoryId`
- `onPostCraft` s'exécute une fois par fabrication terminée, quand elle arrive dans la sortie, même si le joueur est déconnecté (`playerId` vaut alors nil). Le payload contient `identifier`, `benchId`, `recipeId`, `itemName`, `amount` (la Quantité produite) et `inventoryId` (la sortie)
