---
title: "Serveur"
description: "Events et fonctions du côté serveur disponibles dans Robberies Creator."
icon: "server"
---

Cette page liste les events et les fonctions du **côté serveur** disponibles dans Robberies Creator.

<CardGroup cols={2}>
  <Card title="Braquage démarré" icon="play" href="/fr/robberies-creator/server/heist-started">
    Se déclenche quand un braquage commence.
  </Card>

  <Card title="Braquage terminé" icon="flag-checkered" href="/fr/robberies-creator/server/heist-finished">
    Se déclenche quand un braquage est terminé.
  </Card>

  <Card title="Étape terminée" icon="circle-check" href="/fr/robberies-creator/server/step-completed">
    Se déclenche quand une étape d'un braquage est terminée.
  </Card>

  <Card title="Alerte police" icon="siren-on" href="/fr/robberies-creator/server/police-alerted">
    Se déclenche une fois, côté serveur, quand la police est alertée.
  </Card>

  <Card title="Autoriser ou refuser une étape" icon="user-lock" href="/fr/robberies-creator/server/can-player-do-heist-step">
    Décide depuis ton propre script qui peut utiliser une étape d'un braquage, par exemple seulement une party.
  </Card>
</CardGroup>
