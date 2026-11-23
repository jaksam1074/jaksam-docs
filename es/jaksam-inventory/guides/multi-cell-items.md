---
title: "Objetos de varias casillas"
icon: "table-cells-large"
description: "Haz que los objetos grandes, como rifles o cajas de herramientas, ocupen más de una casilla del inventario"
---

Un objeto puede ocupar más de una casilla de la cuadrícula: un rifle de 3 casillas de ancho, una caja de herramientas de 2 x 2. Los jugadores ven un único objeto grande sobre sus casillas, lo arrastran desde cualquier parte y ven dónde caerá antes de soltarlo.

Los tamaños cuentan en el inventario del jugador, maleteros, guanteras, almacenes y mochilas. Las tiendas, el omnipack, los objetos en el suelo y los contenedores de basura siguen mostrando cada objeto como una casilla.

## Definir un tamaño

### Desde el juego

1. Abre `/inventory` y ve a **Objetos**
2. Haz clic en el objeto para editarlo
3. En **Tamaño en la cuadrícula**, haz clic en la casilla donde termina el objeto: la zona coloreada desde la esquina superior izquierda es su tamaño
4. Haz clic en **Guardar**

1 x 1 es un objeto normal. El cambio se aplica al momento, también a los objetos que los jugadores ya tienen.

### Desde items.lua

Añade `size` al objeto en `jaksam_inventory_data/items.lua`:

```lua
['WEAPON_CARBINERIFLE'] = {
    label = 'Carbine Rifle',
    weight = 3.0,
    stackable = false,
    type = 'weapon',
    size = { w = 3, h = 1 }, -- 3 casillas de ancho, 1 de alto
},
```

### Desde otro script

`registerItem` también acepta `size`:

```lua
exports['jaksam_inventory']:registerItem('big_crate', {
    label = 'Big Crate',
    weight = 10.0,
    stackable = false,
    size = { w = 2, h = 2 },
})
```

## Cómo se juega

- **Arrastrar**: el objeto cae con su casilla superior izquierda donde está la casilla superior izquierda del objeto arrastrado, así la parte bajo el cursor sigue bajo él
- **Vista previa**: al arrastrar, una zona verde muestra dónde iría el objeto, una roja que ahí no cabe
- **Soltar sobre un objeto grande**: cualquiera de sus casillas funciona como el propio objeto, para apilar, intercambiar, meter algo en una mochila o montar un accesorio de arma
- **Intercambios**: dos objetos se intercambian solo si cada uno cabe donde estaba el otro
- **Hotbar**: un objeto grande en la primera fila del inventario del jugador funciona con la tecla de la hotbar de su casilla superior izquierda, las teclas de las demás casillas que ocupa quedan vacías
- **Peso**: cuenta como antes, el tamaño es un límite más

## Conviene saber

- **Cambiar un tamaño después**: los objetos que ya no caben donde están se mueven solos al primer sitio libre. Si no hay espacio, se quedan en su casilla mostrados como una sola casilla y nunca se borran, hasta que el jugador los mueva a una zona libre
- **Límites**: un objeto puede ser como máximo tan ancho como la cuadrícula (5 casillas). Los objetos no giran
- **Inventarios pequeños**: un objeto solo cabe en un inventario con filas suficientes. Una mochila de 4 casillas o el maletero de una moto con 5 tienen una fila, ahí no cabe nada de más de 1 de alto: dales más casillas o deja esos objetos con 1 de alto
- **Para desarrolladores**: un objeto se sigue guardando en una sola casilla, la superior izquierda, así que los exports devuelven los mismos datos que antes. `canCarryItem` cuenta el espacio libre para todo el tamaño, y `addItem` con una casilla donde el objeto no cabe lo pone en el primer sitio donde sí cabe
