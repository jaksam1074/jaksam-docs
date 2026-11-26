---
title: "Clés en objets d'inventaire"
icon: "key"
description: "Transforme les copies de clés de voiture en vrais objets avec la plaque dessus, que les joueurs peuvent donner, perdre ou se faire voler"
---

Par défaut, chaque clé de Vehicles Keys est **virtuelle** : elle existe dans le script, pas dans l'inventaire. Avec **Les clés sont des objets d'inventaire** activé, les copies d'une clé deviennent un vrai objet avec la plaque écrite dessus. Celui qui porte l'objet peut ouvrir et démarrer cette voiture.

## L'activer

<Steps>
  <Step title="Ajoute l'objet">
    Ajoute l'objet `vehicle_key` à ton inventaire. Les blocs tout prêts sont dans [Installation > Items](/fr/vehicles-keys/installation#items).
  </Step>
  <Step title="Ouvre le panneau">
    Tape `/vehiclekeys` et ouvre **Paramètres**.
  </Step>
  <Step title="Coche l'option">
    Coche **Les clés sont des objets d'inventaire**. Le **Nom de l'objet clé** doit être le même nom que celui utilisé dans l'inventaire (`vehicle_key` par défaut).
  </Step>
  <Step title="Sauvegarde">
    Appuie sur **Appliquer les modifications**.
  </Step>
</Steps>

C'est **désactivé par défaut** : un serveur qui fait la mise à jour ne voit aucun changement tant que tu ne l'actives pas.

<Warning>
  Ça marche avec **jaksam_inventory**, **ox_inventory** (Qbox aussi) et les **inventaires QBCore**, parce qu'ils gardent la plaque à l'intérieur de l'objet. Avec un autre inventaire, les clés restent virtuelles et la console du serveur le signale.
</Warning>

<Note>
  Sur les inventaires **QBCore**, mets l'objet en `unique = true`. Sinon, les clés de voitures différentes s'empilent.
</Note>

## Options

| Option | Ce qu'elle fait |
|---|---|
| Les clés sont des objets d'inventaire | Active la fonction |
| Nom de l'objet clé | Le nom de l'objet dans ton inventaire, `vehicle_key` par défaut |
| Les copies données à d'autres joueurs sont des objets | Activée par défaut. Une copie donnée depuis la liste des clés arrive en objet |
| Les clés trouvées en fouillant une voiture sont des objets | Désactivée par défaut. Les clés trouvées avec **H** dans une voiture deviennent un objet |

## Ce qui devient un objet

| Clé | Objet ou virtuelle |
|---|---|
| Une copie que le propriétaire donne depuis la liste des clés | **Objet** (avec "Les copies données à d'autres joueurs sont des objets" activé) |
| Les clés trouvées en fouillant une voiture | **Objet** (avec "Les clés trouvées en fouillant une voiture sont des objets" activé) |
| Une copie faite par un voleur avec le [programmateur de clé](/fr/vehicles-keys/guides/key-cloning) | **Objet**, sa description indique que c'est une copie programmée |
| Les clés d'une voiture qui **appartient** au joueur | Toujours **virtuelles** : elles sont liées à la base de données, personne ne peut les voler |
| Les clés données par un autre script (un garage, une concession, la commande `/car`) | **Virtuelles** |
| Les clés d'un [véhicule de travail](/fr/vehicles-keys/guides/job-vehicles) | **Virtuelles** |
| Les clés captées avec l'[attaque relais](/fr/vehicles-keys/guides/keyless-and-relay) | **Virtuelles**, elles ne marchent plus après quelques minutes |

<Info>
  Le propriétaire d'une voiture n'a jamais besoin d'un objet pour la conduire. Les objets servent seulement pour les **copies**.
</Info>

## Ce qui arrive à une clé en objet

<CardGroup cols={2}>
  <Card title="Donnée à quelqu'un" icon="hand-holding">
    Le nouveau porteur peut ouvrir et démarrer la voiture. L'ancien porteur ne peut plus.
  </Card>
  <Card title="Jetée par terre ou perdue" icon="arrow-down-to-bracket">
    Celui qui la ramasse obtient l'accès. Le script vérifie les inventaires toutes les 2 secondes.
  </Card>
  <Card title="Volée" icon="mask">
    Une clé volée marche pour le voleur, exactement comme une vraie clé.
  </Card>
  <Card title="Jetée" icon="trash">
    Jeter la clé depuis la liste des clés retire aussi l'objet.
  </Card>
</CardGroup>

## Changer la serrure

Si une clé en objet est perdue ou volée, le propriétaire ouvre la liste des clés et appuie sur **Changer la serrure et reprendre toutes les copies**. Toutes les clés en objet de cette voiture faites **avant** ce moment ne marchent plus, aussi celles dans les poches d'autres joueurs et les copies faites par des voleurs. La propre clé du propriétaire continue de marcher.

Les anciens objets restent dans les inventaires, mais ils n'ouvrent plus rien. Les nouvelles copies données après le changement marchent normalement.

## Copies temporaires

Une **Copie temporaire** donnée depuis la liste des clés est aussi un objet. Elle indique "elles ne marchent plus après le prochain redémarrage du serveur" et après un redémarrage elle n'ouvre plus rien. Une **Copie permanente** marche après un redémarrage, jusqu'à ce que le propriétaire change la serrure.

Les clés trouvées en fouillant une voiture sont temporaires de la même façon.

## Les garages et les concessions donnent des clés virtuelles

Aujourd'hui, **aucun export ne donne la clé en objet**. Un garage, une concession ou n'importe quel script qui utilise `giveVehicleKeysToPlayerId` ou `refreshPlayerOwnedVehicles` donne une clé **virtuelle**. C'est normal pour les voitures qui appartiennent au joueur, parce que les voitures possédées gardent toujours des clés virtuelles.

## Bon à savoir

- Si le joueur qui reçoit une copie ne peut pas porter l'objet (inventaire plein), la copie arrive en clé virtuelle à la place
- Un joueur qui porte une clé en objet d'une voiture qui lui appartient ne voit aucune différence : c'est sa propre clé qui est utilisée
- Avec l'option désactivée, tout marche comme avant : les copies sont virtuelles et les copies permanentes sont sauvegardées dans la base de données
