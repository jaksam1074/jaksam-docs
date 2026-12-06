---
title: "Bancos de crafteo"
icon: "hammer"
description: "Coloca bancos donde los jugadores craftean con recetas, con planos, herramientas y una cola"
---

Los bancos de crafteo permiten a los jugadores convertir materiales en armas, comida o herramientas en el sitio que elijas. Los crafteos van a una cola: los jugadores pueden irse y recoger los resultados más tarde, incluso después de un reinicio del servidor.

<Frame>
  ![Un banco de armero con sus recetas, la cola y la salida](/images/crafting-benches.jpg)
</Frame>

## Crear un banco

<Steps>
  <Step title="Abre la pestaña Crafteo">
    `/inventory` → **Crafteo** → **Crear banco**, o **Añadir plantilla** para un banco ya listo (Gunsmith bench, Kitchen o Mechanic bench): el editor se abre ya rellenado, solo falta poner el sitio.
  </Step>
  <Step title="Colócalo">
    En la pestaña **General**, añade al menos una coordenada: **Añadir donde estoy** toma tu posición, **Elegir coords** en una fila lo coloca en el mundo. En **Qué hay en el banco** elige nada (solo el marcador), un prop o un ped.
  </Step>
  <Step title="Añade recetas">
    En la pestaña **Recetas**, para cada receta elige el objeto que se fabrica y la **Cantidad fabricada**, los ingredientes, el tiempo y, si quieres, una categoría y un plano.
  </Step>
  <Step title="Guarda">
    Haz clic en **Crear**. El banco aparece en el juego al momento, sin reiniciar.
  </Step>
</Steps>

## Recetas

| Opción | Qué hace |
|---|---|
| Ingredientes | Se quitan cuando el crafteo entra en la cola, por cada crafteo en cola. Cancelar un crafteo los devuelve |
| **Herramienta, se conserva** | El ingrediente se queda en el inventario y pierde la **Durabilidad perdida por crafteo (%)** que pongas |
| **Tiempo (segundos)** | Cuánto dura un crafteo. Un crafteo fabrica la **Cantidad fabricada**, los crafteos se hacen uno detrás de otro |
| Plano | La receta sigue bloqueada hasta que el jugador lleve ese objeto |

Los planos son objetos de tipo `blueprint`. Pon `uses` en sus metadatos para decidir cuántos crafteos permiten, sin él nunca se gastan. O activa **Ajustes** → **Crafteo** → **Los planos enseñan la receta al usarlos**: entonces usar un plano desde el inventario desbloquea su receta para ese personaje para siempre, y lo consume.

## En el banco

Los jugadores pulsan **E** en el banco (o usan **Usar banco de trabajo** con ox_target o qb-target, cuando el banco tiene un prop o un ped): la lista de recetas, los ingredientes que tienen y los que necesitan, una cantidad, **Craftear** y la cola. Los objetos terminados esperan en la salida del banco, que es personal para cada personaje. Cuando la salida está llena, los siguientes crafteos esperan hasta que los jugadores saquen objetos.

## Restricciones

La pestaña **Acceso** limita un banco a **Solo algunos trabajos** o **Solo algunas bandas** (**Público** por defecto). El servidor comprueba la distancia, el trabajo y la banda en cada crafteo.

## Conviene saber

- **Ajustes** → **Crafteo** → **Bancos de trabajo** apaga todos los bancos sin borrar nada
- Borrar un banco devuelve los ingredientes de los crafteos que siguen en la cola, pero los objetos que esperan en sus salidas se pierden
- **Huecos de salida** (20 por defecto) define el tamaño de la salida de cada jugador

## Para desarrolladores

Registra los hooks de servidor con `exports['jaksam_inventory']:registerHook(name, function(payload) ... end)`:

- `onPreCraft` se ejecuta antes de quitar nada. Devuelve `false` (y, si quieres, un mensaje) para cancelar. El payload tiene `playerId`, `identifier`, `benchId`, `recipeId`, `itemName`, `amount` (crafteos en cola), `outputAmount` e `inventoryId`
- `onPostCraft` se ejecuta una vez por cada crafteo terminado, cuando llega a la salida, aunque el jugador esté desconectado (entonces `playerId` es nil). El payload tiene `identifier`, `benchId`, `recipeId`, `itemName`, `amount` (la Cantidad fabricada) e `inventoryId` (la salida)
