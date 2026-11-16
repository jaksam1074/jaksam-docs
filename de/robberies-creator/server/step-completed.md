---
title: "Schritt abgeschlossen"
description: "Wird ausgelöst, wenn ein Schritt eines Heists abgeschlossen wird."
icon: "circle-check"
---

Wird ausgelöst, wenn ein Schritt eines Heists abgeschlossen wird.

```lua Event
RegisterNetEvent("robberies_creator:heist:stepCompleted", function(playerId, heistId, stageId, stepType, rewards)

end)
```

### Parameter

| Name       | Datentyp | Beschreibung                                                                              |
| ---------- | --------- | -------------------------------------------------------------------------------------------- |
| `playerId` | integer   | Server-ID des Spielers, der den Schritt abgeschlossen hat                                                       |
| `heistId`  | integer   | Heist-ID                                                                                        |
| `stageId`  | integer   | Stufen-ID                                                                                        |
| `stepType` | string    | Der Schritttyp. Verfügbare Schritttypen sind [unten](#schritttypen) aufgelistet                            |
| `rewards`  | table     | Was der Spieler durch den Schritt erhalten hat, leer wenn der Schritt nichts gibt. Siehe [unten](#belohnungen) |

### Schritttypen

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

### Belohnungen

Die Objekte, die der Spieler erhalten hat, nach Name. `type` ist `item`, `account` oder `weapon`. Bei einer Waffe ist `quantity` ihre Munition.

```lua
{
    ["bank"] = { quantity = 100, label = "Bank", type = "account" },
    ["gold_bar"] = { quantity = 2, label = "Goldbarren", type = "item" },
}
```

## Beispiel

```lua
-- Dieses hypothetische Beispiel gibt XP, wenn ein Spieler einen Schritt mit einem Minigame abschließt
RegisterNetEvent("robberies_creator:heist:stepCompleted", function(playerId, heistId, stageId, stepType)
    if(stepType ~= "ROBBABLE_OBJECT") then
        TriggerEvent("xp_script:addPlayerXp", playerId, 10)
    end
end)
```

```lua
-- Dieses hypothetische Beispiel gibt dem Rest der Party des Spielers einen Bonus von 25% des erbeuteten Geldes
-- (allen die volle Beute zu geben, würde das Geld eines Heists mit der Größe der Party multiplizieren)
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
  Platziere diesen Code in der Datei `integrations/sv_integrations.lua` des Scripts, am Ende der Datei in neuen Zeilen.
</Note>
