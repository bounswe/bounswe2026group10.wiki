# Backend Meeting Notes - 2

**Date:** 09/05/2026  
**Time:** 18:00

## Attendees
- AHMET BAHA BAYRAKÇIOĞLU
- FURKAN ÇOBAN
- BARAN KORKMAZ

## Agenda
- Review remaining backend issues for the final milestone
- Align on language-aware (i18n) endpoint strategy across static resources
- Discuss allergen filter regression and fix approach
- Plan expert dish genre/variety request workflow
- Coordinate with frontend and mobile teams on API contract changes

## Discussion Notes

### Language-Aware Endpoint Strategy
The team discussed how to handle multilingual content consistently across the backend. The current issue is that several static-data endpoints (genres, varieties, tools, ingredients, units) return only one language regardless of client locale. The team agreed on adopting the Accept-Language HTTP header as the standard mechanism for clients to request a specific language. Baran took ownership of updating the static resource routes to read this header and return the appropriate translated field. A utility helper in `src/utils/i18n.ts` was identified as the right place to centralize header parsing so all routes share the same logic.

### Tool and Ingredient Translations
Furkan reported that recipe tool names were missing translation support entirely. A new migration (`008_recipe_tool_translations.sql`) was planned to add `name_tr` and `name_en` columns to the tools table. The translation service in `src/services/translationService.ts` will be extended to handle tool name lookups. Ahmet Baha noted a similar bug (#523) where ingredient `name_en` columns were returning Turkish text due to a gap in the initial data migration. A fix to auto-translate missing ingredient names using the translation service was planned and assigned to Baran.

### Discovery Search with Translated Titles
The team discussed that the discovery search only matched against the recipe's original authored title, meaning Turkish-authored recipes were invisible to English-language search queries and vice versa. Ahmet Baha proposed extending the search query to check both title and the translated title stored in the recipe translations table. This was logged as issue #581 and assigned to Ahmet Baha for the final sprint.

### Allergen Filter Regression
Ahmet Baha reported issue #518 where the allergen filter was returning recipes regardless of selected allergens. After investigation, the root cause was identified: allergen data was being stored at the recipe level in a flat field, while the actual ingredient-level allergen associations were not being queried during filtering. The fix required refactoring the allergen exclusion logic to join through ingredients and their allergen associations. Issue #521 was opened to track the corresponding test additions.

### Expert Dish Genre and Variety Requests
Furkan presented the design for the expert content request workflow. Expert users should be able to request new dish genres and varieties to be added to the platform, which the admin then reviews and approves. The team aligned on implementing this as two new endpoints: `POST /dish-genres/requests` and `POST /dish-varieties/requests`, with corresponding admin review endpoints. Furkan confirmed the migration and endpoint implementation were in progress (#511) with tests tracked separately (#512).

### Frontend and Mobile Coordination
The team briefly discussed outstanding API contract questions from the frontend and mobile teams. The main open item was confirming the exact Accept-Language header format and fallback behavior when a translation is unavailable. The team agreed that English (en) will always be the fallback and that partial translations (where only some fields are translated) should return the English value for untranslated fields rather than null.

## Decisions Taken
- Accept-Language header will be the single standard mechanism for language selection across all backend endpoints
- English (en) is the canonical fallback when a requested language translation is unavailable
- Tool translations will be added via a new migration; the translation service will be extended accordingly
- Allergen filtering will be refactored to derive exclusions from ingredient-level allergen associations, not recipe-level fields
- Expert genre and variety request endpoints will follow the same approval workflow as the existing expert user request flow
- All new endpoints and behavior changes must be accompanied by tests before merge

## Action Items
- [ ] Implement Accept-Language header parsing utility in `src/utils/i18n.ts`
- [ ] Update static resource routes (genres, varieties, tools, units) to use the language utility
- [ ] Write migration `008_recipe_tool_translations.sql` and extend the translation service for tools
- [ ] Fix ingredient `name_en` data issue and add auto-translation fallback logic
- [ ] Refactor allergen filter to join through ingredient allergen associations
- [ ] Add tests for allergen filter fix (issue #521)
- [ ] Implement expert dish genre and variety request endpoints (issue #511)
- [ ] Add tests for genre and variety request endpoints (issue #512)
- [ ] Extend discovery search to match on both authored and translated recipe titles (issue #581)
- [ ] Document updated endpoint behavior (language fallback, header format) in the Backend API Specification wiki page