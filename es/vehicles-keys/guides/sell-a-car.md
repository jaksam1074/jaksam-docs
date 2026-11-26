---
title: "Vender un coche con el contrato"
icon: "file-signature"
description: "Vende o regala tu coche a otro jugador con el contrato de venta del vehículo: el dinero, el coche y sus llaves cambian de manos"
---

Con el objeto **contrato de venta del vehículo** un jugador vende uno de sus coches a otro jugador. Cuando el comprador firma, el dinero se mueve, el coche pasa a ser del comprador en la base de datos y las llaves cambian de manos.

## Para el vendedor

<Steps>
  <Step title="Ve a tu coche">
    Ponte a menos de 15 m del coche que quieres vender. Tiene que ser un coche tuyo.
  </Step>
  <Step title="Usa el contrato">
    Usa el **Vehicle transfer contract** (`vehicle_transfer_contract`) de tu inventario. Se abre el **Contrato de venta del vehículo** con el coche y su matrícula.
  </Step>
  <Step title="Escribe el precio">
    Un número entero de dólares. **0** regala el coche.
  </Step>
  <Step title="Elige al comprador">
    Se te propone el jugador más cercano (a menos de 8 m). También puedes escribir su **ID del jugador**, o pulsar **Haz clic en el comprador en pantalla** y hacer clic sobre él.
  </Step>
  <Step title="Envíalo">
    Pulsa **Firmar y enviar**. Lees "Enviado: recibirás un mensaje si el comprador firma".
  </Step>
</Steps>

El objeto contrato solo se gasta cuando el comprador firma.

## Para el comprador

El contrato se abre en tu pantalla con el coche, la matrícula, el vendedor y el precio.

- **Firmar y pagar** compra el coche. El dinero se saca de tu cuenta del banco y el coche y sus llaves pasan a ser tuyos
- **Rechazar** cancela la venta

<Warning>
  Las copias de las llaves que el antiguo dueño dio a otros jugadores siguen funcionando después de la venta. Como nuevo dueño, abre la lista de llaves y usa **Cambiar la cerradura** para dejarlas inútiles. Consulta [Mando y lista de llaves](/es/vehicles-keys/guides/remote-and-keys-list#cambiar-la-cerradura).
</Warning>

## Cuando la venta falla

| Mensaje | Por qué |
|---|---|
| No hay vehículo cerca | El vendedor no está cerca de un coche del que tiene llaves |
| Este comprador ya tiene una venta por firmar | Espera a que el comprador firme o rechace el otro contrato |
| Venta cancelada: no hay suficiente dinero en Bank | El comprador no puede pagar |
| Venta cancelada: necesitas un contrato de venta de vehículo | El vendedor ya no tiene el objeto contrato |
| El vendedor salió del servidor: venta cancelada | El vendedor se desconectó antes de que el comprador firmara |

## Para el admin

| Dónde | Opción | Qué hace |
|---|---|---|
| `/vehiclekeys` > Ajustes | Vehicle transfer contract > Item name | `vehicle_transfer_contract` por defecto |
| `/vehiclekeys` > Ajustes | Discord webhooks > Ventas de vehículos (contrato de venta) | Un registro de cada venta en Discord |
| `vehicles_keys/integrations/sv_integrations.lua` | `VEHICLE_TRANSFER_ACCOUNT` | La cuenta por la que se mueve el dinero, `"bank"` por defecto |

El objeto está en [Instalación > Items](/es/vehicles-keys/installation#items).
