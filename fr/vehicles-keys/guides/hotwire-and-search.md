---
title: "Démarrer aux fils et fouiller pour les clés"
icon: "bolt"
description: "Démarre une voiture sans ses clés : fouille d'abord la voiture, puis démarre-la aux fils avec une barre de progression ou un mini-jeu"
---

Un joueur assis à la place conducteur d'une voiture dont il n'a **pas les clés** ne peut pas la démarrer. Il a deux solutions : **fouiller pour trouver les clés** dans la voiture, ou la **démarrer aux fils**.

## Pour le joueur

<Steps>
  <Step title="Assieds-toi à la place conducteur">
    La voiture doit être à l'arrêt. Tu vois **Press [H] to search for keys**.
  </Step>
  <Step title="Fouille pour les clés">
    Appuie sur **H**. Après quelques secondes, tu lis **Keys found** ou **Keys not found**. Chaque voiture ne peut être fouillée qu'une seule fois.
  </Step>
  <Step title="Démarre aux fils">
    Pas de clés ? Tu vois maintenant **Appuyez sur [H] pour démarrer le véhicule**. Appuie sur **H** et termine la barre de progression ou le mini-jeu. Quand ça marche, le moteur démarre.
  </Step>
</Steps>

Tu peux arrêter un démarrage aux fils avec **H** ou **F**.

<Tip>
  Vise avec une arme le conducteur d'une voiture PNJ en mouvement, à 10 m maximum : le conducteur sort et s'enfuit, et les clés restent dans la voiture. Fouiller cette voiture les trouve toujours.
</Tip>

Les clés trouvées dans une voiture sont **temporaires** : elles ne marchent plus au prochain redémarrage du serveur. Avec les [clés en objets](/fr/vehicles-keys/guides/keys-as-items) activées, elles peuvent devenir un objet.

### Les mini-jeux

| Mini-jeu | Comment y jouer |
|---|---|
| Barre de progression (pas de mini-jeu) | Attends que la barre soit pleine |
| Fils du contact | Fais glisser chaque fil libre jusqu'à la borne de sa couleur avec la souris. Le premier mauvais fil est seulement un avertissement, le deuxième fait échouer |
| Accrocher le signal | Appuie sur **Space** pour arrêter l'aiguille dans la fenêtre verte, 3 fois. Un seul raté fait échouer |
| Test d'adresse | Appuie sur **E** quand la ligne est sur le bleu |

Les voitures plus difficiles donnent moins de temps et des cibles plus petites. Après un essai raté, tu dois parfois attendre avant le suivant : l'indication affiche **Réessaie dans 10 s**.

<Note>
  Les motos, les vélos et les trains n'ont jamais besoin d'être démarrés aux fils ni fouillés.
</Note>

## Pour l'admin

Ouvre `/vehiclekeys` > **Paramètres**. Le plus rapide est un [préréglage de vol](/fr/vehicles-keys/guides/theft-presets) en haut de la page : il remplit tous les champs ci-dessous en un clic.

### Court-circuitage

| Option | Ce qu'elle fait |
|---|---|
| Les joueurs doivent démarrer aux fils les voitures sans clés | Désactivée : n'importe qui peut démarrer n'importe quelle voiture |
| Mini-jeu du démarrage aux fils | Ce que joue le joueur après avoir appuyé sur **H**. La barre de progression est le démarrage classique |
| Temps pour court-circuiter (secondes) | Durée de la barre de progression |
| Chance de réussir à démarrer aux fils (%) | Avec la barre de progression, la chance que ça marche à la fin |
| Difficulté par classe de véhicule | Facile, Normal ou Difficile pour chaque classe. "Autres classes" vaut pour chaque classe non listée |
| Chance qu'un essai raté déclenche l'alarme (%) | Seulement avec un mini-jeu |
| Secondes avant que le même joueur puisse réessayer sur cette voiture | Attente après un mini-jeu raté, 0 = pas d'attente |

Par défaut, les sportives, les sportives classiques et les muscle cars sont en **Normal**, les supercars en **Difficile** et le reste en **Facile**. La même difficulté est utilisée par l'attaque relais, le programmateur de clé et l'émulateur de clé (quand "Comme le démarrage aux fils" est coché).

<Info>
  Un essai raté qui déclenche l'alarme : une voiture PNJ fait sonner son alarme et la police peut être prévenue. La voiture d'un joueur réagit seulement si le propriétaire a [installé une alarme](/fr/vehicles-keys/guides/alarms).
</Info>

### Fouille pour les clés

| Option | Ce qu'elle fait |
|---|---|
| Can search for keys | Affiche l'indication **Press [H] to search for keys** |
| Chance de trouver les clés (%) | La chance qu'une fouille trouve les clés |
| Seconds to search for keys | La durée de la fouille |
| Driving NPCs flee away when aimed at | Viser un conducteur PNJ le fait quitter la voiture en laissant les clés dedans |

Les voitures des joueurs ne peuvent pas être fouillées : leurs clés ne sont jamais à l'intérieur.

### Ton propre mini-jeu

Tu peux ajouter un mini-jeu venant d'un autre script. Copie `vehicles_keys/client/minigames/_EXAMPLE_MINIGAME.lua`, renomme-le et suis les commentaires en haut du fichier. Le nouveau mini-jeu apparaît dans la liste **Mini-jeu du démarrage aux fils**. Le format du fichier est le même que celui des mini-jeux de Boosting Creator : un fichier fait pour l'un marche dans l'autre.

Pour désactiver un moment le démarrage aux fils depuis un autre script (par exemple dans un magasin de voitures), consulte [Toggle hotwiring](/fr/vehicles-keys/client/toggle-hotwiring).
