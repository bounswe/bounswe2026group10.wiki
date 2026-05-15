# Final Milestone Report — CMPE 354 Spring 2026

**Group Number:** 10

---

## 1. Meeting Notes


- [\[Weekly Meeting 1 (11.02.2026)\]](https://github.com/bounswe/bounswe2026group10/wiki/Weekly-Meeting-1-%2811.02.2026%29)
- [\[Weekly Meeting 2 (16.02.2026)\]](https://github.com/bounswe/bounswe2026group10/wiki/Weekly-Meeting-2-%2816.02.2026%29)
- [\[Weekly Meeting 3 (25.02.2026)\]](https://github.com/bounswe/bounswe2026group10/wiki/Weekly-Meeting-3-%2825.02.2026%29)
- [\[Weekly Meeting 4 (04.03.2026)\]](https://github.com/bounswe/bounswe2026group10/wiki/Weekly-Meeting-4-%2804.03.2026%29)
- [\[Weekly Meeting 5 (11.03.2026)\]](https://github.com/bounswe/bounswe2026group10/wiki/Weekly-Meeting-5-%2811.03.2026%29)
- [\[Weekly Meeting 6 (17.03.2026)\]](https://github.com/bounswe/bounswe2026group10/wiki/Weekly-Meeting-6-%2817.03.2026%29)
- [\[Weekly Meeting 7 (23.03.2026)\]](https://github.com/bounswe/bounswe2026group10/wiki/Weekly-Meeting-7-%2823.03.2026%29)
- [\[Weekly Meeting 8 (30.03.2026)\]](https://github.com/bounswe/bounswe2026group10/wiki/Weekly-Meeting-8-%2830.03.2026%29)
- [\[Weekly Meeting 9 (07.04.2026)\]](https://github.com/bounswe/bounswe2026group10/wiki/Weekly-Meeting-9-%2807.04.2026%29)
- [\[Weekly Meeting 10 (13.04.2026)\]](https://github.com/bounswe/bounswe2026group10/wiki/Weekly-Meeting-10-%2813.04.2026%29)
- [\[Weekly Meeting 11 (20.04.2026)\]](https://github.com/bounswe/bounswe2026group10/wiki/Weekly-Meeting-11-%2820.04.2026%29)
- [\[Weekly Meeting 12 (27.04.2026)\]](https://github.com/bounswe/bounswe2026group10/wiki/Weekly-Meeting-12-%2827.04.2026%29)
- [\[Weekly Meeting 13 (04.05.2026)\]](https://github.com/bounswe/bounswe2026group10/wiki/Weekly-Meeting-13-%2804.05.2026%29)
- [\[Weekly Meeting 14 (11.05.2026)\]](https://github.com/bounswe/bounswe2026group10/wiki/Weekly-Meeting-14-%2811.05.2026%29)

---

## 2. Project Documentation

- **Final SRS:** 

[\[Final SRS Link\]](https://github.com/bounswe/bounswe2026group10/wiki/Requirements)
- **Final Design:** 

[\[All Sequence Diagrams Final\]](https://github.com/bounswe/bounswe2026group10/wiki/All-Sequence-Diagrams)

[\[Use Case Diagram Final\]](https://github.com/bounswe/bounswe2026group10/wiki/Use-Case-Diagram-%28Final%29)

[\[Class Diagram Final\]](https://github.com/bounswe/bounswe2026group10/wiki/Class-Diagram)


- **Deployed Web App:** 

[\[Deployed Web App Link\]](https://rootsrecipes.social/)

- **Mobile Release:** LİNK EKLENECEK!!!!!!!!!!!!

---

## 3. Project Review

### Executive Summary

1. **Project Status Summary:**
2. **Deliverable Status:**
3. **Final Release Notes:**
4. **Process Improvements:**
5. **Final Milestone Demo Reflections:**
6. **What Could Have Been Done Differently:**

---

## 4. Progress Based on Teamwork

### 4.1 Team Contribution Summary

| Team Member | Contributions (Summary) | Major PRs/Issues |
|-------------|------------------------|-----------------|
| [Name] | [Summary] | [Link #1 (closed)], [Link #2 (closed)] |
| [Name] | [Summary] | [Link #1 (closed)], [Link #2 (closed)] |

---

### 4.2 Status of Requirements

- **Completed:** [List Requirement IDs]
- **In Progress:** [List Requirement IDs]
- **Not Started:** [List Requirement IDs]

---

### 4.3 API Endpoints

#### API Documentation

- **Live Swagger UI:** `https://urchin-app-w5w4g.ondigitalocean.app/api-docs`

The Swagger/OpenAPI documentation is auto-generated from `backend/src/docs/openapi.ts` and served at `/api-docs`. It covers all endpoints available in the final release and is kept in sync with the actual routes.

---

#### Sample Usage Scenarios

---

##### Scenario 1: Parse a Recipe from a Video Recording

- **Endpoint:** `POST /parse/recipe-audio`

- **Scenario Description:** A cook uploads a short video of themselves explaining a recipe; the backend transcribes the audio with ElevenLabs Scribe and structures the result into ingredients, steps, and tools using Gemini AI — all in one request.

- **The Request:**

```bash
curl -X POST "http://localhost:3000/parse/recipe-audio" \
  -H "Authorization: Bearer <ACCESS_TOKEN>" \
  -F "audio=@/path/to/recipe-video.mp4" \
  -F "language=auto"
```

- **The Response:**

```json
{
  "success": true,
  "data": {
    "transcription": {
      "text": "Today I am making Turkish red lentil soup. You need one cup of red lentils, one onion, two tablespoons of olive oil, salt and cumin. First rinse the lentils. Then sauté the chopped onion in olive oil until golden. Add the lentils and four cups of water and simmer for twenty minutes. Blend until smooth and serve hot.",
      "languageCode": "en",
      "languageProbability": 0.98,
      "truncated": false,
      "source": "video"
    },
    "recipe": {
      "title": "Turkish Red Lentil Soup",
      "ingredients": [
        { "name": "red lentils", "quantity": "1", "unit": "cup" },
        { "name": "onion", "quantity": "1", "unit": "medium" },
        { "name": "olive oil", "quantity": "2", "unit": "tbsp" },
        { "name": "salt", "quantity": null, "unit": null },
        { "name": "cumin", "quantity": null, "unit": null }
      ],
      "steps": [
        { "stepOrder": 1, "description": "Rinse the lentils thoroughly and set aside." },
        { "stepOrder": 2, "description": "Sauté the chopped onion in olive oil over medium heat until golden." },
        { "stepOrder": 3, "description": "Add the lentils and 4 cups of water; simmer for 20 minutes." },
        { "stepOrder": 4, "description": "Blend the soup until smooth and serve hot." }
      ],
      "tools": ["pot", "blender", "wooden spoon"]
    }
  },
  "error": null
}
```

---

##### Scenario 2: Add a Timed Annotation to a Recipe Video

- **Endpoint:** `POST /recipes/:id/annotations`

- **Scenario Description:** An expert creator marks a specific time range in their uploaded recipe video with a technique label and a descriptive note, so viewers see contextual overlays while watching.

- **The Request:**

```bash
curl -X POST "http://localhost:3000/recipes/a3f1c2d4-11bc-4e9a-b801-123456789abc/annotations" \
  -H "Authorization: Bearer <ACCESS_TOKEN>" \
  -H "Content-Type: application/json" \
  -d '{
    "startTime": 42.5,
    "endTime": 67.0,
    "note": "Knead the dough until it no longer sticks to your hands — this develops the gluten structure.",
    "technique": "Kneading"
  }'
```

- **The Response:**

```json
{
  "success": true,
  "data": {
    "id": 17,
    "recipeId": "a3f1c2d4-11bc-4e9a-b801-123456789abc",
    "startTime": 42.5,
    "endTime": 67.0,
    "note": "Knead the dough until it no longer sticks to your hands — this develops the gluten structure.",
    "technique": "Kneading",
    "createdAt": "2026-05-15T14:32:10.000Z"
  },
  "error": null
}
```

---

##### Scenario 3: Submit a Rating and Comment in One Request

- **Endpoint:** `POST /recipes/:id/comments`

- **Scenario Description:** A learner who just tried a recipe posts a 4-star rating and a written comment in a single API call; the backend upserts the rating and creates the comment atomically, enforcing the one-comment-per-user constraint.

- **The Request:**

```bash
curl -X POST "http://localhost:3000/recipes/b7e29a01-cc4d-4f12-a956-abcdef012345/comments" \
  -H "Authorization: Bearer <ACCESS_TOKEN>" \
  -H "Content-Type: application/json" \
  -d '{
    "body": "Made this for family dinner last night — the spice balance was perfect. I added a pinch of smoked paprika at the end.",
    "score": 4
  }'
```

- **The Response:**

```json
{
  "success": true,
  "data": {
    "comment": {
      "id": 88,
      "recipeId": "b7e29a01-cc4d-4f12-a956-abcdef012345",
      "userId": "user-profile-uuid",
      "body": "Made this for family dinner last night — the spice balance was perfect. I added a pinch of smoked paprika at the end.",
      "username": "hungry_learner",
      "createdAt": "2026-05-15T19:04:55.000Z",
      "updatedAt": null
    },
    "rating": {
      "id": 201,
      "recipeId": "b7e29a01-cc4d-4f12-a956-abcdef012345",
      "userId": "user-profile-uuid",
      "score": 4,
      "createdAt": "2026-05-15T19:04:55.000Z"
    }
  },
  "error": null
}
```

---

##### Scenario 4: Discover Recipes with Allergen Exclusion, Cultural Tag Filter, and Bilingual Search

- **Endpoint:** `GET /discovery/recipes`

- **Scenario Description:** A user searches for Ramadan-appropriate recipes in Turkey, excludes peanut and gluten allergens, and types a Turkish keyword — the backend runs a bilingual title search across both the original text and its stored translation, then returns matching recipes alongside stable genre/variety aggregates for the filter UI.

- **The Request:**

```bash
curl -X GET "http://localhost:3000/discovery/recipes?search=mercimek&country=Turkey&culturalTagIds=2&excludeAllergens=1,3&page=1&limit=10" \
  -H "Authorization: Bearer <ACCESS_TOKEN>"
```

- **The Response:**

```json
{
  "success": true,
  "data": {
    "recipes": [
      {
        "id": "c1d2e3f4-aaaa-bbbb-cccc-000000000001",
        "title": "Mercimek Çorbası",
        "type": "cultural",
        "averageRating": 4.7,
        "ratingCount": 34,
        "coverImageUrl": "https://storage.supabase.co/object/public/media/recipe-cover-1.jpg",
        "country": "Turkey",
        "city": "Istanbul",
        "district": null,
        "dishVariety": {
          "id": 12,
          "name": "Lentil Soup",
          "dishGenre": { "id": 3, "name": "Soups" }
        },
        "profile": { "username": "anatolian_expert" }
      }
    ],
    "total": 1,
    "page": 1,
    "limit": 10,
    "varieties": [
      { "id": 12, "name": "Lentil Soup", "genreId": 3 }
    ],
    "genres": [
      { "id": 3, "name": "Soups" }
    ]
  },
  "error": null
}
```

---

### 4.4 User Interface / User Experience

#### Artifacts

- **Link to Frontend Code:** [Link]
- **Screenshots:**
  - [Link] & [Description]
  - [Link] & [Description]

---

### 4.5 Utilized Standards

#### Compliance Summary

-

#### Deep Dive

**Standard:**

- **Evidence:**
- **Reasoning:**

---

### 4.6 Testing & Quality Assurance

#### Test Execution Reports

| Layer | HTML Report | JUnit XML |
|-------|-------------|-----------|
| Backend API | [HTML Report](https://github.com/bounswe/bounswe2026group10/wiki/Backend-Test-Report) | [XML](https://github.com/bounswe/bounswe2026group10/wiki/Backend-Test-Report#full-xml-test-results) |
| Web App | [HTML Report](https://github.com/bounswe/bounswe2026group10/wiki/Frontend-Test-Report) | [XML](https://github.com/bounswe/bounswe2026group10/wiki/Frontend-Test-Report#full-xml-test-results) |
| Mobile App | [HTML Report](https://github.com/bounswe/bounswe2026group10/wiki/Mobile-Test-Report) | [XML](https://github.com/bounswe/bounswe2026group10/wiki/Mobile-Test-Report#full-xml-test-results) |



**Summary:**

| Layer | Total Tests | Passed | Failed |
|-------|-------------|--------|--------|
| Backend API | 585 | 585 | 0 |
| Web App | 92 | 92 | 0 |
| Mobile App | 410 | 410 | 0 |
| **Total** | **1 087** | **1 087** | **0** |

---

#### New Test Evidence

- **Integration Tests:** [`backend/src/__tests__/`](https://github.com/bounswe/bounswe2026group10/tree/main/backend/src/__tests__) — 27 test files covering all API routes via Supertest with mocked Supabase. Notable new suites added this milestone: [`video-annotations.test.ts`](https://github.com/bounswe/bounswe2026group10/blob/main/backend/src/__tests__/video-annotations.test.ts), [`comments.test.ts`](https://github.com/bounswe/bounswe2026group10/blob/main/backend/src/__tests__/comments.test.ts), [`cultural-tags.test.ts`](https://github.com/bounswe/bounswe2026group10/blob/main/backend/src/__tests__/cultural-tags.test.ts), [`translation.test.ts`](https://github.com/bounswe/bounswe2026group10/blob/main/backend/src/__tests__/translation.test.ts), [`turkish-text.test.ts`](https://github.com/bounswe/bounswe2026group10/blob/main/backend/src/__tests__/turkish-text.test.ts), [`allergens.test.ts`](https://github.com/bounswe/bounswe2026group10/blob/main/backend/src/__tests__/allergens.test.ts), [`users.test.ts`](https://github.com/bounswe/bounswe2026group10/blob/main/backend/src/__tests__/users.test.ts), [`scale.test.ts`](https://github.com/bounswe/bounswe2026group10/blob/main/backend/src/__tests__/scale.test.ts). Mobile API interaction tests also fall in this category: [`api.recipes.test.ts`](https://github.com/bounswe/bounswe2026group10/blob/main/mobile/src/__tests__/api.recipes.test.ts), [`api.comments.test.ts`](https://github.com/bounswe/bounswe2026group10/blob/main/mobile/src/__tests__/api.comments.test.ts), [`api.cultural-tags.test.ts`](https://github.com/bounswe/bounswe2026group10/blob/main/mobile/src/__tests__/api.cultural-tags.test.ts), [`api.parse.test.ts`](https://github.com/bounswe/bounswe2026group10/blob/main/mobile/src/__tests__/api.parse.test.ts), [`api.search.test.ts`](https://github.com/bounswe/bounswe2026group10/blob/main/mobile/src/__tests__/api.search.test.ts), [`api.favorites.test.ts`](https://github.com/bounswe/bounswe2026group10/blob/main/mobile/src/__tests__/api.favorites.test.ts), [`api.allergens.test.ts`](https://github.com/bounswe/bounswe2026group10/blob/main/mobile/src/__tests__/api.allergens.test.ts), [`api.media.test.ts`](https://github.com/bounswe/bounswe2026group10/blob/main/mobile/src/__tests__/api.media.test.ts).

- **End-to-End (E2E) Tests:** [`e2e/tests/`](https://github.com/bounswe/bounswe2026group10/tree/main/e2e/tests) — 8 Playwright browser-level E2E specs that run against the live web application (Chromium, headless). Each spec maps to an acceptance test scenario: [`at-01-auth.spec.ts`](https://github.com/bounswe/bounswe2026group10/blob/main/e2e/tests/at-01-auth.spec.ts) (login/register flow), [`at-02-substitution.spec.ts`](https://github.com/bounswe/bounswe2026group10/blob/main/e2e/tests/at-02-substitution.spec.ts) (ingredient substitution), [`at-03-serving-scale.spec.ts`](https://github.com/bounswe/bounswe2026group10/blob/main/e2e/tests/at-03-serving-scale.spec.ts) (serving size scaling), [`at-04-allergen-filter.spec.ts`](https://github.com/bounswe/bounswe2026group10/blob/main/e2e/tests/at-04-allergen-filter.spec.ts) (allergen exclusion in discovery), [`at-05-language-switch.spec.ts`](https://github.com/bounswe/bounswe2026group10/blob/main/e2e/tests/at-05-language-switch.spec.ts) (EN/TR language switching), [`at-06-search.spec.ts`](https://github.com/bounswe/bounswe2026group10/blob/main/e2e/tests/at-06-search.spec.ts) (recipe search), [`at-07-recipe-detail.spec.ts`](https://github.com/bounswe/bounswe2026group10/blob/main/e2e/tests/at-07-recipe-detail.spec.ts) (recipe detail view), [`at-08-favorites.spec.ts`](https://github.com/bounswe/bounswe2026group10/blob/main/e2e/tests/at-08-favorites.spec.ts) (favorites workflow).

- **UI/UX Tests:** Mobile screen and component render tests in [`mobile/src/__tests__/`](https://github.com/bounswe/bounswe2026group10/tree/main/mobile/src/__tests__) — exercises rendered output, user interaction flows (tap, form input, navigation), and context state via jest-expo + React Native Testing Library. Key files: [`LoginScreen.test.tsx`](https://github.com/bounswe/bounswe2026group10/blob/main/mobile/src/__tests__/LoginScreen.test.tsx), [`RegisterScreen.test.tsx`](https://github.com/bounswe/bounswe2026group10/blob/main/mobile/src/__tests__/RegisterScreen.test.tsx), [`HomeScreen.test.tsx`](https://github.com/bounswe/bounswe2026group10/blob/main/mobile/src/__tests__/HomeScreen.test.tsx), [`SearchScreen.test.tsx`](https://github.com/bounswe/bounswe2026group10/blob/main/mobile/src/__tests__/SearchScreen.test.tsx), [`FilterModal.test.tsx`](https://github.com/bounswe/bounswe2026group10/blob/main/mobile/src/__tests__/FilterModal.test.tsx), [`CommentsSection.test.tsx`](https://github.com/bounswe/bounswe2026group10/blob/main/mobile/src/__tests__/CommentsSection.test.tsx), [`CreateScreensDraft.test.tsx`](https://github.com/bounswe/bounswe2026group10/blob/main/mobile/src/__tests__/CreateScreensDraft.test.tsx), [`RecipeFormContext.test.tsx`](https://github.com/bounswe/bounswe2026group10/blob/main/mobile/src/__tests__/RecipeFormContext.test.tsx), [`CulturalTagChips.test.tsx`](https://github.com/bounswe/bounswe2026group10/blob/main/mobile/src/__tests__/CulturalTagChips.test.tsx), [`VoiceRecordingModal.test.tsx`](https://github.com/bounswe/bounswe2026group10/blob/main/mobile/src/__tests__/VoiceRecordingModal.test.tsx), [`VideoPlayer.test.tsx`](https://github.com/bounswe/bounswe2026group10/blob/main/mobile/src/__tests__/VideoPlayer.test.tsx).

---

#### Impact Analysis

- **Coverage:** The new test suites fully cover the three most significant features added in this milestone: (1) the AI-powered audio/video recipe parsing pipeline (`/parse/recipe-audio` — transcription → structured recipe in one call), (2) the video annotation system (`POST/GET/PATCH/DELETE /recipes/:id/annotations` including time-range validation and creator-only access), and (3) the allergen exclusion filter in discovery (`excludeAllergens` param — both manual tags and ingredient-derived allergens). Additionally, the bilingual translation pipeline (EN↔TR via DeepL, triggered on create/update/publish) and the Turkish character search normalization are fully covered.

- **Bug Detection:**
  1. **Admin role-flip silently no-oping due to RLS:** The `admin.test.ts` integration tests revealed that approving an expert request using the regular anon Supabase client silently succeeded (200 OK) but never actually changed the user's role in the database, because the `profiles` table `UPDATE` policy is scoped to `user_id = auth.uid()`. The test caught this by asserting the applicant's role after approval. The fix was to route all admin writes through a service-role Supabase client (`supabaseAdmin`) that bypasses RLS — without the test, this would have shipped as a non-functional admin panel.
  2. **Video annotation `endTime < startTime` accepted at DB level:** During `video-annotations.test.ts` development, a test case submitting `startTime: 100, endTime: 50` revealed the route initially returned 201 (the Zod schema only validated individual field types, not the cross-field constraint). The test caught the missing `.refine()` check; the fix added both a Zod cross-field validation and a `PATCH` merge-check to ensure single-sided updates never produce an invalid range on existing annotations.

- **Readiness:** All 1 087 tests pass with zero failures. The backend suite runs against a fully mocked Supabase, meaning every route, middleware interaction, and error code path is exercised without requiring live infrastructure — this makes the suite reliable in CI without secret management. TypeScript strict mode and Zod schema validation are enforced at both compile time and runtime, so malformed inputs are rejected before reaching business logic. The combination of HTTP-level Supertest assertions (backend), MSW-intercepted service tests (frontend), and RNTL screen tests (mobile) confirms that all three application surfaces behave correctly and consistently with the API contract defined in this report.

---

### 4.7 Demo Reflections & Notes

#### Notes Taken During the Demo

[link to wiki page containing notes]

#### Reflections

[link to wiki page containing reflections]

---

## 5. Individual Contributions


---

## Ökkeş Berkay Acer (Frontend)

_[To be filled by contributor]_

---

## Ahmet Baha Bayrakçıoğlu (Backend)

### 1. Responsibilities

Backend developer for the Roots & Recipes platform. Responsible for designing and implementing REST API endpoints, transcription from videos and audios, database migrations, authentication and authorization features (admin role, expert request workflow), Turkish-aware text normalization and internationalization utilities, moderation infrastructure, and documentation.

---

### 2. Main Contributions

- **Comments & Ratings API** — Full comments system with CRUD endpoints; Amazon-style rating coupling (comment carries rating); per-recipe rating aggregation; one-comment-per-user enforcement at both the API and database level; comment score exposed in listing responses. (PRs [#437](https://github.com/bounswe/bounswe2026group10/pull/437), [#454](https://github.com/bounswe/bounswe2026group10/pull/454))
- **Discovery Origin Filter Normalization** — Country alias resolution (e.g. "Türkiye" → "Turkey") and diacritic/case normalization in the origin filter so that free-text input reliably matches stored values. (PR [#439](https://github.com/bounswe/bounswe2026group10/pull/439))
- **Turkish-Aware Text Normalization** — Utility helpers for Turkish-specific case folding (dotless-ı / dotted-İ) and diacritic normalization, applied across all search and filter endpoints. (PR [#459](https://github.com/bounswe/bounswe2026group10/pull/459))
- **Speech-to-Text Recipe Parsing** — Recipe parse endpoint accepting audio input, with retry logic for the transcription pipeline. (PR [#468](https://github.com/bounswe/bounswe2026group10/pull/468))
- **Video Timestamp Annotations** — Manual annotation system linking recipe creation steps to specific video timestamps. (PR [#492](https://github.com/bounswe/bounswe2026group10/pull/492))
- **Admin Role & Expert Request Workflow** — Full admin/expert system: DB schema with partial unique index enforcing a single-admin invariant; `expert_requests` table; expert application endpoint (`POST /auth/expert-requests`); admin review endpoints (`PATCH /admin/expert-requests/:id`); RLS policies; operational debugging scripts. (PR [#497](https://github.com/bounswe/bounswe2026group10/pull/497))
- **Admin Moderation Panel (Backend)** — Admin-only endpoints for moderating users, recipes, and comments; expert request review panel; full test coverage. (PR [#498](https://github.com/bounswe/bounswe2026group10/pull/498))
- **Allergen Exclusion from Ingredients** — Extended the allergen system so that recipe-level allergen exclusion is derived from ingredient allergen data, making the filter automatic and consistent. (PR [#522](https://github.com/bounswe/bounswe2026group10/pull/522))
- **Language-Aware Recipe Listings** — Recipe listing endpoints now serve titles and names in the locale requested via the `Accept-Language` header. (PR [#546](https://github.com/bounswe/bounswe2026group10/pull/546))
- **Recipe Search Over Translated Titles** — Discovery search extended to match both original and translated recipe titles. (PR [#585](https://github.com/bounswe/bounswe2026group10/pull/585))
- **Recipe Detail Localization** — Allergens, units, type, country, and cultural tags in the recipe detail endpoint are now served in the locale requested via `?lang=`. (PR [#592](https://github.com/bounswe/bounswe2026group10/pull/592))
- **Mobile Quick-Add Fix** — Removed quick-add tool chip suggestions from the ingredients step of the mobile recipe creation wizard. (PR [#594](https://github.com/bounswe/bounswe2026group10/pull/594))
- **Documentation & README** — Rewrote the top-level README with architecture overview, local development setup, Docker instructions, and Supabase seeding requirements for evaluators; updated `.env.example` files. (PRs [#574](https://github.com/bounswe/bounswe2026group10/pull/574), [#575](https://github.com/bounswe/bounswe2026group10/pull/575), [#597](https://github.com/bounswe/bounswe2026group10/pull/597))

---

### 3. Significant Issues (Top 3 per category)

#### Code-Related

1. **[#493 — Add admin role, expert request workflow, and moderation endpoints](https://github.com/bounswe/bounswe2026group10/issues/493)**
   Designed the entire user-role system from scratch. Required a partial unique index to guarantee exactly one admin can exist, a full `expert_requests` lifecycle (submit → review → approve/reject with status transitions), admin-only moderation endpoints secured with the Supabase service-role key, and Row Level Security policy adjustments. A silent RLS bug was blocking the approval flow (approved experts were not getting their role updated); traced and fixed it, wrote `promote-stuck-user.js` to recover affected records. Resolved by PR [#497](https://github.com/bounswe/bounswe2026group10/pull/497).

2. **[#419 — Implement comments API endpoints](https://github.com/bounswe/bounswe2026group10/issues/419)**
   Implemented the full comments API for recipes, including creating, listing, updating, and deleting comments through REST endpoints. The work also integrated ratings into comments, exposed comment scores in recipe-related responses, and laid the foundation for later one-comment-per-user enforcement and rating aggregation improvements. Resolved by PR [#437](https://github.com/bounswe/bounswe2026group10/pull/437).

3. **[#402 — Normalize Turkish characters in search and storage](https://github.com/bounswe/bounswe2026group10/issues/402)**
   JavaScript's built-in `toLowerCase()` does not handle the Turkish dotted-İ / dotless-ı distinction (e.g. `"İstanbul".toLowerCase()` → `"i̇stanbul"` in most engines, not `"istanbul"`). Implemented `toLowerTurkish`, `normalizeForSearch`, and related utility functions that correctly fold Turkish Unicode and applied them across every search, filter, and storage operation in the backend. Resolved by PR [#459](https://github.com/bounswe/bounswe2026group10/pull/459).

#### Non-Code-Related

1. **[#573 — Update README.md following the final deliverables](https://github.com/bounswe/bounswe2026group10/issues/573)**
   Rewrote the top-level README covering project overview, tech stack, local dev setup for all three apps, Docker instructions, and Supabase seeding requirements for evaluators. Resolved by PRs [#574](https://github.com/bounswe/bounswe2026group10/pull/574), [#575](https://github.com/bounswe/bounswe2026group10/pull/575), [#597](https://github.com/bounswe/bounswe2026group10/pull/597).

2. **[#475 — Create and decide on the structure of "Final Demo Plan"](https://github.com/bounswe/bounswe2026group10/issues/475)**
   Participated in planning and structuring the final demo scenario, including which features to showcase and in what order to best demonstrate the platform's capabilities.

3. **[#434 — Create Example Acceptance Tests](https://github.com/bounswe/bounswe2026group10/issues/434)**
   Contributed to defining the acceptance test scenarios used to verify functional requirements for the demo, informing which behaviours needed end-to-end coverage.

---

### 4. Pull Requests

| PR | Title | Type |
|----|-------|------|
| [#437](https://github.com/bounswe/bounswe2026group10/pull/437) | Add comments API with rating functionality | Feature |
| [#439](https://github.com/bounswe/bounswe2026group10/pull/439) | Resolve country aliases and diacritics in origin filter | Fix |
| [#454](https://github.com/bounswe/bounswe2026group10/pull/454) | Add one-comment-per-user limit and score to comments response | Feature |
| [#459](https://github.com/bounswe/bounswe2026group10/pull/459) | Turkish-aware text normalization | Feature |
| [#468](https://github.com/bounswe/bounswe2026group10/pull/468) | Add speech-to-text functionality with parser retry logic for recipes | Feature |
| [#492](https://github.com/bounswe/bounswe2026group10/pull/492) | Manual video timestamp annotations | Feature |
| [#497](https://github.com/bounswe/bounswe2026group10/pull/497) | Add admin role and expert request workflow | Feature |
| [#498](https://github.com/bounswe/bounswe2026group10/pull/498) | Add admin panel for managing expert requests and moderation | Feature |
| [#522](https://github.com/bounswe/bounswe2026group10/pull/522) | Derive allergen exclusion from ingredient allergens | Fix/Feature |
| [#546](https://github.com/bounswe/bounswe2026group10/pull/546) | Implement language-aware titles and names for recipe listings | Feature |
| [#574](https://github.com/bounswe/bounswe2026group10/pull/574) | Update README.md and related documentation files | Docs |
| [#575](https://github.com/bounswe/bounswe2026group10/pull/575) | Change `.env.example` in mobile to use placeholder values | Docs |
| [#585](https://github.com/bounswe/bounswe2026group10/pull/585) | Enable recipe search by translated titles | Feature |
| [#592](https://github.com/bounswe/bounswe2026group10/pull/592) | Localize allergens, units, and cultural tags in recipe detail | Feature |
| [#594](https://github.com/bounswe/bounswe2026group10/pull/594) | Remove quick-add tool chips from ingredients step | Fix |
| [#596](https://github.com/bounswe/bounswe2026group10/pull/596) | The most crucial thing to finish the whole project | Fix |
| [#597](https://github.com/bounswe/bounswe2026group10/pull/597) | Clarify Supabase data seeding requirements in README | Docs |

---

### 5. Conflict Resolution

PRs were kept narrowly scoped to minimize overlap with parallel branches. The one minor conflict on the discovery route (PR [#439](https://github.com/bounswe/bounswe2026group10/pull/439), origin filter normalization) was resolved by rebasing on `main` before merging. No other significant merge conflicts were encountered.

---

### 6. AI Transparency & Documentation

**Claude Code (Anthropic) — Primary AI Assistant**

Used throughout the milestone for code generation, architecture decisions, debugging, and documentation. Key usage areas:

- **Comments & Ratings (PRs #437, #454):** Generated Zod validation schemas and test scaffolding for CRUD operations; reasoned through the one-comment-per-user enforcement strategy at both the API and database level.

- **Admin Role & Expert Request Workflow (PR #497):** Designed the single-admin partial unique index; reasoned through RLS policy edge cases that silently blocked the approval flow; helped write the `promote-stuck-user.js` recovery script and corrected the policy.

- **Turkish Text Normalization (PR #459):** Worked through the Turkish dotted-İ / dotless-ı Unicode edge cases (`"İstanbul".toLowerCase()` producing `"i̇stanbul"` in most JS engines); implemented `toLowerTurkish`, `normalizeForSearch`, and related utility functions.

- **Speech-to-Text Parsing (PR #468):** Structured the audio transcription retry logic and Zod input validation for the parse endpoint.

- **Video Timestamp Annotations (PR #492):** Designed the manual annotation schema linking steps to video timestamps; generated test stubs.

- **Language-Aware Listings & Search (PRs #546, #585, #592):** Reasoned through the `Accept-Language` / `?lang=` header strategy for locale resolution and fallback; drafted the SQL query changes for translated-title search.

**Prompts:** [Prompt log (GitHub Wiki)](https://github.com/bounswe/bounswe2026group10/wiki/Prompts-for-Ahmet-Baha-Bayrak%C3%A7%C4%B1o%C4%9Flu)

---

### 7. Individual Testing Efforts

- **Comments API** — Unit and integration tests for full CRUD lifecycle (create, list, update, delete), one-comment-per-user uniqueness enforcement at both the API and DB constraint level, rating aggregation correctness, and comment score propagation in recipe listing responses. Each code PR was paired with a dedicated test issue. (PRs [#437](https://github.com/bounswe/bounswe2026group10/pull/437), [#454](https://github.com/bounswe/bounswe2026group10/pull/454))
- **Origin filter normalization** — Tests verifying that country alias pairs ("Türkiye"/"Turkey", "USA"/"United States") resolve to the same results, that diacritic variants match stored values, and that the filter is fully case-insensitive regardless of input locale. (PR [#439](https://github.com/bounswe/bounswe2026group10/pull/439))
- **Turkish normalization** — Tests for dotted-İ / dotless-ı case folding, combined diacritic inputs (ş, ğ, ü, ö, ç), and both composed and decomposed Unicode normal forms (NFC vs. NFD), ensuring consistent matching across all search and filter paths. (PR [#459](https://github.com/bounswe/bounswe2026group10/pull/459))
- **Admin & expert request workflow** — Tests for the full expert request lifecycle: submission, duplicate prevention, admin approval and rejection with status transitions, the single-admin partial unique index invariant, and RLS policy enforcement on the service-role approval path. (PR [#497](https://github.com/bounswe/bounswe2026group10/pull/497); test issue [#494](https://github.com/bounswe/bounswe2026group10/issues/494))
- **Allergen exclusion** — Tests confirming that recipe-level allergen exclusion is correctly derived from ingredient allergen data, that recipes are excluded when any ingredient carries a matching allergen, and regression checks to ensure previously passing recipes are not incorrectly filtered. (PR [#522](https://github.com/bounswe/bounswe2026group10/pull/522); test issue [#521](https://github.com/bounswe/bounswe2026group10/issues/521))
- **Video timestamp annotations** — Tests for annotation creation, listing by recipe and step, and correct linkage between step IDs and video timestamps; edge cases for missing or out-of-range timestamps. (PR [#492](https://github.com/bounswe/bounswe2026group10/pull/492); test issue [#491](https://github.com/bounswe/bounswe2026group10/issues/491))
- **Speech-to-text parsing** — Tests for the parse endpoint accepting valid audio input, retry logic behaviour on transient transcription failures, and Zod validation rejecting malformed requests. (PR [#468](https://github.com/bounswe/bounswe2026group10/pull/468); test issue [#467](https://github.com/bounswe/bounswe2026group10/issues/467))

---

### 8. Additional Information

Maintained the **`backend/CLAUDE.md`** developer guide throughout the milestone — a living document covering the full DB schema, every endpoint signature with request/response shapes, error codes, and testing patterns, used as the primary reference by the entire backend team.

Debugged a critical Supabase Row Level Security issue that silently blocked the expert request approval flow (approved experts were not having their `profiles.role` updated). Traced the root cause to an RLS policy that prevented service-role writes on `profiles`, wrote the `promote-stuck-user.js` recovery script, and corrected the policy — unblocking the admin workflow for the demo. (PR [#497](https://github.com/bounswe/bounswe2026group10/pull/497))

---

## Furkan Çoban (DevOps, Backend)

### 1. Responsibilities

DevOps & Backend Developer for the Roots & Recipes platform. Responsible for the allergen system, cultural heritage tagging feature, expert and admin content-request workflows, admin panel frontend components, CI/CD deployment pipeline, Swagger/OpenAPI documentation, internationalization of backend endpoints, and end-to-end testing infrastructure.

---

### 2. Main Contributions

- **Allergen System** — Full allergen management system: `GET /allergens` listing endpoint, allergen detection from ingredient sets, recipe-level allergen IDs stored and resolved in detail/favorites/drafts responses, and optimized discovery filtering via direct `allergen_ids` overlap. (PR [#473](https://github.com/bounswe/bounswe2026group10/pull/473))
- **CI/CD Continuous Deployment** — GitHub Actions `deploy` job that builds and pushes the backend Docker image to DigitalOcean Container Registry on every merge to `main`. (PR [#481](https://github.com/bounswe/bounswe2026group10/pull/481))
- **Swagger / OpenAPI 3.1 Documentation** — Integrated `swagger-ui-express` into the backend; wrote the full `openapi.ts` spec covering all endpoints; made `/api-docs` available for interactive exploration. (PR [#487](https://github.com/bounswe/bounswe2026group10/pull/487))
- **Cultural Heritage Tagging (Backend)** — `cultural_tags` table with 10 seeded tags and RLS policies, `recipe_cultural_tags` junction table, `GET /cultural-tags` endpoint with country filtering, recipe create/update/detail integration, and discovery filtering with OR logic. (PR [#502](https://github.com/bounswe/bounswe2026group10/pull/502))
- **Cultural Tag Request Workflow** — Expert submission endpoint (`POST /cultural-tags/requests`), user history endpoint, admin review endpoints (`GET /admin/cultural-tag-requests`, approve/reject with decision notes), `cultural_tag_requests` table with RLS and indexes. (PRs [#508](https://github.com/bounswe/bounswe2026group10/pull/508), [#509](https://github.com/bounswe/bounswe2026group10/pull/509))
- **Expert Genre & Variety Request Endpoints** — `dish_genre_requests` and `dish_variety_requests` tables with multilingual fields, status lifecycle, RLS policies; full CRUD API for both resource types with comprehensive test coverage. (PR [#515](https://github.com/bounswe/bounswe2026group10/pull/515))
- **Admin Panel: Content Requests** — "Content Requests" tab in the frontend admin panel for reviewing expert-submitted dish genre and variety proposals; Genres/Varieties sub-filter, status filtering, approval modal with editable fields, rejection dialog, toast notifications, EN/TR localization. (PR [#517](https://github.com/bounswe/bounswe2026group10/pull/517))
- **Tool Translations & Language-Aware Recipe Names** — `recipe_tool_translations` table, DeepL batch translation for tool names, `resolveLocalizedName` utility applied to dish varieties, genres, ingredients, and tools; recipe `GET /:id` now fully respects the `lang` parameter across all name fields. (PR [#538](https://github.com/bounswe/bounswe2026group10/pull/538))
- **Allergen i18n** — `GET /allergens` updated to accept `lang=en|tr`, returning a single resolved `name` field; invalid lang values return 400. (PR [#550](https://github.com/bounswe/bounswe2026group10/pull/550))
- **E2E Test Infrastructure** — GitHub Actions workflow (`.github/workflows/e2e.yml`) running Playwright against the built frontend using environment secrets; `data-testid` attributes added to frontend components to enable reliable selectors. (PR [#479](https://github.com/bounswe/bounswe2026group10/pull/479))
- **E2E Test Scenarios** — Four Playwright spec files covering AT-01 (login/auth), AT-06 (recipe search), AT-07 (recipe detail rendering), AT-08 (favorites toggle); retry configuration and network-idle waits for test stability. (PR [#565](https://github.com/bounswe/bounswe2026group10/pull/565))
- **Documentation** — Added `.gitattributes` and `.env.example` files to improve developer onboarding. (PR [#485](https://github.com/bounswe/bounswe2026group10/pull/485))

---

### 3. Significant Issues (Top 3 per category)

#### Code-Related

1. **[#499 — Cultural Heritage Tagging](https://github.com/bounswe/bounswe2026group10/issues/499)**
   Designed and implemented the complete cultural tagging feature from scratch. Required a new `cultural_tags` taxonomy table with optional country scope, a `recipe_cultural_tags` many-to-many junction, RLS policies, 10 curated seed tags, and integration across recipe create/update/detail and discovery filtering. The discovery endpoint required OR logic with cascade to return any recipe matching at least one requested tag. Work spanned a DB migration sub-issue ([#500](https://github.com/bounswe/bounswe2026group10/issues/500)) and a dedicated test suite sub-issue ([#501](https://github.com/bounswe/bounswe2026group10/issues/501)), all resolved in PR [#502](https://github.com/bounswe/bounswe2026group10/pull/502).

2. **[#564 — Add Playwright E2E test scenarios for AT-01, AT-06, AT-07, AT-08](https://github.com/bounswe/bounswe2026group10/issues/564)**
   Wrote four Playwright spec files that run against the live frontend and cover authentication, recipe search, recipe detail page rendering, and favorites toggling. Required coordinating with the frontend to add `data-testid` attributes to `RecipeDetailPage.tsx` (favorite button, recipe title, step items), configuring environment-variable-driven credentials, and tuning retry/network-idle waits to eliminate flakiness. Tests exit with 0 failures in CI. Resolved by PR [#565](https://github.com/bounswe/bounswe2026group10/pull/565).

3. **[#513 — Content request management in admin panel](https://github.com/bounswe/bounswe2026group10/issues/513)**
   Implemented the "Content Requests" tab for the admin panel frontend, enabling admins to review expert-submitted proposals for new dish genres and varieties. Required building a sub-filtered view (Genres / Varieties), status filtering (pending/approved/rejected), paginated request cards with requester metadata, an approval modal with pre-filled editable fields (nameEn mandatory), a rejection dialog with optional notes, toast notifications, and EN/TR locale strings. Resolved by PR [#517](https://github.com/bounswe/bounswe2026group10/pull/517).

#### Non-Code-Related

1. **[#475 — Create and decide on the structure of "Final Demo Plan"](https://github.com/bounswe/bounswe2026group10/issues/475)**
   Participated in planning and structuring the final demo scenario, including which features to showcase and in what order to best demonstrate the platform's capabilities.

2. **[#434 — Create Example Acceptance Tests](https://github.com/bounswe/bounswe2026group10/issues/434)**
   Contributed to defining the acceptance test scenarios used to verify functional requirements for the demo, directly informing the E2E test specs later implemented in Playwright.

3. **[#431 — Requirements Review — analyze current system vs. original requirements](https://github.com/bounswe/bounswe2026group10/issues/431)**
   Reviewed the implemented system against the original SRS; identified gaps and confirmed coverage for the final milestone report.

---

### 4. Pull Requests

| PR | Title | Type |
|----|-------|------|
| [#473](https://github.com/bounswe/bounswe2026group10/pull/473) | Add allergen system with detection endpoint and filtering | Feature |
| [#479](https://github.com/bounswe/bounswe2026group10/pull/479) | Add data-testid attributes and set up Playwright E2E tests | DevOps / Test |
| [#481](https://github.com/bounswe/bounswe2026group10/pull/481) | Add continuous deployment job to backend CI workflow | DevOps |
| [#485](https://github.com/bounswe/bounswe2026group10/pull/485) | Add .gitattributes and .env.example for documentation clarity | Docs |
| [#487](https://github.com/bounswe/bounswe2026group10/pull/487) | Add Swagger UI with OpenAPI 3.1 spec for all endpoints | Feature |
| [#502](https://github.com/bounswe/bounswe2026group10/pull/502) | Add cultural tags migration, endpoint, and recipe integration | Feature |
| [#508](https://github.com/bounswe/bounswe2026group10/pull/508) | Add cultural tag request review workflow and tests | Feature |
| [#509](https://github.com/bounswe/bounswe2026group10/pull/509) | Add cultural tag request review workflow and tests | Feature |
| [#515](https://github.com/bounswe/bounswe2026group10/pull/515) | Add expert request endpoints and migrations for genres and varieties | Feature |
| [#517](https://github.com/bounswe/bounswe2026group10/pull/517) | Add genre and variety request endpoints and admin panel updates | Feature |
| [#538](https://github.com/bounswe/bounswe2026group10/pull/538) | Add tool translations and language-aware names for recipes | Feature |
| [#550](https://github.com/bounswe/bounswe2026group10/pull/550) | Add i18n support for GET /allergens endpoint | Feature |
| [#565](https://github.com/bounswe/bounswe2026group10/pull/565) | Add Playwright E2E scenarios for AT-01, AT-06, AT-07, AT-08 | Test |

---

### 5. Conflict Resolution

PRs were kept narrowly scoped by feature area to minimize overlap. Minor conflicts on shared backend route files (e.g., the discovery endpoint touched by both the allergen and cultural tag PRs) were resolved by rebasing on `main` before merging. No significant merge conflicts were encountered.

---


### 6. AI Transparency & Documentation

**Claude Code (Anthropic) — Primary AI Assistant**

Used throughout the milestone for code generation, architecture decisions, debugging, and documentation. Key usage areas:

- **Allergen System (PR #473):** Reasoned through allergen storage trade-offs (recipe-level vs ingredient-level); generated Zod validation schemas and Supabase RLS policies for the allergens table.

- **CI/CD Pipeline (PR #481):** Drafted the GitHub Actions YAML for the DigitalOcean deployment job — `doctl` authentication, Docker build/push steps, and `main`-branch conditional triggers. Debugged a registry token scope issue blocking the push step.

- **Swagger / OpenAPI 3.1 (PR #487):** Generated the initial `openapi.ts` path definitions from the Express router files; wrote request body and error response schemas for complex endpoints like `POST /recipes`.

- **Cultural Heritage Tagging (PRs #502, #508, #509):** Designed the `cultural_tags` / `cultural_tag_requests` schema and RLS policies (public read, expert submit, service-role insert); helped write the DeepL integration for auto-translating tag labels; generated OR-logic discovery filter test cases.

- **Expert Content Request Workflow (PRs #515, #517):** Drafted the `dish_genre_requests` / `dish_variety_requests` table schemas including status enum and decision notes; scaffolded the admin panel React components (sub-filter, approval modal, rejection dialog, toast notifications); wrote integration test stubs for the review endpoints.

- **Tool Translations (PR #538):** Designed the `recipe_tool_translations` table; co-developed the `resolveLocalizedName` TypeScript utility with fallback chain (`name_en` → `name_tr` → `name`); handled DeepL batch upsert logic.

- **Playwright E2E Tests (PRs #479, #565):** Wrote the GitHub Actions workflow for running Playwright against the Vite build; drafted the four spec files for AT-01/06/07/08 using acceptance scenario descriptions; suggested `networkidle` wait strategy and retry config to eliminate flakiness.

Prompts: [Prompt log (GitHub Wiki)](https://github.com/bounswe/bounswe2026group10/wiki/Prompts-for-Furkan-Çoban)


---

### 7. Individual Testing Efforts

- **Allergen System** — Tests for allergen listing, detection from ingredient sets, recipe CRUD with allergen IDs, and discovery filter regression checks. (PR [#473](https://github.com/bounswe/bounswe2026group10/pull/473))
- **Cultural Heritage Tagging** — Tests for tag listing, country-scoped filtering, recipe creation/update with `culturalTagIds`, detail response shape, and discovery OR-logic filtering. (PR [#502](https://github.com/bounswe/bounswe2026group10/pull/502))
- **Cultural Tag Request Workflow** — Tests for expert submission, duplicate prevention, admin approve/reject flow, and authorization enforcement. (PRs [#508](https://github.com/bounswe/bounswe2026group10/pull/508), [#509](https://github.com/bounswe/bounswe2026group10/pull/509))
- **Genre & Variety Request Endpoints** — Tests for authentication, role-based access, input validation, genre-existence checks, and error handling. (PR [#515](https://github.com/bounswe/bounswe2026group10/pull/515))
- **Admin Panel Content Requests** — Integration tests for genre and variety request review components; approval and rejection modal behavior; toast notifications. (PR [#517](https://github.com/bounswe/bounswe2026group10/pull/517))
- **Tool Translations** — Tests for translation upsert operations, `resolveLocalizedName` fallback logic, and full recipe detail response localization. (PR [#538](https://github.com/bounswe/bounswe2026group10/pull/538))
- **E2E Test Suite** — Four Playwright specs (AT-01 auth, AT-06 search, AT-07 recipe detail, AT-08 favorites) running against the live frontend in CI. (PR [#565](https://github.com/bounswe/bounswe2026group10/pull/565))

---

### 8. Additional Information

Set up and maintained the **CI/CD pipeline** for the entire backend: the GitHub Actions `deploy` job (PR [#481](https://github.com/bounswe/bounswe2026group10/pull/481)) ensures every merge to `main` automatically builds a Docker image and pushes it to DigitalOcean Container Registry, eliminating manual deployment steps for the team.

Designed and delivered the **Swagger/OpenAPI 3.1 specification** (PR [#487](https://github.com/bounswe/bounswe2026group10/pull/487)) covering all backend endpoints, which became the primary reference for the API documentation deliverable and the basis for the Sample Usage Scenarios section in the final milestone report.


---

## Hikmet Can Köseoğlu (Mobile)

_[To be filled by contributor — GitHub: @hckoseoglu]_

---

## Baran Korkmaz (Backend)

_[To be filled by contributor — GitHub: @barankrkmz]_

---

## Yüksel Ege Boyacı (Mobile)

_[To be filled by contributor — GitHub: @yegeb]_

---

## Yunus Yücesoy (DevOps, Frontend)

### 1. Responsibilities

Frontend developer for the Roots & Recipes platform. Responsible for building and maintaining the React web application, including recipe detail page features (comments, ratings, dietary/allergen tag chips, allergen display), the discovery page and its cascade filters, cultural heritage tagging UI, expert content suggestion workflow, and cross-cutting UI polish and test coverage for the web layer.

---

### 2. Main Contributions

- **Favorites UI** — Wired the favorites API to the heart button on the recipe detail page; added a favorites list section to the user profile page with live add/remove. (PR [#451](https://github.com/bounswe/bounswe2026group10/pull/451))
- **Comments Section on Recipe Detail** — Built the full comments UI: comment list with author/date, create-comment form with one-comment-per-user guard enforced on the client, and dietary + allergen tag chips displayed as visual badges on the detail page. (PR [#452](https://github.com/bounswe/bounswe2026group10/pull/452))
- **Comments Edit Mode & Score Display** — Extended the comments component to show per-comment rating scores and added an inline edit mode so users can update their own comment without leaving the page. (PR [#461](https://github.com/bounswe/bounswe2026group10/pull/461))
- **Turkish Character Fix in Username Generation** — Fixed the auto-generated username flow: Turkish characters (ç, ş, ğ, ı, ö, ü and uppercase variants) are now transliterated to ASCII equivalents before the username is submitted to the auth endpoint, preventing silent 400 errors on registration. (PR [#462](https://github.com/bounswe/bounswe2026group10/pull/462))
- **Discovery Cascade Filter** — Implemented client-side cascade logic for the genre and variety filter dropdowns in the discovery page: selecting a genre limits the visible variety options to those that appear in the currently filtered recipe set, and vice versa. Fixed a bug where the cascade was built from the paginated page instead of the full filtered result set. (PRs [#465](https://github.com/bounswe/bounswe2026group10/pull/465), issues [#399](https://github.com/bounswe/bounswe2026group10/issues/399), [#463](https://github.com/bounswe/bounswe2026group10/issues/463))
- **Cultural Tagging UI** — Built the complete cultural tag feature for the web app: a `CulturalTagService` wrapping `GET /cultural-tags`, a picker component integrated into both recipe creation flows (cultural and standard), tag chips displayed on the recipe detail page, and a discovery filter that sends `culturalTagIds` to the backend. (PR [#551](https://github.com/bounswe/bounswe2026group10/pull/551))
- **Expert Content Suggestion UI** — Added the content suggestion form that lets expert users submit new dish genre or variety proposals directly from the web app; wired to the backend expert-request endpoints with validation and toast feedback. (PR [#553](https://github.com/bounswe/bounswe2026group10/pull/553))
- **Discovery Locations Refactor** — Replaced the hardcoded country/city dropdown lists in the discovery filters with live data from `GET /discovery/locations`, so filter options are always consistent with the actual recipes in the database. (PR [#563](https://github.com/bounswe/bounswe2026group10/pull/563))
- **UI Polish Batch** — Fixed a series of visual and i18n issues across the detail page, recipe creation review step, and badge components: label truncation, badge overflow, missing translation keys for EN and TR, and review step layout alignment. (PRs [#576](https://github.com/bounswe/bounswe2026group10/pull/576), [#589](https://github.com/bounswe/bounswe2026group10/pull/589), issues [#566](https://github.com/bounswe/bounswe2026group10/issues/566)–[#570](https://github.com/bounswe/bounswe2026group10/issues/570))
- **Allergen Tags on Recipe Detail** — Rendered the recipe's allergen list as visual tag chips on the recipe detail page, consistent with the dietary tag display, pulling from the `allergenIds` field returned by `GET /recipes/:id`. (PR [#583](https://github.com/bounswe/bounswe2026group10/pull/583))
- **UI Component Test Coverage** — Wrote Vitest/RTL unit tests covering the UI polish batch components: detail page badge rendering, review step layout, and i18n string resolution for the updated components. (PR [#588](https://github.com/bounswe/bounswe2026group10/pull/588))

---

### 3. Significant Issues (Top 3 per category)

- **Code-Related:**
  - [#548](https://github.com/bounswe/bounswe2026group10/issues/548): Built the entire cultural tagging UI from scratch — `CulturalTagService`, multi-select picker integrated into both recipe creation flows, chips on recipe detail, and discovery filter. Resolved by PR [#551](https://github.com/bounswe/bounswe2026group10/pull/551).
  - [#399](https://github.com/bounswe/bounswe2026group10/issues/399): Implemented client-side cascade filter for genre/variety dropdowns in discovery. A follow-up bug ([#463](https://github.com/bounswe/bounswe2026group10/issues/463)) revealed the cascade was built from the paginated slice instead of the full result set; fixed accordingly. Resolved by PR [#465](https://github.com/bounswe/bounswe2026group10/pull/465).
  - [#420](https://github.com/bounswe/bounswe2026group10/issues/420): Built end-to-end comments UI with one-comment-per-user client guard, edit mode ([#460](https://github.com/bounswe/bounswe2026group10/issues/460)), score display, and dietary/allergen tag chips ([#425](https://github.com/bounswe/bounswe2026group10/issues/425)). Resolved by PRs [#452](https://github.com/bounswe/bounswe2026group10/pull/452), [#461](https://github.com/bounswe/bounswe2026group10/pull/461).
- **Non-Code-Related:**
  - [#475](https://github.com/bounswe/bounswe2026group10/issues/475): Participated in structuring the final demo plan — which features to showcase and in what order.
  - [#434](https://github.com/bounswe/bounswe2026group10/issues/434): Contributed to defining the acceptance test scenarios used for functional verification in the demo.
  - [#431](https://github.com/bounswe/bounswe2026group10/issues/431): Reviewed the implemented frontend against the original SRS requirements to confirm coverage ahead of the final milestone report.

---

### 4. Pull Requests

- [#451](https://github.com/bounswe/bounswe2026group10/pull/451): Add favorites UI — heart button on recipe detail and favorites list on profile page
- [#452](https://github.com/bounswe/bounswe2026group10/pull/452): Add comments section and dietary/allergen tag chips to recipe detail
- [#461](https://github.com/bounswe/bounswe2026group10/pull/461): Show comment scores and add inline edit mode on recipe detail
- [#462](https://github.com/bounswe/bounswe2026group10/pull/462): Fix Turkish character transliteration in auto-generated usernames
- [#465](https://github.com/bounswe/bounswe2026group10/pull/465): Cascade-filter genre and variety dropdowns from full filtered recipe set — minor conflict on shared discovery route file resolved by rebasing on `main`
- [#551](https://github.com/bounswe/bounswe2026group10/pull/551): Add cultural tagging UI — service, picker, chips, and discovery filter
- [#553](https://github.com/bounswe/bounswe2026group10/pull/553): Add expert content suggestion form UI
- [#563](https://github.com/bounswe/bounswe2026group10/pull/563): Refactor discovery dropdowns to use GET /discovery/locations
- [#576](https://github.com/bounswe/bounswe2026group10/pull/576): UI polish batch — detail page, review step, badges, i18n fixes
- [#583](https://github.com/bounswe/bounswe2026group10/pull/583): Show allergens as tag chips on recipe detail page
- [#588](https://github.com/bounswe/bounswe2026group10/pull/588): Add Vitest/RTL tests for UI polish batch components
- [#589](https://github.com/bounswe/bounswe2026group10/pull/589): UI polish batch follow-up fixes — minor conflict on shared locale files resolved by rebasing on `main`

---

### 5. AI Transparency & Documentation

1. **Tool summary:**
   1. **Claude Code (Anthropic):** Primary AI assistant used throughout the milestone for code generation, debugging, and component design. Designed the `CulturalTagService` structure and picker component (PR [#551](https://github.com/bounswe/bounswe2026group10/pull/551)); reasoned through the cascade filter algorithm and paginated-vs-full-dataset bug fix (PR [#465](https://github.com/bounswe/bounswe2026group10/pull/465)); generated Vitest/RTL test stubs for the comment list and UI polish components (PRs [#452](https://github.com/bounswe/bounswe2026group10/pull/452), [#588](https://github.com/bounswe/bounswe2026group10/pull/588)); identified the root cause of badge overflow and resolved missing i18n key paths (PRs [#576](https://github.com/bounswe/bounswe2026group10/pull/576), [#589](https://github.com/bounswe/bounswe2026group10/pull/589)).
2. **Prompts:** [Prompts for Yunus Yücesoy](https://github.com/bounswe/bounswe2026group10/wiki/Prompts%E2%80%90for%E2%80%90Yunus%E2%80%90Yucesoy)

---

### 6. Individual Testing Efforts

1. **Favorites heart button and profile list, `868324b`, `dc0248b`:** Verified add/remove via the heart button and confirmed the favorites list on the profile updates without a page reload. (PR [#451](https://github.com/bounswe/bounswe2026group10/pull/451))
2. **Comments one-comment-per-user guard and tag chips, `1a7fbc6`, `c9a0232`:** Tested the client-side single-comment enforcement, dietary and allergen chip rendering, and comment list display. (PR [#452](https://github.com/bounswe/bounswe2026group10/pull/452))
3. **Comments inline edit mode and score display, `f897275`:** Tested edit save/cancel flow and score rendering across multiple comment authors. (PR [#461](https://github.com/bounswe/bounswe2026group10/pull/461))
4. **Discovery cascade filter and full-dataset fix, `0eb65e3`, `223cac9`:** Verified cascade narrows correctly on genre select, variety select, and filter clear; confirmed fix for full-dataset cascade vs. paginated slice. (PR [#465](https://github.com/bounswe/bounswe2026group10/pull/465))
5. **Cultural tag picker, chips, and discovery filter, `c49af2b`, `19b711c`, `4021f15`, `4343cb7`:** Tested multi-select picker, chip display on recipe detail, review step rendering, and `culturalTagIds` passthrough to the API. (PR [#551](https://github.com/bounswe/bounswe2026group10/pull/551))
6. **UI polish batch — Vitest/RTL unit tests, `74c1bd1`:** Wrote automated tests covering badge overflow, review step layout, and i18n key resolution for the polished components. (PR [#588](https://github.com/bounswe/bounswe2026group10/pull/588))

---

### 7. Additional Information

Acted as the primary maintainer for the `main` branch during the final milestone, reviewing and merging frontend PRs from other contributors (Berkay Acer's features: #559 converted-units review, #560 available-ingredients filter, #561 profile edit; mobile PRs: #554, #555, #556, #584).

---

## 6. Final Software Release & Setup

- **Release Tag:** `final-milestone`
- **Live Deployment:** [URL]
- **README Instructions:** [Link to README.md]
- **Docker Setup:** [Link to docker-compose.yml]
- **Mobile APK:** [Link to release asset]
