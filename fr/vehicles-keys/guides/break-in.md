---
title: "Casser les vitres et crocheter"
icon: "car-burst"
description: "Entre dans une voiture verrouillée sans clés : casse la vitre ou crochète la serrure"
---

Une voiture verrouillée peut s'ouvrir sans clés de deux façons : **casser une vitre** (rapide et bruyant) ou **crocheter la serrure** (il faut un crochet et un mini-jeu). Les deux ouvrent seulement les portes : la voiture doit encore être [démarrée aux fils](/fr/vehicles-keys/guides/hotwire-and-search).

## Pour le joueur

<Tabs>
  <Tab title="Casser la vitre">
    <Steps>
      <Step title="Essaie de monter">
        Va vers une voiture verrouillée et appuie sur **F** comme d'habitude. Tu vois **Appuyez sur [E] pour casser la vitre**.
      </Step>
      <Step title="Casse-la">
        Appuie sur **E**. La vitre se casse et tu montes.
      </Step>
    </Steps>
  </Tab>
  <Tab title="Crocheter la serrure">
    <Steps>
      <Step title="Place-toi à côté de la voiture">
        La voiture doit être verrouillée et à moins de 3 m.
      </Step>
      <Step title="Utilise le crochet">
        Utilise l'objet **lockpick** depuis ton inventaire et joue au mini-jeu de crochetage. Tu as 5 essais.
      </Step>
      <Step title="Monte">
        Quand ça marche, les portes se déverrouillent.
      </Step>
    </Steps>
  </Tab>
</Tabs>

<Warning>
  Casser une vitre déclenche l'alarme tout de suite. Crocheter la serrure est silencieux, mais l'alarme se déclenche quand tu **démarres la voiture aux fils**. La voiture d'un joueur sonne seulement si son propriétaire a [installé une alarme](/fr/vehicles-keys/guides/alarms). Pour une voiture PNJ, la police peut être prévenue.
</Warning>

## Pour l'admin

Ouvre `/vehiclekeys` > **Paramètres**.

### Vitres et voitures PNJ

| Option | Ce qu'elle fait |
|---|---|
| Les joueurs peuvent casser les vitres des voitures des joueurs | Désactivée par défaut : seules les voitures PNJ peuvent être forcées |
| Désactiver le bris de vitre sur toutes les voitures | Personne ne peut casser de vitre, les voitures verrouillées restent verrouillées |
| Verrouiller les voitures PNJ en circulation | Une voiture PNJ avec un conducteur est toujours verrouillée |
| Verrouiller les voitures PNJ garées | Les voitures PNJ garées sont verrouillées. Ça peut aussi verrouiller des voitures que tu ne voulais pas, par exemple des voitures créées par d'autres scripts |
| Chance que la police soit alertée quand une voiture PNJ est volée (%) | Utilisée quand l'alarme d'une voiture PNJ se déclenche |

### Lockpicking

| Option | Ce qu'elle fait |
|---|---|
| Lockpick item name | `lockpick` par défaut |
| Le crochet est consommé | L'objet est retiré à chaque utilisation |
| Le crochet n'ouvre pas les voitures des joueurs | Le crochet marche seulement sur les voitures PNJ |

<Note>
  Le mini-jeu de crochetage vient du [script de crochetage](https://github.com/baguscodestudio/lockpick) gratuit de baguscodestudio. Il doit être démarré, consulte [Installation](/fr/vehicles-keys/installation). Avec [Doors Creator](https://fivem.jaksam-scripts.com/) sur le serveur, le même objet crochet ouvre la porte verrouillée la plus proche quand aucune voiture n'est plus proche.
</Note>

Les [préréglages de vol](/fr/vehicles-keys/guides/theft-presets) changent aussi ces champs. Pour entrer dans une voiture plus discrètement, consulte l'[émulateur de clé](/fr/vehicles-keys/guides/key-emulator).
