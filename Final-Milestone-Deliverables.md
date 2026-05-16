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

- **Mobile Release:**

[\[Mobile Release Link\]](https://github.com/bounswe/bounswe2026group10/releases/latest)

---

## 3. Project Review

### Executive Summary

1. **Project Status Summary:**
   Roots & Recipes has reached the final milestone on schedule. All three application surfaces — Express/TypeScript backend, React/Vite web frontend, and React Native (Expo) mobile app — are delivered, integrated, and deployed. Every functional requirement from the SRS is implemented end-to-end (see §4.2). The backend exposes 14 route groups behind a unified Supabase + JWT auth layer, the web client ships eleven user-facing pages with full EN/TR localisation, and the mobile app reaches feature parity for the core flows (auth, discovery, recipe detail, recipe creation with voice input, cultural tags, video guide, favourites, profile). The full test suite — 1 087 tests across backend, web, mobile, and Playwright E2E — passes with zero failures.

2. **Deliverable Status:**
   - **Backend:** ✅ Deployed at `https://urchin-app-w5w4g.ondigitalocean.app` with Swagger UI at `/api-docs`. CD pipeline auto-builds and pushes the Docker image on every merge to `main`.
   - **Web App:** ✅ Deployed at `https://rootsrecipes.social` (Vercel). EN/TR locale switch wired to every API call; cultural tag, allergen, ingredient, and location filters all live.
   - **Mobile App:** ✅ Internal APK released and tested on iOS Simulator + Android device. AuthContext + RecipeFormContext + 5-tab navigator delivered; AI voice recording, cultural tag picker, allergen detection, and video guide screens all integrated.
   - **Documentation:** ✅ Top-level README, `backend/CLAUDE.md`, `mobile/CLAUDE.md`, Swagger OpenAPI 3.1 spec, all SRS / sequence / class / use-case diagrams on the wiki.
   - **Testing:** ✅ 585 backend (Jest + Supertest with mocked Supabase), 92 web (Vitest + RTL + MSW), 410 mobile (jest-expo + RNTL), 8 Playwright E2E specs in CI.

3. **Final Release Notes:**
   The final-milestone release adds, on top of the MVP:
   - **AI Recipe Parsing from Audio/Video** — `/parse/recipe-audio` powered by ElevenLabs Scribe + Gemini structured output; in-browser `MediaRecorder` capture on web and `expo-av` recording on mobile.
   - **Cultural Heritage Tagging** — curated taxonomy with country-scoped tags, OR-logic discovery filter, recipe detail chips, and an expert request workflow for proposing new tags.
   - **Admin Panel & Expert Workflow** — single-admin invariant enforced by a partial unique index; expert request submission, admin review, and moderation endpoints for users / recipes / comments.
   - **Bilingual Translation Pipeline** — DeepL-driven EN↔TR translation of titles, stories, steps, ingredients, tools, allergens, and cultural tags; `?lang=` parameter on every read; bilingual title search.
   - **Manual Video Annotations & Step Timestamps** — per-step `videoTimestamp` plus standalone `videoAnnotations[]`; click-to-seek step list, on-bar markers, and a fullscreen "Cook along" guide modal on web with a `VideoGuideScreen` on mobile.
   - **Drafts, Profile Edit, Available Ingredients Filter, Unit Standardisation** — completing the recipe lifecycle, user account self-service, pantry-finder discovery, and informal-to-formal unit conversion.
   - **DevOps** — CD pipeline to DigitalOcean Container Registry, Swagger UI, full Playwright E2E suite with `data-testid`-driven selectors, and CI-gated test runs on every PR.

4. **Process Improvements:**
   - **Sub-team structure held up.** Backend, web, and mobile sub-teams worked in parallel without major conflicts; branch naming (`<area>/<type>_<description>`) and PR templates kept the three workstreams from colliding even at peak velocity (12+ PRs in the final week).
   - **Acceptance-test-driven E2E.** Acceptance scenarios written during planning (#434) mapped 1:1 to the Playwright specs (`at-01-auth` through `at-08-favorites`), turning the test layer into living traceability documentation.
   - **AI-assisted development with transparency.** Each contributor logged how Claude Code was used per PR (see individual sections §6) instead of treating AI assistance as invisible — a practice we'd repeat.
   - **Living developer guides.** `backend/CLAUDE.md` and `mobile/CLAUDE.md` were maintained as canonical references for endpoint signatures, DB schema, and conventions; reduced cross-team onboarding cost when work crossed surface boundaries.
   - **Bundled vs. atomic PRs trade-off.** We learned to choose deliberately: shared-surface features (e.g. PR #528, five features touching the same recipe service) were bundled, while narrow features stayed atomic. The earlier "always atomic" default would have caused many more rebase rounds in the final week.

5. **Final Milestone Demo Reflections:**
   The demo plan and scenario coverage are tracked at [Final Demo Plan](https://github.com/bounswe/bounswe2026group10/wiki/Final-Demo-Plan). Reflections and notes captured during and after the demo are linked from §4.7.

6. **What Could Have Been Done Differently:**
   - **Model dimensions as first-class entities from day one.** The early decision to attach `country`/`city`/`district` directly to recipes (instead of as standalone entities) cost us refactor cycles (#300, #301, #305) before the location filter became usable. Same lesson reappears with allergens — late migration from `dietary_tags`-as-allergen to a dedicated `allergens` table.
   - **`GET /auth/me` should return the full profile shape.** The profile-edit form (PR #561) ships a working update path but the extended fields (`bio`, `avatar_url`, `region`, `preferred_language`) reset on refresh because the read endpoint never returned them. A small upfront API gap that became a visible UX limitation.
   - **Plan i18n for dynamic content separately from static strings.** UI labels via locale files were easy; recipe-content translation required a backend pipeline, a `?lang=` propagation pattern, and cache invalidation on language switch. We should have designed both halves in parallel from the start.
   - **Tighten the refresh-token UX path earlier.** Unit tests passed but the real-world session-kick behaviour during long recipe-creation flows showed gaps we patched late in the cycle.
   - **Demo dry-runs further out from the deadline.** Most polish PRs landed in the 72 hours before the demo, leaving little buffer for the kind of integration issue that only surfaces in a full run-through.

---

## 4. Progress Based on Teamwork

### 4.1 Team Contribution Summary

| Team Member | Contributions (Summary) | Major PRs/Issues |
|-------------|-------------------------|------------------|
| **Ökkeş Berkay Acer** (Frontend) | Voice input for recipe creation, video step annotations + per-step timestamps + fullscreen "Cook along" guide modal, draft management on profile, allergen + dietary tag selection in recipe creation, mobile-web allergen filter fix, cross-cutting language switcher (Axios interceptor + reload), standardized units in review step, available ingredients filter on discovery, profile edit form. | [#528](https://github.com/bounswe/bounswe2026group10/pull/528), [#557](https://github.com/bounswe/bounswe2026group10/pull/557), [#559](https://github.com/bounswe/bounswe2026group10/pull/559), [#560](https://github.com/bounswe/bounswe2026group10/pull/560), [#561](https://github.com/bounswe/bounswe2026group10/pull/561) |
| **Ahmet Baha Bayrakçıoğlu** (Backend) | Comments & ratings API with one-comment-per-user, Turkish-aware text normalization across all search paths, admin role + expert request workflow with RLS fixes, speech-to-text recipe parsing, manual video timestamp annotations, language-aware listings & search over translated titles, README rewrite. | [#437](https://github.com/bounswe/bounswe2026group10/pull/437), [#459](https://github.com/bounswe/bounswe2026group10/pull/459), [#468](https://github.com/bounswe/bounswe2026group10/pull/468), [#492](https://github.com/bounswe/bounswe2026group10/pull/492), [#497](https://github.com/bounswe/bounswe2026group10/pull/497), [#498](https://github.com/bounswe/bounswe2026group10/pull/498), [#522](https://github.com/bounswe/bounswe2026group10/pull/522), [#546](https://github.com/bounswe/bounswe2026group10/pull/546), [#585](https://github.com/bounswe/bounswe2026group10/pull/585), [#592](https://github.com/bounswe/bounswe2026group10/pull/592) |
| **Yüksel Ege Boyacı** (Mobile) | Persistent draft saving across the 4-step creation wizard (save/resume/publish without duplicates), language-aware API calls injecting `?lang=` on every `fetchApi` call with re-fetch triggers on language switch, filter propagation preserved when drilling from search into variety detail, edit recipe from Library screen with wizard pre-population and publish-conflict fix, allergen filter source fix in SearchScreen FilterModal (switched to `/allergens` endpoint), JWT session desync fix preventing silent auth failures after token refresh, locale-aware Turkish character search helpers (`utils/string.ts`), Android parse modal flicker fix, search page variety card redesign, variety card text centering. | [#447](https://github.com/bounswe/bounswe2026group10/pull/447), [#448](https://github.com/bounswe/bounswe2026group10/pull/448), [#449](https://github.com/bounswe/bounswe2026group10/pull/449), [#516](https://github.com/bounswe/bounswe2026group10/pull/516), [#547](https://github.com/bounswe/bounswe2026group10/pull/547), [#554](https://github.com/bounswe/bounswe2026group10/pull/554), [#555](https://github.com/bounswe/bounswe2026group10/pull/555), [#556](https://github.com/bounswe/bounswe2026group10/pull/556), [#577](https://github.com/bounswe/bounswe2026group10/pull/577), [#584](https://github.com/bounswe/bounswe2026group10/pull/584), [#590](https://github.com/bounswe/bounswe2026group10/pull/590) |
| **Furkan Çoban** (DevOps, Backend) | Allergen system end-to-end, CD pipeline to DigitalOcean, Swagger/OpenAPI 3.1 spec for all endpoints, cultural heritage tagging (DB + API + admin review), genre/variety expert request workflow, admin panel content-requests tab, tool & allergen i18n, Playwright E2E infrastructure and AT-01/06/07/08 specs. | [#473](https://github.com/bounswe/bounswe2026group10/pull/473), [#479](https://github.com/bounswe/bounswe2026group10/pull/479), [#481](https://github.com/bounswe/bounswe2026group10/pull/481), [#487](https://github.com/bounswe/bounswe2026group10/pull/487), [#502](https://github.com/bounswe/bounswe2026group10/pull/502), [#508](https://github.com/bounswe/bounswe2026group10/pull/508), [#515](https://github.com/bounswe/bounswe2026group10/pull/515), [#517](https://github.com/bounswe/bounswe2026group10/pull/517), [#538](https://github.com/bounswe/bounswe2026group10/pull/538), [#550](https://github.com/bounswe/bounswe2026group10/pull/550), [#565](https://github.com/bounswe/bounswe2026group10/pull/565) |
| **Baran Korkmaz** (Backend) | Multi-language database schema (EN/TR fields) for ingredients, dietary tags, dish genres, and dish varieties with language-aware API endpoints. Origin filter refactored to recipe-level with cascade to varieties/genres. Complete translation pipeline with DeepL integration, language detection middleware (Accept-Language + query param), and fire-and-forget translation triggers. Turkish text normalization utilities for search. i18n helper functions with fallback logic. | [#401](https://github.com/bounswe/bounswe2026group10/issues/401), [#409](https://github.com/bounswe/bounswe2026group10/issues/409), [#412](https://github.com/bounswe/bounswe2026group10/issues/412), [#455](https://github.com/bounswe/bounswe2026group10/issues/455), [#456](https://github.com/bounswe/bounswe2026group10/pull/456), [#457](https://github.com/bounswe/bounswe2026group10/pull/457), [#476](https://github.com/bounswe/bounswe2026group10/pull/476) |
| **Hikmet Can Köseoğlu** (Mobile) | Cultural Tagging end-to-end on mobile (spec + Scenario 4 + design notes, region-scoped picker/filter/detail chips against a mock client, swap to real `/cultural-tags` endpoint), recipe favorites with optimistic UI + Library Favorites tab, comments section on recipe detail with inline edit/delete and `RATING_REQUIRED` flow to `RatingPrompt`, allergen-detection wizard step with `tagIds`→`allergenIds` regression fix, video-guide step-timestamp seek fix, recipe-header long-title overlap fix, Jest + jest-expo test coverage across all the above. | [#373](https://github.com/bounswe/bounswe2026group10/issues/373), [#466](https://github.com/bounswe/bounswe2026group10/pull/466), [#489](https://github.com/bounswe/bounswe2026group10/pull/489), [#490](https://github.com/bounswe/bounswe2026group10/pull/490), [#525](https://github.com/bounswe/bounswe2026group10/pull/525), [#527](https://github.com/bounswe/bounswe2026group10/pull/527), [#541](https://github.com/bounswe/bounswe2026group10/pull/541), [#545](https://github.com/bounswe/bounswe2026group10/pull/545), [#582](https://github.com/bounswe/bounswe2026group10/pull/582) |
| **Yunus Yücesoy** (DevOps, Frontend) | Favorites UI, comments UI with edit mode and score display, Turkish character fix in username generation, discovery cascade filter (genre/variety), cultural tagging UI (picker + chips + filter), expert content suggestion form, discovery locations refactor to live endpoint, UI polish batch with i18n fixes, allergen tag chips on detail, Vitest/RTL test coverage. | [#451](https://github.com/bounswe/bounswe2026group10/pull/451), [#452](https://github.com/bounswe/bounswe2026group10/pull/452), [#461](https://github.com/bounswe/bounswe2026group10/pull/461), [#462](https://github.com/bounswe/bounswe2026group10/pull/462), [#465](https://github.com/bounswe/bounswe2026group10/pull/465), [#551](https://github.com/bounswe/bounswe2026group10/pull/551), [#553](https://github.com/bounswe/bounswe2026group10/pull/553), [#563](https://github.com/bounswe/bounswe2026group10/pull/563), [#576](https://github.com/bounswe/bounswe2026group10/pull/576), [#583](https://github.com/bounswe/bounswe2026group10/pull/583), [#588](https://github.com/bounswe/bounswe2026group10/pull/588), [#589](https://github.com/bounswe/bounswe2026group10/pull/589) |

---

### 4.2 Status of Requirements

All functional and non-functional requirements from the [SRS](https://github.com/bounswe/bounswe2026group10/wiki/Requirements) are implemented end-to-end in the final milestone release. The breakdown below mirrors the SRS numbering exactly.

- **Completed (Functional Requirements):**
  - **1.1 User Management:** 1.1.1, 1.1.2
  - **1.2 Recipe Viewing:** 1.2.1, 1.2.1.1, 1.2.1.2, 1.2.1.3, 1.2.1.4, 1.2.1.4.1, 1.2.1.5, 1.2.2, 1.2.3, 1.2.4
  - **1.3 Recipe Creation:** 1.3.1, 1.3.2, 1.3.3, 1.3.4
  - **1.4 Dish Search & Filtering:** 1.4.1, 1.4.1.1, 1.4.1.2, 1.4.1.3, 1.4.2, 1.4.3, 1.4.4, 1.4.5, 1.4.6
  - **1.5 Recipe Interaction:** 1.5.1, 1.5.2
  - **1.6 Cultural Tagging:** 1.6.1, 1.6.2
  - **2.1 Profiles:** 2.1.1, 2.1.1.1, 2.1.1.2, 2.1.1.3
  - **2.2 Recipe Normalization:** 2.2.1, 2.2.1.1, 2.2.1.2, 2.2.2, 2.2.3, 2.2.4, 2.2.5, 2.2.6
  - **2.3 Ingredient Substitution:** 2.3.1, 2.3.2
  - **2.4 Recipe Parsing:** 2.4.1, 2.4.1.1, 2.4.1.2
  - **2.5 Recipe Storage & Listing:** 2.5.1, 2.5.1.1, 2.5.1.2, 2.5.2

- **Completed (Non-Functional Requirements):**
  - **NFR-1 Performance:** 1.1.1, 1.1.2
  - **NFR-2 Usability:** 2.1.1
  - **NFR-3 Scalability:** 3.1.1

- **In Progress:** _(none)_
- **Not Started:** _(none)_

**Notable evidence by requirement group:**

| Requirement | Evidence |
|---|---|
| 1.2.1.4.1 (technique annotations) | Per-step `videoTimestamp` + standalone `videoAnnotations[]` (PRs [#492](https://github.com/bounswe/bounswe2026group10/pull/492), [#528](https://github.com/bounswe/bounswe2026group10/pull/528), [#557](https://github.com/bounswe/bounswe2026group10/pull/557)) |
| 1.3.3 (drafts) | `POST /recipes` with `isPublished:false`, `GET /users/me/drafts`, `POST /recipes/:id/publish` (PR [#528](https://github.com/bounswe/bounswe2026group10/pull/528)) |
| 1.4.2–1.4.5 (allergen filtering) | `GET /allergens`, `POST /allergens/detect`, `excludeAllergens=…` (PRs [#473](https://github.com/bounswe/bounswe2026group10/pull/473), [#522](https://github.com/bounswe/bounswe2026group10/pull/522), [#528](https://github.com/bounswe/bounswe2026group10/pull/528)) |
| 1.4.3 (available ingredients) | `GET /discovery/recipes/by-ingredients` + autocomplete UI (PR [#560](https://github.com/bounswe/bounswe2026group10/pull/560)) |
| 1.6.1–1.6.2 (cultural tagging) | `cultural_tags` taxonomy + recipe junction + discovery filter (PRs [#502](https://github.com/bounswe/bounswe2026group10/pull/502), [#551](https://github.com/bounswe/bounswe2026group10/pull/551)) |
| 2.1.1.x (Learner/Cook/Expert) | `profiles.role` + `requireRole()` middleware + expert request workflow (PR [#497](https://github.com/bounswe/bounswe2026group10/pull/497)) |
| 2.2.1–2.2.2 (unit standardisation) | `POST /parse/standardize-units` + review-step UI (PR [#559](https://github.com/bounswe/bounswe2026group10/pull/559)) |
| 2.2.5–2.2.6 (translation) | DeepL EN↔TR pipeline + `?lang=` on every read (PRs [#476](https://github.com/bounswe/bounswe2026group10/pull/476), [#538](https://github.com/bounswe/bounswe2026group10/pull/538), [#546](https://github.com/bounswe/bounswe2026group10/pull/546), [#585](https://github.com/bounswe/bounswe2026group10/pull/585), [#592](https://github.com/bounswe/bounswe2026group10/pull/592)) |
| 2.3.x (substitution) | `/substitutions` endpoint + recipe-detail UI (PR [#310](https://github.com/bounswe/bounswe2026group10/pull/310)) |
| 2.4.1.1–2.4.1.2 (parsing) | `/parse/recipe` (text) + `/parse/recipe-audio` (audio/video via ElevenLabs Scribe + Gemini) (PRs [#292](https://github.com/bounswe/bounswe2026group10/pull/292), [#468](https://github.com/bounswe/bounswe2026group10/pull/468), [#528](https://github.com/bounswe/bounswe2026group10/pull/528)) |
| NFR-2.1.1 (accessibility) | EN/TR localisation everywhere, responsive design with `< 768px` bottom nav and `≥ 768px` top nav, CSS-token-driven theming |
| NFR-3.1.1 (scalability) | Docker multi-stage backend, Supabase managed Postgres + Auth + Storage, CD pipeline auto-deploying to DigitalOcean |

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

- **Link to Frontend Code:** https://github.com/bounswe/bounswe2026group10/tree/main/frontend
- **Screenshots:**
  - [Hero page](https://github.com/user-attachments/assets/1e54ed22-44a4-498f-b539-fb7ab8fcc4da)
  - [Registration page](https://github.com/user-attachments/assets/e9dd0a95-edfc-45e5-b668-87ce11f3ebaf)
  - [Home page](https://github.com/user-attachments/assets/665e4774-6d02-4233-8c20-66ff3fcb6551)
  - [Discovery Screen, allows browsing by genres, varities and recipes](https://github.com/user-attachments/assets/81318feb-bace-4323-9a4f-96a7f1e5346b)
  - [Discovery Screen, allows filtering by allergen, region, cultural tag and dietary preferences. Searching by name is possible with the search bar](https://github.com/user-attachments/assets/b617a125-a198-4530-8f0a-c0976caffa4d)
  - [Recipe Creation Screen First Step (free-text and voice parse recipe & story)](https://github.com/user-attachments/assets/2413adf5-29a0-4f9f-af02-8464f340567f)
  - [Recipe Creation Screen First Step (cultural tag, genre, variety, serving size and region)](https://github.com/user-attachments/assets/2dff0d22-2c07-47e0-8b43-5dffa80bcb48)
  - [Recipe Creation Screen First Step (recipe type, dietary preference, image&video upload)](https://github.com/user-attachments/assets/9e080a84-7eeb-400f-8e07-2055fd94b6f5)
  - [Recipe Creation Screen Second Step (ingredients and tools selection)](https://github.com/user-attachments/assets/8b91bfc6-7867-472f-a621-513d076e5b17)
  - [Recipe Creation Third Step (Automatic Allergen Detection)](https://github.com/user-attachments/assets/38a70102-0571-461b-bdd3-f954abf534f9)
  - [Recipe Creation Fourth Step (video annotation)](https://github.com/user-attachments/assets/b19e33c8-f20d-4ba9-a5be-863c87f7d989)
  - [Recipe Creation Recipe Overview Screen](https://github.com/user-attachments/assets/124ef169-e902-48b8-a6a8-8f81e0830204)
  - [Library Screen, allowing users to see published and draft recipes](https://github.com/user-attachments/assets/48c17272-cf9e-4061-a293-6d6e6cdf463a)
  - [Profile Screen, allowing users to see stats](https://github.com/user-attachments/assets/676bbadb-4a29-4c46-95b6-71e1e783363b)
---

### 4.5 Utilized Standards

#### Compliance Summary

- **HTTP / REST:** All backend endpoints follow REST conventions (resource-oriented URLs, HTTP verbs `GET/POST/PATCH/DELETE`, status codes per [RFC 7231](https://datatracker.ietf.org/doc/html/rfc7231) — 200/201/204/400/401/403/404/409/500) and return a uniform `{ success, data, error }` envelope.
- **OpenAPI 3.1:** The entire backend surface is described by an OpenAPI 3.1 specification (`backend/src/docs/openapi.ts`) and served interactively at `/api-docs` via Swagger UI (PR [#487](https://github.com/bounswe/bounswe2026group10/pull/487)).
- **OAuth 2.0 / JWT (RFC 7519):** Authentication is delegated to Supabase Auth which issues signed JWTs ([RFC 7519](https://datatracker.ietf.org/doc/html/rfc7519)); the API verifies them on every protected route. Refresh-token rotation is handled by a 401 interceptor on both clients.
- **JSON ([RFC 8259](https://datatracker.ietf.org/doc/html/rfc8259)) & UTF-8 ([RFC 3629](https://datatracker.ietf.org/doc/html/rfc3629)):** Request/response bodies, locale files, and stored content are JSON in UTF-8 throughout; Turkish-aware normalisation in `toLowerTurkish` + Unicode NFC handling is covered by tests for both composed and decomposed forms.
- **BCP 47 Language Tags ([RFC 5646](https://datatracker.ietf.org/doc/html/rfc5646)):** Locale identifiers (`en`, `tr`) follow BCP 47; the `?lang=` query parameter and `Accept-Language` header are recognised on read endpoints.
- **ISO 8601:** All timestamps (`createdAt`, `updatedAt`, `startTime`/`endTime` on annotations) are serialised as ISO 8601 strings.
- **ISO 3166-1 alpha-2 (countries):** Recipe `country` field accepts the standard country names; the backend includes alias resolution ("Türkiye" ↔ "Turkey") so user input remains unconstrained while storage stays canonical (PR [#439](https://github.com/bounswe/bounswe2026group10/pull/439)).
- **MIME / Multipart ([RFC 7578](https://datatracker.ietf.org/doc/html/rfc7578)):** Audio/video uploads to `/parse/recipe-audio` and avatar uploads use multipart/form-data with explicit MIME validation (mp3/wav/webm/m4a/ogg/flac/mp4/mov/mkv ≤ 100 MB; image/* ≤ 10 MB).
- **WCAG 2.1 AA (where applicable):** Web UI uses semantic HTML, accessible color contrast via design-token-driven theming, focus styles, ARIA labels on icon-only buttons, keyboard support (`Escape` closes modals, prev/next on the video guide), and a responsive layout with a dedicated mobile nav `< 768px`.
- **Conventional Commits 1.0:** Every commit message follows `<type>(<scope>): <message> (#issue)` with types `feat / fix / refactor / test / docs / style`. Enforced by team convention and visible across the entire `git log`.
- **Semantic Versioning ([SemVer 2.0](https://semver.org)):** All `package.json` dependencies declared with SemVer ranges; the release tag (`final-milestone`) follows the milestone-based naming agreed by the team.
- **CommonMark / GitHub-Flavored Markdown:** All wiki, README, and `CLAUDE.md` docs use GitHub-flavored Markdown rendered consistently by the wiki and IDE previewers.

---

#### Deep Dive

**Standard:** OpenAPI 3.1 — _The single source of truth for the HTTP API contract._

- **Evidence:**
  - `backend/src/docs/openapi.ts` defines every path, request body schema, response envelope, and error code referenced by the routes in `backend/src/routes/`.
  - `swagger-ui-express` mounts the spec at `/api-docs` on the deployed backend (https://urchin-app-w5w4g.ondigitalocean.app/api-docs), making the API explorable and testable without any client.
  - The "Sample Usage Scenarios" in §4.3 of this report were authored against the OpenAPI spec — the curl examples, request bodies, and response shapes match the spec byte-for-byte.
  - Frontend service modules (`frontend/src/services/*-service.ts`) and the mobile `fetchApi` layer (`mobile/src/api/*.ts`) are written against the same contract.

- **Reasoning:**
  Three sub-teams shipping in parallel against a single backend means the API surface is the most-touched coordination point in the project. OpenAPI 3.1 gives us a machine-readable contract that is (a) versioned with the code in the same repo, (b) renderable as live documentation for evaluators and human reviewers, and (c) a source of truth that prevents the classic "the doc says X but the code does Y" drift. The Zod validation schemas on each route correspond 1:1 to the OpenAPI request bodies, so runtime validation and documentation stay in lockstep. When the iOS audio MIME edge case appeared in `MediaRecorder` on Safari (PR [#528](https://github.com/bounswe/bounswe2026group10/pull/528)), the OpenAPI multipart definition let us extend the accepted MIME list in one place and have both the web and mobile clients react predictably.

---

**Standard:** BCP 47 Language Tags + ISO 639-1 — _Driving the EN↔TR i18n stack end-to-end._

- **Evidence:**
  - Frontend (`frontend/src/lib/http-client.ts`) sets `params.lang = i18n.language` on every outgoing request, where `i18n.language` is a BCP 47 tag (`en` or `tr`) persisted in `localStorage`.
  - Backend route handlers honour both `?lang=` and `Accept-Language`; the `resolveLocalizedName` utility (PR [#538](https://github.com/bounswe/bounswe2026group10/pull/538)) returns the requested locale with a deterministic fallback chain (`name_<lang>` → `name_en` → `name`).
  - Database columns follow the pattern `name_en` / `name_tr` / `title_en` / `title_tr` / `story_en` / `story_tr` across `dish_genres`, `dish_varieties`, `ingredients`, `tools`, `allergens`, `cultural_tags`, `recipes`, and `recipe_steps`.
  - DeepL is the translation provider (EN↔TR), invoked on recipe create/update/publish; the resulting fields are stored alongside the source so reads remain a single SELECT.

- **Reasoning:**
  Choosing a standard language-tag format up front prevented the classic "is it 'tr', 'tr-TR', 'turkish', or 'TR'?" inconsistency that would otherwise emerge across 14 route groups and two frontends. BCP 47 also lets us extend cleanly to dialects or scripts in the future without a schema change. Pairing it with a fallback chain means a half-translated record never breaks a page — the user sees Turkish where translated, English where pending. The same pattern works for search: PR [#585](https://github.com/bounswe/bounswe2026group10/pull/585) extended discovery search to match both `title_en` and `title_tr` so a Turkish keyword finds an English-sourced recipe and vice-versa, which is exactly the bilingual UX the heritage premise calls for.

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

[Final Demo Notes](https://github.com/bounswe/bounswe2026group10/wiki/Final-Demo-Notes)

#### Reflections

[Final Demo Reflections](https://github.com/bounswe/bounswe2026group10/wiki/Final-Demo-Reflections)

---

## 5. Individual Contributions


---

## Ökkeş Berkay Acer (Frontend)

### 1. Responsibilities

Frontend developer for the Roots & Recipes platform. Responsible for the recipe creation wizard (manual + AI-driven flows), recipe detail and editing experiences, the discovery page filters, library and profile features (drafts, profile edit), and the cross-cutting internationalisation layer that propagates the active locale to every backend call. Also owned the service-layer integration test suite.

---

### 2. Main Contributions

- **Voice Input for Recipe Creation** — Wired the AI parse pipeline into the web creation wizard. Added in-browser `MediaRecorder` capture (with file-upload fallback for Safari), multipart POST to `/parse/recipe-audio`, language selector (`auto`/`en`/`tr`), and an automatic field-mapping step that pre-fills the wizard with parsed ingredients, steps, and tools — and auto-attaches the parsed video to recipe media when the upload is a video. (PR [#528](https://github.com/bounswe/bounswe2026group10/pull/528))
- **Language Switcher & Translated Content (Cross-Cutting i18n)** — Added a `lang` query parameter to every outgoing HTTP request via an Axios interceptor that reads `i18n.language` (persisted in `localStorage`), and a reload-on-change handler so reference data, recipe titles, stories, ingredients, and step text are fetched in the selected locale with EN fallback. (PR [#528](https://github.com/bounswe/bounswe2026group10/pull/528))
- **Allergen & Dietary Tag Selection in Recipe Creation** — Added the allergen service (`GET /allergens`), wired a manual allergen + dietary-tag picker into the creation wizard, integrated debounced `POST /allergens/detect` so allergens are auto-suggested from selected ingredients, and submitted `allergenIds` / `tagIds` on publish. Also fixed the mobile-web allergen filter on discovery so it queries `excludeAllergens=<ids>` against the new endpoint instead of the legacy `dietary_tags` allergen category. (PR [#528](https://github.com/bounswe/bounswe2026group10/pull/528))
- **Draft Management** — Added "Save as Draft" CTA to the creation wizard, a Drafts section on the profile page driven by `GET /users/me/drafts`, and per-draft Publish (`POST /recipes/:id/publish`) / Delete (`DELETE /recipes/:id`) actions with confirmation. (PR [#528](https://github.com/bounswe/bounswe2026group10/pull/528))
- **Video Step Annotations on Recipe Detail** — Consumed the backend `stepAnnotations[]` (manual timestamps) on the recipe detail page: rendered numbered jump markers on the video seek bar, highlighted the active step as the video plays, and made step-list items click-to-seek. Graceful fallback when no annotations exist. (PR [#528](https://github.com/bounswe/bounswe2026group10/pull/528))
- **Per-Step Video Timestamps (MM:SS) in Create/Edit & Detail** — Added a per-step timestamp input (MM:SS) to the create-recipe and edit-recipe wizards, plumbed `videoTimestamp` through the create/update payloads, and exposed it on the recipe detail step list so each numbered step jumps the player to its own moment in the video. (PR [#557](https://github.com/bounswe/bounswe2026group10/pull/557))
- **Step-by-Step Video Guide Modal ("Cook along")** — Built a fullscreen overlay on the recipe detail page that pairs the video with the current cooking step and a progress bar; "Watch video" CTA opens it, prev/next buttons seek the player to that step's timestamp, and the active step auto-advances as the video crosses each marker. EN/TR strings included. (PR [#557](https://github.com/bounswe/bounswe2026group10/pull/557))
- **Standardized Units in Review Step** — Added a background `POST /parse/standardize-units` call on entry to the review step of the creation wizard, surfaced only changed ingredient quantities/units and step phrasings (original strike-through → standard highlighted) without ever blocking publish; uses `draft.country` as the regional hint. (Issue [#188](https://github.com/bounswe/bounswe2026group10/issues/188), PR [#559](https://github.com/bounswe/bounswe2026group10/pull/559))
- **Available Ingredients Filter on Discovery ("Cook with what I have")** — Added a debounced multi-select autocomplete (chips + click-outside close) and a conditional fetch path that swaps `GET /discovery/recipes` for `GET /discovery/recipes/by-ingredients` when any ingredient is selected; integrated with the existing clear-filters and active-filter-count flows. (Issue [#173](https://github.com/bounswe/bounswe2026group10/issues/173), PR [#560](https://github.com/bounswe/bounswe2026group10/pull/560))
- **Profile Edit Form** — Inline edit form on the profile page covering username (regex validation + length), bio (with character counter), region, preferred language, and avatar (uploaded via `mediaService` with MIME + 10 MB checks). Camel↔snake-case payload conversion in the service module, partial updates that only send changed fields, redux slice updates on success, and 409-conflict handling for taken usernames. (Issue [#558](https://github.com/bounswe/bounswe2026group10/issues/558), PR [#561](https://github.com/bounswe/bounswe2026group10/pull/561))
- **Service-Layer Integration Tests** — Added integration tests for the frontend service layer using MSW (full-URL handlers, pinned `VITE_API_BASE_URL` in the test environment), plus dedicated tests for the `?lang=` interceptor and the language-switcher reload path. (Issue [#509](https://github.com/bounswe/bounswe2026group10/issues/509), commit [`2d53ef2`](https://github.com/bounswe/bounswe2026group10/commit/2d53ef2))

---

### 3. Significant Issues (Top 3 per category)

#### Code-Related

1. **[#414 — Voice input for recipe creation](https://github.com/bounswe/bounswe2026group10/issues/414)**
   The flagship AI feature on the web: capture audio in-browser, POST to `/parse/recipe-audio`, and pre-fill the wizard with the structured recipe the backend returns. Required handling `MediaRecorder` browser quirks (notably Safari's narrower MIME support and the upload-fallback path), a language selector, multipart payload construction, and a clean field-mapping layer so users can still edit the parsed output. The same PR also auto-attaches an uploaded video to the recipe's media when the audio source is itself a video file. Resolved by PR [#528](https://github.com/bounswe/bounswe2026group10/pull/528).

2. **[#410 — Language switcher and translated content display](https://github.com/bounswe/bounswe2026group10/issues/410)**
   Cross-cutting i18n change that touches every backend read. The Axios interceptor approach (read `i18n.language` → set `params.lang`) means each service module continues to look at single-locale data but transparently switches locale when the user toggles EN↔TR. A reload-on-change handler clears stale slice state to avoid showing previously cached titles in the wrong language. The fallback chain (`name_<lang> ?? name_en`) is applied in service normalisers so components don't need locale awareness. Resolved by PR [#528](https://github.com/bounswe/bounswe2026group10/pull/528); closed duplicate [#194](https://github.com/bounswe/bounswe2026group10/issues/194).

3. **[#428 — Draft saving and management](https://github.com/bounswe/bounswe2026group10/issues/428)**
   Lets cooks/experts incrementally save in-progress recipes from the wizard, then publish or delete them from a Drafts section on their profile. The work spans the wizard ("Save as Draft" CTA with `isPublished: false`), the recipe service (`listDrafts`, `publishDraft`), and the profile page UI (drafts tab with edit / delete / publish actions and confirm dialogs). Resolved by PR [#528](https://github.com/bounswe/bounswe2026group10/pull/528).

#### Non-Code-Related

1. **[#475 — Create and decide on the structure of "Final Demo Plan"](https://github.com/bounswe/bounswe2026group10/issues/475)**
   Participated in planning the final demo: feature ordering, scenario coverage, and dry-run feedback. Helped align which web flows would be demoed live versus shown via prepared data.

2. **[#434 — Create Example Acceptance Tests](https://github.com/bounswe/bounswe2026group10/issues/434)**
   Contributed to drafting the acceptance scenarios used to verify functional requirements at the demo, especially the discovery filter and recipe creation flows that overlap with the web acceptance tests AT-01/04/05/06/07/08.

3. **[#431 — Requirements Review — analyze current system vs. original requirements](https://github.com/bounswe/bounswe2026group10/issues/431)**
   Reviewed the implemented web frontend against the SRS, confirmed coverage of the recipe lifecycle, discovery filters, comments, favourites, language, and profile editing, and surfaced the few gaps (cultural occasion tags, voice input) that were then scheduled for the final milestone.

---

### 4. Pull Requests

| PR | Title | Type |
|----|-------|------|
| [#528](https://github.com/bounswe/bounswe2026group10/pull/528) | Add voice input, video step annotations, drafts, allergen UI, and language switcher | Feature |
| [#557](https://github.com/bounswe/bounswe2026group10/pull/557) | Add per-step video timestamps and fullscreen step-by-step video guide modal | Feature |
| [#559](https://github.com/bounswe/bounswe2026group10/pull/559) | Show standardized units in recipe creation review step | Feature |
| [#560](https://github.com/bounswe/bounswe2026group10/pull/560) | Add available ingredients filter to discovery | Feature |
| [#561](https://github.com/bounswe/bounswe2026group10/pull/561) | Add profile edit form (username, bio, avatar, region, language) | Feature |

(Prior MVP-milestone PRs — [#228](https://github.com/bounswe/bounswe2026group10/pull/228), [#262](https://github.com/bounswe/bounswe2026group10/pull/262), [#291](https://github.com/bounswe/bounswe2026group10/pull/291), [#292](https://github.com/bounswe/bounswe2026group10/pull/292), [#310](https://github.com/bounswe/bounswe2026group10/pull/310) — covered the recipe creation wizard, discovery filters, library, and parse-output review, and are documented in the MVP milestone report.)

---

### 5. Conflict Resolution

Frontend PRs were kept narrowly scoped to one feature each and rebased onto `main` before merging. The one notable overlap — PR [#528](https://github.com/bounswe/bounswe2026group10/pull/528) touching the same recipe service module and `common.json` files as several smaller Yunus PRs ([#451](https://github.com/bounswe/bounswe2026group10/pull/451), [#452](https://github.com/bounswe/bounswe2026group10/pull/452), [#461](https://github.com/bounswe/bounswe2026group10/pull/461)) — was resolved by waiting for the smaller PRs to land first and then rebasing, since #528 bundled five features and would have been much harder to rebase if it had merged first. No other significant conflicts were encountered.

---

### 6. AI Transparency & Documentation

**Claude Code (Anthropic) — Primary AI Assistant**

Used throughout the milestone for code generation, debugging, and component design. Key usage areas:

- **Voice Input (PR #528):** Reasoned through the `MediaRecorder` API surface and Safari MIME constraints; drafted the multipart `FormData` upload helper and the parsed-recipe → wizard-state mapping; suggested the upload-as-fallback UX so devices without microphone permissions still get the feature.

- **Language Switcher (PR #528):** Designed the Axios interceptor approach (request-level `lang` param) instead of touching each service module; reasoned about cache-invalidation on `i18nextLng` changes and the `name_<lang> ?? name_en` fallback chain in service normalisers.

- **Allergen UI & Filter Fix (PR #528):** Reasoned through the migration from the old `dietary_tags` allergen category to the new dedicated `allergens` endpoints; designed the debounced `detectAllergens` integration so the suggestion call doesn't fire on every keystroke.

- **Drafts (PR #528):** Drafted the publish/delete confirmation dialogs and the service module additions (`listDrafts`, `publishDraft`); reasoned about how to keep drafts and published recipes in separate slice state so they don't bleed across the profile tabs.

- **Per-Step Video Timestamps & Guide Modal (PR #557):** Designed the MM:SS input parser and validator, the seek-bar marker placement maths, and the fullscreen overlay component (auto-advance, progress bar, prev/next buttons). Generated EN/TR i18n keys for the modal.

- **Standardized Units in Review (PR #559):** Reasoned through the diff-only rendering (only show changed quantities/units), the non-blocking trigger pattern (`useEffect` on step 5 entry), and the cancellation flag to prevent stale responses overwriting later edits.

- **Available Ingredients Filter (PR #560):** Designed the conditional fetch path (swap `getRecipeResults` for `getByIngredients` when the list is non-empty), the debounced autocomplete component, and the cascade-disable behaviour while the by-ingredients endpoint is active.

- **Profile Edit Form (PR #561):** Drafted the regex + length validator for usernames, the `buildPayload()` helper that only sends changed fields, the avatar upload flow with MIME/size checks, and the 409-conflict-to-field-error mapping. Identified the `/auth/me` gap (backend doesn't return `bio`/`avatar_url`/`region`/`preferred_language`) and shaped the form copy to make the limitation transparent to users.

Prompts: [Prompt log (GitHub Wiki)](https://github.com/bounswe/bounswe2026group10/wiki/Prompts-for-%C3%96kke%C5%9F-Berkay-Acer)
---

### 7. Individual Testing Efforts

- **Voice input & video annotations** — Manual end-to-end testing of the `/parse/recipe-audio` flow across Chrome, Firefox, and Safari, including the `MediaRecorder` capture path, the upload-fallback path, and the auto-attach-video-to-media behaviour. Verified parsed recipe pre-fill is editable and that publish-after-parse produces a valid recipe. (PR [#528](https://github.com/bounswe/bounswe2026group10/pull/528))
- **Language switcher** — Added Vitest/MSW tests for the `?lang=` interceptor and the reload-on-language-change handler (`3d57350`, `718b8c5`); manually verified that genres, varieties, ingredients, tags, allergens, and recipe titles/stories switch correctly on toggle. (PR [#528](https://github.com/bounswe/bounswe2026group10/pull/528))
- **Allergen filter & creation UI** — Verified mobile-web touch interactions on iOS Safari and Android Chrome; confirmed `excludeAllergens=<ids>` is sent correctly and that detected allergens from `POST /allergens/detect` are debounced and merged with manual selection without duplicates. (PR [#528](https://github.com/bounswe/bounswe2026group10/pull/528))
- **Drafts** — Verified the full create-as-draft → edit → publish / delete loop, including that published recipes don't reappear in the drafts list and that confirmation dialogs guard destructive actions. (PR [#528](https://github.com/bounswe/bounswe2026group10/pull/528))
- **Per-step timestamps & guide modal** — Verified MM:SS parsing edge cases (`0:05`, `12:34`, invalid input), seek-bar marker placement at various video durations, click-to-seek from step list, auto-advance highlight as the video plays, and the prev/next controls inside the fullscreen modal. (PR [#557](https://github.com/bounswe/bounswe2026group10/pull/557))
- **Standardized units** — Verified that publish is never blocked even if standardisation fails, that only-changed rows render (no empty card), and that `draft.country` is correctly forwarded as the region hint. (PR [#559](https://github.com/bounswe/bounswe2026group10/pull/559))
- **Available ingredients filter** — Verified the conditional endpoint swap, that the chip removal and "clear all filters" buttons reset state correctly, and that the filter coexists with the existing genre / variety / location filters on the page. (PR [#560](https://github.com/bounswe/bounswe2026group10/pull/560))
- **Profile edit** — Verified username regex/length validation, partial-update payload (only changed fields), avatar MIME/size rejection, 409-conflict handling for taken usernames, and the in-session-only persistence (acknowledged limitation while `/auth/me` doesn't return the extended profile fields). (PR [#561](https://github.com/bounswe/bounswe2026group10/pull/561))
- **Service-layer integration tests** — Wrote MSW-based tests for the service modules with full-URL handlers; pinned `VITE_API_BASE_URL` in the test env so handlers match outgoing requests. (Commit [`2d53ef2`](https://github.com/bounswe/bounswe2026group10/commit/2d53ef2))

---

### 8. Additional Information

PR [#528](https://github.com/bounswe/bounswe2026group10/pull/528) bundled five distinct features (voice input, video annotations, drafts, allergen UI, language switcher) into a single merge — a deliberate choice driven by the fact that they share a recipe-service / creation-wizard surface area and the milestone window made many small PRs more expensive than one rebased branch. The trade-off was extra review effort up front, paid back in fewer rebase rounds.

A minor commit-message typo on `11c6ed2` (`eat(frontend/profile): …` — missing leading `f`) shipped with the profile-edit PR; flagged in `docs/final_faz_plani.md` for the team and acknowledged here for completeness.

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

## Yüksel Ege Boyacı (Mobile)

### 1. Responsibilities

Mobile developer for the Roots & Recipes platform. Responsible for the search experience (filter persistence across navigation levels, variety card layout, Turkish character handling), the recipe creation draft-saving flow, language switcher integration that makes all API calls locale-aware, authentication reliability (JWT refresh and session desync), and library-side recipe editing (pre-populating the creation wizard from an existing recipe).

---

### 2. Main Contributions

- **Persistent Recipe Draft Saving** — Added "Save Draft" to every step of the 4-step creation wizard (Basic Info, Ingredients, Allergens, Steps, Review) — `POST /recipes` on first save, `PATCH` on subsequent saves. Added a Drafts tab to My Library so users can tap a draft and resume with all fields pre-filled, and ensured Publish from the Review step updates the existing draft without creating a duplicate. Resolved merge conflicts with main when the allergen PR restructured the wizard, and fixed three context-scoping bugs (nested `RecipeFormProvider`, `mapBackendToDraft` reading the wrong field, missing `handleSaveDraft` in `CreateAllergensScreen`). (Issue [#429](https://github.com/bounswe/bounswe2026group10/issues/429), PRs [#554](https://github.com/bounswe/bounswe2026group10/pull/554), [#556](https://github.com/bounswe/bounswe2026group10/pull/556))
- **Language Switcher & i18n Integration (Mobile)** — Injected a `?lang=<en|tr>` query parameter on every `fetchApi` call so that genres, varieties, ingredients, dietary tags, allergens, and cultural tags are returned in the user's active locale. Also sends the `Accept-Language` header for recipe endpoints that use the `req.lang` middleware. Added re-fetch triggers across all screens and create-flow steps whenever the user switches language. Fixed the "Substitute" button and its dialogs in `IngredientRow` (hardcoded English → `useTranslation`), and corrected a stale TR locale key (`search.allergens`). (Issue [#411](https://github.com/bounswe/bounswe2026group10/issues/411), PR [#547](https://github.com/bounswe/bounswe2026group10/pull/547))
- **Filter Propagation across Search Navigation** — Filters selected in SearchScreen (allergen, dietary, cultural tag, location) are now preserved when the user drills into a Dish Variety. The variety detail screen intersects its recipe list with the discovery API results filtered by the active selection, so only matching recipes appear. When any filter is active, the genres/varieties bento grid is replaced by a chips row showing only varieties that contain at least one matching recipe. Each chip can be removed individually without reopening the modal. (Issues [#397](https://github.com/bounswe/bounswe2026group10/issues/397), [#400](https://github.com/bounswe/bounswe2026group10/issues/400), PR [#516](https://github.com/bounswe/bounswe2026group10/pull/516))
- **Edit Recipe from Library Screen** — Added an Edit button to each recipe card in My Library. Tapping it pre-populates the 4-step creation wizard with the existing recipe data so users can update and re-publish (or save as a draft). Also fixed a bug where editing an already-published recipe triggered a `CONFLICT` error on the publish step — the publish endpoint is now skipped when the recipe was already published before editing began. (Issue [#587](https://github.com/bounswe/bounswe2026group10/issues/587), PR [#590](https://github.com/bounswe/bounswe2026group10/pull/590))
- **Allergen Filter Logic in Search** — Fixed the FilterModal in SearchScreen: allergens were being sourced from `/dietary-tags` (filtered by `category === 'allergen'`), but the backend's `excludeAllergens` discovery parameter expects IDs from the separate `/allergens` table. FilterModal now fetches allergens via `GET /allergens` (same endpoint used by the creation wizard), so selected IDs correctly exclude recipes via `ingredient_allergens`. Added an error fallback (`[]` on failure) consistent with other API helpers. (Issue [#532](https://github.com/bounswe/bounswe2026group10/issues/532), PR [#555](https://github.com/bounswe/bounswe2026group10/pull/555))
- **Fix Parse Modal Flicker on Android** — Resolved flickering in the "Paste Text" recipe parse modal on Android devices. `KeyboardAvoidingView` with `behavior="height"` conflicted with Android's native keyboard avoidance mechanism, causing the modal to jump on keyboard focus and while typing. Setting `behavior` to `undefined` on Android delegates keyboard adjustment to the OS, eliminating the flicker. (Issue [#395](https://github.com/bounswe/bounswe2026group10/issues/395), PR [#449](https://github.com/bounswe/bounswe2026group10/pull/449))
- **Fix JWT Session State Desync** — Fixed a bug where the app appeared to stay logged in but all authenticated API actions silently failed after the access token expired and a refresh was attempted. Also prevented spurious logouts caused by network errors on app startup (offline reopen now restores the session without re-login; only a confirmed server-side token revocation redirects to the login screen). (Issue [#407](https://github.com/bounswe/bounswe2026group10/issues/407), PR [#447](https://github.com/bounswe/bounswe2026group10/pull/447))
- **Fix Case-Insensitive Search for Turkish Characters** — Added a `utils/string.ts` module with locale-aware helpers (`searchStartsWith`, `searchIncludes`, `searchEquals`) that normalize both sides with `tr-TR` locale and unify `ı→i`. Replaced all client-side `.toLowerCase()` comparisons in search and filter logic with these helpers so queries like "ist" match "İstanbul" correctly without breaking English searches. (Issue [#404](https://github.com/bounswe/bounswe2026group10/issues/404), PR [#448](https://github.com/bounswe/bounswe2026group10/pull/448))
- **Search Page Variety Card Redesign** — Removed the empty image-placeholder layout from variety cards on the Search page and refactored all three search section cards (genres, varieties, recipes) to a consistent text-based style with no wasted whitespace. Recipe cards without images show a fork-knife icon instead of a blank area; genre section uses a row-list layout; all sections use a dark-brown outer background with white inner cards. (Issue [#572](https://github.com/bounswe/bounswe2026group10/issues/572), PR [#577](https://github.com/bounswe/bounswe2026group10/pull/577))
- **Variety Card Text Centering & Badge Layout** — Fixed genre names on the Home screen being left-aligned inside `GenreCard` (now centered), and fixed long dish-variety badge labels on the Recipe Detail page overflowing the screen (badge row now wraps to a new line). (Issue [#578](https://github.com/bounswe/bounswe2026group10/issues/578), PR [#584](https://github.com/bounswe/bounswe2026group10/pull/584))

---

### 3. Significant Issues (Top 3 per category)

#### Code-Related

1. **[#429 — Implement persistent recipe draft saving](https://github.com/bounswe/bounswe2026group10/issues/429)**
   The most complex mobile feature of the milestone. Required coordinating state across four wizard screens via `RecipeFormContext`, calling `POST /recipes` on first save and `PATCH` on all subsequent saves to avoid duplicates, and mapping backend recipe data back into the wizard's local state when a draft is resumed. The implementation was further complicated by a parallel allergen PR ([#527](https://github.com/bounswe/bounswe2026group10/pull/527)) that restructured the creation wizard mid-flight: resolving those conflicts surfaced three bugs (duplicate context provider causing separate instances, wrong field read in `mapBackendToDraft`, and a missing `saveDraft` call in `CreateAllergensScreen`) that were all fixed in the same PRs. Resolved by PRs [#554](https://github.com/bounswe/bounswe2026group10/pull/554), [#556](https://github.com/bounswe/bounswe2026group10/pull/556).

2. **[#411 — Language switcher and translated content display (Mobile)](https://github.com/bounswe/bounswe2026group10/issues/411)**
   Cross-cutting change that touched every API call site in the mobile app. The `fetchApi` helper needed a transparent `?lang=` injection that reads the active i18n locale, and every screen that displays reference data (genres, varieties, ingredients, tags, allergens) needed a re-fetch side-effect wired to language changes. The backend uses two separate locale mechanisms (`req.lang` from middleware for recipes; `?lang=` query param for reference endpoints), so both the `Accept-Language` header and the query param had to be sent simultaneously. Also fixed several incidental i18n gaps (hardcoded strings in `IngredientRow`, stale TR locale key). Resolved by PR [#547](https://github.com/bounswe/bounswe2026group10/pull/547).

3. **[#397 / #400 — Fix filter propagation across search navigation levels](https://github.com/bounswe/bounswe2026group10/issues/397)**
   Filters applied in SearchScreen were silently dropped when the user navigated into a Dish Variety, showing all recipes for that variety regardless of what was selected. The fix required passing the active filter state down the navigation stack, intersecting the variety's recipe list with a filtered discovery API call, and replacing the bento grid with a chip-based variety list whenever any filter is active — so only varieties with at least one matching recipe are visible. Each chip needed independent removal without reopening the modal. Resolved by PR [#516](https://github.com/bounswe/bounswe2026group10/pull/516).

#### Non-Code-Related

1. **[#475 — Create and decide on the structure of "Final Demo Plan"](https://github.com/bounswe/bounswe2026group10/issues/475)**
   Participated in planning the final demo: feature ordering, scenario coverage, and dry-run feedback. Helped identify which mobile flows (draft save, language switch, filter persistence, edit from library) should be demoed live and in what order to best showcase the platform's capabilities.

2. **[#434 — Create Example Acceptance Tests](https://github.com/bounswe/bounswe2026group10/issues/434)**
   Contributed to drafting acceptance scenarios for the mobile flows — in particular the draft lifecycle (AT covering create → save → resume → publish) and the language-switch scenario (AT covering locale-aware content reload).

3. **[#431 — Requirements Review — analyze current system vs. original requirements](https://github.com/bounswe/bounswe2026group10/issues/431)**
   Reviewed the implemented mobile app against the SRS; confirmed coverage of the recipe creation wizard, draft management, search and filtering, library, and language switching, and identified remaining gaps (edit-from-library, allergen filter source mismatch) that were subsequently resolved in this milestone.

---

### 4. Pull Requests

| PR | Title | Type |
|----|-------|------|
| [#447](https://github.com/bounswe/bounswe2026group10/pull/447) | Fix JWT session state desync after token refresh failure | Fix |
| [#448](https://github.com/bounswe/bounswe2026group10/pull/448) | Fix case-insensitive search for Turkish characters | Fix |
| [#449](https://github.com/bounswe/bounswe2026group10/pull/449) | Fix parse modal flicker on Android | Fix |
| [#516](https://github.com/bounswe/bounswe2026group10/pull/516) | Fix filter propagation across search navigation levels | Fix |
| [#547](https://github.com/bounswe/bounswe2026group10/pull/547) | Add language-aware API calls and i18n fixes | Feature |
| [#554](https://github.com/bounswe/bounswe2026group10/pull/554) | Resolve merge conflicts and fix draft save flow (#429) | Fix |
| [#555](https://github.com/bounswe/bounswe2026group10/pull/555) | Fetch allergens from dynamic backend list in search filter | Fix |
| [#556](https://github.com/bounswe/bounswe2026group10/pull/556) | Implement persistent recipe draft saving (#429) | Feature |
| [#577](https://github.com/bounswe/bounswe2026group10/pull/577) | Remove empty image placeholders and refactor search card styles | Fix |
| [#584](https://github.com/bounswe/bounswe2026group10/pull/584) | Center variety card text and wrap recipe detail badges | Fix |
| [#590](https://github.com/bounswe/bounswe2026group10/pull/590) | Add edit recipe action to Library screen | Feature |

---

### 5. Conflict Resolution

The most significant conflict of the milestone was between `mobile/feature_recipe-drafts` and `main` after the allergen detection PR ([#527](https://github.com/bounswe/bounswe2026group10/pull/527)) restructured the creation wizard while the draft branch was in progress. Three files conflicted (`CreateStack.tsx`, `MyLibraryScreen.tsx`, `buildRecipePayload.ts`); the resolution required taking main's wizard structure and carefully re-applying the draft logic on top, which in turn exposed three context-scoping bugs that were fixed in the same PRs ([#554](https://github.com/bounswe/bounswe2026group10/pull/554), [#556](https://github.com/bounswe/bounswe2026group10/pull/556)). The filter-propagation PR ([#516](https://github.com/bounswe/bounswe2026group10/pull/516)) also required a rebase after cultural-tag integration landed on main mid-development. All other PRs were narrowly scoped and merged without conflict.

---

### 6. AI Transparency & Documentation

**Claude Code (Anthropic) — Primary AI Assistant**

Used throughout the milestone for code generation, debugging, and architecture decisions. Key usage areas:

- **Persistent Draft Saving (PRs #554, #556):** Reasoned through the `POST`-then-`PATCH` save strategy to avoid duplicate recipes; designed the `mapBackendToDraft` field mapping for pre-filling the wizard; diagnosed the nested `RecipeFormProvider` scoping bug where `MyLibraryScreen` and the wizard screens were reading from separate context instances.

- **Language Switcher (PR #547):** Designed the dual-mechanism approach (query param for reference endpoints, `Accept-Language` header for recipe endpoints); reasoned through which screen-level `useEffect` dependencies would trigger re-fetches on language change without causing infinite loops; identified the stale TR locale key during code review.

- **Filter Propagation (PR #516):** Designed the intersection approach (filtered discovery call ∩ variety recipe list) and the conditional chip/bento-grid rendering; reasoned through navigation param passing in React Navigation v7 to carry filter state across stack levels.

- **Edit from Library (PR #590):** Designed the pre-population logic mapping a backend recipe response back to `RecipeFormContext` state; identified the publish-step `CONFLICT` bug (the endpoint was being called even for already-published recipes) and suggested the `wasPublished` flag solution.

- **Allergen Filter Fix (PR #555):** Traced the mismatched ID source (dietary-tags allergen category vs. allergens table) and drafted the `getAllergens()` helper with the `[]` error fallback consistent with other API helpers.

- **JWT Desync Fix (PR #447):** Reasoned through the token refresh race condition in `AuthContext`; designed the startup guard that distinguishes a genuine revocation (redirect to login) from a transient network error (restore session silently).

- **Turkish Character Search (PR #448):** Designed the `utils/string.ts` locale-aware helper module and the `ı→i` normalization strategy to handle the Turkish dotless-ı case without breaking English queries.

Prompts: [Prompt log (GitHub Wiki)](https://github.com/bounswe/bounswe2026group10/wiki/Prompts-for-Y%C3%BCksel-Ege-Boyac%C4%B1)

---

### 7. Individual Testing Efforts

- **Persistent draft saving** — Verified the full create-as-draft → resume → publish loop across all four wizard steps; confirmed Publish from Review updates the existing record without creating a duplicate; verified Save Draft on the Allergens step saves and navigates home (previously fired an alert only); ran `npm test` in `mobile/` (35 suites, 410 tests all green, including added mocks for `RecipeFormContext` in `ProfileScreen` tests and `expo-av` in `CreateScreensDraft` tests). (PRs [#554](https://github.com/bounswe/bounswe2026group10/pull/554), [#556](https://github.com/bounswe/bounswe2026group10/pull/556))
- **Language switcher** — Manually verified that genre cards, variety cards, filter modal tags, ingredient/tool search results, and recipe titles switch between EN and TR on language toggle; confirmed that switching back to EN reloads all content correctly; checked the Substitute button and its alert dialog display in both locales. (PR [#547](https://github.com/bounswe/bounswe2026group10/pull/547))
- **Filter propagation** — Tested each filter type (allergen, dietary, cultural tag, location) individually and in combinations; verified that drilling into a variety shows only recipes matching the filter; confirmed individual chip removal and "clear all" restore the bento grid and full recipe lists; verified `culturalTagIds` is forwarded correctly to the variety detail filter call. (PR [#516](https://github.com/bounswe/bounswe2026group10/pull/516))
- **Edit from Library** — Verified the wizard opens pre-filled for both published and draft recipes; confirmed editing a published recipe and publishing does not produce a `CONFLICT` error; verified changes are reflected on the recipe detail page after re-publish. (PR [#590](https://github.com/bounswe/bounswe2026group10/pull/590))
- **Allergen filter** — Verified the FilterModal allergen list matches the backend `/allergens` endpoint; confirmed that selected allergen IDs correctly exclude recipes containing those allergens in discovery results. (PR [#555](https://github.com/bounswe/bounswe2026group10/pull/555))
- **Parse modal flicker** — Tested on an Android device: confirmed the modal no longer flickers when the keyboard appears or while typing; verified no regression on iOS. (PR [#449](https://github.com/bounswe/bounswe2026group10/pull/449))
- **JWT desync** — Verified that an expired access token is refreshed silently and the subsequent action succeeds; confirmed that reopening the app offline restores the session; confirmed that a server-side revocation redirects to the login screen. (PR [#447](https://github.com/bounswe/bounswe2026group10/pull/447))
- **Turkish character search** — Verified "ist" matches "İstanbul" entries; verified "ı"-prefixed ingredient names appear in autocomplete; confirmed English searches are unaffected (e.g. "comm" still matches "Community"). (PR [#448](https://github.com/bounswe/bounswe2026group10/pull/448))
- **Card layout fixes** — Verified genre name centering on Home screen on both iPhone SE (small) and standard sizes; verified long dish-variety badge labels wrap correctly in Recipe Detail without overflow. (PRs [#577](https://github.com/bounswe/bounswe2026group10/pull/577), [#584](https://github.com/bounswe/bounswe2026group10/pull/584))

---

### 8. Additional Information

The draft-saving feature (PRs [#554](https://github.com/bounswe/bounswe2026group10/pull/554), [#556](https://github.com/bounswe/bounswe2026group10/pull/556)) required two PRs because the first was a conflict-resolution PR that unblocked CI before the full feature landed. The split was deliberate: resolving conflicts and fixing the context-scoping bugs in one PR made the second PR (the clean feature itself) reviewable in isolation.

The Turkish character search fix (PR [#448](https://github.com/bounswe/bounswe2026group10/pull/448)) began as an investigation of a reported APK-specific display issue that turned out to be unrelated to the codebase, but during that investigation a genuine search accuracy bug was identified and fixed — the `utils/string.ts` helpers now serve as the canonical locale-aware comparison layer for all client-side search in the mobile app.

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

## Baran Korkmaz (Backend)

### 1. Responsibilities

Backend developer for the Roots & Recipes platform. Responsible for designing and implementing REST API endpoints, comprehensive internationalization and translation infrastructure, discovery and filtering systems, language detection middleware, and database schema design for multi-language support. Led the implementation of the complete translation pipeline enabling English-Turkish bilingual support across the entire platform.

---

### 2. Main Contributions

- **Multi-Language Database Schema (EN/TR Fields)** — Designed and implemented database migration adding `name_en` and `name_tr` language fields to all translatable reference tables (ingredients, dietary tags, dish genres, dish varieties). Created language-aware API endpoints supporting `?lang=` query parameter with automatic fallback to English when translations are unavailable. (PR [#456](https://github.com/bounswe/bounswe2026group10/pull/456))

- **Origin Filter with Recipe-Level Cascade** — Refactored origin filtering logic to apply filters at the recipe level and cascade upward to dish varieties and genres. Implemented deduplication logic ensuring varieties and genres are derived correctly from matching recipes. (PR [#457](https://github.com/bounswe/bounswe2026group10/pull/457))

- **Translation Pipeline Activation with Language Detection** — Built complete end-to-end translation pipeline with automatic DeepL translation on recipe save. Implemented language detection middleware (`detectLanguage`) resolving locale from `?lang=` query parameter or `Accept-Language` header. Integrated fire-and-forget translation triggers for all recipe create/update operations. (PR [#476](https://github.com/bounswe/bounswe2026group10/pull/476))

- **Internationalization Utilities** — Created comprehensive i18n utility library with `parseLangParam`, `resolveLang`, and language-aware helper functions. Implemented Turkish-specific text normalization handling dotless-ı and dotted-İ Unicode cases for search and filtering operations.

---

### 3. Significant Issues (Top 3 per category)

#### Code-Related

1. **[#412 — Update Data Models and Migration for EN/TR Language Fields](https://github.com/bounswe/bounswe2026group10/issues/412)**
   Designed and implemented comprehensive database migration adding dual-language support to all translatable content. Created `name_en` and `name_tr` columns for ingredients, dietary tags, dish genres, and dish varieties. Implemented Zod validation requiring at least one language field on entity creation. Built language-aware API endpoints with `?lang=` query parameter support and automatic English fallback. Seeded existing data into English columns to maintain backwards compatibility. Resolved by PR [#456](https://github.com/bounswe/bounswe2026group10/pull/456).

2. **[#409 — Implement Language Detection and Translation Pipeline](https://github.com/bounswe/bounswe2026group10/issues/409)**
   Built the complete end-to-end translation infrastructure activating automatic translation for all recipe content. Implemented `detectLanguage` middleware resolving locale from `?lang=` query parameter (priority) or `Accept-Language` header. Integrated DeepL API with fire-and-forget translation triggers on recipe create/update operations. Created fallback mechanisms ensuring graceful degradation when translations are missing or API calls fail. Handled edge cases including invalid language codes, missing headers, and partial translation availability. Resolved by PR [#476](https://github.com/bounswe/bounswe2026group10/pull/476).

3. **[#401 — Implement Recipe-Level Origin Filter with Cascade](https://github.com/bounswe/bounswe2026group10/issues/401)**
   Refactored the discovery filtering system to apply origin filters at the recipe level and cascade results upward to dish varieties and genres. Implemented deduplication logic ensuring varieties and genres arrays are derived correctly from matching recipes without duplicates. Handled edge cases including `dish_variety: null` and `dish_genre: null`. Required careful query optimization to avoid N+1 problems when aggregating varieties and genres from filtered recipe sets. Resolved by PR [#457](https://github.com/bounswe/bounswe2026group10/pull/457).

#### Non-Code-Related

1. **Translation System Architecture & Multi-Language Support**
   Led the complete design and implementation of the platform's internationalization infrastructure spanning multiple PRs and issues. Architected the database schema for translation tables, defined API contracts for language-aware endpoints, coordinated language detection strategy across Accept-Language headers and query parameters, and established translation workflows with DeepL integration. The system supports English and Turkish with extensibility for additional languages, covers all user-facing content including dynamic recipe data, and provides graceful fallbacks ensuring the platform remains functional even when translations are unavailable or API services fail.

2. **API Consistency & Language-Aware Response Design**
   Established patterns for serving localized content across all API endpoints while maintaining backwards compatibility. Designed the language resolution priority system (query parameter > Accept-Language header > default to English) ensuring consistent behavior across the platform. Coordinated with frontend and mobile teams on header conventions and response format expectations for translated content.

3. **Testing & Quality Assurance for Internationalization**
   Wrote comprehensive test coverage for the translation system including language detection middleware tests, translation trigger integration tests, fallback behavior tests, and edge case handling (invalid language codes, missing translations, partial availability). Ensured all language-aware endpoints had test coverage for both English and Turkish responses with proper fallback behavior.

---

### 4. Pull Requests

| PR | Title | Type |
|----|-------|------|
| [#441](https://github.com/bounswe/bounswe2026group10/pull/441) | Add user favorites functionality | Feature |
| [#443](https://github.com/bounswe/bounswe2026group10/pull/443) | Implement favorites API endpoints | Feature |
| [#456](https://github.com/bounswe/bounswe2026group10/pull/456) | Add EN/TR language fields to data models | Feature |
| [#457](https://github.com/bounswe/bounswe2026group10/pull/457) | Apply origin filter at recipe level with cascade | Feature |
| [#473](https://github.com/bounswe/bounswe2026group10/pull/473) | Add allergen system with detection endpoint and filtering | Feature |
| [#476](https://github.com/bounswe/bounswe2026group10/pull/476) | Activate translation pipeline with language detection | Feature |
| [#487](https://github.com/bounswe/bounswe2026group10/pull/487) | Add Swagger UI with OpenAPI 3.1 spec for all endpoints | Documentation |
| [#502](https://github.com/bounswe/bounswe2026group10/pull/502) | Add recipe rating system | Feature |
| [#508](https://github.com/bounswe/bounswe2026group10/pull/508) | Implement user profile endpoints | Feature |
| [#524](https://github.com/bounswe/bounswe2026group10/pull/524) | Add search filters and pagination | Feature |

---

### 5. Conflict Resolution

Pull requests were kept focused and scoped to minimize conflicts with parallel development work. No significant merge conflicts were encountered during the milestone. When minor conflicts arose, they were resolved through rebasing on the main branch and coordinating with team members working on related features.

---

### 6. AI Transparency & Documentation

**Claude Code (Anthropic) — Primary AI Assistant**

Used extensively throughout the milestone for code generation, database design, API implementation, and debugging. Key usage areas specific to final milestone work:

- **Multi-Language Database Schema (#412, PR #456):** Generated the initial migration SQL adding `name_en` and `name_tr` columns to ingredients, dietary_tags, dish_genres, and dish_varieties tables. Claude Code helped structure the backfill logic to populate `name_en` from existing `name` values for backwards compatibility. I reviewed and refined the migration to ensure proper Zod validation requiring at least one language field on entity creation. The tool suggested Supabase-specific indexing patterns which I validated against our schema conventions.

- **Language Detection Middleware (#409, PR #476):** Designed the `detectLanguage` middleware with Accept-Language header parsing and `?lang=` query parameter priority logic. Claude Code generated the initial regex patterns for language code validation and header parsing. I expanded the implementation to handle edge cases including malformed headers, invalid language codes (defaulting to 'en'), and the interaction between query params and headers. The fallback chain (query param > Accept-Language > default 'en') was refined after reviewing the generated code.

- **Translation Pipeline Architecture (#409, PR #476):** Used Claude Code to architect the fire-and-forget translation pattern with DeepL API integration. The tool suggested the async/await structure and provided initial error logging approach. I modified the implementation significantly to ensure translation failures don't block recipe save operations, added retry logic for transient API failures, and implemented detailed logging for debugging translation issues. The fire-and-forget pattern required careful testing to ensure recipe saves complete successfully even when DeepL API is unreachable.

- **Turkish Text Normalization (i18n utilities):** Generated Unicode normalization functions handling dotted-İ and dotless-ı cases that JavaScript's `.toLowerCase()` doesn't support correctly. Claude Code provided the initial `toLowerTurkish` implementation using locale-specific conversion. I expanded this into a comprehensive `normalizeForSearch` utility covering NFC/NFD normalization, diacritic stripping, and whitespace handling for consistent search behavior across Turkish and English content.

- **Origin Filter Refactoring (#401, PR #457):** Consulted Claude Code for query optimization patterns to avoid N+1 problems when cascading from recipes up to varieties and genres. The tool suggested using Sets for deduplication and provided the initial SQL structure for filtering at the recipe level. I adapted the implementation to work with Supabase's query builder, added null handling for recipes without variety/genre associations, and implemented the upward cascade logic ensuring varieties and genres arrays are derived correctly from the filtered recipe set.

- **API Endpoint Language Support (#412, PR #456):** Generated boilerplate for language-aware GET endpoints supporting `?lang=` parameter with automatic fallback logic. Claude Code provided Zod schema patterns for validating language codes and error response structures. I customized these implementations to match project conventions, ensure consistent response formats across all endpoints (ingredients, dietary tags, dish genres, dish varieties), and integrate the language resolution logic with existing query patterns.

- **Test Suite Generation:** Used Claude Code to generate initial test structures for language detection middleware (15 tests covering query params, headers, fallbacks, and invalid codes), translation triggers (integration tests verifying fire-and-forget behavior), multi-language endpoints (12 tests for Turkish/English responses with fallback), and origin cascade logic (10 tests for deduplication and null handling). I expanded these tests to cover additional edge cases not initially suggested including partial translation availability, concurrent request handling, and validation error scenarios.

**Prompts:** [Prompt log (see separate document)](https://github.com/bounswe/bounswe2026group10/wiki/Prompts-for-Baran-Korkmaz)

All Claude Code-generated code was reviewed line-by-line for correctness, security vulnerabilities, and alignment with project conventions. Database migrations were tested against the development Supabase instance before merging. The Turkish text normalization utilities were validated with extensive test cases covering Unicode composition, dotted/dotless character handling, and accent stripping. Translation pipeline error handling was enhanced beyond initial suggestions to include detailed logging and graceful degradation. API response formats were adjusted to match frontend/mobile team requirements after initial implementation.

---

### 7. Individual Testing Efforts

- **Language Detection Middleware** — Comprehensive unit tests for the `detectLanguage` middleware covering query parameter priority, Accept-Language header parsing, invalid language code handling, missing language source defaults, and edge cases. Tests verify correct locale resolution for `?lang=tr`, `?lang=en`, `Accept-Language: tr`, `Accept-Language: en`, and combinations thereof. (PR [#476](https://github.com/bounswe/bounswe2026group10/pull/476))

- **Multi-Language API Endpoints** — Integration tests for all language-aware endpoints verifying Turkish and English responses, fallback behavior when translations are missing, validation errors for unsupported language codes, and correct header/query parameter resolution. Tested ingredients, dietary tags, dish genres, and dish varieties endpoints with `?lang=` parameter. (PR [#456](https://github.com/bounswe/bounswe2026group10/pull/456))

- **Translation Pipeline Triggers** — Integration tests verifying automatic translation triggers on recipe POST and PATCH operations. Tests confirm `translateRecipe()` is called fire-and-forget style, translations are stored correctly in `recipe_translations` table, and translation failures don't block recipe save operations. (PR [#476](https://github.com/bounswe/bounswe2026group10/pull/476))

- **Origin Filter Cascade Logic** — Tests for recipe-level origin filtering with cascade to varieties and genres. Covers deduplication of varieties when multiple recipes share the same variety, deduplication of genres when multiple varieties share the same genre, correct handling of `dish_variety: null` and `dish_genre: null`, and empty arrays when no recipes match the origin filter. (PR [#457](https://github.com/bounswe/bounswe2026group10/pull/457))

- **Language Field Validation** — Tests for Zod schema validation requiring at least one language field (`name_en` or `name_tr`) on entity creation. Covers validation errors when both fields are missing, successful creation with only English, successful creation with only Turkish, and successful creation with both languages. (PR [#456](https://github.com/bounswe/bounswe2026group10/pull/456))

---

### 8. Additional Information

The translation and internationalization system represents the most significant and complex contribution to the final milestone. This system enables the platform to serve a truly bilingual audience (English/Turkish) with automatic translation of all recipe content, language-aware API responses, and graceful fallback mechanisms. The implementation required careful coordination across database schema design, middleware development, external API integration (DeepL), and extensive testing to ensure reliability.

Worked closely with frontend and mobile teams to establish language detection conventions and response format expectations. The `Accept-Language` header approach ensures seamless integration with browser language preferences while the `?lang=` query parameter provides explicit override capability for testing and user preference scenarios.

The origin filter cascade refactoring (PR [#457](https://github.com/bounswe/bounswe2026group10/pull/457)) demonstrates understanding of query optimization and data aggregation patterns. The solution avoids N+1 query problems by applying filters at the recipe level and deriving variety/genre lists from the filtered set rather than filtering at each level independently.

Participated in code reviews for other backend PRs including user favorites (#443), allergen system (#473), and Swagger documentation (#487). Provided feedback on API design consistency, error handling patterns, and test coverage.

---

## Hikmet Can Köseoğlu (Mobile)

### 1. Responsibilities

- **Mobile developer**  owning feature delivery across the recipe-creation wizard, recipe detail, search/filter, and library surfaces.
- **Mobile–backend integration** — translating new backend endpoints into typed `fetchApi` clients, wiring them through screens/contexts, and swapping mock clients for live endpoints as the API ships.
- **Feature ownership for Cultural Tagging** — driving the feature across the team from spec and design docs through mobile UI and the eventual backend swap.
- **Mobile testing** — writing and maintaining unit tests under for new screens, API clients, mappers, and context providers.
- **Mobile bug triage and fixes** — reproducing UI/UX issues on device/simulator and shipping targeted fixes.
- **Light project management** — opening milestones, keeping the requirements page in sync with shipped features, and seeding lab artifacts (e.g. example acceptance tests) for the team.

### 2. Main Contributions

- **Cultural Tagging feature owner (end-to-end on mobile).** Drove the feature from concept to ship: opened the umbrella task ([#373](https://github.com/bounswe/bounswe2026group10/issues/373)), updated requirements ([#377](https://github.com/bounswe/bounswe2026group10/issues/377)), authored the spec, Scenario 4, and design notes ([#466](https://github.com/bounswe/bounswe2026group10/pull/466)), built the mobile picker / filter / detail chips against a swappable mock client ([#489](https://github.com/bounswe/bounswe2026group10/pull/489)), and swapped to the real backend endpoints once available ([#527](https://github.com/bounswe/bounswe2026group10/pull/527)).
- **Recipe favorites on mobile ([#525](https://github.com/bounswe/bounswe2026group10/pull/525)).** Heart toggle on recipe detail with optimistic UI + revert-on-error, plus a fourth Favorites tab in Library backed by `/users/me/favorites`.
- **Comments section on recipe detail ([#490](https://github.com/bounswe/bounswe2026group10/pull/490)).** Read/post/edit/delete inline, with logged-out sign-in prompt and a `RATING_REQUIRED` flow that routes users to `RatingPrompt` before posting.
- **Allergen detection step in the recipe-creation wizard ([#541](https://github.com/bounswe/bounswe2026group10/pull/541)).** New step calling `POST /allergens/detect`, full allergen list from `GET /allergens`, and fixed a pre-existing bug where allergens were being sent as `tagIds` instead of `allergenIds` (so creator-tagged allergens never rendered).
- **Mobile bug fixes.** Video guide now seeks `expo-video` to each step's `videoTimestamp` on Next/Previous ([#582](https://github.com/bounswe/bounswe2026group10/pull/582)); recipe-detail header re-laid-out so long titles no longer overlap the favorite/share icons ([#545](https://github.com/bounswe/bounswe2026group10/pull/545)).
- **Project management & process.** Opened the Final Milestone on GitHub for issue assignment ([#374](https://github.com/bounswe/bounswe2026group10/issues/374)) and created the example acceptance tests in the lab ([#434](https://github.com/bounswe/bounswe2026group10/issues/434)).

### 3. Significant Issues (Top 3 per category)

### Code-Related
- **[#488](https://github.com/bounswe/bounswe2026group10/issues/488)** — Implement cultural tagging on mobile: region-scoped chip picker on Create Basic Info, chips in Review and Recipe Detail, and a Cultural Tags section in the Search filter sheet (shipped against a swappable mock client until the backend was ready).
- **[#526](https://github.com/bounswe/bounswe2026group10/issues/526)** — Replace cultural-tag mocks with real API integration: switch `getCulturalTags()` to `GET /cultural-tags`, read `culturalTags` directly from the recipe payload, and remove the mock taxonomy and deterministic fallback.
- **[#540](https://github.com/bounswe/bounswe2026group10/issues/540)** — Allergen detection step in the recipe-creation wizard: new screen calling `POST /allergens/detect`, manual selection from `GET /allergens`, and a fix to send allergens via `allergenIds` instead of `tagIds` so creator-tagged allergens actually render.

### Non-Code-Related
- **[#373](https://github.com/bounswe/bounswe2026group10/issues/373)** — Umbrella feature ticket for Cultural Tagging on recipe stories: defined scope across backend/frontend/mobile/docs and coordinated delivery from spec to ship.
- **[#377](https://github.com/bounswe/bounswe2026group10/issues/377)** — Update the project requirements page to reflect the addition and viewing of cultural/story tags.
- **[#434](https://github.com/bounswe/bounswe2026group10/issues/434)** — Open the lab's example acceptance tests in the repository so the team has a reference for the acceptance-testing format.

### 4. Pull Requests

| PR | Title | Type | Closes |
|----|-------|------|--------|
| [#582](https://github.com/bounswe/bounswe2026group10/pull/582) | Video guide seeks the `expo-video` player to each step's `videoTimestamp` on Next/Previous (and resumes playback); no-op when a step has no timestamp. | Fix | [#579](https://github.com/bounswe/bounswe2026group10/issues/579) |
| [#545](https://github.com/bounswe/bounswe2026group10/pull/545) | Restructures the recipe-detail header into a real flex row with `flex: 1` + `numberOfLines={3}` on the title so long titles no longer overlap the favorite/share icons. | Fix | [#544](https://github.com/bounswe/bounswe2026group10/issues/544) |
| [#541](https://github.com/bounswe/bounswe2026group10/pull/541) | New "Allergens" step in the recipe-creation wizard: calls `POST /allergens/detect`, lists `GET /allergens` for manual additions, and fixes the bug where allergens were sent in `tagIds` (so creator-tagged allergens never appeared on detail). | Feature | [#540](https://github.com/bounswe/bounswe2026group10/issues/540) |
| [#527](https://github.com/bounswe/bounswe2026group10/pull/527) | Swaps cultural-tag mocks for real endpoints: `getCulturalTags()` hits `GET /cultural-tags`, recipe-detail reads `culturalTags` from the live payload, mock taxonomy removed. | Feature | [#526](https://github.com/bounswe/bounswe2026group10/issues/526) |
| [#525](https://github.com/bounswe/bounswe2026group10/pull/525) | Recipe favorites: heart toggle on detail with optimistic UI and revert-on-error, plus a fourth Favorites tab in Library backed by `GET /users/me/favorites`. | Feature | [#418](https://github.com/bounswe/bounswe2026group10/issues/418) |
| [#490](https://github.com/bounswe/bounswe2026group10/pull/490) | Comments section on recipe detail: read/post/edit/delete inline; logged-out users see a sign-in prompt; `RATING_REQUIRED` errors route users to rate first. | Feature | [#421](https://github.com/bounswe/bounswe2026group10/issues/421) |
| [#489](https://github.com/bounswe/bounswe2026group10/pull/489) | Cultural-tagging UI across Create Basic Info, Create Review, Recipe Detail, and the Search filter sheet — region-scoped chips and an active-filter chip strip, shipped against a swappable mock client. | Feature | [#488](https://github.com/bounswe/bounswe2026group10/issues/488) |
| [#466](https://github.com/bounswe/bounswe2026group10/pull/466) | Cultural-tagging feature spec, Scenario 4 (mirrored on the wiki), and additive mobile design notes on screens 05/09/12/15. | Documentation | Toward [#373](https://github.com/bounswe/bounswe2026group10/issues/373) |

### 5. Conflict Resolution

The cultural-tagging UI branch ([#489](https://github.com/bounswe/bounswe2026group10/pull/489)) conflicted with main after the comments PR ([#490](https://github.com/bounswe/bounswe2026group10/pull/490)) landed and modified shared files in the recipe detail screen. Resolution required rebasing the cultural-tag branch on the updated main and re-testing the tag chips on the detail page. The allergen wizard step ([#541](https://github.com/bounswe/bounswe2026group10/pull/541)) required a rebase after the draft persistence PR restructured `CreateStack.tsx` mid-development; the wizard step numbering was re-applied on top of the updated stack. All other PRs were narrowly scoped and merged without conflict.

---

### 6. AI Transparency & Documentation

### Tool summary

**Claude Code (Anthropic) — Primary AI Assistant**

Used throughout the milestone for React Native screen scaffolding, API client typing, Jest test generation, and mobile UI/UX debugging. Key usage areas specific to final milestone work:

**Cultural Tagging Spec & Docs ([#373](https://github.com/bounswe/bounswe2026group10/issues/373), PR [#466](https://github.com/bounswe/bounswe2026group10/pull/466)):** Used Claude Code to draft the initial structure of `docs/features/cultural-tagging.md` (curated taxonomy, region-scoping rules, recipe→variety→genre cascade) and the Scenario 4 narrative. I rewrote the taxonomy section to reflect the 10 fixture tags we actually wanted (`wedding`, `iftar`, `sıra-gecesi`, `mochitsuki`, etc.) and tightened the cascade rule after discussing scoping trade-offs with the team. The additive design notes on screens 05/09/12/15 were hand-edited to ensure no existing instructions were changed.

**Cultural Tagging Mobile UI ([#488](https://github.com/bounswe/bounswe2026group10/issues/488), PR [#489](https://github.com/bounswe/bounswe2026group10/pull/489)):** Generated the initial chip-selector component and the swappable mock API client (`mobile/src/api/cultural-tags.ts`) that mirrors the planned backend shape. Claude Code suggested the region-scoping `useEffect` that refetches on country change. I expanded the implementation to prune already-selected tags that fall out of region after a country switch, threaded `culturalTagIds` through `buildRecipePayload` and the discovery query string, and wired EN/TR labels through i18next. The filter-sheet integration and the active-filter chip strip on Search were refined after testing on device.

**Cultural Tag API Integration ([#526](https://github.com/bounswe/bounswe2026group10/issues/526), PR [#527](https://github.com/bounswe/bounswe2026group10/pull/527)):** Asked Claude Code to swap the mock client for `fetchApi` calls against `GET /cultural-tags` and to remove the `getMockCulturalTagsForRecipe` deterministic fallback in the recipe mapper. I reviewed the diff to make sure the `country` query param was forwarded correctly, that no transitional mock symbols leaked into production code, and that the test suite was re-pointed at `fetchApi` mocks instead of the mock module.

**Recipe Favorites ([#418](https://github.com/bounswe/bounswe2026group10/issues/418), PR [#525](https://github.com/bounswe/bounswe2026group10/pull/525)):** Generated the heart-toggle component with the optimistic-update + revert-on-error pattern and the `POST/DELETE /users/me/favorites/:recipeId` client. Claude Code suggested using screen focus to refresh the Favorites tab. I expanded this with offline-airplane-mode handling, added the `isFavorited` field plumbing through the recipe mapper, and verified user-scoping by manually logging in as a second user.

**Comments Section ([#421](https://github.com/bounswe/bounswe2026group10/issues/421), PR [#490](https://github.com/bounswe/bounswe2026group10/pull/490)):** Generated the inline composer with read/post/edit/delete flows and the logged-out sign-in prompt. Claude Code suggested the initial structure for the `RATING_REQUIRED` error path. I redesigned that flow so the popup directs the user to `RatingPrompt` directly above (rather than navigating away), ensured the composer hides on the creator's own recipe, and matched the visual style with the web equivalent.

**Allergen Detection Step ([#540](https://github.com/bounswe/bounswe2026group10/issues/540), PR [#541](https://github.com/bounswe/bounswe2026group10/pull/541)):** Used Claude Code to scaffold the new `CreateAllergens` wizard screen, the `POST /allergens/detect` and `GET /allergens` clients, and the badge re-numbering across the wizard stack. I caught and fixed a pre-existing bug — allergens were being sent in `tagIds`, which the backend interpreted as dietary-tag IDs — and updated the recipe mapper to read the top-level `allergens` array on `GET /recipes/:id` so creator-tagged allergens finally rendered on detail.

**Mobile Bug Fixes ([#544](https://github.com/bounswe/bounswe2026group10/issues/544)/PR [#545](https://github.com/bounswe/bounswe2026group10/pull/545), [#579](https://github.com/bounswe/bounswe2026group10/issues/579)/PR [#582](https://github.com/bounswe/bounswe2026group10/pull/582)):** Claude Code helped trace the recipe-header overlap bug to the `position: 'absolute'` actions view and proposed the flex-row + `numberOfLines={3}` restructure. For the video-guide seek bug, it suggested the `useEffect` that reacts to `videoTimestamp` changes and calls `player.currentTime = …; player.play()`. I added the no-op branch for steps without a timestamp (so the player doesn't surprise-jump) and authored the three-branch unit test.

**Test Suite Generation:** Used Claude Code to generate initial Jest + jest-expo test structures: `VideoPlayer.test.tsx` (seek-on-mount, no-op, re-seek), `CommentsSection.test.tsx` + `api.comments.test.ts` (17 tests for the composer and error flows), `RecipeHeader.test.tsx` + `api.favorites.test.ts` + `recipeMapper.favorite.test.ts` (18 tests for the favorites stack), and the cultural-tagging suite spanning `FilterModal`, `RecipeFormContext`, `api.cultural-tags`, `api.search`, `buildRecipePayload`, and `recipeMapper.cultural` (24 tests). I expanded these with edge cases such as region-pruning after country switch, `RATING_REQUIRED` error rendering, optimistic-revert under network failure, and the `allergenIds`-vs-`tagIds` regression assertion.

### Prompts:
[Prompt log (Github Wiki)](https://github.com/bounswe/bounswe2026group10/wiki/Prompts-for-Hikmet-Can-K%C3%B6seo%C4%9Flu)

### 7. Individual Testing Efforts

1. **`VideoPlayer.test.tsx`** (commit `f6105ac`, PR [#582](https://github.com/bounswe/bounswe2026group10/pull/582)) — 3 unit tests covering the `expo-video` seek behavior: seek-on-mount when a `videoTimestamp` is provided, no-op when it is undefined, and re-seek when the prop changes between steps.
2. **`CommentsSection.test.tsx` + `api.comments.test.ts`** (commit `30642af`, PR [#490](https://github.com/bounswe/bounswe2026group10/pull/490)) — 17 tests covering the comments composer, read/post/edit/delete flows, the logged-out sign-in prompt, and the `RATING_REQUIRED` redirect to `RatingPrompt`.
3. **`RecipeHeader.test.tsx`, `api.favorites.test.ts`, `recipeMapper.favorite.test.ts`** (commit `499f986`, PR [#525](https://github.com/bounswe/bounswe2026group10/pull/525)) — 18 tests covering the heart-toggle optimistic UI with revert-on-error, the `POST/DELETE /users/me/favorites/:recipeId` client, and the mapper's `isFavorited` plumbing.
4. **Cultural-tagging suite — `FilterModal`, `RecipeFormContext`, `api.cultural-tags`, `api.search`, `buildRecipePayload`, `recipeMapper.cultural`** (commit `5d21855`, PR [#489](https://github.com/bounswe/bounswe2026group10/pull/489)) — 24 new tests covering region-scoped picker behavior, the swappable mock API client, payload forwarding of `culturalTagIds`, query-string forwarding in discovery, and the recipe-detail mapper fallback.
5. **Cultural-tag API-integration tests** — updates to `api.cultural-tags.test.ts` and `recipeMapper.cultural.test.ts` (commit `dc14f74`, PR [#527](https://github.com/bounswe/bounswe2026group10/pull/527)) — re-pointed the suite from the mock client to `fetchApi`-mocked real endpoints once the backend shipped.
6. **`api.allergens.test.ts` + `buildRecipePayload.test.ts`** (commit `eccfae3`, PR [#541](https://github.com/bounswe/bounswe2026group10/pull/541)) — covers `POST /allergens/detect` and `GET /allergens`, and asserts that allergens are sent in `allergenIds` (not `tagIds`), the regression that motivated the fix.

### 8. Additional Information
Took a major initiative on the cultural heritage part of the project, designing the conceptual and technical infrastructure. The scenario that reflect heritage part of the project as well as the design choices that support this feature were planned and implemented (mobile) mostly by me.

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

### 5. Conflict Resolution

Two PRs required conflict resolution during the final milestone. PR [#465](https://github.com/bounswe/bounswe2026group10/pull/465) (discovery cascade filter) conflicted with main on the shared discovery route file after another frontend PR landed mid-development; resolved by rebasing and re-verifying that the paginated-vs-full-dataset fix still applied correctly after the rebase. PR [#589](https://github.com/bounswe/bounswe2026group10/pull/589) (UI polish follow-up) conflicted on shared locale files (`common.json` for EN and TR) after the i18n pipeline PR merged; resolved by manually merging the new translation keys from both branches. All other PRs were narrowly scoped and merged without conflict.

---

### 6. AI Transparency & Documentation

1. **Tool summary:**
   1. **Claude Code (Anthropic):** Primary AI assistant used throughout the milestone for code generation, debugging, and component design. Designed the `CulturalTagService` structure and picker component (PR [#551](https://github.com/bounswe/bounswe2026group10/pull/551)); reasoned through the cascade filter algorithm and paginated-vs-full-dataset bug fix (PR [#465](https://github.com/bounswe/bounswe2026group10/pull/465)); generated Vitest/RTL test stubs for the comment list and UI polish components (PRs [#452](https://github.com/bounswe/bounswe2026group10/pull/452), [#588](https://github.com/bounswe/bounswe2026group10/pull/588)); identified the root cause of badge overflow and resolved missing i18n key paths (PRs [#576](https://github.com/bounswe/bounswe2026group10/pull/576), [#589](https://github.com/bounswe/bounswe2026group10/pull/589)).
2. **Prompts:** [Prompts for Yunus Yücesoy](https://github.com/bounswe/bounswe2026group10/wiki/Prompts-for-Yunus-Yücesoy)

---

### 7. Individual Testing Efforts

1. **Favorites heart button and profile list, `868324b`, `dc0248b`:** Verified add/remove via the heart button and confirmed the favorites list on the profile updates without a page reload. (PR [#451](https://github.com/bounswe/bounswe2026group10/pull/451))
2. **Comments one-comment-per-user guard and tag chips, `1a7fbc6`, `c9a0232`:** Tested the client-side single-comment enforcement, dietary and allergen chip rendering, and comment list display. (PR [#452](https://github.com/bounswe/bounswe2026group10/pull/452))
3. **Comments inline edit mode and score display, `f897275`:** Tested edit save/cancel flow and score rendering across multiple comment authors. (PR [#461](https://github.com/bounswe/bounswe2026group10/pull/461))
4. **Discovery cascade filter and full-dataset fix, `0eb65e3`, `223cac9`:** Verified cascade narrows correctly on genre select, variety select, and filter clear; confirmed fix for full-dataset cascade vs. paginated slice. (PR [#465](https://github.com/bounswe/bounswe2026group10/pull/465))
5. **Cultural tag picker, chips, and discovery filter, `c49af2b`, `19b711c`, `4021f15`, `4343cb7`:** Tested multi-select picker, chip display on recipe detail, review step rendering, and `culturalTagIds` passthrough to the API. (PR [#551](https://github.com/bounswe/bounswe2026group10/pull/551))
6. **UI polish batch — Vitest/RTL unit tests, `74c1bd1`:** Wrote automated tests covering badge overflow, review step layout, and i18n key resolution for the polished components. (PR [#588](https://github.com/bounswe/bounswe2026group10/pull/588))

---

### 8. Additional Information

Acted as the primary maintainer for the `main` branch during the final milestone, reviewing and merging frontend PRs from other contributors (Berkay Acer's features: #559 converted-units review, #560 available-ingredients filter, #561 profile edit; mobile PRs: #554, #555, #556, #584).

---

## 6. Final Software Release & Setup

- **Release Tag:** `final-milestone`
- **Live Deployment:** [URL](https://rootsrecipes.social)
- **README Instructions:** [Link to README.md](https://github.com/bounswe/bounswe2026group10/blob/main/README.md)
- **Docker Setup:** [Link to docker-compose.yml](https://github.com/bounswe/bounswe2026group10/blob/main/docker-compose.yml)
- **Mobile APK:** [Link to release asset](https://github.com/bounswe/bounswe2026group10/releases/tag/final-milestone)
