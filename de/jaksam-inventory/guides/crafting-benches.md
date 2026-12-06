---
title: "Werkbänke"
icon: "hammer"
description: "Stell Werkbänke auf, an denen Spieler nach Rezepten herstellen, mit Bauplänen, Werkzeugen und einer Warteschlange"
---

An Werkbänken machen Spieler aus Materialien Waffen, Essen oder Werkzeuge, an einem Ort, den du wählst. Herstellungen kommen in eine Warteschlange: Spieler können weggehen und die Ergebnisse später abholen, auch nach einem Serverneustart.

<Frame>
  ![Eine Waffenwerkbank mit ihren Rezepten, der Warteschlange und der Ausgabe](/images/crafting-benches.jpg)
</Frame>

## Eine Werkbank erstellen

<Steps>
  <Step title="Den Tab Crafting öffnen">
    `/inventory` → **Crafting** → **Werkbank erstellen**, oder **Vorlage hinzufügen** für eine fertige Werkbank (Gunsmith bench, Kitchen oder Mechanic bench): der Editor öffnet sich ausgefüllt, nur der Ort fehlt noch.
  </Step>
  <Step title="Aufstellen">
    Füge im Tab **Allgemein** mindestens eine Koordinate hinzu: **Hier hinzufügen, wo ich stehe** nimmt deine Position, **Koordinaten wählen** in einer Zeile platziert sie in der Welt. Wähle unter **Was an der Werkbank steht** nichts (nur der Marker), ein Objekt oder einen Ped.
  </Step>
  <Step title="Rezepte hinzufügen">
    Wähle im Tab **Rezepte** für jedes Rezept den hergestellten Gegenstand und die **Hergestellte Menge**, die Zutaten, die Zeit und, wenn du willst, eine Kategorie und einen Bauplan.
  </Step>
  <Step title="Speichern">
    Klicke auf **Erstellen**. Die Werkbank erscheint sofort im Spiel, ohne Neustart.
  </Step>
</Steps>

## Rezepte

| Option | Was sie macht |
|---|---|
| Zutaten | Werden genommen, wenn die Herstellung in die Warteschlange kommt, für jede Herstellung in der Warteschlange. Wird eine Herstellung abgebrochen, gibt es sie zurück |
| **Werkzeug, bleibt** | Die Zutat bleibt im Inventar und verliert den eingestellten **Haltbarkeitsverlust pro Herstellung (%)** |
| **Zeit (Sekunden)** | Wie lange eine Herstellung dauert. Eine Herstellung macht die **Hergestellte Menge**, Herstellungen laufen nacheinander |
| Bauplan | Das Rezept bleibt gesperrt, bis der Spieler diesen Gegenstand dabeihat |

Baupläne sind Gegenstände vom Typ `blueprint`. Trag `uses` in ihre Metadaten ein, um festzulegen, für wie viele Herstellungen sie reichen, ohne `uses` werden sie nie aufgebraucht. Oder schalte **Einstellungen** → **Crafting** → **Baupläne lehren das Rezept bei Benutzung** ein: ein Bauplan, der aus dem Inventar benutzt wird, schaltet dann sein Rezept für diesen Charakter für immer frei und wird verbraucht.

## An der Werkbank

Spieler drücken **E** an der Werkbank (oder nutzen **Werkbank benutzen** mit ox_target oder qb-target, wenn die Werkbank ein Objekt oder einen Ped hat): sie sehen die Rezeptliste, die Zutaten, die sie haben und brauchen, eine Menge, **Herstellen** und die Warteschlange. Fertige Gegenstände warten in der Ausgabe der Werkbank, die für jeden Charakter eigen ist. Ist die Ausgabe voll, warten die nächsten Herstellungen, bis Spieler Gegenstände herausnehmen.

## Einschränkungen

Der Tab **Zugang** beschränkt eine Werkbank auf **Job-beschränkt** oder **Gang-beschränkt** (standardmäßig **Öffentlich**). Der Server prüft Abstand, Job und Gang bei jeder Herstellung.

## Gut zu wissen

- **Einstellungen** → **Crafting** → **Werkbänke** schaltet alle Werkbänke aus, ohne etwas zu löschen
- Wird eine Werkbank gelöscht, gibt es die Zutaten der Herstellungen in der Warteschlange zurück, aber die Gegenstände, die in ihren Ausgaben warten, gehen verloren
- **Ausgabe-Slots** (Standard 20) legt die Größe der Ausgabe jedes Spielers fest

## Für Entwickler

Registriere die Server-Hooks mit `exports['jaksam_inventory']:registerHook(name, function(payload) ... end)`:

- `onPreCraft` läuft, bevor etwas genommen wird. Gib `false` zurück (und optional eine Nachricht), um abzubrechen. Der Payload hat `playerId`, `identifier`, `benchId`, `recipeId`, `itemName`, `amount` (Herstellungen in der Warteschlange), `outputAmount` und `inventoryId`
- `onPostCraft` läuft einmal pro fertiger Herstellung, wenn sie in der Ausgabe landet, auch wenn der Spieler offline ist (`playerId` ist dann nil). Der Payload hat `identifier`, `benchId`, `recipeId`, `itemName`, `amount` (die Hergestellte Menge) und `inventoryId` (die Ausgabe)
