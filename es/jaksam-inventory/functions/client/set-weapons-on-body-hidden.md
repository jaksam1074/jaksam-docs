---
title: "Set weapons on body hidden"
description: "Oculta o muestra las armas y los objetos visibles en el cuerpo del jugador, para todos los jugadores cercanos."
icon: "eye-slash"
---

Oculta o muestra las armas y los objetos que el jugador lleva en el cuerpo (consulta [Armas visibles en el cuerpo](/es/jaksam-inventory/guides/weapons-on-body)), para todos los jugadores cercanos. Siguen ocultos hasta que los vuelvas a mostrar o el jugador se desconecte, también después de reaparecer. Un objeto llevado en brazos no se ve afectado.

Útil para cinemáticas, tiendas de ropa o scripts que permiten a un jugador esconder lo que lleva encima.

<CodeGroup>

```lua Export
exports['jaksam_inventory']:setWeaponsOnBodyHidden(hidden)
```

```lua Example
-- Ocultarlas durante una cinemática
exports['jaksam_inventory']:setWeaponsOnBodyHidden(true)
-- ... código de la cinemática ...
exports['jaksam_inventory']:setWeaponsOnBodyHidden(false)

-- Alternar entre ocultas y visibles con un comando
RegisterCommand('conceal', function()
    local hidden = exports['jaksam_inventory']:setWeaponsOnBodyHidden()
    print(hidden and 'Weapons hidden' or 'Weapons shown')
end)
```

</CodeGroup>

### Parámetros

| Nombre | Tipo de dato | Descripción |
| --- | --- | --- |
| `hidden` | boolean \| nil | true las oculta, false las vuelve a mostrar. Omítelo (nil) para alternar entre las dos |

### Valor de retorno

| Nombre | Tipo de dato | Descripción |
| --- | --- | --- |
| `hidden` | boolean | true si quedan ocultas después de la llamada |

### Notas

Los jugadores cuyo personaje es un animal nunca muestran armas en el cuerpo, sin necesidad de este export.

El mismo export existe en el servidor: [Set weapons on body hidden](/es/jaksam-inventory/functions/server/set-weapons-on-body-hidden). Los dos cambian el mismo valor, así que un lado puede mostrar lo que el otro ocultó.
