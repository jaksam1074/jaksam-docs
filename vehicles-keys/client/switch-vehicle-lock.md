---
title: "Switch vehicle lock"
description: "Switch a vehicle's lock, revoking keys previously shared by the owner."
icon: "key"
---

Triggering this event (from client side) will switch the lock of the vehicle with that plate, like **Change the lock** in the keys list. Only the owner of the car can do it.

Every copy stops working: the copies the owner gave (temporary and permanent), the [key items](/vehicles-keys/guides/keys-as-items) of that plate and the copies made with the [key programmer](/vehicles-keys/guides/key-cloning). The owner keeps their key.

```lua Event
TriggerServerEvent("vehicles_keys:switchLock", plate)
```

### Parameters

| Name    | Data Type | Description                |
| ------- | --------- | ------------------------------ |
| `plate` | string    | The plate of the vehicle          |
