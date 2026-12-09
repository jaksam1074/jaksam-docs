---
title: "Armas visibles en el cuerpo"
icon: "person-rifle"
description: "Muestra las armas que los jugadores llevan pero no tienen en la mano: armas largas en la espalda, una pistola en el muslo y cualquier objeto donde quieras"
---

<Warning>
  **Está activado por defecto después de la actualización.** Para desactivarlo: `/inventory` → **Ajustes** → **Visto en el personaje** → desmarca **Mostrar armas y equipo en el cuerpo** → **Aplicar cambios**.
</Warning>

Las armas que un jugador lleva pero no tiene en la mano las ve todo el que esté cerca: las armas largas en la espalda, la primera pistola en el muslo. El arma en la mano nunca se dibuja dos veces, y no se dibuja nada mientras el jugador va sentado en un vehículo.

<Frame>
  ![Un rifle en la espalda y una pistola en el muslo](/images/weapons-on-body.jpg)
</Frame>

## Ajustes

Abre `/inventory` → **Ajustes** → **Visto en el personaje**:

<ParamField path="Mostrar armas y equipo en el cuerpo" type="casilla de verificación" default="activado">
  Activa o desactiva toda la función. Los objetos que pusiste en el cuerpo desde el editor de objetos también siguen esta opción.
</ParamField>

<ParamField path="Armas largas en la espalda" type="Ninguna, 1 o 2" default="2">
  Cuántos rifles, escopetas, subfusiles, rifles de francotirador y ametralladoras se ven en la espalda. Los demás quedan ocultos.
</ParamField>

<ParamField path="Trabajos que no muestran nada en el cuerpo" type="trabajos">
  Los jugadores con uno de estos trabajos no muestran nada en el cuerpo, por ejemplo los policías de servicio. Elige los trabajos con el botón del maletín, y el rango a partir del cual se aplica.
</ParamField>

Haz clic en **Aplicar cambios** para guardar. Los jugadores ven el cambio al momento.

## Qué se ve y dónde

| Lo que lleva | Dónde se ve |
|---|---|
| Rifles, escopetas, subfusiles, rifles de francotirador, ametralladoras | En la espalda, hasta el número puesto en **Armas largas en la espalda** |
| La primera pistola | En el muslo derecho |
| Las demás pistolas, armas cuerpo a cuerpo, arrojadizas | En ningún sitio, salvo que les des un sitio |
| Un objeto con un sitio puesto en el editor de objetos | Donde lo pusiste |

Solo se ve lo que está en el inventario del propio jugador. Las armas dentro de una mochila quedan ocultas.

## Dar a un objeto su propio sitio en el cuerpo

Cualquier objeto puede verse en el cuerpo, un arma para moverla a otro sitio o un objeto normal como una radio o una bolsa:

1. Abre `/inventory` → **Objetos** y haz clic en el objeto
2. Ve a la pestaña **Mundo**
3. En **Visto en el personaje**, marca **Mostrarlo en el cuerpo**
4. Rellena **Modelo del prop** (por ejemplo `prop_cs_hand_radio`), elige **Dónde** (Espalda, Pecho, Cinturón, Muslo derecho, Muslo izquierdo) y ajusta la posición (metros) y la rotación (grados)
5. Haz clic en **Vista previa**: tu propio personaje muestra el prop durante unos segundos
6. Haz clic en **Guardar**

<Note>
  Un objeto con su propio sitio ya no sigue las reglas de la espalda y el muslo de arriba: siempre va donde lo pusiste, también cuando es un arma.
</Note>

## Animales y tus propios scripts

Los jugadores cuyo personaje es un animal no muestran nada en el cuerpo.

Para ocultar las armas de un jugador desde otro script, por ejemplo durante una cinemática o en una tienda de ropa, usa el export [Set weapons on body hidden](/es/jaksam-inventory/functions/client/set-weapons-on-body-hidden) en el cliente o [su versión de servidor](/es/jaksam-inventory/functions/server/set-weapons-on-body-hidden).

## Para servidores que se actualizan

La función está activa en cuanto arranca la nueva versión, con 2 armas largas en la espalda. Si tu servidor ya muestra armas en el cuerpo con otro script, desmarca **Mostrar armas y equipo en el cuerpo** para que los jugadores no las vean dos veces.
