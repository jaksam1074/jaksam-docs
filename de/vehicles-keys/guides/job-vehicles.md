---
title: "Job-Fahrzeuge"
icon: "briefcase"
description: "Reserviere ein Kennzeichen oder ein Fahrzeugmodell für bestimmte Jobs: sie bekommen die Schlüssel beim Einsteigen, die anderen können rausgeworfen werden"
---

Ein **Job-Fahrzeug** ist ein Auto, das für einen oder mehrere Jobs reserviert ist. Ein Spieler mit einem dieser Jobs bekommt die Schlüssel, sobald er einsteigt. Du kannst außerdem alle anderen draußen halten.

## Ein Job-Fahrzeug hinzufügen

<Steps>
  <Step title="Öffne den Tab">
    Gib `/vehiclekeys` ein und öffne **Job Fahrzeuge**.
  </Step>
  <Step title="Erstelle es">
    Drück **Neues Job Fahrzeug** und wähl die **Art**:
    - **Kennzeichen**: ein Auto, das mit diesem Kennzeichen
    - **Fahrzeug Modell**: jedes Auto dieses Modells, zum Beispiel `police`
  </Step>
  <Step title="Wähl die Jobs">
    Drück **Jobs auswählen** und hak die Jobs an, und die Ränge, wenn nur bestimmte Ränge es fahren sollen. Du kannst einen Job nach seinem Namen oder seiner Bezeichnung suchen.
  </Step>
  <Step title="Die anderen rauswerfen (optional)">
    Hak **Spieler ohne den Job rauswerfen** an, um alle anderen draußen zu halten. Hak auch **Nur vom Fahrersitz (Beifahrer dürfen bleiben)** an, wenn andere als Beifahrer mitfahren dürfen.
  </Step>
  <Step title="Speichern">
    Drück **Erstellen**.
  </Step>
</Steps>

Klick ein Job-Fahrzeug in der Liste an, um es zu ändern. **Löschen** fragt vorher nach: danach bekommt niemand mehr darüber die Schlüssel dieses Fahrzeugs.

## Was Spieler sehen

| Spieler | Was passiert |
|---|---|
| Hat einen der Jobs | Steigt ein und fährt, die Schlüssel kommen von selbst |
| Kein Job, Rauswerfen an | "Sie können nicht in dieses Fahrzeug einsteigen" und er wird rausgesetzt |
| Kein Job, Rauswerfen an, nur vom Fahrersitz | Er kann als Beifahrer sitzen. Auf dem Fahrersitz liest er "Du kannst dieses Fahrzeug nicht fahren" |
| Kein Job, Rauswerfen aus | Wie jedes Auto ohne Schlüssel: er muss es [kurzschließen](/de/vehicles-keys/guides/hotwire-and-search) |

Die Schlüssel eines Job-Fahrzeugs sind temporär: sie bleiben nach einem Neustart nicht, der Spieler bekommt sie beim nächsten Einsteigen wieder.

## Gut zu wissen

- Ein Kennzeichen oder Modell kann nur einmal hinzugefügt werden. Ein Duplikat zeigt "Dieses Kennzeichen oder Modell ist schon ein Jobfahrzeug"
- Die Schlüssel von Job-Fahrzeugen kann man nie mit dem [Schlüssel-Programmierer](/de/vehicles-keys/guides/key-cloning) kopieren
- Job-Fahrzeuge brauchen die Resource `baseevents`, die bei jedem FiveM-Server dabei ist. Stell sicher, dass sie gestartet ist
- Die Garagen von [Jobs Creator](https://fivem.jaksam-scripts.com/) geben die Schlüssel der Fahrzeuge, die sie spawnen, schon von selbst, da musst du nichts einrichten
