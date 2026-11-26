---
title: "Key cloned"
description: "Se activa del lado servidor cuando un ladrón copia la llave de un coche con el programador de llaves."
icon: "clone"
---

Se activa cuando un ladrón termina una copia con el [programador de llaves](/es/vehicles-keys/guides/key-cloning). La llave virgen ya se ha gastado y la copia ya se ha dado.

```lua Event
AddEventHandler("vehicles_keys:keyCloned", function(playerId, plate, vehicleNetId, isItem)

end)
```

### Parámetros

| Nombre         | Tipo de dato | Descripción                                                                                         |
| -------------- | --------- | --------------------------------------------------------------------------------------------------- |
| `playerId`     | integer   | ID de servidor del ladrón                                                                              |
| `plate`        | string    | Matrícula del coche, sin espacios al principio ni al final y en mayúsculas                                                         |
| `vehicleNetId` | integer   | ID de red del coche                                                                               |
| `isItem`       | boolean   | `true`: la copia es un objeto llave ([llaves como objetos](/es/vehicles-keys/guides/keys-as-items) activado). `false`: una llave virtual |

## Ejemplo

```lua
AddEventHandler("vehicles_keys:keyCloned", function(playerId, plate, vehicleNetId, isItem)
    print(GetPlayerName(playerId) .. " copied the key of " .. plate .. (isItem and " (key item)" or " (virtual key)"))
end)
```

<Note>
  La copia de un coche de un jugador funciona hasta que el dueño cambia la cerradura. La copia de un coche sin dueño funciona hasta el próximo reinicio.
</Note>
