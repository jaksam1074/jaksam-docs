---
title: "FAQ"
description: "Häufig gestellte Fragen speziell zu Vehicles Keys."
icon: "circle-question"
---

Diese Seite enthält FAQs, die **NUR** dieses Script betreffen. Sieh dir auch die [allgemeinen FAQ](/de/jaksams-scripts/common-faq) für andere Probleme an.

## Schlüssel und Kopien

<AccordionGroup>
  <Accordion title="Funktioniert ein kopierter Schlüssel nach Schloss wechseln noch?">
    Nein. **Schloss wechseln** macht jede Kopie dieses Autos nutzlos: die Kopien, die der Besitzer gegeben hat (temporäre und dauerhafte), die Schlüssel-Items und die Kopien, die ein Dieb mit dem Schlüssel-Programmierer gemacht hat. Der eigene Schlüssel des Besitzers funktioniert weiter.

    Mit einem Relay-Gerät abgefangene Schlüssel sind keine Kopien: sie hören von selbst auf zu funktionieren, nach den Minuten, die unter **Relay-Angriff** eingestellt sind (standardmäßig 10).
  </Accordion>

  <Accordion title="Welche Schlüssel funktionieren nach einem Serverneustart noch?">
    | Schlüssel | Nach einem Neustart |
    |---|---|
    | Die Schlüssel eines Autos, das dir gehört | Funktionieren |
    | Dauerhafte Kopie | Funktioniert, bis der Besitzer das Schloss wechselt |
    | Temporäre Kopie | Funktioniert nicht mehr |
    | In einem Auto gefundene Schlüssel | Funktionieren nicht mehr |
    | Mit einem Relay-Gerät abgefangene Schlüssel | Funktionieren nicht mehr (sie laufen außerdem nach ein paar Minuten ab) |
    | Mit dem Schlüssel-Programmierer gemachte Kopie eines Spielerautos | Funktioniert, bis der Besitzer das Schloss wechselt |
    | Mit dem Schlüssel-Programmierer gemachte Kopie eines Autos ohne Besitzer | Funktioniert nicht mehr |
  </Accordion>

  <Accordion title="Kann ein Spieler den Schlüssel eines Autos stehlen, das jemandem gehört?">
    Nicht den Schlüssel des Besitzers: die Schlüssel eigener Autos sind immer virtuell, auch mit **Schlüssel sind Inventargegenstände**. Gestohlen werden kann eine **Kopie** (ein Schlüssel-Item), oder ein Dieb macht mit dem [Schlüssel-Programmierer](/de/vehicles-keys/guides/key-cloning) eine neue Kopie. In beiden Fällen löst der Besitzer das mit **Schloss wechseln**.
  </Accordion>

  <Accordion title="Ich habe mein Auto mit dem Vertrag verkauft. Funktionieren die Kopien, die ich gegeben habe, noch?">
    Ja, bis der neue Besitzer in seiner Schlüsselliste **Schloss wechseln** benutzt. Sag deinen Käufern, dass sie das machen sollen.
  </Accordion>

  <Accordion title="Schlüssel sind Inventargegenstände ist an, aber die Schlüssel sind noch virtuell">
    - Dein Inventar muss Daten im Item speichern: **jaksam_inventory**, **ox_inventory** oder ein **QBCore-Inventar**. Mit einem anderen Inventar schreibt die Server-Konsole "Keys as items is on, but this inventory keeps no metadata per item"
    - Das Item (standardmäßig `vehicle_key`) muss in deinem Inventar mit demselben Namen existieren, der unter **Name des Schlüssel-Gegenstands** steht
    - Nur **Kopien** werden zu Items. Die Schlüssel eines Autos, das dir gehört, bleiben virtuell
    - Schlüssel von Garagen, Autohäusern und anderen Scripts sind virtuell: aktuell gibt kein Export den Schlüssel als Item

    Siehe [Schlüssel als Inventar-Items](/de/vehicles-keys/guides/keys-as-items).
  </Accordion>

  <Accordion title="Bei QBCore stapeln sich alle meine Schlüssel-Items">
    Stell das Item in `qb-core/shared/items.lua` auf `unique = true`. Die fertige Zeile steht unter [Installation > Items](/de/vehicles-keys/installation#items).
  </Accordion>
</AccordionGroup>

## Diebstähle

<AccordionGroup>
  <Accordion title="Warum fängt das Relay mein Auto nicht ab?">
    Der Relay-Angriff funktioniert nur bei **Keyless**-Autos. Prüf alle diese Punkte:

    - Der **Keyless-Zugang** ist an und die Klasse des Autos ist unter **Fahrzeugklassen mit Keyless-Zugang** angehakt
    - Der Dieb hat das Gerät eingeschaltet und es lauscht noch (standardmäßig 60 s). Die Karte zeigt "Keyless-Autos in Reichweite"
    - Der Dieb ist in Reichweite (standardmäßig 25 m) **sowohl** vom Besitzer als auch vom Auto, wenn der Besitzer es ab- oder aufschließt
    - Der Besitzer hat keinen **Signalblocker** dabei
    - **Auch Autos von Spielern können abgefangen werden** ist an, wenn es ein Spielerauto ist
    - Es ist genug Polizei online, wenn du **Benötigte Polizei online** eingestellt hast
  </Accordion>

  <Accordion title="Der Schlüssel-Emulator hat das Auto geöffnet, aber es springt nicht an">
    Das ist normal: der Emulator öffnet nur die Türen. Der Dieb muss das Auto danach noch [kurzschließen](/de/vehicles-keys/guides/hotwire-and-search).
  </Accordion>

  <Accordion title="Woher weiß ein Besitzer, dass ein Dieb den Schlüssel kopiert hat?">
    Nur wenn das Auto eine Alarmanlage der Stufe hat, die unter **Schlüssel kopieren > Der Besitzer wird gewarnt** gewählt ist (standardmäßig ab Stufe 2). Der Besitzer bekommt eine Nachricht und eine Markierung auf der Karte, und der Schlüssel in seiner Schlüsselliste zeigt **copied?**, bis er das Schloss wechselt.
  </Accordion>

  <Accordion title="Spieler können die Scheiben von Spielerautos nicht einschlagen">
    Das ist der Standard. Schalte **Spieler können Scheiben von Spielerautos einschlagen** in den Einstellungen ein oder wähl die [Diebstahl-Voreinstellung](/de/vehicles-keys/guides/theft-presets) **Serious RP** oder **Hardcore**.
  </Accordion>

  <Accordion title="Die Autos eines anderen Scripts sind abgeschlossen und Spieler kommen nicht rein">
    **Geparkte NPC-Autos abschließen** kann auch Autos abschließen, die andere Scripts spawnen. Schalte es aus oder gib die Schlüssel dieser Autos aus diesem Script mit [Schlüssel an Spieler-ID geben](/de/vehicles-keys/server/give-keys-to-player-id).
  </Accordion>
</AccordionGroup>

## Garagen und Autohäuser

<AccordionGroup>
  <Accordion title="Ein Spieler muss das Auto kurzschließen, das er gerade gekauft hat">
    Siehe [Kurzschließen bei gekauftem Fahrzeug beheben](/de/vehicles-keys/fix-hotwiring-bought-car) und [Garagen und Autohäuser](/de/vehicles-keys/integrations/garages-and-dealerships).
  </Accordion>

  <Accordion title="Mein eigenes Auto zeigt Temporär in der Schlüsselliste und ich kann keine Kopien geben">
    Eine Garage oder ein Autohaus hat das alte Event `vehiclekeys:client:SetOwner` geschickt, und das hat den Schlüssel deines Autos in einen temporären verwandelt. Nach einem Neustart ist er wieder **Eigenes**. Um es dauerhaft zu lösen, ersetze dieses Event in der Garage: die Anleitungen für qb-garages, qbx_garages und qb-vehicleshop stehen unter [Garagen und Autohäuser](/de/vehicles-keys/integrations/garages-and-dealerships).
  </Accordion>

  <Accordion title="Hitch-Warnung / Performance">
    Die automatische Aktualisierung der eigenen Autos wird mit `CONTINUOUSLY_REFRESH_PLAYERS_OWNED_VEHICLES` in `vehicles_keys/integrations/sv_integrations.lua` gesteuert. Wenn dein Server Hitches zeigt, prüf, ob `USE_OLD_REFRESH_METHOD` auf `false` steht: die alte Methode ist langsamer.

    Wenn du die automatische Aktualisierung deaktivierst, musst du die Exports aus der Dokumentation nutzen, um die Fahrzeuge eines Spielers zu aktualisieren (zum Beispiel nachdem er ein neues Fahrzeug in einem Shop gekauft hat). Siehe [Garagen und Autohäuser](/de/vehicles-keys/integrations/garages-and-dealerships).

    <Note>
      Die Integration mit externen Scripts liegt komplett bei dir.
    </Note>
  </Accordion>

  <Accordion title="Kann nicht ins Fahrzeug einsteigen">
    Falls du nach dem Zerstören der Fensterscheibe nicht mehr in ein Fahrzeug einsteigen kannst, läuft bei dir noch das Script `qb-vehicleskeys`.

    Entferne es, um das Problem zu lösen.
  </Accordion>
</AccordionGroup>
