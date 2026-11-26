---
title: "Give keys to identifier"
description: "Give vehicle keys to a player identifier server side."
icon: "key"
---

```lua Export
exports["vehicles_keys"]:giveVehicleKeysToIdentifier(identifier, plate, type)
```

### Parameters

| Name         | Data Type         | Description                                                                                                  |
| ------------ | ------------------ | ------------------------------------------------------------------------------------------------------------- |
| `identifier` | string              | The target player identifier/license                                                                            |
| `plate`      | string              | The vehicle plate                                                                                               |
| `type`       | string (optional)  | The vehicle type. Defaults to `"temporary"`. Available types: `"temporary"`, `"owned"`, `"other_player"`          |

## Example

```lua
RegisterNetEvent("vehicle_shop:playerBoughtVehicle", function(playerId, plate)
    local xPlayer = ESX.GetPlayerFromId(playerId)
    local identifier = xPlayer.identifier

    exports["vehicles_keys"]:giveVehicleKeysToIdentifier(identifier, plate, "owned")
end)
```

### Key types

| Type | What the player gets |
|---|---|
| `"temporary"` | A key shown as **Temporary** in the keys list. It is gone after a restart |
| `"owned"` | A key shown as **Owned**: the player can give copies and change the lock. It is not saved: after a restart it comes back only if the car is in `owned_vehicles` / `player_vehicles` |
| `"other_player"` | A key shown as **Copy**, like a copy given by the owner. It is gone after a restart |

## Virtual key or item

This gives a **virtual** key, never a key item, also with [Keys are inventory items](/vehicles-keys/guides/keys-as-items) on.
