---
title: "Copie de clé"
icon: "clone"
description: "Les voleurs copient la clé d'une voiture sur une clé vierge avec un programmateur de clé, et les propriétaires rendent les copies inutiles avec Changer la serrure"
---

Avec la **copie de clé**, un voleur assis dans une voiture branche un **programmateur de clé** sous le tableau de bord et écrit le code de la voiture sur une **clé vierge**. La copie marche comme une vraie clé, même des jours plus tard, **jusqu'à ce que le propriétaire change la serrure**.

C'est **désactivé par défaut**.

## Pour le voleur

<Steps>
  <Step title="Procure-toi les outils">
    Il te faut un **Key programmer** (`key_programmer`) et une **Blank car key** (`blank_key`).
  </Step>
  <Step title="Assieds-toi à la place conducteur">
    La voiture doit être à l'arrêt.
  </Step>
  <Step title="Utilise le programmateur">
    Utilise le programmateur de clé depuis ton inventaire. Le mini-jeu s'ouvre.
  </Step>
  <Step title="Joue les 3 étapes">
    1. **BRANCHER** : **W A S D** te déplacent sous le tableau de bord pour trouver la prise. Le voyant clignote plus vite quand tu es proche. Maintiens **E** pour brancher
    2. **LIRE** : **A** et **D** règlent jusqu'à ce que l'onde soit nette. Maintiens **E** pour lire
    3. **ÉCRIRE** : le code à écrire est à l'écran. **W** et **S** choisissent chaque caractère, **E** le grave sur la puce, un caractère à la fois
  </Step>
  <Step title="Prends la copie">
    Tu lis "Clé copiée : tu as maintenant une copie de ...". La clé vierge est consommée.
  </Step>
</Steps>

Combien de temps la copie marche :

| Voiture | La copie marche |
|---|---|
| Une voiture qui appartient à un joueur | Aussi après un redémarrage, jusqu'à ce que le propriétaire utilise **Changer la serrure** |
| Une voiture sans propriétaire | Jusqu'au prochain redémarrage du serveur |

Avec les [clés en objets](/fr/vehicles-keys/guides/keys-as-items) activées, la copie est une clé en objet et sa description indique que c'est une copie programmée.

### Quand ça échoue

- Un mauvais caractère coûte seulement du temps ("Mauvais caractère, grave-le encore"). Sur les voitures **difficiles**, un mauvais caractère, ou perdre le signal de la voiture pendant la lecture, fait échouer la copie
- Manquer de temps fait toujours échouer la copie
- **La clé vierge n'est pas perdue** quand une copie échoue
- Après un essai raté, l'ordinateur de la voiture bloque tout le monde pendant un moment : "l'ordinateur de la voiture t'a bloqué pour 60 s"
- Un essai raté peut déclencher l'alarme
- Après quelques essais ratés sur la même voiture (3 par défaut), le mini-jeu devient une barre de progression

### Quand il refuse

| Message | Pourquoi |
|---|---|
| Assieds-toi sur le siège conducteur pour copier sa clé | Utilise-le depuis la place conducteur |
| Arrête d'abord la voiture | La voiture roule |
| La clé de ce genre de voiture ne peut pas être copiée | L'admin n'a pas coché cette classe de véhicule |
| Les véhicules de travail ne peuvent pas être copiés | Les clés des [véhicules de travail](/fr/vehicles-keys/guides/job-vehicles) ne peuvent jamais être copiées |
| Les clés des voitures des joueurs ne peuvent pas être copiées ici | Le serveur autorise seulement les voitures sans propriétaire |
| Seules les clés des voitures des joueurs peuvent être copiées ici | Le serveur autorise seulement les voitures des joueurs |
| Tu as déjà la clé de cette voiture | C'est ta voiture |
| Il te faut une clé vierge pour y écrire la copie | Pas de `blank_key` dans ton inventaire |
| Pas assez de policiers en ville pour ça | Le serveur a besoin de plus de policiers en ligne |

## Pour le propriétaire

Si ta voiture a une [alarme](/fr/vehicles-keys/guides/alarms) du niveau choisi par l'admin (niveau 2 ou plus par défaut), tu es prévenu pendant que quelqu'un programme une copie :

- Un message : "Ton alarme a surpris quelqu'un en train de programmer une clé de ... Change la serrure pour rendre toutes les copies inutiles"
- Un repère sur la carte là où se trouve la voiture
- Dans ta liste des clés, la clé indique **copied?** et affiche le jour et l'heure de l'avertissement

<Steps>
  <Step title="Ouvre la liste des clés">
    Appuie sur **,** et clique sur la clé de ta voiture.
  </Step>
  <Step title="Change la serrure">
    Clique sur **Changer la serrure et reprendre toutes les copies**, puis sur **Changer la serrure**.
  </Step>
</Steps>

Toutes les copies ne marchent plus, l'avertissement disparaît, et ta propre clé continue de marcher. Consulte [Télécommande et liste des clés](/fr/vehicles-keys/guides/remote-and-keys-list#changer-la-serrure).

## Pour l'admin

Ouvre `/vehiclekeys` > **Paramètres** > **Copie de clé** et coche **Les voleurs peuvent copier la clé d'une voiture sur une clé vierge avec un programmateur de clé**. Ajoute les objets `key_programmer` et `blank_key` à ton inventaire, consulte [Installation > Items](/fr/vehicles-keys/installation#items).

### Réglages tout prêts

| Réglage | Ce qu'il fait |
|---|---|
| **Facile** | Toutes les voitures de route, pas d'alarme sur un essai raté, 15 s de blocage |
| **Équilibré** | Les sportives et les supercars de tout le monde, 25 % de chance d'alarme, 60 s de blocage. Ce sont les valeurs par défaut |
| **Rare et risqué** | Seulement les supercars des joueurs, le programmateur est consommé aussi, 2 policiers en ligne nécessaires, 60 % de chance d'alarme |

Un réglage remplit tous les champs ci-dessous, tu peux toujours modifier chacun d'eux. L'étiquette **Now:** indique lequel correspond à tes champs.

### Options

| Option | Ce qu'elle fait |
|---|---|
| Nom de l'objet programmateur | `key_programmer` par défaut |
| Nom de l'objet clé vierge | `blank_key` par défaut |
| Quelles voitures | Voitures des joueurs et voitures sans propriétaire, seulement les voitures des joueurs, ou seulement les voitures sans propriétaire |
| Façon de jouer | Le mini-jeu du programmateur de clé, ou seulement une barre de progression |
| Essais ratés avant de passer à la barre | 3 par défaut |
| Secondes de la barre | 10 par défaut |
| Chance qu'un essai raté déclenche l'alarme (%) | 25 % par défaut |
| Secondes de blocage de la voiture après un essai raté | 60 s par défaut |
| Policiers en ligne nécessaires | 0 par défaut |
| Le propriétaire est prévenu | Jamais, ou à partir du niveau d'alarme 2, 3 ou 4. Niveau 2 par défaut |
| Le programmateur est consommé avec la clé vierge | Désactivée par défaut. La clé vierge est toujours consommée |
| Classes de véhicules dont la clé peut être copiée | Sportives et Super par défaut. Raccourcis : **Comme l'accès sans clé**, **Super only**, **Sportives + Super**, **Toutes les voitures** |
