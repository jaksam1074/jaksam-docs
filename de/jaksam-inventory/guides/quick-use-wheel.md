---
title: "Schnellnutzungsrad"
icon: "burger"
description: "Spieler essen, trinken und heilen sich über ein Rad, ohne das Inventar zu öffnen"
---

Spieler halten eine Taste, zeigen auf einen Burger, ein Wasser oder einen Verband und lassen los: der Gegenstand wird mit seiner normalen Animation, Fortschrittsleiste und Abklingzeit benutzt, als hätten sie seine Hotbar-Taste gedrückt. Jeder Gegenstand erscheint einmal, mit der Anzahl, die der Spieler dabeihat.

<Frame>
  ![Das Schnellnutzungsrad mit Wasser, Brot, einem Verband und einem Medkit](/images/quick-use-wheel.jpg)
</Frame>

## Wie Spieler es öffnen

<CardGroup cols={2}>
  <Card title="Eine eigene Taste" icon="keyboard">
    Unter **Pausenmenü** → **Einstellungen** → **Tastenbelegung** → **FiveM** legen Spieler eine Taste auf **Schnellrad (halten): essen, trinken, heilen** und halten sie. Es gibt keine Standardtaste, so bekommt niemand eine neue Belegung, um die er nicht gebeten hat.
  </Card>
  <Card title="Im Waffenrad" icon="circle-dot">
    Mit dem eigenen Waffenrad (**Einstellungen** → **Waffen** → **Waffenrad aktivieren**) hat das Rad einen zweiten Tab: Spieler halten die Taste des Waffenrads und drücken **Q** oder **E**, um zwischen Waffen und Gegenständen zu wechseln. Das Rad öffnet sich wieder auf dem zuletzt genutzten Tab, und auf den Gegenständen, wenn der Spieler keine Waffe hat.
  </Card>
</CardGroup>

Das Rad öffnet sich nicht, solange das Inventar offen ist oder der Spieler das Inventar nicht benutzen kann (tot, gefesselt oder von einem anderen Script blockiert).

## Festlegen, was erscheint

Öffne `/inventory` → **Einstellungen** → **Schnellnutzungsrad**:

<ParamField path="Schnellnutzungsrad aktivieren" type="Kontrollkästchen" default="an">
  Ist die Option aus, macht die Taste nichts und das Waffenrad hat keinen Tab für Gegenstände.
</ParamField>

<ParamField path="Essen, Getränke und Heilung von selbst hinzufügen" type="Kontrollkästchen" default="an">
  Jeder Gegenstand, der Hunger, Durst oder Gesundheit ändert oder beim Benutzen eine Animation abspielt. Waffen, Munition und Taschen werden nie hinzugefügt.
</ParamField>

<ParamField path="Höchstens so viele Gegenstände im Rad (1 bis 12)" type="Zahl" default="8">
  Die Gegenstände, die im Inventar zuerst kommen, bekommen die Plätze.
</ParamField>

<ParamField path="Auch im Rad, wenn dabei" type="Gegenstandsliste" default="water, medkit, armour">
  Diese Gegenstände erscheinen, wenn der Spieler sie dabeihat, auch ohne Nutzungseffekt, zum Beispiel Gegenstände, die ein anderes Script nutzbar macht. Klicke auf **Gegenstand hinzufügen**, um einen hinzuzufügen.
</ParamField>

Klicke auf **Änderungen übernehmen**. Ein Spieler, der nichts Passendes dabeihat, sieht "Nichts zum Essen, Trinken oder Heilen".

## Für Server, die aktualisieren

Das Rad ist an, sobald die neue Version startet, aber niemand merkt es, bis er eine Taste belegt oder das Waffenrad öffnet. Um es ganz auszublenden, entferne den Haken bei **Schnellnutzungsrad aktivieren**.
