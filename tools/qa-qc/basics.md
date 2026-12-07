---
title: "The basics"
parent: "QA / QC"
nav_order: 1
permalink: /tools/qa-qc/basics/
---

# QA / QC: the basics

QA / QC checks the elements in your active view against **tests**. A test sorts elements into
**buckets**, for example *EMT*, *PVC* and *RMC* for conduit type. Anything that doesn't fit any bucket
lands in **Unmatched**, which is usually what you're looking for.

The QA / QC window stays open while you work, so you can click around the model, fix things and re-run
a test without closing it. Running a test never changes the model. Only the view's isolate and colors change, and
**Reset View** clears them.

## How to use

1. **Set up your view.** Use a QA / QC view (a 3D view works best) that shows only the elements you want
   to check. A test only looks at elements visible in the active view.

   ![A 3D view showing only the elements to check]({{ '/images/qa-qc/basics-1.png' | relative_url }})

2. **Click QA / QC** on the ribbon. The window opens.

   ![The QA / QC window]({{ '/images/qa-qc/basics-2.png' | relative_url }})

3. **Pick a test from the list on the left** (box 1) **and click Run.**
   The dot and text next to each test show its last result:
   - **Green** and **OK**: every element landed in a bucket.
   - **Red**: something needs a look. For a normal test there are unmatched elements; for the
     bend test, runs are over the limit.
   - **Grey** and **not run**: the test hasn't been run yet in this session.

4. **Read the results on the right** (box 2). Each bucket shows how many elements it holds and
   what percentage of the test's elements that is. Hover over a bucket to see its rules.
   An element can fall into more than one bucket if it matches more than one.

5. **Choose how results are shown with Show as:**
   - **Isolate:** temporarily isolate the elements in the view (the default).
   - **Select:** select them in Revit, for example to edit their parameters.
   - **Color:** color them in the view with the bucket's color.

6. **Click a result row** to show its elements in the view, using the *Show as* option you picked.

7. **Optional tools** above the results:
   - **Isolate Scope** (box 3): isolate every element the test checked.
   - **Show Colors** (box 4): color every bucket at once, each in its own color.
   - **Check Selected** (box 5): select **one** element in Revit, then click this to see exactly
     how the test judged it: which rules it passed and failed, and which bucket it landed in.
     Handy for working out why something is in Unmatched.

8. **Click Reset View when you're finished.** It clears the isolate, the colors and the selection
   in the active view. Closing the QA / QC window also removes the colors it added.

## Good to know

- Results belong to the view they were run in. If you switch views, switch back or click **Run** again.
- Running a test clears any temporary hide/isolate in the view first, so hidden elements are still checked.
- Tests are saved on your PC, so your own tests are still there next time you open Revit.
