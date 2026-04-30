# Lab 9 Report
## Requirements Review
Write your requirements review.

## Acceptance Testing Strategy
Write your acceptance testing strategy

## Data Strategy
Write your data strategy

## Example Acceptance Tests

Hikmet Can Köseoğlu:

### AT-03 — Learner changes serving size and ingredient quantities recalculate proportionally

•⁠  ⁠*ID:* AT-03
•⁠  ⁠*Linked requirement:* System Req 2.2.3 — Adjust ingredient quantities for serving size
•⁠  ⁠*Persona:* Learner (Hans)
•⁠  ⁠*Author:* Hikmet Can Köseoğlu

*Preconditions*

•⁠  ⁠Hans is on the recipe detail page of a curated recipe whose default servings = 4.
•⁠  ⁠The recipe contains at least one integer-quantity ingredient (e.g. 2 eggs) and one fractional-quantity ingredient (e.g. 1.5 cups flour).

*Test data*

Recipe: ⁠Hingel

*Steps*

•⁠  ⁠*Given* Hans sees Servings: 4 with ⁠ − ⁠ and ⁠ + ⁠ controls,
•⁠  ⁠*When* he taps ⁠ + ⁠ five times to reach Servings: 9,
•⁠  ⁠*Then* the app calls ⁠ GET /recipes/:id/scale?servings=9 ⁠ and the ingredient list rerenders with each quantity multiplied by 9/4.
•⁠  ⁠*And then* the integer ingredient 2 eggs is shown as 4.5 eggs (or 4–5 eggs if rounding is enabled per the design spec).
•⁠  ⁠*And then* the fractional ingredient 1.5 cups flour is shown as 3.375 cups flour or rounded to a sensible kitchen value documented in the design spec.

*Expected result:* Quantities scale proportionally and the list re-renders without a full-page reload.

*Pass/fail criteria*

•⁠  ⁠Servings control responds within 200 ms of tap.
•⁠  ⁠Quantities are mathematically correct to the displayed precision.
•⁠  ⁠Non-integer scaling is handled (no division-by-zero or NaN).
•⁠  ⁠Step text referencing quantities (e.g. "add the 2 eggs") is updated or clearly marked as a known limitation in the test report.


## Individual Contributions

### Ahmet Baha Bayrakçıoğlu


### Yüksel Ege Boyacı


### Furkan Çoban


### Hikmet Can Köseoğlu


### Yunus Yücesoy

