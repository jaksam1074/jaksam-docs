---
title: "Edición rápida de objetos"
icon: "table-cells"
description: "Edita pesos, pilas, rareza y nombres de muchos objetos a la vez, como en una hoja de cálculo"
---

La pestaña **Objetos** de `/inventory` tiene dos vistas: **Explorar**, que abre un objeto cada vez, y **Edición rápida**, una tabla que editas directamente.

<Frame>
  ![La tabla de Edición rápida de la pestaña Objetos](/images/quick-edit-items.jpg)
</Frame>

## Editar

- Haz clic en una celda y escribe. **Intro** y las flechas te mueven entre celdas, **Esc** vuelve a poner el valor guardado
- Las celdas cambiadas se resaltan, los valores incorrectos (una palabra en un peso) se ponen en rojo y no dejan guardar hasta que los corrijas
- Marca filas a la izquierda (Mayús+clic marca un rango), ve a una celda y haz clic en **Rellenar las filas seleccionadas**: su valor va a la misma columna de cada fila marcada
- Pega en una celda las celdas copiadas de Excel o Google Sheets para rellenar las filas de debajo (o solo las marcadas), también varias columnas a la vez. Las filas se rellenan por posición, no por ID: mantenlas en el mismo orden que la tabla
- **Copiar tabla** copia las filas que ves, para pegarlas en una hoja de cálculo

## Guardar

**Guardar** escribe todos los cambios de una vez (el botón cuenta los objetos cambiados), con una copia de seguridad de tu archivo de objetos, y los jugadores ven los nuevos valores al momento. Si un valor es incorrecto, no se guarda nada. **Descartar cambios** tira todos los cambios sin guardar, después de preguntar.

Columnas: nombre, peso, apilable, máximo por casilla, rareza, cierra el inventario, tamaño en la cuadrícula, caducidad. La imagen, el ID y el tipo son de solo lectura, y todo lo demás se queda en el editor de objetos. Los objetos creados por otro script aparecen en gris y no se pueden editar aquí.
