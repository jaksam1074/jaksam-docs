---
title: "Set inventory max weight"
description: "Définit la capacité de poids maximale d'un inventaire."
icon: "weight-hanging"
---

Définit la capacité de poids maximale d'un inventaire.

<CodeGroup>

```lua Export
exports['jaksam_inventory']:setInventoryMaxWeight(inventoryId, maxWeight)
```

```lua Example
-- Définit le poids max de l'inventaire d'un joueur
exports['jaksam_inventory']:setInventoryMaxWeight(1, 100)

-- Définit le poids max d'une planque
exports['jaksam_inventory']:setInventoryMaxWeight('police_stash_1', 500)

-- Définit le coffre d'un seul véhicule, trouvé par sa plaque
local trunkId = exports['jaksam_inventory']:getInventoryIdFromPlate("ABC 123", "trunk")
if trunkId then
    exports['jaksam_inventory']:setInventoryMaxWeight(trunkId, 200)
end
```

</CodeGroup>

### Paramètres

| Nom | Type de donnée | Description |
| --- | --- | --- |
| `inventoryId` | string \| number | L'ID de l'inventaire (ID serveur d'un joueur, ID d'une planque ou d'un inventaire de véhicule) |
| `maxWeight` | number | La nouvelle capacité de poids maximale |

### Valeur de retour

| Nom | Type de donnée | Description |
| --- | --- | --- |
| `success` | boolean | True si le poids a été défini avec succès |

### Notes

- Seul l'inventaire passé change, tous les autres inventaires du même type gardent leur limite.
- La nouvelle limite est enregistrée avec l'inventaire et reste après un redémarrage. Elle passe avant les limites du véhicule par modèle ou classe et avant la valeur par défaut du type d'inventaire.
- Sur un véhicule qui a un propriétaire, la limite est permanente. Sur un véhicule de PNJ, elle dure tant que le véhicule existe.
- Une planque enregistrée avec [Register stash](/fr/jaksam-inventory/functions/server/register-stash) reprend le `maxWeight` et le `maxSlots` de cet appel à chaque fois qu'il s'exécute : mettez les limites là. Une planque créée dans le menu en jeu reprend les valeurs du menu quand elle y est enregistrée.
