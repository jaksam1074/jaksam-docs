---
title: "Kurzschließen und Schlüssel suchen"
icon: "bolt"
description: "Ein Auto ohne Schlüssel starten: erst das Auto durchsuchen, dann mit einem Fortschrittsbalken oder einem Minispiel kurzschließen"
---

Ein Spieler, der auf dem Fahrersitz eines Autos sitzt, für das er **keine Schlüssel** hat, kann es nicht starten. Er hat zwei Möglichkeiten: im Auto **nach den Schlüsseln suchen** oder es **kurzschließen**.

## Für den Spieler

<Steps>
  <Step title="Setz dich auf den Fahrersitz">
    Das Auto muss stillstehen. Du siehst **Press [H] to search for keys**.
  </Step>
  <Step title="Such nach den Schlüsseln">
    Drück **H**. Nach ein paar Sekunden liest du **Keys found** oder **Keys not found**. Jedes Auto kann nur einmal durchsucht werden.
  </Step>
  <Step title="Kurzschließen">
    Keine Schlüssel? Jetzt siehst du **Drücke [H] für hotwire**. Drück **H** und schaff den Fortschrittsbalken oder das Minispiel. Wenn es klappt, springt der Motor an.
  </Step>
</Steps>

Du kannst das Kurzschließen mit **H** oder **F** abbrechen.

<Tip>
  Ziel mit einer Waffe auf den Fahrer eines fahrenden NPC-Autos, aus bis zu 10 m: der Fahrer steigt aus und rennt weg, und die Schlüssel bleiben im Auto. Wenn du dieses Auto durchsuchst, findest du sie immer.
</Tip>

In einem Auto gefundene Schlüssel sind **temporär**: sie funktionieren nach dem nächsten Serverneustart nicht mehr. Mit [Schlüssel als Items](/de/vehicles-keys/guides/keys-as-items) können sie ein Item werden.

### Die Minispiele

| Minispiel | So spielst du es |
|---|---|
| Fortschrittsbalken (kein Minispiel) | Warte, bis der Balken voll ist |
| Zündkabel | Zieh jedes lose Kabel mit der Maus zur Klemme seiner Farbe. Das erste falsche Kabel ist nur eine Warnung, beim zweiten scheitert der Versuch |
| Signal einfangen | Drück **Space**, um die Nadel 3 Mal im grünen Fenster zu stoppen. Ein Fehler und der Versuch scheitert |
| Geschicklichkeitstest | Drück **E**, wenn die Linie auf Blau ist |

Schwerere Autos geben weniger Zeit und kleinere Ziele. Nach einem gescheiterten Versuch musst du vielleicht warten, bevor du es nochmal versuchst: der Hinweis zeigt **Versuch es in 10 s erneut**.

<Note>
  Motorräder, Fahrräder und Züge muss man nie kurzschließen oder durchsuchen.
</Note>

## Für den Admin

Öffne `/vehiclekeys` > **Einstellungen**. Am schnellsten geht es mit einer [Diebstahl-Voreinstellung](/de/vehicles-keys/guides/theft-presets) oben auf der Seite: sie füllt alle Felder unten mit einem Klick aus.

### Kurzschließen

| Option | Was sie macht |
|---|---|
| Spieler müssen Autos ohne Schlüssel kurzschließen | Aus: jeder kann jedes Auto starten |
| Kurzschluss-Minispiel | Was der Spieler nach **H** spielt. Der Fortschrittsbalken ist das klassische Kurzschließen |
| Dauer vom kurzschließen (in Sekunden) | Länge des Fortschrittsbalkens |
| Erfolgschance beim Kurzschließen (%) | Mit dem Fortschrittsbalken die Chance, dass es am Ende klappt |
| Schwierigkeit nach Fahrzeugklasse | Leicht, Normal oder Schwer für jede Klasse. "Andere Klassen" gilt für jede nicht aufgeführte Klasse |
| Chance, dass ein Fehlversuch den Alarm auslöst (%) | Nur mit einem Minispiel |
| Sekunden, bis derselbe Spieler es an dem Auto erneut versuchen kann | Wartezeit nach einem gescheiterten Minispiel, 0 = keine Wartezeit |

Standardmäßig sind Sportwagen, Sportklassiker und Muscle-Cars **Normal**, Supersportwagen **Schwer** und der Rest **Leicht**. Dieselbe Schwierigkeit benutzen der Relay-Angriff, der Schlüssel-Programmierer und der Schlüssel-Emulator (wenn "Wie beim Kurzschließen" angehakt ist).

<Info>
  Ein Fehlversuch, der den Alarm auslöst: ein NPC-Auto lässt seine Alarmanlage los, und die Polizei kann informiert werden. Ein Spielerauto reagiert nur, wenn der Besitzer eine [Alarmanlage eingebaut](/de/vehicles-keys/guides/alarms) hat.
</Info>

### Schlüssel suchen

| Option | Was sie macht |
|---|---|
| Can search for keys | Zeigt den Hinweis **Press [H] to search for keys** |
| Chance, Schlüssel zu finden (%) | Die Chance, dass eine Suche die Schlüssel findet |
| Seconds to search for keys | Wie lange die Suche dauert |
| Driving NPCs flee away when aimed at | Wer auf einen NPC-Fahrer zielt, bringt ihn dazu, das Auto mit den Schlüsseln darin zu verlassen |

Autos von Spielern kann man nicht durchsuchen: ihre Schlüssel liegen nie darin.

### Dein eigenes Minispiel

Du kannst ein Minispiel aus einem anderen Script hinzufügen. Kopiere `vehicles_keys/client/minigames/_EXAMPLE_MINIGAME.lua`, benenne die Datei um und folge den Kommentaren oben in der Datei. Das neue Minispiel erscheint in der Liste **Kurzschluss-Minispiel**. Das Dateiformat ist dasselbe wie bei den Minispielen von Boosting Creator: eine Datei, die für das eine gemacht ist, funktioniert auch im anderen.

Um das Kurzschließen aus einem anderen Script kurz auszuschalten (zum Beispiel in einem Autohaus), sieh dir [Kurzschließen umschalten](/de/vehicles-keys/client/toggle-hotwiring) an.
