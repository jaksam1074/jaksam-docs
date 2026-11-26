---
title: "Romper ventanillas y usar la ganzúa"
icon: "car-burst"
description: "Entra en un coche cerrado sin llaves: rompe el cristal o fuerza la cerradura"
---

Un coche cerrado se puede abrir sin llaves de dos formas: **romper una ventanilla** (rápido y ruidoso) o **forzar la cerradura** (necesita una ganzúa y un minijuego). Las dos solo abren las puertas: al coche todavía hay que [hacerle el puente](/es/vehicles-keys/guides/hotwire-and-search).

## Para el jugador

<Tabs>
  <Tab title="Romper el cristal">
    <Steps>
      <Step title="Intenta entrar">
        Ve a un coche cerrado y pulsa **F** como siempre. Ves **Pulsa [E] para romper el cristal**.
      </Step>
      <Step title="Rómpelo">
        Pulsa **E**. La ventanilla se rompe y entras.
      </Step>
    </Steps>
  </Tab>
  <Tab title="Forzar la cerradura">
    <Steps>
      <Step title="Ponte al lado del coche">
        El coche tiene que estar cerrado y a menos de 3 m.
      </Step>
      <Step title="Usa la ganzúa">
        Usa el objeto **lockpick** de tu inventario y juega al minijuego de la ganzúa. Tienes 5 intentos.
      </Step>
      <Step title="Entra">
        Si sale bien, las puertas se abren.
      </Step>
    </Steps>
  </Tab>
</Tabs>

<Warning>
  Romper una ventanilla activa la alarma al momento. Forzar la cerradura es silencioso, pero la alarma salta cuando le **haces el puente** al coche. El coche de un jugador solo suena si su dueño [instaló una alarma](/es/vehicles-keys/guides/alarms). Con un coche NPC puede que se avise a la policía.
</Warning>

## Para el admin

Abre `/vehiclekeys` > **Ajustes**.

### Ventanillas y coches NPC

| Opción | Qué hace |
|---|---|
| Los jugadores pueden romper las ventanillas de los coches de jugadores | Desactivado por defecto: solo se puede entrar a la fuerza en coches NPC |
| Desactivar romper ventanillas en todos los coches | Nadie puede romper ventanillas, los coches cerrados se quedan cerrados |
| Bloquear los coches NPC en marcha | Un coche NPC con conductor siempre está cerrado |
| Bloquear los coches NPC aparcados | Los coches NPC aparcados están cerrados. También puede cerrar coches que no querías, por ejemplo coches creados por otros scripts |
| Probabilidad de avisar a la policía cuando se roba un coche NPC (%) | Se usa cuando salta la alarma de un coche NPC |

### Ganzúa

| Opción | Qué hace |
|---|---|
| Lockpick item name | `lockpick` por defecto |
| La ganzúa se gasta | El objeto se quita en cada uso |
| La ganzúa no abre coches de jugadores | La ganzúa solo funciona con coches NPC |

<Note>
  El minijuego de la ganzúa viene del [script de lockpick](https://github.com/baguscodestudio/lockpick) gratuito de baguscodestudio. Tiene que estar iniciado, consulta [Instalación](/es/vehicles-keys/installation). Con [Doors Creator](https://fivem.jaksam-scripts.com/) en el servidor, el mismo objeto ganzúa abre la puerta cerrada más cercana cuando no hay un coche más cerca.
</Note>

Los [presets de robo](/es/vehicles-keys/guides/theft-presets) también cambian estos campos. Para entrar en un coche de forma más silenciosa, consulta el [emulador de llave](/es/vehicles-keys/guides/key-emulator).
