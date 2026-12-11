---
title: "Set inventory max slots"
description: "Définit le nombre maximal de slots d'un seul inventaire."
icon: "table-cells"
---

Définit le nombre maximal de slots d'un seul inventaire.

<CodeGroup>

```lua Export
exports['jaksam_inventory']:setInventoryMaxSlots(inventoryId, maxSlots)
```

```lua Example
-- Définit les slots de l'inventaire d'un joueur
exports['jaksam_inventory']:setInventoryMaxSlots(1, 40)

-- Définit les slots d'une planque
exports['jaksam_inventory']:setInventoryMaxSlots('police_stash_1', 80)

-- Définit le coffre d'un seul véhicule, trouvé par sa plaque
local trunkId = exports['jaksam_inventory']:getInventoryIdFromPlate("ABC 123", "trunk")
if trunkId then
    exports['jaksam_inventory']:setInventoryMaxSlots(trunkId, 60)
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

### Exemple complet

Une commande admin qui change seulement le coffre du véhicule dans lequel vous êtes assis. Tous les autres véhicules gardent leur coffre.

```lua
-- /trunksize 200 60 : poids max 200 et 60 slots pour ce coffre seulement
RegisterCommand("trunksize", function(source, args)
    -- Le véhicule dans lequel le joueur est assis
    local vehicle = GetVehiclePedIsIn(GetPlayerPed(source), false)
    if vehicle == 0 then return end

    -- L'ID d'inventaire du coffre, depuis la plaque
    local plate = GetVehicleNumberPlateText(vehicle)
    local trunkId = exports['jaksam_inventory']:getInventoryIdFromPlate(plate, "trunk")
    if not trunkId then return end

    exports['jaksam_inventory']:setInventoryMaxWeight(trunkId, tonumber(args[1]))
    exports['jaksam_inventory']:setInventoryMaxSlots(trunkId, tonumber(args[2]))
end, true)
```

### Paramètres

| Nom | Type de donnée | Description |
| --- | --- | --- |
| `inventoryId` | string \| number | L'ID de l'inventaire (ID serveur d'un joueur, ID d'une planque ou d'un inventaire de véhicule) |
| `maxSlots` | number | Le nouveau nombre de slots, au moins 1 |

### Valeur de retour

| Nom | Type de donnée | Description |
| --- | --- | --- |
| `success` | boolean | True si les slots ont été définis, false si l'inventaire est introuvable ou si le nombre n'est pas valide |

### Notes

- Seul l'inventaire passé change, tous les autres inventaires du même type gardent leur limite.
- La nouvelle limite est enregistrée avec l'inventaire et reste après un redémarrage. Elle passe avant les limites du véhicule par modèle ou classe et avant la valeur par défaut du type d'inventaire.
- Sur un véhicule qui a un propriétaire, la limite est permanente. Sur un véhicule de PNJ, elle dure tant que le véhicule existe.
- Une planque enregistrée avec [Register stash](/fr/jaksam-inventory/functions/server/register-stash) reprend le `maxWeight` et le `maxSlots` de cet appel à chaque fois qu'il s'exécute : mettez les limites là. Une planque créée dans le menu en jeu reprend les valeurs du menu quand elle y est enregistrée.
- Quand la hotbar sert de ceinture, le nombre compte aussi la rangée de la ceinture, comme la valeur retournée par [Get inventory max slots](/fr/jaksam-inventory/functions/server/get-inventory-max-slots).
