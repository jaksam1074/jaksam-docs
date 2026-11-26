---
title: "Ein Auto mit dem Vertrag verkaufen"
icon: "file-signature"
description: "Verkauf oder verschenk dein Auto an einen anderen Spieler mit dem Fahrzeugkaufvertrag: das Geld, das Auto und seine Schlüssel wechseln den Besitzer"
---

Mit dem Item **Fahrzeugkaufvertrag** verkauft ein Spieler eins seiner Autos an einen anderen Spieler. Wenn der Käufer unterschreibt, wird das Geld überwiesen, das Auto gehört in der Datenbank dem Käufer und die Schlüssel wechseln den Besitzer.

## Für den Verkäufer

<Steps>
  <Step title="Geh zu deinem Auto">
    Stell dich höchstens 15 m von dem Auto entfernt hin, das du verkaufen willst. Es muss ein Auto sein, das dir gehört.
  </Step>
  <Step title="Benutze den Vertrag">
    Benutze den **Fahrzeugkaufvertrag** (`vehicle_transfer_contract`) aus deinem Inventar. Der **Fahrzeugkaufvertrag** öffnet sich mit dem Auto und seinem Kennzeichen.
  </Step>
  <Step title="Schreib den Preis">
    Ein ganzer Dollarbetrag. **0** verschenkt das Auto.
  </Step>
  <Step title="Wähl den Käufer">
    Der nächste Spieler (im Umkreis von 8 m) wird dir vorgeschlagen. Du kannst auch seine **Spieler-ID** eingeben oder **Käufer auf dem Bildschirm anklicken** drücken und ihn anklicken.
  </Step>
  <Step title="Schick ihn ab">
    Drück **Unterschreiben und senden**. Du liest "Gesendet: du bekommst eine Nachricht, wenn der Käufer unterschreibt".
  </Step>
</Steps>

Das Vertrags-Item wird erst verbraucht, wenn der Käufer unterschreibt.

## Für den Käufer

Der Vertrag öffnet sich auf deinem Bildschirm mit dem Auto, dem Kennzeichen, dem Verkäufer und dem Preis.

- **Unterschreiben und ... zahlen** kauft das Auto. Das Geld wird von deinem Bankkonto abgebucht, und das Auto und seine Schlüssel gehören dir
- **Ablehnen** bricht den Verkauf ab

<Warning>
  Kopien der Schlüssel, die der alte Besitzer anderen Spielern gegeben hat, funktionieren nach dem Verkauf weiter. Als neuer Besitzer öffnest du die Schlüsselliste und benutzt **Schloss wechseln**, um sie nutzlos zu machen. Siehe [Fernbedienung und Schlüsselliste](/de/vehicles-keys/guides/remote-and-keys-list#schloss-wechseln).
</Warning>

## Wenn der Verkauf scheitert

| Nachricht | Warum |
|---|---|
| Kein geschlossenes Fahrzeug | Der Verkäufer ist nicht in der Nähe eines Autos, für das er Schlüssel hat |
| Dieser Käufer hat schon einen Verkauf zu unterschreiben | Warte, bis der Käufer den anderen Vertrag unterschreibt oder ablehnt |
| Verkauf abgebrochen: nicht genug Geld auf Bank | Der Käufer kann nicht zahlen |
| Verkauf abgebrochen: du brauchst einen Fahrzeugkaufvertrag | Der Verkäufer hat das Vertrags-Item nicht mehr |
| Der Verkäufer hat den Server verlassen: Verkauf abgebrochen | Der Verkäufer hat die Verbindung getrennt, bevor der Käufer unterschrieben hat |

## Für den Admin

| Wo | Option | Was sie macht |
|---|---|---|
| `/vehiclekeys` > Einstellungen | Vehicle transfer contract > Item name | Standardmäßig `vehicle_transfer_contract` |
| `/vehiclekeys` > Einstellungen | Discord webhooks > Fahrzeugverkäufe (Kaufvertrag) | Ein Log jedes Verkaufs auf Discord |
| `vehicles_keys/integrations/sv_integrations.lua` | `VEHICLE_TRANSFER_ACCOUNT` | Das Konto, über das das Geld läuft, standardmäßig `"bank"` |

Das Item steht unter [Installation > Items](/de/vehicles-keys/installation#items).
