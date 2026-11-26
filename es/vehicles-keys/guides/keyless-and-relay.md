---
title: "Acceso sin llave y ataque de relé"
icon: "tower-broadcast"
description: "Coches que se abren por la manija y se cierran solos, el relé que roba su señal y el bloqueador de señal que la protege"
---

El **acceso sin llave** hace que algunos coches funcionen como un coche moderno: el dueño los abre por la manija y se cierran solos cuando el dueño se aleja. El **ataque de relé** es la respuesta del ladrón: un dispositivo que capta la señal de la llave de un coche keyless. El **bloqueador de señal** protege al dueño.

Los dos están **desactivados por defecto**.

## Acceso sin llave

### Para el jugador

- Ve a tu coche keyless y pulsa **F** en la manija: se abre y entras. Lees "Abierto por tu llave keyless"
- Bájate y aléjate: tras unos segundos y unos metros se cierra solo. Lees "Cerrado solo: te alejaste (keyless)"
- No se cierra si alguien sigue dentro o hay una puerta abierta. Lees "No se cerró sola: hay una puerta abierta"
- Tu mando muestra la etiqueta **Keyless** en estos coches
- ¿No quieres que se cierre solo? Abre el mando, pulsa el engranaje y desmarca **Cerrar solo cuando me alejo (coches keyless)**

**U** y el mando siguen funcionando como siempre en los coches keyless.

### Para el admin

Abre `/vehiclekeys` > **Ajustes** > **Acceso sin llave**.

| Opción | Qué hace |
|---|---|
| Los coches de las clases marcadas se abren por la manija y se cierran solos | Activa el acceso sin llave |
| Clases de vehículos con acceso sin llave | Solo los coches de las clases marcadas lo tienen. **Deportivos + Súper** y **Todos los coches** las marcan con un clic |
| Distancia que lo cierra (metros) | Cuánto tiene que alejarse el conductor, 8 m por defecto |
| Segundos tras bajarse antes de que pueda cerrarse | 3 s por defecto |

## Ataque de relé

Solo se pueden captar coches con **acceso sin llave**. El acceso sin llave tiene que estar activado, si no el relé no capta nada.

### Para el ladrón

<Steps>
  <Step title="Enciende el dispositivo">
    Usa el **Relay device** (`key_relay`) de tu inventario. Una tarjeta muestra "Relé escuchando", el tiempo restante y "Coches keyless al alcance".
  </Step>
  <Step title="Espera cerca de un dueño">
    Quédate dentro del alcance (25 m por defecto) de un coche keyless. Cuando su dueño lo cierra o lo abre, de cualquier forma (llave, mando, manija o al alejarse), llega la señal.
  </Step>
  <Step title="Capta la señal">
    Empieza un minijuego. Con el de por defecto, pulsa **Space** para parar la aguja dentro de la ventana verde 3 veces.
  </Step>
  <Step title="Llévatelo">
    Lees "Señal captada: tienes las llaves de ... durante 10 min". Cuando se acaban los minutos, las llaves dejan de funcionar.
  </Step>
</Steps>

Usa el dispositivo otra vez para apagarlo. Tras un uso necesita un tiempo antes de volver a funcionar.

### Para el dueño

- El dueño puede leer **"Tu mando hace cosas raras"** cuando un ladrón lo intenta (30% de probabilidad por defecto)
- Llevar un **Signal blocker** (`signal_blocker`) en el inventario protege cada cierre y apertura que haces. No hace falta nada más: no tienes que usarlo
- Las llaves captadas son temporales: dejan de funcionar solas tras los minutos que puso el admin

### Para el admin

Abre `/vehiclekeys` > **Ajustes** > **Ataque de relé**.

| Opción | Qué hace |
|---|---|
| Los ladrones pueden captar la señal de los coches keyless con un relé | Activa el ataque de relé |
| Nombre del objeto relé | `key_relay` por defecto |
| Nombre del objeto bloqueador | `signal_blocker` por defecto. Vacío: nadie está protegido |
| Minijuego | El minijuego que se juega para captar la señal |
| Segundos de espera | Cuánto tiempo escucha el dispositivo tras un uso, 60 s por defecto |
| Alcance (metros) | El ladrón tiene que estar así de cerca del dueño y del coche, 25 m por defecto |
| Minutos que funcionan las llaves captadas | 10 min por defecto |
| Segundos antes de que el relé vuelva a funcionar | 120 s por defecto, contados desde que se encendió |
| Probabilidad de que el dueño lo note (%) | 30% por defecto |
| Policías conectados necesarios | 0 por defecto |
| El relé se gasta tras un uso | Desactivado por defecto |
| También se pueden captar los coches de los jugadores | Activado por defecto. Desactivado: solo coches sin dueño |

Los dos objetos están en [Instalación > Items](/es/vehicles-keys/installation#items) y tienen que existir en tu inventario con los mismos nombres.

<Info>
  La dificultad del minijuego sigue **Dificultad por clase de vehículo** en **Puenteando**: un súper es más difícil de captar que un sedán.
</Info>
