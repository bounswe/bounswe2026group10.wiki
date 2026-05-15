# Prompt Log — Ökkeş Berkay Acer
**Project:** Roots & Recipes (bounswe2026group10 — CMPE354)
**Tool:** Claude Code (Anthropic)
**Scope:** Final Milestone

---

## Issue #414 — Voice input for recipe creation
**PR:** [#528](https://github.com/bounswe/bounswe2026group10/pull/528) | **Date:** May 10, 2026

### Session Log

**[Prompt 1]**
> The backend now exposes `POST /parse/recipe-audio` (multipart, expects an `audio` file and a `language` field — `en`/`tr`/`auto`). I want to add a voice-input step to the existing recipe creation wizard at `frontend/src/pages/CreateRecipe/`. The flow: a "Record" button that captures audio via `MediaRecorder`, a "Stop & Parse" action that uploads the blob to the endpoint, and on success the parsed `{ title, ingredients[], steps[], tools[] }` should pre-fill the wizard form so the user can still edit before publishing. Scaffold a `VoiceInput.tsx` component and a `parse-service.ts` method `parseRecipeAudio(blob, lang)` that returns the parsed recipe.

**[Follow-up Prompt 2]**
> The `MediaRecorder` API behaves differently on Safari — it doesn't accept `'audio/webm'` and falls back to `'audio/mp4'`. Right now my recorder is hardcoded to `'audio/webm'` and Safari silently produces an empty blob. How do I detect which MIME types the current browser actually supports (using `MediaRecorder.isTypeSupported`) and pick the first compatible one from a priority list? Also, what should I send to the backend if the recorder produces `audio/mp4` — does our `/parse/recipe-audio` accept it?

**[Follow-up Prompt 3]**
> On mobile Safari, `getUserMedia({ audio: true })` requires HTTPS and even then sometimes fails with `NotAllowedError`. I want a graceful fallback: if mic capture fails or permissions are denied, show a file picker (`<input type="file" accept="audio/*,video/*">`) so the user can upload a pre-recorded clip instead. Wire both paths through the same `parseRecipeAudio` call.

**[Follow-up Prompt 4]**
> If the user uploads a video file (`audio/*,video/*` picker), the backend transcribes the audio track and ignores the video. But it would be nice to also attach the video to the recipe as media. After a successful parse where the input was a video, also POST the file to `/media` and add the returned media URL to the recipe payload. The wizard already has a media-attach helper — use it.

**[Follow-up Prompt 5]**
> Map the parsed response into the wizard's existing form state. The wizard's `formState.draft` already has `title`, `ingredients`, `steps`, `tools` shapes; just need a `applyParsedRecipe(parsed)` helper that overwrites these fields without touching `country`, `culturalTagIds`, `allergenIds`, etc. The user should still be able to edit every field after parsing.

---

## Issue #423 — Display video step annotations on recipe detail
**PR:** [#528](https://github.com/bounswe/bounswe2026group10/pull/528) | **Date:** May 10, 2026

### Session Log

**[Prompt 1]**
> The backend now returns `stepAnnotations: [{ stepIndex, timestampSeconds }]` on `GET /recipes/:id`. On the recipe detail page I want to (1) render numbered markers on the video seek bar at each `timestampSeconds`, (2) highlight the active step as the video plays past each marker, and (3) make each step item in the steps list clickable to seek the video to that point. The video player is a plain HTML5 `<video>` ref'd from the page component.

**[Follow-up Prompt 2]**
> The seek-bar markers need to be positioned as a percentage of the video duration. I can listen to `loadedmetadata` to read `video.duration`. Render each marker as an absolutely-positioned dot at `left: (timestampSeconds / duration) * 100%`. What's the cleanest way to handle the race where annotations render before metadata loads — should I defer the marker render or stash a "pending" flag?

**[Follow-up Prompt 3]**
> For the active-step highlight, I'll listen to `timeupdate` and find the latest annotation whose `timestampSeconds <= currentTime`. The matching `stepIndex` becomes the active step. Implement a `useActiveStep(annotations, videoRef)` hook that returns the active step index, debounced so it doesn't fire on every frame.

**[Follow-up Prompt 4]**
> Graceful fallback: if `stepAnnotations` is missing, empty, or the recipe has no video, the steps list should render normally (no markers, no click-to-seek) and the player behaves as a standard video. Make sure these branches don't throw.

---

## Issue #428 — Drafts: save, list, publish, delete
**PR:** [#528](https://github.com/bounswe/bounswe2026group10/pull/528) | **Date:** May 10, 2026

### Session Log

**[Prompt 1]**
> Backend endpoints: `POST /recipes` with `isPublished: false` saves a draft, `GET /users/me/drafts` lists my drafts, `POST /recipes/:id/publish` publishes, `DELETE /recipes/:id` deletes. I want to add a "Save as Draft" CTA to the existing creation wizard and a Drafts section to the profile page. The wizard currently submits via `recipeService.create(payload)`. Extend `recipeService` with `listDrafts()`, `publishDraft(id)`, and make the existing `create()` accept an `isPublished` flag.

**[Follow-up Prompt 2]**
> The profile page currently has a "Recipes" tab. Add a "Drafts" tab next to it. The drafts list should render `DraftCard` items with the title, last-updated date, and three actions: Edit (navigates to `/edit-recipe/:id`), Publish (calls `publishDraft`), Delete (calls `delete` with a confirm dialog). After publish or delete, refresh the list.

**[Follow-up Prompt 3]**
> Make sure drafts and published recipes never bleed into each other. Currently the profile fetches recipes via `getMyRecipes()` which returns both. Either split it into two endpoints (`getMyRecipes` for published, `listDrafts` for drafts) or filter client-side. I'd prefer two separate slice fields so the UI never has to filter on read.

**[Follow-up Prompt 4]**
> Confirm dialogs for Delete and Publish. The app doesn't have a reusable dialog component yet — use the native `window.confirm` for now and TODO a proper modal later. EN/TR strings for the confirm text via `useTranslation('common')`.

---

## Issues #191, #396 — Allergen & dietary tag selection in creation + mobile-web filter fix
**PR:** [#528](https://github.com/bounswe/bounswe2026group10/pull/528) | **Date:** May 10, 2026

### Session Log

**[Prompt 1]**
> The backend has dedicated `GET /allergens` and `POST /allergens/detect` endpoints (replacing the old "allergen dietary_tags" category). I need to (1) create `allergen-service.ts` with `listAllergens()` and `detectAllergens(ingredientIds)`, (2) add a manual allergen multi-select to the recipe creation wizard, and (3) call `detectAllergens` debounced as the user adds ingredients so we can auto-suggest allergens to add to the manual selection.

**[Follow-up Prompt 2]**
> The auto-detect call is firing on every keystroke. Debounce it 400 ms after the ingredients array stabilises, and skip if the array is empty. Also merge the detected allergens into the existing manual selection without duplicates — manual selections take precedence (user can deselect an auto-detected one and it shouldn't come back on the next detect call). What's the cleanest way to track "user-deselected" so re-detection doesn't re-add them?

**[Follow-up Prompt 3]**
> Submit payload: the wizard currently doesn't send `allergenIds` or `tagIds`. Add both to the `RecipeCreatePayload` type and the `recipeService.create/update` calls, pulling from the wizard's local state. The backend will normalise these into the `allergens` and `dietary_tags` response fields.

**[Follow-up Prompt 4]**
> The Discovery page's allergen filter is broken on mobile web — the touch events on the chips don't toggle selection. The filter is in `DiscoveryPage.tsx > AllergenFilter.tsx`. It's still using the old `dietary_tags` allergen-category endpoint. Refactor it to use `GET /allergens` for the option list and `excludeAllergens=<id,id>` as the query param to `GET /discovery/recipes`. Also fix the touch handling — probably swap `onClick` for something that doesn't get eaten by parent scroll containers.

---

## Issue #410 — Language switcher + translated content (cross-cutting i18n)
**PR:** [#528](https://github.com/bounswe/bounswe2026group10/pull/528) | **Date:** May 10, 2026

### Session Log

**[Prompt 1]**
> Backend now supports `?lang=en|tr` on every read and returns translated title/story/step/name fields. I want every outgoing HTTP request from the web to carry the current locale automatically — without touching each service module. The Axios instance is in `frontend/src/lib/http-client.ts` and `i18n.language` (BCP 47 tag) is the source of truth. Add a request interceptor that sets `params.lang = i18n.language` on every GET. Persist the choice in `localStorage` so it survives reloads.

**[Follow-up Prompt 2]**
> The header has an EN/TR toggle that calls `i18n.changeLanguage`. When the language flips, the user is left looking at cached titles in the previous locale until something forces a refetch. What's the simplest invalidation strategy that doesn't require rewriting every slice — a full `window.location.reload()` after the change? Or should I reset the relevant slices (recipes, genres, varieties, ingredients, allergens) and let them re-fetch?

**[Follow-up Prompt 3]**
> In service normalisers, the API returns both `name_en` and `name_tr` for reference data (genres, varieties, ingredients, tools, allergens, cultural tags). Components shouldn't have to know the user's locale. Add a normaliser helper `resolveLocalizedName(entity, lang)` that returns `entity.name_<lang> ?? entity.name_en ?? entity.name` and apply it in each service module before returning the shape to components.

**[Follow-up Prompt 4]**
> Audit `locales/en/common.json` vs `locales/tr/common.json` for missing keys. Some keys exist only in EN. Output a diff list of keys in EN that aren't in TR (and vice versa) so I can fill them in. There shouldn't be any orphans before this PR merges.

**[Follow-up Prompt 5]**
> Write Vitest tests for (a) the `?lang=` interceptor — assert that an outgoing GET carries the current language as a query param, and (b) the language-switcher reload behaviour. Use MSW handlers with full URLs (the test env doesn't run Vite, so relative `/api/...` won't be intercepted). Pin `VITE_API_BASE_URL` in the test env so the MSW handlers know what host to match.

---

## Issues #422-followup, Faz 22 + Faz 25 — Per-step video timestamps & "Cook along" guide modal
**PR:** [#557](https://github.com/bounswe/bounswe2026group10/pull/557) | **Date:** May 12, 2026

### Session Log

**[Prompt 1]**
> Each recipe step can now carry a `videoTimestamp` (seconds offset into the recipe video). I need to add a per-step MM:SS input in the create-recipe wizard and the edit-recipe wizard. Parsing: accept `0:05`, `12:34`, `90` (treated as 1:30), and reject obviously invalid input like `99:99` (>= 60 seconds in the SS part). Plumb `videoTimestamp` through the `RecipeCreatePayload` / `RecipeUpdatePayload` types so the backend receives it.

**[Follow-up Prompt 2]**
> On the recipe detail page, expose each step's `videoTimestamp` in the step list as a small "▶ 1:30" chip next to the step number. Clicking the chip seeks the recipe video to that time. The video player ref needs to be hoisted to the page component so both the step list and the existing seek-bar markers (from Faz 12) can share it.

**[Follow-up Prompt 3]**
> Now the marquee feature — a "Cook along" mode. Add a `VideoGuideMode.tsx` fullscreen overlay that renders when the user clicks a "Watch video" CTA. It shows: (1) the video player centered, (2) the current step card below it with the step text, (3) a horizontal progress bar showing position among all steps, (4) prev/next step buttons. The active step auto-advances as the video crosses each `videoTimestamp`. Prev/next buttons seek the video to that step's timestamp.

**[Follow-up Prompt 4]**
> Auto-advance logic: same `useActiveStep` hook from Faz 12 — find the latest step whose `videoTimestamp <= currentTime`. The current step index drives the card and the progress bar. Make sure scrubbing back in the video also moves the active step backwards (test by jumping to the start of the video).

**[Follow-up Prompt 5]**
> Keyboard support inside the modal: `Escape` closes, `ArrowLeft` previous step, `ArrowRight` next step, `Space` play/pause. Add the EN/TR i18n strings for the CTA button, modal title, "Step X of N" caption, and the close-button aria-label.

---

## Issue #188 — Show standardized units in recipe creation review step
**PR:** [#559](https://github.com/bounswe/bounswe2026group10/pull/559) | **Date:** May 12, 2026

### Session Log

**[Prompt 1]**
> `parseService.standardizeUnits(ingredients, steps, region?)` already exists but isn't used. I want to trigger it on entry to the review step (step 5) of the creation wizard. It returns a normalised version of every ingredient and step text. Show only the items that **changed**: each modified ingredient row as `originalQuantity originalUnit name → standardQuantity standardUnit name`, and each modified step description as a before/after pair. Original is strike-through, standard is highlighted.

**[Follow-up Prompt 2]**
> Trigger pattern: a `useEffect` keyed on `step === 5`, with a cancellation flag so a late response from a previous trigger doesn't overwrite the current one. Filter out ingredient rows with `quantity <= 0` before sending the payload. If `draft.country` is set, pass it as `region` so the standardisation can use local conventions.

**[Follow-up Prompt 3]**
> The standardisation call must **never block publish**. Three states: loading (spinner + message), error (inline note, but the publish button stays enabled), and result (the change list). If nothing changed, render "All units and step descriptions look standard." If `payloadIngredients.length === 0`, skip the call entirely and render nothing.

**[Follow-up Prompt 4]**
> Style the change rows using CSS design tokens (`var(--color-main)`, `var(--text-secondary)`, etc.) — no hardcoded colors. The block lives below the existing review card and above the "Publication note" section. EN/TR i18n keys under `create.review.standardize*`.

---

## Issue #173 — Available ingredients filter ("Cook with what I have")
**PR:** [#560](https://github.com/bounswe/bounswe2026group10/pull/560) | **Date:** May 12, 2026

### Session Log

**[Prompt 1]**
> The backend has `GET /discovery/recipes/by-ingredients?ingredientIds=1,2,3` that returns recipes whose `recipe.ingredients ⊆ user.selection` — classic pantry-finder semantics. I want to add a "Cook with what I have" filter to the Discovery page filter panel. The user picks ingredients via a debounced autocomplete (calling `/ingredients?search=`), each selection appears as a removable chip, and the discovery list switches to using the new endpoint when at least one ingredient is selected.

**[Follow-up Prompt 2]**
> The autocomplete dropdown should close when the user clicks outside it. Add a click-outside listener using a `ref` on the dropdown container. Debounce the search input by 300 ms. Cap the rendered options at 20 to avoid huge dropdowns.

**[Follow-up Prompt 3]**
> Conditional fetch in `DiscoveryPage.tsx`: if `availableIngredients.length > 0`, call `discoveryService.getByIngredients(ids, page, limit)`; otherwise call the existing `getRecipeResults` with the regular filter set. The `useByIngredientsEndpoint` flag should be part of the effect's dep array so switching modes triggers a fresh fetch.

**[Follow-up Prompt 4]**
> The by-ingredients endpoint doesn't return cascade arrays (varieties/genres), so the cascade filter behaviour needs to be disabled while it's active. Keep the cascade UI but don't try to compute the available genres/varieties from an empty response.

**[Follow-up Prompt 5]**
> Hook this filter into the existing `activeFilterCount` and `handleClearFilters` paths so the "Clear all filters" button also clears the ingredient chips. Place the new filter group at the **top** of the filter panel (it's the most restrictive). UX hint text: "Only show recipes you can make with these ingredients." EN/TR.

---

## Issue #558 — Profile edit form
**PR:** [#561](https://github.com/bounswe/bounswe2026group10/pull/561) | **Date:** May 12, 2026

### Session Log

**[Prompt 1]**
> Backend `PATCH /auth/profile` accepts partial updates of `username`, `bio`, `avatar_url`, `region`, `preferred_language` (snake_case on the wire). I want to add an inline "Edit profile" form on the profile page (not a modal). Username has a regex + length constraint, bio has a character counter (500 max), and avatar is uploaded via the existing `mediaService.uploadFile` and the resulting URL is stored on the profile.

**[Follow-up Prompt 2]**
> Camel↔snake conversion in `profile-service.ts`: outgoing payload converts `avatarUrl → avatar_url`, `preferredLanguage → preferred_language`. Incoming response normalises back to camelCase. Export `ProfileUpdatePayload` and `UpdatedProfile` types. Use a generic `ApiEnvelope<T>` for the response shape.

**[Follow-up Prompt 3]**
> Add `updateProfileAsync` thunk to the existing profile slice. The slice already has `username` and `role`; add `bio`, `avatarUrl`, `region`, `preferredLanguage` as `string | null` (default null). On fulfilled, merge the response into the slice. On rejected with status 409 (username taken), pass `{ code: 'CONFLICT', message }` via `rejectWithValue` so the form can show a field-level error.

**[Follow-up Prompt 4]**
> Form-level behaviour: a `buildPayload()` helper that returns only the **changed** fields by diffing against the slice's current state — if nothing changed, the form closes (no API call). Username regex `^[a-zA-Z0-9_]+$`, 3–30 chars, validated client-side. `Escape` key closes the form.

**[Follow-up Prompt 5]**
> Avatar upload: file picker accepting `image/*`, reject anything > 10 MB, upload via `mediaService.uploadFile`, store returned URL in form state. Add a "Remove photo" button that clears the URL. On the profile card, render the avatar as `<img>` if URL is set, otherwise fall back to initials.

**[Follow-up Prompt 6]**
> `GET /auth/me` doesn't return `bio`/`avatar_url`/`region`/`preferred_language` — only `username` and `role`. So after a refresh, those four fields appear empty even if the user has saved values. Make the form copy mention this — something like "Leave a field empty to keep its current value" — and design the slice so the in-session update is visible (PATCH response merge), even though it resets on the next session.

---

## Issue #509 — Service-layer integration tests
**Commit:** [`2d53ef2`](https://github.com/bounswe/bounswe2026group10/commit/2d53ef2) | **Date:** May 11, 2026

### Session Log

**[Prompt 1]**
> I want integration tests for the frontend service layer that exercise the real Axios pipeline against MSW handlers. Set up `src/test/msw-server.ts` that boots MSW for the Vitest runner. The tricky bit: our Axios instance uses `VITE_API_BASE_URL` from `import.meta.env`, which is undefined in the test env unless we set it. Pin `VITE_API_BASE_URL=http://localhost:3000` in `vite.config.ts > test.env` and write the MSW handlers with full URLs (e.g. `http://localhost:3000/api/recipes`).

**[Follow-up Prompt 2]**
> Write tests for `recipe-service.ts`: `getById` returns normalised camelCase, `create` POSTs the payload with `isPublished: true` by default, `listDrafts` hits `/users/me/drafts`. Also tests for `allergen-service.ts`: `listAllergens` returns `[{ id, name }]`, `detectAllergens(ids)` posts the right body shape.

**[Follow-up Prompt 3]**
> Test the `?lang=` interceptor specifically: change `i18n.language` to `'tr'`, fire any GET via a service, assert the MSW handler saw `req.url.searchParams.get('lang') === 'tr'`. Then change to `'en'`, assert the same. Cover the language-switcher reload handler with a spy on `window.location.reload`.

---

## Issue #475 — Create and decide on the structure of "Final Demo Plan"
*(Non-code issue)*

### Session Log

**[Prompt 1]**
> Help me draft the web slice of the final demo plan. The web flows that matter most for the showcase: (1) language switcher EN↔TR toggling reference data + recipe content, (2) voice-input recipe creation end-to-end, (3) the new step-by-step "Cook along" guide modal on a recipe with timestamps, (4) discovery filters including the new available-ingredients pantry-finder. Suggest a linear order across roles (learner → cook → expert) and which features to demo live versus via prepared data.

---

## Issue #434 — Create Example Acceptance Tests
*(Non-code issue)*

### Session Log

**[Prompt 1]**
> Write acceptance test scenarios for the web frontend features I touched this milestone. Format: Scenario ID, Feature, Actor, Precondition, Steps, Expected Result. Cover at minimum: allergen exclusion filter on discovery, EN/TR language switch with cached content invalidation, voice input → wizard pre-fill, drafts save+publish+delete, and the per-step video click-to-seek behaviour on recipe detail. Use the team's AT-NN naming so they can map directly to Playwright specs.

---

## Issue #431 — Requirements Review — analyze current system vs. original requirements
*(Non-code issue)*

### Session Log

**[Prompt 1]**
> Read the SRS at `wiki/Requirements.md` and cross-reference against the web frontend's implementation. For each functional requirement related to recipe creation, discovery filtering, recipe viewing, profile management, and i18n, mark Implemented / Partially Implemented / Not Implemented. Output as a checklist. Flag anything that diverges from the spec or where backend has shipped but the web client hasn't consumed it yet.

**[Follow-up Prompt 2]**
> Update the review now that PR #528 is in main — voice input, video annotations, drafts, allergen UI, and language switcher are all live on the web. Flag the remaining web gaps for the final milestone: per-step video timestamps in the steps list, "Cook along" guide modal, standardized units in review, available ingredients filter, profile edit. These became Faz 22, 25, 19, 20, 23 in the planning doc.

---

*End of log. Total issues covered: 9 feature/code areas + 3 non-code. All Claude Code sessions were conducted using the CLI tool within the project directory.*
