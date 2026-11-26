---
title: "Preguntas frecuentes"
description: "Preguntas frecuentes específicas de Vehicles Keys."
icon: "circle-question"
---

Esta página tiene preguntas frecuentes relacionadas **únicamente con este script**. Asegúrate de revisar también las [preguntas frecuentes comunes](/es/jaksams-scripts/common-faq) para otros problemas.

## Llaves y copias

<AccordionGroup>
  <Accordion title="¿Una llave copiada sigue funcionando después de Cambiar la cerradura?">
    No. **Cambiar la cerradura** deja inútil cada copia de ese coche: las copias que dio el dueño (temporales y permanentes), los objetos llave y las copias que un ladrón hizo con el programador de llaves. La llave del dueño sigue funcionando.

    Las llaves captadas con un relé no son copias: dejan de funcionar solas tras los minutos puestos en **Ataque de relé** (10 por defecto).
  </Accordion>

  <Accordion title="¿Qué llaves siguen funcionando tras un reinicio del servidor?">
    | Llave | Tras un reinicio |
    |---|---|
    | Las llaves de un coche que es tuyo | Funcionan |
    | Copia permanente | Funciona, hasta que el dueño cambia la cerradura |
    | Copia temporal | Deja de funcionar |
    | Llaves encontradas en un coche | Dejan de funcionar |
    | Llaves captadas con un relé | Dejan de funcionar (además caducan tras unos minutos) |
    | Copia hecha con el programador de llaves del coche de un jugador | Funciona, hasta que el dueño cambia la cerradura |
    | Copia hecha con el programador de llaves de un coche sin dueño | Deja de funcionar |
  </Accordion>

  <Accordion title="¿Un jugador puede robar la llave de un coche que tiene dueño?">
    La llave del dueño no: las llaves de los coches propios siempre son virtuales, también con **Las llaves son objetos del inventario** activado. Lo que se puede robar es una **copia** (un objeto llave), o un ladrón puede hacer una copia nueva con el [programador de llaves](/es/vehicles-keys/guides/key-cloning). En los dos casos el dueño lo arregla con **Cambiar la cerradura**.
  </Accordion>

  <Accordion title="Vendí mi coche con el contrato. ¿Las copias que di siguen funcionando?">
    Sí, hasta que el nuevo dueño usa **Cambiar la cerradura** en su lista de llaves. Dile a tus compradores que lo hagan.
  </Accordion>

  <Accordion title="Las llaves son objetos del inventario está activado, pero las llaves siguen siendo virtuales">
    - Tu inventario tiene que guardar datos dentro del objeto: **jaksam_inventory**, **ox_inventory** o un **inventario de QBCore**. Con otro inventario la consola del servidor muestra "Keys as items is on, but this inventory keeps no metadata per item"
    - El objeto (`vehicle_key` por defecto) tiene que existir en tu inventario con el mismo nombre escrito en **Nombre del objeto llave**
    - Solo las **copias** se vuelven objetos. Las llaves de un coche que es tuyo siguen siendo virtuales
    - Las llaves de garajes, concesionarios y otros scripts son virtuales: hoy ningún export da la llave como objeto

    Consulta [Llaves como objetos del inventario](/es/vehicles-keys/guides/keys-as-items).
  </Accordion>

  <Accordion title="En QBCore todos mis objetos llave se apilan">
    Pon el objeto como `unique = true` en `qb-core/shared/items.lua`. La línea ya lista está en [Instalación > Items](/es/vehicles-keys/installation#items).
  </Accordion>
</AccordionGroup>

## Robos

<AccordionGroup>
  <Accordion title="¿Por qué el relé no capta mi coche?">
    El ataque de relé solo funciona con coches **keyless**. Revisa todo esto:

    - El **Acceso sin llave** está activado y la clase del coche está marcada en **Clases de vehículos con acceso sin llave**
    - El ladrón encendió el dispositivo y sigue escuchando (60 s por defecto). La tarjeta muestra "Coches keyless al alcance"
    - El ladrón está dentro del alcance (25 m por defecto) **tanto** del dueño como del coche cuando el dueño lo cierra o lo abre
    - El dueño no lleva un **bloqueador de señal**
    - **También se pueden captar los coches de los jugadores** está activado, si es el coche de un jugador
    - Hay suficientes policías conectados, si pusiste **Policías conectados necesarios**
  </Accordion>

  <Accordion title="El emulador de llave abrió el coche, pero no arranca">
    Es normal: el emulador solo abre las puertas. Al coche el ladrón todavía tiene que [hacerle el puente](/es/vehicles-keys/guides/hotwire-and-search).
  </Accordion>

  <Accordion title="¿Cómo sabe un dueño que un ladrón copió la llave?">
    Solo si el coche tiene una alarma del nivel elegido en **Copia de llaves > Se avisa al dueño** (nivel 2 o más por defecto). El dueño recibe un mensaje y una marca en el mapa, y la llave en su lista de llaves dice **copied?** hasta que cambia la cerradura.
  </Accordion>

  <Accordion title="Los jugadores no pueden romper las ventanillas de los coches de jugadores">
    Es lo que pasa por defecto. Activa **Los jugadores pueden romper las ventanillas de los coches de jugadores** en Ajustes, o elige el [preset de robo](/es/vehicles-keys/guides/theft-presets) **Serious RP** o **Hardcore**.
  </Accordion>

  <Accordion title="Los coches de otro script están cerrados y los jugadores no pueden entrar">
    **Bloquear los coches NPC aparcados** también puede cerrar coches creados por otros scripts. Desactívalo, o da las llaves de esos coches desde ese script con [Give keys to player ID](/es/vehicles-keys/server/give-keys-to-player-id).
  </Accordion>
</AccordionGroup>

## Garajes y concesionarios

<AccordionGroup>
  <Accordion title="Un jugador tiene que hacerle el puente al coche que acaba de comprar">
    Consulta [Arreglar el puenteo de un coche comprado](/es/vehicles-keys/fix-hotwiring-bought-car) y [Garajes y concesionarios](/es/vehicles-keys/integrations/garages-and-dealerships).
  </Accordion>

  <Accordion title="Mi propio coche aparece como Temporal en la lista de llaves y no puedo dar copias">
    Un garaje o una tienda envió el viejo evento `vehiclekeys:client:SetOwner`, y convirtió la llave de tu coche en una temporal. Tras un reinicio vuelve a ser **Tuya**. Para arreglarlo del todo, sustituye ese evento en el garaje: las instrucciones para qb-garages, qbx_garages y qb-vehicleshop están en [Garajes y concesionarios](/es/vehicles-keys/integrations/garages-and-dealerships).
  </Accordion>

  <Accordion title="Aviso de hitches / Rendimiento">
    La actualización automática de los coches propios la controla `CONTINUOUSLY_REFRESH_PLAYERS_OWNED_VEHICLES` en `vehicles_keys/integrations/sv_integrations.lua`. Si tu servidor muestra hitches, comprueba que `USE_OLD_REFRESH_METHOD` esté en `false`: el método antiguo es más lento.

    Si desactivas la actualización automática, tendrás que usar los exports de la documentación para actualizar los vehículos propios de un jugador (por ejemplo, después de que compre un vehículo nuevo en una tienda). Consulta [Garajes y concesionarios](/es/vehicles-keys/integrations/garages-and-dealerships).

    <Note>
      La integración con otros scripts externos depende completamente de ti.
    </Note>
  </Accordion>

  <Accordion title="No puedo entrar al vehículo">
    Si no puedes entrar a un vehículo después de destruir su ventana, significa que todavía tienes el script `qb-vehicleskeys` iniciado.

    Elimínalo para solucionar el problema.
  </Accordion>
</AccordionGroup>
