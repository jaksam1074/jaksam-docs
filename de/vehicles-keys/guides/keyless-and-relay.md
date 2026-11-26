---
title: "Keyless-Zugang und Relay-Angriff"
icon: "tower-broadcast"
description: "Autos, die am Türgriff öffnen und sich selbst abschließen, das Relay-Gerät, das ihr Signal stiehlt, und der Signalblocker, der davor schützt"
---

Mit dem **Keyless-Zugang** funktionieren manche Autos wie ein modernes Auto: der Besitzer öffnet sie am Türgriff, und sie schließen sich selbst ab, wenn er weggeht. Der **Relay-Angriff** ist die Antwort der Diebe: ein Gerät, das das Schlüsselsignal eines Keyless-Autos abfängt. Der **Signalblocker** schützt den Besitzer.

Beides ist **standardmäßig aus**.

## Keyless-Zugang

### Für den Spieler

- Geh zu deinem Keyless-Auto und drück **F** am Türgriff: es geht auf und du steigst ein. Du liest "Mit deinem Keyless-Schlüssel geöffnet"
- Steig aus und geh weg: nach ein paar Sekunden und ein paar Metern schließt es sich selbst ab. Du liest "Selbst abgeschlossen: du bist weggegangen (Keyless)"
- Es schließt sich nicht ab, wenn noch jemand drin sitzt oder eine Tür offen ist. Du liest "Nicht von selbst abgeschlossen: eine Tür ist offen"
- Deine Fernbedienung zeigt bei diesen Autos das Abzeichen **Keyless**
- Soll es sich nicht selbst abschließen? Öffne die Fernbedienung, drück das Zahnrad und entferne den Haken bei **Selbst abschließen, wenn ich weggehe (Keyless-Autos)**

**U** und die Fernbedienung funktionieren bei Keyless-Autos wie gewohnt.

### Für den Admin

Öffne `/vehiclekeys` > **Einstellungen** > **Keyless-Zugang**.

| Option | Was sie macht |
|---|---|
| Autos der angehakten Klassen öffnen am Türgriff und schließen sich selbst ab | Schaltet den Keyless-Zugang ein |
| Fahrzeugklassen mit Keyless-Zugang | Nur Autos der angehakten Klassen haben ihn. **Sportwagen + Supersportwagen** und **Alle Autos** haken sie mit einem Klick an |
| Entfernung, die es abschließt (Meter) | Wie weit der Fahrer weggehen muss, standardmäßig 8 m |
| Sekunden nach dem Aussteigen, bevor es abschließen kann | Standardmäßig 3 s |

## Relay-Angriff

Nur Autos mit **Keyless-Zugang** können abgefangen werden. Der Keyless-Zugang muss an sein, sonst fängt das Relay nichts.

### Für den Dieb

<Steps>
  <Step title="Schalte das Gerät ein">
    Benutze das **Relay-Gerät** (`key_relay`) aus deinem Inventar. Eine Karte zeigt "Relay lauscht", die übrige Zeit und "Keyless-Autos in Reichweite".
  </Step>
  <Step title="Warte in der Nähe eines Besitzers">
    Bleib in Reichweite (standardmäßig 25 m) eines Keyless-Autos. Wenn sein Besitzer es ab- oder aufschließt, egal wie (Schlüssel, Fernbedienung, Türgriff oder Weggehen), kommt das Signal an.
  </Step>
  <Step title="Fang das Signal ein">
    Ein Minispiel startet. Beim Standard-Minispiel drückst du **Space**, um die Nadel 3 Mal im grünen Fenster zu stoppen.
  </Step>
  <Step title="Fahr weg">
    Du liest "Signal abgefangen: du hast die Schlüssel von ... für 10 Min.". Wenn die Minuten um sind, funktionieren die Schlüssel nicht mehr.
  </Step>
</Steps>

Benutze das Gerät erneut, um es auszuschalten. Nach einer Benutzung braucht es etwas Zeit, bis es wieder funktioniert.

### Für den Besitzer

- Der Besitzer liest vielleicht **"Dein Schlüssel verhält sich seltsam"**, wenn ein Dieb es versucht (standardmäßig mit 30 % Chance)
- Wer einen **Signalblocker** (`signal_blocker`) im Inventar hat, ist bei jedem Ab- und Aufschließen geschützt. Mehr braucht es nicht: du musst ihn nicht benutzen
- Die abgefangenen Schlüssel sind temporär: sie hören von selbst auf zu funktionieren, nach den Minuten, die der Admin eingestellt hat

### Für den Admin

Öffne `/vehiclekeys` > **Einstellungen** > **Relay-Angriff**.

| Option | Was sie macht |
|---|---|
| Diebe können mit einem Relay-Gerät das Signal von Keyless-Autos abfangen | Schaltet den Relay-Angriff ein |
| Name des Geräts | Standardmäßig `key_relay` |
| Name des Blockers | Standardmäßig `signal_blocker`. Leer: niemand ist geschützt |
| Minispiel | Das Minispiel, das zum Abfangen des Signals gespielt wird |
| Sekunden Wartezeit | Wie lange das Gerät nach einer Benutzung lauscht, standardmäßig 60 s |
| Reichweite (Meter) | So nah muss der Dieb am Besitzer und am Auto sein, standardmäßig 25 m |
| Minuten, die die abgefangenen Schlüssel funktionieren | Standardmäßig 10 Min. |
| Sekunden, bis das Gerät wieder funktioniert | Standardmäßig 120 s, gezählt ab dem Einschalten |
| Chance, dass der Besitzer es merkt (%) | Standardmäßig 30 % |
| Benötigte Polizei online | Standardmäßig 0 |
| Das Gerät verbraucht sich nach einer Benutzung | Standardmäßig aus |
| Auch Autos von Spielern können abgefangen werden | Standardmäßig an. Aus: nur Autos ohne Besitzer |

Beide Items stehen unter [Installation > Items](/de/vehicles-keys/installation#items) und müssen mit denselben Namen in deinem Inventar existieren.

<Info>
  Die Schwierigkeit des Minispiels folgt **Schwierigkeit nach Fahrzeugklasse** unter **Kurzschließen**: ein Supersportwagen ist schwerer abzufangen als eine Limousine.
</Info>
