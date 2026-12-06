---
title: "Admin Inventory (Omnipack)"
description: "Access and manage the admin omnipack, and set up omnipack-only permissions"
icon: "warehouse"
---

If you already have admin permissions (you can see it by typing `/inventory` in-game), you can open the omnipack by simply opening your inventory (F2), and then pressing F1.

<Warning>
  Moving an item **TO** omnipack will **delete** it.
</Warning>

<Frame>
  ![Omnipack screenshot](/images/omnipack-screenshot.png)
</Frame>

## Omnipack-only access

If you want to give access **only** to the omnipack without granting access to the admin menu and commands, use the specific permission:

```bash
add_ace identifier.license:26240584e4v4ca31b22d247b8be6921a8d22j6m1 jaksam_inventory.omnipack allow # Allows only omnipack permission
```

With this permission, the player will be able to:

<CardGroup cols={2}>
  <Card title="Can do" icon="check">
    Use the omnipack (F1 in inventory)
  </Card>

  <Card title="Cannot do" icon="xmark">
    Open the admin menu (`/inventory`)

    Use admin commands (`/giveitem`, `/removeitem`, etc.)
  </Card>
</CardGroup>

## Staff access to player inventories

Moderators can open other players' inventories without the admin menu. Give them the specific permission:

```bash
add_ace group.moderator jaksam_inventory.openinventory allow # Only /openinventory on player inventories
```

With this permission, the player can run `/openinventory <server id or character identifier>` to open an online or offline player's inventory and move its items. They still cannot open the admin menu, the omnipack, stashes, trunks or any other inventory type. Full admins (`jaksam_inventory` or `jaksam`) already include it, so no change is needed for them.

## Staff access to single commands

These commands have their own permission, so you can give a moderator one command without the admin menu (`/inventory`, the admin menu itself, still needs the full permission):

| Permission | Command |
|---|---|
| `jaksam_inventory.openinventory` | `/openinventory` (player inventories only) |
| `jaksam_inventory.giveitem` | `/giveitem` |
| `jaksam_inventory.removeitem` | `/removeitem` |
| `jaksam_inventory.clearinventory` | `/clearinventory` |
| `jaksam_inventory.omnipack` | the omnipack (F1 in the inventory) |

```bash
add_ace group.moderator jaksam_inventory.giveitem allow # Only /giveitem
```

Nothing else is needed: no `command.giveitem` permission. A player without the permission is told so in game. Full admins (`jaksam_inventory` or `jaksam`) already have all of them.

<Note>
  The names start with the **ACE permission** set in **Settings** → **Generic** (`jaksam_inventory` unless you changed it). If you changed it to `myinv`, the permissions become `myinv.giveitem`, `myinv.openinventory` and so on.
</Note>
