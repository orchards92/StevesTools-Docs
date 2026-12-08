---
title: "Toggle Assemblies"
parent: "General"
nav_order: 1
permalink: /tools/toggle-assemblies/
---

# Toggle Assemblies

Temporarily hides the invisible assembly "layer" in the active view, so you can click the
individual elements inside an assembly without Tab-selecting each one.

## How to use

1. **Click Toggle Assemblies.** The view gets the usual Temporary Hide/Isolate border and you can
   now pick the elements inside assemblies directly.
2. **Click Toggle Assemblies again** to turn it back off.

## Good to know

- Nothing in the model is removed or changed. It only hides the assembly grouping, and only in
  the active view, using Revit's own Temporary Hide/Isolate.
- Because it uses Temporary Hide/Isolate, it shares that mode with anything else you have
  temporarily hidden in the view. If the view already has something temporarily hidden, the first
  click resets that instead, and clicking it to turn it off resets everything else you hid
  temporarily too.
