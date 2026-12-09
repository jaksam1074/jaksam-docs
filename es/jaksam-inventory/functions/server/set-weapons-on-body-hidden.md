---
title: "Set weapons on body hidden"
description: "Oculta o muestra las armas y los objetos visibles en el cuerpo de un jugador, para todos los jugadores cercanos."
icon: "eye-slash"
---

Oculta o muestra las armas y los objetos que un jugador lleva en el cuerpo (consulta [Armas visibles en el cuerpo](/es/jaksam-inventory/guides/weapons-on-body)), para todos los jugadores cercanos. Siguen ocultos hasta que los vuelvas a mostrar o el jugador se desconecte, también después de reaparecer. Un objeto llevado en brazos no se ve afectado.

Útil cuando decide el servidor, por ejemplo mientras un jugador está en una tienda de ropa o en un vestuario de uniformes.

<CodeGroup>

```lua Export
exports['jaksam_inventory']:setWeaponsOnBodyHidden(playerId, hidden)
```

```lua Example
-- Ocultar las armas de un jugador mientras está en una tienda de ropa
exports['jaksam_inventory']:setWeaponsOnBodyHidden(playerId, true)
-- ... el jugador sale de la tienda ...
exports['jaksam_inventory']:setWeaponsOnBodyHidden(playerId, false)

-- Alternar entre ocultas y visibles
local hidden = exports['jaksam_inventory']:setWeaponsOnBodyHidden(playerId)
```

</CodeGroup>

### Parámetros

| Nombre | Tipo de dato | Descripción |
| --- | --- | --- |
| `playerId` | number | El ID de servidor del jugador |
| `hidden` | boolean \| nil | true las oculta, false las vuelve a mostrar. Omítelo (nil) para alternar entre las dos |

### Valor de retorno

| Nombre | Tipo de dato | Descripción |
| --- | --- | --- |
| `hidden` | boolean | true si quedan ocultas después de la llamada |

### Notas

Los jugadores cuyo personaje es un animal nunca muestran armas en el cuerpo, sin necesidad de este export.

El mismo export existe en el cliente: [Set weapons on body hidden](/es/jaksam-inventory/functions/client/set-weapons-on-body-hidden). Los dos cambian el mismo valor, así que un lado puede mostrar lo que el otro ocultó.
