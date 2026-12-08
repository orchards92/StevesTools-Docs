---
title: "Clean Copy"
parent: "General"
nav_order: 3
permalink: /tools/clean-copy/
---

# Clean Copy

Copies elements without their instance text data, so the copies don't carry over things like
Trimble point IDs.

<video controls autoplay muted loop playsinline style="max-width: 100%;">
  <source src="{{ '/images/clean-copy/clean-copy-demo.mp4' | relative_url }}" type="video/mp4">
</video>

## How to use

1. **Select the element(s) and click Clean Copy**, or click Clean Copy first and then select them
   (click **Finish** on the Options Bar when done).
2. **Click the point to copy from.** Snaps work as normal.
3. **Click where you want the copy to go.**

## Hold Shift for a 90° lock

Hold **Shift** while clicking **Clean Copy** and the copy is locked to straight up/down/left/right
from the point you copied from, so the new element stays lined up with the original.

## Tips

- Best use: copying a hanger without bringing its Trimble point IDs along.
- It clears **every** editable text instance parameter on the copies (Comments, Mark and so on),
  not only point IDs. Type parameters and number values are left alone.
