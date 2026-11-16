---
title: "Servidor"
description: "Events y funciones del lado del servidor disponibles en Robberies Creator."
icon: "server"
---

Esta página lista los events y las funciones del **lado del servidor** disponibles en Robberies Creator.

<CardGroup cols={2}>
  <Card title="Robo iniciado" icon="play" href="/es/robberies-creator/server/heist-started">
    Se activa cuando empieza un robo.
  </Card>

  <Card title="Robo finalizado" icon="flag-checkered" href="/es/robberies-creator/server/heist-finished">
    Se activa cuando se completa un robo.
  </Card>

  <Card title="Paso completado" icon="circle-check" href="/es/robberies-creator/server/step-completed">
    Se activa cuando se completa un paso de un robo.
  </Card>

  <Card title="Alerta a la policía" icon="siren-on" href="/es/robberies-creator/server/police-alerted">
    Se activa una vez, en el servidor, cuando se alerta a la policía.
  </Card>

  <Card title="Permitir o rechazar un paso" icon="user-lock" href="/es/robberies-creator/server/can-player-do-heist-step">
    Decide desde tu propio script quién puede usar un paso de un robo, por ejemplo solo una party.
  </Card>
</CardGroup>
