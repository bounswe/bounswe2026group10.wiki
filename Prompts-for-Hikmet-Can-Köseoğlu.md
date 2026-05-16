# Prompt Log — Hikmet Can Köseoğlu
**Project:** Roots & Recipes (bounswe2026group10 — CMPE354)
**Tool:** Claude Code (Anthropic)
**Scope:** Final Milestone (2026-04-10 onward)

---

## Issue #373 — Cultural Tagging: feature spec, scenario, and mobile design notes
**PR:** [#466](https://github.com/bounswe/bounswe2026group10/pull/466) | **Date:** May 5–6, 2026

### Session Log

**[Prompt 1]**
> I need to define a new feature called "Cultural Tagging" for our recipe app. The idea: each recipe's *story* (the personal narrative section) can be tagged with cultural concepts like weddings, funerals, religious feasts, harvests, and country-specific occasions (Sıra Gecesi in Turkey, Mochitsuki in Japan). Read `docs/features/` and `mobile/CLAUDE.md` to see how existing features are documented, then create `docs/features/cultural-tagging.md` with sections for: motivation, curated taxonomy (10 fixture tags), region scoping (global vs country-specific), the recipe → variety → genre cascade rule, and mobile/web UI surfaces touched.

**[Follow-up Prompt 2]**
> Write `docs/scenarios/scenario-04-cultural-tagging.md` as a user-journey scenario. The flow: a learner browses recipes in Japan, notices Mochitsuki tagged as *Social Gathering*, switches the country navigator to Turkey, and lands on a Çiğ Köfte recipe tagged *Sıra Gecesi*. Match the structure of the existing scenarios in `docs/scenarios/` — actor, preconditions, steps, expected outcome. Keep it narrative but specific enough that someone could replay it in the running app.

**[Follow-up Prompt 3]**
> I also need a static HTML design file at `docs/features/CulturalTagging.html` mirroring the style of the other `*.html` design files in `docs/features/`. Read one of the existing ones to understand the template — same header bar, same color palette, same section ordering — and produce the cultural-tagging variant. Do not invent new design tokens.

**[Follow-up Prompt 4]**
> Add additive annotations to the mobile design instruction files for the screens this feature touches: `docs/design/mobile/instructions/05-search.md`, `09-recipe-detail.md`, `12-create-basic.md`, `15-create-review.md`. Each annotation should describe the new chip selector / filter section and the region-scoping behavior. Only append — do not edit or remove any existing content in those files.

---

## Issue #488 — Implement cultural tagging on mobile
**PR:** [#489](https://github.com/bounswe/bounswe2026group10/pull/489) | **Date:** May 8–10, 2026

### Session Log

**[Prompt 1]**
> The backend `/cultural-tags` endpoint isn't shipped yet but I need to start the mobile UI. Create `mobile/src/api/cultural-tags.ts` as a swappable mock client that mirrors the planned API shape: `getCulturalTags({ country }: { country?: string }): Promise<CulturalTag[]>` returning the 10 fixture tags from the spec (`wedding`, `funeral`, `birth`, `new-year`, `harvest`, `religious-feast`, `social-gathering` as global, plus `sira-gecesi` and `iftar` scoped to Turkey, `mochitsuki` scoped to Japan). Both EN and TR labels. Mark the file clearly so it's obvious which symbols come out when the real endpoint lands.

**[Follow-up Prompt 2]**
> Build a `CulturalTagPicker` component under `mobile/src/components/cultural-tags/`. It renders the tags as chips, supports multi-select, and takes a `country` prop. Whenever `country` changes, it should refetch and *prune any selected tag IDs that no longer belong to the current region*. Wire it into `CreateBasicInfo.tsx` directly below the Story textarea, visible for both COMMUNITY and CULTURAL recipes. Store the selected IDs in `RecipeFormContext` as `culturalTagIds: number[]`.

**[Follow-up Prompt 3]**
> Thread `culturalTagIds` through `buildRecipePayload` in `mobile/src/api/buildRecipePayload.ts` so it ends up in the POST/PATCH `/recipes` body. The backend doesn't honor the field yet, but it ignores unknown fields, so nothing breaks. Also render the selected tags as chips on `CreateReview.tsx` (the wizard's final preview screen) and on the recipe detail screen under the Story section — read-only, no tap navigation in this iteration.

**[Follow-up Prompt 4]**
> The Search screen's filter sheet (`FilterModal.tsx`) needs a new collapsible *Cultural Tags* section. It should be region-scoped: only tags matching the country chosen in the Origin section, plus globals. Selecting a tag should drive the `/discovery/recipes` call with `culturalTagIds=` in the query string and render an active-filter chip strip above the results. Update `mobile/src/api/search.ts` to forward the new query param.

**[Follow-up Prompt 5]**
> For recipe detail rendering: the backend doesn't return `culturalTags` on `GET /recipes/:id` yet. Add a clearly-marked deterministic fallback `getMockCulturalTagsForRecipe(recipeId)` to `recipeMapper.ts` so the chips are visibly populated for the demo. It must short-circuit the moment the real payload starts returning a `culturalTags` array — i.e., real data wins, mock is fallback only.

**[Follow-up Prompt 6]**
> Write unit tests under `mobile/src/__tests__/`. I need: `api.cultural-tags.test.ts` (mock client returns regional/global splits correctly), `FilterModal.test.tsx` (region-scoping in the filter sheet), `RecipeFormContext.test.tsx` (prune-on-country-change behavior), `buildRecipePayload.test.ts` (forwards `culturalTagIds`), `api.search.test.ts` (forwards the query string), `recipeMapper.cultural.test.ts` (real data wins over mock fallback). At least 20 tests in total.

**[Follow-up Prompt 7]**
> Add EN/TR labels for all new user-visible strings to `mobile/src/locales/{en,tr}/common.json` under a `culturalTags` key. Keys needed: section title in filter sheet, picker section title under Story, review preview section title, recipe detail section title, empty-state messages.

---

## Issue #526 — Replace cultural tag mocks with real API integration
**PR:** [#527](https://github.com/bounswe/bounswe2026group10/pull/527) | **Date:** May 10, 2026

### Session Log

**[Prompt 1]**
> The backend just shipped `GET /cultural-tags` and `culturalTags` is now returned on `GET /recipes/:id`. Swap `mobile/src/api/cultural-tags.ts` from the mock client to a real `fetchApi` call. Signature stays the same: `getCulturalTags({ country?: string })`, forwarding `country` as a query param. Delete the mock taxonomy and the `getMockCulturalTagsForRecipe` deterministic fallback in `recipeMapper.ts` — real data now, no fallback.

**[Follow-up Prompt 2]**
> Update the test suite to reflect the swap. `api.cultural-tags.test.ts` should mock `fetchApi` instead of the mock module and assert the right URL+query is hit. `recipeMapper.cultural.test.ts` should drop the fallback branches and only cover the real-data path. Don't change `FilterModal.test.tsx` or `RecipeFormContext.test.tsx` — they mock the API client at the boundary and remain valid.

**[Follow-up Prompt 3]**
> Tighten the gap between the Story field and the Cultural Tags chips in `CreateBasicInfo.tsx` — the picker is sitting too far below the textarea now that real data is loading faster. Adjust the marginTop on the picker container, not on the textarea, so the Story field's existing layout isn't disturbed.

---

## Issue #418 — Mobile recipe favorites
**PR:** [#525](https://github.com/bounswe/bounswe2026group10/pull/525) | **Date:** May 10, 2026

### Session Log

**[Prompt 1]**
> Add a heart toggle to the mobile recipe detail screen. The backend exposes `POST /users/me/favorites/:recipeId` and `DELETE /users/me/favorites/:recipeId`, and `GET /recipes/:id` now returns `isFavorited: boolean`. The toggle should use an **optimistic UI** pattern: flip the heart immediately on tap, fire the request in the background, and revert the heart if the request fails (with an error alert). Put the API calls in a new `mobile/src/api/favorites.ts`.

**[Follow-up Prompt 2]**
> Add a fourth tab `Favorites` to the Library screen (`mobile/src/screens/library/LibraryScreen.tsx`), sitting next to the existing tabs. It lists the user's favorited recipes from `GET /users/me/favorites` and should refresh whenever the screen gains focus (use `useFocusEffect` from `@react-navigation/native`). Reuse `RecipeCardSmall` for the list items.

**[Follow-up Prompt 3]**
> Initialize the heart's filled/empty state from the new `isFavorited` field on `GET /recipes/:id` by extending `recipeMapper.ts` to read it through. Default to `false` if the field is absent (older backend responses).

**[Follow-up Prompt 4]**
> Write tests under `mobile/src/__tests__/`: `api.favorites.test.ts` (covers POST + DELETE call shape), `recipeMapper.favorite.test.ts` (covers the `isFavorited` plumbing including the default-to-false branch), and `RecipeHeader.test.tsx` (covers the optimistic toggle and the revert-on-error path). At least 18 tests across the three files.

**[Follow-up Prompt 5]**
> I need to verify favorites are user-scoped — what's the cleanest way to do that in this codebase without hitting Supabase directly? I don't want to mock too much.

---

## Issue #421 — Comments section on recipe detail (mobile)
**PR:** [#490](https://github.com/bounswe/bounswe2026group10/pull/490) | **Date:** May 8–10, 2026

### Session Log

**[Prompt 1]**
> Mirror the web app's comments section on the mobile recipe detail screen. The backend endpoints are already in use on web: `GET /recipes/:id/comments`, `POST /recipes/:id/comments`, `PATCH /comments/:id`, `DELETE /comments/:id`. Read the web implementation in `frontend/src/pages/RecipeDetail/Parts/CommentsSection.tsx` to match the field set and validation, then build the mobile version under `mobile/src/components/recipe-detail/CommentsSection.tsx`. Text-only composer — rating stays separate in `RatingPrompt`.

**[Follow-up Prompt 2]**
> Logged-out users should see the comments list but not the composer — instead, show a "Sign in to leave a comment" prompt that taps through to the auth flow. Use the existing `useAuth()` hook to gate the composer. Logged-in users who are *not* the recipe creator see the composer; the recipe creator does not (we don't want creators commenting on their own recipe).

**[Follow-up Prompt 3]**
> Add inline edit and delete for the user's own comments. Edit transforms the row into an editable text area with Save/Cancel; delete shows a confirm prompt and removes the row. Other users' comments are read-only.

**[Follow-up Prompt 4]**
> When `POST /recipes/:id/comments` returns `RATING_REQUIRED`, the user hasn't rated the recipe yet. Show a popup that explains they need to rate first, and direct them to the existing `RatingPrompt` component directly above the composer. Do not navigate away from the screen — the rating UI is already on the same page.

**[Follow-up Prompt 5]**
> Build `mobile/src/api/comments.ts` wrapping all four endpoints with typed signatures. The response envelope follows the project standard `{ success, data, error }`.

**[Follow-up Prompt 6]**
> Tests under `mobile/src/__tests__/`: `api.comments.test.ts` (CRUD call shapes), `CommentsSection.test.tsx` (logged-out prompt, composer visibility per role, edit/save/cancel flow, delete-with-confirm flow, RATING_REQUIRED → popup + scroll to RatingPrompt). At least 17 tests total.

---

## Issue #540 — Allergen detection step in recipe creation (mobile)
**PR:** [#541](https://github.com/bounswe/bounswe2026group10/pull/541) | **Date:** May 11, 2026

### Session Log

**[Prompt 1]**
> The backend shipped a new `allergens` table and a `POST /allergens/detect` endpoint that takes a list of ingredient IDs and returns the union of their allergens. Add a new step to the mobile creation wizard sitting *between* "Ingredients & Tools" and "Recipe Steps". The new screen `CreateAllergens.tsx`: spinner → call `POST /allergens/detect` with the currently selected ingredient IDs → display detected allergens pre-selected → also let the user add others manually from `GET /allergens`. Update the wizard stack so the new step is "3 of 5" and the existing steps renumber.

**[Follow-up Prompt 2]**
> The old manual allergen selector on Step 1 (Basic Info) should be removed — allergens now depend on the chosen ingredients, so they don't belong on Basic Info anymore. Keep the dietary-tag and cultural-tag chip selectors on Step 1 untouched.

**[Follow-up Prompt 3]**
> I noticed that allergens have never actually rendered on the recipe detail screen even when the creator tagged them. After digging through `buildRecipePayload.ts`, I think we've been sending allergens in the `tagIds` field — which the backend interprets as `dietary_tags` IDs, not allergens. Fix `buildRecipePayload` to send allergens in a separate `allergenIds` field, and update `recipeMapper.ts` to read the top-level `allergens` array from `GET /recipes/:id`.

**[Follow-up Prompt 4]**
> Edge cases I want covered: (1) no ingredients selected from the DB on Step 2 → show a banner and skip the detect call; (2) network failure mid-detect → error banner, manual selector still usable. Implement and add tests.

**[Follow-up Prompt 5]**
> Write `mobile/src/api/allergens.test.ts` covering `GET /allergens` and `POST /allergens/detect` call shapes. Also update `buildRecipePayload.test.ts` to assert that allergens go into `allergenIds`, not `tagIds` — that assertion is the regression guard for the bug we just fixed.

---

## Issue #579 — Video guide: seek video to step timestamp on Next/Previous
**PR:** [#582](https://github.com/bounswe/bounswe2026group10/pull/582) | **Date:** May 12, 2026

### Session Log

**[Prompt 1]**
> In the mobile Video Guide flow, pressing Next/Previous currently only updates the step description — the underlying `expo-video` player keeps playing wherever it was and ignores the step's `videoTimestamp`. Read `mobile/src/components/video-guide/VideoPlayer.tsx` and `mobile/src/screens/video-guide/VideoGuideScreen.tsx` to confirm the data flow (it's already on `step.videoTimestamp` from the backend), then add a `videoTimestamp?: number` prop to `VideoPlayer` and a `useEffect` that runs `player.currentTime = videoTimestamp; player.play()` whenever it changes.

**[Follow-up Prompt 2]**
> Important: when a step has *no* `videoTimestamp` (undefined), the player should be left alone — no seek, no pause/play change. This avoids surprising the user when they navigate to a step that intentionally doesn't have a timestamp set.

**[Follow-up Prompt 3]**
> Write `mobile/src/__tests__/VideoPlayer.test.tsx` covering three branches: (a) mounts with a `videoTimestamp` → player.currentTime is set and play() is called, (b) mounts without a timestamp → no calls on player, (c) prop changes from one timestamp to another → player.currentTime updates again. Mock `useVideoPlayer` from `expo-video`.

---

## Issue #544 — Long recipe title overlaps favorite/share icons on detail
**PR:** [#545](https://github.com/bounswe/bounswe2026group10/pull/545) | **Date:** May 11, 2026

### Session Log

**[Prompt 1]**
> Bug on the mobile recipe detail header: when the title is long (e.g. "Çiğ Köfte for Sıra Gecesi"), the trailing italic-serif glyphs slant under the favorite/share icons. Read `mobile/src/components/recipe-detail/RecipeHeader.tsx` and explain why — I think it's because the icon group is `position: 'absolute'` and the title `<Text>` has no width constraint.

**[Follow-up Prompt 2]**
> Restructure the header so title + actions live in a real `flexDirection: 'row'` row: the title gets `flex: 1` plus `numberOfLines={3}` to wrap/ellipsize gracefully, the actions drop their absolute positioning. Don't change the favorite-button behavior — the existing `RecipeHeader.test.tsx` (5 tests) should keep passing as-is.

---

## Issue #374 — Open the Final Milestone on GitHub
*(Non-code issue)*

### Session Log

**[Prompt 1]**
> The repo doesn't have a "Final Milestone" GitHub milestone yet, so we can't assign issues to it. Walk me through opening one via `gh` — name, due date, description suggestion. Match the naming/format of the existing "Customer Milestone 1" milestone in the repo.

---

## Issue #377 — Update Requirements to Include Cultural Tagging
*(Non-code issue)*

### Session Log

**[Prompt 1]**
> Read our SRS/requirements page on the GitHub wiki (or the equivalent file in the repo if it's checked in) and identify where the recipe-story-related functional requirements live. I need to insert new requirements that cover (a) tagging a recipe's story with one or more cultural tags during creation and (b) viewing the cultural tags of other users' recipes. Match the existing requirement-ID scheme and write the new entries in the same voice.

---

## Issue #434 — Create Example Acceptance Tests (lab)
*(Non-code issue)*

### Session Log

**[Prompt 1]**
> The lab this week asks each team to put example acceptance tests in the repository as a reference. Draft 3–4 acceptance test scenarios for mobile features that are already shipped — cover at minimum: log in as a cook and publish a community recipe, search for a recipe and open its detail, favorite/unfavorite a recipe. Format as a table with Scenario ID, Feature, Actor, Precondition, Steps, Expected Result so the format matches the wiki's existing test plan.

---

