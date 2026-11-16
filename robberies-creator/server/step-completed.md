---
title: "Step completed"
description: "Triggered when a step of a heist is completed."
icon: "circle-check"
---

Triggered when a step of a heist is completed.

```lua Event
RegisterNetEvent("robberies_creator:heist:stepCompleted", function(playerId, heistId, stageId, stepType, rewards)

end)
```

### Parameters

| Name       | Data Type | Description                                                                              |
| ---------- | --------- | -------------------------------------------------------------------------------------------- |
| `playerId` | integer   | Player server ID who completed the step                                                       |
| `heistId`  | integer   | Heist ID                                                                                        |
| `stageId`  | integer   | Stage ID                                                                                        |
| `stepType` | string    | The step type. Available step types are listed [below](#step-types)                            |
| `rewards`  | table     | What the player received from the step, empty when the step gives nothing. See [below](#rewards) |

### Step types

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

### Rewards

The objects the player received, by name. `type` is `item`, `account` or `weapon`. For a weapon, `quantity` is its ammo.

```lua
{
    ["bank"] = { quantity = 100, label = "Bank", type = "account" },
    ["gold_bar"] = { quantity = 2, label = "Gold bar", type = "item" },
}
```

## Example

```lua
-- This hypothetical example will give xp when a player completes a step that has a minigame
RegisterNetEvent("robberies_creator:heist:stepCompleted", function(playerId, heistId, stageId, stepType)
    if(stepType ~= "ROBBABLE_OBJECT") then
        TriggerEvent("xp_script:addPlayerXp", playerId, 10)
    end
end)
```

```lua
-- This hypothetical example gives the rest of the player's party a bonus of 25% of the money looted
-- (giving everyone the full loot would multiply the money of a heist by the party size)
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
  Place this code in the file `integrations/sv_integrations.lua` of the script, at the bottom of the file on new lines.
</Note>
