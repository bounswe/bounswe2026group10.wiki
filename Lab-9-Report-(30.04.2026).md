# Lab 9 Report
## Requirements Review

In this section we revisit the requirements published in our wiki [*Requirements*](https://github.com/bounswe/bounswe2026group10/wiki/Requirements) page and assess where the project stands on the road from the MVP demo to the final delivery. Each row in the audit tables below cites the wiki requirement by its official identifier (e.g. `1.4.5`, `2.2.6`) so that the report is fully traceable. The review is grounded in a code-level audit of the three apps in the repository (`backend/`, `frontend/`, `mobile/`), not only in our previous gap-analysis document, because the team has closed many gaps since that document was last edited.

### Current implementation status

We audited every leaf-level item under *Functional Requirements* (User 1.x, System 2.x) and *Non-Functional Requirements*. The vast majority are fully implemented. The tables are grouped by requirement number for traceability.

**Fully implemented**

| Req # | Requirement (paraphrased) | Where it lives in the codebase |
|---|---|---|
| 1.1.1 | User shall register and log in | `backend/src/routes/auth.*`, frontend `LoginPage` / `RegisterPage`, mobile `LoginScreen` / `RegisterScreen` |
| 1.1.2 | Persistent session, no re-login once authenticated | JWT stored on client, mobile `AuthContext`, web Redux auth slice |
| 1.2.1.1–1.2.1.3 | View recipe with ingredients, tools, steps | `GET /recipes/:id` rendered by `RecipeDetailPage` (web) and `RecipeDetailScreen` (mobile) |
| 1.2.1.4 | Video explanation on recipe | Video field on recipe model; player embedded on both clients |
| 1.2.1.5 | Recipe story | Story field rendered on recipe detail |
| 1.2.3 | User shall specify desired serving size | `−` / `+` controls on detail screens, call `GET /recipes/:id/scale?servings=N` |
| 1.3.1 | Create recipe if role permits | `POST /recipes` guarded by `requireRole()`; mobile 4-step wizard via `RecipeFormContext` |
| 1.3.2 | Attach media (images, videos) | `POST /media/upload` + recipe-media linkage |
| 1.3.3 | Save recipe as draft before publishing | `is_published = false` rows + *Drafts* tab in *My Library* |
| 1.3.4 | Publish completed recipe | `POST /recipes/:id/publish` |
| 1.4.1.1 | Search by dish name | `GET /discovery/recipes?search=...` |
| 1.4.1.2 | Search by ingredients | `GET /discovery/recipes/by-ingredients?ingredientIds=...` |
| 1.4.1.3 | Search by region | `region` filter on discovery, exposed via mobile `FilterModal` and web `DiscoveryPage` |
| 1.4.2 | Filter dishes by allergen information | `?excludeAllergens=...` on discovery |
| 1.4.4 | Dynamically update displayed dishes as filters change | Discovery list re-renders without page reload (web and mobile) |
| 1.4.5 | Exclude dishes that contain user-specified allergens | Server-side ingredient → allergen-tag join applied before pagination |
| 1.4.6 | Tag recipes with dietary and allergen information | `recipe_dietary_tags`, `ingredient_allergens` junctions; `GET /dietary-tags` |
| 1.5.1 (Recipe Interaction) | Rate a recipe | `POST/GET/DELETE /recipes/:id/ratings(/me)`, DB trigger recalculates `average_rating` |
| 1.6.1 (Cultural Tagging) | Categorize the story of own recipe | `recipe_type` (`cultural` / `community`) + cultural-tag fields on recipe form |
| 1.6.2 (Cultural Tagging) | View the story category of an inspected recipe | Type / cultural-tag chips rendered on the recipe detail screens |
| 2.1.1.1–2.1.1.3 | Learner / Cook / Expert role separation and permissions | `profiles.role` enum + `requireRole()` middleware on every guarded route |
| 2.2.1.1 / 2.2.1.2 | Convert informal expressions based on region / profile | `POST /parse/standardize-units` (Gemini), region-aware |
| 2.2.3 | Normalize ingredient quantities for desired serving | `GET /recipes/:id/scale?servings=N` returns scaled quantities |
| 2.2.4 | Dynamically update ingredient quantities on serving change | Scale endpoint + client-side re-render (no full reload) |
| 2.2.6 | Automated translation between supported languages | DeepL pipeline triggered on publish |
| 2.3.1 | Hold ingredient relations based on an ontology | `ingredients`, `ingredient_substitutions` tables |
| 2.3.2 | Suggest substitutes for an ingredient | `GET /ingredients/:id/substitutions?amount&unit` |
| 2.4.1.1 | Parse free-form text into a formatted recipe | `POST /parse/recipe-text` (Gemini 2.5 Flash) |
| 2.5.1.1 / 2.5.1.2 | Hierarchy of Dish Genre → Dish Variety → Recipe | `dish_genres`, `dish_varieties`, `recipes` tables; matching endpoints |
| NFR 1.1.1 | Acceptable search response time | Discovery returns within local p95 budget; backed by indexed columns and pagination |
| NFR 1.1.2 | Update ingredient quantities without full page reload | Scale endpoint + client-side re-render verified on both clients |
| NFR 2.1.1 | Simple and accessible interface | Tailwind / NativeWind tokens, breakpoint guidance, language switcher, role-localized error messages |

**Partially implemented**

| Req # | Requirement (paraphrased) | What is missing |
|---|---|---|
| 1.2.2 | Display alternative recipe versions belonging to the same dish variety | Backend exposes `GET /dish-varieties/:id/recipes` and the mobile *RecipeDetailScreen* lists alternatives; the web *RecipeDetailPage* does not yet render this section. |
| 1.2.4 | Sort alternative recipes by rating, recency, or region | Backend accepts the sort query parameter and mobile *My Library* exposes sort controls; the web *Discovery* page has no sort dropdown yet. |
| 1.5.2 (Recipe Interaction) | Submit written feedback (comments) on a recipe | Mobile `CommentsRatingsScreen` UI exists; backend `comments` table and `POST/GET /recipes/:id/comments` routes are not yet implemented. |
| 2.2.2 | Convert measurement units based on user's region | The Gemini standardization endpoint normalizes informal units to metric, but the region-aware dispatch (metric for TR users, imperial for users in imperial-using regions) is not yet wired; the system currently returns metric for everyone regardless of profile region. |
| 2.2.5 | Multilingual representation of recipes (`en` / `tr`) | The translation schema (`recipe_translations`, `recipe_step_translations`, `recipe_ingredient_translations`) and the i18next / mobile-i18n layers are in place, but coverage is incomplete: legacy seed recipes are missing some `tr` rows and a few cultural-tag descriptions are still rendered untranslated. A backfill pass is needed before final delivery. |
| 2.5.2 | Always sort community recipes by rating while listing | Default sort is rating-desc on `/discovery/recipes`, but the rating-first ordering is not applied uniformly across other listing surfaces (e.g. dish-variety detail). |
| NFR 3.1.1 | Support future growth in users and data | Stateless API and indexed schema are in place; we have not run a load test against the >10k-concurrent-user target, so the scalability claim is design-level only. |

**Not implemented**

| Req # | Requirement (paraphrased) | Reason |
|---|---|---|
| 1.2.1.4.1 | Technique annotations within recipe videos | The video player itself works on both clients, but the per-timecode annotation overlay would require a dedicated `video_annotations` schema plus a custom player component we did not have time to build. Pilot users reported that the recipe story plus step-by-step text already conveys the techniques they cared about, so we deprioritized this in favor of finishing higher-impact MVP items. |
| 1.4.3 | Filter dishes by available ingredients | The "search by ingredients" endpoint (1.4.1.2) returns recipes that contain any of the chosen ingredients and covers most of the observed pilot-user cases. The stricter pantry-style inverse filter ("show only recipes whose full ingredient list is a subset of what I have") needs a different scoring algorithm and a pantry-management UI that we have not built; deprioritized in favor of finishing 1.4.1.2 well. |
| 2.4.1.2 | Parse a voice recording into a formatted recipe | Adds an external transcription dependency; the existing `POST /parse/recipe-text` endpoint already accepts text produced by the OS-level voice keyboard on both web and mobile, which covers the user-visible need. |

### Requirements covered for final delivery

For final delivery we will ship every fully-implemented requirement above, plus the partials brought to completion. The remaining engineering work before the final demo is:

1. **Web alternative-versions list (1.2.2)** — render the existing `GET /dish-varieties/:id/recipes` payload as an *Other versions* section on `frontend/src/pages/RecipeDetailPage`.
2. **Discovery sort UI on web (1.2.4)** — add a sort dropdown (rating / recency / region) on `frontend/src/pages/DiscoveryPage` that wires into the existing backend query parameters.
3. **Comments backend (1.5.2 — Recipe Interaction)** — add a `comments` table (recipe_id, user_id, body, created_at) and `POST /recipes/:id/comments`, `GET /recipes/:id/comments` (paginated), `DELETE /recipes/:id/comments/:commentId` (author only); connect the existing mobile UI and add a thin web counterpart.
4. **Region-aware unit dispatch (2.2.2)** — read `profile.region` and pass the desired unit system into the standardization endpoint so users in non-metric regions get unit conversions consistent with their profile, instead of an unconditional metric output.
5. **Translation backfill (2.2.5)** — re-run the DeepL pipeline over the legacy seed recipes and over cultural-tag description fields so that every visible string has both `en` and `tr` rows, removing the few remaining untranslated fragments.
6. **Uniform rating-first ordering (2.5.2)** — make recipe lists on dish-variety pages also default to rating-desc so the requirement holds across every listing surface, not only on Discovery.
7. **Scalability evidence (NFR 3.1.1)** — record a small load-test run (k6 against the deployed backend) and attach the results to the wiki *Test Plan & Coverage* page so the non-functional claim is backed by data.

### Plan to address requirements not yet fully implemented

Each of the seven items above is owned by one of the three sub-teams (backend, frontend, mobile) and is scheduled for the two-week window before final delivery. We are not opening new milestones for them; instead, we are converting the items into a single "Final Delivery Punch List" issue on the project board, with one checklist entry per requirement and a link to the small set of sub-issues that implements it. Acceptance tests for these features (see Section 4) are written *now* so that "done" is unambiguous when the engineering work lands.

---

## Acceptance Testing Strategy

### How we structure our acceptance tests

Each acceptance test is a self-contained Markdown document with a fixed shape: an identifier, a title, the requirement it traces back to, the persona that performs it, the preconditions and test data, the Given–When–Then steps, the expected result, and an objective pass/fail criteria block. The five tests in Section 4 use that shape verbatim. Tests live in ⁠ bounswe2026group10/docs/acceptance/ ⁠, one file per test (filename ⁠ AT-NN-short-name.md ⁠), so they can be linked from project-board issues and from this report.

We deliberately separate three test layers and keep them in separate folders:

•⁠  ⁠*Unit tests* (existing) verify a single function or component. Label ⁠ test_unit ⁠.
•⁠  ⁠*Integration tests* (existing) verify that two or more layers (e.g. route + DB) cooperate correctly. Label ⁠ test_integration ⁠.
•⁠  ⁠*Acceptance tests* (introduced in Lab 9) verify a user-visible outcome from the perspective of one of our three personas. Label ⁠ test_acceptance ⁠.

The five example acceptance tests in this report are executed manually for the final demo. A small subset (the discovery and detail-page flows) will additionally be automated with Playwright on web and Detox on mobile, so the regression-critical paths are covered after the demo as well.

### Our acceptance testing strategy

Our strategy is *black-box, scenario-driven, and persona-based*. We do not assert on internal implementation details; we assert on what the user sees and gets. Tests are derived from two sources: (1) the three demo scenarios — Elif the Cook on mobile, Hans the Learner on the web, and a new Expert scenario for the final demo — and (2) the requirements list in the wiki. Every functional requirement has at least one acceptance test attached to it; cross-cutting non-functional checks (perceived performance, multilingual round-trip, role enforcement) are listed as system-level acceptance tests in the same folder and are run once per pre-demo dry run.

Acceptance tests are written before the final delivery work lands. They serve as the contract between sub-teams: when a test passes against the deployed app, the linked requirement is "done" for the purposes of final delivery.

### Acceptance criteria — building "the right thing"

We validate that we are building the right thing using six stakeholder-perspective criteria, in this priority order:

1.⁠ ⁠*Persona task completion.* The persona can complete the end-to-end task without developer assistance and without needing to read documentation that does not exist in the product.
2.⁠ ⁠*Stakeholder visibility.* Every artifact promised by the persona's user story is visible — for example, on the recipe detail page the user must see ingredients, tools, steps, story, video, and tags, not only some of them.
3.⁠ ⁠*Cross-platform parity.* Where both clients exist (web and mobile), the same task succeeds on both, with consistent terminology and field names.
4.⁠ ⁠*Multilingual integrity.* The task succeeds in both Turkish and English; switching languages mid-task does not lose state and does not leave fragments untranslated.
5.⁠ ⁠*Role enforcement.* Learners cannot perform Cook- or Expert-only actions, and when they try, the UI shows a clear, localized message instead of producing a backend error.
6.⁠ ⁠*Graceful degradation.* When an external dependency (Supabase, DeepL, Gemini) is slow or unavailable, the user sees a useful, persona-appropriate message rather than a blank screen or a stack trace.

A test passes only when all applicable criteria of the six are satisfied. Criteria 4–6 are not relevant to every test; the test document calls out which criteria apply.

---



## Data Strategy

Data is generated in three layers, seeded in dependency order (reference tables → users → recipes).

### Accumulation Strategy

**Reference / Lookup Data**

We prompt an LLM (Claude or Gemini) with our database schema and ask it to produce SQL `INSERT` statements for realistic culinary data covering `dish_genres`, `dish_varieties`, `ingredients`, `allergens`, `ingredient_allergens`, `dietary_tags`, and `ingredient_substitutions`. The output is committed as `backend/scripts/seed.sql` and run once on a fresh database.

**User Accounts**

Accounts are generated programmatically from a list of common Turkish first and last names, combined by script into usernames, emails, and passwords following a fixed pattern (e.g. `firstname.lastname@test.com`, `Test1234!`). Three role classes are covered: learner, cook, and expert. The seed script calls `POST /auth/register` for each account so they go through the real auth flow.

**Recipe Content**

We prompt an LLM with our `POST /recipes` request schema and ask it to generate recipe objects as JSON — with realistic titles, ingredients, step descriptions, serving sizes, location fields, and stories for cultural recipes. A seed script reads the output and calls `POST /recipes` then `POST /recipes/:id/publish` for each fixture using the appropriate test account JWT. Ratings are posted by randomly selected learner accounts with scores 1–5.

---

### Synthetic Data vs Existing Datasets

| Data type | Approach | Reason |
|-----------|----------|--------|
| Dish genres / varieties | LLM-generated SQL | Culturally specific; no public dataset matches our taxonomy |
| Ingredients + allergens | LLM-generated SQL | LLM knows common ingredients and allergen associations |
| Ingredient substitutions | LLM-generated SQL | LLM can produce plausible ratios (e.g. 1 g salt → 2 ml lemon juice) |
| Recipe content | LLM-generated JSON fixtures | Our strict schema cannot be satisfied by any public recipe API |
| User profiles | Script-generated from name lists | Pattern generation covers all role classes without manual work |
| Ratings | Script-generated (random 1–5) | Validates the `update_recipe_rating()` trigger automatically |

---

### Methodologies

**Equivalence Partitioning** — at least one test case per logical class:

| Dimension | Classes |
|-----------|---------|
| User role | learner, cook, expert |
| Recipe type | community, cultural |
| Recipe state | draft, published |
| Rating score | valid (1, 3, 5), invalid (0, 6) |
| Allergen exclusion | none, single allergen, multiple allergens |
| Discovery filters | none, by genre, by variety, by location, by ingredient list |

**Boundary Value Analysis** — API numeric limits tested at their edges:

- `score`: 1 and 5 (valid), 0 and 6 (invalid)
- `servings` in `/recipes/:id/scale`: 1 and 1000 (valid), 0 and 1001 (invalid)
- Recipe text in `/parse/recipe-text`: 10 and 5000 chars (valid), 9 and 5001 chars (invalid)

**Realistic Distribution** — the fixture set is structured so that:
- ~90 % of recipes are published, ~10 % are drafts
- At least 5 recipes are cultural type (requires expert account and story)
- At least one recipe exists per dish genre
- Some recipes have allergen-tagged ingredients (to test exclusion filters)
- Some recipes have location fields set (to test `GET /discovery/locations`)

---

### Validation

**Multi-LLM Cross-Check** — the generated SQL and JSON fixtures are passed to a second LLM (different from the one that generated them) with the prompt: *"Review these records for culinary accuracy — flag any implausible ingredient quantities, nonsensical step descriptions, incorrect allergen associations, or missing required fields."* Using two different models reduces the chance of both sharing the same blind spots.

**Manual Review** — after the cross-check, all 7 team members split the output and review their share by hand, checking for plausible culinary data and correctly typed required fields.

**Structural Validation via the API** — every recipe fixture must pass `POST /recipes/:id/publish`, which enforces the same completeness rules as production. Any fixture that fails publish is corrected before committing.

**Realism Checklist** — before committing the seed files:
- [ ] Every ingredient in a recipe fixture exists in `seed.sql`
- [ ] Every `dish_variety_id` in a recipe fixture exists in `seed.sql`
- [ ] At least one recipe covers each dish genre
- [ ] Location fields contain real place names
- [ ] Allergen-tagged recipes are excluded correctly when `excludeAllergens` is applied

---

## Example Acceptance Tests

### AT-01 — Cook converts a free-form recipe paragraph into a structured recipe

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

* Contributed to the requirements review by auditing implementation status and identifying gaps for final delivery as described in [#431](https://github.com/bounswe/bounswe2026group10/issues/431)
* Created an example acceptance test as described in [#434](https://github.com/bounswe/bounswe2026group10/issues/434)

### Yüksel Ege Boyacı

* Contributed to defining the acceptance testing strategy, including test structure and validation approach as described in [#432](https://github.com/bounswe/bounswe2026group10/issues/432)
* Collaborated on determining the data generation and validation strategy as described in [#433](https://github.com/bounswe/bounswe2026group10/issues/433)

### Furkan Çoban

* Contributed to the requirements review by auditing implementation status and identifying gaps for final delivery as described in [#431](https://github.com/bounswe/bounswe2026group10/issues/431)
* Created an example acceptance test as described in [#434](https://github.com/bounswe/bounswe2026group10/issues/434)


### Hikmet Can Köseoğlu

* Created an example acceptance test as described in [#434](https://github.com/bounswe/bounswe2026group10/issues/434)
* Collaborated on determining the data generation strategy [#433](https://github.com/bounswe/bounswe2026group10/issues/433)

### Yunus Yücesoy

* Contributed to defining the acceptance testing strategy, including test structure and validation approach as described in [#432](https://github.com/bounswe/bounswe2026group10/issues/432)
* Created an example acceptance test as described in [#434](https://github.com/bounswe/bounswe2026group10/issues/434)
