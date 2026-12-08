---
title: "Worksets"
nav_order: 6
permalink: /tools/workset-toggles/
---

# Worksets

Shows or hides a workset in the active view with one click.

![The Worksets dropdown on the ribbon]({{ '/images/worksets/worksets-dropdown.png' | relative_url }})

## One-time setup per project

1. **Click the arrow under Configure Worksets and pick Configure Worksets.**
   If you click a workset button before setting up, the tool offers to open this window for you.

   ![The Configure Workset Toggle Groups window]({{ '/images/worksets/worksets-configure.png' | relative_url }})

2. **The left column lists the eight buttons** (Architectural Model, Structural Model, and so on).
   Their names are fixed.
3. **On the right, pick which of the project's worksets each button controls.**
   If the project uses the standard HB worksets, they're matched up for you automatically. The
   status bar at the bottom tells you if any button is still missing a workset.
4. **Click Save.**

The setup is saved on your PC, once per project. It follows the central model, so it still works
when you make a new local copy. Each person sets it up once on their own PC.

## Everyday use

**Click the arrow under Configure Worksets and pick a workset.** It switches between shown and hidden
in the active view. After that, the big button runs the last workset you picked, so toggling it again is
one click.

## Tips

Great for quickly showing or hiding coordination models, point clouds or linked models.

## Good to know

- **The first click on a new view may seem to do nothing.** Worksets in a new view start on
  *Use Global Setting*, and the first click switches that to *Show*. If the workset was already
  showing, click again to hide it.
- **Views with a view template:** if the template controls workset visibility, the tool can't change it.
  It tells you which template is in charge, so you can edit the template or remove it from the view.
