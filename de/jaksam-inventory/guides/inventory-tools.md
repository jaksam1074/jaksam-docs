---
title: "Aufräumen, Einlagern, Alles nehmen und Rucksack-Vorschau"
icon: "wand-magic-sparkles"
description: "Werkzeuge mit einem Klick in den Inventarfenstern und die Vorschau des Rucksackinhalts"
---

Vier kleine Werkzeuge, die Spielern viel Ziehen ersparen. Alle sind **standardmäßig an** und lassen sich einzeln unter `/inventory` → **Einstellungen** → **Allgemein** ausschalten.

| Option unter Einstellungen → Allgemein | Standard |
|---|---|
| **Inhalt von Behältergegenständen beim Darüberfahren zeigen** | An |
| **Einlagern-Knopf an Lagern und Kofferräumen** | An |
| **Alles-nehmen-Knopf bei Beute** | An |
| **Aufräumen-Knopf an Rastern** | An |
| **Aufräumen, um Platz für neue Gegenstände zu machen** | Aus |

## Rucksack-Vorschau

Fährst du mit der Maus über einen Rucksack, eine Geldbörse, einen Werkzeugkasten oder einen anderen Behältergegenstand, siehst du die Symbole des Inhalts und sein Gewicht, ohne ihn zu öffnen.

<Frame>
  ![Fährt man über einen Rucksack, sieht man, was darin ist](/images/backpack-preview.jpg)
</Frame>

## Gleiche einlagern

Bei Lagern, Kofferräumen, Handschuhfächern, Rucksäcken, Bodenbehältern und Müllcontainern legt der Einlagern-Knopf jeden Gegenstand, den du trägst und den das andere Inventar schon hat, auf dessen Stapel. Die Hotbar-Reihe, die Waffe in der Hand, die getragene Panzerweste, Geld und Rucksäcke bleiben immer bei dir.

## Alles nehmen

Legt alles aus einem Bodenbehälter, einem Müllcontainer, einem Kofferraum, einem Handschuhfach, einem Lager oder einem Rucksack in dein Inventar, bis Gewicht oder Platz ausgehen. Danach sagt es dir, wie viele Gegenstände übrig sind. Gegenstände, die noch durch eine Durchsuchung oder einen Müllcontainer versteckt sind, werden nie genommen.

Durchsuchte Spieler sind standardmäßig ausgenommen, damit Überfälle ihr Tempo behalten. Um es zu erlauben, füge `"player"` zu `shared.quickActions.takeAllTypes` in `jaksam_inventory_data/current_config.json` hinzu.

## Aufräumen

Der Aufräumen-Knopf packt dein eigenes Inventar, einen Kofferraum, ein Handschuhfach, ein Lager oder einen Rucksack neu: gleiche Stapel werden zusammengefasst, die größten Gegenstände kommen zuerst und der freie Platz landet in einem Block, damit eine lange Waffe wieder passt. Die Hotbar-Reihe, die Waffe in der Hand und Slots mit eigenen Regeln bewegen sich nie.

**Aufräumen, um Platz für neue Gegenstände zu machen**: fügt ein Kauf, eine Übergabe oder ein Script einen Gegenstand hinzu, der erst nach dem Neupacken passt, räumt sich das Inventar vorher selbst auf, und jede Waffe bleibt, wo sie ist. Das funktioniert nur, solange **Aufräumen-Knopf an Rastern** an ist.
