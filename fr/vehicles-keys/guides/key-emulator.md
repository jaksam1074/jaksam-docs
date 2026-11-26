---
title: "Émulateur de clé"
icon: "walkie-talkie"
description: "Un appareil de voleur qui ouvre une voiture verrouillée sans casser la vitre, avec un mini-jeu en trois étapes"
---

L'**émulateur de clé** est un appareil portable pour les voleurs. Utilisé à côté d'une voiture verrouillée, il lance un court mini-jeu et, quand ça marche, les portes s'ouvrent avec le clignotement et le bip habituels, **sans vitre cassée**. La voiture doit encore être [démarrée aux fils](/fr/vehicles-keys/guides/hotwire-and-search).

C'est **désactivé par défaut**.

## Pour le voleur

<Steps>
  <Step title="Place-toi à côté d'une voiture verrouillée">
    À pied, à côté d'une porte. La voiture doit être verrouillée.
  </Step>
  <Step title="Utilise l'émulateur">
    Utilise le **Key emulator** (`key_emulator`) depuis ton inventaire. Le mini-jeu s'ouvre.
  </Step>
  <Step title="Joue les 3 étapes">
    1. **RÉGLER** : **A** et **D** te règlent sur la voiture. Maintiens **E** quand le signal est plein
    2. **CALER** : **W** et **S** font glisser ta réponse sur l'onde de la voiture (sur les voitures difficiles, **A** et **D** l'étirent aussi). Maintiens **E** pour envoyer
    3. **ENVOYER** : ta réponse part vers la voiture
  </Step>
  <Step title="Monte">
    Tu lis "La voiture a accepté le code : portes ouvertes". Maintenant, démarre-la aux fils.
  </Step>
</Steps>

Ce que le mini-jeu peut te dire :

| Message | Signification |
|---|---|
| Pas de réponse : une autre voiture | Tu t'es réglé sur le mauvais signal, continue à régler |
| La voiture a refusé la réponse | Les ondes ne correspondaient pas |
| La voiture s'est rendormie | Le temps est écoulé |

Après un raté, tu réessaies tout de suite. Après quelques ratés (3 par défaut), le mini-jeu devient une simple barre de progression, pour que personne ne reste bloqué. T'éloigner de la voiture l'arrête.

### Quand il refuse

| Message | Pourquoi |
|---|---|
| Sors du véhicule pour utiliser l'émulateur | Utilise-le à pied |
| Ce véhicule est non verrouillé | La voiture est déjà ouverte |
| Ce véhicule n'a pas de récepteur pour l'émulateur | Les motos, les vélos et les voitures sans portes |
| Cette voiture ne répond pas à l'émulateur | L'admin a désactivé l'émulateur pour ce genre de voiture |
| Cette voiture appartient à un joueur : l'émulateur ne peut pas l'ouvrir ici | Le serveur l'autorise seulement sur les voitures sans propriétaire |
| L'émulateur a besoin de 60 s avant de remarcher | Attends après la dernière voiture que tu as ouverte |
| Pas assez de policiers en ville pour ça | Le serveur a besoin de plus de policiers en ligne |

## Pour l'admin

Ouvre `/vehiclekeys` > **Paramètres** > **Émulateur de clé** et coche **Les voleurs peuvent ouvrir les voitures verrouillées avec un émulateur de clé, sans casser la vitre**. Ajoute l'objet `key_emulator` à ton inventaire, consulte [Installation > Items](/fr/vehicles-keys/installation#items).

### Réglages tout prêts

Choisis-en un et tous les champs sont remplis pour toi. Tu peux toujours changer n'importe quel champ ensuite.

| Réglage | Ce qu'il fait |
|---|---|
| **Détente** | Facile sur toutes les voitures, ne déclenche jamais d'alarme, pas d'attente entre deux voitures |
| **Équilibré** | Aussi dur que démarrer aux fils, les alarmes le rendent plus dur, 25 % de chance d'alarme sur un raté, 60 s entre deux voitures. Ce sont les valeurs par défaut |
| **Hardcore** | Dur sur les voitures rapides, les voitures de police refusent, 2 policiers en ligne nécessaires, l'appareil est consommé et l'ouverture n'est pas silencieuse |

L'étiquette **Now:** à côté des réglages indique lequel correspond à tes champs.

### Options

| Option | Ce qu'elle fait |
|---|---|
| Nom de l'objet appareil | `key_emulator` par défaut |
| Façon de jouer | Mini-jeu, ou seulement une barre de progression |
| Essais ratés avant de passer à la barre | 3 par défaut |
| Secondes de la barre | 8 par défaut |
| Chance qu'un essai raté déclenche l'alarme (%) | 25 % par défaut |
| Secondes avant que l'appareil remarche | Comptées à partir de la dernière voiture ouverte, 60 s par défaut |
| Policiers en ligne nécessaires | 0 par défaut |
| Ouverture silencieuse : pas d'alarme quand la voiture est démarrée aux fils ensuite | Activée par défaut. Désactivée : l'alarme se déclenche quand le voleur démarre la voiture aux fils |
| L'appareil est consommé quand il ouvre une voiture | Désactivée par défaut |
| Les voitures des joueurs peuvent aussi être ouvertes | Activée par défaut |
| Une alarme installée sur la voiture d'un joueur rend la chose plus dure | Chaque niveau d'alarme ajoute un cran de difficulté, jusqu'à Difficile |
| Difficulté par classe de véhicule | **Comme le démarrage aux fils**, ou décoche-le pour choisir pour chaque classe. **Désactivé** veut dire que l'appareil ne marche pas sur cette classe, par exemple les véhicules d'urgence |
