---
title: "Schlüssel-Emulator"
icon: "walkie-talkie"
description: "Ein Gerät für Diebe, das ein abgeschlossenes Auto öffnet, ohne die Scheibe einzuschlagen, mit einem Minispiel in drei Schritten"
---

Der **Schlüssel-Emulator** ist ein Handgerät für Diebe. Neben einem abgeschlossenen Auto benutzt, startet er ein kurzes Minispiel, und wenn es klappt, gehen die Türen mit dem üblichen Blinken und Piepen auf, **ohne eingeschlagene Scheibe**. Das Auto muss danach noch [kurzgeschlossen](/de/vehicles-keys/guides/hotwire-and-search) werden.

Er ist **standardmäßig aus**.

## Für den Dieb

<Steps>
  <Step title="Stell dich neben ein abgeschlossenes Auto">
    Zu Fuß, neben eine Tür. Das Auto muss abgeschlossen sein.
  </Step>
  <Step title="Benutze den Emulator">
    Benutze den **Schlüssel-Emulator** (`key_emulator`) aus deinem Inventar. Das Minispiel öffnet sich.
  </Step>
  <Step title="Spiel die 3 Schritte">
    1. **EINSTELLEN**: mit **A** und **D** stellst du dich auf das Auto ein. Halte **E**, wenn das Signal voll ist
    2. **ANGLEICHEN**: mit **W** und **S** schiebst du deine Antwort auf die Welle des Autos (bei schweren Autos streckst du sie auch mit **A** und **D**). Halte **E** zum Senden
    3. **SENDEN**: deine Antwort geht an das Auto
  </Step>
  <Step title="Steig ein">
    Du liest "Das Auto hat den Code angenommen: Türen offen". Jetzt schließ es kurz.
  </Step>
</Steps>

Was dir das Minispiel sagen kann:

| Nachricht | Bedeutung |
|---|---|
| Keine Antwort: ein anderes Auto | Du hast das falsche Signal eingestellt, stell weiter ein |
| Das Auto hat die Antwort abgelehnt | Die Wellen haben nicht übereingestimmt |
| Das Auto ist wieder eingeschlafen | Die Zeit ist abgelaufen |

Nach einem Fehler versuchst du es sofort nochmal. Nach ein paar Fehlern (standardmäßig 3) wird das Minispiel zu einem einfachen Fortschrittsbalken, damit niemand hängen bleibt. Wenn du vom Auto weggehst, bricht es ab.

### Wenn er nicht funktioniert

| Nachricht | Warum |
|---|---|
| Steig aus dem Fahrzeug, um den Emulator zu benutzen | Benutze ihn zu Fuß |
| Dieses Fahrzeug ist nicht gesperrt | Das Auto ist schon offen |
| Dieses Fahrzeug hat keinen Empfänger für den Emulator | Motorräder, Fahrräder und Autos ohne Türen |
| Dieses Auto reagiert nicht auf den Emulator | Der Admin hat den Emulator für diese Art von Auto ausgeschaltet |
| Dieses Auto gehört einem Spieler: der Emulator kann es hier nicht öffnen | Der Server erlaubt ihn nur bei Autos ohne Besitzer |
| Der Emulator braucht noch 60 s, bis er wieder funktioniert | Warte nach dem letzten Auto, das du geöffnet hast |
| Nicht genug Polizei in der Stadt dafür | Der Server braucht mehr Polizei online |

## Für den Admin

Öffne `/vehiclekeys` > **Einstellungen** > **Schlüssel-Emulator** und setz den Haken bei **Diebe können abgeschlossene Autos mit einem Schlüssel-Emulator öffnen, ohne die Scheibe einzuschlagen**. Füge das Item `key_emulator` zu deinem Inventar hinzu, siehe [Installation > Items](/de/vehicles-keys/installation#items).

### Fertige Einstellungen

Wähl eine aus, und alle Felder werden für dich ausgefüllt. Du kannst danach trotzdem jedes Feld ändern.

| Einstellung | Was sie macht |
|---|---|
| **Locker** | Bei jedem Auto leicht, löst nie einen Alarm aus, keine Wartezeit zwischen Autos |
| **Ausgewogen** | So schwer wie Kurzschließen, Alarmanlagen machen es schwerer, 25 % Alarmchance bei einem Fehler, 60 s zwischen Autos. Das sind die Standardwerte |
| **Hardcore** | Schwer bei schnellen Autos, Polizeiautos lehnen ab, 2 Polizisten online nötig, das Gerät wird verbraucht und das Öffnen ist nicht leise |

Die Anzeige **Now:** neben den Einstellungen sagt dir, zu welcher deine Felder passen.

### Optionen

| Option | Was sie macht |
|---|---|
| Name des Geräts | Standardmäßig `key_emulator` |
| Spielweise | Minispiel oder nur ein Fortschrittsbalken |
| Fehlversuche, bevor es zum Balken wird | Standardmäßig 3 |
| Sekunden des Balkens | Standardmäßig 8 |
| Chance, dass ein Fehlversuch den Alarm auslöst (%) | Standardmäßig 25 % |
| Sekunden, bis das Gerät wieder funktioniert | Gezählt ab dem letzten geöffneten Auto, standardmäßig 60 s. 0 = keine Wartezeit |
| Benötigte Polizei online | Standardmäßig 0 |
| Öffnen ist leise: kein Alarm, wenn das Auto danach kurzgeschlossen wird | Standardmäßig an. Aus: der Alarm geht los, wenn der Dieb das Auto kurzschließt |
| Das Gerät wird verbraucht, wenn es ein Auto öffnet | Standardmäßig aus |
| Auch Autos von Spielern können geöffnet werden | Standardmäßig an |
| Eine eingebaute Alarmanlage im Auto eines Spielers macht es schwerer | Jede Alarmstufe macht es eine Stufe schwerer, bis Schwer |
| Schwierigkeit nach Fahrzeugklasse | **Wie beim Kurzschließen**, oder entferne den Haken, um für jede Klasse zu wählen. **Aus** heißt, das Gerät funktioniert bei dieser Klasse nicht, zum Beispiel bei Einsatzfahrzeugen |
