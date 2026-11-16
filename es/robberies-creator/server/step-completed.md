---
title: "Paso completado"
description: "Se activa cuando se completa un paso de un robo."
icon: "circle-check"
---

Se activa cuando se completa un paso de un robo.

```lua Event
RegisterNetEvent("robberies_creator:heist:stepCompleted", function(playerId, heistId, stageId, stepType, rewards)

end)
```

### Parámetros

| Nombre       | Tipo de dato | Descripción                                                                              |
| ---------- | --------- | -------------------------------------------------------------------------------------------- |
| `playerId` | integer   | Server ID del jugador que completó el paso                                                       |
| `heistId`  | integer   | ID del robo                                                                                        |
| `stageId`  | integer   | ID de la etapa                                                                                        |
| `stepType` | string    | El tipo de paso. Los tipos de paso disponibles se listan [abajo](#tipos-de-paso)                            |
| `rewards`  | table     | Lo que el jugador recibió del paso, vacío cuando el paso no da nada. Ver [abajo](#recompensas) |

### Tipos de paso

- `SAFE`
- `ROBBABLE_OBJECT`
- `HACKABLE_PANEL`
- `THERMAL_CHARGE`
- `LOCKPICKABLE_DOOR`
- `PAINTING`
- `GLASS_DISPLAY`
- `SMASHABLE_DISPLAY`
- `LASER_DRILL`
- `SEARCH_POINTS`

### Recompensas

Los objetos que recibió el jugador, por nombre. `type` es `item`, `account` o `weapon`. Para un arma, `quantity` es su munición.

```lua
{
    ["bank"] = { quantity = 100, label = "Bank", type = "account" },
    ["gold_bar"] = { quantity = 2, label = "Lingote de oro", type = "item" },
}
```

## Ejemplo

```lua
-- Este ejemplo hipotético da xp cuando un jugador completa un paso que tiene un minijuego
RegisterNetEvent("robberies_creator:heist:stepCompleted", function(playerId, heistId, stageId, stepType)
    if(stepType ~= "ROBBABLE_OBJECT") then
        TriggerEvent("xp_script:addPlayerXp", playerId, 10)
    end
end)
```

```lua
-- Este ejemplo hipotético da al resto de la party del jugador un bono del 25% del dinero robado
-- (dar a todos el botín completo multiplicaría el dinero de un robo por el tamaño de la party)
RegisterNetEvent("robberies_creator:heist:stepCompleted", function(playerId, heistId, stageId, stepType, rewards)
    local members = exports["my_party"]:getPartyMembers(playerId)

    for _, memberId in ipairs(members or {}) do
        if(memberId ~= playerId) then
            for name, reward in pairs(rewards) do
                local bonus = math.floor(reward.quantity * 0.25)

                if(reward.type == "account" and bonus > 0) then
                    TriggerEvent("my_party:giveMoney", memberId, name, bonus)
                end
            end
        end
    end
end)
```

<Note>
  Coloca este código en el archivo `integrations/sv_integrations.lua` del script, al final del archivo en líneas nuevas.
</Note>
