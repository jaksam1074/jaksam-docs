---
title: "Installation"
description: "Installe Vehicles Keys sur ton serveur FiveM avec ESX ou QBCore, y compris la configuration optionnelle des items par défaut."
icon: "download"
---

L'installation du script est extrêmement simple.

## Prérequis

- **ESX** ou **QBCore**
- Le [script de crochetage](https://github.com/baguscodestudio/lockpick) de [baguscodestudio](https://github.com/baguscodestudio/lockpick)

<Danger>
  N'utilise **PAS** FileZilla pour envoyer les fichiers, sinon le script ne fonctionnera **PAS**.

  Utilise [WinSCP](https://winscp.net/eng/download.php) à la place.
</Danger>

<Tabs>
  <Tab title="ESX">
    <Steps>
      <Step title="Télécharger et extraire">
        Télécharge le script et extrais-le dans tes resources.
      </Step>
      <Step title="Ajouter au démarrage automatique">
        Ajoute le script à ton démarrage automatique (exemple : `server.cfg`).
      </Step>
      <Step title="Configuration de la base de données">
        Le script configure **automatiquement** la base de données. Si ce n'est pas le cas, tu peux exécuter manuellement les fichiers du dossier `vehicles_keys/sql/`.
      </Step>
      <Step title="Script de crochetage">
        Télécharge et démarre le [script de crochetage](https://github.com/baguscodestudio/lockpick) _(crédits à [baguscodestudio](https://github.com/baguscodestudio/lockpick))_.
      </Step>
    </Steps>
  </Tab>
  <Tab title="QBCore">
    <Steps>
      <Step title="Télécharger et extraire">
        Télécharge le script et extrais-le dans tes resources.
      </Step>
      <Step title="Ajouter au démarrage automatique">
        Ajoute le script à ton démarrage automatique (exemple : `server.cfg`).
      </Step>
      <Step title="Configuration de la base de données">
        Le script configure **automatiquement** la base de données. Si ce n'est pas le cas, tu peux exécuter manuellement les fichiers du dossier `vehicles_keys/sql/`.
      </Step>
      <Step title="Script de crochetage">
        Télécharge et démarre le [script de crochetage](https://github.com/baguscodestudio/lockpick) _(crédits à [baguscodestudio](https://github.com/baguscodestudio/lockpick))_.
      </Step>
    </Steps>
  </Tab>
</Tabs>

## Items

Les items ne servent qu'aux fonctions qui les utilisent. Le relay, le bloqueur de signal, le key emulator, le key programmer et la clé vierge sont pour des fonctions **désactivées par défaut** (Settings > Relay attack, Key emulator, Key cloning).

| Item | À quoi il sert |
|---|---|
| `vehicle_alarm_1` | Alarme pour ta propre voiture : sirène seulement |
| `vehicle_alarm_2` | Sirène, et le propriétaire est prévenu quand sa voiture est volée |
| `vehicle_alarm_3` | Comme le niveau 2, et le propriétaire voit la voiture sur la carte pendant un moment |
| `vehicle_alarm_4` | Comme le niveau 3, et la police est aussi alertée |
| `vehicle_transfer_contract` | Nécessaire pour vendre une voiture à un autre joueur |
| `vehicle_key` | La clé d'une voiture, seulement avec **Settings > Keys are inventory items** activé |
| `key_relay` | Appareil du voleur : capte le signal de la clé quand un propriétaire verrouille ou déverrouille sa voiture keyless à proximité |
| `signal_blocker` | Protection du propriétaire : celui qui le porte ne peut pas être capté par un relay |
| `key_emulator` | Appareil du voleur : ouvre une voiture verrouillée sans casser la vitre |
| `key_programmer` | Outil du voleur : copie la clé de la voiture où il est assis sur une clé vierge |
| `blank_key` | Consommée par le key programmer pour écrire une copie |

<Tabs>
  <Tab title="jaksam inventory">
    Ajoute ces entrées dans `jaksam_inventory_data/items.lua`, dans la table après `return { }`, puis redémarre l'inventaire :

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

    Copie les images de `vehicles_keys/images/` dans `jaksam_inventory_data/_images/`.
  </Tab>
  <Tab title="ox_inventory">
    Ajoute ceci dans `ox_inventory/data/items.lua`. **Qbox** utilise ox_inventory, donc cet onglet vaut aussi pour Qbox :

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

    Copie les images de `vehicles_keys/images/` dans `ox_inventory/web/images/`.
  </Tab>
  <Tab title="ESX">
    Exécute `vehicles_keys/sql/items_limit.sql` **ou** `vehicles_keys/sql/items_weight.sql` sur ta base de données, selon que ton serveur utilise la limite ou le poids.

    <Info>
      La dernière version d'ESX utilise le **poids**.
    </Info>
  </Tab>
  <Tab title="QBCore">
    Ajoute ceci à la fin de la table dans `qb-core/shared/items.lua` :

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

    Copie les images de `vehicles_keys/images/` dans `qb-inventory/html/images/` (ou le dossier d'images de ton inventaire).
  </Tab>
</Tabs>

Tu es prêt ! Profite bien du script 😁

## Vérification

<Info>
  [TODO: INFORMATION NEEDED] Aucune vérification en jeu d'une installation réussie n'est encore documentée pour Vehicles Keys.
</Info>

## Étape optionnelle

Une fois la base de données correctement configurée, tu peux supprimer les fichiers du dossier `vehicles_keys/sql/`, afin que le script n'essaie plus de la configurer à chaque démarrage.
