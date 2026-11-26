---
title: "Alarmanlagen"
icon: "bell-exclamation"
description: "Bau eine Alarmanlage in dein Auto ein und sieh, was jede der 4 Stufen macht, wenn ein Dieb einbricht"
---

Spieler können in ihr eigenes Auto eine **Alarmanlage** einbauen. Es gibt 4 Stufen, und jede Stufe macht alles, was die vorherige macht, und noch etwas mehr.

## Die 4 Stufen

| Stufe | Item | Was passiert, wenn der Alarm losgeht |
|---|---|---|
| 1 | `vehicle_alarm_1` | Die Sirene ertönt |
| 2 | `vehicle_alarm_2` | Sirene, und der Besitzer liest "Fahrzeugalarm aktiviert" mit einer Markierung auf der Karte, wo er losging |
| 3 | `vehicle_alarm_3` | Wie Stufe 2, und der Besitzer sieht eine Zeit lang, wie sich das Auto auf der Karte bewegt ("Gestohlenes Fahrzeug") |
| 4 | `vehicle_alarm_4` | Wie Stufe 3, und auch die Polizei sieht das Auto auf der Karte |

<Note>
  Die Warnungen und die Markierungen auf der Karte erreichen den Besitzer nur, wenn er online ist. Die Polizei sind die Jobs in `POLICE_JOBS_NAMES` in `vehicles_keys/integrations/sv_integrations.lua` (standardmäßig `police` und `sheriff`).
</Note>

## Wann der Alarm losgeht

- Jemand **schlägt eine Scheibe** des Autos ein
- Jemand **schließt das Auto kurz**, nachdem er sein Schloss geknackt hat
- Ein Dieb **scheitert an einem Minispiel** am Auto, mit der Chance, die der Admin eingestellt hat (Kurzschließen, Schlüssel-Emulator, Schlüssel-Programmierer)
- Jemand schließt das Auto kurz, nachdem er es mit dem **Schlüssel-Emulator** geöffnet hat, wenn "Öffnen ist leise" aus ist

Eine Alarmanlage macht außerdem den [Schlüssel-Emulator](/de/vehicles-keys/guides/key-emulator) schwerer und kann den Besitzer warnen, während ein Dieb [den Schlüssel kopiert](/de/vehicles-keys/guides/key-cloning).

## Für den Spieler

<Steps>
  <Step title="Besorg dir ein Alarm-Item">
    Kauf oder bekomm eins der Items `vehicle_alarm_1` bis `vehicle_alarm_4`.
  </Step>
  <Step title="Stell dich neben dein Auto">
    Höchstens 3 m von einem Auto entfernt, das dir gehört.
  </Step>
  <Step title="Benutze das Item">
    Benutze es aus deinem Inventar. Du siehst ein paar Sekunden lang **Alarm wird installiert...**. Das Item wird verbraucht, und die Alarmanlage bleibt im Auto, auch nach einem Neustart.
  </Step>
</Steps>

Ein neues Alarm-Item ersetzt die alte Stufe.

<Info>
  Nachdem der Alarm losging, zeigt deine Fernbedienung "Du musst dafür einmal in das Fahrzeug einsteigen". Steig einmal in dein Auto, dann funktioniert die Fernbedienung wieder.
</Info>

## Für den Admin

Öffne `/vehiclekeys` > **Einstellungen**.

| Option | Was sie macht |
|---|---|
| Alarm-Items (ein Item-Name pro Stufe) | Der Item-Name jeder Stufe. Die Items müssen in deinem Inventar existieren |
| Jobs, die an jedem Fahrzeug Alarmanlagen einbauen können | Diese Jobs können an jedem Auto eine Alarmanlage einbauen, zum Beispiel ein Mechaniker. Alle anderen nur an ihren eigenen Autos. **Alle Jobs erlaubt** (Standard) lässt jeden an jedem Auto einbauen |
| Sekunden um den Alarm zu installieren | Wie lange der Einbau dauert |
| Alarm Ton dauer (in Sekunden) | Wie lange die Sirene ertönt |
| Markierung, wo der Alarm losging (ab Alarmstufe 2) | Kartensymbol, Farbe, Größe und wie lange die Markierung bleibt |
| Live-Tracker auf der Karte (Alarmstufen 3 und 4) | Kartensymbol, Farbe, Größe, wie oft er sich bewegt und wie lange er bleibt |

Die Alarm-Items stehen unter [Installation > Items](/de/vehicles-keys/installation#items).

<Tip>
  Ein NPC-Auto hat keine Alarmstufe. Wenn jemand einbricht, kann die Polizei informiert werden, mit der Chance aus **Chance, dass die Polizei beim Diebstahl eines NPC-Autos alarmiert wird (%)**.
</Tip>
