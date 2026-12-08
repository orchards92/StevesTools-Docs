---
title: "Select By Parameter"
parent: "Filter & Select"
nav_order: 2
permalink: /tools/select-by-parameter/
---

# Select By Parameter

**Expands your selection.** Selects every other element that has the same parameter values as the
element you start from.

![The Select By Parameter window]({{ '/images/select-by-parameter/select-by-parameter-window.png' | relative_url }})

## How to use

1. **Select one element** that has the parameter value you want more of, e.g. a conduit on the
   *LIFE SAFETY* system. You can select several, but then only parameters that are the same on all of
   them are listed.
2. **Click Select By Parameter** on the *Filter & Select* panel. The window lists the element's
   parameters with their values (box 2).
3. **Find and tick the parameter(s) to match.** Type in the search box (box 1) to find one by name.
   If you tick more than one, an element must match **all** of them to be selected.
4. **Choose where to look** (box 3):
   - **Active View Only:** only elements in the current view.
   - **Entire Model:** elements anywhere in the model.
5. **Choose which categories** (box 4):
   - **Single Category:** only elements in the same category as the one you selected (e.g. only conduit).
   - **Multi Category:** elements in **any** category with a matching value. Use this to grab conduit
     *and* conduit fittings together, e.g. a whole conduit run by its run ID.
6. **Click Select Elements.** The matching elements are selected in Revit, and the status bar says
   how many were found.

The window stays open after a search, so you can change the ticks or the scope and search again.
Click **Close** when you're done.

## Nested families: [L1] and [L2]

Parameters marked **[L1]** come from a family nested directly inside the selected element, and **[L2]**
from a family nested one level deeper (e.g. the hardware inside a hanger). Tick one of these to select
the matching **nested parts** in other elements, not the whole family.

## Tips

Great for selecting similar elements across the model, for example:

- all conduit on one **system**
- all elements with the same **eVolve_Description**
- a **whole conduit run** by its run ID, even when it isn't continuously connected (use **Multi Category**
  to include the fittings)
- all conduit of one **size**
