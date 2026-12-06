---
title: "Kleidung als Items"
icon: "shirt"
description: "Mach aus der Kleidung der Spieler Gegenstände, die sie anziehen, indem sie sie auf den Charakter ziehen"
---

Mit **Kleidung als Items** ist jedes Teil, das ein Charakter trägt, ein echter Gegenstand. Spieler sehen ihren Charakter zwischen den Inventarfenstern, die getragenen Teile daneben, und ziehen sich per Drag an.

<Frame>
  ![Kleidung als Items](/images/clothing-as-items.png)
</Frame>

## Einschalten

Öffne `/inventory` → **Einstellungen** → **Allgemein** → setze den Haken bei **Kleidung als Items** → **Änderungen übernehmen**.

Die Option ist **standardmäßig aus**. Ein Server, der aktualisiert, merkt also nichts, bis du sie einschaltest.

<Note>
  Wenn ein Charakter zum ersten Mal mit eingeschalteter Option spawnt, wird die für ihn gespeicherte Kleidung zu Gegenständen. Nichts geht verloren. Taschen und Westen werden nicht zu Gegenständen und bleiben, wie sie sind.
</Note>

## So nutzen es die Spieler

<CardGroup cols={2}>
  <Card title="Ein Teil anziehen" icon="arrow-right-to-bracket">
    Zieh eine Jacke, einen Hut oder Schuhe aus dem Inventar auf den Charakter.
  </Card>
  <Card title="Ein Teil ausziehen" icon="arrow-right-from-bracket">
    Zieh sein Symbol neben dem Charakter zurück ins Raster.
  </Card>
  <Card title="Outfit wechseln" icon="shirt">
    Leg einen **Outfit**-Gegenstand auf den Charakter: alle Teile darin werden auf einmal angezogen, und die Teile, die an diesen Stellen getragen wurden, kommen in dieses Outfit. Ein Outfit mit nur Hut und Brille wechselt nur diese zwei.
  </Card>
  <Card title="Ein Outfit erstellen" icon="box-open">
    Leg ein Kleidungsstück auf ein anderes, um ein Outfit zu erstellen (es belegt 2 x 2 Slots), und zieh dann weitere Kleidung hinein. Ein leeres Outfit kann man nicht anziehen.
  </Card>
</CardGroup>

Die Kamera zeigt den echten Charakter zu Fuß. In einem Fahrzeug, vor einer Wand, im Wasser oder wenn der Spieler die kompakte Ansicht wählt (Knopf unten rechts beim Charakter), erscheint stattdessen eine gezeichnete Figur, und alles funktioniert genauso. Die gewählte Ansicht wird für jeden Spieler gespeichert.

## Gut zu wissen

- Kleidung hat ein Gewicht und kann wie jeder Gegenstand gehandelt, gestohlen und verloren werden
- Ein Teil merkt sich den Körper, für den es gemacht wurde: eine Männerjacke kann ein weiblicher Charakter nicht tragen
- Kleidung aus einem Kleidungsladen wird zu Gegenständen, wenn der Spieler das nächste Mal das Inventar öffnet oder spawnt, und das Teil, das sie ersetzt, kommt in die Taschen
- Job-Uniformen aus einer Umkleide bleiben an: nur das Teil, das du bewegst, ändert sich
- Aktuell unterstützt: **skinchanger** mit **esx_skin** (ESX). Andere Kleidungsscripts funktionieren wie bisher, solange die Option aus ist
