---
title: "Inventaire Admin (Omnipack)"
description: "Accède et gère l'omnipack admin, et configure des permissions réservées à l'omnipack"
icon: "warehouse"
---

Si tu as déjà les permissions admin (tu peux le vérifier en tapant `/inventory` en jeu), tu peux ouvrir l'omnipack en ouvrant simplement ton inventaire (F2), puis en appuyant sur F1.

<Warning>
  Déplacer un item **VERS** l'omnipack le **supprimera**.
</Warning>

<Frame>
  ![Omnipack screenshot](/images/omnipack-screenshot.png)
</Frame>

## Accès uniquement à l'omnipack

Si tu veux donner l'accès **uniquement** à l'omnipack sans donner accès au menu admin et aux commandes, utilise la permission spécifique :

```bash
add_ace identifier.license:26240584e4v4ca31b22d247b8be6921a8d22j6m1 jaksam_inventory.omnipack allow # N'autorise que la permission omnipack
```

Avec cette permission, le joueur pourra :

<CardGroup cols={2}>
  <Card title="Peut faire" icon="check">
    Utiliser l'omnipack (F1 dans l'inventaire)
  </Card>

  <Card title="Ne peut pas faire" icon="xmark">
    Ouvrir le menu admin (`/inventory`)

    Utiliser les commandes admin (`/giveitem`, `/removeitem`, etc.)
  </Card>
</CardGroup>

## Accès du staff aux inventaires des joueurs

Les modérateurs peuvent ouvrir l'inventaire des autres joueurs sans le menu admin. Donne-leur la permission dédiée :

```bash
add_ace group.moderator jaksam_inventory.openinventory allow # Seulement /openinventory sur les inventaires de joueurs
```

Avec cette permission, le joueur peut utiliser `/openinventory <id serveur ou identifiant du personnage>` pour ouvrir l'inventaire d'un joueur, connecté ou non, et déplacer ses objets. Il ne peut toujours pas ouvrir le menu admin, l'omnipack, les caches, les coffres ni aucun autre type d'inventaire. Les admins complets (`jaksam_inventory` ou `jaksam`) l'ont déjà, rien à changer pour eux.

## Accès du staff à des commandes précises

Ces commandes ont leur propre permission, tu peux donc donner une seule commande à un modérateur sans le menu admin (`/inventory`, le menu admin lui-même, demande toujours la permission complète) :

| Permission | Commande |
|---|---|
| `jaksam_inventory.openinventory` | `/openinventory` (inventaires de joueurs uniquement) |
| `jaksam_inventory.giveitem` | `/giveitem` |
| `jaksam_inventory.removeitem` | `/removeitem` |
| `jaksam_inventory.clearinventory` | `/clearinventory` |
| `jaksam_inventory.omnipack` | l'omnipack (F1 dans l'inventaire) |

```bash
add_ace group.moderator jaksam_inventory.giveitem allow # Seulement /giveitem
```

Rien d'autre n'est nécessaire : pas de permission `command.giveitem`. Un joueur sans la permission reçoit un message en jeu. Les admins complets (`jaksam_inventory` ou `jaksam`) les ont déjà toutes.

<Note>
  Les noms commencent par la **Permission ACE** réglée dans **Paramètres** → **Général** (`jaksam_inventory` si tu ne l'as pas changée). Si tu l'as changée en `myinv`, les permissions deviennent `myinv.giveitem`, `myinv.openinventory` et ainsi de suite.
</Note>
