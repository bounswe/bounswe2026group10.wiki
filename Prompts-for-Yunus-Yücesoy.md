# AI Prompts Log — Yunus Yücesoy (Frontend)

**Tool:** Claude Code (Anthropic)  
**Project:** Roots & Recipes — CMPE354 Final Milestone  
**Scope:** Contributions made since the previous (MVP) milestone

---

## Favorites UI (PR #451)

**Prompt:**
> I have a recipe detail page in React. There's a heart icon button that should toggle the favorite state. We already have `POST /favorites` and `DELETE /favorites/:recipeId` endpoints. How should I wire these to the button with optimistic UI update so the heart toggles instantly without waiting for the API response?

**Prompt:**
> Now I need to show the user's favorited recipes on their profile page. The endpoint is `GET /favorites` and returns an array of recipe objects. I want a grid layout similar to the discovery page cards. Can you scaffold the FavoritesList component?

---

## Comments Section & Tag Chips (PR #452)

**Prompt:**
> I need to add a comments section below the recipe detail. The backend enforces one comment per user. On the frontend, if the user already has a comment, I should hide the create form and show an edit button instead. How do I structure this component so the comment list and the form share state correctly?

**Prompt:**
> The recipe detail page needs to show dietary tag chips and allergen tag chips. These come from `dietaryTags` and `allergenIds` arrays in the recipe response. I want them as small colored badge chips. Can you write the TagChips component and the CSS for it?

---

## Comments Edit Mode & Score Display (PR #461)

**Prompt:**
> I want to add an inline edit mode to my comment component. When the user clicks "Edit", the comment text becomes a textarea in place, with Save and Cancel buttons. On Save it calls `PATCH /recipes/:id/comments/:commentId`. How do I manage the editing state without lifting it all the way to the parent?

**Prompt:**
> The comments API now returns a `score` field (the rating the user gave alongside the comment). I want to display this as a small star badge next to each comment. If score is null, don't show anything. Can you add this to the existing CommentItem component?

---

## Turkish Character Fix in Username Generation (PR #462)

**Prompt:**
> When a Turkish user registers, we auto-generate a username from their display name. The problem is that names with Turkish characters like "İstanbul" or "Şirin" produce usernames with special characters that the backend rejects. How do I transliterate Turkish-specific characters (ı→i, İ→I, ş→s, ğ→g, ü→u, ö→o, ç→c) before building the username string?

---

## Discovery Cascade Filter (PR #465)

**Prompt:**
> In the discovery page I have two filter dropdowns: genre and variety. When the user selects a genre, the variety dropdown should only show varieties that exist in the currently filtered recipes. And vice versa — selecting a variety should narrow the genres. How do I implement this cascade logic in React given that I have the full list of filtered recipes from the API?

**Prompt:**
> My cascade filter has a bug. It works correctly when the user first lands on the page, but after pagination it only uses the current page's recipes to compute the available genres and varieties instead of the full result set. The API returns `total` and I have all the filtered data in a separate `allRecipes` state. How should I restructure the cascade to always run on the full set, not just the paginated slice?

---

## Cultural Tagging UI (PR #551)

**Prompt:**
> I need to build a CulturalTagService in TypeScript for the frontend. The backend has `GET /cultural-tags?country=Turkey` which returns `{ id, nameEn, nameTr, country }`. I need functions: `getAll(country?: string)` and the types. Can you scaffold this service file following the same pattern as our existing recipe-service.ts?

**Prompt:**
> I have a cultural tag picker component. It's a multi-select where the user can pick multiple tags from a list. Each tag should show as a chip when selected. The selected tag IDs need to be passed up to the parent form via onChange. Can you write this as a controlled React component?

**Prompt:**
> I need to integrate the cultural tag picker into the recipe creation wizard. The wizard has multiple steps as a stepper component. The cultural tag step should appear after the "basic info" step. When the user reaches the review step, the selected tags should appear as chips. Where exactly should I plug this in without breaking the existing stepper state?

**Prompt:**
> The discovery page filter panel needs a new "Cultural Tags" multi-select. When tags are selected, they should be passed as `culturalTagIds=1,2,3` in the query string to `GET /discovery/recipes`. The existing filters already use a `filters` state object. Can you add the cultural tags filter to the existing pattern?

---

## Expert Content Suggestion UI (PR #553)

**Prompt:**
> Expert users should be able to suggest new dish genres or varieties. There's already a `POST /dish-genre-requests` and `POST /dish-variety-requests` backend endpoint. I need a form UI that lets the expert fill in the English name (required), Turkish name (optional), and a notes field. On submit, show a success toast. Can you build this form component?

---

## Discovery Locations Refactor (PR #563)

**Prompt:**
> Right now the country and city dropdowns in the discovery filter are hardcoded arrays in the frontend. There's a new `GET /discovery/locations` endpoint that returns `{ countries: string[], cities: Record<string, string[]> }`. How do I fetch this on mount and replace the hardcoded lists, and how do I make the city dropdown depend on the selected country?

---

## UI Polish Batch (PRs #576, #589)

**Prompt:**
> Several badge components on the recipe detail page overflow their container when the text is too long. The badges use `display: inline-flex` and don't have `max-width` or text truncation. What's the cleanest CSS fix that keeps the badge on one line but truncates with ellipsis if the label is too long?

**Prompt:**
> I have a review step in the recipe creation wizard that shows a summary of all the entered data. Some fields are missing their Turkish translations — the i18n keys exist in `en/common.json` but not in `tr/common.json`. Can you scan these two files and tell me which keys are missing in the Turkish file so I can add them?

**Prompt:**
> After adding new i18n keys to both locale files, the TypeScript i18n type definitions are out of sync. The `t()` function is complaining that the new keys don't exist in the type. How do I regenerate or update the i18n types to include the new keys?

---

## UI Component Tests (PR #588)

**Prompt:**
> I need to write Vitest + React Testing Library tests for the badge component I just updated. The component takes a `label` string and an optional `variant` prop. I want to test: (1) it renders the label text, (2) it applies the correct CSS class for each variant, (3) it truncates long text with the `truncate` class. Can you write these tests?

**Prompt:**
> I need to test the recipe creation review step component. It receives the full form state as props and renders a summary. I want to test that when `culturalTags` is a non-empty array, the tag chips render; and when it's empty, the section is hidden. Can you scaffold these RTL tests using mock props?

---

## Allergen Tags on Recipe Detail (PR #583)

**Prompt:**
> The recipe detail page already shows dietary tag chips. Now I need to add allergen tag chips in a separate row below them. Allergen data comes from `allergenIds` (an array of IDs) in the recipe response, and I have a separate `GET /allergens` endpoint that returns `{ id, nameEn, nameTr }`. How do I fetch the allergen list once (not per recipe) and map the IDs to display names for the chips?

**Prompt:**
> I want the allergen chips to have a distinct visual style from the dietary chips — a warning-yellow background instead of green. Both chip types share the same base `TagChip` component that accepts a `variant` prop. How do I extend the existing variant system in the component and its CSS module to add a `warning` variant without breaking the existing `default` and `success` variants?

**Prompt:**
> After adding the allergen chips, the recipe detail page re-fetches the allergens list every time the component mounts, even though the allergen list never changes during a session. How do I cache this list so it's only fetched once? We're not using Redux or React Query — just plain `useState`/`useEffect` in a context or a module-level singleton. What's the simplest approach?

---

## Comment Score & Rating Display (PR #461 — follow-up)

**Prompt:**
> The `score` field in the comments API response is an integer from 1 to 5. I'm currently rendering it as a plain number badge, but I want to show it as filled/empty star icons — e.g., score 3 renders ★★★☆☆. I don't want to add a new dependency for this. Can you implement a pure CSS + Unicode star renderer that takes a `score` prop and renders the correct number of filled and empty stars in a `<span>`?

**Prompt:**
> I want to show the average score for a recipe at the top of the comments section, not just per-comment scores. The API doesn't return this directly — I have to compute it from the comments array I already fetched. What's the cleanest way to derive and display this without an extra API call, and how do I handle the edge case where no comments have scores yet?

---

## Recipe Creation Wizard — Stepper State (PR #551 — follow-up)

**Prompt:**
> My recipe creation wizard uses a stepper with 5 steps. When the user goes back to a previous step and changes a field, the subsequent steps sometimes show stale data in the review summary. The wizard stores all step data in a single `formState` object at the top level and passes `setFormState` down. What's the correct pattern to update a nested field (e.g., `formState.basicInfo.title`) without mutating the existing state and without causing unnecessary re-renders in sibling steps?

**Prompt:**
> I need to add validation before the user can advance from one step to the next. Each step has its own required fields. If validation fails, I want to highlight the offending fields and prevent advancing — but not reset the form. Where should I put the validation logic: inside each step component, in the parent stepper, or in a shared hook? And how do I surface field-level errors to the individual input components?

---

## Discovery Page — Pagination & State (PR #465 — follow-up)

**Prompt:**
> The discovery page fetches recipes with `GET /discovery/recipes?page=1&limit=12` and shows a "Load More" button. I want to switch from "Load More" to numbered pagination. The API returns `{ data, total, page, limit }`. How do I build a controlled pagination component that computes total pages from `total / limit`, highlights the active page, and re-fetches on page change without resetting the active filters?

**Prompt:**
> When the user applies a filter on the discovery page, I reset the page back to 1. But if they're on page 3 and change the sort order (not the filters), I want to keep the current page. How do I distinguish between a filter change (should reset page) and a sort change (should not reset page) in a single `useEffect` that watches all query parameters?

---

## Accessibility & W3C Compliance (PRs #576, #589)

**Prompt:**
> I want to make sure the tag chips I added are accessible. They're currently `<span>` elements with no interactive role. Screen readers should be able to read out "Dietary: Vegan" and "Allergen: Gluten" rather than just "Vegan" or "Gluten". How do I add the correct ARIA attributes (`aria-label`, `role`) to make these chips meaningful without adding a visible prefix text?

**Prompt:**
> The heart/favorite button on the recipe detail page is currently an `<button>` wrapping an SVG icon with no accessible label. When it's in the favorited state the icon changes color but there's no text change. How do I add an `aria-label` that updates between "Add to favorites" and "Remove from favorites" to reflect the current state for screen reader users?

**Prompt:**
> The recipe creation form has several required fields but doesn't mark them as required for screen readers — it only uses a visual red asterisk. How do I add `aria-required="true"` and `aria-describedby` pointing to an inline error message `<span>` so that both the required state and validation errors are announced correctly?

---

## General Debugging & Refactoring

**Prompt:**
> I have a React component that calls `useEffect` on mount to fetch data. In development (StrictMode) the effect fires twice and I'm seeing duplicate API calls in the network tab. This doesn't happen in production. I know StrictMode is intentional behavior, but how do I write the effect correctly so that the second invocation either cancels the first request or is a no-op?

**Prompt:**
> I have a TypeScript type error: `Property 'culturalTags' does not exist on type 'RecipeFormState'`. The `culturalTags` field was added to the backend response but the frontend type definition in `types/recipe.ts` hasn't been updated. The type is used in 12 places across the codebase. What's the safest way to add the field — optional or required — and what do I set as the default value in places that initialize `RecipeFormState` from scratch?

**Prompt:**
> I have a custom hook `useFavorites` that manages the favorites list state and exposes `toggleFavorite(recipeId)`. When I call `toggleFavorite` inside a `useCallback` in a child component, ESLint warns about a missing dependency. If I add `toggleFavorite` to the dependency array, the callback re-creates on every render. How do I stabilize `toggleFavorite` with `useCallback` inside the hook so consumers don't get a stale reference?