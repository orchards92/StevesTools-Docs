---
title: "Select Similar"
parent: "Filter & Select"
nav_order: 3
permalink: /tools/select-similar/
---

# Select Similar

**Limits your window selection to matching elements.** After you run it, dragging a selection window
only picks up elements whose parameter matches your starting element. Everything else is skipped.
It matches on **eVolve_Description** unless you change it.

<video controls autoplay muted loop playsinline style="max-width: 100%;">
  <source src="{{ '/images/select-similar/select-similar-demo.mp4' | relative_url }}" type="video/mp4">
</video>

## How to use

1. **With nothing selected, click Select Similar** on the *Filter & Select* panel.
2. **Click one element you want more of**, e.g. one hanger. This sets what to match.
3. **Click or drag a window/crossing selection** over the area. Only elements with the same
   value are picked up. Include the element you clicked in step 2 if you want it selected too.
4. **When you're done, click Finish** on the Options Bar (top left of Revit). The picked elements stay
   selected.

**If you already had elements selected** when you clicked Select Similar, it skips step 2 and matches
their values instead (any of them, if you selected several). Those elements aren't kept in the final
selection, so you'll need to pick them again with your window.

Only elements in your own model can be picked, not ones in linked models. Matching ignores upper/lower case.

## Change the parameter (Shift-click)

**Hold Shift and click Select Similar** to open its settings. Choose the parameter to match on
from the list, then click **Save**. The list includes the parameters of whatever you have selected, plus
the common eVolve ones. **Reset to Default** goes back to eVolve_Description.

The setting is saved and used every time you click Select Similar until you change it again.

## Tip

Great for picking out elements that are mixed in with others. For example, select just the hangers or
just the strut in a busy conduit rack with one window drag.
