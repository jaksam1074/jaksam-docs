---
title: "Theft presets and settings code"
icon: "sliders"
description: "Set how hard car theft is with one click, and copy your theft settings to another server with a short code"
---

At the top of `/vehiclekeys` > **Settings** there is the box **Hotwiring, key search and break-in: how hard**. Pick a preset and every theft field of the page is filled for you.

## Use a preset

<Steps>
  <Step title="Pick a preset">
    Click **Casual**, **Balanced**, **Serious RP** or **Hardcore**. They go from easiest to hardest.
  </Step>
  <Step title="Look at the changes">
    A window lists every field that will change, with the old and the new value. Press **Fill the fields**, or **Cancel** to leave everything as it is.
  </Step>
  <Step title="Save">
    Press **Apply changes** at the bottom of the page. Nothing is saved before this.
  </Step>
</Steps>

The label next to the presets says **Now: Balanced** when your fields match a preset, or **Now: your own values, not one of these** when you changed something by hand. A new server starts on **Balanced**.

## What each preset sets

| Field | Casual | Balanced | Serious RP | Hardcore |
|---|---|---|---|---|
| Players must hotwire cars they have no keys for | On | On | On | On |
| Hotwire minigame | Progress bar | Progress bar | Ignition wires | Ignition wires |
| Time to hotwire (seconds) | 3 | 5 | 5 | 5 |
| Hotwire success chance (%) | 100 | 100 | 100 | 100 |
| Chance a failed try sets off the alarm (%) | 0 | 0 | 25 | 50 |
| Seconds before the same player can try that car again | 0 | 0 | 10 | 30 |
| Can search for keys | On | On | On | On |
| Chance to find keys (%) | 80 | 50 | 30 | 15 |
| Seconds to search for keys | 2 | 3 | 5 | 8 |
| Lock parked NPC cars | Off | Off | On | On |
| Lock NPC cars being driven | Off | Off | On | On |
| Players can break the windows of player-owned cars | Off | Off | On | On |
| The lockpick can't open player-owned cars | On | Off | Off | Off |
| Chance the police are alerted when an NPC car is stolen (%) | 10 | 35 | 60 | 90 |

<Info>
  A preset never touches the [key emulator](/vehicles-keys/guides/key-emulator) and [key cloning](/vehicles-keys/guides/key-cloning): they have their own ready-made setups in their sections. Language, permissions, webhooks and job vehicles are never touched either.
</Info>

## Copy your settings to another server

The **settings code** is a short text that holds your theft values. Use it to keep a backup, to move your settings to a second server, or to share them with another server owner on Discord.

<Tabs>
  <Tab title="Copy">
    1. Press **Copy theft settings code**
    2. Press **Copy** in the window. The code starts with `VK1:`
    3. Paste it where you want to keep it
  </Tab>
  <Tab title="Paste">
    1. On the other server press **Paste a theft settings code**
    2. Paste the whole code and press **Show the changes**
    3. Check the list and press **Fill the fields**
    4. Press **Apply changes**
  </Tab>
</Tabs>

The code holds only the 14 fields of the table above. It never holds the key emulator, key cloning, webhooks or permissions. If the text is not a code of this script, you read "This is not a settings code of this script".

## Your own presets

The presets live in `vehicles_keys/integrations/sh_integrations.lua`, in the `THEFT_PRESETS` table. Change their values or copy one to add your own: `label` is the name on the button. Restart the script after editing the file.
