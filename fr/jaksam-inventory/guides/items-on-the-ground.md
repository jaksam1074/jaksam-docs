---
title: "Vrais objets au sol"
icon: "box-open"
description: "Les objets déposés restent au sol tels qu'ils sont : un pistolet est un pistolet, un burger est un burger"
---

Quand un joueur dépose un pistolet, c'est un pistolet qui reste au sol à la place de la boîte habituelle. Les objets lancés atterrissent eux aussi tels qu'ils sont. Les joueurs les ramassent exactement comme avant.

<Frame>
  ![Un pistolet déposé au sol](/images/item-on-ground.jpg)
</Frame>

<Note>
  **Désactivé sur les serveurs qui se mettent à jour, activé sur les nouvelles installations.** Un serveur qui se met à jour garde la boîte tant que tu ne l'actives pas.
</Note>

## L'activer

Ouvre `/inventory` → **Paramètres** → **Conteneur au sol** :

<ParamField path="Afficher l'objet au sol" type="case à cocher" default="activé sur les nouvelles installations">
  Un dépôt qui contient un seul type d'objet affiche cet objet à la place de la boîte.
</ParamField>

<ParamField path="Les conteneurs au sol mixtes affichent leur objet le plus lourd" type="case à cocher" default="désactivé">
  Un dépôt avec des objets différents affiche le plus lourd. Désactivé, il reste la boîte.
</ParamField>

Clique sur **Appliquer les changements**. Les nouveaux dépôts utilisent le nouveau rendu, et un dépôt change de modèle quand son contenu change : retire le pistolet d'un dépôt mixte et il peut devenir l'objet resté à l'intérieur.

## Quel modèle est utilisé

| Objet | Modèle au sol |
|---|---|
| Armes | L'arme elle-même, rien à régler |
| Objets avec un **Modèle au sol** | Ce prop |
| Objets sans modèle | La boîte réglée dans **Paramètres** → **Conteneur au sol** → **Modèle** |

## Régler le modèle d'un objet

1. Ouvre `/inventory` → **Objets** et clique sur l'objet
2. Va dans l'onglet **Monde**
3. Écris un nom de prop dans **Modèle au sol**, par exemple `prop_cs_burger_01`
4. Clique sur **Enregistrer**

Laisse le champ vide pour garder la boîte pour cet objet.

## Bon à savoir

- Seul le rendu change : le dépôt reste un conteneur au sol, qui s'ouvre et se pousse du pied comme avant
- L'objet est posé à plat sur le sol, même sous un toit
- Un nom de prop qui n'existe pas dans le jeu affiche la boîte, rien ne casse
- Les armes utilisent toujours leur propre modèle : **Modèle au sol** sert pour les autres objets
- Une fois l'option désactivée, chaque dépôt redevient la boîte tout de suite
