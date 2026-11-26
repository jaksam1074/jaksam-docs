---
title: "Emulador de llave"
icon: "walkie-talkie"
description: "Un dispositivo de ladrón que abre un coche cerrado sin romper el cristal, con un minijuego de tres pasos"
---

El **emulador de llave** es un dispositivo de mano para ladrones. Usado junto a un coche cerrado, abre un minijuego corto y, si sale bien, las puertas se abren con el parpadeo y el pitido de siempre, **sin romper ninguna ventanilla**. Al coche todavía hay que [hacerle el puente](/es/vehicles-keys/guides/hotwire-and-search).

Está **desactivado por defecto**.

## Para el ladrón

<Steps>
  <Step title="Ponte junto a un coche cerrado">
    A pie, al lado de una puerta. El coche tiene que estar cerrado.
  </Step>
  <Step title="Usa el emulador">
    Usa el **Key emulator** (`key_emulator`) de tu inventario. Se abre el minijuego.
  </Step>
  <Step title="Juega los 3 pasos">
    1. **SINTONIZAR**: **A** y **D** sintonizan el coche. Mantén **E** cuando la señal esté llena
    2. **IGUALAR**: **W** y **S** deslizan tu respuesta sobre la onda del coche (en los coches difíciles **A** y **D** también la estiran). Mantén **E** para enviar
    3. **ENVIAR**: tu respuesta va al coche
  </Step>
  <Step title="Entra">
    Lees "El coche aceptó el código: puertas abiertas". Ahora hazle el puente.
  </Step>
</Steps>

Lo que te puede decir el minijuego:

| Mensaje | Significado |
|---|---|
| Sin respuesta: otro coche | Sintonizaste la señal equivocada, sigue sintonizando |
| El coche rechazó la respuesta | Las ondas no coincidían |
| El coche volvió a dormirse | Se acabó el tiempo |

Tras un fallo lo vuelves a intentar enseguida. Tras unos cuantos fallos (3 por defecto) el minijuego se convierte en una simple barra de progreso, para que nadie se quede atascado. Si te alejas del coche, se para.

### Cuando se niega

| Mensaje | Por qué |
|---|---|
| Bájate del vehículo para usar el emulador | Úsalo a pie |
| Este vehículo no está bloqueado | El coche ya está abierto |
| Este vehículo no tiene receptor para el emulador | Motos, bicicletas y coches sin puertas |
| Este coche no responde al emulador | El admin desactivó el emulador para este tipo de coche |
| Este coche es de un jugador: el emulador no puede abrirlo aquí | El servidor solo lo permite con coches sin dueño |
| El emulador necesita 60 s antes de volver a funcionar | Espera tras el último coche que abriste |
| No hay suficiente policía en la ciudad | El servidor necesita más policías conectados |

## Para el admin

Abre `/vehiclekeys` > **Ajustes** > **Emulador de llave** y marca **Los ladrones pueden abrir coches cerrados con un emulador de llave, sin romper el cristal**. Añade el objeto `key_emulator` a tu inventario, consulta [Instalación > Items](/es/vehicles-keys/installation#items).

### Configuraciones listas

Elige una y todos los campos se rellenan por ti. Después puedes cambiar cualquier campo.

| Configuración | Qué hace |
|---|---|
| **Tranquilo** | Fácil en todos los coches, nunca hace saltar una alarma, sin espera entre coches |
| **Equilibrado** | Tan difícil como hacer el puente, las alarmas lo hacen más difícil, 25% de probabilidad de alarma en un fallo, 60 s entre coches. Son los valores por defecto |
| **Hardcore** | Difícil en coches rápidos, los coches de policía lo rechazan, 2 policías conectados necesarios, el dispositivo se gasta y la apertura no es silenciosa |

La etiqueta **Now:** junto a las configuraciones dice con cuál coinciden tus campos.

### Opciones

| Opción | Qué hace |
|---|---|
| Nombre del objeto dispositivo | `key_emulator` por defecto |
| Cómo se juega | Minijuego, o solo una barra de progreso |
| Intentos fallidos antes de pasar a la barra | 3 por defecto |
| Segundos de la barra | 8 por defecto |
| Probabilidad de que un intento fallido haga saltar la alarma (%) | 25% por defecto |
| Segundos antes de que el dispositivo vuelva a funcionar | Contados desde el último coche abierto, 60 s por defecto. 0 = sin espera |
| Policías conectados necesarios | 0 por defecto (0 = ninguno) |
| La apertura es silenciosa: sin alarma cuando luego se hace el puente al coche | Activado por defecto. Desactivado: la alarma salta cuando el ladrón le hace el puente al coche |
| El dispositivo se gasta cuando abre un coche | Desactivado por defecto |
| También se pueden abrir los coches de los jugadores | Activado por defecto |
| Una alarma instalada en el coche de un jugador lo hace más difícil | Cada nivel de alarma añade un paso de dificultad, hasta Difícil |
| Dificultad por clase de vehículo | **Igual que el puente**, o desmárcalo para elegir para cada clase. **Apagado** significa que el dispositivo no funciona con esa clase, por ejemplo los vehículos de emergencia |
