---
title: "Vêtements en objets"
icon: "shirt"
description: "Transforme ce que portent les joueurs en objets, qu'ils enfilent en les glissant sur le personnage"
---

Avec **Vêtements en objets** activé, chaque pièce que porte un personnage est un vrai objet. Les joueurs voient leur personnage entre les panneaux de l'inventaire, avec les pièces portées à côté, et s'habillent en faisant glisser.

<Frame>
  ![Vêtements en objets](/images/clothing-as-items.png)
</Frame>

## L'activer

Ouvre `/inventory` → **Paramètres** → **Général** → coche **Vêtements en objets** → **Appliquer les changements**.

L'option est **désactivée par défaut** : un serveur qui se met à jour ne voit aucun changement tant que tu ne l'actives pas.

<Note>
  La première fois qu'un personnage apparaît avec l'option activée, les vêtements enregistrés pour lui deviennent des objets, donc rien n'est perdu. Les sacs et les gilets ne deviennent pas des objets et restent comme ils sont.
</Note>

## Comment les joueurs l'utilisent

<CardGroup cols={2}>
  <Card title="Mettre une pièce" icon="arrow-right-to-bracket">
    Fais glisser une veste, un chapeau ou des chaussures de l'inventaire sur le personnage.
  </Card>
  <Card title="Retirer une pièce" icon="arrow-right-from-bracket">
    Fais glisser son icône depuis le côté du personnage vers la grille.
  </Card>
  <Card title="Changer de tenue" icon="shirt">
    Dépose un objet **Outfit** sur le personnage : toutes les pièces qu'il contient sont mises d'un coup, et les pièces portées à ces endroits vont dans cette tenue. Une tenue avec seulement un chapeau et des lunettes ne change que ces deux pièces.
  </Card>
  <Card title="Créer une tenue" icon="box-open">
    Dépose un vêtement sur un autre pour créer un Outfit (il occupe 2 x 2 emplacements), puis fais-y glisser d'autres vêtements. Une tenue vide ne peut pas être portée.
  </Card>
</CardGroup>

La caméra cadre le vrai personnage à pied. Dans un véhicule, devant un mur, dans l'eau, ou quand le joueur choisit la vue compacte (bouton en bas à droite du personnage), une silhouette dessinée prend sa place et tout fonctionne pareil. Le choix de vue de chaque joueur est mémorisé.

## Bon à savoir

- Les vêtements ont un poids et peuvent être échangés, volés et perdus comme n'importe quel objet
- Une pièce se souvient du corps pour lequel elle a été faite : un personnage féminin ne peut pas porter une veste d'homme
- Les vêtements achetés dans un magasin de vêtements deviennent des objets la prochaine fois que le joueur ouvre l'inventaire ou apparaît, et la pièce qu'ils remplacent va dans les poches
- Les uniformes de métier mis au vestiaire restent portés : seule la pièce que tu déplaces change
- Pris en charge aujourd'hui : **skinchanger** avec **esx_skin** (ESX). Les autres scripts de vêtements fonctionnent comme avant tant que l'option est désactivée
