---
title: "Schlüssel als Inventar-Items"
icon: "key"
description: "Mach aus Kopien von Autoschlüsseln echte Items mit dem Kennzeichen darauf, die Spieler weitergeben, verlieren oder gestohlen bekommen können"
---

Standardmäßig ist jeder Schlüssel in Vehicles Keys **virtuell**: er existiert im Script, nicht im Inventar. Mit **Schlüssel sind Inventargegenstände** werden Kopien eines Schlüssels zu einem echten Item mit dem Kennzeichen darauf. Wer das Item dabei hat, kann dieses Auto öffnen und starten.

## Einschalten

<Steps>
  <Step title="Füge das Item hinzu">
    Füge das Item `vehicle_key` zu deinem Inventar hinzu. Die fertigen Blöcke findest du unter [Installation > Items](/de/vehicles-keys/installation#items).
  </Step>
  <Step title="Öffne das Panel">
    Gib `/vehiclekeys` ein und öffne **Einstellungen**.
  </Step>
  <Step title="Setz den Haken">
    Setz den Haken bei **Schlüssel sind Inventargegenstände**. Der **Name des Schlüssel-Gegenstands** muss derselbe Name sein, den du im Inventar benutzt hast (standardmäßig `vehicle_key`).
  </Step>
  <Step title="Speichern">
    Drück **Anwenden**.
  </Step>
</Steps>

Die Option ist **standardmäßig aus**: ein Server, der aktualisiert, merkt nichts, bis du sie einschaltest.

<Warning>
  Es funktioniert mit **jaksam_inventory**, **ox_inventory** (auch Qbox) und den **QBCore-Inventaren**, weil sie das Kennzeichen im Item speichern. Mit einem anderen Inventar bleiben die Schlüssel virtuell, und die Server-Konsole sagt es dir.
</Warning>

<Note>
  Bei **QBCore**-Inventaren stellst du das Item auf `unique = true`. Sonst stapeln sich die Schlüssel verschiedener Autos.
</Note>

## Optionen

| Option | Was sie macht |
|---|---|
| Schlüssel sind Inventargegenstände | Schaltet die Funktion ein |
| Name des Schlüssel-Gegenstands | Der Name des Items in deinem Inventar, standardmäßig `vehicle_key` |
| An andere Spieler gegebene Kopien sind Gegenstände | Standardmäßig an. Eine Kopie aus der Schlüsselliste kommt als Item an |
| Beim Durchsuchen eines Autos gefundene Schlüssel sind Gegenstände | Standardmäßig aus. Mit **H** in einem Auto gefundene Schlüssel werden zu einem Item |

## Was zu einem Item wird

| Schlüssel | Item oder virtuell |
|---|---|
| Eine Kopie, die der Besitzer aus der Schlüsselliste gibt | **Item** (mit "An andere Spieler gegebene Kopien sind Gegenstände" an) |
| Beim Durchsuchen eines Autos gefundene Schlüssel | **Item** (mit "Beim Durchsuchen eines Autos gefundene Schlüssel sind Gegenstände" an) |
| Eine Kopie, die ein Dieb mit dem [Schlüssel-Programmierer](/de/vehicles-keys/guides/key-cloning) gemacht hat | **Item**, seine Beschreibung sagt, dass es eine programmierte Kopie ist |
| Die Schlüssel eines Autos, das dem Spieler **gehört** | Immer **virtuell**: sie hängen an der Datenbank, niemand kann sie stehlen |
| Schlüssel von einem anderen Script (eine Garage, ein Autohaus, der Befehl `/car`) | **Virtuell** |
| Schlüssel eines [Job-Fahrzeugs](/de/vehicles-keys/guides/job-vehicles) | **Virtuell** |
| Mit dem [Relay-Angriff](/de/vehicles-keys/guides/keyless-and-relay) abgefangene Schlüssel | **Virtuell**, sie funktionieren nach ein paar Minuten nicht mehr |

<Info>
  Der Besitzer eines Autos braucht nie ein Item, um es zu fahren. Items gibt es nur für die **Kopien**.
</Info>

## Was mit einem Schlüssel-Item passiert

<CardGroup cols={2}>
  <Card title="Weitergegeben" icon="hand-holding">
    Der neue Besitzer des Items kann das Auto öffnen und starten. Der alte kann es nicht mehr.
  </Card>
  <Card title="Fallen gelassen oder verloren" icon="arrow-down-to-bracket">
    Wer es aufhebt, bekommt den Zugang. Das Script prüft die Inventare alle 2 Sekunden.
  </Card>
  <Card title="Gestohlen" icon="mask">
    Ein geklauter Schlüssel funktioniert für den Räuber genau wie ein echter Schlüssel.
  </Card>
  <Card title="Weggeworfen" icon="trash">
    Wenn du den Schlüssel in der Schlüsselliste wegwirfst, verschwindet auch das Item.
  </Card>
</CardGroup>

## Schloss wechseln

Wenn ein Schlüssel-Item verloren oder gestohlen wird, öffnet der Besitzer die Schlüsselliste und drückt **Schloss austauschen und alle Kopien zurücknehmen**. Jedes Schlüssel-Item dieses Autos, das **vor** diesem Moment gemacht wurde, funktioniert nicht mehr, auch die in den Taschen anderer Spieler und die Kopien von Dieben. Der eigene Schlüssel des Besitzers funktioniert weiter.

Die alten Items bleiben in den Inventaren, öffnen aber nichts mehr. Neue Kopien, die nach dem Wechsel gegeben werden, funktionieren ganz normal.

## Temporäre Kopien

Eine **Temporäre Kopie** aus der Schlüsselliste ist auch ein Item. Darauf steht "sie funktionieren nach dem nächsten Serverneustart nicht mehr", und nach einem Neustart öffnet sie nichts mehr. Eine **Dauerhafte Kopie** funktioniert auch nach einem Neustart, bis der Besitzer das Schloss wechselt.

Beim Durchsuchen eines Autos gefundene Schlüssel sind auf dieselbe Weise temporär.

## Garagen und Autohäuser geben virtuelle Schlüssel

Aktuell gibt **kein Export den Schlüssel als Item**. Eine Garage, ein Autohaus oder jedes Script, das `giveVehicleKeysToPlayerId` oder `refreshPlayerOwnedVehicles` benutzt, gibt einen **virtuellen** Schlüssel. Bei Autos, die dem Spieler gehören, ist das normal, weil eigene Autos immer virtuelle Schlüssel behalten.

## Gut zu wissen

- Wenn der Spieler, der eine Kopie bekommt, das Item nicht tragen kann (volles Inventar), kommt die Kopie stattdessen als virtueller Schlüssel an
- Ein Spieler, der ein Schlüssel-Item eines eigenen Autos dabei hat, merkt keinen Unterschied: sein eigener Schlüssel wird benutzt
- Mit ausgeschalteter Option funktioniert alles wie vorher: Kopien sind virtuell und dauerhafte Kopien werden in der Datenbank gespeichert
