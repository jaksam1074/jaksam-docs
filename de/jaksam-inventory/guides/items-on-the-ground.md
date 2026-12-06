---
title: "Echte Gegenstände am Boden"
icon: "box-open"
description: "Fallen gelassene Gegenstände liegen als sie selbst am Boden: eine Pistole ist eine Pistole, ein Burger ist ein Burger"
---

Lässt ein Spieler eine Pistole fallen, liegt eine Pistole am Boden statt der üblichen Kiste. Auch geworfene Gegenstände landen als sie selbst. Spieler heben sie genau wie bisher auf.

<Frame>
  ![Eine fallen gelassene Pistole am Boden](/images/item-on-ground.jpg)
</Frame>

<Note>
  **Aus auf Servern, die aktualisieren, an bei Neuinstallationen.** Ein Server, der aktualisiert, behält die Kiste, bis du die Option einschaltest.
</Note>

## Einschalten

Öffne `/inventory` → **Einstellungen** → **Bodenbehälter**:

<ParamField path="Gegenstand am Boden zeigen" type="Kontrollkästchen" default="an bei Neuinstallationen">
  Ein Bodenbehälter mit nur einer Art von Gegenstand zeigt diesen Gegenstand statt der Kiste.
</ParamField>

<ParamField path="Gemischte Bodenbehälter zeigen ihren schwersten Gegenstand" type="Kontrollkästchen" default="aus">
  Ein Bodenbehälter mit verschiedenen Gegenständen zeigt den schwersten. Ist die Option aus, bleibt es die Kiste.
</ParamField>

Klicke auf **Änderungen übernehmen**. Neue Bodenbehälter nutzen das neue Aussehen, und ein Bodenbehälter wechselt sein Modell, wenn sich sein Inhalt ändert: nimm die Pistole aus einem gemischten Bodenbehälter, und er kann zu dem Gegenstand werden, der darin übrig bleibt.

## Welches Modell genutzt wird

| Gegenstand | Modell am Boden |
|---|---|
| Waffen | Die Waffe selbst, nichts einzustellen |
| Gegenstände mit einem **Modell am Boden** | Dieses Prop |
| Gegenstände ohne | Die Kiste aus **Einstellungen** → **Bodenbehälter** → **Modell** |

## Das Modell eines Gegenstands festlegen

1. Öffne `/inventory` → **Gegenstände** und klicke auf den Gegenstand
2. Geh zum Tab **Welt**
3. Schreib einen Prop-Namen in **Modell am Boden**, zum Beispiel `prop_cs_burger_01`
4. Klicke auf **Speichern**

Lass das Feld leer, damit dieser Gegenstand die Kiste behält.

## Gut zu wissen

- Nur das Aussehen ändert sich: es bleibt ein Bodenbehälter, der wie bisher geöffnet und getreten wird
- Der Gegenstand liegt flach auf dem Boden, auch unter einem Dach
- Ein Prop-Name, den es im Spiel nicht gibt, zeigt die Kiste, nichts geht kaputt
- Waffen nutzen immer ihr eigenes Modell: **Modell am Boden** ist für die anderen Gegenstände
- Ist die Option aus, kehrt jeder Bodenbehälter sofort zur Kiste zurück
