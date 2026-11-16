---
title: "Server"
description: "Server-side events and functions available in Robberies Creator."
icon: "server"
---

This page lists the **server-side** events and functions available in Robberies Creator.

<CardGroup cols={2}>
  <Card title="Heist started" icon="play" href="/robberies-creator/server/heist-started">
    Triggered when a heist starts.
  </Card>

  <Card title="Heist finished" icon="flag-checkered" href="/robberies-creator/server/heist-finished">
    Triggered when a heist is completed.
  </Card>

  <Card title="Step completed" icon="circle-check" href="/robberies-creator/server/step-completed">
    Triggered when a step of a heist is completed.
  </Card>

  <Card title="Police alert" icon="siren-on" href="/robberies-creator/server/police-alerted">
    Triggered once, server side, when police is alerted.
  </Card>

  <Card title="Allow or refuse a step" icon="user-lock" href="/robberies-creator/server/can-player-do-heist-step">
    Decide from your own script who can use a heist step, for example only a party.
  </Card>
</CardGroup>
