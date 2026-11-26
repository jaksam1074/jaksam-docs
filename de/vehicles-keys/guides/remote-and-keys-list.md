---
title: "Fernbedienung und Schlüsselliste"
icon: "car-side"
description: "Schließ dein Auto ab, benutze die Fernbedienung, gib eine Kopie deiner Schlüssel weiter und wechsle das Schloss"
---

Jeder Spieler hat zwei Bildschirme: die **Fernbedienung** des Autos und die **Schlüsselliste** mit allen Schlüsseln, die er hat.

## Standard-Tasten

| Taste | Was sie macht |
|---|---|
| **U** | Schließt dein nächstes Auto ab oder auf (bis 15 m entfernt) |
| **U** zweimal schnell | Öffnet die Fernbedienung deines nächsten Autos (bis 100 m entfernt) |
| **,** (Komma) | Öffnet die Schlüsselliste |
| **G** | Startet oder stoppt den Motor, nur wenn der Admin diese Taste eingeschaltet hat |
| **Esc** | Schließt die Fernbedienung oder die Schlüsselliste |

Spieler können diese Tasten im Spiel ändern: **Einstellungen > Tastenbelegung > FiveM**, die Zeilen "Fahrzeug öffnen/schließen", "Menü Fahrzeugschlüssel öffnen" und "Fahrzeugmotor umschalten".

## Für den Spieler

<Tabs>
  <Tab title="Fernbedienung">
    Drück zweimal **U**, um sie zu öffnen. Du siehst den Namen und das Kennzeichen des Autos und eine Zeichnung von oben.

    - **Abschließen** / **Aufschließen** und **Motor an** / **Motor aus** sind Knöpfe auf der Fernbedienung
    - Klick auf eine Tür, die Motorhaube oder den Kofferraum in der Zeichnung, um sie zu öffnen oder zu schließen. Das Auto muss vorher aufgeschlossen sein
    - Mit den Pfeilen oben wechselst du zwischen deinen Autos in der Nähe ("Auto 1 von 3"). Wähl eins in der Liste, um es ein paar Sekunden auf der Karte zu sehen
    - Das Zahnrad öffnet deine eigenen Einstellungen: "Alle Türen schließen, wenn ich das Auto abschließe", "Fahrertür öffnen, wenn ich das Auto aufschließe" und "Selbst abschließen, wenn ich weggehe (Keyless-Autos)"

    Ein Auto mit [Keyless-Zugang](/de/vehicles-keys/guides/keyless-and-relay) zeigt auf der Fernbedienung das Abzeichen **Keyless**.
  </Tab>
  <Tab title="Schlüsselliste">
    Drück **,**, um sie zu öffnen. Jeder Schlüssel, den du hast, ist eine Zeile mit dem Kennzeichen, dem Namen des Autos und seiner Art:

    | Art | Bedeutung |
    |---|---|
    | **Eigenes** | Ein Auto, das dir gehört |
    | **Kopie** | Eine Kopie, die dir jemand gegeben hat |
    | **Temporär** | Schlüssel, die beim nächsten Neustart nicht mehr funktionieren, zum Beispiel in einem Auto gefundene Schlüssel |

    Die Schlüssel der Autos in deiner Nähe stehen oben und zeigen "in der Nähe". Mit dem Suchfeld findest du ein Kennzeichen oder einen Autonamen.
  </Tab>
</Tabs>

### Eine Kopie deiner Schlüssel geben

<Steps>
  <Step title="Stell dich neben den Spieler">
    Die Kopie geht an den nächsten Spieler im Umkreis von **5 m**. Die Karte zeigt "Geht an den Spieler 2 m von dir entfernt" oder "Niemand im Umkreis von 5 m", wenn niemand nah genug ist.
  </Step>
  <Step title="Öffne die Schlüsselliste">
    Drück **,** und klick auf den Schlüssel deines Autos (Art **Eigenes**).
  </Step>
  <Step title="Wähl die Kopie">
    - **Temporäre Kopie**: gilt bis zum Neustart des Servers
    - **Dauerhafte Kopie**: bleibt nach einem Neustart, bis du das Schloss wechselst
  </Step>
</Steps>

Der andere Spieler bekommt die Nachricht "Du hast eine Kopie der Schlüssel für das Kennzeichen ... bekommen".

### Schloss wechseln

Benutze es, wenn du jemandem eine Kopie gegeben hast, dem du nicht mehr vertraust, oder wenn ein Dieb deinen Schlüssel kopiert haben könnte.

<Steps>
  <Step title="Öffne den Schlüssel">
    Drück **,** und klick auf den Schlüssel deines Autos.
  </Step>
  <Step title="Wechsle das Schloss">
    Klick auf **Schloss austauschen und alle Kopien zurücknehmen** und dann zur Bestätigung auf **Schloss wechseln**.
  </Step>
</Steps>

Jede Kopie dieses Autos funktioniert nicht mehr: die, die du gegeben hast, die dauerhaften, die nach einem Neustart gespeichert sind, die [Schlüssel-Items](/de/vehicles-keys/guides/keys-as-items) und die Kopien, die ein Dieb mit einem [Schlüssel-Programmierer](/de/vehicles-keys/guides/key-cloning) gemacht hat. **Dein eigener Schlüssel funktioniert weiter.**

<Note>
  Mit einem [Relay-Gerät](/de/vehicles-keys/guides/keyless-and-relay) abgefangene Schlüssel sind keine Kopien: sie hören nach ein paar Minuten von selbst auf zu funktionieren.
</Note>

### Einen Schlüssel wegwerfen

Klick auf einen Schlüssel der Art **Kopie** oder **Temporär**, dann auf **Schlüssel wegwerfen** und **Wegwerfen**. Du kannst dieses Auto dann nicht mehr öffnen oder starten. Die Schlüssel eines Autos, das dir gehört, kann man nicht wegwerfen.

## Für den Admin

Alles findest du unter `/vehiclekeys` > **Einstellungen**.

| Option | Was sie macht |
|---|---|
| Spieler können Kopien ihrer Autoschlüssel geben | Standardmäßig an. Aus: die Schlüsselliste zeigt "Auf diesem Server dürfen Spieler die Schlüssel ihrer eigenen Autos nicht teilen" |
| Standard-Taste zum Abschließen (Spieler können sie ändern) | Standardmäßig `u` |
| Standard-Taste für das Schlüsselmenü (Spieler können sie ändern) | Standardmäßig `comma` |
| Position des Schlüsselmenüs (Spieler) | Wo sich die Schlüsselliste auf dem Bildschirm öffnet |
| Spieler können mit offener Fernbedienung laufen und sich umsehen | Standardmäßig an. Aus: Spieler stehen still, solange die Fernbedienung oder die Schlüsselliste offen ist |
| Automatisches abschließen erlauben | Erlaubt Spielern, "Alle Türen schließen, wenn ich das Auto abschließe" einzuschalten |
| Automatisches aufschließen erlauben | Erlaubt Spielern, "Fahrertür öffnen, wenn ich das Auto aufschließe" einzuschalten |
| Enable toggle engine key | Fügt die Motor-Taste hinzu (standardmäßig **G**) |
| Auto-Start-Motor, wenn das Fahrzeug im Besitz ist | Der Motor startet von selbst, wenn der Spieler in ein Auto steigt, für das er Schlüssel hat |
| Fahrzeug abschließen: Animation | Die Animation, die beim Ab- oder Aufschließen abgespielt wird |

<Info>
  Wenn das Teilen aus ist, gibt es **Schloss wechseln** trotzdem, solange [Schlüssel kopieren](/de/vehicles-keys/guides/key-cloning) an ist, damit Besitzer die Kopien der Diebe nutzlos machen können.
</Info>
