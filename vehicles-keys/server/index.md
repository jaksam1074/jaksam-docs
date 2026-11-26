---
title: "Server"
description: "Server-side events and exports available in Vehicles Keys."
icon: "server"
---

This page lists the **server-side** events and exports available in Vehicles Keys.

<Info>
  Every export that gives keys gives a **virtual** key, never a key item. See [Keys as inventory items](/vehicles-keys/guides/keys-as-items).
</Info>

<CardGroup cols={2}>
  <Card title="Give keys to identifier" icon="key" href="/vehicles-keys/server/give-keys-to-identifier">
    Give vehicle keys to a player by identifier.
  </Card>

  <Card title="Give keys to player ID" icon="key" href="/vehicles-keys/server/give-keys-to-player-id">
    Give vehicle keys to an online player.
  </Card>

  <Card title="Remove keys from identifier" icon="key" href="/vehicles-keys/server/remove-keys-from-identifier">
    Remove vehicle keys from a player by identifier.
  </Card>

  <Card title="Remove keys from player ID" icon="key" href="/vehicles-keys/server/remove-keys-from-player-id">
    Remove vehicle keys from an online player.
  </Card>

  <Card title="Get identifier keys" icon="list" href="/vehicles-keys/server/get-identifier-keys">
    Get all keys owned by an identifier.
  </Card>

  <Card title="Get player ID keys" icon="list" href="/vehicles-keys/server/get-player-id-keys">
    Get all keys owned by an online player.
  </Card>

  <Card title="Get if player ID owns a plate" icon="circle-question" href="/vehicles-keys/server/get-if-player-id-owns-a-plate">
    Check if a player owns a plate.
  </Card>

  <Card title="Refresh player owned vehicles" icon="rotate" href="/vehicles-keys/server/refresh-player-owned-vehicles">
    Refresh a player's owned vehicles list.
  </Card>

  <Card title="Vehicle locked/unlocked" icon="lock" href="/vehicles-keys/server/vehicle-locked-unlocked">
    Triggered when a vehicle's lock state changes.
  </Card>

  <Card title="Vehicle window broken" icon="car-burst" href="/vehicles-keys/server/vehicle-window-broken">
    Triggered when a player breaks a vehicle window.
  </Card>

  <Card title="Player hotwired a vehicle" icon="bolt" href="/vehicles-keys/server/player-hotwired-a-vehicle">
    Triggered when a vehicle is hotwired.
  </Card>

  <Card title="Player lockpicked a vehicle" icon="lock-open" href="/vehicles-keys/server/player-lockpicked-a-vehicle">
    Triggered when a vehicle is lockpicked.
  </Card>

  <Card title="Key emulator used" icon="walkie-talkie" href="/vehicles-keys/server/key-emulator-used">
    Triggered after every try of the key emulator.
  </Card>

  <Card title="Key cloned" icon="clone" href="/vehicles-keys/server/key-cloned">
    Triggered when a thief copies a key with the key programmer.
  </Card>

  <Card title="Police alert" icon="siren-on" href="/vehicles-keys/server/police-alerted">
    Triggered once, server side, when police is alerted.
  </Card>

  <Card title="Alarms" icon="bell" href="/vehicles-keys/server/alarms">
    Events for vehicle alarm activation.
  </Card>
</CardGroup>
