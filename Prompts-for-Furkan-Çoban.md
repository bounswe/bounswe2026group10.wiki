# Prompt Log — Furkan Çoban
**Project:** Roots & Recipes (bounswe2026group10 — CMPE354)
**Tool:** Claude Code (Anthropic)
**Scope:** Final Milestone

---
## Issues #408, #471, #472 — Allergen system: refactor to ingredient level, GET /allergens endpoint, tests
**PR:** [#473](https://github.com/bounswe/bounswe2026group10/pull/473) | **Date:** April 29, 2026

### Session Log

**[Prompt 1]**
> I need to implement a full allergen system for the backend. Currently allergens are stored at the recipe level as a free-text field, which is unreliable. The new design: allergens are defined at the ingredient level (each ingredient has a set of allergen IDs), and a recipe's allergens are derived automatically from its ingredients. Read `backend/src/routes/` and `backend/CLAUDE.md` to understand the current schema, then:
> 1. Write a migration SQL file that creates an `allergens` reference table (`id`, `name`) with seeded common allergens (gluten, dairy, eggs, nuts, peanuts, soy, shellfish, fish, sesame, sulfites).
> 2. Add an `ingredient_allergens` junction table linking ingredient IDs to allergen IDs.
> 3. Add an `allergen_ids` integer array column to the `recipes` table for fast filtering.

**[Follow-up Prompt 2]**
> Now implement `GET /allergens` in a new route file `backend/src/routes/allergens.ts`. It should return the full list of allergens `[{ id, name }]`. No auth required — this is a public reference endpoint. Wire it up in `index.ts`.

**[Follow-up Prompt 3]**
> The recipe creation and update endpoints need to auto-derive `allergen_ids` from the submitted ingredient list. When a recipe is created or updated, look up the allergen IDs for each submitted ingredient via the `ingredient_allergens` table and set `recipes.allergen_ids` to the union of those IDs. Write a helper function `deriveAllergenIds(ingredientIds: string[]): Promise<number[]>` in `backend/src/services/allergen-service.ts`.

**[Follow-up Prompt 4]**
> The discovery endpoint needs an `excludeAllergens` query parameter. If provided (comma-separated allergen IDs), filter out any recipe whose `allergen_ids` overlaps with the provided set. Use the PostgreSQL `&&` (overlap) operator via Supabase. Add this filter to `backend/src/routes/discovery.ts`.

**[Follow-up Prompt 5]**
> Also include resolved allergen names in the recipe detail and listing responses. When returning a recipe, join `allergens` on the recipe's `allergen_ids` and include `allergens: [{ id, name }]` in the response. Apply this to `GET /recipes/:id`, `GET /discovery`, and `GET /users/:id/favorites`.

**[Follow-up Prompt 6]**
> Write `backend/src/__tests__/allergens.test.ts`. Cover: GET /allergens returns the full list, recipe creation with ingredients sets allergen_ids correctly, discovery excludeAllergens filter excludes the right recipes, and a recipe with no allergen-bearing ingredients has an empty allergen_ids array. At least 8 test cases.

---

## Issue #549 — Add language support to GET /allergens endpoint
**PR:** [#550](https://github.com/bounswe/bounswe2026group10/pull/550) | **Date:** May 11, 2026

### Session Log

**[Prompt 1]**
> The `GET /allergens` endpoint currently always returns allergen names in English. I need it to accept a `?lang=en|tr` query parameter and return a single resolved `name` field in the requested language. The `allergens` table has `name_en` and `name_tr` columns (added in a previous migration). Update the route to resolve the correct name field based on the `lang` param. If an invalid lang value is provided (anything other than `en` or `tr`), return 400 with error code `INVALID_LANG`.

**[Follow-up Prompt 2]**
> Update the existing allergen tests to cover the new lang behaviour: `?lang=tr` returns Turkish names, `?lang=en` returns English names, no param defaults to English, `?lang=de` returns 400. Also verify that if a `name_tr` is null for a given allergen, the endpoint falls back to `name_en` rather than returning null.

---

## Issue #480 — Add CD pipeline for backend deployment to DigitalOcean
**PR:** [#481](https://github.com/bounswe/bounswe2026group10/pull/481) | **Date:** April 30, 2026

### Session Log

**[Prompt 1]**
> I need to add a continuous deployment job to the existing GitHub Actions workflow at `.github/workflows/backend-ci.yml`. After the existing `test` job passes, a new `deploy` job should: log in to DigitalOcean Container Registry using `doctl`, build the Docker image from `backend/Dockerfile`, tag it as `registry.digitalocean.com/${{ secrets.DO_REGISTRY_NAME }}/backend:latest`, push it, and then SSH into the droplet to pull the new image and restart the container. The job should only run on pushes to `main`, not on PRs. Use these secrets: `DO_ACCESS_TOKEN`, `DO_REGISTRY_NAME`, `DO_DROPLET_IP`, `DO_SSH_PRIVATE_KEY`.

**[Follow-up Prompt 2]**
> The deploy job failed in CI with "unauthorized: authentication required" when pushing to the registry. The `doctl registry login` step seems to run but doesn't export credentials to Docker. Fix this — the correct approach is to run `doctl registry login --expiry-seconds 3600` which configures the Docker daemon directly. Also add `--access-token` explicitly rather than relying on the env var, because GitHub Actions doesn't always propagate it the way we expect.

**[Follow-up Prompt 3]**
> The SSH step is failing because the droplet's host key isn't in known_hosts. Add a step before the SSH command that runs `ssh-keyscan $DO_DROPLET_IP >> ~/.ssh/known_hosts` to avoid the interactive host key prompt. Also wrap the Docker pull and restart commands in a single `ssh` invocation.

---

## Issues #477, #478 — Set up E2E acceptance tests with Playwright + add data-testid attributes
**PR:** [#479](https://github.com/bounswe/bounswe2026group10/pull/479) | **Date:** April 30, 2026

### Session Log

**[Prompt 1]**
> I need to set up Playwright E2E tests for the frontend and a GitHub Actions workflow to run them in CI. Create:
> 1. `e2e/package.json` with `@playwright/test` as a dev dependency.
> 2. `e2e/playwright.config.ts` configured to run against `http://localhost:5173` (Vite dev server), use Chromium headless, and read credentials from env vars (`E2E_USER_EMAIL`, `E2E_USER_PASSWORD`).
> 3. `.github/workflows/e2e.yml` — a workflow that builds the frontend, starts the Vite preview server in the background, waits for it to be ready, runs Playwright, and uploads the HTML report as an artifact. Trigger: push to `main` and PRs targeting `main`.

**[Follow-up Prompt 2]**
> The workflow needs to wait for the Vite preview server to be up before running tests. Add a step that uses `npx wait-on http://localhost:4173` (preview default port) with a 60-second timeout. Also configure the Playwright `baseURL` in `playwright.config.ts` to use `process.env.BASE_URL || 'http://localhost:4173'` so the workflow can override it to point at the deployed app.

**[Follow-up Prompt 3]**
> I need `data-testid` attributes added to the frontend components we'll test against. Read `frontend/src/pages/` and add the following:
> - `RecipeDetailPage.tsx` → `data-testid="recipe-title"` on the title element, `data-testid="favorite-button"` on the favorite toggle, `data-testid="step-item"` on each step list item.
> - `LoginPage.tsx` → `data-testid="email-input"`, `data-testid="password-input"`, `data-testid="login-button"`.
> - `SearchPage.tsx` (or wherever the search bar is) → `data-testid="search-input"`, `data-testid="recipe-card"` on each result card.
> Don't change any styling or logic — only add the test attributes.

---

## Issue #564 — Add Playwright E2E test scenarios for AT-01, AT-06, AT-07, AT-08
**PR:** [#565](https://github.com/bounswe/bounswe2026group10/pull/565) | **Date:** May 13, 2026

### Session Log

**[Prompt 1]**
> Write four Playwright spec files in `e2e/tests/` based on the acceptance test scenarios:
> - `at-01-auth.spec.ts`: navigate to login page, fill `data-testid="email-input"` with env credentials, click `data-testid="login-button"`, assert redirect to home, assert user avatar or username appears in header.
> - `at-06-search.spec.ts`: navigate to search, type a query into `data-testid="search-input"`, wait for `data-testid="recipe-card"` elements to appear, assert at least one result.
> - `at-07-recipe-detail.spec.ts`: click on a recipe card, assert `data-testid="recipe-title"` is visible and non-empty, assert step items appear.
> - `at-08-favorites.spec.ts`: from a recipe detail page (while logged in), click `data-testid="favorite-button"`, assert its aria-label or class toggles to indicate it's favorited.
> Use `page.waitForLoadState('networkidle')` after navigations and configure `retries: 2` in playwright.config.ts.

**[Follow-up Prompt 2]**
> The `at-08-favorites.spec.ts` test is flaky — the favorite button state doesn't always update before the assertion. The button makes an async API call and re-renders. Replace the immediate assertion with `await expect(favoriteButton).toHaveAttribute('data-favorited', 'true', { timeout: 5000 })`. Also check if the frontend actually sets this attribute, or if I need to add it.

**[Follow-up Prompt 3]**
> The CI run is failing on `at-01-auth.spec.ts` — after clicking login, the test can't find the username in the header because the page redirects to `/` and the header re-renders asynchronously. Add `await page.waitForURL('/')` after the login click, then `await page.waitForSelector('[data-testid="user-menu"]', { timeout: 10000 })` before the assertion. Also confirm that the frontend has `data-testid="user-menu"` somewhere in the header — if not, add it.

---

## Issue #486 — Add Swagger UI API documentation
**PR:** [#487](https://github.com/bounswe/bounswe2026group10/pull/487) | **Date:** April 30, 2026

### Session Log

**[Prompt 1]**
> I need to add interactive API documentation to the backend using Swagger UI. Install `swagger-ui-express` and `@types/swagger-ui-express`. Create `backend/src/docs/openapi.ts` that exports an OpenAPI 3.1 object. Read all route files in `backend/src/routes/` to understand the endpoint signatures, then write the `paths` section covering at minimum: `/auth/*`, `/recipes`, `/recipes/:id`, `/discovery/recipes`, `/allergens`, `/cultural-tags`, `/dish-genres`, `/dish-varieties`. Use the response envelope `{ success, data, error }` for all responses. Mount it at `/api-docs` in `backend/src/index.ts`.

**[Follow-up Prompt 2]**
> The spec is missing the request body schemas for `POST /recipes` and `PATCH /recipes/:id`. These are the most complex — they have nested arrays for ingredients, steps, and tools. Write the full `RecipeCreateBody` and `RecipeUpdateBody` component schemas in the `components.schemas` section and `$ref` them from the path definitions.

**[Follow-up Prompt 3]**
> Add the auth endpoints to the spec: `POST /auth/register`, `POST /auth/login`, `POST /auth/logout`, `POST /auth/refresh`, `GET /auth/me`. For the register endpoint, document the `role` enum values (`learner`, `cook`, `expert`) and note that choosing `expert` creates a pending expert request and sets the actual role to `cook`.

**[Follow-up Prompt 4]**
> Add the admin endpoints: `GET /admin/expert-requests`, `PATCH /admin/expert-requests/:id`, `GET /admin/users`, `PATCH /admin/users/:id`, `DELETE /admin/users/:id`. Mark all of them with `security: [{ bearerAuth: [] }]` and add a note in the description that these require `role: admin`.

---

## Issues #499, #500, #501 — Cultural Heritage Tagging
**PR:** [#502](https://github.com/bounswe/bounswe2026group10/pull/502) | **Date:** May 5, 2026

### Session Log

**[Prompt 1]**
> I need to implement a cultural heritage tagging feature. Design and write the migration SQL:
> 1. `cultural_tags` table: `id` (serial), `name_en` (text, unique), `name_tr` (text), `country` (text, nullable — to scope tags to a specific country). Seed 10 initial tags covering concepts like "Ramadan Recipe", "Ottoman Heritage", "Anatolian Cuisine", "Street Food", etc.
> 2. `recipe_cultural_tags` junction table: `recipe_id` (uuid FK), `cultural_tag_id` (integer FK), PRIMARY KEY (recipe_id, cultural_tag_id).
> Add RLS policies: public read on both tables, authenticated insert/delete on `recipe_cultural_tags` for the recipe owner only.

**[Follow-up Prompt 2]**
> Create `backend/src/routes/cultural-tags.ts` with:
> - `GET /cultural-tags` — returns all tags. Optional `?country=` query param filters by country scope (returns tags where `country = ?` OR `country IS NULL`).
> Wire it up in `index.ts`. No auth required.

**[Follow-up Prompt 3]**
> Update `POST /recipes` and `PATCH /recipes/:id` to accept an optional `culturalTagIds: number[]` field. On create/update, upsert the `recipe_cultural_tags` junction (delete existing, insert new). Update `GET /recipes/:id` to include `culturalTags: [{ id, nameEn, nameTr, country }]` in the response.

**[Follow-up Prompt 4]**
> Add a `culturalTagIds` filter to `GET /discovery/recipes`. When provided, return recipes that have ANY of the given tag IDs (OR logic, not AND). This means a recipe matching at least one requested tag should appear. Use a subquery or EXISTS check against `recipe_cultural_tags`.

**[Follow-up Prompt 5]**
> Write `backend/src/__tests__/cultural-tags.test.ts`. Tests:
> - GET /cultural-tags returns all 10 seeded tags
> - GET /cultural-tags?country=Turkey returns country-specific + null-country tags
> - Create a recipe with `culturalTagIds: [1, 3]`, GET /recipes/:id, assert `culturalTags` contains both
> - Discovery filter with `culturalTagIds=1` returns only recipes tagged with 1
> - Discovery filter with `culturalTagIds=1,2` returns recipes tagged with 1 OR 2
> - Recipe with no cultural tags is excluded when culturalTagIds filter is active
> At least 8 test cases.

---

## Issues #505, #507 — Cultural tag request management (backend + tests)
**PRs:** [#508](https://github.com/bounswe/bounswe2026group10/pull/508), [#509](https://github.com/bounswe/bounswe2026group10/pull/509) | **Date:** May 7, 2026

### Session Log

**[Prompt 1]**
> Experts should be able to request new cultural tags that don't exist yet. I need:
> 1. Migration SQL for a `cultural_tag_requests` table: `id`, `requested_by` (uuid FK → profiles), `name_en`, `name_tr`, `country` (nullable), `status` (enum: pending/approved/rejected), `admin_notes` (text, nullable), `created_at`. Add a partial unique index to prevent the same user from submitting a duplicate pending request for the same `name_en`.
> 2. `POST /cultural-tags/requests` — expert-only, creates a pending request.
> 3. `GET /cultural-tags/requests` — authenticated, returns the current user's own requests.
> 4. `GET /admin/cultural-tag-requests` — admin-only, returns all pending requests.
> 5. `PATCH /admin/cultural-tag-requests/:id` — admin-only, `{ action: 'approve' | 'reject', adminNotes?: string }`. On approve, insert the new tag into `cultural_tags` and set request status to approved.

**[Follow-up Prompt 2]**
> The admin approve flow needs to be atomic — insert into `cultural_tags` AND update `cultural_tag_requests.status` together. Use the `supabaseAdmin` service-role client (same as used in the expert request approval) so RLS doesn't block it. If the insert fails (e.g. duplicate `name_en`), return 409.

**[Follow-up Prompt 3]**
> Write `backend/src/__tests__/cultural-tag-requests.test.ts`. Tests:
> - Expert submits a cultural tag request → 201
> - Expert submits duplicate pending request → 409
> - Learner tries to submit → 403
> - Admin approves → request status is 'approved', new tag appears in GET /cultural-tags
> - Admin rejects with notes → status is 'rejected', tag NOT added to cultural_tags
> - Non-admin calling /admin/cultural-tag-requests → 403

---

## Issues #511, #512 — Expert dish genre and variety request workflow with admin approval + tests
**PR:** [#515](https://github.com/bounswe/bounswe2026group10/pull/515) | **Date:** May 8, 2026

### Session Log

**[Prompt 1]**
> Experts need to be able to request new dish genres and dish varieties (similar to the cultural tag request flow). I need two new tables and full CRUD APIs:
>
> **Dish Genre Requests:**
> Migration: `dish_genre_requests` table with `id`, `requested_by` (FK), `name_en`, `name_tr`, `description` (nullable), `status` (pending/approved/rejected), `admin_notes` (nullable), `created_at`.
> Endpoints: `POST /dish-genres/requests`, `GET /dish-genres/requests` (own), `GET /admin/dish-genre-requests`, `PATCH /admin/dish-genre-requests/:id`.
>
> **Dish Variety Requests:**
> Migration: `dish_variety_requests` table with `id`, `requested_by` (FK), `genre_id` (integer FK → dish_genres, nullable — can request a variety for an existing or yet-to-be-created genre), `name_en`, `name_tr`, `description` (nullable), `status`, `admin_notes`, `created_at`.
> Endpoints: same pattern.
>
> On approve: insert into the respective table, update status. On reject: update status only.

**[Follow-up Prompt 2]**
> The `POST /dish-varieties/requests` endpoint needs to validate that if `genreId` is provided, the genre actually exists. If it doesn't exist, return 404 with `GENRE_NOT_FOUND`. Add this check using the regular (non-admin) Supabase client since it's just a read.

**[Follow-up Prompt 3]**
> Write `backend/src/__tests__/genre-variety-requests.test.ts`. Cover:
> - Expert submits genre request → 201
> - Expert submits variety request with valid genreId → 201
> - Expert submits variety request with non-existent genreId → 404
> - Learner/cook submitting → 403
> - Admin approves genre request → new genre in GET /dish-genres
> - Admin approves variety request → new variety in GET /dish-varieties
> - Admin rejects → no new entries, status updated
> - Unauthenticated request → 401

---

## Issues #513, #514 — Content request management in admin panel (frontend + tests)
**PR:** [#517](https://github.com/bounswe/bounswe2026group10/pull/517) | **Date:** May 9, 2026

### Session Log

**[Prompt 1]**
> Add a "Content Requests" tab to the existing admin panel frontend (`frontend/src/pages/Admin/`). This tab lets admins review expert-submitted dish genre and variety proposals. Read how the existing "Expert Requests" tab is structured and follow the same pattern. The Content Requests tab should have two sub-filters: "Genres" and "Varieties" (toggle buttons). Each shows a list of pending requests from that type.

**[Follow-up Prompt 2]**
> Add to `frontend/src/services/admin-service.ts`:
> - `getGenreRequests(status?)` — GET /admin/dish-genre-requests (optional status filter)
> - `reviewGenreRequest(id, action, data)` — PATCH /admin/dish-genre-requests/:id
> - `getVarietyRequests(status?)` — GET /admin/dish-variety-requests
> - `reviewVarietyRequest(id, action, data)` — PATCH /admin/dish-variety-requests/:id
> Use the existing axios instance. Normalize snake_case → camelCase on the way in.

**[Follow-up Prompt 3]**
> Create `frontend/src/pages/Admin/Parts/ContentRequestRow.tsx`. Each row shows: requester username, requested name (EN), requested name (TR), genre (for variety requests), submitted date, and Approve/Reject action buttons. Clicking Approve opens `ApproveContentRequestDialog.tsx` — a modal with a pre-filled editable `nameEn` field (required) and an optional `nameTr` field. Clicking Reject opens `RejectContentRequestDialog.tsx` — a modal with an optional rejection notes textarea.

**[Follow-up Prompt 4]**
> After approving or rejecting, show a success toast and refresh the request list. Use the existing toast utility in the project (check `frontend/src/components/` for an existing toast/notification component). If there isn't one, use a simple inline success/error message.

**[Follow-up Prompt 5]**
> Add all new user-visible strings to `frontend/src/locales/en/common.json` under an `admin.contentRequests` key, and the Turkish translations to `frontend/src/locales/tr/common.json`. Keys needed: tab title, genre/variety filter labels, column headers, modal titles, button labels, success messages.

**[Follow-up Prompt 6]**
> Write `frontend/src/__tests__/ContentRequests.test.tsx`. Use React Testing Library. Tests: renders genre requests list when "Genres" filter is active, renders variety requests list when "Varieties" filter is active, approve button opens the approval modal, reject button opens the reject modal, submitting approval calls `reviewGenreRequest` with correct args, successful review shows success message.

---

## Issues #535, #536, #537 — Fix language-aware fields in GET /recipes/:id + recipe_tool_translations table + tests
**PR:** [#538](https://github.com/bounswe/bounswe2026group10/pull/538) | **Date:** May 10, 2026

### Session Log

**[Prompt 1]**
> The `GET /recipes/:id` endpoint with `?lang=tr` already localizes some fields, but tool names always come back in English. I need:
> 1. A `recipe_tool_translations` migration: table with `tool_id` (FK → tools), `lang` (text), `name` (text), PRIMARY KEY (tool_id, lang).
> 2. A batch translation job: after tools are seeded or added, use DeepL API to translate tool names EN→TR and upsert into `recipe_tool_translations`. Write `backend/scripts/translate-tools.ts` that reads all tools from the `tools` table and calls the DeepL API.

**[Follow-up Prompt 2]**
> Create `backend/src/utils/localization.ts` with a `resolveLocalizedName` function:
> ```
> resolveLocalizedName(entity: { name?: string; name_en?: string; name_tr?: string }, lang: 'en' | 'tr'): string
> ```
> Fallback chain: requested lang → `name_en` → `name` (raw). Apply this utility to: dish variety names, dish genre names, ingredient names, and tool names in the recipe detail response.

**[Follow-up Prompt 3]**
> Update `GET /recipes/:id` to use `resolveLocalizedName` for all name fields when `?lang=` is present. For tools specifically, also look up `recipe_tool_translations` for the recipe's tool list and resolve the translated name from there if available.

**[Follow-up Prompt 4]**
> Write `backend/src/__tests__/translation.test.ts`. Tests:
> - `resolveLocalizedName` with `name_en` and `name_tr` present returns `name_tr` when lang=tr
> - `resolveLocalizedName` falls back to `name_en` when `name_tr` is null
> - `resolveLocalizedName` falls back to `name` when both `name_en` and `name_tr` are null
> - GET /recipes/:id?lang=tr returns Turkish dish variety name
> - GET /recipes/:id?lang=tr returns Turkish tool name from `recipe_tool_translations`
> - GET /recipes/:id?lang=en returns English names unchanged
> At least 10 test cases.

---

## Issues #482, #483 — Add .gitattributes and .env.example
**PR:** [#485](https://github.com/bounswe/bounswe2026group10/pull/485) | **Date:** April 30, 2026

### Session Log

**[Prompt 1]**
> GitHub is reporting 40% of the repository language as HTML because of the mockup files in `docs/design/`. Add a `.gitattributes` file at the repo root that marks `docs/design/**/*.html` as `linguist-vendored` so GitHub excludes them from language stats. Also mark any generated files in `dist/` and `reports/` as vendored.

**[Follow-up Prompt 2]**
> Create `backend/.env.example` with all required environment variables documented. I need: `PORT`, `SUPABASE_URL`, `SUPABASE_ANON_KEY`, `SUPABASE_SERVICE_ROLE_KEY`, `JWT_SECRET`, `ELEVENLABS_API_KEY`, `DEEPL_API_KEY`, `DO_REGISTRY_NAME`. Use descriptive placeholder values like `your_supabase_url_here` — no real secrets. Add a comment above each key explaining what it's used for.

---

## Issue #475 — Create and decide on the structure of "Final Demo Plan"
*(Non-code issue)*

### Session Log

**[Prompt 1]**
> Help me draft the final demo plan for the milestone presentation. The demo should showcase: (1) a learner discovering and filtering recipes by allergen and cultural tag, (2) a cook creating a recipe using voice input, (3) an expert creating a cultural recipe and submitting a cultural tag request, (4) an admin reviewing the expert request and the cultural tag request. Arrange these as a linear flow so each role is demonstrated once without switching back and forth too much. List steps in order with which account type is active and which feature it demonstrates.

---

## Issue #434 — Create Example Acceptance Tests
*(Non-code issue)*

### Session Log

**[Prompt 1]**
> Write acceptance test scenarios for the DevOps and backend features I implemented. Format as a table with columns: Scenario ID, Feature, Actor, Precondition, Steps, Expected Result. Cover at minimum: E2E auth flow (AT-01), allergen-based discovery filter, cultural tag filter in discovery, expert submitting a cultural tag request, and admin approving a cultural tag request. Use the same scenario ID scheme as the rest of the team.

---

## Issue #431 — Requirements Review — analyze current system vs. original requirements
*(Non-code issue)*

### Session Log

**[Prompt 1]**
> Read the list of implemented backend endpoints in `backend/CLAUDE.md` and cross-reference against the original SRS. For each functional requirement related to the features I worked on (allergens, cultural tags, expert workflows, content requests, CI/CD), mark: Implemented / Partially Implemented / Not Implemented. Output as a checklist. Flag anything that diverges from the spec or was explicitly descoped.

**[Follow-up Prompt 2]**
> The SRS mentions that experts should receive a notification when their cultural tag request is reviewed. We never built a notification system. Mark this as "descoped — no notification system built" and note that the admin decision is visible to the expert via `GET /cultural-tags/requests`.

---

*End of log. Total issues covered: 12 feature/code areas + 3 non-code. All Claude Code sessions were conducted using the CLI tool within the project directory.*
