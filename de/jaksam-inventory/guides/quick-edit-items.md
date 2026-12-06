---
title: "Gegenstände schnell bearbeiten"
icon: "table-cells"
description: "Gewichte, Stapel, Seltenheit und Namen vieler Gegenstände auf einmal bearbeiten, wie in einer Tabelle"
---

Der Tab **Gegenstände** von `/inventory` hat zwei Ansichten: **Durchsuchen**, das einen Gegenstand nach dem anderen öffnet, und **Schnellbearbeitung**, eine Tabelle, die du direkt bearbeitest.

<Frame>
  ![Die Tabelle Schnellbearbeitung im Tab Gegenstände](/images/quick-edit-items.jpg)
</Frame>

## Bearbeiten

- Klick auf eine Zelle und tippe. **Enter** und die Pfeiltasten wechseln zwischen den Zellen, **Esc** setzt den gespeicherten Wert zurück
- Geänderte Zellen werden hervorgehoben. Falsche Werte (ein Wort in einem Gewicht) werden rot und blockieren das Speichern, bis du sie korrigierst
- Markiere links Zeilen (Umschalt+Klick markiert einen Bereich), geh auf eine Zelle und klick auf **Ausgewählte Zeilen füllen**: ihr Wert kommt in dieselbe Spalte jeder markierten Zeile
- Füge aus Excel oder Google Sheets kopierte Zellen in eine Zelle ein, um die Zeilen darunter zu füllen (oder nur die markierten), auch mehrere Spalten auf einmal. Die Zeilen werden nach Position gefüllt, nicht nach ID: halte sie in derselben Reihenfolge wie die Tabelle
- **Tabelle kopieren** kopiert die Zeilen, die du siehst, um sie in eine Tabellenkalkulation einzufügen

## Speichern

**Änderungen speichern** schreibt alle Änderungen auf einmal (der Knopf zählt die geänderten Gegenstände, zum Beispiel "3 Änderungen speichern"), mit einer Sicherung deiner Gegenstandsdatei, und Spieler sehen die neuen Werte sofort. Ist ein Wert falsch, wird nichts gespeichert. **Änderungen verwerfen** wirft nach einer Rückfrage alle nicht gespeicherten Änderungen weg.

Spalten: Name, Gewicht, stapelbar, maximal pro Slot, Seltenheit, schließt das Inventar, Größe im Raster, Ablauf. Bild, ID und Typ sind nur lesbar, alles andere bleibt im Gegenstands-Editor. Gegenstände, die ein anderes Script erstellt hat, sind ausgegraut und können hier nicht bearbeitet werden.
