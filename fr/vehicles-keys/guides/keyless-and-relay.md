---
title: "Accès sans clé et attaque relais"
icon: "tower-broadcast"
description: "Des voitures qui s'ouvrent par la poignée et se verrouillent seules, le relais qui vole leur signal, et le brouilleur de signal qui les protège"
---

L'**accès sans clé** fait marcher certaines voitures comme une voiture moderne : le propriétaire les ouvre par la poignée et elles se verrouillent seules quand il s'éloigne. L'**attaque relais** est la réponse du voleur : un appareil qui capte le signal de la clé d'une voiture keyless. Le **brouilleur de signal** protège le propriétaire.

Les deux sont **désactivés par défaut**.

## Accès sans clé

### Pour le joueur

- Va vers ta voiture keyless et appuie sur **F** à la poignée : elle se déverrouille et tu montes. Tu lis "Déverrouillée par ta clé keyless"
- Descends et éloigne-toi : après quelques secondes et quelques mètres, elle se verrouille seule. Tu lis "Verrouillée seule : tu t'es éloigné (keyless)"
- Elle ne se verrouille pas si quelqu'un est encore dedans ou si une porte est ouverte. Tu lis "Pas verrouillée toute seule : une portière est ouverte"
- Ta télécommande affiche un badge **Keyless** sur ces voitures
- Tu ne veux pas qu'elle se verrouille seule ? Ouvre la télécommande, appuie sur l'engrenage et décoche **Verrouiller seule quand je m'éloigne (voitures keyless)**

**U** et la télécommande marchent comme d'habitude sur les voitures keyless.

### Pour l'admin

Ouvre `/vehiclekeys` > **Paramètres** > **Accès sans clé**.

| Option | Ce qu'elle fait |
|---|---|
| Les voitures des classes cochées s'ouvrent par la poignée et se verrouillent seules | Active l'accès sans clé |
| Classes de véhicules avec accès sans clé | Seules les voitures des classes cochées l'ont. **Sportives + Super** et **Toutes les voitures** les cochent en un clic |
| Distance qui la verrouille (mètres) | La distance que le conducteur doit parcourir, 8 m par défaut |
| Secondes après la sortie avant qu'elle puisse se verrouiller | 3 s par défaut |

## Attaque relais

Seules les voitures avec **accès sans clé** peuvent être captées. L'accès sans clé doit être activé, sinon le relais n'attrape rien.

### Pour le voleur

<Steps>
  <Step title="Allume l'appareil">
    Utilise le **Relay device** (`key_relay`) depuis ton inventaire. Une carte affiche "Relais à l'écoute", le temps restant et "Voitures keyless à portée".
  </Step>
  <Step title="Attends près d'un propriétaire">
    Reste à portée (25 m par défaut) d'une voiture keyless. Quand son propriétaire la verrouille ou la déverrouille, de n'importe quelle façon (clé, télécommande, poignée ou en s'éloignant), le signal arrive.
  </Step>
  <Step title="Capte le signal">
    Un mini-jeu démarre. Avec celui par défaut, appuie sur **Space** pour arrêter l'aiguille dans la fenêtre verte, 3 fois.
  </Step>
  <Step title="Pars avec la voiture">
    Tu lis "Signal capté : tu as les clés de ... pendant 10 min". Quand les minutes sont écoulées, les clés ne marchent plus.
  </Step>
</Steps>

Réutilise l'appareil pour l'éteindre. Après une utilisation, il lui faut un peu de temps avant de remarcher.

### Pour le propriétaire

- Le propriétaire peut lire **"Ta télécommande fait des choses bizarres"** quand un voleur essaie (30 % de chance par défaut)
- Porter un **Signal blocker** (`signal_blocker`) dans l'inventaire protège chaque verrouillage et déverrouillage que tu fais. Il ne faut rien d'autre : tu n'as pas besoin de l'utiliser
- Les clés captées sont temporaires : elles ne marchent plus toutes seules après les minutes choisies par l'admin

### Pour l'admin

Ouvre `/vehiclekeys` > **Paramètres** > **Attaque relais**.

| Option | Ce qu'elle fait |
|---|---|
| Les voleurs peuvent capter le signal des voitures keyless avec un relais | Active l'attaque relais |
| Nom de l'objet relais | `key_relay` par défaut |
| Nom de l'objet brouilleur | `signal_blocker` par défaut. Vide : personne n'est protégé |
| Mini-jeu | Le mini-jeu joué pour capter le signal |
| Secondes d'attente | Combien de temps l'appareil écoute après une utilisation, 60 s par défaut |
| Portée (mètres) | Le voleur doit être aussi proche du propriétaire et de la voiture, 25 m par défaut |
| Minutes de validité des clés captées | 10 min par défaut |
| Secondes avant que le relais remarche | 120 s par défaut, comptées à partir du moment où il a été allumé |
| Chance que le propriétaire le remarque (%) | 30 % par défaut |
| Policiers en ligne nécessaires | 0 par défaut |
| Le relais est consommé après une utilisation | Désactivée par défaut |
| Les voitures des joueurs peuvent aussi être captées | Activée par défaut. Désactivée : seulement les voitures sans propriétaire |

Les deux objets sont dans [Installation > Items](/fr/vehicles-keys/installation#items) et doivent exister dans ton inventaire avec les mêmes noms.

<Info>
  La difficulté du mini-jeu suit **Difficulté par classe de véhicule** dans **Court-circuitage** : une supercar est plus difficile à capter qu'une berline.
</Info>
