---
title: "Roue d'usage rapide"
icon: "burger"
description: "Les joueurs mangent, boivent et se soignent depuis une roue, sans ouvrir l'inventaire"
---

Les joueurs maintiennent une touche, visent un burger, une bouteille d'eau ou un bandage, et relâchent : l'objet est utilisé avec son animation, sa barre de progression et son temps de recharge normaux, comme s'ils avaient appuyé sur sa touche de la barre rapide. Chaque objet s'affiche une seule fois, avec le nombre que le joueur en porte.

<Frame>
  ![La roue d'usage rapide avec de l'eau, du pain, un bandage et une trousse de soins](/images/quick-use-wheel.jpg)
</Frame>

## Comment les joueurs l'ouvrent

<CardGroup cols={2}>
  <Card title="Avec leur propre touche" icon="keyboard">
    Dans **Menu pause** → **Paramètres** → **Attribution des touches** → **FiveM**, les joueurs attribuent une touche à **Roue d'usage rapide (maintenir) : manger, boire, se soigner** et la maintiennent. Il n'y a pas de touche par défaut, donc personne ne reçoit un raccourci qu'il n'a pas demandé.
  </Card>
  <Card title="Dans la roue des armes" icon="circle-dot">
    Avec la roue des armes personnalisée activée (**Paramètres** → **Armes** → **Activer la roue des armes**), la roue a un deuxième onglet : les joueurs maintiennent la touche de la roue des armes et appuient sur **Q** ou **E** pour passer des armes aux objets. La roue se rouvre sur le dernier onglet utilisé, et sur les objets quand le joueur n'a pas d'arme.
  </Card>
</CardGroup>

La roue ne s'ouvre pas quand l'inventaire est ouvert, ni quand le joueur ne peut pas utiliser l'inventaire (mort, menotté, ou bloqué par un autre script).

## Choisir ce qui apparaît

Ouvre `/inventory` → **Paramètres** → **Roue d'usage rapide** :

<ParamField path="Activer la roue d'usage rapide" type="case à cocher" default="activé">
  Désactivée, la touche ne fait rien et la roue des armes n'a pas d'onglet objets.
</ParamField>

<ParamField path="Ajouter d'eux-mêmes nourriture, boissons et soins" type="case à cocher" default="activé">
  Chaque objet qui change la faim, la soif ou la santé, ou qui joue une animation quand on l'utilise. Les armes, les munitions et les sacs ne sont jamais ajoutés.
</ParamField>

<ParamField path="Nombre maximum d'objets dans la roue (1 à 12)" type="nombre" default="8">
  Les objets placés en premier dans l'inventaire obtiennent les places.
</ParamField>

<ParamField path="Aussi dans la roue, quand ils sont portés" type="liste d'objets" default="water, medkit, armour">
  Ces objets apparaissent quand le joueur les porte, même sans effet d'utilisation, par exemple des objets qu'un autre script rend utilisables. Clique sur **Ajouter un objet** pour en ajouter un.
</ParamField>

Clique sur **Appliquer les changements**. Un joueur qui n'a rien qui convient voit « Rien à manger, à boire ou pour te soigner ».

## Pour les serveurs qui se mettent à jour

La roue est activée dès que la nouvelle version démarre, mais personne ne la remarque tant qu'il n'attribue pas une touche ou n'ouvre pas la roue des armes. Pour la cacher complètement, décoche **Activer la roue d'usage rapide**.
