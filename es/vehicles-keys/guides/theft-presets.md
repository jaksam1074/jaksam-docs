---
title: "Presets de robo y código de ajustes"
icon: "sliders"
description: "Elige con un clic lo difícil que es robar coches, y copia tus ajustes de robo a otro servidor con un código corto"
---

Arriba de `/vehiclekeys` > **Ajustes** está el recuadro **Puente, búsqueda de llaves y entrada forzada: qué dificultad**. Elige un preset y todos los campos de robo de la página se rellenan por ti.

## Usar un preset

<Steps>
  <Step title="Elige un preset">
    Haz clic en **Casual**, **Balanced**, **Serious RP** o **Hardcore**. Van del más fácil al más difícil.
  </Step>
  <Step title="Mira los cambios">
    Una ventana muestra cada campo que va a cambiar, con el valor viejo y el nuevo. Pulsa **Rellenar los campos**, o **Cancelar** para dejarlo todo como está.
  </Step>
  <Step title="Guarda">
    Pulsa **Aplicar los cambios** abajo de la página. No se guarda nada antes de esto.
  </Step>
</Steps>

La etiqueta junto a los presets dice **Ahora: Balanced** cuando tus campos coinciden con un preset, o **Ahora: tus propios valores** cuando cambiaste algo a mano. Un servidor nuevo empieza en **Balanced**.

## Qué pone cada preset

| Campo | Casual | Balanced | Serious RP | Hardcore |
|---|---|---|---|---|
| Los jugadores deben hacer el puente a los coches sin llaves | Encendido | Encendido | Encendido | Encendido |
| Minijuego del puente | Barra de progreso | Barra de progreso | Cables del contacto | Cables del contacto |
| Tiempo para puentear (segundos) | 3 | 5 | 5 | 5 |
| Probabilidad de éxito al hacer el puente (%) | 100 | 100 | 100 | 100 |
| Probabilidad de que un intento fallido active la alarma (%) | 0 | 0 | 25 | 50 |
| Segundos antes de que el mismo jugador pueda reintentar con ese coche | 0 | 0 | 10 | 30 |
| Can search for keys | Encendido | Encendido | Encendido | Encendido |
| Probabilidad de encontrar las llaves (%) | 80 | 50 | 30 | 15 |
| Seconds to search for keys | 2 | 3 | 5 | 8 |
| Bloquear los coches NPC aparcados | Apagado | Apagado | Encendido | Encendido |
| Bloquear los coches NPC en marcha | Apagado | Apagado | Encendido | Encendido |
| Los jugadores pueden romper las ventanillas de los coches de jugadores | Apagado | Apagado | Encendido | Encendido |
| La ganzúa no abre coches de jugadores | Encendido | Apagado | Apagado | Apagado |
| Probabilidad de avisar a la policía cuando se roba un coche NPC (%) | 10 | 35 | 60 | 90 |

<Info>
  Un preset nunca toca el [emulador de llave](/es/vehicles-keys/guides/key-emulator) ni la [copia de llaves](/es/vehicles-keys/guides/key-cloning): tienen sus propias configuraciones listas en sus secciones. Tampoco toca nunca el idioma, los permisos, los webhooks ni los vehículos de trabajo.
</Info>

## Copiar tus ajustes a otro servidor

El **código de ajustes** es un texto corto que guarda tus valores de robo. Úsalo para tener una copia de seguridad, para pasar tus ajustes a un segundo servidor o para compartirlos con el dueño de otro servidor en Discord.

<Tabs>
  <Tab title="Copiar">
    1. Pulsa **Copiar código de ajustes**
    2. Pulsa **Copiar** en la ventana. El código empieza por `VK1:`
    3. Pégalo donde quieras guardarlo
  </Tab>
  <Tab title="Pegar">
    1. En el otro servidor pulsa **Pegar un código de ajustes**
    2. Pega el código entero y pulsa **Mostrar los cambios**
    3. Revisa la lista y pulsa **Rellenar los campos**
    4. Pulsa **Aplicar los cambios**
  </Tab>
</Tabs>

El código solo guarda los 14 campos de la tabla de arriba. Nunca guarda el emulador de llave, la copia de llaves, los webhooks ni los permisos. Si el texto no es un código de este script, lees "This is not a settings code of this script".

## Tus propios presets

Los presets están en `vehicles_keys/integrations/sh_integrations.lua`, en la tabla `THEFT_PRESETS`. Cambia sus valores o copia uno para añadir el tuyo: `label` es el nombre del botón. Reinicia el script después de editar el archivo.
