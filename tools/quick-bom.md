---
title: "Quick BOM"
parent: "Filter & Select"
nav_order: 4
permalink: /tools/quick-bom/
---

# Quick BOM

Builds a bill of materials from your eVolve elements, lets you filter it, and exports it to a CSV
file you can open in Excel. **Quick BOM never changes the model.**

## Before you start

- Only elements with **eVolve_Description** and **eVolve_UnitofMeasure** filled in appear in the BOM.
  Anything else is skipped. If nothing qualifies, the tool tells you so and doesn't open.
- Parts nested inside families (up to 2 levels deep, e.g. hardware inside a hanger) are counted too.
- Lines with a UM of **LF** show a total length. Every other line shows a count.

## How to use

1. **Set up what you want to count.**
   The easiest way is a 3D view that shows only your elements. It also works on any other view.
   - **Nothing selected:** Quick BOM counts everything in the active view (linked models aren't included).
   - **Elements selected:** Quick BOM counts only your selection.

   ![A 3D view showing only the elements to count]({{ '/images/quick-bom/quick-bom-1.png' | relative_url }})

2. **Click Quick BOM** on the *Filter & Select* panel.
   The **Source** line at the top of the window shows whether it used your selection or the active view.

3. **Check the BOM.** Type in the **Search** box to find lines by description.

   ![The Bill of Materials window]({{ '/images/quick-bom/quick-bom-2.png' | relative_url }})

4. **Optional: filter out what you don't want** (box 1 above).
   - **Categories:** untick a category to remove it, like Revit's Visibility/Graphics.
   - **Filter rules:** choose **Filter out** or **Keep only**, then a parameter, a condition and a value,
     then click **Add Filter** (or press Enter). Each filter appears as a tag below; click its **✕** to
     remove it, or **Clear All** to remove every filter.
   - Parameters that start with **BOM:** act on the BOM lines themselves. For example,
     *Filter out where BOM: UM equals ASM* removes assembly lines.
     Any other parameter acts on elements. Filtering out a family also removes the parts nested inside it.
   - Your filters are remembered the next time you open Quick BOM. To keep a set you use often, click
     **Save Set...** and give it a name. Load it later from the **Filter set** list.

5. **Click Export...** (box 3) to open the **Export Configurator**.
   Changes you make here only affect the exported file. The model and the BOM window stay as they are.

   ![The Export Configurator]({{ '/images/quick-bom/quick-bom-3.png' | relative_url }})

6. **Tick the lines you want in the file** (box 1). Use **Select All** / **Select None** to tick or untick
   everything. To change several at once, Ctrl-click or Shift-click the lines, then press **Space**.

7. **Combine lines that are the same item spelled differently** (box 2).
   Ctrl-click the lines, click **Combine**, then pick the description to keep or type a new one.
   Only lines with the same UM can be combined; their counts or lengths are added together.
   - Tick **Remember this merge for future exports** to have it applied automatically next time.
     **Saved Merges...** lists the remembered ones and lets you remove them.
   - **Suggested Merges** lists lines that look like the same item written differently. They are
     marked **Possible duplicate** in the *Notes* column. Combined lines show **Combined (n)**; hover over
     it to see what went into it.
   - **Uncombine** splits a combined line back apart. **Reset** starts the export over from the BOM.

8. **Click Export CSV** (box 3) and choose where to save it.
   The file is named after the view (or "Selection") and today's date, and has the columns
   *Count, Length, UM, Description*. Quick BOM remembers the folder you last saved to.

## Select in Model

To find the elements behind a BOM line, click the line in the BOM window, then click **Select in Model**.
The window closes and those elements are selected in Revit.
