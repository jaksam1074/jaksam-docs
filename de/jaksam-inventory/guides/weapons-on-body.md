---
title: "Waffen am Körper sichtbar"
icon: "person-rifle"
description: "Zeig die Waffen, die Spieler dabeihaben, aber nicht in der Hand halten: Langwaffen auf dem Rücken, eine Pistole am Oberschenkel und jeden Gegenstand, wo du willst"
---

<Warning>
  **Nach dem Update ist das standardmäßig an.** Zum Ausschalten: `/inventory` → **Einstellungen** → **Am Charakter sichtbar** → Haken bei **Waffen und Ausrüstung am Körper zeigen** entfernen → **Änderungen übernehmen**.
</Warning>

Waffen, die ein Spieler dabeihat, aber nicht in der Hand hält, sieht jeder in der Nähe: Langwaffen auf dem Rücken, die erste Pistole am Oberschenkel. Die Waffe in der Hand wird nie doppelt gezeigt, und solange der Spieler in einem Fahrzeug sitzt, wird nichts gezeigt.

<Frame>
  ![Ein Gewehr auf dem Rücken und eine Pistole am Oberschenkel](/images/weapons-on-body.jpg)
</Frame>

## Einstellungen

Öffne `/inventory` → **Einstellungen** → **Am Charakter sichtbar**:

<ParamField path="Waffen und Ausrüstung am Körper zeigen" type="Kontrollkästchen" default="an">
  Schaltet die ganze Funktion ein oder aus. Gegenstände, die du im Gegenstands-Editor am Körper platziert hast, folgen ebenfalls dieser Option.
</ParamField>

<ParamField path="Langwaffen auf dem Rücken" type="Keine, 1 oder 2" default="2">
  Wie viele Gewehre, Schrotflinten, MPs, Scharfschützengewehre und Maschinengewehre auf dem Rücken zu sehen sind. Die anderen bleiben versteckt.
</ParamField>

<ParamField path="Jobs, die nichts am Körper zeigen" type="Jobs">
  Spieler mit einem dieser Jobs zeigen nichts am Körper, zum Beispiel Polizisten im Dienst. Wähle die Jobs mit dem Aktenkoffer-Knopf und den Rang, ab dem es gilt.
</ParamField>

Klicke auf **Änderungen übernehmen**, um zu speichern. Spieler sehen die Änderung sofort.

## Was wo zu sehen ist

| Dabei | Wo es zu sehen ist |
|---|---|
| Gewehre, Schrotflinten, MPs, Scharfschützengewehre, Maschinengewehre | Auf dem Rücken, bis zu der Anzahl unter **Langwaffen auf dem Rücken** |
| Die erste Pistole | Am rechten Oberschenkel |
| Weitere Pistolen, Nahkampfwaffen, Wurfwaffen | Nirgends, außer du gibst ihnen einen Platz |
| Ein Gegenstand mit einem Platz aus dem Gegenstands-Editor | Dort, wo du ihn eingestellt hast |

Zu sehen ist nur, was im eigenen Inventar des Spielers liegt. Waffen in einem Rucksack bleiben versteckt.

## Einem Gegenstand einen eigenen Platz am Körper geben

Jeder Gegenstand kann am Körper zu sehen sein, eine Waffe, um sie woanders hinzusetzen, oder ein normaler Gegenstand wie ein Funkgerät oder eine Tasche:

1. Öffne `/inventory` → **Gegenstände** und klicke auf den Gegenstand
2. Geh zum Tab **Welt**
3. Setze unter **Am Charakter sichtbar** den Haken bei **Am Körper zeigen**
4. Fülle **Prop-Modell** aus (zum Beispiel `prop_cs_hand_radio`), wähle **Wo** (Rücken, Brust, Gürtel, Rechter Oberschenkel, Linker Oberschenkel) und passe Position (in Metern) und Drehung (in Grad) an
5. Klicke auf **Vorschau**: dein eigener Charakter zeigt das Prop ein paar Sekunden lang
6. Klicke auf **Speichern**

<Note>
  Ein Gegenstand mit eigenem Platz folgt nicht mehr den Regeln für Rücken und Oberschenkel oben: er kommt immer dorthin, wo du ihn eingestellt hast, auch wenn er eine Waffe ist.
</Note>

## Tiere und deine eigenen Skripte

Spieler, deren Charakter ein Tier ist, zeigen nichts am Körper.

Um die Waffen eines Spielers aus einem anderen Skript zu verstecken, zum Beispiel während einer Zwischensequenz oder in einem Kleidungsladen, nutze den Export [Set weapons on body hidden](/de/jaksam-inventory/functions/client/set-weapons-on-body-hidden) auf dem Client oder [seine Server-Version](/de/jaksam-inventory/functions/server/set-weapons-on-body-hidden).

## Für Server, die aktualisieren

Die Funktion ist an, sobald die neue Version startet, mit 2 Langwaffen auf dem Rücken. Wenn dein Server Waffen schon mit einem anderen Script am Körper zeigt, entferne den Haken bei **Waffen und Ausrüstung am Körper zeigen**, damit Spieler sie nicht doppelt sehen.
