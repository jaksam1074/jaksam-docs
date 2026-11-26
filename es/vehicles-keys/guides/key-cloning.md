---
title: "Copia de llaves"
icon: "clone"
description: "Los ladrones copian la llave de un coche en una llave virgen con un programador de llaves, y los dueños dejan inútiles las copias con Cambiar la cerradura"
---

Con la **copia de llaves**, un ladrón sentado en un coche conecta un **programador de llaves** bajo el salpicadero y escribe el código del coche en una **llave virgen**. La copia funciona como una llave de verdad, también días después, **hasta que el dueño cambia la cerradura**.

Está **desactivada por defecto**.

## Para el ladrón

<Steps>
  <Step title="Consigue las herramientas">
    Necesitas un **Key programmer** (`key_programmer`) y una **Blank car key** (`blank_key`).
  </Step>
  <Step title="Siéntate en el asiento del conductor">
    El coche tiene que estar parado.
  </Step>
  <Step title="Usa el programador">
    Usa el programador de llaves desde tu inventario. Se abre el minijuego.
  </Step>
  <Step title="Juega los 3 pasos">
    1. **CONECTAR**: **W A S D** se mueven bajo el salpicadero para encontrar el puerto. La luz parpadea más rápido cuando estás cerca. Mantén **E** para conectar
    2. **LEER**: **A** y **D** sintonizan hasta que la onda esté limpia. Mantén **E** para leer
    3. **ESCRIBIR**: el código que tienes que escribir está en la pantalla. **W** y **S** eligen cada carácter, **E** lo graba en el chip, un carácter cada vez
  </Step>
  <Step title="Llévate la copia">
    Lees "Llave copiada: ahora tienes una copia de ...". La llave virgen se gasta.
  </Step>
</Steps>

Cuánto tiempo funciona la copia:

| Coche | La copia funciona |
|---|---|
| Un coche de un jugador | También tras un reinicio, hasta que el dueño usa **Cambiar la cerradura** |
| Un coche sin dueño | Hasta el próximo reinicio del servidor |

Con las [llaves como objetos](/es/vehicles-keys/guides/keys-as-items) activado, la copia es un objeto llave y su descripción dice que es una copia programada.

### Cuando falla

- Un carácter equivocado solo cuesta tiempo ("Carácter equivocado, grábalo otra vez"). En los coches **difíciles** un carácter equivocado, o perder la señal del coche mientras lees, hace fallar la copia
- Si se acaba el tiempo, la copia siempre falla
- **La llave virgen no se pierde** cuando una copia falla
- Tras un intento fallido el ordenador del coche bloquea a todos durante un rato: "el ordenador del coche te bloqueó durante 60 s"
- Un intento fallido puede hacer saltar la alarma
- Tras unos cuantos intentos fallidos en el mismo coche (3 por defecto) el minijuego se convierte en una barra de progreso

### Cuando se niega

| Mensaje | Por qué |
|---|---|
| Siéntate en el asiento del conductor para copiar su llave | Úsalo desde el asiento del conductor |
| Para el coche primero | El coche se está moviendo |
| La llave de este tipo de coche no se puede copiar | El admin no marcó esta clase de vehículo |
| Los vehículos de trabajo no se pueden copiar | Las llaves de los [vehículos de trabajo](/es/vehicles-keys/guides/job-vehicles) nunca se pueden copiar |
| Aquí no se pueden copiar llaves de coches de jugadores | El servidor solo permite coches sin dueño |
| Aquí solo se pueden copiar llaves de coches de jugadores | El servidor solo permite coches de jugadores |
| Ya tienes la llave de este coche | Es tu coche |
| Necesitas una llave virgen para escribir la copia | No tienes `blank_key` en tu inventario |
| No hay suficiente policía en la ciudad | El servidor necesita más policías conectados |

## Para el dueño

Si tu coche tiene una [alarma](/es/vehicles-keys/guides/alarms) del nivel que eligió el admin (nivel 2 o más por defecto), recibes un aviso mientras alguien programa una copia:

- Un mensaje: "Tu alarma pilló a alguien programando una llave de ... Cambia la cerradura para que todas las copias dejen de servir"
- Una marca en el mapa donde está el coche
- En tu lista de llaves, la llave dice **copied?** y muestra el día y la hora del aviso

<Steps>
  <Step title="Abre la lista de llaves">
    Pulsa **,** y haz clic en la llave de tu coche.
  </Step>
  <Step title="Cambia la cerradura">
    Haz clic en **Cambiar la cerradura y recuperar todas las copias** y luego en **Cambiar la cerradura**.
  </Step>
</Steps>

Todas las copias dejan de funcionar, el aviso desaparece y tu propia llave sigue funcionando. Consulta [Mando y lista de llaves](/es/vehicles-keys/guides/remote-and-keys-list#cambiar-la-cerradura).

## Para el admin

Abre `/vehiclekeys` > **Ajustes** > **Copia de llaves** y marca **Los ladrones pueden copiar la llave de un coche en una llave virgen con un programador de llaves**. Añade los objetos `key_programmer` y `blank_key` a tu inventario, consulta [Instalación > Items](/es/vehicles-keys/installation#items).

### Configuraciones listas

| Configuración | Qué hace |
|---|---|
| **Fácil** | Todos los coches de calle, sin alarma en un intento fallido, 15 s de bloqueo |
| **Equilibrado** | Deportivos y súper de todos, 25% de probabilidad de alarma, 60 s de bloqueo. Son los valores por defecto |
| **Raro y arriesgado** | Solo súper de jugadores, el programador también se gasta, 2 policías conectados necesarios, 60% de probabilidad de alarma |

Una configuración rellena todos los campos de abajo, y aún puedes cambiar cualquiera de ellos. La etiqueta **Now:** dice con cuál coinciden tus campos.

### Opciones

| Opción | Qué hace |
|---|---|
| Nombre del objeto programador | `key_programmer` por defecto |
| Nombre del objeto llave virgen | `blank_key` por defecto |
| Qué coches | Coches de jugadores y coches sin dueño, solo coches de jugadores, o solo coches sin dueño |
| Cómo se juega | El minijuego del programador de llaves, o solo una barra de progreso |
| Intentos fallidos antes de pasar a la barra | 3 por defecto |
| Segundos de la barra | 10 por defecto |
| Probabilidad de que un intento fallido haga saltar la alarma (%) | 25% por defecto |
| Segundos que un intento fallido bloquea ese coche | 60 s por defecto |
| Policías conectados necesarios | 0 por defecto (0 = ninguno) |
| Se avisa al dueño | Nunca, o desde el nivel de alarma 2, 3 o 4. Nivel 2 por defecto |
| El programador se gasta junto con la llave virgen | Desactivado por defecto. La llave virgen siempre se gasta |
| Clases de vehículos cuyas llaves se pueden copiar | Deportivos y Súper por defecto. Atajos: **Igual que el acceso sin llave**, **Super only**, **Deportivos + Súper**, **Todos los coches** |
