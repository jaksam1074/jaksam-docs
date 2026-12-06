---
title: "Rueda de uso rápido"
icon: "burger"
description: "Los jugadores comen, beben y se curan desde una rueda, sin abrir el inventario"
---

Los jugadores mantienen una tecla, apuntan a una hamburguesa, un agua o una venda, y sueltan: el objeto se usa con su animación, su barra de progreso y su tiempo de espera normales, como si pulsaran su tecla de la barra rápida. Cada objeto aparece una sola vez, con cuántos lleva el jugador.

<Frame>
  ![La rueda de uso rápido con agua, pan, una venda y un botiquín](/images/quick-use-wheel.jpg)
</Frame>

## Cómo la abren los jugadores

<CardGroup cols={2}>
  <Card title="Una tecla propia" icon="keyboard">
    En **Menú de pausa** → **Ajustes** → **Asignación de teclas** → **FiveM**, los jugadores asignan una tecla a **Rueda de uso rápido (mantener): comer, beber, curarse** y la mantienen pulsada. No hay tecla por defecto, así nadie recibe una asignación nueva que no ha pedido.
  </Card>
  <Card title="Dentro de la rueda de armas" icon="circle-dot">
    Con la rueda de armas personalizada activada (**Ajustes** → **Armas** → **Activar rueda de armas**), la rueda tiene una segunda pestaña: los jugadores mantienen la tecla de la rueda de armas y pulsan **Q** o **E** para cambiar entre armas y objetos. La rueda se vuelve a abrir en la última pestaña usada, y en los objetos cuando el jugador no tiene ningún arma.
  </Card>
</CardGroup>

La rueda no se abre mientras el inventario está abierto, ni cuando el jugador no puede usar el inventario (muerto, esposado o bloqueado por otro script).

## Elegir qué aparece

Abre `/inventory` → **Ajustes** → **Rueda de uso rápido**:

<ParamField path="Activar la rueda de uso rápido" type="casilla de verificación" default="activado">
  Si está desactivada, la tecla no hace nada y la rueda de armas no tiene pestaña de objetos.
</ParamField>

<ParamField path="Añadir comida, bebida y curación por sí solos" type="casilla de verificación" default="activado">
  Cada objeto que cambia el hambre, la sed o la salud, o que hace una animación al usarse. Las armas, la munición y las bolsas nunca se añaden.
</ParamField>

<ParamField path="Máximo de objetos en la rueda (1 a 12)" type="número" default="8">
  Los objetos que van primero en el inventario se quedan con los huecos.
</ParamField>

<ParamField path="También en la rueda, si los lleva" type="lista de objetos" default="water, medkit, armour">
  Estos objetos aparecen cuando el jugador los lleva, aunque no tengan efecto de uso, por ejemplo objetos que otro script hace usables. Haz clic en **Añadir objeto** para añadir uno.
</ParamField>

Haz clic en **Aplicar cambios**. Un jugador que no lleva nada que encaje ve "Nada para comer, beber o curarte".

## Para servidores que se actualizan

La rueda está activa en cuanto arranca la nueva versión, pero nadie la nota hasta que asigna una tecla o abre la rueda de armas. Para ocultarla del todo, desmarca **Activar la rueda de uso rápido**.
