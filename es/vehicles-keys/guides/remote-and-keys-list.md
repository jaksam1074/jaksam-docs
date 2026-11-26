---
title: "Mando y lista de llaves"
icon: "car-side"
description: "Cierra tu coche, usa el mando, da una copia de tus llaves y cambia la cerradura"
---

Cada jugador tiene dos pantallas: el **mando** del coche y la **lista de llaves** con todas las llaves que tiene.

## Teclas por defecto

| Tecla | Qué hace |
|---|---|
| **U** | Cierra o abre tu coche más cercano (hasta 15 m) |
| **U** dos veces, rápido | Abre el mando de tu coche más cercano (hasta 100 m) |
| **,** (coma) | Abre la lista de llaves |
| **G** | Enciende o apaga el motor, solo si el admin activó esta tecla |
| **Esc** | Cierra el mando o la lista de llaves |

Los jugadores pueden cambiar estas teclas en el juego: **Ajustes > Asignación de teclas > FiveM**, las líneas "Abrir/cerrar vehículo", "Abrir el menú de llaves de vehículos" y "Encender/Apagar motor del vehículo".

## Para el jugador

<Tabs>
  <Tab title="Mando">
    Pulsa **U** dos veces para abrirlo. Ves el nombre y la matrícula del coche y un dibujo del coche visto desde arriba.

    - **Bloquear** / **Desbloquear** y **Encender motor** / **Apagar motor** son botones del mando
    - Haz clic en una puerta, el capó o el maletero del dibujo para abrirlo o cerrarlo. Antes el coche tiene que estar abierto
    - Las flechas de arriba pasan de un coche tuyo cercano a otro ("Coche 1 de 3"). Elige uno en la lista para verlo en el mapa unos segundos
    - El engranaje abre tus propios ajustes: "Cerrar todas las puertas al bloquear el coche", "Abrir la puerta del conductor al desbloquear el coche" y "Cerrar solo cuando me alejo (coches keyless)"

    Un coche con [acceso sin llave](/es/vehicles-keys/guides/keyless-and-relay) muestra la etiqueta **Keyless** en el mando.
  </Tab>
  <Tab title="Lista de llaves">
    Pulsa **,** para abrirla. Cada llave que tienes es una fila con la matrícula, el nombre del coche y su tipo:

    | Tipo | Significado |
    |---|---|
    | **Tuya** | Un coche que es tuyo |
    | **Copia** | Una copia que te dio alguien |
    | **Temporal** | Llaves que dejan de funcionar en el próximo reinicio, por ejemplo llaves encontradas en un coche |

    Las llaves de los coches cercanos están arriba y dicen "cerca de ti". Usa el campo de búsqueda para encontrar una matrícula o el nombre de un coche.
  </Tab>
</Tabs>

### Dar una copia de tus llaves

<Steps>
  <Step title="Ponte al lado del jugador">
    La copia va al jugador más cercano, a menos de **5 m**. La tarjeta dice "Para el jugador a 2 m de ti", o "Nadie a menos de 5 m" cuando nadie está lo bastante cerca.
  </Step>
  <Step title="Abre la lista de llaves">
    Pulsa **,** y haz clic en la llave de tu coche (tipo **Tuya**).
  </Step>
  <Step title="Elige la copia">
    - **Copia temporal**: vale hasta que el servidor se reinicie
    - **Copia permanente**: se mantiene tras un reinicio, hasta que cambies la cerradura
  </Step>
</Steps>

El otro jugador recibe el mensaje "Recibiste una copia de las llaves de ...".

### Cambiar la cerradura

Úsalo cuando diste una copia a alguien en quien ya no confías, o cuando un ladrón puede haber copiado tu llave.

<Steps>
  <Step title="Abre la llave">
    Pulsa **,** y haz clic en la llave de tu coche.
  </Step>
  <Step title="Cambia la cerradura">
    Haz clic en **Cambiar la cerradura y recuperar todas las copias** y luego en **Cambiar la cerradura** para confirmar.
  </Step>
</Steps>

Todas las copias de ese coche dejan de funcionar: las que diste, las permanentes guardadas tras un reinicio, los [objetos llave](/es/vehicles-keys/guides/keys-as-items) y las copias que un ladrón hizo con un [programador de llaves](/es/vehicles-keys/guides/key-cloning). **Tu propia llave sigue funcionando.**

<Note>
  Las llaves captadas con un [relé](/es/vehicles-keys/guides/keyless-and-relay) no son copias: dejan de funcionar solas tras unos minutos.
</Note>

### Tirar una llave

Haz clic en una llave **Copia** o **Temporal**, luego en **Tirar las llaves** y en **Tirar**. Ya no puedes abrir ni arrancar ese coche. Las llaves de un coche que es tuyo no se pueden tirar.

## Para el admin

Todo está en `/vehiclekeys` > **Ajustes**.

| Opción | Qué hace |
|---|---|
| Los jugadores pueden dar copias de sus llaves | Activado por defecto. Desactivado: la lista de llaves dice "Este servidor no permite a los jugadores compartir las llaves de sus propios coches" |
| Tecla de bloqueo por defecto (los jugadores pueden cambiarla) | `u` por defecto |
| Tecla del menú de llaves por defecto (los jugadores pueden cambiarla) | `comma` por defecto |
| Posición del menú de llaves (jugadores) | Dónde se abre la lista de llaves en la pantalla |
| Los jugadores pueden caminar y mirar alrededor con el mando abierto | Activado por defecto. Desactivado: los jugadores se quedan quietos mientras el mando o la lista de llaves está abierto |
| Permitir puertas de cierre automático en el bloqueo del vehículo | Deja que los jugadores activen "Cerrar todas las puertas al bloquear el coche" |
| Permitir la apertura automática de la puerta del conductor al desbloquear el vehículo | Deja que los jugadores activen "Abrir la puerta del conductor al desbloquear el coche" |
| Enable toggle engine key | Añade la tecla del motor (**G** por defecto) |
| Auto start engine if the vehicle is owned | El motor arranca solo cuando el jugador sube a un coche del que tiene llaves |
| Bloqueo del vehículo: animación | La animación que se ve cuando el jugador cierra o abre |

<Info>
  Con la opción de compartir desactivada, **Cambiar la cerradura** sigue ahí cuando la [copia de llaves](/es/vehicles-keys/guides/key-cloning) está activada, así los dueños pueden dejar inútiles las copias de los ladrones.
</Info>
