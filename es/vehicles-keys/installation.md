---
title: "Instalación"
description: "Instala Vehicles Keys en tu servidor de FiveM con ESX o QBCore, incluyendo la configuración opcional de items predeterminados."
icon: "download"
---

La instalación del script es extremadamente sencilla.

## Requisitos

- **ESX** o **QBCore**
- El [script de lockpicking](https://github.com/baguscodestudio/lockpick) de [baguscodestudio](https://github.com/baguscodestudio/lockpick)

<Danger>
  **NO** uses FileZilla para subir los archivos, de lo contrario el script **NO** funcionará.

  Usa [WinSCP](https://winscp.net/eng/download.php) en su lugar.
</Danger>

<Tabs>
  <Tab title="ESX">
    <Steps>
      <Step title="Descargar y extraer">
        Descarga el script y extráelo en tus resources.
      </Step>
      <Step title="Añadir al inicio automático">
        Añade el script a tu inicio automático (ejemplo: `server.cfg`).
      </Step>
      <Step title="Configuración de la base de datos">
        El script configurará la base de datos **automáticamente**. En caso de que no lo haga, puedes ejecutar manualmente los archivos de la carpeta `vehicles_keys/sql/`.
      </Step>
      <Step title="Script de lockpicking">
        Descarga e inicia el [script de lockpicking](https://github.com/baguscodestudio/lockpick) _(créditos a [baguscodestudio](https://github.com/baguscodestudio/lockpick))_.
      </Step>
    </Steps>
  </Tab>
  <Tab title="QBCore">
    <Steps>
      <Step title="Descargar y extraer">
        Descarga el script y extráelo en tus resources.
      </Step>
      <Step title="Añadir al inicio automático">
        Añade el script a tu inicio automático (ejemplo: `server.cfg`).
      </Step>
      <Step title="Configuración de la base de datos">
        El script configurará la base de datos **automáticamente**. En caso de que no lo haga, puedes ejecutar manualmente los archivos de la carpeta `vehicles_keys/sql/`.
      </Step>
      <Step title="Script de lockpicking">
        Descarga e inicia el [script de lockpicking](https://github.com/baguscodestudio/lockpick) _(créditos a [baguscodestudio](https://github.com/baguscodestudio/lockpick))_.
      </Step>
    </Steps>
  </Tab>
</Tabs>

## Items

Los items solo hacen falta para las funciones que los usan. El relay, el bloqueador de señal, el key emulator, el key programmer y la llave virgen son de funciones **desactivadas por defecto** (Settings > Relay attack, Key emulator, Key cloning).

| Item | Para qué sirve |
|---|---|
| `vehicle_alarm_1` | Alarma para tu propio coche: solo sirena |
| `vehicle_alarm_2` | Sirena, y el dueño recibe un aviso cuando le roban el coche |
| `vehicle_alarm_3` | Como el nivel 2, y el dueño ve el coche en el mapa durante un rato |
| `vehicle_alarm_4` | Como el nivel 3, y además se avisa a la policía |
| `vehicle_transfer_contract` | Necesario para vender un coche a otro jugador |
| `vehicle_key` | La llave de un coche, solo con **Settings > Keys are inventory items** activado |
| `key_relay` | Dispositivo del ladrón: capta la señal de la llave cuando un dueño cierra o abre su coche keyless cerca |
| `signal_blocker` | Protección del dueño: quien lo lleva encima no puede ser captado por un relay |
| `key_emulator` | Dispositivo del ladrón: abre un coche cerrado sin romper el cristal |
| `key_programmer` | Herramienta del ladrón: copia la llave del coche en el que está sentado en una llave virgen |
| `blank_key` | El key programmer la gasta al escribir una copia |

<Tabs>
  <Tab title="jaksam inventory">
    Añade estas entradas a `jaksam_inventory_data/items.lua`, dentro de la tabla después de `return { }`, y reinicia el inventario:

    ```lua
    ['vehicle_alarm_1'] = {
        label = 'Vehicle alarm level 1',
        weight = 0.5,
        stackable = true,
        close = true,
        description = 'Install it on your car: a siren goes off when someone breaks in',
    },
    ['vehicle_alarm_2'] = {
        label = 'Vehicle alarm level 2',
        weight = 0.5,
        stackable = true,
        close = true,
        description = 'Install it on your car: a siren, and you get a warning when it is stolen',
    },
    ['vehicle_alarm_3'] = {
        label = 'Vehicle alarm level 3',
        weight = 0.5,
        stackable = true,
        close = true,
        description = 'Install it on your car: a siren, a warning and your car shown on the map',
    },
    ['vehicle_alarm_4'] = {
        label = 'Vehicle alarm level 4',
        weight = 0.5,
        stackable = true,
        close = true,
        description = 'Install it on your car: a siren, a warning, your car on the map and the police called',
    },
    ['vehicle_transfer_contract'] = {
        label = 'Vehicle transfer contract',
        weight = 0.01,
        stackable = true,
        close = true,
        description = 'Use it to sell one of your cars to another player',
    },
    ['vehicle_key'] = {
        label = 'Car key',
        weight = 0.05,
        stackable = false,
        close = true,
        description = 'Opens and starts the car with this plate',
    },
    ['key_relay'] = {
        label = 'Relay device',
        weight = 0.2,
        stackable = true,
        close = true,
        description = 'Turn it on near a car owner: it catches their key signal when they lock or unlock',
    },
    ['signal_blocker'] = {
        label = 'Signal blocker',
        weight = 0.2,
        stackable = true,
        close = true,
        description = 'Keep it with you and thieves cannot catch your key signal',
    },
    ['key_emulator'] = {
        label = 'Key emulator',
        weight = 0.3,
        stackable = true,
        close = true,
        description = 'Use it next to a locked car to open it without breaking a window',
    },
    ['key_programmer'] = {
        label = 'Key programmer',
        weight = 0.5,
        stackable = true,
        close = true,
        description = 'Use it inside a car to copy its key onto a blank key',
    },
    ['blank_key'] = {
        label = 'Blank car key',
        weight = 0.05,
        stackable = true,
        close = true,
        description = 'An empty car key, ready to be written with a key programmer',
    },
    ```

    Copia las imágenes de `vehicles_keys/images/` a `jaksam_inventory_data/_images/`.
  </Tab>
  <Tab title="ox_inventory">
    Añade esto a `ox_inventory/data/items.lua`. **Qbox** usa ox_inventory, así que esta pestaña vale también para Qbox:

    ```lua
    ['vehicle_alarm_1'] = {
        label = 'Vehicle alarm level 1',
        weight = 500,
        stack = true,
        close = true,
        description = 'Install it on your car: a siren goes off when someone breaks in',
    },
    ['vehicle_alarm_2'] = {
        label = 'Vehicle alarm level 2',
        weight = 500,
        stack = true,
        close = true,
        description = 'Install it on your car: a siren, and you get a warning when it is stolen',
    },
    ['vehicle_alarm_3'] = {
        label = 'Vehicle alarm level 3',
        weight = 500,
        stack = true,
        close = true,
        description = 'Install it on your car: a siren, a warning and your car shown on the map',
    },
    ['vehicle_alarm_4'] = {
        label = 'Vehicle alarm level 4',
        weight = 500,
        stack = true,
        close = true,
        description = 'Install it on your car: a siren, a warning, your car on the map and the police called',
    },
    ['vehicle_transfer_contract'] = {
        label = 'Vehicle transfer contract',
        weight = 10,
        stack = true,
        close = true,
        description = 'Use it to sell one of your cars to another player',
    },
    ['vehicle_key'] = {
        label = 'Car key',
        weight = 50,
        stack = false,
        close = true,
        description = 'Opens and starts the car with this plate',
    },
    ['key_relay'] = {
        label = 'Relay device',
        weight = 200,
        stack = true,
        close = true,
        description = 'Turn it on near a car owner: it catches their key signal when they lock or unlock',
    },
    ['signal_blocker'] = {
        label = 'Signal blocker',
        weight = 200,
        stack = true,
        close = true,
        description = 'Keep it with you and thieves cannot catch your key signal',
    },
    ['key_emulator'] = {
        label = 'Key emulator',
        weight = 300,
        stack = true,
        close = true,
        description = 'Use it next to a locked car to open it without breaking a window',
    },
    ['key_programmer'] = {
        label = 'Key programmer',
        weight = 500,
        stack = true,
        close = true,
        description = 'Use it inside a car to copy its key onto a blank key',
    },
    ['blank_key'] = {
        label = 'Blank car key',
        weight = 50,
        stack = true,
        close = true,
        description = 'An empty car key, ready to be written with a key programmer',
    },
    ```

    Copia las imágenes de `vehicles_keys/images/` a `ox_inventory/web/images/`.
  </Tab>
  <Tab title="ESX">
    Ejecuta `vehicles_keys/sql/items_limit.sql` **o** `vehicles_keys/sql/items_weight.sql` en tu base de datos, según si tu servidor usa límite o peso.

    <Info>
      La última versión de ESX usa **peso**.
    </Info>
  </Tab>
  <Tab title="QBCore">
    Añade esto al final de la tabla en `qb-core/shared/items.lua`:

    ```lua
    ['vehicle_alarm_1'] = {['name'] = 'vehicle_alarm_1', ['label'] = 'Vehicle alarm level 1', ['weight'] = 500, ['type'] = 'item', ['image'] = 'vehicle_alarm_1.png', ['unique'] = false, ['useable'] = true, ['shouldClose'] = true, ['combinable'] = nil, ['description'] = 'Install it on your car: a siren goes off when someone breaks in'},
    ['vehicle_alarm_2'] = {['name'] = 'vehicle_alarm_2', ['label'] = 'Vehicle alarm level 2', ['weight'] = 500, ['type'] = 'item', ['image'] = 'vehicle_alarm_2.png', ['unique'] = false, ['useable'] = true, ['shouldClose'] = true, ['combinable'] = nil, ['description'] = 'Install it on your car: a siren, and you get a warning when it is stolen'},
    ['vehicle_alarm_3'] = {['name'] = 'vehicle_alarm_3', ['label'] = 'Vehicle alarm level 3', ['weight'] = 500, ['type'] = 'item', ['image'] = 'vehicle_alarm_3.png', ['unique'] = false, ['useable'] = true, ['shouldClose'] = true, ['combinable'] = nil, ['description'] = 'Install it on your car: a siren, a warning and your car shown on the map'},
    ['vehicle_alarm_4'] = {['name'] = 'vehicle_alarm_4', ['label'] = 'Vehicle alarm level 4', ['weight'] = 500, ['type'] = 'item', ['image'] = 'vehicle_alarm_4.png', ['unique'] = false, ['useable'] = true, ['shouldClose'] = true, ['combinable'] = nil, ['description'] = 'Install it on your car: a siren, a warning, your car on the map and the police called'},
    ['vehicle_transfer_contract'] = {['name'] = 'vehicle_transfer_contract', ['label'] = 'Vehicle transfer contract', ['weight'] = 10, ['type'] = 'item', ['image'] = 'vehicle_transfer_contract.png', ['unique'] = false, ['useable'] = true, ['shouldClose'] = true, ['combinable'] = nil, ['description'] = 'Use it to sell one of your cars to another player'},
    ['vehicle_key'] = {['name'] = 'vehicle_key', ['label'] = 'Car key', ['weight'] = 50, ['type'] = 'item', ['image'] = 'vehicle_key.png', ['unique'] = true, ['useable'] = true, ['shouldClose'] = true, ['combinable'] = nil, ['description'] = 'Opens and starts the car with this plate'},
    ['key_relay'] = {['name'] = 'key_relay', ['label'] = 'Relay device', ['weight'] = 200, ['type'] = 'item', ['image'] = 'key_relay.png', ['unique'] = false, ['useable'] = true, ['shouldClose'] = true, ['combinable'] = nil, ['description'] = 'Turn it on near a car owner: it catches their key signal when they lock or unlock'},
    ['signal_blocker'] = {['name'] = 'signal_blocker', ['label'] = 'Signal blocker', ['weight'] = 200, ['type'] = 'item', ['image'] = 'signal_blocker.png', ['unique'] = false, ['useable'] = true, ['shouldClose'] = true, ['combinable'] = nil, ['description'] = 'Keep it with you and thieves cannot catch your key signal'},
    ['key_emulator'] = {['name'] = 'key_emulator', ['label'] = 'Key emulator', ['weight'] = 300, ['type'] = 'item', ['image'] = 'key_emulator.png', ['unique'] = false, ['useable'] = true, ['shouldClose'] = true, ['combinable'] = nil, ['description'] = 'Use it next to a locked car to open it without breaking a window'},
    ['key_programmer'] = {['name'] = 'key_programmer', ['label'] = 'Key programmer', ['weight'] = 500, ['type'] = 'item', ['image'] = 'key_programmer.png', ['unique'] = false, ['useable'] = true, ['shouldClose'] = true, ['combinable'] = nil, ['description'] = 'Use it inside a car to copy its key onto a blank key'},
    ['blank_key'] = {['name'] = 'blank_key', ['label'] = 'Blank car key', ['weight'] = 50, ['type'] = 'item', ['image'] = 'blank_key.png', ['unique'] = false, ['useable'] = true, ['shouldClose'] = true, ['combinable'] = nil, ['description'] = 'An empty car key, ready to be written with a key programmer'},
    ```

    Copia las imágenes de `vehicles_keys/images/` a `qb-inventory/html/images/` (o a la carpeta de imágenes de tu inventario).
  </Tab>
</Tabs>

¡Ya está todo listo! Disfruta del script 😁

## Verificación

<Info>
  [TODO: INFORMATION NEEDED] Todavía no hay documentada ninguna comprobación en el juego para verificar una instalación exitosa de Vehicles Keys.
</Info>

## Paso opcional

Una vez que la base de datos esté configurada correctamente, puedes eliminar los archivos de la carpeta `vehicles_keys/sql/`, para que el script no intente configurar la base de datos cada vez que se inicie.
