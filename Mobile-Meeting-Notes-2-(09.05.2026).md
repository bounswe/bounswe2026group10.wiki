# Mobile Meeting Notes - Week 2 (06.05.2026)

**Date:** 06/05/2026  
**Time:** 13:30

---

## Attendees
- YÜKSEL EGE BOYACI
- HİKMET CAN KÖSEOĞLU

---

## Agenda
- Review remaining final milestone issues for mobile
- Align on cultural tag API integration and favorites feature
- Discuss video guide step-seeking behavior
- Plan allergen filter dynamic fetch from backend
- Address open UI bugs before the final demo

---

## Discussion Notes

### Cultural Tag API Integration
Hikmet reported that the cultural tag display on recipe cards was still using mock data. The real `/cultural-tags` endpoint is now stable on the backend, so the integration will be completed this sprint. Tags will be fetched at the variety and recipe level and rendered as chips in the appropriate screens.

### Favorites and Library Tab
Hikmet presented the plan for the favorites feature. Users will be able to like/unlike recipes from the recipe detail screen, and all favorited recipes will appear under a new Library tab in the bottom navigation. The `POST /recipes/:id/favorite` and `DELETE /recipes/:id/favorite` endpoints are confirmed as available on the backend. The Library tab will be added to the tab navigator alongside Home, Search, Create, and Profile.

### Video Guide Step Seeking
The team discussed the video guide feature where each recipe step has an associated timestamp. When the user taps Next or Previous to navigate between steps, the video player should seek to the timestamp of the new step. Hikmet confirmed this behavior will be implemented in the video guide component.

### Voice Recording Integration
Ege reported that the voice recording flow on the Create Recipe screen was partially implemented but not yet connected to the backend. The `POST /parse/audio` endpoint is available and accepts audio file uploads. The recording will be sent to this endpoint and the transcribed text will populate the relevant recipe creation fields.

### Allergen Filter — Dynamic Fetch
The team discussed issue #532. The allergen filter in the search screen was using a hardcoded list of allergens. The backend now exposes a `GET /allergens` endpoint that returns the full dynamic list. The filter modal will be updated to fetch allergens from this endpoint on mount instead of relying on the static list.

### UI Bugs
Two visual issues were identified and assigned:
- Ege noted that variety cards on the search screen were showing broken empty image placeholders when no image URL is available. A fallback placeholder image or icon will be used instead.
- Ege also noted that long recipe titles were colliding with the like button on recipe cards. A text truncation constraint will be applied to prevent overflow.
- The team also noted that variety card text was not centered and recipe metadata tags were overflowing the screen on smaller devices. Layout constraints will be tightened.

### Filter Propagation Fix
Ege reported that active filters were being lost when navigating between genre, variety, and recipe levels in the search flow. The filter state will be passed consistently through navigation params so the selected filters remain active across all levels.

### Test Coverage
The team agreed that unit tests should be added for the new components and context changes introduced this sprint. Specifically, the `RecipeFormContext` changes, `DishVarietyCard`, `GenreBentoGrid`, and the draft helpers utility should each have test coverage before the final demo.

---

## Decisions Taken
- Cultural tags will be fetched from the real API; mock data will be removed
- Favorites will be stored via the backend; Library tab will display persisted favorites only
- Video guide will seek to the step timestamp on Next/Previous navigation
- Allergen filter will fetch from `GET /allergens` dynamically; hardcoded list will be removed
- Empty image placeholders will use a fallback asset instead of a broken image
- Filter state will be passed through navigation params to persist across search levels
- Unit tests are mandatory for new context and component changes before merging

---

## Action Items
- [ ] Replace cultural tag mocks with real API calls
- [ ] Implement favorites (like/unlike) on recipe detail screen
- [ ] Add Library tab to the bottom tab navigator with favorited recipes list
- [ ] Implement video step seeking on Next/Previous in the video guide component
- [ ] Connect voice recording to `POST /parse/audio` endpoint
- [ ] Update allergen filter modal to fetch from `GET /allergens`
- [ ] Fix empty image placeholder on search screen variety cards
- [ ] Fix long recipe title overflow on recipe cards
- [ ] Fix variety card text alignment and metadata tag wrapping
- [ ] Fix filter state propagation across search navigation levels
- [ ] Add unit tests for RecipeFormContext, DishVarietyCard, GenreBentoGrid, and draftHelpersSonnet 4.5