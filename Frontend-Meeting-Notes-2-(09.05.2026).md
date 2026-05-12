# Frontend Meeting Notes - Week 2 (06.05.2026)

## 📋 Meeting Notes — May 6, 2026

---

## 🎨 FRONTEND

### Recipe Detail Page
- **Allergen tags** will be shown in the tags section alongside cultural and dietary tags
- Location and full taxonomy (genre → variety) was missing; both will be displayed on the recipe detail header
- Video guide modal will be implemented: embedded player with per-step annotations and timestamp seeking

### Create Recipe Page
- Step indicator was showing `x/4` despite the flow having 5 steps → fixed to `x/5`
- Review step was only showing counts for ingredients, tools and steps → full lists will be rendered instead
- Voice input will be wired to the parse-service audio endpoint; transcribed text populates the recipe fields
- Standardized units from the backend will be shown in the review step instead of raw user input

### Discovery Page
- Recipe card type badge ("Cultural" / "Community") was not being translated on Turkish locale → fixed via i18n key
- Discovery filter label "Alerja Kaçın" is grammatically incorrect in Turkish → corrected to proper phrasing
- Filter country/region dropdowns will be populated from `GET /discovery/locations` instead of hardcoded values
- Available ingredients filter input will be added to allow users to filter recipes by what they have at home

### Profile Page
- Draft saving flow will be added: users can publish or delete saved drafts directly from the profile
- "My Suggestions" section will be introduced for expert users to track their submitted content requests

---

## ⚙️ BACKEND (Coordination Items)

### API Contract Clarifications
- Confirmed that `Accept-Language` header returns English fallback when translation is unavailable
- Allergen list will be served from `GET /allergens` as a dynamic list; frontend will stop using hardcoded values
- `GET /discovery/locations` confirmed as the single source for country/region filter options
- Draft endpoints (`GET /users/me/drafts`) confirmed stable for frontend integration

---

## ✅ Action Items Summary

| # | Task | Owner | Priority |
|---|------|-------|----------|
| 1 | Show allergens in tags section on recipe detail page | Yunus | High |
| 2 | Display full location and taxonomy on recipe detail header | Yunus | High |
| 3 | Fix create recipe step indicator (x/4 → x/5) | Yunus | High |
| 4 | Render full ingredient/tool/step lists in create recipe review step | Yunus | High |
| 5 | Fix discovery recipe card type badge i18n | Yunus | High |
| 6 | Fix grammatically broken Turkish allergen filter label | Yunus | High |
| 7 | Refactor discovery filter dropdowns to use `/discovery/locations` | Yunus | Medium |
| 8 | Wire voice input to parse-service audio endpoint | Yunus | High |
| 9 | Implement video guide modal with step annotation player | Yunus | High |
| 10 | Show standardized units in create recipe review step | Berkay | Medium |
| 11 | Add draft management (publish / delete) on profile page | Berkay | High |
| 12 | Add integration tests for service layer | Berkay | Medium |
| 13 | Add unit tests for UI polish batch | Yunus | Medium |