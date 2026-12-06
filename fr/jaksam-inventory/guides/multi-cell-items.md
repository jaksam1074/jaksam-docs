---
title: "Objets sur plusieurs cases"
icon: "table-cells-large"
description: "Faire occuper plus d'une case de l'inventaire aux gros objets, comme les fusils ou les caisses à outils"
---

Un objet peut occuper plus d'une case de la grille : un fusil de 3 cases de large, une caisse à outils de 2 x 2. Les joueurs voient un seul gros objet sur ses cases, le déplacent par n'importe quelle partie et voient où il va atterrir avant de le lâcher.

Les tailles comptent dans l'inventaire du joueur, les coffres, les boîtes à gants, les stockages et les sacs. Les magasins, l'omnipack, les objets au sol et les poubelles affichent toujours chaque objet sur une case.

## Définir une taille

### En jeu

1. Ouvre `/inventory` et va dans **Objets**
2. Clique sur l'objet pour le modifier
3. Dans **Taille dans la grille**, clique sur la case où l'objet se termine : la zone colorée depuis le coin en haut à gauche est sa taille
4. Clique sur **Enregistrer**

1 x 1 est un objet normal. Le changement s'applique tout de suite, y compris aux objets que les joueurs possèdent déjà.

### Dans items.lua

Ajoute `size` à l'objet dans `jaksam_inventory_data/items.lua` :

```lua
['WEAPON_CARBINERIFLE'] = {
    label = 'Carbine Rifle',
    weight = 3.0,
    stackable = false,
    type = 'weapon',
    size = { w = 3, h = 1 }, -- 3 cases de large, 1 de haut
},
```

### Depuis un autre script

`registerItem` accepte aussi `size` :

```lua
exports['jaksam_inventory']:registerItem('big_crate', {
    label = 'Big Crate',
    weight = 10.0,
    stackable = false,
    size = { w = 2, h = 2 },
})
```

## En jeu

- **Glisser** : l'objet se pose avec sa case en haut à gauche là où se trouve la case en haut à gauche de l'objet déplacé, la partie sous le curseur reste donc sous le curseur
- **Aperçu** : pendant le déplacement, une zone verte montre où l'objet irait, une zone rouge qu'il ne rentre pas
- **Lâcher sur un gros objet** : chacune de ses cases agit comme l'objet lui-même, pour empiler, échanger, ranger quelque chose dans un sac ou monter un accessoire d'arme
- **Échanges** : deux objets s'échangent seulement si chacun rentre à la place de l'autre
- **Hotbar** : un gros objet dans la première rangée de l'inventaire du joueur fonctionne avec la touche de hotbar de sa case en haut à gauche, les touches des autres cases qu'il couvre restent vides
- **Poids** : il compte comme avant, la taille est une limite en plus

## Bon à savoir

- **Changer une taille plus tard** : les objets qui ne rentrent plus là où ils sont se déplacent seuls vers la première place libre. S'il n'y a pas de place, ils restent dans leur case affichés sur une seule case et ne sont jamais supprimés, jusqu'à ce que le joueur les déplace vers une zone libre
- **Limites** : un objet peut être au plus aussi large que la grille (5 cases). Les objets ne pivotent pas
- **Petits inventaires** : un objet ne rentre que dans un inventaire avec assez de rangées. Un sac de 4 cases ou le coffre d'une moto de 5 n'ont qu'une rangée, rien de plus haut que 1 n'y rentre : donne-leur plus de cases ou garde ces objets à 1 de haut
- **Pour les développeurs** : un objet est toujours enregistré dans une seule case, celle en haut à gauche, les exports renvoient donc les mêmes données qu'avant. `canCarryItem` compte la place libre pour toute la taille, et `addItem` avec une case où l'objet ne rentre pas le place au premier endroit où il rentre
