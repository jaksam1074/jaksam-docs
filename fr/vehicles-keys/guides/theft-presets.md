---
title: "Préréglages de vol et code des réglages"
icon: "sliders"
description: "Choisis la difficulté du vol de voitures en un clic, et copie tes réglages de vol sur un autre serveur avec un code court"
---

En haut de `/vehiclekeys` > **Paramètres**, il y a l'encadré **Démarrage aux fils, fouille des clés et effraction : quelle difficulté**. Choisis un préréglage et tous les champs de vol de la page sont remplis pour toi.

## Utiliser un préréglage

<Steps>
  <Step title="Choisis un préréglage">
    Clique sur **Casual**, **Balanced**, **Serious RP** ou **Hardcore**. Ils vont du plus facile au plus difficile.
  </Step>
  <Step title="Regarde les changements">
    Une fenêtre liste chaque champ qui va changer, avec l'ancienne et la nouvelle valeur. Appuie sur **Remplir les champs**, ou sur **Annuler** pour tout laisser comme avant.
  </Step>
  <Step title="Sauvegarde">
    Appuie sur **Appliquer les modifications** en bas de la page. Rien n'est sauvegardé avant ça.
  </Step>
</Steps>

L'étiquette à côté des préréglages indique **Actuel : Balanced** quand tes champs correspondent à un préréglage, ou **Actuel : tes propres valeurs** quand tu as changé quelque chose à la main. Un nouveau serveur démarre sur **Balanced**.

## Ce que règle chaque préréglage

| Champ | Casual | Balanced | Serious RP | Hardcore |
|---|---|---|---|---|
| Les joueurs doivent démarrer aux fils les voitures sans clés | Activé | Activé | Activé | Activé |
| Mini-jeu du démarrage aux fils | Barre de progression | Barre de progression | Fils du contact | Fils du contact |
| Temps pour court-circuiter (secondes) | 3 | 5 | 5 | 5 |
| Chance de réussir à démarrer aux fils (%) | 100 | 100 | 100 | 100 |
| Chance qu'un essai raté déclenche l'alarme (%) | 0 | 0 | 25 | 50 |
| Secondes avant que le même joueur puisse réessayer sur cette voiture | 0 | 0 | 10 | 30 |
| Can search for keys | Activé | Activé | Activé | Activé |
| Chance de trouver les clés (%) | 80 | 50 | 30 | 15 |
| Seconds to search for keys | 2 | 3 | 5 | 8 |
| Verrouiller les voitures PNJ garées | Désactivé | Désactivé | Activé | Activé |
| Verrouiller les voitures PNJ en circulation | Désactivé | Désactivé | Activé | Activé |
| Les joueurs peuvent casser les vitres des voitures des joueurs | Désactivé | Désactivé | Activé | Activé |
| Le crochet n'ouvre pas les voitures des joueurs | Activé | Désactivé | Désactivé | Désactivé |
| Chance que la police soit alertée quand une voiture PNJ est volée (%) | 10 | 35 | 60 | 90 |

<Info>
  Un préréglage ne touche jamais l'[émulateur de clé](/fr/vehicles-keys/guides/key-emulator) ni la [copie de clé](/fr/vehicles-keys/guides/key-cloning) : ils ont leurs propres réglages tout prêts dans leurs sections. La langue, les permissions, les webhooks et les véhicules de travail ne sont jamais touchés non plus.
</Info>

## Copier tes réglages sur un autre serveur

Le **code des réglages** est un texte court qui contient tes valeurs de vol. Utilise-le pour garder une sauvegarde, pour déplacer tes réglages sur un deuxième serveur, ou pour les partager avec un autre propriétaire de serveur sur Discord.

<Tabs>
  <Tab title="Copier">
    1. Appuie sur **Copier le code des réglages**
    2. Appuie sur **Copier** dans la fenêtre. Le code commence par `VK1:`
    3. Colle-le là où tu veux le garder
  </Tab>
  <Tab title="Coller">
    1. Sur l'autre serveur, appuie sur **Coller un code de réglages**
    2. Colle le code en entier et appuie sur **Voir les changements**
    3. Vérifie la liste et appuie sur **Remplir les champs**
    4. Appuie sur **Appliquer les modifications**
  </Tab>
</Tabs>

Le code contient seulement les 14 champs du tableau ci-dessus. Il ne contient jamais l'émulateur de clé, la copie de clé, les webhooks ni les permissions. Si le texte n'est pas un code de ce script, tu lis "This is not a settings code of this script".

## Tes propres préréglages

Les préréglages se trouvent dans `vehicles_keys/integrations/sh_integrations.lua`, dans la table `THEFT_PRESETS`. Change leurs valeurs ou copie-en un pour ajouter le tien : `label` est le nom sur le bouton. Redémarre le script après avoir modifié le fichier.
