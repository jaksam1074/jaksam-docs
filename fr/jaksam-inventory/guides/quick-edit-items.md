---
title: "Édition rapide des objets"
icon: "table-cells"
description: "Modifie le poids, les piles, la rareté et le nom de nombreux objets en même temps, comme dans un tableur"
---

L'onglet **Objets** de `/inventory` a deux vues : **Parcourir**, qui ouvre un objet à la fois, et **Édition rapide**, un tableau que tu modifies directement.

<Frame>
  ![Le tableau Édition rapide de l'onglet Objets](/images/quick-edit-items.jpg)
</Frame>

## Modifier

- Clique sur une case et tape. **Entrée** et les flèches passent d'une case à l'autre, **Échap** remet la valeur enregistrée
- Les cases modifiées sont mises en évidence. Les valeurs fausses (un mot dans un poids) passent en rouge et bloquent l'enregistrement jusqu'à ce que tu les corriges
- Coche des lignes à gauche (Maj+clic coche une plage), va sur une case et clique sur **Remplir les lignes sélectionnées** : sa valeur va dans la même colonne de chaque ligne cochée
- Colle dans une case des cellules copiées depuis Excel ou Google Sheets pour remplir les lignes en dessous (ou seulement les lignes cochées), aussi plusieurs colonnes à la fois. Les lignes sont remplies par position, pas par ID : garde-les dans le même ordre que le tableau
- **Copier le tableau** copie les lignes que tu vois, pour les coller dans un tableur

## Enregistrer

**Enregistrer** écrit toutes les modifications d'un coup (le bouton compte les objets modifiés), avec une seule sauvegarde de ton fichier d'objets, et les joueurs voient les nouvelles valeurs tout de suite. Si une valeur est fausse, rien n'est enregistré. **Abandonner les modifications** jette toutes les modifications non enregistrées, après confirmation.

Colonnes : nom, poids, empilable, max par emplacement, rareté, ferme l'inventaire, taille dans la grille, expiration. L'image, l'ID et le type sont en lecture seule, et tout le reste reste dans l'éditeur d'objets. Les objets créés par un autre script sont grisés et ne peuvent pas être modifiés ici.
