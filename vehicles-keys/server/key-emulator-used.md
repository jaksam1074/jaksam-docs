---
title: "Key emulator used"
description: "Triggered server side after every try of the key emulator, when it opens a car and when it misses."
icon: "walkie-talkie"
---

Triggered after every try of the [key emulator](/vehicles-keys/guides/key-emulator): once with `success = true` when it opens the car, and once with `success = false` for every miss.

```lua Event
AddEventHandler("vehicles_keys:playerUsedKeyEmulator", function(playerId, vehicleNetId, success)

end)
```

### Parameters

| Name           | Data Type | Description                                                  |
| -------------- | --------- | ------------------------------------------------------------ |
| `playerId`     | integer   | Server ID of the thief                                       |
| `vehicleNetId` | integer   | Network ID of the car                                        |
| `success`      | boolean   | `true`: the doors opened. `false`: a missed try              |

## Example

```lua
AddEventHandler("vehicles_keys:playerUsedKeyEmulator", function(playerId, vehicleNetId, success)
    if(not success) then return end

    local vehicle = NetworkGetEntityFromNetworkId(vehicleNetId)
    local plate = GetVehicleNumberPlateText(vehicle)

    print(GetPlayerName(playerId) .. " opened the car " .. plate .. " with a key emulator")
end)
```

<Note>
  The emulator only opens the doors: the thief still has to hotwire the car. To know when that happens, see [Player hotwired a vehicle](/vehicles-keys/server/player-hotwired-a-vehicle).
</Note>
