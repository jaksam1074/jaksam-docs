---
title: "Llaves como objetos del inventario"
icon: "key"
description: "Convierte las copias de las llaves en objetos reales con la matrícula escrita, que los jugadores pueden dar, perder o que les pueden robar"
---

Por defecto cada llave de Vehicles Keys es **virtual**: vive en el script, no en el inventario. Con **Las llaves son objetos del inventario** activado, las copias de una llave se vuelven un objeto real con la matrícula escrita. Quien lleva el objeto puede abrir y arrancar ese coche.

## Actívalo

<Steps>
  <Step title="Añade el objeto">
    Añade el objeto `vehicle_key` a tu inventario. Los bloques ya listos están en [Instalación > Items](/es/vehicles-keys/installation#items).
  </Step>
  <Step title="Abre el panel">
    Escribe `/vehiclekeys` y abre **Ajustes**.
  </Step>
  <Step title="Marca la opción">
    Marca **Las llaves son objetos del inventario**. El **Nombre del objeto llave** tiene que ser el mismo nombre que usaste en el inventario (`vehicle_key` por defecto).
  </Step>
  <Step title="Guarda">
    Pulsa **Aplicar los cambios**.
  </Step>
</Steps>

Está **desactivado por defecto**: un servidor que se actualiza no nota ningún cambio hasta que lo actives.

<Warning>
  Funciona con **jaksam_inventory**, **ox_inventory** (también en Qbox) y los **inventarios de QBCore**, porque guardan la matrícula dentro del objeto. Con otro inventario las llaves siguen siendo virtuales y la consola del servidor lo dice.
</Warning>

<Note>
  En los inventarios de **QBCore** pon el objeto como `unique = true`. Si no lo haces, las llaves de coches distintos se apilan.
</Note>

## Opciones

| Opción | Qué hace |
|---|---|
| Las llaves son objetos del inventario | Activa la función |
| Nombre del objeto llave | El nombre del objeto en tu inventario, `vehicle_key` por defecto |
| Las copias dadas a otros jugadores son objetos | Activado por defecto. Una copia dada desde la lista de llaves llega como objeto |
| Las llaves encontradas al registrar un coche son objetos | Desactivado por defecto. Las llaves encontradas con **H** en un coche se vuelven un objeto |

## Qué se vuelve un objeto

| Llave | Objeto o virtual |
|---|---|
| Una copia que el dueño da desde la lista de llaves | **Objeto** (con "Las copias dadas a otros jugadores son objetos" activado) |
| Llaves encontradas al registrar un coche | **Objeto** (con "Las llaves encontradas al registrar un coche son objetos" activado) |
| Una copia hecha por un ladrón con el [programador de llaves](/es/vehicles-keys/guides/key-cloning) | **Objeto**, su descripción dice que es una copia programada |
| Las llaves de un coche que el jugador **tiene en propiedad** | Siempre **virtuales**: están ligadas a la base de datos, nadie las puede robar |
| Llaves dadas por otro script (un garaje, un concesionario, el comando `/car`) | **Virtuales** |
| Llaves de un [vehículo de trabajo](/es/vehicles-keys/guides/job-vehicles) | **Virtuales** |
| Llaves captadas con el [ataque de relé](/es/vehicles-keys/guides/keyless-and-relay) | **Virtuales**, dejan de funcionar tras unos minutos |

<Info>
  El dueño de un coche nunca necesita un objeto para conducirlo. Los objetos son solo para las **copias**.
</Info>

## Qué le pasa a un objeto llave

<CardGroup cols={2}>
  <Card title="Dado a alguien" icon="hand-holding">
    El nuevo portador puede abrir y arrancar el coche. El anterior ya no puede.
  </Card>
  <Card title="Tirado o perdido" icon="arrow-down-to-bracket">
    Quien lo recoge obtiene el acceso. El script revisa los inventarios cada 2 segundos.
  </Card>
  <Card title="Robado" icon="mask">
    Una llave robada funciona para el ladrón, igual que una llave de verdad.
  </Card>
  <Card title="Desechado" icon="trash">
    Tirar la llave desde la lista de llaves también quita el objeto.
  </Card>
</CardGroup>

## Cambiar la cerradura

Si se pierde o te roban un objeto llave, el dueño abre la lista de llaves y pulsa **Cambiar la cerradura y recuperar todas las copias**. Todos los objetos llave de ese coche hechos **antes** de ese momento dejan de funcionar, también los que están en los bolsillos de otros jugadores y las copias hechas por ladrones. La llave del dueño sigue funcionando.

Los objetos viejos se quedan en los inventarios, pero no abren nada. Las copias nuevas dadas después del cambio funcionan con normalidad.

## Copias temporales

Una **Copia temporal** dada desde la lista de llaves también es un objeto. Dice "dejan de funcionar en el próximo reinicio del servidor" y tras un reinicio no abre nada. Una **Copia permanente** funciona tras un reinicio, hasta que el dueño cambia la cerradura.

Las llaves encontradas al registrar un coche son temporales de la misma forma.

## Garajes y concesionarios dan llaves virtuales

Hoy **ningún export da la llave como objeto**. Un garaje, un concesionario o cualquier script que use `giveVehicleKeysToPlayerId` o `refreshPlayerOwnedVehicles` da una llave **virtual**. Es normal para los coches que el jugador tiene en propiedad, porque los coches propios siempre tienen llaves virtuales.

## Conviene saber

- Si el jugador que recibe una copia no puede llevar el objeto (inventario lleno), la copia llega como llave virtual
- Un jugador que lleva un objeto llave de un coche que es suyo no nota ninguna diferencia: se usa su propia llave
- Con la opción desactivada, todo funciona como antes: las copias son virtuales y las copias permanentes se guardan en la base de datos
