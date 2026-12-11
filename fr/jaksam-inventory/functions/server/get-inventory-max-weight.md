---
title: "Get inventory max weight"
description: "Retourne le poids maximal qu'un inventaire peut contenir."
icon: "scale-balanced"
---

Retourne le poids maximal qu'un inventaire peut contenir.

<CodeGroup>

```lua Export
exports['jaksam_inventory']:getInventoryMaxWeight(inventoryId)
```

```lua Example
-- Lit les limites actuelles du coffre d'un véhicule
local trunkId = exports['jaksam_inventory']:getInventoryIdFromPlate("ABC 123", "trunk")
if trunkId then
    local maxWeight = exports['jaksam_inventory']:getInventoryMaxWeight(trunkId)
    local maxSlots = exports['jaksam_inventory']:getInventoryMaxSlots(trunkId)
    print(maxWeight, maxSlots)
end
```

</CodeGroup>

### Quel ID d'inventaire passer

| Inventaire | ID | Où le trouver |
| --- | --- | --- |
| Joueur | `1` | L'ID serveur du joueur, `source` dans un event ou une commande serveur |
| Planque de votre script | `police_evidence` | L'`id` passé à [Register stash](/fr/jaksam-inventory/functions/server/register-stash), ou la valeur qu'il retourne |
| Planque créée en jeu | `stash_42ABC` | La colonne `id` de la table `jaksam_inventory_stashes` |
| Coffre ou boîte à gants | `vehicle:abc_123:...:trunk` | [Get inventory ID from plate](/fr/jaksam-inventory/functions/server/get-inventory-id-from-plate) avec la plaque et `"trunk"` ou `"glovebox"` |

<Warning>
  N'écrivez pas l'ID d'un véhicule à la main : il contient la plaque sous sa forme enregistrée et le hash du modèle. Récupérez-le toujours depuis la plaque avec Get inventory ID from plate, cela marche aussi quand le véhicule est au garage.
</Warning>

### Paramètres

| Nom | Type de donnée | Description |
| --- | --- | --- |
| `inventoryId` | string \| number | L'ID de l'inventaire (ID serveur d'un joueur, ID d'une planque ou d'un inventaire de véhicule) |

### Valeur de retour

| Nom | Type de donnée | Description |
| --- | --- | --- |
| `maxWeight` | number | Le poids maximal, 0 si l'inventaire est introuvable |

### Notes

La limite est prise dans cet ordre :

1. La limite définie sur cet inventaire avec l'export set ou dans les options de sa planque
2. Pour un coffre ou une boîte à gants, la limite du modèle ou de la classe du véhicule
3. La valeur par défaut du type d'inventaire dans la config
4. 30 si rien de tout cela n'est défini
