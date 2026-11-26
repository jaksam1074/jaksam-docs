---
title: "Key cloned"
description: "Triggered server side when a thief copies a car's key with the key programmer."
icon: "clone"
---

Triggered when a thief finishes a copy with the [key programmer](/vehicles-keys/guides/key-cloning). The blank key is already used up and the copy is already given.

```lua Event
AddEventHandler("vehicles_keys:keyCloned", function(playerId, plate, vehicleNetId, isItem)

end)
```

### Parameters

| Name           | Data Type | Description                                                                                         |
| -------------- | --------- | --------------------------------------------------------------------------------------------------- |
| `playerId`     | integer   | Server ID of the thief                                                                              |
| `plate`        | string    | Plate of the car, trimmed and in upper case                                                         |
| `vehicleNetId` | integer   | Network ID of the car                                                                               |
| `isItem`       | boolean   | `true`: the copy is a key item ([keys as items](/vehicles-keys/guides/keys-as-items) on). `false`: a virtual key |

## Example

```lua
AddEventHandler("vehicles_keys:keyCloned", function(playerId, plate, vehicleNetId, isItem)
    print(GetPlayerName(playerId) .. " copied the key of " .. plate .. (isItem and " (key item)" or " (virtual key)"))
end)
```

<Note>
  A copy of a player's car works until the owner changes the lock. A copy of a car nobody owns works until the next restart.
</Note>
