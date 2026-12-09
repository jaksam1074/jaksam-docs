---
title: "Are weapons on body hidden"
description: "Indique si les armes sur le corps du joueur sont cachées par Set weapons on body hidden."
icon: "eye-slash"
---

Indique si les armes sur le corps du joueur sont cachées par [Set weapons on body hidden](/fr/jaksam-inventory/functions/client/set-weapons-on-body-hidden).

<CodeGroup>

```lua Export
exports['jaksam_inventory']:areWeaponsOnBodyHidden()
```

```lua Example
-- Vérifier avant d'afficher une aide
if exports['jaksam_inventory']:areWeaponsOnBodyHidden() then
    print('Weapons hidden')
end
```

</CodeGroup>

### Paramètres

Aucun.

### Valeur de retour

| Nom | Type de donnée | Description |
| --- | --- | --- |
| `hidden` | boolean | true si elles sont cachées, false sinon |
