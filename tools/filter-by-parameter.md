---
title: "Filter By Parameter"
parent: "Filter & Select"
nav_order: 1
permalink: /tools/filter-by-parameter/
---

# Filter By Parameter

**Narrows down your current selection.** Shows every parameter of all the elements you've selected,
with all their values at once, and lets you keep only the elements with the values you pick.

![The Filter By Parameter window]({{ '/images/filter-by-parameter/filter-by-parameter-window.png' | relative_url }})

## How to use

1. **Select the elements you want to work with** in Revit.
2. **Click Filter By Parameter** on the *Filter & Select* panel.
3. **Find the parameter on the left.** Type in the box above the list to search for it by name.
4. **Pick the values you want to keep on the right.** The right side lists every value of that parameter
   across your selection, with how many elements have it, e.g. *EMERGENCY (8)*. Elements with no
   value show as **&lt;empty&gt;**.
5. **Optional: filter by more than one parameter.** Click another parameter on the left and tick its
   values too. Your ticks on the first parameter are kept, and the second parameter's list only shows
   values from elements that still match the first. The status bar at the bottom shows how many
   elements match so far.
6. **Click Filter Selection.** The window closes and your Revit selection is cut down to the
   matching elements. Click **Cancel** to leave the selection as it was.

### How multiple ticks combine

- **Several values of one parameter:** an element needs **any one** of them.
- **Values on several parameters:** an element must match **every** parameter.

**Select All** / **Unselect All** tick or untick every value of the current parameter.
**Clear Selection** removes your ticks on **all** parameters, so you can start over. It doesn't change
your Revit selection.

## Tip

One of the handiest uses is simply **seeing the values**. When you select several elements, Revit's
Properties palette shows **&lt;varies&gt;** for anything that differs. Filter By Parameter lists every
actual value and how many elements have each one. Look, then click **Cancel**.
