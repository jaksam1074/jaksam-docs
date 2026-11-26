---
title: "Vehículos de trabajo"
icon: "briefcase"
description: "Reserva una matrícula o un modelo de vehículo a algunos trabajos: reciben las llaves al subir, y a los demás se les puede sacar"
---

Un **vehículo de trabajo** es un coche reservado a uno o más trabajos. Un jugador con uno de esos trabajos recibe sus llaves en cuanto sube. También puedes dejar fuera a todos los demás.

## Añadir un vehículo de trabajo

<Steps>
  <Step title="Abre la pestaña">
    Escribe `/vehiclekeys` y abre **Job Vehicles**.
  </Step>
  <Step title="Créalo">
    Pulsa **Nuevo vehículo de trabajo** y elige el **Tipo**:
    - **Matricula**: un solo coche, el que tiene esa matrícula
    - **Modelo vehículo**: todos los coches de ese modelo, por ejemplo `police`
  </Step>
  <Step title="Elige los trabajos">
    Pulsa **Elige trabajos** y marca los trabajos, y los grados si solo algunos grados deben conducirlo. Puedes buscar un trabajo por su nombre o por su etiqueta.
  </Step>
  <Step title="Saca a los demás (opcional)">
    Marca **Sacar a los jugadores sin el trabajo** para dejar fuera a todos los demás. Marca también **Solo del asiento del conductor (los pasajeros pueden quedarse)** si otros pueden ir como pasajeros.
  </Step>
  <Step title="Guarda">
    Pulsa **Crear**.
  </Step>
</Steps>

Haz clic en un vehículo de trabajo de la lista para cambiarlo. **Eliminar** pregunta antes: después, nadie recibe ya las llaves de ese vehículo por él.

## Lo que ven los jugadores

| Jugador | Qué pasa |
|---|---|
| Tiene uno de los trabajos | Sube y conduce, las llaves llegan solas |
| Sin el trabajo, sacar activado | "Usted no puede entrar en este vehículo" y se le saca |
| Sin el trabajo, sacar activado, solo del asiento del conductor | Puede sentarse como pasajero. En el asiento del conductor lee "Usted no puede conducir este vehículo" |
| Sin el trabajo, sacar desactivado | Se trata como cualquier coche sin llaves: tiene que [hacerle el puente](/es/vehicles-keys/guides/hotwire-and-search) |

Las llaves que da un vehículo de trabajo son temporales: no se mantienen tras un reinicio, el jugador las vuelve a recibir la próxima vez que sube.

## Conviene saber

- Una matrícula o un modelo solo se puede añadir una vez. Un duplicado muestra "Esta matrícula o modelo ya es un vehículo de trabajo"
- Las llaves de los vehículos de trabajo nunca se pueden copiar con el [programador de llaves](/es/vehicles-keys/guides/key-cloning)
- Los vehículos de trabajo necesitan el resource `baseevents` que viene con todos los servidores de FiveM. Asegúrate de que esté iniciado
- Los garajes de [Jobs Creator](https://fivem.jaksam-scripts.com/) ya dan las llaves de los vehículos que generan, no hay nada que configurar
