---
title: "Porter les gros objets dans les bras"
icon: "box"
description: "Les gros objets se portent dans les bras avec une vraie pose, un à la fois, et se posent avec une seule touche"
---

Certains objets sont trop gros pour les poches : une caisse de rangement, une mallette, un carton de marchandises. Avec cette option activée, un joueur qui en a un le tient dans ses bras avec une vraie pose, et tout le monde le voit. Il le pose avec une seule touche.

<Frame>
  ![Un joueur qui porte une caisse de rangement, avec la touche pour la poser au-dessus](/images/carry-items.jpg)
</Frame>

## L'activer

Ouvre `/inventory` → **Paramètres** → **Visible sur le personnage** → coche **Porter les gros objets dans les bras** → **Appliquer les changements**.

L'option est **désactivée par défaut**, y compris pour les serveurs qui se mettent à jour.

## Ce que les joueurs peuvent faire ou non

| Style | Pendant le port |
|---|---|
| **Carton à deux bras** | Pas de course, pas de saut, pas de véhicules, pas d'armes |
| **Sac dans une main** | Marche et course normales, pas d'armes |

- **Un seul à la fois**, vérifié par le serveur. Un deuxième est refusé avec « Tu portes déjà quelque chose, pose-le d'abord », et une pile de ces objets ne peut pas être ramassée d'un coup
- Un objet porté ne peut pas aller dans le sac que le joueur a sur le dos : « C'est trop grand pour un sac, porte-le dans tes bras »
- **Pour le poser**, les joueurs appuient sur **G** : la touche s'affiche au-dessus de l'objet, et l'objet est déposé au sol là où ils se trouvent. Ils ne peuvent pas le poser quand ils sont morts, menottés, dans un véhicule ou avec l'inventaire ouvert
- Donner, déposer ou ranger l'objet depuis l'inventaire fonctionne comme pour n'importe quel objet, et les bras sont de nouveau libres

## Objets fournis

| Objet | Style | Contenu |
|---|---|---|
| **Storage Crate** (`storage_crate`) | Carton à deux bras | 16 emplacements, 40 kg |
| **Briefcase** (`storage_briefcase`) | Sac dans une main | 4 emplacements, 10 kg |

Les deux sont des conteneurs : les joueurs les ouvrent comme un sac. Les serveurs qui se mettent à jour les reçoivent aussi.

## Faire porter n'importe quel objet

1. Ouvre `/inventory` → **Objets** et clique sur l'objet
2. Va dans l'onglet **Monde**
3. Sous **Visible sur le personnage**, coche **Porté dans les bras**
4. Choisis le style, **Carton à deux bras** ou **Sac dans une main**, et le **Modèle du prop** tenu
5. Laisse la position et la rotation vides pour utiliser celles du style, ou ajuste-les, puis clique sur **Aperçu** pour le voir sur ton personnage
6. Clique sur **Enregistrer**

<Tip>
  Donne aussi une taille dans la grille aux gros objets portés (**Taille dans la grille** dans le même éditeur), pour qu'ils occupent aussi la place qu'il faut dans l'inventaire. Vois [Objets sur plusieurs cases](/fr/jaksam-inventory/guides/multi-cell-items).
</Tip>

## Changer la touche

La touche pour poser se trouve dans **Paramètres** → **Commandes** → **Touche pour poser un objet porté**. Clique dessus pour choisir une autre touche. C'est un contrôle de GTA, affiché sous forme de numéro (**47** correspond à G), les joueurs ne peuvent donc pas la changer dans leurs propres raccourcis clavier.
