---
title: "Hacer el puente y buscar las llaves"
icon: "bolt"
description: "Arranca un coche sin sus llaves: primero registra el coche, luego hazle el puente con una barra de progreso o un minijuego"
---

Un jugador que se sienta en el asiento del conductor de un coche del que **no tiene llaves** no puede arrancarlo. Tiene dos caminos: **buscar las llaves** en el coche o **hacerle el puente**.

## Para el jugador

<Steps>
  <Step title="Siéntate en el asiento del conductor">
    El coche tiene que estar parado. Ves **Press [H] to search for keys**.
  </Step>
  <Step title="Busca las llaves">
    Pulsa **H**. Tras unos segundos lees **Keys found** o **Keys not found**. Cada coche se puede registrar una sola vez.
  </Step>
  <Step title="Haz el puente">
    ¿No hay llaves? Ahora ves **Presiona [H] para cablear**. Pulsa **H** y completa la barra de progreso o el minijuego. Si sale bien, el motor arranca.
  </Step>
</Steps>

Puedes parar el puente con **H** o **F**.

<Tip>
  Apunta con un arma al conductor de un coche NPC en marcha, desde hasta 10 m: el conductor baja y huye, y las llaves se quedan en el coche. Al registrar ese coche siempre las encuentras.
</Tip>

Las llaves encontradas en un coche son **temporales**: dejan de funcionar en el próximo reinicio del servidor. Con las [llaves como objetos](/es/vehicles-keys/guides/keys-as-items) activado, pueden volverse un objeto.

### Los minijuegos

| Minijuego | Cómo se juega |
|---|---|
| Barra de progreso (sin minijuego) | Espera a que la barra se llene |
| Cables del contacto | Arrastra con el ratón cada cable suelto al borne de su color. El primer cable equivocado es solo un aviso, el segundo falla |
| Captar la señal | Pulsa **Space** para parar la aguja dentro de la ventana verde, 3 veces. Un fallo y se acabó |
| Prueba de habilidad | Pulsa **E** cuando la línea esté en el azul |

Los coches más difíciles dan menos tiempo y objetivos más pequeños. Tras un intento fallido puede que tengas que esperar antes del siguiente: el aviso dice **Vuelve a intentarlo en 10 s**.

<Note>
  A las motos, las bicicletas y los trenes nunca hace falta hacerles el puente ni registrarlos.
</Note>

## Para el admin

Abre `/vehiclekeys` > **Ajustes**. Lo más rápido es un [preset de robo](/es/vehicles-keys/guides/theft-presets) arriba de la página: rellena todos los campos de abajo con un clic.

### Hacer el puente

| Opción | Qué hace |
|---|---|
| Los jugadores deben hacer el puente a los coches sin llaves | Desactivado: cualquiera puede arrancar cualquier coche |
| Minijuego del puente | Lo que juega el jugador tras pulsar **H**. La barra de progreso es el puente clásico |
| Tiempo para puentear (segundos) | Duración de la barra de progreso |
| Probabilidad de éxito al hacer el puente (%) | Con la barra de progreso, la probabilidad de que funcione al final |
| Dificultad por clase de vehículo | Fácil, Normal o Difícil para cada clase. "Otras clases" se usa para cada clase que no está en la lista |
| Probabilidad de que un intento fallido active la alarma (%) | Solo con un minijuego |
| Segundos antes de que el mismo jugador pueda reintentar con ese coche | Espera tras un minijuego fallido, 0 = sin espera |

Por defecto los deportivos, los deportivos clásicos y los muscle son **Normal**, los súper son **Difícil** y el resto es **Fácil**. La misma dificultad la usan el ataque de relé, el programador de llaves y el emulador de llave (cuando "Igual que el puente" está marcado).

<Info>
  Un intento fallido que activa la alarma: un coche NPC hace sonar su alarma y puede que se avise a la policía. El coche de un jugador solo reacciona si el dueño [instaló una alarma](/es/vehicles-keys/guides/alarms).
</Info>

### Buscar las llaves

| Opción | Qué hace |
|---|---|
| Can search for keys | Muestra el aviso **Press [H] to search for keys** |
| Probabilidad de encontrar las llaves (%) | La probabilidad de que una búsqueda encuentre las llaves |
| Seconds to search for keys | Cuánto dura la búsqueda |
| Driving NPCs flee away when aimed at | Apuntar a un conductor NPC hace que deje el coche con las llaves dentro |

Los coches de los jugadores no se pueden registrar: sus llaves nunca están dentro.

### Tu propio minijuego

Puedes añadir un minijuego de otro script. Copia `vehicles_keys/client/minigames/_EXAMPLE_MINIGAME.lua`, cámbiale el nombre y sigue los comentarios de arriba. El nuevo minijuego aparece en la lista **Minijuego del puente**. El formato del archivo es el mismo que el de los minijuegos de Boosting Creator: un archivo hecho para uno funciona en el otro.

Para desactivar el puente un momento desde otro script (por ejemplo dentro de una tienda de coches), consulta [Toggle hotwiring](/es/vehicles-keys/client/toggle-hotwiring).
