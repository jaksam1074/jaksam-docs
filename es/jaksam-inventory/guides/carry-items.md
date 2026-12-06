---
title: "Llevar objetos grandes en brazos"
icon: "box"
description: "Los objetos grandes se llevan en brazos con una pose real, uno a la vez, y se sueltan con una tecla"
---

Algunos objetos son demasiado grandes para los bolsillos: una caja de almacenaje, un maletín, una caja de mercancía. Con esta opción activada, el jugador que tiene uno lo sostiene en brazos con una pose real, y todos lo ven. Lo suelta con una tecla.

<Frame>
  ![Un jugador cargando una Storage Crate, con la tecla para soltarla encima](/images/carry-items.jpg)
</Frame>

## Actívalo

Abre `/inventory` → **Ajustes** → **Visto en el personaje** → marca **Llevar objetos grandes en brazos** → **Aplicar cambios**.

Está **desactivado por defecto**, también en los servidores que se actualizan.

## Qué pueden y qué no pueden hacer los jugadores

| Estilo | Mientras lo cargan |
|---|---|
| **Caja con los dos brazos** | No pueden correr, ni saltar, ni subir a vehículos, ni usar armas |
| **Bolsa en una mano** | Caminan y corren como siempre, sin armas |

- **Solo uno a la vez**, lo comprueba el servidor. Un segundo se rechaza con "Ya estás cargando algo, suéltalo primero", y una pila de ellos no se puede coger de una vez
- Un objeto cargado no puede ir dentro de una mochila que lleva puesta el jugador: "Es demasiado grande para una bolsa, llévalo en brazos"
- **Para soltarlo**, los jugadores pulsan **G**: la tecla aparece encima del objeto, y el objeto se deja en el suelo donde están. No pueden soltarlo si están muertos, esposados, en un vehículo o con el inventario abierto
- Dar, soltar o guardar el objeto desde el inventario funciona como con cualquier objeto, y los brazos quedan libres otra vez

## Objetos incluidos

| Objeto | Estilo | Dentro |
|---|---|---|
| **Storage Crate** (`storage_crate`) | Caja con los dos brazos | 16 casillas, 40 kg |
| **Briefcase** (`storage_briefcase`) | Bolsa en una mano | 4 casillas, 10 kg |

Los dos son contenedores: los jugadores los abren como una mochila. Los servidores que se actualizan también los reciben.

## Hacer que cualquier objeto se lleve en brazos

1. Abre `/inventory` → **Objetos** y haz clic en el objeto
2. Ve a la pestaña **Mundo**
3. En **Visto en el personaje**, marca **Llevado en brazos**
4. Elige el estilo, **Caja con los dos brazos** o **Bolsa en una mano**, y el **Modelo del prop** que se sostiene
5. Deja la posición y la rotación vacías para usar las del estilo, o ajústalas, y luego haz clic en **Vista previa** para verlo en tu personaje
6. Haz clic en **Guardar**

<Tip>
  Da también un tamaño en la cuadrícula a los objetos grandes que se llevan en brazos (**Tamaño en la cuadrícula** en el mismo editor), así también ocupan en el inventario lo que deben. Consulta [Objetos de varias casillas](/es/jaksam-inventory/guides/multi-cell-items).
</Tip>

## Cambiar la tecla

La tecla para soltar está en **Ajustes** → **Controles** → **Tecla para soltar un objeto cargado**. Haz clic en ella para elegir otra tecla. Es un control de GTA, que aparece como un número (**47** es la G), así que los jugadores no pueden cambiarla en su propia asignación de teclas.
