---
title: "Fahrzeug-Schloss wechseln"
description: "Wechsle das Schloss eines Fahrzeugs und widerrufe zuvor vom Besitzer geteilte Schlüssel."
icon: "key"
---

Das Auslösen dieses Events (client-seitig) wechselt das Schloss des Fahrzeugs mit diesem Kennzeichen, wie **Schloss wechseln** in der Schlüsselliste. Nur der Besitzer des Autos kann das.

Jede Kopie funktioniert nicht mehr: die Kopien, die der Besitzer gegeben hat (temporäre und dauerhafte), die [Schlüssel-Items](/de/vehicles-keys/guides/keys-as-items) dieses Kennzeichens und die mit dem [Schlüssel-Programmierer](/de/vehicles-keys/guides/key-cloning) gemachten Kopien. Der Besitzer behält seinen Schlüssel.

```lua Event
TriggerServerEvent("vehicles_keys:switchLock", plate)
```

### Parameter

| Name    | Datentyp | Beschreibung                |
| ------- | --------- | ------------------------------ |
| `plate` | string    | Das Kennzeichen des Fahrzeugs          |
