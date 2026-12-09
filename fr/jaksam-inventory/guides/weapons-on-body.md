---
title: "Armes visibles sur le corps"
icon: "person-rifle"
description: "Montre les armes que les joueurs portent sans les tenir en main : armes longues dans le dos, un pistolet sur la cuisse, et n'importe quel objet où tu veux"
---

<Warning>
  **C'est activé par défaut après la mise à jour.** Pour le désactiver : `/inventory` → **Paramètres** → **Visible sur le personnage** → décoche **Montrer armes et équipement sur le corps** → **Appliquer les changements**.
</Warning>

Les armes qu'un joueur porte sans les tenir en main sont visibles par tout le monde autour : les armes longues dans le dos, le premier pistolet sur la cuisse. L'arme en main n'est jamais affichée deux fois, et rien n'est affiché quand le joueur est assis dans un véhicule.

<Frame>
  ![Un fusil dans le dos et un pistolet sur la cuisse](/images/weapons-on-body.jpg)
</Frame>

## Paramètres

Ouvre `/inventory` → **Paramètres** → **Visible sur le personnage** :

<ParamField path="Montrer armes et équipement sur le corps" type="case à cocher" default="activé">
  Active ou désactive toute la fonction. Les objets que tu as placés sur le corps depuis l'éditeur d'objets suivent aussi cette option.
</ParamField>

<ParamField path="Armes longues dans le dos" type="Aucune, 1 ou 2" default="2">
  Combien de fusils, fusils à pompe, mitraillettes, fusils de précision et mitrailleuses s'affichent dans le dos. Les autres restent cachées.
</ParamField>

<ParamField path="Métiers qui ne montrent rien sur le corps" type="métiers">
  Les joueurs qui ont un de ces métiers n'affichent rien sur le corps, par exemple les policiers en service. Choisis les métiers avec le bouton mallette, et le grade à partir duquel ça s'applique.
</ParamField>

Clique sur **Appliquer les changements** pour enregistrer. Les joueurs voient le changement tout de suite.

## Ce qui s'affiche et où

| Porté | Où il s'affiche |
|---|---|
| Fusils, fusils à pompe, mitraillettes, fusils de précision, mitrailleuses | Dans le dos, jusqu'au nombre réglé dans **Armes longues dans le dos** |
| Le premier pistolet | Sur la cuisse droite |
| Les autres pistolets, armes de corps à corps, armes de lancer | Nulle part, sauf si tu leur donnes un emplacement |
| Un objet avec un emplacement réglé dans l'éditeur d'objets | Là où tu l'as réglé |

Seul ce qui se trouve dans l'inventaire du joueur lui-même s'affiche. Les armes rangées dans un sac restent cachées.

## Donner à un objet son propre emplacement sur le corps

N'importe quel objet peut s'afficher sur le corps, une arme pour la placer ailleurs ou un objet normal comme une radio ou un sac :

1. Ouvre `/inventory` → **Objets** et clique sur l'objet
2. Va dans l'onglet **Monde**
3. Sous **Visible sur le personnage**, coche **Le montrer sur le corps**
4. Remplis **Modèle du prop** (par exemple `prop_cs_hand_radio`), choisis **Où** (Dos, Poitrine, Ceinture, Cuisse droite, Cuisse gauche) et ajuste la position (en mètres) et la rotation (en degrés)
5. Clique sur **Aperçu** : ton propre personnage affiche le prop pendant quelques secondes
6. Clique sur **Enregistrer**

<Note>
  Un objet qui a son propre emplacement ne suit plus les règles du dos et de la cuisse ci-dessus : il va toujours là où tu l'as réglé, même si c'est une arme.
</Note>

## Animaux et tes propres scripts

Les joueurs dont le personnage est un animal n'affichent rien sur le corps.

Pour cacher les armes d'un joueur depuis un autre script, par exemple pendant une cinématique ou dans un magasin de vêtements, utilise l'export [Set weapons on body hidden](/fr/jaksam-inventory/functions/client/set-weapons-on-body-hidden) côté client ou [sa version serveur](/fr/jaksam-inventory/functions/server/set-weapons-on-body-hidden).

## Pour les serveurs qui se mettent à jour

La fonction est activée dès que la nouvelle version démarre, avec 2 armes longues dans le dos. Si ton serveur affiche déjà les armes sur le corps avec un autre script, décoche **Montrer armes et équipement sur le corps** pour que les joueurs ne les voient pas en double.
