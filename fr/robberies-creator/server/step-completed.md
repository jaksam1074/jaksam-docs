---
title: "Étape terminée"
description: "Se déclenche quand une étape d'un braquage est terminée."
icon: "circle-check"
---

Se déclenche quand une étape d'un braquage est terminée.

```lua Event
RegisterNetEvent("robberies_creator:heist:stepCompleted", function(playerId, heistId, stageId, stepType, rewards)

end)
```

### Paramètres

| Nom       | Type de donnée | Description                                                                              |
| ---------- | --------- | -------------------------------------------------------------------------------------------- |
| `playerId` | integer   | Server ID du joueur qui a terminé l'étape                                                       |
| `heistId`  | integer   | ID du braquage                                                                                        |
| `stageId`  | integer   | ID de la phase                                                                                        |
| `stepType` | string    | Le type d'étape. Les types d'étapes disponibles sont listés [ci-dessous](#types-detape)                            |
| `rewards`  | table     | Ce que le joueur a reçu de l'étape, vide quand l'étape ne donne rien. Voir [ci-dessous](#recompenses) |

### Types d'étape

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

### Récompenses

Les objets que le joueur a reçus, par nom. `type` vaut `item`, `account` ou `weapon`. Pour une arme, `quantity` correspond à ses munitions.

```lua
{
    ["bank"] = { quantity = 100, label = "Bank", type = "account" },
    ["gold_bar"] = { quantity = 2, label = "Lingot d'or", type = "item" },
}
```

## Exemple

```lua
-- Cet exemple hypothétique donne de l'xp quand un joueur termine une étape avec un minijeu
RegisterNetEvent("robberies_creator:heist:stepCompleted", function(playerId, heistId, stageId, stepType)
    if(stepType ~= "ROBBABLE_OBJECT") then
        TriggerEvent("xp_script:addPlayerXp", playerId, 10)
    end
end)
```

```lua
-- Cet exemple hypothétique donne au reste de la party du joueur un bonus de 25% de l'argent volé
-- (donner le butin complet à tout le monde multiplierait l'argent d'un braquage par la taille de la party)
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
  Place ce code dans le fichier `integrations/sv_integrations.lua` du script, en bas du fichier sur de nouvelles lignes.
</Note>
