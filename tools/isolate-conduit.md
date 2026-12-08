---
title: "Isolate Conduit"
parent: "General"
nav_order: 7
permalink: /tools/isolate-conduit/
---

# Isolate Conduit

Temporarily hides every conduit except the ones you select, while linked models stay visible.
Revit's own Isolate would hide the links too.

<video controls autoplay muted loop playsinline style="max-width: 100%;">
  <source src="{{ '/images/isolate-conduit/isolate-conduit-demo.mp4' | relative_url }}" type="video/mp4">
</video>

## How to use

1. **Select the full run(s) of conduit you want to keep**, fittings included.
2. **Click Isolate Conduit.**

To bring everything back, use Revit's **Temporary Hide/Isolate** (sunglasses icon on the View
Control Bar) → **Reset Temporary Hide/Isolate**.

## Good to know

- Only other conduit and conduit fittings are hidden. Linked models and everything else in your
  model stay on screen, so you can still see what you're routing around.
- Nothing in the model is changed. It's a temporary hide in the active view only.
