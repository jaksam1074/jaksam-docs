---
title: "Installation"
description: "Install Vehicles Keys on your FiveM server with ESX or QBCore, including optional default items setup."
icon: "download"
---

The installation of the script is extremely easy.

## Requirements

- **ESX** or **QBCore**
- The [lockpicking script](https://github.com/baguscodestudio/lockpick) by [baguscodestudio](https://github.com/baguscodestudio/lockpick)

<Danger>
  Do **NOT** use FileZilla to upload the files, otherwise the script will **NOT** work.

  Use [WinSCP](https://winscp.net/eng/download.php) instead.
</Danger>

<Tabs>
  <Tab title="ESX">
    <Steps>
      <Step title="Download and extract">
        Download the script and extract it in your resources.
      </Step>
      <Step title="Add to auto start">
        Add the script in your auto start (example: `server.cfg`).
      </Step>
      <Step title="Database setup">
        The script will **automatically** set up the database. In case it doesn't, you can manually run the files in the `vehicles_keys/sql/` folder.
      </Step>
      <Step title="Lockpicking script">
        Download and start the [lockpicking script](https://github.com/baguscodestudio/lockpick) _(credits to [baguscodestudio](https://github.com/baguscodestudio/lockpick))_.
      </Step>
    </Steps>
  </Tab>
  <Tab title="QBCore">
    <Steps>
      <Step title="Download and extract">
        Download the script and extract it in your resources.
      </Step>
      <Step title="Add to auto start">
        Add the script in your auto start (example: `server.cfg`).
      </Step>
      <Step title="Database setup">
        The script will **automatically** set up the database. In case it doesn't, you can manually run the files in the `vehicles_keys/sql/` folder.
      </Step>
      <Step title="Lockpicking script">
        Download and start the [lockpicking script](https://github.com/baguscodestudio/lockpick) _(credits to [baguscodestudio](https://github.com/baguscodestudio/lockpick))_.
      </Step>
    </Steps>
  </Tab>
</Tabs>

## Items

The items are only needed for the features that use them. The relay device, signal blocker, key emulator, key programmer and blank key are for features that are **off by default** (Settings > Relay attack, Key emulator, Key cloning).

| Item | What it is for |
|---|---|
| `vehicle_alarm_1` | Alarm for your own car: siren only |
| `vehicle_alarm_2` | Siren, and the owner is warned when the car is stolen |
| `vehicle_alarm_3` | Like level 2, and the owner sees the car on the map for a while |
| `vehicle_alarm_4` | Like level 3, and the police are alerted too |
| `vehicle_transfer_contract` | Needed to sell a car to another player |
| `vehicle_key` | The key of one car, only with **Settings > Keys are inventory items** on |
| `key_relay` | Thief device: catches the key signal when an owner locks or unlocks a keyless car nearby |
| `signal_blocker` | Owner protection: whoever carries it cannot be caught by a relay device |
| `key_emulator` | Thief device: opens a locked car without breaking the glass |
| `key_programmer` | Thief tool: copies the key of the car they sit in onto a blank key |
| `blank_key` | Used up by the key programmer to write a copy |

<Tabs>
  <Tab title="jaksam inventory">
    Add these entries to `jaksam_inventory_data/items.lua`, inside the table after `return { }`, then restart the inventory:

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

    Copy the pictures from `vehicles_keys/images/` to `jaksam_inventory_data/_images/`.
  </Tab>
  <Tab title="ox_inventory">
    Add this to `ox_inventory/data/items.lua`. **Qbox** uses ox_inventory, so this is the tab for Qbox too:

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

    Copy the pictures from `vehicles_keys/images/` to `ox_inventory/web/images/`.
  </Tab>
  <Tab title="ESX">
    Run `vehicles_keys/sql/items_limit.sql` **or** `vehicles_keys/sql/items_weight.sql` on your database, depending on whether your server uses limit or weight.

    <Info>
      The latest version of ESX uses **weight**.
    </Info>
  </Tab>
  <Tab title="QBCore">
    Add this at the bottom of the table in `qb-core/shared/items.lua`:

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

    Copy the pictures from `vehicles_keys/images/` to `qb-inventory/html/images/` (or the images folder of your inventory).
  </Tab>
</Tabs>

You are ready to go! Enjoy the script 😁

## Verification

<Info>
  [TODO: INFORMATION NEEDED] No in-game check for a successful install is documented yet for Vehicles Keys.
</Info>

## Optional step

After the database is set up correctly, you can delete the files in `vehicles_keys/sql/` folder, so the script won't try to set up the database each time you start it.
