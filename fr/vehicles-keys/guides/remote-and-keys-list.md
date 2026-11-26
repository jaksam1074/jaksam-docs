---
title: "Télécommande et liste des clés"
icon: "car-side"
description: "Verrouille ta voiture, utilise la télécommande, donne une copie de tes clés et change la serrure"
---

Chaque joueur a deux écrans : la **télécommande** de la voiture, et la **liste des clés** avec toutes les clés qu'il possède.

## Touches par défaut

| Touche | Ce qu'elle fait |
|---|---|
| **U** | Verrouille ou déverrouille ta voiture la plus proche (jusqu'à 15 m) |
| **U** deux fois, rapidement | Ouvre la télécommande de ta voiture la plus proche (jusqu'à 100 m) |
| **,** (virgule) | Ouvre la liste des clés |
| **G** | Démarre ou coupe le moteur, seulement si l'admin a activé cette touche |
| **Esc** | Ferme la télécommande ou la liste des clés |

Les joueurs peuvent changer ces touches dans le jeu : **Paramètres > Attribution des touches > FiveM**, les lignes "Ouvrir/Fermer le véhicule", "Ouvrir le menu des clés des véhicules" et "Activer/Désactiver le moteur du véhicule".

## Pour le joueur

<Tabs>
  <Tab title="Télécommande">
    Appuie deux fois sur **U** pour l'ouvrir. Tu vois le nom et la plaque de la voiture, et un dessin de la voiture vue d'en haut.

    - **Verrouiller** / **Déverrouiller** et **Démarrer le moteur** / **Couper le moteur** sont des boutons de la télécommande
    - Clique sur une porte, le capot ou le coffre sur le dessin pour l'ouvrir ou le fermer. La voiture doit d'abord être déverrouillée
    - Les flèches en haut passent d'une de tes voitures proches à l'autre ("Voiture 1 sur 3"). Choisis-en une dans la liste pour la voir sur la carte pendant quelques secondes
    - L'engrenage ouvre tes propres réglages : "Fermer toutes les portes quand je verrouille la voiture", "Ouvrir la porte conducteur quand je déverrouille la voiture" et "Verrouiller seule quand je m'éloigne (voitures keyless)"

    Une voiture avec [accès sans clé](/fr/vehicles-keys/guides/keyless-and-relay) affiche un badge **Keyless** sur la télécommande.
  </Tab>
  <Tab title="Liste des clés">
    Appuie sur **,** pour l'ouvrir. Chaque clé que tu as est une ligne avec la plaque, le nom de la voiture et son type :

    | Type | Signification |
    |---|---|
    | **À toi** | Une voiture qui t'appartient |
    | **Copie** | Une copie que quelqu'un t'a donnée |
    | **Temporaire** | Des clés qui ne marchent plus au prochain redémarrage, par exemple des clés trouvées dans une voiture |

    Les clés des voitures proches de toi sont en haut et indiquent "près de toi". Utilise le champ de recherche pour trouver une plaque ou un nom de voiture.
  </Tab>
</Tabs>

### Donner une copie de tes clés

<Steps>
  <Step title="Place-toi à côté du joueur">
    La copie va au joueur le plus proche, à moins de **5 m**. La carte indique "Va au joueur à 2 m de toi", ou "Personne à moins de 5 m" quand personne n'est assez proche.
  </Step>
  <Step title="Ouvre la liste des clés">
    Appuie sur **,** et clique sur la clé de ta voiture (type **À toi**).
  </Step>
  <Step title="Choisis la copie">
    - **Copie temporaire** : valable jusqu'au redémarrage du serveur
    - **Copie permanente** : reste après un redémarrage, jusqu'à ce que tu changes la serrure
  </Step>
</Steps>

L'autre joueur reçoit le message "Tu as reçu une copie des clés de ...".

### Changer la serrure

Utilise-la quand tu as donné une copie à quelqu'un en qui tu n'as plus confiance, ou quand un voleur a pu copier ta clé.

<Steps>
  <Step title="Ouvre la clé">
    Appuie sur **,** et clique sur la clé de ta voiture.
  </Step>
  <Step title="Change la serrure">
    Clique sur **Changer la serrure et reprendre toutes les copies**, puis sur **Changer la serrure** pour confirmer.
  </Step>
</Steps>

Toutes les copies de cette voiture ne marchent plus : celles que tu as données, les permanentes sauvegardées après un redémarrage, les [clés en objet](/fr/vehicles-keys/guides/keys-as-items) et les copies qu'un voleur a faites avec un [programmateur de clé](/fr/vehicles-keys/guides/key-cloning). **Ta propre clé continue de marcher.**

<Note>
  Les clés captées avec un [relais](/fr/vehicles-keys/guides/keyless-and-relay) ne sont pas des copies : elles ne marchent plus toutes seules après quelques minutes.
</Note>

### Jeter une clé

Clique sur une clé **Copie** ou **Temporaire**, puis sur **Jeter les clés** et **Jeter**. Tu ne peux plus ouvrir ni démarrer cette voiture. Les clés d'une voiture qui t'appartient ne peuvent pas être jetées.

## Pour l'admin

Tout se trouve dans `/vehiclekeys` > **Paramètres**.

| Option | Ce qu'elle fait |
|---|---|
| Les joueurs peuvent donner des copies de leurs clés | Activée par défaut. Désactivée : la liste des clés indique "Ce serveur ne permet pas aux joueurs de partager les clés de leurs propres voitures" |
| Touche de verrouillage par défaut (les joueurs peuvent la changer) | `u` par défaut |
| Touche du menu des clés par défaut (les joueurs peuvent la changer) | `comma` par défaut |
| Position du menu des clés (joueurs) | L'endroit de l'écran où s'ouvre la liste des clés |
| Les joueurs peuvent marcher et regarder autour avec la télécommande ouverte | Activée par défaut. Désactivée : les joueurs restent immobiles tant que la télécommande ou la liste des clés est ouverte |
| Autoriser la fermeture automatique des portes lors du verrouillage du véhicule | Permet aux joueurs d'activer "Fermer toutes les portes quand je verrouille la voiture" |
| Autoriser l'ouverture automatique de la porte conducteurs à l'ouverture du véhicule | Permet aux joueurs d'activer "Ouvrir la porte conducteur quand je déverrouille la voiture" |
| Enable toggle engine key | Ajoute la touche du moteur (**G** par défaut) |
| Auto start engine if the vehicle is owned | Le moteur démarre tout seul quand le joueur monte dans une voiture dont il a les clés |
| Vehicule lock : animation | L'animation jouée quand le joueur verrouille ou déverrouille |

<Info>
  Avec le partage désactivé, **Changer la serrure** reste disponible quand la [copie de clé](/fr/vehicles-keys/guides/key-cloning) est activée, pour que les propriétaires puissent rendre inutiles les copies des voleurs.
</Info>
