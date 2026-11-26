---
title: "Alarmes de voiture"
icon: "bell-exclamation"
description: "Installe une alarme sur ta voiture et découvre ce que fait chacun des 4 niveaux quand un voleur entre par effraction"
---

Les joueurs peuvent installer une **alarme** sur leur propre voiture. Il y a 4 niveaux, et chaque niveau fait tout ce que fait le précédent, plus quelque chose en plus.

## Les 4 niveaux

| Niveau | Objet | Ce qui se passe quand l'alarme se déclenche |
|---|---|---|
| 1 | `vehicle_alarm_1` | La sirène sonne |
| 2 | `vehicle_alarm_2` | La sirène, et le propriétaire lit "Alarme du véhicule activée" avec un repère sur la carte là où elle s'est déclenchée |
| 3 | `vehicle_alarm_3` | Comme le niveau 2, et le propriétaire voit la voiture bouger sur la carte ("Véhicule volé") pendant un moment |
| 4 | `vehicle_alarm_4` | Comme le niveau 3, et la police voit aussi la voiture sur la carte |

<Note>
  Les avertissements et les repères sur la carte arrivent au propriétaire seulement quand il est en ligne. La police, ce sont les métiers listés dans `POLICE_JOBS_NAMES` dans `vehicles_keys/integrations/sv_integrations.lua` (`police` et `sheriff` par défaut).
</Note>

## Quand l'alarme se déclenche

- Quelqu'un **casse une vitre** de la voiture
- Quelqu'un **démarre la voiture aux fils** après avoir crocheté sa serrure
- Un voleur **rate un mini-jeu** sur la voiture, avec la chance choisie par l'admin (démarrage aux fils, émulateur de clé, programmateur de clé)
- Quelqu'un démarre la voiture aux fils après l'avoir ouverte avec l'**émulateur de clé**, quand "Ouverture silencieuse" est désactivée

Une alarme rend aussi l'[émulateur de clé](/fr/vehicles-keys/guides/key-emulator) plus difficile et peut prévenir le propriétaire pendant qu'un voleur [copie la clé](/fr/vehicles-keys/guides/key-cloning).

## Pour le joueur

<Steps>
  <Step title="Procure-toi un objet alarme">
    Achète ou reçois un des objets `vehicle_alarm_1` à `vehicle_alarm_4`.
  </Step>
  <Step title="Place-toi à côté de ta voiture">
    À moins de 3 m d'une voiture qui t'appartient.
  </Step>
  <Step title="Utilise l'objet">
    Utilise-le depuis ton inventaire. Tu vois **Installation de l'alarme...** pendant quelques secondes. L'objet est consommé et l'alarme reste sur la voiture, aussi après un redémarrage.
  </Step>
</Steps>

Utiliser un nouvel objet alarme remplace l'ancien niveau.

<Info>
  Après le déclenchement de l'alarme, ta télécommande indique "Vous devez entrer dans le véhicule une fois pour faire cela". Monte une fois dans ta voiture et la télécommande remarche.
</Info>

## Pour l'admin

Ouvre `/vehiclekeys` > **Paramètres**.

| Option | Ce qu'elle fait |
|---|---|
| Objets d'alarme (un nom d'objet par niveau) | Le nom de l'objet de chaque niveau. Ils doivent exister dans ton inventaire |
| Métiers qui peuvent installer des alarmes sur n'importe quel véhicule | Ces métiers peuvent installer une alarme sur n'importe quelle voiture, par exemple un mécanicien. Tous les autres seulement sur leurs propres voitures. **Tous les métiers autorisés** (par défaut) permet à n'importe qui d'installer sur n'importe quelle voiture |
| Temps pour installer une alarme (secondes) | La durée de l'installation |
| Durée de l'alarme sonore (secondes) | Combien de temps la sirène sonne |
| Repère où l'alarme s'est déclenchée (niveau 2 et plus) | Icône sur la carte, couleur, taille et combien de temps le repère reste |
| Traceur en direct sur la carte (niveaux 3 et 4) | Icône sur la carte, couleur, taille, à quelle fréquence il bouge et combien de temps il dure |

Les objets alarme sont listés dans [Installation > Items](/fr/vehicles-keys/installation#items).

<Tip>
  Une voiture PNJ n'a pas de niveau d'alarme. Quand elle est forcée, la police peut être prévenue, avec la chance réglée dans **Chance que la police soit alertée quand une voiture PNJ est volée (%)**.
</Tip>
