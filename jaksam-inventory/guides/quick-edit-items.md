---
title: "Quick Edit Items"
icon: "table-cells"
description: "Edit weights, stacks, rarity and labels of many items at once, like a spreadsheet"
---

The **Items** tab of `/inventory` has two views: **Browse**, which opens one item at a time, and **Quick edit**, a table you edit directly.

<Frame>
  ![The Quick edit table of the Items tab](/images/quick-edit-items.jpg)
</Frame>

## Edit

- Click a cell and type. **Enter** and the arrows move between cells, **Esc** puts back the saved value
- Changed cells are highlighted, wrong values (a word in a weight) turn red and block saving until fixed
- Tick rows on the left (Shift+click ticks a range), go to a cell and click **Fill selected rows**: its value goes into the same column of every ticked row
- Paste cells copied from Excel or Google Sheets into a cell to fill the rows below (or only the ticked ones), several columns at once too. Rows are filled by position, not by ID: keep them in the same order as the table
- **Copy table** copies the rows you see, to paste them into a spreadsheet

## Save

**Save** writes every change at once (the button counts the items changed), with one backup of your items file, and players see the new values right away. If one value is wrong, nothing is saved. **Discard changes** throws away every unsaved change, after asking.

Columns: label, weight, stackable, max per slot, rarity, closes inventory, size in the grid, expiry. Image, ID and type are read only, and everything else stays in the item editor. Items created by another script are greyed out and can't be edited here.
