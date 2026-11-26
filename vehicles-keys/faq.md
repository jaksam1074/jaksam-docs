---
title: "FAQ"
description: "Frequently asked questions specific to Vehicles Keys."
icon: "circle-question"
---

This page has FAQs related **only to this script**. Be sure to also check the [common FAQ](/jaksams-scripts/common-faq) for other issues.

## Keys and copies

<AccordionGroup>
  <Accordion title="Does a copied key still work after Change the lock?">
    No. **Change the lock** makes every copy of that car useless: the copies the owner gave (temporary and permanent), the key items and the copies a thief made with the key programmer. The owner's own key keeps working.

    Keys caught with a relay device are not copies: they stop working by themselves after the minutes set in **Relay attack** (10 by default).
  </Accordion>

  <Accordion title="Which keys still work after a server restart?">
    | Key | After a restart |
    |---|---|
    | The keys of a car you own | Work |
    | Permanent copy | Works, until the owner changes the lock |
    | Temporary copy | Stops working |
    | Keys found in a car | Stop working |
    | Keys caught with a relay device | Stop working (they also expire after a few minutes) |
    | Copy made with the key programmer of a player's car | Works, until the owner changes the lock |
    | Copy made with the key programmer of a car nobody owns | Stops working |
  </Accordion>

  <Accordion title="Can a player steal the key of a car somebody owns?">
    Not the owner's key: the keys of owned cars are always virtual, also with **Keys are inventory items** on. What can be stolen is a **copy** (a key item), or a thief can make a new copy with the [key programmer](/vehicles-keys/guides/key-cloning). In both cases the owner fixes it with **Change the lock**.
  </Accordion>

  <Accordion title="I sold my car with the contract. Do the copies I gave still work?">
    Yes, until the new owner uses **Change the lock** in their keys list. Tell your buyers to do it.
  </Accordion>

  <Accordion title="Keys are inventory items is on, but the keys are still virtual">
    - Your inventory must keep data inside the item: **jaksam_inventory**, **ox_inventory** or a **QBCore inventory**. With another inventory the server console prints "Keys as items is on, but this inventory keeps no metadata per item"
    - The item (`vehicle_key` by default) must exist in your inventory with the same name written in **Key item name**
    - Only **copies** become items. The keys of a car you own stay virtual
    - Keys from garages, dealerships and other scripts are virtual: today no export gives the key as an item

    See [Keys as inventory items](/vehicles-keys/guides/keys-as-items).
  </Accordion>

  <Accordion title="On QBCore all my key items stack together">
    Set the item as `unique = true` in `qb-core/shared/items.lua`. The ready line is in [Installation > Items](/vehicles-keys/installation#items).
  </Accordion>
</AccordionGroup>

## Thefts

<AccordionGroup>
  <Accordion title="Why doesn't the relay catch my car?">
    The relay attack only works on **keyless** cars. Check all of these:

    - **Keyless entry** is on and the class of the car is ticked in **Vehicle classes with keyless entry**
    - The thief turned the device on and is still listening (60 s by default). The card shows "Keyless cars in range"
    - The thief is within range (25 m by default) of **both** the owner and the car when the owner locks or unlocks it
    - The owner does not carry a **signal blocker**
    - **Players' own cars can be caught too** is on, if it is a player's car
    - There are enough police online, if you set **Police needed online**
  </Accordion>

  <Accordion title="The key emulator opened the car, but it doesn't start">
    That is normal: the emulator only opens the doors. The thief still has to [hotwire](/vehicles-keys/guides/hotwire-and-search) the car.
  </Accordion>

  <Accordion title="How does an owner know a thief copied the key?">
    Only if the car has an alarm of the level chosen in **Key cloning > Warn the owner** (level 2 or more by default). The owner gets a message and a mark on the map, and the key in their keys list says **copied?** until they change the lock.
  </Accordion>

  <Accordion title="Players can't break the windows of player-owned cars">
    That is the default. Turn on **Players can break the windows of player-owned cars** in Settings, or pick the **Serious RP** or **Hardcore** [theft preset](/vehicles-keys/guides/theft-presets).
  </Accordion>

  <Accordion title="The cars of another script are locked and players can't get in">
    **Lock parked NPC cars** can also lock cars spawned by other scripts. Turn it off, or give the keys of those cars from that script with [Give keys to player ID](/vehicles-keys/server/give-keys-to-player-id).
  </Accordion>
</AccordionGroup>

## Garages and dealerships

<AccordionGroup>
  <Accordion title="A player has to hotwire the car they just bought">
    See [Fix hotwiring bought car](/vehicles-keys/fix-hotwiring-bought-car) and [Garages and dealerships](/vehicles-keys/integrations/garages-and-dealerships).
  </Accordion>

  <Accordion title="My own car shows Temporary in the keys list and I can't give copies">
    A garage or a shop sent the old `vehiclekeys:client:SetOwner` event, and it turned the key of your car into a temporary one. After a restart it is **Owned** again. To fix it for good, replace that event in the garage: the recipes for qb-garages, qbx_garages and qb-vehicleshop are in [Garages and dealerships](/vehicles-keys/integrations/garages-and-dealerships).
  </Accordion>

  <Accordion title="Hitch warning / Performance">
    The automatic refresh of the owned cars is controlled by `CONTINUOUSLY_REFRESH_PLAYERS_OWNED_VEHICLES` in `vehicles_keys/integrations/sv_integrations.lua`. If your server shows hitches, check that `USE_OLD_REFRESH_METHOD` is `false`: the old method is slower.

    If you disable the automatic refresh, you'll have to use the exports from the documentation to refresh a player's owned vehicles (for example after they buy a new vehicle from a shop). See [Garages and dealerships](/vehicles-keys/integrations/garages-and-dealerships).

    <Note>
      Integration with other external scripts is completely up to you.
    </Note>
  </Accordion>

  <Accordion title="Cannot enter vehicle">
    If you can't enter a vehicle after destroying its window, it means you still have the `qb-vehicleskeys` script started.

    Remove it to solve the issue.
  </Accordion>
</AccordionGroup>
