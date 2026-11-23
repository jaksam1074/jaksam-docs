---
title: "Mehrfeldrige Gegenstände"
icon: "table-cells-large"
description: "Große Gegenstände wie Gewehre oder Werkzeugkisten mehr als ein Feld im Inventar belegen lassen"
---

Ein Gegenstand kann mehr als ein Feld des Rasters belegen: ein Gewehr 3 Felder breit, eine Werkzeugkiste 2 x 2. Spieler sehen einen großen Gegenstand über seinen Feldern, ziehen ihn an jeder Stelle und sehen vor dem Loslassen, wo er landet.

Größen gelten im Spielerinventar, in Kofferräumen, Handschuhfächern, Lagern und Rucksäcken. Shops, das Omnipack, Gegenstände am Boden und Mülltonnen zeigen weiterhin jeden Gegenstand als ein Feld.

## Eine Größe festlegen

### Im Spiel

1. Öffne `/inventory` und gehe zu **Gegenstände**
2. Klicke auf den Gegenstand, um ihn zu bearbeiten
3. Klicke unter **Größe im Raster** auf das Feld, an dem der Gegenstand endet: der farbige Bereich ab der linken oberen Ecke ist seine Größe
4. Klicke auf **Speichern**

1 x 1 ist ein normaler Gegenstand. Die Änderung gilt sofort, auch für Gegenstände, die Spieler bereits besitzen.

### In items.lua

Füge dem Gegenstand in `jaksam_inventory_data/items.lua` `size` hinzu:

```lua
['WEAPON_CARBINERIFLE'] = {
    label = 'Carbine Rifle',
    weight = 3.0,
    stackable = false,
    type = 'weapon',
    size = { w = 3, h = 1 }, -- 3 Felder breit, 1 Feld hoch
},
```

### Aus einem anderen Script

Auch `registerItem` akzeptiert `size`:

```lua
exports['jaksam_inventory']:registerItem('big_crate', {
    label = 'Big Crate',
    weight = 10.0,
    stackable = false,
    size = { w = 2, h = 2 },
})
```

## Wie es sich spielt

- **Ziehen**: der Gegenstand landet mit seinem linken oberen Feld dort, wo das linke obere Feld des gezogenen Gegenstands ist, der Teil unter dem Mauszeiger bleibt also darunter
- **Vorschau**: beim Ziehen zeigt ein grüner Bereich, wohin der Gegenstand käme, ein roter, dass er dort nicht passt
- **Auf einem großen Gegenstand ablegen**: jedes seiner Felder wirkt wie der Gegenstand selbst, zum Stapeln, Tauschen, Einlegen in einen Rucksack oder Anbringen eines Waffenaufsatzes
- **Tauschen**: zwei Gegenstände tauschen nur, wenn jeder dort passt, wo der andere war
- **Hotbar**: ein großer Gegenstand in der ersten Reihe des Spielerinventars funktioniert mit der Hotbar-Taste seines linken oberen Feldes, die Tasten der anderen Felder, die er belegt, bleiben leer
- **Gewicht**: zählt wie bisher, die Größe ist eine zusätzliche Grenze

## Gut zu wissen

- **Größe später ändern**: Gegenstände, die nicht mehr passen, ziehen von selbst an den ersten freien Platz. Ist kein Platz frei, bleiben sie als ein Feld in ihrem Slot und werden nie gelöscht, bis der Spieler sie auf einen freien Bereich zieht
- **Grenzen**: ein Gegenstand ist höchstens so breit wie das Raster (5 Felder). Gegenstände drehen sich nicht
- **Kleine Inventare**: ein Gegenstand passt nur in ein Inventar mit genug Reihen. Ein Rucksack mit 4 Slots oder ein Motorradkofferraum mit 5 hat eine Reihe, dort passt nichts, das höher als 1 ist: gib ihnen mehr Slots oder halte solche Gegenstände 1 hoch
- **Für Entwickler**: ein Gegenstand wird weiterhin in einem Slot gespeichert, seinem linken oberen Feld, Exports liefern also dieselben Daten wie bisher. `canCarryItem` zählt den freien Platz für die ganze Größe, und `addItem` mit einem Slot, in den der Gegenstand nicht passt, legt ihn an den ersten Platz, an dem er passt
