---
title: "Installation"
description: "Installiere Vehicles Keys mit ESX oder QBCore auf deinem FiveM-Server, inklusive optionaler Standard-Item-Einrichtung."
icon: "download"
---

Die Installation des Scripts ist sehr einfach.

## Voraussetzungen

- **ESX** oder **QBCore**
- Das [Lockpicking-Script](https://github.com/baguscodestudio/lockpick) von [baguscodestudio](https://github.com/baguscodestudio/lockpick)

<Danger>
  Verwende **KEIN** FileZilla, um die Dateien hochzuladen, sonst funktioniert das Script **NICHT**.

  Verwende stattdessen [WinSCP](https://winscp.net/eng/download.php).
</Danger>

<Tabs>
  <Tab title="ESX">
    <Steps>
      <Step title="Herunterladen und entpacken">
        Lade das Script herunter und entpacke es in deine Resources.
      </Step>
      <Step title="Zum Autostart hinzufügen">
        Füge das Script zu deinem Autostart hinzu (Beispiel: `server.cfg`).
      </Step>
      <Step title="Datenbank einrichten">
        Das Script richtet die Datenbank **automatisch** ein. Falls das nicht klappt, kannst du die Dateien im Ordner `vehicles_keys/sql/` manuell ausführen.
      </Step>
      <Step title="Lockpicking-Script">
        Lade das [Lockpicking-Script](https://github.com/baguscodestudio/lockpick) herunter und starte es _(Credits an [baguscodestudio](https://github.com/baguscodestudio/lockpick))_.
      </Step>
    </Steps>
  </Tab>
  <Tab title="QBCore">
    <Steps>
      <Step title="Herunterladen und entpacken">
        Lade das Script herunter und entpacke es in deine Resources.
      </Step>
      <Step title="Zum Autostart hinzufügen">
        Füge das Script zu deinem Autostart hinzu (Beispiel: `server.cfg`).
      </Step>
      <Step title="Datenbank einrichten">
        Das Script richtet die Datenbank **automatisch** ein. Falls das nicht klappt, kannst du die Dateien im Ordner `vehicles_keys/sql/` manuell ausführen.
      </Step>
      <Step title="Lockpicking-Script">
        Lade das [Lockpicking-Script](https://github.com/baguscodestudio/lockpick) herunter und starte es _(Credits an [baguscodestudio](https://github.com/baguscodestudio/lockpick))_.
      </Step>
    </Steps>
  </Tab>
</Tabs>

## Items

Die Items werden nur für die Funktionen gebraucht, die sie nutzen. Relay-Gerät, Signalblocker, Key Emulator, Key Programmer und Schlüsselrohling gehören zu Funktionen, die **standardmäßig aus** sind (Settings > Relay attack, Key emulator, Key cloning).

| Item | Wofür |
|---|---|
| `vehicle_alarm_1` | Alarmanlage für das eigene Auto: nur Sirene |
| `vehicle_alarm_2` | Sirene, und der Besitzer wird beim Diebstahl gewarnt |
| `vehicle_alarm_3` | Wie Stufe 2, und der Besitzer sieht das Auto eine Zeit lang auf der Karte |
| `vehicle_alarm_4` | Wie Stufe 3, und auch die Polizei wird alarmiert |
| `vehicle_transfer_contract` | Wird benötigt, um ein Auto an einen anderen Spieler zu verkaufen |
| `vehicle_key` | Der Schlüssel eines Autos, nur mit **Settings > Keys are inventory items** aktiv |
| `key_relay` | Gerät für Diebe: fängt das Schlüsselsignal ab, wenn ein Besitzer in der Nähe sein Keyless-Auto ver- oder entriegelt |
| `signal_blocker` | Schutz für Besitzer: wer ihn dabei hat, kann von keinem Relay-Gerät abgefangen werden |
| `key_emulator` | Gerät für Diebe: öffnet ein abgeschlossenes Auto, ohne die Scheibe einzuschlagen |
| `key_programmer` | Werkzeug für Diebe: kopiert den Schlüssel des Autos, in dem sie sitzen, auf einen Rohling |
| `blank_key` | Wird vom Key Programmer beim Schreiben einer Kopie verbraucht |

<Tabs>
  <Tab title="jaksam inventory">
    Füge diese Einträge in `jaksam_inventory_data/items.lua` ein, in die Tabelle nach `return { }`, und starte das Inventar neu:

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

    Kopiere die Bilder aus `vehicles_keys/images/` nach `jaksam_inventory_data/_images/`.
  </Tab>
  <Tab title="ox_inventory">
    Füge dies in `ox_inventory/data/items.lua` ein. **Qbox** nutzt ox_inventory, also gilt dieser Tab auch für Qbox:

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

    Kopiere die Bilder aus `vehicles_keys/images/` nach `ox_inventory/web/images/`.
  </Tab>
  <Tab title="ESX">
    Führe `vehicles_keys/sql/items_limit.sql` **oder** `vehicles_keys/sql/items_weight.sql` in deiner Datenbank aus, je nachdem, ob dein Server Limit oder Gewicht nutzt.

    <Info>
      Die neueste ESX-Version nutzt **Gewicht**.
    </Info>
  </Tab>
  <Tab title="QBCore">
    Füge dies am Ende der Tabelle in `qb-core/shared/items.lua` ein:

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

    Kopiere die Bilder aus `vehicles_keys/images/` nach `qb-inventory/html/images/` (oder in den Bilderordner deines Inventars).
  </Tab>
</Tabs>

Du bist startklar! Viel Spaß mit dem Script 😁

## Verifizierung

<Info>
  [TODO: INFORMATION NEEDED] Für Vehicles Keys ist noch keine Ingame-Prüfung für eine erfolgreiche Installation dokumentiert.
</Info>

## Optionaler Schritt

Nachdem die Datenbank korrekt eingerichtet wurde, kannst du die Dateien im Ordner `vehicles_keys/sql/` löschen, damit das Script nicht bei jedem Start erneut versucht, die Datenbank einzurichten.
