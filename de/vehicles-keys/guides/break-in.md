---
title: "Scheiben einschlagen und Schlösser knacken"
icon: "car-burst"
description: "In ein abgeschlossenes Auto ohne Schlüssel kommen: die Scheibe einschlagen oder das Schloss knacken"
---

Ein abgeschlossenes Auto kann man ohne Schlüssel auf zwei Arten öffnen: **eine Scheibe einschlagen** (schnell und laut) oder **das Schloss knacken** (braucht einen Dietrich und ein Minispiel). Beides öffnet nur die Türen: das Auto muss danach noch [kurzgeschlossen](/de/vehicles-keys/guides/hotwire-and-search) werden.

## Für den Spieler

<Tabs>
  <Tab title="Scheibe einschlagen">
    <Steps>
      <Step title="Versuch einzusteigen">
        Geh zu einem abgeschlossenen Auto und drück wie immer **F**. Du siehst **Drücke [E], um das Glas zu zerbrechen**.
      </Step>
      <Step title="Schlag sie ein">
        Drück **E**. Die Scheibe geht kaputt und du steigst ein.
      </Step>
    </Steps>
  </Tab>
  <Tab title="Schloss knacken">
    <Steps>
      <Step title="Stell dich neben das Auto">
        Das Auto muss abgeschlossen und höchstens 3 m entfernt sein.
      </Step>
      <Step title="Benutze den Dietrich">
        Benutze das Item **lockpick** aus deinem Inventar und spiel das Dietrich-Minispiel. Du hast 5 Versuche.
      </Step>
      <Step title="Steig ein">
        Wenn es klappt, gehen die Türen auf.
      </Step>
    </Steps>
  </Tab>
</Tabs>

<Warning>
  Eine Scheibe einzuschlagen löst sofort den Alarm aus. Das Schloss zu knacken ist leise, aber der Alarm geht los, wenn du das Auto **kurzschließt**. Ein Spielerauto macht nur Lärm, wenn sein Besitzer eine [Alarmanlage eingebaut](/de/vehicles-keys/guides/alarms) hat. Bei einem NPC-Auto kann die Polizei informiert werden.
</Warning>

## Für den Admin

Öffne `/vehiclekeys` > **Einstellungen**.

### Scheiben und NPC-Autos

| Option | Was sie macht |
|---|---|
| Spieler können Scheiben von Spielerautos einschlagen | Standardmäßig aus: nur bei NPC-Autos kann man einbrechen |
| Scheiben einschlagen bei allen Autos ausschalten | Niemand kann Scheiben einschlagen, abgeschlossene Autos bleiben zu |
| Fahrende NPC-Autos abschließen | Ein NPC-Auto mit Fahrer ist immer abgeschlossen |
| Geparkte NPC-Autos abschließen | Geparkte NPC-Autos sind abgeschlossen. Es kann auch Autos abschließen, die du nicht meintest, zum Beispiel Autos, die andere Scripts spawnen |
| Chance, dass die Polizei beim Diebstahl eines NPC-Autos alarmiert wird (%) | Wird benutzt, wenn der Alarm eines NPC-Autos losgeht |

### Schlösserknacken

| Option | Was sie macht |
|---|---|
| Schlossknack Gegenstand | Standardmäßig `lockpick` |
| Der Dietrich wird verbraucht | Das Item wird bei jeder Benutzung entfernt |
| Der Dietrich öffnet keine Spielerautos | Der Dietrich funktioniert nur bei NPC-Autos |

<Note>
  Das Dietrich-Minispiel kommt aus dem kostenlosen [Lockpicking-Script](https://github.com/baguscodestudio/lockpick) von baguscodestudio. Es muss gestartet sein, siehe [Installation](/de/vehicles-keys/installation). Mit [Doors Creator](https://fivem.jaksam-scripts.com/) auf dem Server öffnet dasselbe Dietrich-Item die nächste abgeschlossene Tür, wenn kein Auto näher ist.
</Note>

Die [Diebstahl-Voreinstellungen](/de/vehicles-keys/guides/theft-presets) ändern auch diese Felder. Für einen leiseren Weg in ein Auto sieh dir den [Schlüssel-Emulator](/de/vehicles-keys/guides/key-emulator) an.
