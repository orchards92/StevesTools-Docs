---
title: "Creating a new test"
parent: "QA / QC"
nav_order: 3
permalink: /tools/qa-qc/creating-tests/
---

# QA / QC: creating a new test

Think of a test like a quiz for your model. The **categories** and **scope filter** decide which
elements take the quiz, and the **buckets** are the answers they can give. Each bucket has **rules**
that decide which elements fall into it. Anything that doesn't match any bucket shows up as **Unmatched**.

**Tip:** open the view you plan to test before you start. The editor lists the categories and
parameters found in the active view, which makes picking them much easier.

## How to create a test

1. In the QA / QC window, click **New**. To change an existing test, select it and click **Edit**.

   ![The test editor]({{ '/images/qa-qc/create-1.png' | relative_url }})

2. **Name the test** (box 1).

3. **Choose the categories the test runs on** (box 2). The number next to each category is how many
   elements of it are in the active view. Type in the box above the list to find a category.
   Below the list:
   - **Skip nested sub-components:** only test top-level families, not the parts nested inside them.
   - **Report on host family (whole assembly):** when a nested part matches, report its top-level
     family instead, so a hanger assembly counts once rather than once per part.
   - **Show Unmatched bucket:** list elements that match no bucket. Leave this on in most cases;
     it's how the test finds problems.

4. **Optional: add a scope filter** (box 3) to narrow down which elements in those categories are
   tested. For example, the *Strut Type* test only wants strut, not every conduit fitting, so its scope filter is
   *eVolve_Description contains Strut*.

5. **Create the buckets** (box 4). Click **Add** for each bucket and type its name in **Bucket name**.
   **Up** and **Down** set the order they appear in the results.

6. **Write the rules for each bucket** (box 5). Select a bucket on the list, then build its rules:
   - Click **+ Rule**, then pick a parameter, a condition and a value. Start typing a parameter name
     to search the list.
   - **Match** decides how the rules combine: **ALL rules (AND)** means an element must pass every
     rule; **ANY rule (OR)** means passing one is enough.
   - **+ Group** adds a set of rules with its own ALL/ANY setting, for things like
     *"contains 7/8in AND (contains B2B OR contains back to back)"*.
   - Click **X** to remove a rule.

7. **Click Save**, then **Run** the new test to check it does what you expect. Use **Check Selected**
   on an element in the wrong bucket to see which rule caught it.

## Rule conditions

| Condition | Matches when the parameter... |
|---|---|
| equals / does not equal | is (or isn't) exactly the value |
| contains / does not contain | has (or doesn't have) the value anywhere in it |
| begins with / ends with (and *does not*) | starts or finishes with the value |
| greater than / greater or equal / less than / less or equal | compares as a number, e.g. a length or size |
| in list / not in list | is one of a comma-separated list, e.g. `EMT, RMC, IMC` |
| is empty / has value | is blank, or has anything in it |
| exists / does not exist | is on the element at all |

Text comparisons aren't case sensitive. If a parameter is blank on the element, the type's value
is used instead.

A parameter name with a **gold border** wasn't found on any element of the checked categories in this
view. It's still allowed (it may exist in another view), but double-check the spelling.
