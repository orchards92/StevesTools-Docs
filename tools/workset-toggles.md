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

## Adding the standard worksets to a project

If a project doesn't have the standard HB worksets yet, the Configure window can create them for you.

1. **Open Configure Worksets** (click the arrow under Configure Worksets and pick Configure Worksets).
2. **Click Add Standard Worksets** at the bottom of the window, next to Open Config Folder.
3. **Read the summary.** It lists the worksets that were created and the ones that were already in
   the project.
4. **The dropdowns update straight away.** Any button that didn't have a workset yet is matched to
   its new workset automatically. Click **Save** to keep the setup.

It adds any of these worksets that the project doesn't already have:

| Workset | Visible in all views |
|---|---|
| Architectural Model | Yes |
| Structural Model | Yes |
| Assembly | Yes |
| Coordination Model | No |
| Point Cloud | No |
| CAD Links | No |
| MEP Models | No |
| Design MEP | No |
| HB_Review | Yes |

- **Existing worksets aren't changed.** The tool ignores capital letters when it checks a name, so if
  the project already has "cad links", it won't add "CAD Links".
- **Your active workset stays the same.** The new worksets are added, but you keep working on
  whichever workset was active before.
- **HB_Review** is added to the project only. It doesn't have its own toggle button.
- **The project must be workshared.** If it isn't, the tool says so and doesn't change anything. Turn
  on worksharing yourself (Collaborate tab > Worksets), then click Add Standard Worksets again.
- **Sync with Central** to share the new worksets with the rest of the team, just as when you add
  worksets by hand.

## Everyday use

**Click the arrow under Configure Worksets and pick a workset.** It switches between shown and hidden
in the active view. After that, the big button runs the last workset you picked, so toggling it again is
one click.

## Tips

Great for quickly showing or hiding coordination models, point clouds or linked models.

## Good to know

- **Views with a view template:** if the template controls workset visibility, the tool can't change it.
  It tells you which template is in charge, so you can edit the template or remove it from the view.
