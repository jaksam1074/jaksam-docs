---
title: "Serveur"
description: "Events et exports côté serveur disponibles dans Vehicles Keys."
icon: "server"
---

Cette page liste les events et exports **côté serveur** disponibles dans Vehicles Keys.

<Info>
  Chaque export qui donne des clés donne une clé **virtuelle**, jamais une clé en objet. Consulte [Clés en objets d'inventaire](/fr/vehicles-keys/guides/keys-as-items).
</Info>

<CardGroup cols={2}>
  <Card title="Give keys to identifier" icon="key" href="/fr/vehicles-keys/server/give-keys-to-identifier">
    Donne des clés de véhicule à un joueur par identifier.
  </Card>

  <Card title="Give keys to player ID" icon="key" href="/fr/vehicles-keys/server/give-keys-to-player-id">
    Donne des clés de véhicule à un joueur connecté.
  </Card>

  <Card title="Remove keys from identifier" icon="key" href="/fr/vehicles-keys/server/remove-keys-from-identifier">
    Retire des clés de véhicule à un joueur par identifier.
  </Card>

  <Card title="Remove keys from player ID" icon="key" href="/fr/vehicles-keys/server/remove-keys-from-player-id">
    Retire des clés de véhicule à un joueur connecté.
  </Card>

  <Card title="Get identifier keys" icon="list" href="/fr/vehicles-keys/server/get-identifier-keys">
    Récupère toutes les clés possédées par un identifier.
  </Card>

  <Card title="Get player ID keys" icon="list" href="/fr/vehicles-keys/server/get-player-id-keys">
    Récupère toutes les clés possédées par un joueur connecté.
  </Card>

  <Card title="Get if player ID owns a plate" icon="circle-question" href="/fr/vehicles-keys/server/get-if-player-id-owns-a-plate">
    Vérifie si un joueur possède une plaque.
  </Card>

  <Card title="Refresh player owned vehicles" icon="rotate" href="/fr/vehicles-keys/server/refresh-player-owned-vehicles">
    Actualise la liste des véhicules possédés par un joueur.
  </Card>

  <Card title="Vehicle locked/unlocked" icon="lock" href="/fr/vehicles-keys/server/vehicle-locked-unlocked">
    Se déclenche quand l'état de verrouillage d'un véhicule change.
  </Card>

  <Card title="Vehicle window broken" icon="car-burst" href="/fr/vehicles-keys/server/vehicle-window-broken">
    Se déclenche quand un joueur casse la vitre d'un véhicule.
  </Card>

  <Card title="Player hotwired a vehicle" icon="bolt" href="/fr/vehicles-keys/server/player-hotwired-a-vehicle">
    Se déclenche quand un véhicule est court-circuité.
  </Card>

  <Card title="Player lockpicked a vehicle" icon="lock-open" href="/fr/vehicles-keys/server/player-lockpicked-a-vehicle">
    Se déclenche quand un véhicule est crocheté.
  </Card>

  <Card title="Key emulator used" icon="walkie-talkie" href="/fr/vehicles-keys/server/key-emulator-used">
    Se déclenche après chaque essai de l'émulateur de clé.
  </Card>

  <Card title="Key cloned" icon="clone" href="/fr/vehicles-keys/server/key-cloned">
    Se déclenche quand un voleur copie une clé avec le programmateur de clé.
  </Card>

  <Card title="Police alert" icon="siren-on" href="/fr/vehicles-keys/server/police-alerted">
    Se déclenche une fois, côté serveur, quand la police est alertée.
  </Card>

  <Card title="Alarms" icon="bell" href="/fr/vehicles-keys/server/alarms">
    Events pour l'activation des alarmes de véhicule.
  </Card>
</CardGroup>
