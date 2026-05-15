# Prompt Log — Ahmet Baha Bayrakçıoğlu
**Project:** Roots & Recipes (bounswe2026group10 — CMPE354)
**Tool:** Claude Code (Anthropic)
**Scope:** Final Milestone (approx. late April – mid-May 2026)

> This document contains the actual prompts and follow-up exchanges used in Claude Code sessions for each issue resolved during the final milestone. Organized by issue/feature area.

---

## Issue #419 — Implement comments API endpoints
**PR:** [#437](https://github.com/bounswe/bounswe2026group10/pull/437) | **Date:** May 1, 2026

### Session Log

**[Prompt 1]**
> I need to implement a full comments API for recipes. Look at how the existing routes are structured in `backend/src/routes/` (especially `recipes.ts`) and create a new `comments.ts` route file. Comments should be tied to recipes — a user can POST a comment with a rating (1–5) on a recipe, GET all comments for a recipe, PATCH their own comment, and DELETE their own comment. The rating should be stored alongside the comment, not as a separate entity. Use the same Zod validation and auth middleware pattern as the other routes. Also wire it up in `index.ts`.

**[Follow-up Prompt 2]**
> The `POST /recipes/:recipeId/comments` endpoint needs to update the recipe's `average_rating` automatically whenever a comment is created or updated. Write a helper that recalculates the average from all comments on that recipe and updates `recipes.average_rating`. Call it after every write operation on comments.

**[Follow-up Prompt 3]**
> Now write the test file `backend/src/__tests__/comments.test.ts`. Cover: creating a comment, getting comments list for a recipe, updating own comment, deleting own comment, trying to delete another user's comment (should fail with 403), and verifying that `average_rating` on the recipe updates correctly after a new comment. Use the same test patterns as `recipes.test.ts`.

**[Follow-up Prompt 4]**
> Update `backend/CLAUDE.md` to document the new `/recipes/:recipeId/comments` endpoints — request shapes, response shapes, and error codes.

---

## Issue #436 — Comments API endpoints — tests
**PR:** [#437](https://github.com/bounswe/bounswe2026group10/pull/437) | **Date:** May 1, 2026

*(Handled in the same session as #419 — see Prompt 3 above.)*

### Additional Exchange

**[Prompt]**
> The test for `average_rating` update is failing because the test database doesn't have a recipe with a seeded average. Fix the test to create a fresh recipe within the test, post two comments with ratings 4 and 2, then assert the average becomes 3.0.

**[Follow-up]**
> Also add a test that checks the `comment_score` field is returned in the GET comments response. What is `comment_score` supposed to be? Let's define it as upvotes minus downvotes. For now default to 0 since we don't have a voting system yet, but include it in the response shape so the frontend can consume it.

---

## Issue #453 — Add one-comment-per-user uniqueness constraint
**PR:** [#454](https://github.com/bounswe/bounswe2026group10/pull/454) | **Date:** May 2, 2026

### Session Log

**[Prompt 1]**
> Right now a user can POST multiple comments on the same recipe. We need a one-comment-per-user constraint. Add a `UNIQUE(recipe_id, user_id)` constraint to the `comments` table via a migration SQL file. Then update the POST endpoint to return a 409 with error code `COMMENT_ALREADY_EXISTS` if the user already has a comment on that recipe — check before inserting, don't rely solely on the DB error.

**[Follow-up Prompt 2]**
> Update the existing comment tests to reflect this. Add a test: user posts a comment successfully, then tries to post a second comment on the same recipe — expects 409. Also add a test that a second user can still post on the same recipe without issues.

**[Follow-up Prompt 3]**
> The `GET /recipes/:recipeId/comments` response should now include a `userHasCommented` boolean when the request is authenticated, so the frontend knows whether to show the "write a comment" form or the "edit your comment" form. Add this field.

---

## Issues #382, #398, #438 — Origin filter returns incorrect or missing results / Fix origin filter data tag mismatch
**PR:** [#439](https://github.com/bounswe/bounswe2026group10/pull/439) | **Date:** May 1, 2026

### Session Log

**[Prompt 1]**
> We have a bug: `GET /discovery?origin=Türkiye` returns zero results even though there are recipes with `origin = 'Turkey'` in the database. The discovery route does a raw string equality check. I need you to: (1) look at how origin filtering works in `backend/src/routes/discovery.ts`, and (2) create a `backend/src/utils/locations.ts` utility that maps country name aliases (e.g. "Türkiye" → "Turkey", "Turkiye" → "Turkey", "United States" → "USA" etc.) and strips diacritics/does case-insensitive matching.

**[Follow-up Prompt 2]**
> The alias map needs to be bidirectional and comprehensive. The stored values in the DB are English country names (as they appear in recipe `origin` field). The incoming query can be anything — Turkish name, English name, with or without accents. Generate a reasonable alias map covering at least: Türkiye/Turkey, Azerbaycan/Azerbaijan, Yunanistan/Greece, Almanya/Germany, Fransa/France, İtalya/Italy, İspanya/Spain, Mısır/Egypt, Çin/China, Japonya/Japan, Hindistan/India, Amerika/USA/United States. Add a `resolveOrigin(input: string): string` function.

**[Follow-up Prompt 3]**
> Now apply `resolveOrigin` in the discovery filter. Also apply it when a recipe is being created or updated — normalize the stored `origin` value before writing to DB so that `Türkiye` is never persisted; always store `Turkey`. Update `recipes.ts` accordingly.

**[Follow-up Prompt 4]**
> Write tests in `backend/src/__tests__/discovery.test.ts` for the alias resolution: querying with "Türkiye" should match recipes stored as "Turkey", querying with "turkiye" (lowercase) should also match, and an unknown alias should pass through as-is (no crash). Add at least 6 alias test cases.

---

## Issues #402, #458 — Normalize Turkish characters in search and storage
**PR:** [#459](https://github.com/bounswe/bounswe2026group10/pull/459) | **Date:** May 4, 2026

### Session Log

**[Prompt 1]**
> We have a critical bug: JavaScript's `String.prototype.toLowerCase()` does not correctly handle Turkish characters. `"İstanbul".toLowerCase()` produces `"i̇stanbul"` (with a combining dot) instead of `"istanbul"`. This is breaking all case-insensitive search across the backend. I need a `backend/src/utils/text.ts` utility with:
> - `toLowerTurkish(s: string): string` — correct Turkish-aware lowercase
> - `normalizeForSearch(s: string): string` — lowercase + strip diacritics + normalize Unicode
> - `normalizeForStorage(s: string): string` — normalizes before writing to DB (trim + collapse whitespace + normalize diacritics but keep Turkish chars intact)
> Read the existing routes to understand where string comparisons happen.

**[Follow-up Prompt 2]**
> Now go through every route file that does text comparison or storage and replace raw `.toLowerCase()` or `.toUpperCase()` calls with the new utility functions. Specifically: `discovery.ts` (search query), `ingredients.ts` (name lookup), `tools.ts` (name lookup), `units.ts` (name lookup), `dish-varieties.ts` (name search), `comments.ts` (no text search but normalize stored text). Also apply `normalizeForStorage` on all incoming name fields before inserting.

**[Follow-up Prompt 3]**
> Create `backend/src/__tests__/turkish-text.test.ts`. Write tests for:
> - `toLowerTurkish("İSTANBUL")` → `"istanbul"` (dotted İ)
> - `toLowerTurkish("IŞIK")` → `"ışık"` (dotless I)
> - `normalizeForSearch("Şeker")` → normalized form
> - `normalizeForSearch("şeker")` → same result as above
> - Composed vs. decomposed Unicode (NFD vs NFC) producing the same search key
> - An ingredient name search for "seker" matching "Şeker" in the DB
> Include at least 15 distinct test cases covering edge cases.

**[Follow-up Prompt 4]**
> The `dish-varieties.test.ts` tests are now failing because the test data uses exact string comparisons that don't account for the new normalization. Look at the test file and fix the assertions — the issue is likely that normalized names no longer match the raw expected values.

---

## Issues #413, #467 — Build speech-to-text transcription and parser integration
**PR:** [#468](https://github.com/bounswe/bounswe2026group10/pull/468) | **Date:** May 6, 2026

### Session Log

**[Prompt 1]**
> I need to extend the `POST /parse` endpoint to accept audio/video files (not just text). When audio is uploaded, it should be transcribed using ElevenLabs' transcription API, and the transcription result should be passed to the existing recipe parser. Create `backend/src/services/transcription.ts` that wraps the ElevenLabs API call. Also create `backend/src/config/elevenlabs.ts` for the client config (use `ELEVENLABS_API_KEY` from env). Read the existing `parse.ts` route and `recipe-parser.ts` service first.

**[Follow-up Prompt 2]**
> The transcription service needs retry logic. ElevenLabs sometimes returns 503 or times out. Implement exponential backoff with up to 3 retries. If all retries fail, return a structured error `TRANSCRIPTION_FAILED` with the last error message. Also add a `TRANSCRIPTION_TIMEOUT_MS` config constant (default 30000ms).

**[Follow-up Prompt 3]**
> Update `parse.ts` to handle multipart form data. If the request contains a file field named `audio`, send it to the transcription service, get the text, then run it through the existing `parseRecipeFromText` function. If the request contains a text field named `text`, use the existing path. Both paths should return the same response shape.

**[Follow-up Prompt 4]**
> Write `backend/src/__tests__/parse.test.ts` and `backend/src/__tests__/recipe-parser.test.ts`. For parse tests: test text input path, test that a missing body returns 400, test that an unrecognized content type returns 400. For recipe-parser tests: test the parser with a sample transcription string containing ingredient lines and step lines, verify the parsed output structure.

**[Follow-up Prompt 5]**
> There's a CI failure — the test is importing `@elevenlabs/elevenlabs-js` but it's not in `package.json`. Check what the actual package name is on npm and fix the import and install command. Also mock the ElevenLabs API in tests so they don't make real HTTP calls.

---

## Issues #422, #491 — Build video annotation pipeline for step timestamp extraction
**PR:** [#492](https://github.com/bounswe/bounswe2026group10/pull/492) | **Date:** May 9, 2026

### Session Log

**[Prompt 1]**
> I need to implement a manual video timestamp annotation system. A recipe can have a video, and individual steps of the recipe can be linked to specific timestamps in that video. Design the route `backend/src/routes/video-annotations.ts` with these endpoints:
> - `POST /recipes/:recipeId/annotations` — create an annotation `{ stepId, timestampSeconds, label? }`
> - `GET /recipes/:recipeId/annotations` — list all annotations for a recipe
> - `PATCH /recipes/:recipeId/annotations/:annotationId` — update timestamp or label
> - `DELETE /recipes/:recipeId/annotations/:annotationId` — delete
> Only the recipe owner can create/update/delete. Anyone can GET. Use the same auth pattern as other routes.

**[Follow-up Prompt 2]**
> What DB table does this need? Write the migration SQL for a `video_annotations` table. Columns: `id` (uuid), `recipe_id` (uuid FK → recipes), `step_id` (uuid FK → steps, nullable), `timestamp_seconds` (integer, not null), `label` (text, nullable), `created_at`. Add appropriate indexes. Also add a `CHECK (timestamp_seconds >= 0)` constraint.

**[Follow-up Prompt 3]**
> The GET annotations endpoint should also accept an optional `?stepId=` query parameter to filter annotations for a specific step. This lets the video player highlight the correct timestamp when a step is focused.

**[Follow-up Prompt 4]**
> Write `backend/src/__tests__/video-annotations.test.ts`. Tests needed: create annotation, list annotations (with and without stepId filter), update annotation, delete annotation, attempt to create annotation on another user's recipe (403), attempt to create annotation with negative timestamp (400), verify the annotation is linked correctly to a step.

**[Follow-up Prompt 5]**
> Add the video-annotations routes to the OpenAPI spec in `backend/src/docs/openapi.ts`. Use the same pattern as the existing annotations — requestBody, responses for 200/201/400/401/403/404.

---

## Issues #493, #494 — Add admin role, expert request workflow, and moderation endpoints
**PR:** [#497](https://github.com/bounswe/bounswe2026group10/pull/497) | **Date:** May 10, 2026

### Session Log

**[Prompt 1]**
> I need to implement a complete admin role and expert request workflow. Here's the full spec:
> 1. There can be exactly one admin. Enforce this with a partial unique index: `CREATE UNIQUE INDEX one_admin ON profiles (role) WHERE role = 'admin'`.
> 2. A user with `role='expert'` at registration should actually be created as `role='cook'` and a row inserted into a new `expert_requests` table with `status='pending'`.
> 3. An existing cook/learner can apply for expert status via `POST /auth/expert-requests`.
> 4. The admin can list pending requests via `GET /admin/expert-requests`, and approve/reject via `PATCH /admin/expert-requests/:id` with `{ action: 'approve' | 'reject', reason?: string }`.
> Write the migration SQL first, then implement the routes.

**[Follow-up Prompt 2]**
> The `requireAdmin` middleware should check `profiles.role === 'admin'` and also validate using the Supabase service-role key (not the anon key) so that admin operations can bypass RLS. Look at `backend/src/config/supabase.ts` — there's currently only one client. I need a second `adminSupabase` client initialized with the service role key from `SUPABASE_SERVICE_ROLE_KEY` env var. Use this admin client in all `/admin/*` routes.

**[Follow-up Prompt 3]**
> Write `backend/src/__tests__/admin.test.ts`. Tests:
> - Expert request submission (cook submits, gets 201)
> - Duplicate expert request (already has pending, gets 409)
> - Admin approves request → user's role changes to 'expert'
> - Admin rejects request → status becomes 'rejected', role stays 'cook'
> - Non-admin trying to call `/admin/*` endpoints → 403
> - Registering a second admin when one exists → 409 (partial unique index enforced)

**[Follow-up Prompt 4]**
> There's a silent bug: when the admin approves an expert request and we do `supabase.from('profiles').update({ role: 'expert' })`, the update runs successfully (no error) but the role doesn't actually change in the database. This smells like an RLS policy blocking the write. Write a debugging script `backend/scripts/inspect-rls.js` that connects to Supabase and prints all RLS policies on the `profiles` table so I can see what's blocking it.

**[Follow-up Prompt 5]**
> The RLS investigation confirmed: the `profiles` update policy only allows users to update their own profile, which blocks the service-role update. Fix this by ensuring the admin client uses `supabaseAdmin` (service role) for the approval update, NOT the regular anon client. Also write `backend/scripts/promote-stuck-user.js` — a one-off script that takes a `userId` argument and directly promotes that user to `expert` using the service role client, for recovering already-affected records.

**[Follow-up Prompt 6]**
> Write `backend/scripts/inspect-profiles.js` and `backend/scripts/inspect-fks.js` — diagnostic scripts to dump profile rows and foreign key relationships for the tables involved in the expert workflow. These are for debugging during the demo, not for production use.

---

## Issues #495, #496 — Add admin panel for expert requests and user/content moderation
**PR:** [#498](https://github.com/bounswe/bounswe2026group10/pull/498) | **Date:** May 10, 2026

### Session Log

**[Prompt 1]**
> I need a frontend admin panel at `/admin`. Only accessible to users with `role='admin'`. The page should have three tabs: "Expert Requests", "Users", and "Recipes/Comments". Read the existing `frontend/src/pages/` structure and `frontend/src/services/` to understand the data flow pattern.

**[Follow-up Prompt 2]**
> Create `frontend/src/services/admin-service.ts`. It needs these functions (all using the authenticated axios instance from `lib/http-client.ts`):
> - `getExpertRequests()` — GET /admin/expert-requests
> - `reviewExpertRequest(id, action, reason?)` — PATCH /admin/expert-requests/:id
> - `getUsers()` — GET /admin/users
> - `updateUser(id, data)` — PATCH /admin/users/:id
> - `deleteUser(id)` — DELETE /admin/users/:id
> - `getRecipes()` — GET /admin/recipes (admin listing)
> - `deleteRecipe(id)` — DELETE /admin/recipes/:id
> - `deleteComment(recipeId, commentId)` — DELETE /admin/comments/:id

**[Follow-up Prompt 3]**
> Build the `AdminPage.tsx`. The Expert Requests tab should show a table of pending requests with username, email, reason, and Approve/Reject buttons. Clicking Approve or Reject should open a confirmation dialog (`Parts/DecisionDialog.tsx`) asking for an optional reason. On confirm, call the service and refresh the list.

**[Follow-up Prompt 4]**
> The Users tab needs a table with username, email, role, status (active/banned), and action buttons for editing role/status and deleting the user. Create `Parts/UserRow.tsx` for the row and `Parts/EditUserDialog.tsx` for the edit modal. The dialog should let the admin change the role dropdown and toggle a banned status.

**[Follow-up Prompt 5]**
> Add i18n strings for all new text in `frontend/src/locales/en/common.json` and `frontend/src/locales/tr/common.json`. Keys should be under an `admin` namespace. Wire `useTranslation('common')` throughout the admin components.

**[Follow-up Prompt 6]**
> Add a route guard: if a non-admin user navigates to `/admin`, redirect them to `/`. Wire the `/admin` route in `frontend/src/router/index.tsx`.

---

## Issues #518, #521 — Allergen filter returns recipes regardless of selected allergens
**PR:** [#522](https://github.com/bounswe/bounswe2026group10/pull/522) | **Date:** May 10, 2026

### Session Log

**[Prompt 1]**
> There's a bug in the discovery allergen filter. `GET /discovery?excludeAllergens=gluten` should exclude recipes that contain gluten, but it's returning all recipes. Look at `backend/src/routes/discovery.ts` to understand how allergen filtering is currently implemented. The problem is likely that we're checking `recipes.allergens` (a field that may not be populated), instead of deriving allergens from the recipe's ingredients via the `ingredient_allergens` join table. Fix the filter to use the ingredient data.

**[Follow-up Prompt 2]**
> The fix should work like this: to exclude recipes with allergen X, find all ingredient IDs that have allergen X (from `ingredient_allergens`), then find all recipe IDs that use any of those ingredients (from `recipe_ingredients`), then exclude those recipe IDs from the results. Write this as a subquery or two separate Supabase queries. Make sure it's efficient — don't load all recipes and filter in JS.

**[Follow-up Prompt 3]**
> Write tests in `discovery.test.ts` for the allergen filter:
> - Seed a recipe with an ingredient that has `allergen='gluten'`, seed another with no gluten ingredient.
> - `?excludeAllergens=gluten` should return only the gluten-free recipe.
> - `?excludeAllergens=gluten,dairy` should exclude recipes containing either.
> - No `excludeAllergens` param returns all recipes.
> Add at least 5 test cases.

---

## Issues #542 — Localize recipe titles on listing endpoints
**PR:** [#546](https://github.com/bounswe/bounswe2026group10/pull/546) | **Date:** May 11, 2026

### Session Log

**[Prompt 1]**
> The recipe listing endpoints (`GET /recipes`, `GET /discovery`, `GET /users/:id/recipes`) need to serve recipe titles in the language requested by the client. We have a `recipe_translations` table (or similar) that stores translated titles. Read the DB schema in `backend/CLAUDE.md` and look at `backend/src/routes/recipes.ts` to understand the current structure. I want: if `Accept-Language: tr` header is present, return the Turkish title if available; otherwise fall back to the original title.

**[Follow-up Prompt 2]**
> Create `backend/src/services/translationService.ts`. It should expose a function `resolveTitle(recipe, lang): string` that takes a recipe object with its translations and returns the appropriate title string. Also create `backend/src/utils/i18n.ts` with a `parseLang(req): 'en' | 'tr'` helper that reads the `Accept-Language` header.

**[Follow-up Prompt 3]**
> Apply the localization in all three listing endpoints. The response shape should stay the same — just the `title` and `dishVarietyName` fields change based on locale. Don't add a new field; replace the value. Make sure the fallback to the original is always safe (no undefined errors).

**[Follow-up Prompt 4]**
> Also apply to `GET /users/:id/recipes` in `users.ts`. It follows a slightly different query pattern — look at it separately.

---

## Issue #581 — Search recipes by both authored and translated titles in discovery
**PR:** [#585](https://github.com/bounswe/bounswe2026group10/pull/585) | **Date:** May 12, 2026

### Session Log

**[Prompt 1]**
> The `GET /discovery?q=baklava` search only searches the original recipe title. If a recipe is titled "Baklava" in English but a Turkish user searches for it in Turkish (same word, but say another example like "sarma" vs "dolma"), it won't appear. I need the search to also check translated titles. Look at how the current `q` filter works in `discovery.ts` and extend it so that a recipe matches if either its original title OR any of its translated titles contain the search query.

**[Follow-up Prompt 2]**
> The translation table join needs to be an outer join so that recipes without translations still appear. Make sure the `q` filter does `OR recipe_translations.title ILIKE %query%` — use the `normalizeForSearch` utility from `text.ts` on the query before comparison. Also handle the case where `q` contains Turkish characters.

**[Follow-up Prompt 3]**
> Write tests: search for a term that only appears in the translated title (not the original), verify the recipe is returned. Search for a term in the original title, verify it still works. Search with Turkish characters, verify normalization works.

---

## Issue #591 — Localize recipe detail fields (allergens, units, type, country, cultural tags)
**PR:** [#592](https://github.com/bounswe/bounswe2026group10/pull/592) | **Date:** May 12, 2026

### Session Log

**[Prompt 1]**
> The `GET /recipes/:id` detail endpoint needs to localize more than just the title. Specifically when `?lang=tr` is passed, I want:
> - Allergen names translated (e.g. "gluten" → "gluten", "dairy" → "süt ürünleri")
> - Unit names translated (e.g. "cup" → "bardak", "tablespoon" → "yemek kaşığı")
> - Recipe type translated ("cultural" → "kültürel", "community" → "topluluk")
> - Country name translated (use the `locations.ts` utility in reverse — country code to Turkish name)
> - Cultural tag names translated
> Write a migration SQL file `009_localize_allergens_and_units.sql` that adds a `name_tr` column to `allergens` and `units` tables and seeds the Turkish values.

**[Follow-up Prompt 2]**
> Extend `backend/src/utils/i18n.ts` with helper functions:
> - `localizeAllergen(name, lang)` — returns translated allergen name
> - `localizeUnit(name, lang)` — returns translated unit name
> - `localizeRecipeType(type, lang)` — 'cultural'/'community' in requested lang
> Apply these in the recipe detail route when `?lang=tr` is detected.

**[Follow-up Prompt 3]**
> Write `backend/src/__tests__/translation.test.ts`. Tests should cover: fetching recipe detail with `?lang=tr` returns Turkish allergen names, fetching with `?lang=en` or no param returns English, country name is translated to Turkish, unit names in the ingredients list are translated. At least 10 test cases.

---

## Issue #593 — Remove quick-add tool suggestions from ingredients step
**PR:** [#594](https://github.com/bounswe/bounswe2026group10/pull/594) | **Date:** May 12, 2026

### Session Log

**[Prompt 1]**
> In the mobile recipe creation wizard, the "Ingredients & Tools" step shows a row of quick-add tool chips (like "Wok", "Knife", "Pan") that appear above the tool search input. These are hardcoded suggestions. UX decision: remove them. Find the component that renders these chips — it's likely in `mobile/src/components/create-ingredients/` somewhere. Remove the chip suggestions UI but keep the actual tool search input functional.

**[Follow-up Prompt 2]**
> After removing the chips, there are probably i18n keys that are now unused. Remove them from `mobile/src/i18n/en.ts` and `mobile/src/i18n/tr.ts` as well to keep things clean.

---

## Issue #595 — Add new prompt feature (minor prompt change for demo)
**PR:** [#596](https://github.com/bounswe/bounswe2026group10/pull/596) | **Date:** May 13, 2026

### Session Log

**[Prompt 1]**
> Make a small targeted change to the recipe parsing prompt in `backend/src/services/recipe-parser.ts`. The current prompt doesn't ask the LLM to handle recipe input that starts with a preamble paragraph before ingredients. Add an instruction like "If the text begins with a descriptive paragraph before the ingredient list, skip the preamble and start parsing from the first ingredient line." Keep everything else exactly the same.

---

## Issue #573 — Update README.md following the final deliverables
**PRs:** [#574](https://github.com/bounswe/bounswe2026group10/pull/574), [#575](https://github.com/bounswe/bounswe2026group10/pull/575), [#597](https://github.com/bounswe/bounswe2026group10/pull/597) | **Date:** May 11–13, 2026

### Session Log

**[Prompt 1]**
> The top-level `README.md` is outdated — it was written early in the project and doesn't reflect the current state. Rewrite it from scratch. It should have: project description, tech stack overview, repository structure (backend/frontend/mobile), prerequisites, local setup instructions for each app (install deps, configure env, run dev server), Docker instructions for the backend, and a note for evaluators about Supabase seeding. Keep it concise — no marketing language.

**[Follow-up Prompt 2]**
> Check `frontend/.env.example` and `mobile/.env.example`. The mobile one currently has real or semi-real values in it. Replace all values with placeholder strings like `your_supabase_url_here` so that it's safe to be public and useful as a template.

**[Follow-up Prompt 3]**
> After the README was merged, the evaluator instructions for Supabase data seeding were unclear. Add a dedicated section to the README: "Supabase Data Seeding" — explain that the app requires pre-seeded dish genres, varieties, and admin credentials, point to the seed scripts location, and note that the Supabase project URL + anon key must be set before running the seed scripts.

---

## Issue #475 — Create and decide on the structure of "Final Demo Plan"
*(Non-code issue)*

### Session Log

**[Prompt 1]**
> Help me outline a demo plan for the final milestone presentation. The demo should show the full user journey: a learner discovering and rating a recipe, a cook creating a recipe with voice input, and the admin reviewing an expert request. Arrange the flow so each feature we built is naturally demonstrated — no jumping between roles. List the steps in order, the account type needed for each step, and what feature it demonstrates.

---

## Issue #434 — Create Example Acceptance Tests
*(Non-code issue)*

### Session Log

**[Prompt 1]**
> Based on the implemented backend endpoints, write example acceptance test scenarios in a table format. Each row should have: Scenario ID, Description, Actor (role), Precondition, Steps, Expected Result. Cover at least: comment creation, expert request submission, admin approval, allergen-based recipe filtering, and Turkish search normalization.

---

## Issue #431 — Requirements Review — analyze current system vs. original requirements
*(Non-code issue)*

### Session Log

**[Prompt 1]**
> Read through `backend/CLAUDE.md` (which lists all implemented endpoints) and compare against the original SRS. For each requirement that involves the backend, note: Implemented / Partially implemented / Not implemented. Flag anything that's missing or deviates from the spec. Output as a checklist.

**[Follow-up Prompt 2]**
> The expert approval workflow in the SRS says the admin should receive a notification when a new expert request is submitted. We don't have a notification system. Is this a gap or was it descoped? Mark it as "descoped (no notification system)" in the review.

---

*End of log. Total issues covered: 24 (code) + 4 (non-code). All Claude Code sessions were conducted using the CLI tool within the project directory.*
