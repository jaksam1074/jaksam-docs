---
title: "Véhicules de travail"
icon: "briefcase"
description: "Réserve une plaque ou un modèle de véhicule à certains métiers : ils reçoivent les clés en montant, les autres peuvent être sortis"
---

Un **véhicule de travail** est une voiture réservée à un ou plusieurs métiers. Un joueur qui a un de ces métiers reçoit ses clés dès qu'il monte. Tu peux aussi empêcher tous les autres d'entrer.

## Ajouter un véhicule de travail

<Steps>
  <Step title="Ouvre l'onglet">
    Tape `/vehiclekeys` et ouvre **Véhicule de travaille**.
  </Step>
  <Step title="Crée-le">
    Appuie sur **Nouveau véhicule de travail** et choisis le **Type** :
    - **Plaque** : une seule voiture, celle avec cette plaque
    - **Model du véhicule** : toutes les voitures de ce modèle, par exemple `police`
  </Step>
  <Step title="Choisis les métiers">
    Appuie sur **Choix du job** et coche les métiers, et les grades si seulement certains grades doivent la conduire. Tu peux chercher un métier par son nom ou son libellé.
  </Step>
  <Step title="Sors les autres (optionnel)">
    Coche **Faire sortir les joueurs sans le métier** pour empêcher tous les autres d'entrer. Coche aussi **Seulement de la place conducteur (les passagers peuvent rester)** si d'autres peuvent monter comme passagers.
  </Step>
  <Step title="Sauvegarde">
    Appuie sur **Créer**.
  </Step>
</Steps>

Clique sur un véhicule de travail dans la liste pour le modifier. **Supprimer** demande d'abord confirmation : ensuite, plus personne ne reçoit les clés de ce véhicule par lui.

## Ce que voient les joueurs

| Joueur | Ce qui se passe |
|---|---|
| A un des métiers | Il monte et conduit, les clés arrivent toutes seules |
| Pas le métier, sortie activée | "Vous ne pouvez pas entrer dans ce véhicule" et il est sorti |
| Pas le métier, sortie activée, seulement de la place conducteur | Il peut s'asseoir comme passager. À la place conducteur, il lit "Vous ne pouvez pas conduire ce véhicule" |
| Pas le métier, sortie désactivée | Traité comme n'importe quelle voiture sans clés : il doit la [démarrer aux fils](/fr/vehicles-keys/guides/hotwire-and-search) |

Les clés données par un véhicule de travail sont temporaires : elles ne restent pas après un redémarrage, le joueur les reçoit à nouveau la prochaine fois qu'il monte.

## Bon à savoir

- Une plaque ou un modèle ne peut être ajouté qu'une fois. Un doublon affiche "Cette plaque ou ce modèle est déjà un véhicule de métier"
- Les clés des véhicules de travail ne peuvent jamais être copiées avec le [programmateur de clé](/fr/vehicles-keys/guides/key-cloning)
- Les véhicules de travail ont besoin de la resource `baseevents` fournie avec chaque serveur FiveM. Vérifie qu'elle est démarrée
- Les garages de [Jobs Creator](https://fivem.jaksam-scripts.com/) donnent déjà les clés des véhicules qu'ils font apparaître, rien à configurer
