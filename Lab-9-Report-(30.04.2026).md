# Lab 9 Report
## Requirements Review
Write your requirements review.

## Acceptance Testing Strategy
Write your acceptance testing strategy

## Data Strategy
Write your data strategy

## Example Acceptance Tests

### AT-01 — Cook converts a free-form Turkish recipe paragraph into a structured recipe

•⁠  ⁠*ID:* AT-01
•⁠  ⁠*Linked requirement:* System Req 2.4.1 — Recipe parsing from free-form text
•⁠  ⁠*Persona:* Cook (Elif)
•⁠  ⁠*Author:* Ahmet Baha Bayrakçıoğlu

*Preconditions*

•⁠  ⁠Elif is logged in on mobile with the ⁠ cook ⁠ role.
•⁠  ⁠The app is set to Turkish UI.
•⁠  ⁠The Gemini parser endpoint is reachable.

*Test data*

A 220-word Turkish paragraph describing a mercimek çorbası recipe with seven ingredients, three tools, and six numbered steps, including one informal measurement ("bir avuç bulgur").

*Steps*

•⁠  ⁠*Given* Elif is on the Create Recipe screen and has tapped Paste from text,
•⁠  ⁠*When* she pastes the paragraph and taps Parse,
•⁠  ⁠*Then* the app calls ⁠ POST /parse/recipe-text ⁠ and within 5 seconds populates the create form with a title, an ingredient list of length 7, a tools list of length 3, and a step list of length 6.
•⁠  ⁠*And when* she scrolls through the parsed result,
•⁠  ⁠*Then* the informal measurement "bir avuç bulgur" has been standardized to a metric value (e.g. ≈ 60 g) by the unit-conversion pass, with the original text preserved as a sub-label.
•⁠  ⁠*And when* she taps Save as draft,
•⁠  ⁠*Then* the recipe appears in her Drafts tab in My Library.

*Expected result:* Elif now has a valid editable draft assembled from a free-form paragraph, in fewer than 30 seconds of interaction time.

*Pass/fail criteria*

•⁠  ⁠Parser returns a result in ≤ 5 seconds for a 220-word input.
•⁠  ⁠Ingredient, tool, and step counts match the input paragraph (±1 acceptable for tools).
•⁠  ⁠At least one informal measurement is standardized to metric.
•⁠  ⁠Draft is persisted and reopens with the same content.

---

### AT-02 — Learner accepts an ingredient substitution and the ingredient list updates in place

•⁠  ⁠*ID:* AT-02
•⁠  ⁠*Linked requirement:* System Req 2.3 — Ingredient Substitution
•⁠  ⁠*Persona:* Learner (Hans)
•⁠  ⁠*Author:* Yüksel Ege Boyacı

*Preconditions*

•⁠  ⁠Hans is logged in on the web with the ⁠ learner ⁠ role.
•⁠  ⁠He is viewing a recipe whose ingredient list contains tahin with quantity 2 tablespoons.
•⁠  ⁠The substitution endpoint is reachable; peanut butter is registered as a substitute for tahin.

*Test data*

Recipe: a curated seed recipe ⁠ humus-classic ⁠ (Aegean genre).

*Steps*

•⁠  ⁠*Given* Hans is on the recipe detail page,
•⁠  ⁠*When* he clicks the tahin ingredient row,
•⁠  ⁠*Then* a modal opens listing at least one substitute with an adjusted quantity (e.g. peanut butter, 2 tablespoons).
•⁠  ⁠*And when* he selects peanut butter and clicks Apply substitute,
•⁠  ⁠*Then* the modal closes, the ingredient row in the list re-renders to show peanut butter with the substitute quantity, and a small "substituted" badge appears next to it.
•⁠  ⁠*And when* he refreshes the page,
•⁠  ⁠*Then* the original ingredient is shown again (substitution is local to his session).

*Expected result:* A learner with a missing ingredient can switch it for a known substitute and see the rest of the recipe instructions unchanged, without leaving the page.

*Pass/fail criteria*

•⁠  ⁠Substitution modal opens within 1 second of click.
•⁠  ⁠Substitute is presented with a quantity, not only a name.
•⁠  ⁠Ingredient row updates without full-page reload.
•⁠  ⁠Refresh restores the original ingredient (substitution is non-destructive).

---

### AT-03 — Learner changes serving size and ingredient quantities recalculate proportionally

•⁠  ⁠*ID:* AT-03
•⁠  ⁠*Linked requirement:* System Req 2.2.3 — Adjust ingredient quantities for serving size
•⁠  ⁠*Persona:* Learner (Hans)
•⁠  ⁠*Author:* Hikmet Can Köseoğlu

*Preconditions*

•⁠  ⁠Hans is on the recipe detail page of a curated recipe whose default servings = 4.
•⁠  ⁠The recipe contains at least one integer-quantity ingredient (e.g. 2 eggs) and one fractional-quantity ingredient (e.g. 1.5 cups flour).

*Test data*

Recipe: ⁠ pancakes-basic ⁠ from the curated seed.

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

---

### AT-04 — Learner with multiple allergies filters discovery

•⁠  ⁠*ID:* AT-04
•⁠  ⁠*Linked requirement:* FR 1.4.2 + FR 1.4.5 — Allergen filtering and exclusion
•⁠  ⁠*Persona:* Learner (Hans)
•⁠  ⁠*Author:* Furkan Çoban

*Preconditions*

•⁠  ⁠Hans is logged in on mobile.
•⁠  ⁠The seed dataset contains at least 3 recipes whose ingredients carry the gluten tag and at least 3 whose ingredients carry the soy tag, plus ≥ 10 recipes carrying neither.

*Test data*

Default discovery query (no search term, no other filter), then add allergen filters.

*Steps*

•⁠  ⁠*Given* Hans is on the Discovery screen with no filters applied and the result count N visible,
•⁠  ⁠*When* he opens the allergen filter and selects both Gluten and Soy under Exclude allergens,
•⁠  ⁠*Then* the app calls ⁠ GET /discovery/recipes?excludeAllergens=... ⁠, the result list re-renders without a full reload, and the count drops to M with M ≤ N.
•⁠  ⁠*And then* none of the visible recipe cards include an ingredient that carries the gluten or soy allergen tag, verified by tapping into two random results and confirming their ingredient list.
•⁠  ⁠*And when* he removes the Soy filter,
•⁠  ⁠*Then* the count rises to a value K with M ≤ K ≤ N and recipes containing soy reappear.

*Expected result:* Allergen exclusion is applied at the ingredient level and is reflected in the discovery results without page reload.

*Pass/fail criteria*

•⁠  ⁠Result count updates without full reload.
•⁠  ⁠No visible result violates the active exclusion filter (verified on at least 2 sampled cards).
•⁠  ⁠Removing a filter restores the appropriate recipes.
•⁠  ⁠Cross-checked: web Discovery page shows the same result count for the same filter set (cross-platform parity criterion).

---

### AT-05 — Recipe saved in Turkish is rendered correctly in English UI

•⁠  ⁠*ID:* AT-05
•⁠  ⁠*Linked requirement:* System Req 2.2.5 + 2.2.6 — Multilingual support and automated translation
•⁠  ⁠*Persona:* Cook (Elif) saves; Learner (Hans) reads
•⁠  ⁠*Author:* Yunus Yücesoy

*Preconditions*

•⁠  ⁠Elif (Cook, TR UI) has just saved and published a new recipe with title, story, ingredients, and steps in Turkish.
•⁠  ⁠The DeepL translation pipeline is reachable.
•⁠  ⁠Hans (Learner, EN UI) is logged in on a separate browser session.

*Test data*

A new recipe ⁠ karniyarik-anne ⁠ with a 60-word Turkish story, 8 ingredients, and 5 steps, freshly created during the test (not seeded).

*Steps*

•⁠  ⁠*Given* Elif has just tapped Publish,
•⁠  ⁠*When* the publish request returns success,
•⁠  ⁠*Then* within 30 seconds the rows in ⁠ recipe_translations ⁠, ⁠ recipe_step_translations ⁠, and ⁠ recipe_ingredient_translations ⁠ for ⁠ lang = 'en' ⁠ are populated for this recipe (verified through the public API by querying with ⁠ Accept-Language: en ⁠).
•⁠  ⁠*And when* Hans opens the same recipe in the English UI,
•⁠  ⁠*Then* the title, story, ingredient names, and step bodies all render in English with no Turkish fragments left over.
•⁠  ⁠*And when* Hans switches the UI language to Turkish via the language switcher,
•⁠  ⁠*Then* the same recipe re-renders in Turkish without losing his scroll position or his serving-size selection.

*Expected result:* A recipe authored in one language is fully readable in the other within the documented translation latency, and language switching is non-destructive.

*Pass/fail criteria*

•⁠  ⁠Translation rows are present for all four translatable resource types within 30 seconds of publish.
•⁠  ⁠No Turkish-only fragment is visible in the English view (verified by visual scan + a regex check for non-ASCII Turkish-specific characters in the rendered DOM).
•⁠  ⁠Language switch preserves serving-size selection and scroll position.
•⁠  ⁠If DeepL is temporarily unavailable, the UI shows a localized "translation pending" message rather than a blank field (graceful-degradation criterion).

---


## Individual Contributions

### Ahmet Baha Bayrakçıoğlu


### Yüksel Ege Boyacı


### Furkan Çoban


### Hikmet Can Köseoğlu

* Created an example acceptance test as described in [#434](https://github.com/bounswe/bounswe2026group10/issues/434)
* Collaborated on determining the data generation strategy [#433](https://github.com/bounswe/bounswe2026group10/issues/433)

### Yunus Yücesoy

