---
title: "Are weapons on body hidden"
description: "Devuelve si las armas en el cuerpo de un jugador están ocultas con Set weapons on body hidden."
icon: "eye-slash"
---

Devuelve si las armas en el cuerpo de un jugador están ocultas con [Set weapons on body hidden](/es/jaksam-inventory/functions/server/set-weapons-on-body-hidden).

<CodeGroup>

```lua Export
exports['jaksam_inventory']:areWeaponsOnBodyHidden(playerId)
```

```lua Example
-- Comprobar antes de mostrar un aviso
if exports['jaksam_inventory']:areWeaponsOnBodyHidden(playerId) then
    print('Weapons hidden')
end
```

</CodeGroup>

### Parámetros

| Nombre | Tipo de dato | Descripción |
| --- | --- | --- |
| `playerId` | number | El ID de servidor del jugador |

### Valor de retorno

| Nombre | Tipo de dato | Descripción |
| --- | --- | --- |
| `hidden` | boolean | true si están ocultas, false en caso contrario |
