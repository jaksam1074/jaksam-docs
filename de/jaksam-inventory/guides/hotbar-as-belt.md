---
title: "Hotbar als Gürtel"
icon: "grip-lines"
description: "Die Slots 1-5 aus dem Rucksack in einen eigenen Gürtel verlegen, ohne Platz zu verlieren"
---

Mit dem Gürtel verlassen die fünf Hotbar-Slots das Raster des Rucksacks und werden zu einer eigenen Leiste unter dem Spielerinventar. Der Rucksack bekommt eine volle Reihe zurück, es geht also kein Platz verloren. Die Tasten 1-5 nutzen die Gürtel-Slots wie bisher.

<Frame>
  ![Der Gürtel unter dem Spielerinventar, mit einem Gewehr und einer Pistole](/images/hotbar-as-belt.jpg)
</Frame>

## Einschalten

Öffne `/inventory` → **Einstellungen** → **Hotbar**:

<ParamField path="Hotbar als Gürtel" type="Kontrollkästchen" default="aus">
  Die Slots 1-5 werden zu einem Gürtel unter dem Spielerinventar, und das Inventar bekommt eine Reihe mehr.
</ParamField>

<ParamField path="Waffen nur vom Gürtel" type="Kontrollkästchen" default="aus">
  Eine Waffe kann nur vom Gürtel in die Hand genommen werden. Das Waffenrad zeigt nur die Waffen auf dem Gürtel. Braucht eingeschaltetes **Hotbar als Gürtel**.
</ParamField>

Klicke auf **Änderungen übernehmen**. Spieler sehen den Gürtel, wenn sie das Inventar das nächste Mal öffnen.

## Wie es sich spielt

- **Was Spieler auf den Gürtel legen, verwalten sie selbst.** Shops, Jobs, Crafting und andere Scripts legen dort nie Gegenstände ab, und wenn ein Script einen Gegenstand wegnimmt, nimmt es ihn zuerst aus dem Rucksack
- **Nur Gegenstände mit einem Slot.** Ein größerer Gegenstand kann nicht auf den Gürtel: "Auf den Gürtel passen nur Gegenstände mit einem Slot". Große Gegenstände, die beim Einschalten schon in den Slots 1-5 liegen, wandern von selbst in den Rucksack
- **Waffen nur vom Gürtel**: ein Spieler, der eine Waffe aus dem Rucksack ausrüsten will, bekommt "Waffen kannst du nur vom Gürtel nehmen"
- **Durchsuchungen, Überfälle und das Team** sehen den Gürtel mit dem Rest des Inventars und können wie gewohnt daraus nehmen

## Für Server, die aktualisieren

Nichts ändert sich, bis du den Haken bei **Hotbar als Gürtel** setzt. Später ein- oder auszuschalten ist sicher: Gegenstände werden nie gelöscht, und die Inventare der Spieler, die online sind, aktualisieren sich sofort.
