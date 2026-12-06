---
title: "Ropa como objetos"
icon: "shirt"
description: "Convierte lo que llevan los jugadores en objetos, que se ponen arrastrándolos sobre el personaje"
---

Con **Ropa como objetos** activado, cada prenda que lleva un personaje es un objeto real. Los jugadores ven a su personaje entre los paneles del inventario, con las prendas puestas a su lado, y se visten arrastrando.

<Frame>
  ![Ropa como objetos](/images/clothing-as-items.png)
</Frame>

## Actívalo

Abre `/inventory` → **Ajustes** → **General** → marca **Ropa como objetos** → **Aplicar cambios**.

Está **desactivado por defecto**, así que un servidor que se actualiza no nota ningún cambio hasta que lo actives.

<Note>
  La primera vez que un personaje aparece con la opción activada, la ropa guardada para él se convierte en objetos, así que no se pierde nada. Las mochilas y los chalecos no se convierten en objetos y se quedan como están.
</Note>

## Cómo lo usan los jugadores

<CardGroup cols={2}>
  <Card title="Ponerse una prenda" icon="arrow-right-to-bracket">
    Arrastra una chaqueta, un sombrero o unos zapatos del inventario al personaje.
  </Card>
  <Card title="Quitarse una prenda" icon="arrow-right-from-bracket">
    Arrastra su icono desde el lado del personaje de vuelta a la cuadrícula.
  </Card>
  <Card title="Cambiar de conjunto" icon="shirt">
    Suelta un objeto **Outfit** sobre el personaje: te pones de una vez todas las prendas que contiene, y las prendas que llevabas en esos sitios van a ese outfit. Un outfit con solo un sombrero y unas gafas cambia solo esas dos.
  </Card>
  <Card title="Crear un outfit" icon="box-open">
    Suelta una prenda sobre otra para crear un Outfit (ocupa 2 x 2 casillas), y luego arrastra más ropa dentro. Un outfit vacío no se puede poner.
  </Card>
</CardGroup>

La cámara enfoca al personaje real a pie. En un vehículo, delante de una pared, en el agua o cuando el jugador elige la vista compacta (botón abajo a la derecha del personaje), aparece una figura dibujada en su lugar y todo funciona igual. Se recuerda la vista que elige cada jugador.

## Conviene saber

- La ropa tiene peso y se puede intercambiar, robar y perder como cualquier objeto
- Una prenda recuerda el cuerpo para el que se hizo: un personaje femenino no puede ponerse una chaqueta de hombre
- La ropa comprada en una tienda de ropa se convierte en objetos la próxima vez que el jugador abre el inventario o aparece, y la prenda que sustituye va a los bolsillos
- Los uniformes de trabajo que te pones en un vestuario se quedan puestos: solo cambia la prenda que mueves
- Compatible hoy: **skinchanger** con **esx_skin** (ESX). Otros scripts de ropa siguen funcionando como antes mientras la opción esté desactivada
