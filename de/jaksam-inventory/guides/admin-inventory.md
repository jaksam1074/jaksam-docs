---
title: "Admin-Inventar (Omnipack)"
description: "Auf das Admin-Omnipack zugreifen und es verwalten, sowie reine Omnipack-Berechtigungen einrichten"
icon: "warehouse"
---

Falls du bereits Admin-Berechtigungen hast (erkennbar daran, dass `/inventory` im Spiel funktioniert), kannst du das Omnipack einfach öffnen, indem du dein Inventar öffnest (F2) und dann F1 drückst.

<Warning>
  Einen Gegenstand **IN** das Omnipack zu verschieben, **löscht** ihn.
</Warning>

<Frame>
  ![Omnipack screenshot](/images/omnipack-screenshot.png)
</Frame>

## Nur-Omnipack-Zugriff

Falls du **nur** Zugriff aufs Omnipack geben willst, ohne Zugriff auf das Adminmenü und die Befehle zu gewähren, nutze diese spezifische Berechtigung:

```bash
add_ace identifier.license:26240584e4v4ca31b22d247b8be6921a8d22j6m1 jaksam_inventory.omnipack allow # Erlaubt nur die Omnipack-Berechtigung
```

Mit dieser Berechtigung kann der Spieler:

<CardGroup cols={2}>
  <Card title="Kann" icon="check">
    Das Omnipack nutzen (F1 im Inventar)
  </Card>

  <Card title="Kann nicht" icon="xmark">
    Das Adminmenü öffnen (`/inventory`)

    Admin-Befehle nutzen (`/giveitem`, `/removeitem`, usw.)
  </Card>
</CardGroup>

## Zugriff des Teams auf Spielerinventare

Moderatoren können die Inventare anderer Spieler öffnen, ohne das Admin-Menü zu bekommen. Gib ihnen die eigene Berechtigung:

```bash
add_ace group.moderator jaksam_inventory.openinventory allow # Nur /openinventory auf Spielerinventare
```

Mit dieser Berechtigung öffnet der Spieler mit `/openinventory <Server-ID oder Charakter-Identifier>` das Inventar eines Spielers, online oder offline, und kann dessen Gegenstände verschieben. Admin-Menü, Omnipack, Lager, Kofferräume und alle anderen Inventartypen bleiben weiterhin gesperrt. Volle Admins (`jaksam_inventory` oder `jaksam`) haben sie bereits, für sie musst du nichts ändern.

## Zugriff des Teams auf einzelne Befehle

Diese Befehle haben ihre eigene Berechtigung, so kannst du einem Moderator einen einzelnen Befehl ohne das Admin-Menü geben (`/inventory`, also das Admin-Menü selbst, braucht weiterhin die volle Berechtigung):

| Berechtigung | Befehl |
|---|---|
| `jaksam_inventory.openinventory` | `/openinventory` (nur Spielerinventare) |
| `jaksam_inventory.giveitem` | `/giveitem` |
| `jaksam_inventory.removeitem` | `/removeitem` |
| `jaksam_inventory.clearinventory` | `/clearinventory` |
| `jaksam_inventory.omnipack` | das Omnipack (F1 im Inventar) |

```bash
add_ace group.moderator jaksam_inventory.giveitem allow # Nur /giveitem
```

Mehr braucht es nicht: keine `command.giveitem`-Berechtigung. Ein Spieler ohne Berechtigung bekommt im Spiel eine Meldung. Volle Admins (`jaksam_inventory` oder `jaksam`) haben bereits alle.

<Note>
  Die Namen beginnen mit der **ACE-Berechtigung**, die unter **Einstellungen** → **Allgemein** eingestellt ist (`jaksam_inventory`, außer du hast sie geändert). Hast du sie auf `myinv` geändert, heißen die Berechtigungen `myinv.giveitem`, `myinv.openinventory` und so weiter.
</Note>
