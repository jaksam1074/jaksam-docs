---
title: "Are weapons on body hidden"
description: "Indique si les armes sur le corps d'un joueur sont cachées par Set weapons on body hidden."
icon: "eye-slash"
---

Indique si les armes sur le corps d'un joueur sont cachées par [Set weapons on body hidden](/fr/jaksam-inventory/functions/server/set-weapons-on-body-hidden).

<CodeGroup>

```lua Export
exports['jaksam_inventory']:areWeaponsOnBodyHidden(playerId)
```

```lua Example
-- Vérifier avant d'afficher une aide
if exports['jaksam_inventory']:areWeaponsOnBodyHidden(playerId) then
    print('Weapons hidden')
end
```

</CodeGroup>

### Paramètres

| Nom | Type de donnée | Description |
| --- | --- | --- |
| `playerId` | number | L'ID serveur du joueur |

### Valeur de retour

| Nom | Type de donnée | Description |
| --- | --- | --- |
| `hidden` | boolean | true si elles sont cachées, false sinon |
