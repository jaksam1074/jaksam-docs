---
title: "Diebstahl-Voreinstellungen und Einstellungscode"
icon: "sliders"
description: "Stell mit einem Klick ein, wie schwer Autodiebstahl ist, und kopiere deine Diebstahl-Einstellungen mit einem kurzen Code auf einen anderen Server"
---

Oben unter `/vehiclekeys` > **Einstellungen** gibt es den Kasten **Kurzschließen, Schlüsselsuche und Einbruch: wie schwer**. Wähl eine Voreinstellung, und alle Diebstahl-Felder der Seite werden für dich ausgefüllt.

## Eine Voreinstellung benutzen

<Steps>
  <Step title="Wähl eine Voreinstellung">
    Klick auf **Casual**, **Balanced**, **Serious RP** oder **Hardcore**. Sie gehen von der leichtesten zur schwersten.
  </Step>
  <Step title="Sieh dir die Änderungen an">
    Ein Fenster listet jedes Feld auf, das sich ändert, mit dem alten und dem neuen Wert. Drück **Felder ausfüllen** oder **Abbrechen**, um alles so zu lassen, wie es ist.
  </Step>
  <Step title="Speichern">
    Drück unten auf der Seite **Anwenden**. Vorher wird nichts gespeichert.
  </Step>
</Steps>

Die Anzeige neben den Voreinstellungen zeigt **Jetzt: Balanced**, wenn deine Felder zu einer Voreinstellung passen, oder **Jetzt: eigene Werte**, wenn du etwas von Hand geändert hast. Ein neuer Server startet mit **Balanced**.

## Was jede Voreinstellung einstellt

| Feld | Casual | Balanced | Serious RP | Hardcore |
|---|---|---|---|---|
| Spieler müssen Autos ohne Schlüssel kurzschließen | An | An | An | An |
| Kurzschluss-Minispiel | Fortschrittsbalken | Fortschrittsbalken | Zündkabel | Zündkabel |
| Dauer vom kurzschließen (in Sekunden) | 3 | 5 | 5 | 5 |
| Erfolgschance beim Kurzschließen (%) | 100 | 100 | 100 | 100 |
| Chance, dass ein Fehlversuch den Alarm auslöst (%) | 0 | 0 | 25 | 50 |
| Sekunden, bis derselbe Spieler es an dem Auto erneut versuchen kann | 0 | 0 | 10 | 30 |
| Can search for keys | An | An | An | An |
| Chance, Schlüssel zu finden (%) | 80 | 50 | 30 | 15 |
| Seconds to search for keys | 2 | 3 | 5 | 8 |
| Geparkte NPC-Autos abschließen | Aus | Aus | An | An |
| Fahrende NPC-Autos abschließen | Aus | Aus | An | An |
| Spieler können Scheiben von Spielerautos einschlagen | Aus | Aus | An | An |
| Der Dietrich öffnet keine Spielerautos | An | Aus | Aus | Aus |
| Chance, dass die Polizei beim Diebstahl eines NPC-Autos alarmiert wird (%) | 10 | 35 | 60 | 90 |

<Info>
  Eine Voreinstellung ändert nie den [Schlüssel-Emulator](/de/vehicles-keys/guides/key-emulator) und das [Schlüssel kopieren](/de/vehicles-keys/guides/key-cloning): die haben in ihren Abschnitten eigene fertige Einstellungen. Sprache, Berechtigungen, Webhooks und Job-Fahrzeuge werden auch nie angefasst.
</Info>

## Deine Einstellungen auf einen anderen Server kopieren

Der **Einstellungscode** ist ein kurzer Text, der deine Diebstahl-Werte enthält. Benutze ihn als Sicherung, um deine Einstellungen auf einen zweiten Server zu bringen oder um sie auf Discord mit einem anderen Serverbesitzer zu teilen.

<Tabs>
  <Tab title="Kopieren">
    1. Drück **Einstellungscode kopieren**
    2. Drück im Fenster **Kopieren**. Der Code beginnt mit `VK1:`
    3. Füg ihn dort ein, wo du ihn aufbewahren willst
  </Tab>
  <Tab title="Einfügen">
    1. Drück auf dem anderen Server **Einstellungscode einfügen**
    2. Füg den ganzen Code ein und drück **Änderungen zeigen**
    3. Prüf die Liste und drück **Felder ausfüllen**
    4. Drück **Anwenden**
  </Tab>
</Tabs>

Der Code enthält nur die 14 Felder aus der Tabelle oben. Er enthält nie den Schlüssel-Emulator, das Schlüssel kopieren, Webhooks oder Berechtigungen. Wenn der Text kein Code dieses Scripts ist, liest du "This is not a settings code of this script".

## Deine eigenen Voreinstellungen

Die Voreinstellungen stehen in `vehicles_keys/integrations/sh_integrations.lua`, in der Tabelle `THEFT_PRESETS`. Ändere ihre Werte oder kopiere eine, um deine eigene hinzuzufügen: `label` ist der Name auf dem Knopf. Starte das Script neu, nachdem du die Datei bearbeitet hast.
