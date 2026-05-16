# Prompt Log — Yüksel Ege Boyacı
**Project:** Roots & Recipes (bounswe2026group10 — CMPE354)
**Tool:** Claude Code (Anthropic)
**Scope:** Final Milestone (approx. late April – mid-May 2026)

> This document contains the actual prompts and follow-up exchanges used in Claude Code sessions for each issue resolved during the final milestone. Organized by issue/feature area.

---

## Issue #407 — Fix JWT session state desync after token refresh failure
**PR:** [#447](https://github.com/bounswe/bounswe2026group10/pull/447) | **Date:** April 8–9, 2026

### Session Log

**[Prompt 1]**
> I have a bug in our mobile app's auth flow. After the access token expires, the app silently fails every API call but still shows the user as logged in — the UI never redirects to login. Read `mobile/src/context/AuthContext.tsx` and `mobile/src/api/client.ts` and explain why the session state isn't being cleared when token refresh fails.

**[Follow-up Prompt 2]**
> The root cause is that the refresh logic in `client.ts` is throwing but `AuthContext` never catches it because `fetchApi` swallows the error and returns null. Refactor so that a failed refresh calls `logout()` from the context and clears both tokens from AsyncStorage — the user should be redirected to the Login screen, not left in a broken authenticated state.

**[Follow-up Prompt 3]**
> There's a second bug: when the app is killed while offline and reopened, `AuthContext` tries to refresh immediately on mount, gets a network error, and logs the user out — even though their tokens are still valid. Add a check so that network-level errors (no connectivity) during refresh do not trigger a logout; only actual 401 responses from the server should clear the session.

**[Follow-up Prompt 4]**
> Also, if multiple API calls fire simultaneously when the token is expired, we're issuing multiple simultaneous refresh requests. Add deduplication: store the in-flight refresh as a promise (`_refreshPromise`) and return it to any concurrent calls that arrive while the refresh is pending.

**[Follow-up Prompt 5]**
> Write tests for this. I need coverage for: (a) a single refresh succeeds and the original request is retried, (b) refresh returns 401 → `logout()` is called and the request rejects, (c) refresh throws a network error → session is preserved, (d) two concurrent requests both await the same `_refreshPromise` and don't double-refresh. Mock `AsyncStorage` and `AuthContext`.

---

## Issue #404 — Fix case-insensitive search for Turkish characters
**PR:** [#448](https://github.com/bounswe/bounswe2026group10/pull/448) | **Date:** April 9–10, 2026

### Session Log

**[Prompt 1]**
> On the mobile Search screen, searching for "ist" doesn't return "İstanbul" as a result in the variety list — but it should. I think the problem is in how we're doing client-side filtering. Read `mobile/src/screens/search/SearchScreen.tsx` and find all the places we call `.toLowerCase()` for comparison.

**[Follow-up Prompt 2]**
> The issue is that JavaScript's default `.toLowerCase()` doesn't handle the Turkish dotted `İ` → `i` mapping correctly. Create a `mobile/src/utils/string.ts` module with three helpers: `searchStartsWith(haystack, needle)`, `searchIncludes(haystack, needle)`, and `searchEquals(haystack, needle)`. Each should normalize both strings with `String.prototype.toLocaleLowerCase('tr-TR')` and also unify `ı → i` so that both "İstanbul" and "Istanbul" match the same query without breaking English searches.

**[Follow-up Prompt 3]**
> Replace all raw `.toLowerCase()` comparisons in the search and filter logic with these helpers. The files to update are: `SearchScreen.tsx` (variety/genre name matching), `FilterModal.tsx` (dietary tag and location name matching), and `CreateIngredientsToolsScreen.tsx` (ingredient/tool autocomplete filtering). Don't touch the backend search — this is client-side only.

**[Follow-up Prompt 4]**
> Write unit tests in `mobile/src/__tests__/utils.string.test.ts`. Cover: standard English lowercase, Turkish `İ → i` mapping, Turkish `I` without dot → `ı`, mixed queries (partial match like "ist" matching "İstanbul"), and verify that English queries like "comm" still match "Community" after the normalization.

---

## Issue #395 — Fix parse modal flicker on Android
**PR:** [#449](https://github.com/bounswe/bounswe2026group10/pull/449) | **Date:** April 10, 2026

### Session Log

**[Prompt 1]**
> When I open the "Paste Text" modal on the Create tab on Android, the whole modal flickers and jumps when the keyboard appears. It doesn't happen on iOS. Read `mobile/src/components/create/ParseModal.tsx` and tell me what's causing this — I suspect it's `KeyboardAvoidingView`.

**[Follow-up Prompt 2]**
> Right, the issue is that `KeyboardAvoidingView` with `behavior="height"` is fighting Android's native `windowSoftInputMode`. On Android the OS already adjusts the layout when the keyboard opens, so adding `behavior="height"` on top causes a double adjustment and the visible flicker. Fix it by setting `behavior` conditionally: `"padding"` on iOS (which needs it) and `undefined` on Android (so the OS handles it natively). Use `Platform.OS` to branch.

**[Follow-up Prompt 3]**
> Verify there's no regression on the same `KeyboardAvoidingView` pattern in the other modal screens — check `CreateStepsScreen.tsx` and `RatingPrompt.tsx` to see if they have the same issue. If so, apply the same conditional fix.

---

## Issue #397 + #400 — Fix filter propagation across search navigation levels
**PR:** [#516](https://github.com/bounswe/bounswe2026group10/pull/516) | **Date:** April 22–24, 2026

### Session Log

**[Prompt 1]**
> When a user selects filters in the Search screen (e.g. a cultural tag or allergen exclusion) and then taps a Dish Variety card to drill into the variety detail, the variety detail ignores the active filters and shows all recipes for that variety. Read `mobile/src/screens/search/SearchScreen.tsx` and `mobile/src/screens/search/DishVarietyDetailScreen.tsx` to understand the current navigation and data flow.

**[Follow-up Prompt 2]**
> The problem is that `SearchScreen` passes only `varietyId` to `DishVarietyDetailScreen` via route params, but no filter state. The fix has two parts: (1) when navigating to variety detail, also pass the current active filter params (allergenIds, dietaryTagIds, culturalTagIds, location) in the route, and (2) in `DishVarietyDetailScreen`, intersect the variety's recipe list with a filtered call to `GET /discovery/recipes` using those params, so only recipes that match both the variety and the active filters are shown.

**[Follow-up Prompt 3]**
> There's a second part to this issue: when any filter is active, the bento-style genre/variety grid in `SearchScreen` should collapse to show only varieties that have at least one matching recipe. Replace the bento grid with a flat chip list whenever `activeFilterCount > 0`. Read how the discovery API returns results to figure out which varieties have matches — we can derive this from the `dishVarietyId` field on each returned recipe.

**[Follow-up Prompt 4]**
> The active-filter chip strip above results should let the user tap individual chips to remove just that filter, without reopening the full filter modal. Right now tapping a chip does nothing. Wire each chip to dispatch a remove action to the filter state and trigger a re-fetch.

**[Follow-up Prompt 5]**
> After implementing, I need to rebase on main — Hikmet's cultural-tag integration just landed and modified `FilterModal.tsx` and parts of the search API client. Walk me through which conflicts to expect and how to resolve them without losing either set of changes.

---

## Issue #411 — Implement language switcher and translated content display on mobile
**PR:** [#547](https://github.com/bounswe/bounswe2026group10/pull/547) | **Date:** April 28–30, 2026

### Session Log

**[Prompt 1]**
> The backend now returns localized content (genre names, variety names, ingredient names, cultural tags, allergens) via a `?lang=<en|tr>` query parameter. We also have `i18next` set up for UI strings. We need two things: (a) inject `?lang=` on every `fetchApi` call based on the currently selected language, and (b) trigger a re-fetch of all reference data when the user switches language. Read `mobile/src/api/client.ts` and `mobile/src/context/AuthContext.tsx` to understand the current setup.

**[Follow-up Prompt 2]**
> Add `?lang=` injection to `fetchApi`. The language value should be read from `i18next.language` at call time (not captured at module load) so it always reflects the current selection. Also attach an `Accept-Language` header with the same value — the `/recipes` endpoint uses `req.lang` from a header-based middleware, so both the query param and the header are needed.

**[Follow-up Prompt 3]**
> Now wire the language switch. In the Profile screen, the language toggle already updates `i18next` but no data re-fetches. Identify all the screens that hold reference data in local state (genre list on Home, dietary tags, cultural tags, allergens, ingredients, and tools in the create flow) and add a `useEffect` with `i18n.language` as a dependency so each screen re-fetches when the language changes.

**[Follow-up Prompt 4]**
> The "Substitute" button and its alert dialogs in `IngredientRow.tsx` are still using hardcoded English strings. Fix them to use `useTranslation` with keys in `mobile/src/locales/{en,tr}/common.json`. Also there's a typo in the TR locale: `search.allergens` reads "Alerjenlerden Etiketleri" — it should be "Alerjen Etiketleri". Fix both.

**[Follow-up Prompt 5]**
> Add the missing TR locale keys for the new labels introduced by this PR (genre section title, variety filter chip strip, allergen section in filter modal) to `mobile/src/locales/tr/common.json`. Also add EN equivalents so the fallback always works. Read the existing key structure in the locales files before adding so the new keys follow the same nesting pattern.

---

## Issue #429 — Implement persistent recipe draft saving
**PRs:** [#554](https://github.com/bounswe/bounswe2026group10/pull/554), [#556](https://github.com/bounswe/bounswe2026group10/pull/556) | **Date:** May 5–8, 2026

### Session Log

**[Prompt 1]**
> I need to add persistent draft saving to our 4-step recipe creation wizard. The backend already supports it: `POST /recipes` with `status: "draft"` creates a draft and returns an ID, and `PATCH /recipes/:id` updates it. Read `mobile/src/context/RecipeFormContext.tsx` and the four create screens (`CreateBasicInfoScreen`, `CreateIngredientsToolsScreen`, `CreateAllergensScreen`, `CreateStepsScreen`, `CreateReviewScreen`) to understand the current state shape and wizard flow before suggesting an approach.

**[Follow-up Prompt 2]**
> Add a **Save Draft** button to every step of the wizard. On the first press it should call `POST /recipes` with `status: "draft"` and store the returned `recipeId` in `RecipeFormContext`. On every subsequent press it should call `PATCH /recipes/:id` using the stored ID — never create a second draft for the same session. After saving, navigate the user back to Home and reset the form context.

**[Follow-up Prompt 3]**
> Add a **Drafts** tab to `MyLibraryScreen`. It fetches from `GET /users/me/drafts` and lists drafts using `RecipeCardSmall`. Tapping a draft card should navigate into the creation wizard with all fields pre-populated from the draft data. Implement a `mapBackendToDraft` helper in a new `draftHelpers.ts` that maps the backend recipe payload to `RecipeFormContext` shape — pay attention to allergens: the backend stores them in an `allergens` top-level array, not inside `tags`.

**[Follow-up Prompt 4]**
> There's a scoping bug I need you to find and fix: `RecipeFormProvider` is mounted in both `App.tsx` (wrapping the whole app) and inside `CreateStack.tsx`. This means `MyLibraryScreen` and the wizard screens use separate context instances — so when a draft is resumed from Library, the wizard starts with an empty context. Remove the nested provider from `CreateStack.tsx` so all screens share the single root instance.

**[Follow-up Prompt 5]**
> The Publish action on `CreateReviewScreen` currently always calls `POST /recipes` with `status: "published"`. After this PR, if the recipe was already saved as a draft (i.e. `recipeId` is set in context), publish should call `PATCH /recipes/:id` with `status: "published"` instead — otherwise we get a duplicate. Fix the publish logic and add a guard so `POST` is only used for brand-new recipes that have never been saved.

**[Follow-up Prompt 6]**
> After rebasing on main (Hikmet's allergen wizard step PR restructured `CreateStack.tsx` and `buildRecipePayload.ts`), I have three conflict files. Walk me through the resolution: for `CreateStack.tsx` take main's structure (RecipeFormProvider scoped to stack, allergen step added) and re-apply the draft save handler on top. For `buildRecipePayload.ts` keep main's separate `tagIds` (dietary) and `allergenIds` fields — do not re-merge them. For `MyLibraryScreen.tsx` take main's i18n-aware `useCallback` dependency array.

**[Follow-up Prompt 7]**
> Write tests: `CreateScreensDraft.test.tsx` covering the first-save vs. subsequent-save branching (POST vs PATCH), the context-scoping fix (wizard and Library see the same draft ID), and the publish-conflict guard. Also add `draftHelpers.test.ts` verifying that `mapBackendToDraft` correctly maps the `allergens` top-level array and defaults missing optional fields. Mock `expo-av` and `RecipeFormContext`.

---

## Issue #532 — Update allergen filter logic in search filter
**PR:** [#555](https://github.com/bounswe/bounswe2026group10/pull/555) | **Date:** May 8–9, 2026

### Session Log

**[Prompt 1]**
> There's a bug in the search screen's allergen filter. Open `mobile/src/components/search/FilterModal.tsx` and trace where the allergen list comes from. I suspect it's using the wrong endpoint.

**[Follow-up Prompt 2]**
> Right — `FilterModal` is fetching allergens from `GET /dietary-tags` and filtering client-side by `category === 'allergen'`, but the backend's `excludeAllergens` discovery param expects IDs from the separate `allergens` table (the same table used by `CreateAllergensScreen`). The IDs from `dietary-tags` are completely different, so even when the user selects an allergen in the filter, the backend doesn't exclude any recipes. Fix `FilterModal` to call `GET /allergens` (the same `getAllergens()` helper used by `CreateAllergensScreen`) instead.

**[Follow-up Prompt 3]**
> `getAllergens()` in `mobile/src/api/allergens.ts` currently throws on error. Add a try/catch so it returns an empty array `[]` on failure — consistent with the pattern used by `getDietaryTags()` and `getCulturalTags()`. This way the filter modal still opens even if the allergens endpoint is temporarily unreachable.

**[Follow-up Prompt 4]**
> Add a test in `mobile/src/__tests__/FilterModal.test.tsx` asserting that when `GET /allergens` is mocked to return a list, those IDs are what get passed to the discovery API call — not IDs from `dietary-tags`. This is the regression guard for the bug we just fixed.

---

## Issue #572 — Change search page variety cards
**PR:** [#577](https://github.com/bounswe/bounswe2026group10/pull/577) | **Date:** May 11, 2026

### Session Log

**[Prompt 1]**
> The variety cards on the Search screen have an image placeholder box at the top that shows an empty grey rectangle when no image is available — which is nearly always. Read `mobile/src/components/search/VarietyCard.tsx` and `mobile/src/screens/search/SearchScreen.tsx` to see the current card layout and the three section types (genres, varieties, recipes).

**[Follow-up Prompt 2]**
> Remove the empty image placeholder from the variety card entirely. Replace it with a text-only layout: variety name (bold), a short description line, and a genre tag chip at the bottom. No image area, no wasted whitespace. The card height should shrink to fit the content.

**[Follow-up Prompt 3]**
> Also refactor the genre section cards on Search to use a consistent row-list style (three visible rows, no bento grid in this section). Each genre row should show the genre name and a right-arrow chevron. Keep the recipe cards as-is but replace the blank image area with a fork-and-knife icon placeholder so there's always something visible.

**[Follow-up Prompt 4]**
> The outer section boxes on Search (Genres, Varieties, Recipes) should all use a dark-brown background (`#3B1F0A` or the nearest design token) with white inner cards to match the design spec. Read `mobile/src/screens/search/SearchScreen.tsx` and update the container `backgroundColor` for all three sections.

---

## Issue #578 — Variety card text not centered / Recipe detail badge overflow
**PR:** [#584](https://github.com/bounswe/bounswe2026group10/pull/584) | **Date:** May 12, 2026

### Session Log

**[Prompt 1]**
> Two layout bugs to fix. First: on the Home screen, genre names inside `GenreCard` are left-aligned instead of centered. Read `mobile/src/components/home/GenreCard.tsx` and find why `textAlign: 'center'` isn't having the expected effect.

**[Follow-up Prompt 2]**
> The `Text` is inside a `View` that doesn't have `alignItems: 'center'` and the `View` itself doesn't stretch to fill the card. Add `alignItems: 'center'` to the container and ensure the `Text` node has `textAlign: 'center'` as well so it centers correctly for multi-word names like "Fermente Gıdalar".

**[Follow-up Prompt 3]**
> Second bug: on the Recipe Detail screen, the dish variety badge row clips off-screen when the variety name is long (e.g. "Kayseri Yağlaması"). Read `mobile/src/components/recipe-detail/RecipeHeader.tsx` and find the badge container — it likely has `flexDirection: 'row'` without `flexWrap: 'wrap'`.

**[Follow-up Prompt 4]**
> Add `flexWrap: 'wrap'` to the badge row container so long variety names wrap to a new line instead of overflowing. Test mentally on a narrow screen (iPhone SE, 375 pt wide) to make sure the wrap doesn't cause the badge to take up excessive vertical space.

---

## Issue #587 — Add edit recipe action to Library screen
**PR:** [#590](https://github.com/bounswe/bounswe2026group10/pull/590) | **Date:** May 13–14, 2026

### Session Log

**[Prompt 1]**
> I want to add an **Edit** button to recipe cards in the My Library screen so users can update their own recipes. The backend already supports `PATCH /recipes/:id`. Read `mobile/src/screens/library/MyLibraryScreen.tsx` and `mobile/src/context/RecipeFormContext.tsx` to understand the current Library card structure and what the context shape looks like before suggesting an approach.

**[Follow-up Prompt 2]**
> Add an Edit button (pencil icon) to each recipe row in the Library list. Tapping it should: (1) fetch the full recipe from `GET /recipes/:id`, (2) call `mapBackendToDraft` to populate `RecipeFormContext` with the recipe's existing data including `recipeId`, then (3) navigate to `CreateBasicInfoScreen` with the wizard pre-filled. The user can then change anything and tap Publish or Save Draft.

**[Follow-up Prompt 3]**
> There's a conflict bug to fix alongside this: when the user edits an already-published recipe and taps Publish at the end of the wizard, the current code calls `POST /recipes` with `status: "published"`, which returns a `CONFLICT` error because a recipe with that `dishVarietyId` by this user already exists. Fix the publish logic: if `recipeId` is already set in context (i.e. this is an edit, not a new creation), skip the publish step entirely and just call `PATCH /recipes/:id` with `status: "published"`.

**[Follow-up Prompt 4]**
> The Edit button should appear for both published recipes and drafts in the Library. For drafts, tapping the card itself also opens the wizard (existing behavior). Make sure the Edit button and the card tap don't conflict — the card tap on a draft should navigate to the wizard, and the Edit button should do the same thing for both published and draft recipes.

**[Follow-up Prompt 5]**
> Write a test in `mobile/src/__tests__/MyLibraryScreen.test.tsx` covering: (a) Edit button is visible on each recipe card, (b) tapping Edit fetches the full recipe and populates context, (c) the publish-conflict guard fires correctly (PATCH instead of POST when `recipeId` is set). Mock `fetchApi` and `RecipeFormContext`.

