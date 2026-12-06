---
title: "Große Gegenstände in den Armen tragen"
icon: "box"
description: "Große Gegenstände werden mit einer echten Pose in den Armen getragen, einer zur Zeit, und mit einer Taste abgelegt"
---

Manche Gegenstände sind zu groß für die Taschen: eine Storage Crate, ein Briefcase, eine Kiste mit Ware. Mit dieser Option hält ein Spieler, der so einen Gegenstand hat, ihn mit einer echten Pose in den Armen, und jeder sieht es. Abgelegt wird er mit einer Taste.

<Frame>
  ![Ein Spieler trägt eine Storage Crate, darüber die Taste zum Ablegen](/images/carry-items.jpg)
</Frame>

## Einschalten

Öffne `/inventory` → **Einstellungen** → **Am Charakter sichtbar** → setze den Haken bei **Große Gegenstände in den Armen tragen** → **Änderungen übernehmen**.

Die Option ist **standardmäßig aus**, auch für Server, die aktualisieren.

## Was Spieler können und was nicht

| Stil | Beim Tragen |
|---|---|
| **Kiste mit beiden Armen** | Kein Rennen, kein Springen, kein Einsteigen in Fahrzeuge, keine Waffen |
| **Tasche in einer Hand** | Gehen und Rennen wie gewohnt, keine Waffen |

- **Nur einer zur Zeit**, vom Server geprüft. Ein zweiter wird mit "Du trägst schon etwas, leg es zuerst ab" abgelehnt, und ein Stapel davon kann nicht auf einmal aufgehoben werden
- Ein getragener Gegenstand kann nicht in einen Rucksack, den der Spieler trägt: "Das ist zu groß für eine Tasche, trag es in den Armen"
- **Zum Ablegen** drücken Spieler **G**: die Taste wird über dem Gegenstand angezeigt, und der Gegenstand wird dort auf den Boden gelegt, wo sie stehen. Ablegen geht nicht, wenn sie tot oder gefesselt sind, in einem Fahrzeug sitzen oder das Inventar offen haben
- Geben, Fallenlassen oder Einlagern aus dem Inventar funktioniert wie bei jedem Gegenstand, und die Arme sind wieder frei

## Mitgelieferte Gegenstände

| Gegenstand | Stil | Inhalt |
|---|---|---|
| **Storage Crate** (`storage_crate`) | Kiste mit beiden Armen | 16 Slots, 40 kg |
| **Briefcase** (`storage_briefcase`) | Tasche in einer Hand | 4 Slots, 10 kg |

Beide sind Behälter: Spieler öffnen sie wie einen Rucksack. Server, die aktualisieren, bekommen sie auch.

## Jeden Gegenstand tragbar machen

1. Öffne `/inventory` → **Gegenstände** und klicke auf den Gegenstand
2. Geh zum Tab **Welt**
3. Setze unter **Am Charakter sichtbar** den Haken bei **In den Armen getragen**
4. Wähle den Stil, **Kiste mit beiden Armen** oder **Tasche in einer Hand**, und das gehaltene **Prop-Modell**
5. Lass Position und Drehung leer, um die des Stils zu nutzen, oder passe sie an, und klicke dann auf **Vorschau**, um es an deinem Charakter zu sehen
6. Klicke auf **Speichern**

<Tip>
  Gib großen getragenen Gegenständen auch eine Größe im Raster (**Größe im Raster** im selben Editor), damit sie auch im Inventar so viel Platz belegen, wie sie sollen. Siehe [Mehrfeldrige Gegenstände](/de/jaksam-inventory/guides/multi-cell-items).
</Tip>

## Die Taste ändern

Die Taste zum Ablegen findest du unter **Einstellungen** → **Steuerung** → **Taste zum Ablegen eines getragenen Gegenstands**. Klicke darauf, um eine andere Taste zu wählen. Es ist eine GTA-Steuerung, als Zahl angezeigt (**47** ist G), Spieler können sie also nicht in ihrer eigenen Tastenbelegung ändern.
