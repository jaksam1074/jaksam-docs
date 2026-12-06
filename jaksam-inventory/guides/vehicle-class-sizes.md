---
title: "Trunk and Glovebox Sizes per Vehicle Class"
icon: "car-side"
description: "Set how much a compact, an SUV or a van carries, right from the admin menu"
---

Each vehicle class (compacts, sedans, SUVs, vans and so on) can have its own trunk and glovebox size, set from a table in the admin menu instead of a file.

<Frame>
  ![The trunk sizes table by vehicle class in the settings](/images/vehicle-class-sizes.jpg)
</Frame>

## Change a size

1. Open `/inventory` → **Settings** → **Trunk and glovebox by vehicle class**
2. Pick **Trunk** or **Glovebox** above the table
3. Change **Max weight (kg)** or **Slots** of a class
4. Click **Apply changes**

The table comes filled with the sizes your server uses today, and the class names are the ones of the game. A change applies the next time that trunk or glovebox opens, no restart needed. Leave a field empty, or 0, to use the default: the field shows which one in grey.

<Note>
  A class greyed out with **None (vehicles.lua)** has no trunk or no glovebox at all, as set in `vehicles.lua`.
</Note>

## Which size wins

From the most specific to the most general:

1. A size set for a single car model in `jaksam_inventory_data/_data/vehicles.lua` (`trunkByModel`, `gloveboxByModel`)
2. This table
3. The class sizes of `vehicles.lua` (`trunkByClass`, `gloveboxByClass`)
4. The **Trunk** and **Glovebox** rows of **Settings** → **Inventory sizes**, which now say they are only used by the classes left empty

## For servers that update

Nothing changes: the table shows the sizes you already had, and only the numbers you change are saved. A class you never touch keeps following `vehicles.lua`.
