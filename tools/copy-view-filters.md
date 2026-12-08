---
title: "Copy View Filters"
parent: "General"
nav_order: 8
permalink: /tools/copy-view-filters/
---

# Copy View Filters

Copies view filters, and their graphic overrides, from any view onto the one you have open.

![The Copy View Filters window]({{ '/images/copy-view-filters/copy-view-filters-window.png' | relative_url }})

## How to use

1. **Open the view you want to add the filters to.**
2. **Click Copy View Filters.** The view you have open is shown at the top right as the target.
3. **Find the view that has the filters you want.** Type in the search box (box 1) to narrow the
   list, then click the view (box 2).
4. **Tick the filters you want to copy** in the right pane (box 3), then click
   **Copy to Active View**.

The window stays open, so you can pick another view and copy more. The status bar at the bottom
shows what was copied. Click **Close** when you're done.

## Tips

- The filter's **overrides come with it**. For example, if a filter colours elements, the colour
  is copied to your view too. Whether the filter is enabled and whether it hides elements are
  copied as well.
- Filters already **On Active View** just get their overrides updated to match.
- A filter that can't go on your view is flagged in the list and reported in the status bar, and
  the rest still copy. This happens if your view's template controls its filters or the view
  doesn't show that filter's categories. To fix a template, either take the template off the view
  or add the filters to the template.
