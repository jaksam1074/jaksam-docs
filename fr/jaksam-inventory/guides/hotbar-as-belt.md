---
title: "Barre rapide en ceinture"
icon: "grip-lines"
description: "Sors les emplacements 1-5 du sac pour en faire une ceinture à part, sans perdre de place"
---

Avec la ceinture activée, les cinq emplacements de la barre rapide quittent la grille du sac et deviennent une bande à part sous l'inventaire du joueur. Le sac récupère une rangée entière, donc aucune place n'est perdue. Les touches 1-5 utilisent toujours les emplacements de la ceinture, comme avant.

<Frame>
  ![La ceinture sous l'inventaire du joueur, avec un fusil et un pistolet](/images/hotbar-as-belt.jpg)
</Frame>

## L'activer

Ouvre `/inventory` → **Paramètres** → **Barre rapide** :

<ParamField path="Barre rapide en ceinture" type="case à cocher" default="désactivé">
  Les emplacements 1-5 deviennent une ceinture affichée sous l'inventaire du joueur, et l'inventaire gagne une rangée.
</ParamField>

<ParamField path="Armes uniquement depuis la ceinture" type="case à cocher" default="désactivé">
  Une arme ne peut être prise en main que depuis la ceinture. La roue des armes n'affiche que les armes de la ceinture. Nécessite **Barre rapide en ceinture** activé.
</ParamField>

Clique sur **Appliquer les changements**. Les joueurs voient la ceinture la prochaine fois qu'ils ouvrent l'inventaire.

## En jeu

- **Ce que les joueurs mettent sur la ceinture reste à eux de le gérer.** Les magasins, les métiers, la fabrication et les autres scripts n'y mettent jamais d'objets, et quand un script retire un objet, il le prend d'abord dans le sac
- **Objets d'un seul emplacement uniquement.** Un objet plus grand ne peut pas aller sur la ceinture : « Seuls les objets d'un emplacement vont sur la ceinture ». Les gros objets déjà dans les emplacements 1-5 au moment où tu l'actives passent tout seuls dans le sac
- **Armes uniquement depuis la ceinture** : un joueur qui essaie d'équiper une arme depuis le sac reçoit « Les armes se prennent uniquement depuis la ceinture »
- **Les fouilles, les braquages et le staff** voient la ceinture avec le reste de l'inventaire, et peuvent y prendre des objets comme d'habitude

## Pour les serveurs qui se mettent à jour

Rien ne change tant que tu ne coches pas **Barre rapide en ceinture**. L'activer ou la désactiver plus tard ne pose aucun risque : les objets ne sont jamais supprimés, et les inventaires des joueurs connectés se mettent à jour tout de suite.
