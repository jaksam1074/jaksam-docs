---
title: "Alarmas de coche"
icon: "bell-exclamation"
description: "Instala una alarma en tu coche y mira qué hace cada uno de los 4 niveles cuando un ladrón entra"
---

Los jugadores pueden instalar una **alarma** en su propio coche. Hay 4 niveles, y cada nivel hace todo lo que hace el anterior, y algo más.

## Los 4 niveles

| Nivel | Objeto | Qué pasa cuando salta la alarma |
|---|---|---|
| 1 | `vehicle_alarm_1` | Suena la sirena |
| 2 | `vehicle_alarm_2` | Sirena, y el dueño lee "Alarma de vehículo activada" con una marca en el mapa donde saltó |
| 3 | `vehicle_alarm_3` | Como el nivel 2, y el dueño ve moverse el coche en el mapa ("Vehículo robado") durante un rato |
| 4 | `vehicle_alarm_4` | Como el nivel 3, y la policía también ve el coche en el mapa |

<Note>
  Los avisos y las marcas en el mapa solo le llegan al dueño cuando está conectado. La policía son los trabajos de `POLICE_JOBS_NAMES` en `vehicles_keys/integrations/sv_integrations.lua` (`police` y `sheriff` por defecto).
</Note>

## Cuándo salta la alarma

- Alguien **rompe una ventanilla** del coche
- Alguien le **hace el puente** al coche después de forzar su cerradura
- Un ladrón **falla un minijuego** en el coche, con la probabilidad que puso el admin (puente, emulador de llave, programador de llaves)
- Alguien le hace el puente al coche después de abrirlo con el **emulador de llave**, cuando "La apertura es silenciosa" está desactivado

Una alarma también hace más difícil el [emulador de llave](/es/vehicles-keys/guides/key-emulator) y puede avisar al dueño mientras un ladrón [copia la llave](/es/vehicles-keys/guides/key-cloning).

## Para el jugador

<Steps>
  <Step title="Consigue un objeto alarma">
    Compra o recibe uno de los objetos de `vehicle_alarm_1` a `vehicle_alarm_4`.
  </Step>
  <Step title="Ponte al lado de tu coche">
    A menos de 3 m de un coche que es tuyo.
  </Step>
  <Step title="Usa el objeto">
    Úsalo desde tu inventario. Ves **Instalando alarma...** durante unos segundos. El objeto se gasta y la alarma se queda en el coche, también tras un reinicio.
  </Step>
</Steps>

Usar un objeto alarma nuevo sustituye el nivel anterior.

<Info>
  Después de que saltó la alarma, tu mando dice "Tienes que entrar en el vehículo una vez para hacer eso". Sube a tu coche una vez y el mando vuelve a funcionar.
</Info>

## Para el admin

Abre `/vehiclekeys` > **Ajustes**.

| Opción | Qué hace |
|---|---|
| Objetos de alarma (un nombre de objeto por nivel) | El nombre del objeto de cada nivel. Tienen que existir en tu inventario |
| Trabajos que pueden instalar alarmas | Estos trabajos pueden instalar una alarma en cualquier coche, por ejemplo un mecánico. Los demás solo en sus propios coches. **Todos los trabajos permitidos** (por defecto) deja que cualquiera la instale en cualquier coche |
| Segundos para instalar alarma | Cuánto dura la instalación |
| Duración de la alarma acústica (segundos) | Cuánto tiempo suena la sirena |
| Marca donde saltó la alarma (nivel 2 y superiores) | Icono del mapa, color, tamaño y cuánto tiempo se queda la marca |
| Localizador en el mapa (niveles 3 y 4) | Icono del mapa, color, tamaño, cada cuánto se mueve y cuánto dura |

Los objetos alarma están en [Instalación > Items](/es/vehicles-keys/installation#items).

<Tip>
  Un coche NPC no tiene nivel de alarma. Cuando alguien entra a la fuerza, puede que se avise a la policía, con la probabilidad puesta en **Probabilidad de avisar a la policía cuando se roba un coche NPC (%)**.
</Tip>
