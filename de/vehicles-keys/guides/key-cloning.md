---
title: "Schlüssel kopieren"
icon: "clone"
description: "Diebe kopieren den Schlüssel eines Autos mit einem Schlüssel-Programmierer auf einen Rohling, und Besitzer machen die Kopien mit Schloss wechseln nutzlos"
---

Beim **Schlüssel kopieren** steckt ein Dieb, der in einem Auto sitzt, einen **Schlüssel-Programmierer** unter dem Armaturenbrett an und schreibt den Code des Autos auf einen **Rohling**. Die Kopie funktioniert wie ein echter Schlüssel, auch Tage später, **bis der Besitzer das Schloss wechselt**.

Es ist **standardmäßig aus**.

## Für den Dieb

<Steps>
  <Step title="Besorg dir das Werkzeug">
    Du brauchst einen **Schlüssel-Programmierer** (`key_programmer`) und einen **Rohling** (`blank_key`).
  </Step>
  <Step title="Setz dich auf den Fahrersitz">
    Das Auto muss stillstehen.
  </Step>
  <Step title="Benutze den Programmierer">
    Benutze den Schlüssel-Programmierer aus deinem Inventar. Das Minispiel öffnet sich.
  </Step>
  <Step title="Spiel die 3 Schritte">
    1. **ANSTECKEN**: mit **W A S D** bewegst du dich unter dem Armaturenbrett, um den Anschluss zu finden. Das Licht blinkt schneller, wenn du nah dran bist. Halte **E** zum Anstecken
    2. **LESEN**: mit **A** und **D** stellst du ein, bis die Welle sauber ist. Halte **E** zum Lesen
    3. **SCHREIBEN**: der Code, den du schreiben musst, steht auf dem Bildschirm. Mit **W** und **S** wählst du jedes Zeichen, **E** schreibt es auf den Chip, ein Zeichen nach dem anderen
  </Step>
  <Step title="Nimm die Kopie">
    Du liest "Schlüssel kopiert: du hast jetzt eine Kopie von ...". Der Rohling wird verbraucht.
  </Step>
</Steps>

Wie lange die Kopie funktioniert:

| Auto | Die Kopie funktioniert |
|---|---|
| Ein Auto, das einem Spieler gehört | Auch nach einem Neustart, bis der Besitzer **Schloss wechseln** benutzt |
| Ein Auto ohne Besitzer | Bis zum nächsten Serverneustart |

Mit [Schlüssel als Items](/de/vehicles-keys/guides/keys-as-items) ist die Kopie ein Schlüssel-Item, und seine Beschreibung sagt, dass es eine programmierte Kopie ist.

### Wenn es scheitert

- Ein falsches Zeichen kostet nur Zeit ("Falsches Zeichen, brenn es nochmal"). Bei **schweren** Autos lässt ein falsches Zeichen oder ein verlorenes Signal des Autos beim Lesen die Kopie scheitern
- Wenn die Zeit abläuft, scheitert die Kopie immer
- **Der Rohling geht nicht verloren**, wenn eine Kopie scheitert
- Nach einem gescheiterten Versuch sperrt der Bordcomputer des Autos eine Zeit lang alle aus: "der Bordcomputer hat dich für 60 s ausgesperrt"
- Ein gescheiterter Versuch kann den Alarm auslösen
- Nach ein paar gescheiterten Versuchen am selben Auto (standardmäßig 3) wird das Minispiel zu einem Fortschrittsbalken

### Wenn er nicht funktioniert

| Nachricht | Warum |
|---|---|
| Setz dich auf den Fahrersitz, um den Schlüssel zu kopieren | Benutze ihn vom Fahrersitz aus |
| Halte zuerst das Auto an | Das Auto fährt |
| Der Schlüssel dieser Art von Auto kann nicht kopiert werden | Der Admin hat diese Fahrzeugklasse nicht angehakt |
| Job-Fahrzeuge können nicht kopiert werden | Die Schlüssel von [Job-Fahrzeugen](/de/vehicles-keys/guides/job-vehicles) kann man nie kopieren |
| Schlüssel von Spielerautos können hier nicht kopiert werden | Der Server erlaubt nur Autos ohne Besitzer |
| Hier können nur Schlüssel von Spielerautos kopiert werden | Der Server erlaubt nur Autos, die Spielern gehören |
| Du hast den Schlüssel dieses Autos schon | Es ist dein Auto |
| Du brauchst einen Rohling, um die Kopie darauf zu schreiben | Kein `blank_key` in deinem Inventar |
| Nicht genug Polizei in der Stadt dafür | Der Server braucht mehr Polizei online |

## Für den Besitzer

Wenn dein Auto eine [Alarmanlage](/de/vehicles-keys/guides/alarms) der Stufe hat, die der Admin gewählt hat (standardmäßig ab Stufe 2), wirst du gewarnt, während jemand eine Kopie programmiert:

- Eine Nachricht: "Deine Alarmanlage hat jemanden erwischt, der einen Schlüssel für ... programmiert. Wechsle das Schloss, damit jede Kopie nutzlos wird"
- Eine Markierung auf der Karte, wo das Auto steht
- In deiner Schlüsselliste zeigt der Schlüssel **copied?** und den Tag und die Uhrzeit der Warnung

<Steps>
  <Step title="Öffne die Schlüsselliste">
    Drück **,** und klick auf den Schlüssel deines Autos.
  </Step>
  <Step title="Wechsle das Schloss">
    Klick auf **Schloss austauschen und alle Kopien zurücknehmen** und dann auf **Schloss wechseln**.
  </Step>
</Steps>

Jede Kopie funktioniert nicht mehr, die Warnung verschwindet, und dein eigener Schlüssel funktioniert weiter. Siehe [Fernbedienung und Schlüsselliste](/de/vehicles-keys/guides/remote-and-keys-list#schloss-wechseln).

## Für den Admin

Öffne `/vehiclekeys` > **Einstellungen** > **Schlüssel kopieren** und setz den Haken bei **Diebe können mit einem Schlüssel-Programmierer den Schlüssel eines Autos auf einen Rohling kopieren**. Füge die Items `key_programmer` und `blank_key` zu deinem Inventar hinzu, siehe [Installation > Items](/de/vehicles-keys/installation#items).

### Fertige Einstellungen

| Einstellung | Was sie macht |
|---|---|
| **Leicht** | Jedes Straßenauto, kein Alarm bei einem Fehlversuch, 15 s Sperre |
| **Ausgewogen** | Sport- und Supersportwagen von allen, 25 % Alarmchance, 60 s Sperre. Das sind die Standardwerte |
| **Selten und riskant** | Nur Supersportwagen von Spielern, auch der Programmierer wird verbraucht, 2 Polizisten online nötig, 60 % Alarmchance |

Eine Einstellung füllt alle Felder unten aus, du kannst jedes davon trotzdem ändern. Die Anzeige **Now:** sagt dir, zu welcher deine Felder passen.

### Optionen

| Option | Was sie macht |
|---|---|
| Name des Programmierers | Standardmäßig `key_programmer` |
| Name des Rohlings | Standardmäßig `blank_key` |
| Welche Autos | Autos von Spielern und Autos ohne Besitzer, nur Autos von Spielern oder nur Autos ohne Besitzer |
| Spielweise | Das Minispiel des Schlüssel-Programmierers oder nur ein Fortschrittsbalken |
| Fehlversuche, bevor es zum Balken wird | Standardmäßig 3 |
| Sekunden des Balkens | Standardmäßig 10 |
| Chance, dass ein Fehlversuch den Alarm auslöst (%) | Standardmäßig 25 % |
| Sekunden, die ein Fehlversuch das Auto sperrt | Standardmäßig 60 s |
| Benötigte Polizei online | Standardmäßig 0 |
| Der Besitzer wird gewarnt | Nie, oder ab Alarmstufe 2, 3 oder 4. Standardmäßig ab Stufe 2 |
| Der Programmierer wird zusammen mit dem Rohling verbraucht | Standardmäßig aus. Der Rohling wird immer verbraucht |
| Fahrzeugklassen, deren Schlüssel kopiert werden können | Standardmäßig Sportwagen und Supersportwagen. Abkürzungen: **Wie beim Keyless-Zugang**, **Super only**, **Sportwagen + Supersportwagen**, **Alle Autos** |
