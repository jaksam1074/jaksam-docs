---
title: "Self give vehicle plate"
description: "Give yourself the keys of a specific vehicle plate."
icon: "key"
---

You can use this event to self-give a vehicle plate, for example in the events where your framework spawns a vehicle with the `/car` command.

```lua Event
TriggerServerEvent("vehicles_keys:selfGiveVehicleKeys", plate)
```

### Note

If you want an easier way to give yourself the keys of the vehicle you're currently driving, check [this page](/vehicles-keys/client/self-give-current-vehicle-plate).

## Virtual key or item

It gives a **temporary virtual** key, never a key item. If the player already has a key of that plate, it is replaced by the temporary one: on a car they own, check first with [Get if local player owns a plate](/vehicles-keys/client/get-if-local-player-owns-a-plate).

```lua
if not exports["vehicles_keys"]:doesPlayerOwnPlate(plate) then
    TriggerServerEvent("vehicles_keys:selfGiveVehicleKeys", plate)
end
```
