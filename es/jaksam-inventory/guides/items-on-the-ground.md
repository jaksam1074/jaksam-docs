---
title: "Objetos reales en el suelo"
icon: "box-open"
description: "Los objetos soltados quedan en el suelo tal como son: una pistola es una pistola, una hamburguesa es una hamburguesa"
---

Cuando un jugador suelta una pistola, en el suelo queda una pistola en lugar de la caja de siempre. Los objetos lanzados también caen tal como son. Los jugadores los recogen exactamente igual que antes.

<Frame>
  ![Una pistola soltada en el suelo](/images/item-on-ground.jpg)
</Frame>

<Note>
  **Desactivado en los servidores que se actualizan, activado en las instalaciones nuevas.** Un servidor que se actualiza mantiene la caja hasta que lo actives.
</Note>

## Actívalo

Abre `/inventory` → **Ajustes** → **Contenedor del suelo**:

<ParamField path="Mostrar el objeto en el suelo" type="casilla de verificación" default="activado en instalaciones nuevas">
  Un contenedor del suelo con un solo tipo de objeto muestra ese objeto en lugar de la caja.
</ParamField>

<ParamField path="Los contenedores del suelo mixtos muestran su objeto más pesado" type="casilla de verificación" default="desactivado">
  Un contenedor del suelo con objetos distintos muestra el más pesado. Si está desactivado, sigue siendo la caja.
</ParamField>

Haz clic en **Aplicar cambios**. Lo que se suelte a partir de ahora usa el nuevo aspecto, y un contenedor del suelo cambia de modelo cuando cambia su contenido: saca la pistola de un contenedor mixto y puede convertirse en el objeto que queda dentro.

## Qué modelo se usa

| Objeto | Modelo en el suelo |
|---|---|
| Armas | El arma misma, no hay nada que configurar |
| Objetos con un **Modelo en el suelo** | Ese prop |
| Objetos sin él | La caja puesta en **Ajustes** → **Contenedor del suelo** → **Modelo** |

## Poner el modelo de un objeto

1. Abre `/inventory` → **Objetos** y haz clic en el objeto
2. Ve a la pestaña **Mundo**
3. Escribe el nombre de un prop en **Modelo en el suelo**, por ejemplo `prop_cs_burger_01`
4. Haz clic en **Guardar**

Deja el campo vacío para mantener la caja para ese objeto.

## Conviene saber

- Solo cambia el aspecto: sigue siendo un contenedor del suelo, que se abre y se patea como antes
- El objeto queda plano sobre el suelo, también bajo un techo
- Un nombre de prop que no existe en el juego muestra la caja, no se rompe nada
- Las armas siempre usan su propio modelo: **Modelo en el suelo** es para los demás objetos
- Si lo desactivas, todo lo soltado vuelve a ser la caja al momento
