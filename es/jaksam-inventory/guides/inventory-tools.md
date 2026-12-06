---
title: "Ordenar, Depositar, Coger todo y vista previa de mochilas"
icon: "wand-magic-sparkles"
description: "Herramientas de un clic en los paneles del inventario y la vista previa del contenido de las mochilas"
---

Cuatro pequeñas herramientas que ahorran a los jugadores mucho arrastrar. Todas están **activadas por defecto** y se pueden desactivar una a una en `/inventory` → **Ajustes** → **General**.

| Opción en Ajustes → General | Por defecto |
|---|---|
| **Mostrar al pasar el ratón lo que guarda un objeto contenedor** | Activado |
| **Botón Depositar en alijos y maleteros** | Activado |
| **Botón Coger todo en el botín** | Activado |
| **Botón Ordenar en las cuadrículas** | Activado |
| **Reordenar para hacer sitio a objetos nuevos** | Desactivado |

## Vista previa de mochilas

Al pasar el ratón por encima de una mochila, una cartera, una caja de herramientas o cualquier otro objeto contenedor ves los iconos de lo que tiene dentro y cuánto pesa, sin abrirlo.

<Frame>
  ![Al pasar el ratón por encima de una mochila se ve lo que hay dentro](/images/backpack-preview.jpg)
</Frame>

## Depositar iguales

En almacenes, maleteros, guanteras, mochilas, contenedores del suelo y contenedores de basura, el botón de depositar mueve cada objeto que llevas y que el otro inventario ya tiene a sus pilas. La fila de la barra rápida, el arma en la mano, el chaleco antibalas que llevas puesto, el dinero y las mochilas se quedan siempre contigo.

## Coger todo

Mueve todo lo que hay en un contenedor del suelo, un contenedor de basura, un maletero, una guantera, un almacén o una mochila a tu inventario hasta que se acaben el peso o el espacio, y luego te dice cuántos objetos quedan. Los objetos que siguen ocultos por un registro o un contenedor de basura nunca se cogen.

Los jugadores registrados no se incluyen por defecto, así los robos mantienen su ritmo. Para permitirlo, añade `"player"` a `shared.quickActions.takeAllTypes` en `jaksam_inventory_data/current_config.json`.

## Ordenar

El botón de ordenar recoloca tu propio inventario, un maletero, una guantera, un almacén o una mochila: las pilas iguales se juntan, los objetos más grandes van primero y el espacio libre queda en un solo bloque, así un arma larga vuelve a caber. La fila de la barra rápida, el arma en la mano y las casillas con reglas propias nunca se mueven.

**Reordenar para hacer sitio a objetos nuevos**: cuando una compra, una entrega o un script añade un objeto que solo cabe después de reordenar, el inventario se ordena solo antes, y cada arma se queda donde está. Solo funciona mientras **Botón Ordenar en las cuadrículas** está activado.
