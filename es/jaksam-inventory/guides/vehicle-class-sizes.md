---
title: "Tamaño del maletero y la guantera por clase de vehículo"
icon: "car-side"
description: "Decide cuánto lleva un compacto, un SUV o una furgoneta, directamente desde el menú de administración"
---

Cada clase de vehículo (compactos, sedanes, SUV, furgonetas, etc.) puede tener su propio tamaño de maletero y de guantera, configurado desde una tabla del menú de administración en lugar de un archivo.

<Frame>
  ![La tabla de tamaños de maletero por clase de vehículo en los ajustes](/images/vehicle-class-sizes.jpg)
</Frame>

## Cambiar un tamaño

1. Abre `/inventory` → **Ajustes** → **Maletero y guantera por clase de vehículo**
2. Elige **Maletero** o **Guantera** encima de la tabla
3. Cambia **Peso máximo (kg)** o **Ranuras** de una clase
4. Haz clic en **Aplicar cambios**

La tabla viene rellenada con los tamaños que usa hoy tu servidor, y los nombres de las clases son los del juego. Un cambio se aplica la próxima vez que se abre ese maletero o esa guantera, sin reiniciar. Deja un campo vacío, o en 0, para usar el valor por defecto: el campo muestra cuál en gris.

<Note>
  Una clase en gris con **Ninguno para esta clase** no tiene maletero o no tiene guantera, tal como está configurado en `vehicles.lua`.
</Note>

## Qué tamaño gana

Del más específico al más general:

1. Un tamaño puesto para un solo modelo de coche en `jaksam_inventory_data/_data/vehicles.lua` (`trunkByModel`, `gloveboxByModel`)
2. Esta tabla
3. Los tamaños por clase de `vehicles.lua` (`trunkByClass`, `gloveboxByClass`)
4. Las filas **Maletero** y **Guantera** de **Ajustes** → **Tamaños de los inventarios**, que ahora indican que solo las usan las clases que se dejan vacías

## Para servidores que se actualizan

No cambia nada: la tabla muestra los tamaños que ya tenías, y solo se guardan los números que cambias. Una clase que nunca tocas sigue usando `vehicles.lua`.
