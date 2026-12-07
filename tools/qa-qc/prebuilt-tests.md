---
title: "Using the pre-built tests"
parent: "QA / QC"
nav_order: 2
permalink: /tools/qa-qc/prebuilt-tests/
---

# QA / QC: using the pre-built tests

QA / QC comes with five ready-made tests. Run them the same way as any test (see
[the basics]({{ '/tools/qa-qc/basics/' | relative_url }})).

| Test | What it checks | Buckets |
|---|---|---|
| **Conduit Type** | Conduit and conduit fittings | EMT, PVC, RMC, VESDA (CPVC) |
| **Hanger Mounting Type** | Hangers | Blue Banger, Beam Clamp, Sammy X-Press |
| **Strut Type** | Strut | 7/8" Strut, 1-5/8" Strut, 7/8" B2B Strut, 1-5/8" B2B Strut |
| **Conduit Bend Degrees** | Total degrees of bends between pull points | Failed runs, Passed runs |
| **Hardware Size** | Hangers | 1/4", 3/8", 1/2" |

If you deleted or changed a pre-built test, click **Restore Prebuilt** to add back any that are
missing. It doesn't touch your own tests.

## Conduit Bend Degrees

This test works differently from the others. Instead of sorting elements into buckets, it follows
every connected **run** of conduit and adds up the bends along it. A run fails when its total is
more than the limit (360° by default).

**What counts:**
- **Bends** (conduit fittings) add their angle. eVolve smart bends count every bend in them,
  e.g. a kick 90 counts as the kick plus 90°.
- **Couplings** and straight fittings are skipped: no degrees, and the run keeps going.
- **Junction boxes, conduit bodies (LBs, etc.) and tees end the run**, and the count starts again
  on the other side.
- VESDA conduit is ignored by default.

### How to use

1. **Run Conduit Bend Degrees.** The results list every **failed run** with its total degrees and
   number of bends, then the number of passed runs and ignored elements. The line at the top
   says how many runs were checked and how many are over the limit.

   ![Conduit Bend Degrees results]({{ '/images/qa-qc/prebuilt-bends-1.png' | relative_url }})

2. **Click a failed run** (box 2) to isolate it in your view. Each run is labelled with what is at
   each end, e.g. *Outlet Box Assembly ↔ open end*.

   ![A failed run isolated in the view, with one bend selected]({{ '/images/qa-qc/prebuilt-bends-3.png' | relative_url }})

3. **Read the Run Breakdown** that opens underneath (box 3). It lists the run bend by bend,
   with each bend's degrees and the running total. The total turns red at the bend that takes the run over the
   limit, so you can see where a pull point is needed.
   - Click a bend to select it in Revit. Ctrl-click or Shift-click to select several.
   - Double-click a bend to zoom to it.
   - **Select All Bends** selects every bend in the run.

   ![Run breakdown for a failed run]({{ '/images/qa-qc/prebuilt-bends-2.png' | relative_url }})

4. **Fix the run in the model**, then click **Run** again to re-check.

**Tip:** select any piece of conduit in Revit and click **Check Selected** to jump straight to the
run it belongs to.

### Changing the limit

Select Conduit Bend Degrees and click **Edit** to change the maximum degrees per run, or to add
**ignore rules** for conduit you don't want checked. Ignored conduit isn't counted and doesn't end a run.
