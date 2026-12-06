---
title: "Taille du coffre et de la boîte à gants par classe de véhicule"
icon: "car-side"
description: "Règle ce que porte une citadine, un SUV ou un van, directement depuis le menu admin"
---

Chaque classe de véhicule (citadines, berlines, SUV, vans, etc.) peut avoir sa propre taille de coffre et de boîte à gants, réglée depuis un tableau du menu admin au lieu d'un fichier.

<Frame>
  ![Le tableau des tailles de coffre par classe de véhicule dans les paramètres](/images/vehicle-class-sizes.jpg)
</Frame>

## Changer une taille

1. Ouvre `/inventory` → **Paramètres** → **Coffre et boîte à gants par classe de véhicule**
2. Choisis **Coffre** ou **Boîte à gants** au-dessus du tableau
3. Change **Poids max (kg)** ou **Emplacements** d'une classe
4. Clique sur **Appliquer les changements**

Le tableau arrive rempli avec les tailles que ton serveur utilise aujourd'hui, et les noms des classes sont ceux du jeu. Un changement s'applique la prochaine fois que ce coffre ou cette boîte à gants s'ouvre, sans redémarrage. Laisse un champ vide, ou à 0, pour utiliser la valeur par défaut : le champ l'affiche en gris.

<Note>
  Une classe grisée avec **Aucun pour cette classe** n'a pas de coffre ou pas de boîte à gants du tout, comme réglé dans `vehicles.lua`.
</Note>

## Quelle taille l'emporte

De la plus précise à la plus générale :

1. Une taille réglée pour un seul modèle de voiture dans `jaksam_inventory_data/_data/vehicles.lua` (`trunkByModel`, `gloveboxByModel`)
2. Ce tableau
3. Les tailles par classe de `vehicles.lua` (`trunkByClass`, `gloveboxByClass`)
4. Les lignes **Coffre** et **Boîte à gants** de **Paramètres** → **Tailles des inventaires**, qui indiquent maintenant qu'elles ne servent qu'aux classes laissées vides

## Pour les serveurs qui se mettent à jour

Rien ne change : le tableau affiche les tailles que tu avais déjà, et seuls les nombres que tu changes sont enregistrés. Une classe que tu ne touches jamais continue de suivre `vehicles.lua`.
