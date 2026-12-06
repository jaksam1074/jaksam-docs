---
title: "Kofferraum- und Handschuhfachgrößen nach Fahrzeugklasse"
icon: "car-side"
description: "Leg direkt im Admin-Menü fest, wie viel ein Kleinwagen, ein SUV oder ein Van trägt"
---

Jede Fahrzeugklasse (Kleinwagen, Limousinen, SUVs, Vans und so weiter) kann ihre eigene Kofferraum- und Handschuhfachgröße haben, eingestellt in einer Tabelle im Admin-Menü statt in einer Datei.

<Frame>
  ![Die Tabelle der Kofferraumgrößen nach Fahrzeugklasse in den Einstellungen](/images/vehicle-class-sizes.jpg)
</Frame>

## Eine Größe ändern

1. Öffne `/inventory` → **Einstellungen** → **Kofferraum und Handschuhfach nach Fahrzeugklasse**
2. Wähle über der Tabelle **Kofferraum** oder **Handschuhfach**
3. Ändere **Max. Gewicht (kg)** oder **Slots** einer Klasse
4. Klicke auf **Änderungen übernehmen**

Die Tabelle ist schon mit den Größen ausgefüllt, die dein Server heute nutzt, und die Klassennamen sind die des Spiels. Eine Änderung gilt beim nächsten Öffnen dieses Kofferraums oder Handschuhfachs, ohne Neustart. Lass ein Feld leer, oder 0, um den Standardwert zu nutzen: das Feld zeigt ihn in Grau.

<Note>
  Eine ausgegraute Klasse mit **Keins für diese Klasse** hat überhaupt keinen Kofferraum oder kein Handschuhfach, so wie in `vehicles.lua` festgelegt.
</Note>

## Welche Größe gewinnt

Von der genauesten zur allgemeinsten:

1. Eine Größe für ein einzelnes Fahrzeugmodell in `jaksam_inventory_data/_data/vehicles.lua` (`trunkByModel`, `gloveboxByModel`)
2. Diese Tabelle
3. Die Klassengrößen aus `vehicles.lua` (`trunkByClass`, `gloveboxByClass`)
4. Die Zeilen **Kofferraum** und **Handschuhfach** unter **Einstellungen** → **Inventargrößen**, die jetzt sagen, dass sie nur für die leer gelassenen Klassen gelten

## Für Server, die aktualisieren

Nichts ändert sich: die Tabelle zeigt die Größen, die du schon hattest, und gespeichert werden nur die Zahlen, die du änderst. Eine Klasse, die du nie anfasst, folgt weiter `vehicles.lua`.
