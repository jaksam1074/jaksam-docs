---
title: "Barra rápida como cinturón"
icon: "grip-lines"
description: "Saca las casillas 1-5 de la mochila y conviértelas en un cinturón propio, sin perder espacio"
---

Con el cinturón activado, las cinco casillas de la barra rápida salen de la cuadrícula de la mochila y se convierten en una tira propia bajo el inventario del jugador. La mochila recupera una fila entera, así que no se pierde espacio. Las teclas 1-5 siguen usando las casillas del cinturón como antes.

<Frame>
  ![El cinturón bajo el inventario del jugador, con un rifle y una pistola](/images/hotbar-as-belt.jpg)
</Frame>

## Actívalo

Abre `/inventory` → **Ajustes** → **Barra rápida**:

<ParamField path="Barra rápida como cinturón" type="casilla de verificación" default="desactivado">
  Las casillas 1-5 se convierten en un cinturón dibujado bajo el inventario del jugador, y el inventario gana una fila más.
</ParamField>

<ParamField path="Armas solo desde el cinturón" type="casilla de verificación" default="desactivado">
  Un arma solo se puede sacar a la mano desde el cinturón. La rueda de armas muestra solo las armas del cinturón. Necesita **Barra rápida como cinturón** activada.
</ParamField>

Haz clic en **Aplicar cambios**. Los jugadores ven el cinturón la próxima vez que abren el inventario.

## Cómo se juega

- **Lo que los jugadores ponen en el cinturón lo gestionan ellos.** Las tiendas, los trabajos, el crafteo y otros scripts nunca ponen objetos ahí, y cuando un script quita un objeto, lo quita primero de la mochila
- **Solo objetos de una casilla.** Un objeto más grande no puede ir en el cinturón: "En el cinturón solo caben objetos de una ranura". Los objetos grandes que ya están en las casillas 1-5 cuando lo activas pasan solos a la mochila
- **Armas solo desde el cinturón**: a un jugador que intenta equiparse un arma desde la mochila se le dice "Las armas solo se pueden sacar del cinturón"
- **Los registros, los robos y el staff** ven el cinturón con el resto del inventario, y pueden coger de él como siempre

## Para servidores que se actualizan

No cambia nada hasta que marques **Barra rápida como cinturón**. Activarlo o desactivarlo más tarde es seguro: los objetos nunca se borran, y los inventarios de los jugadores conectados se actualizan al momento.
