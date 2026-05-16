# Final Demo Notes — Roots & Recipes (Final Milestone)

**Date:** 2026-05-14  
**Duration:** ~12 min (10 min demo + 2 min Q&A)  
**Note-taker:** Yüksel Ege Boyacı

---

## 0:00–0:30 — Introduction (Baha, slides)

- Platform introduced as cross-generational food heritage platform, not a plain recipe app.
- Emphasized the new addition for the final milestone: Scenario 4 (Deniz persona) — cross-cultural discovery across Japan and Turkey.
- Slide noted that Deniz is already authenticated on both web and mobile (no live login during demo).

---

## 0:30–4:45 — Cultural Discovery on Web (Hikmet narrating, Berkay on keyboard)

- **Region filter set to Japan:** Mochitsuki appeared under the "Social Gathering" cultural tag. Tag chip on recipe detail correctly showed "Social Gathering / Mochitsuki." Tag label rendered in English with TR fallback visible on hover (confirmed EN/TR toggle works).
- **Region switched to Turkey:** "Sıra Gecesi" tag appeared; Çiğ Köfte recipe (Hikmet Can, 4.8★) listed under it. Cross-cultural relation banner ("Also associated with: Mochitsuki / Japan") visible on the detail page — evaluators reacted positively to this.
- **Cascade filter:** Genre → Variety dropdowns narrowed correctly as region changed; no stale items from the previous region remained.
- **Bidirectional navigation:** Clicking the heritage tag from the recipe detail navigated to the cultural-tag overview page and back — worked without a full reload.
- **Ingredient substitution:** Cumin → black pepper substitution suggestion loaded within ~1 s.
- **Language switch (EN → TR):** All visible labels switched; recipe title and tag names rendered in Turkish. Switched back to EN before handing off to mobile.
- One minor visual stutter noticed when the region filter was cleared (dropdown flashed empty for ~0.2 s before repopulating).

---

## 4:45–5:00 — Transition (Baha)

- Baha explained cross-device continuity: Deniz is now picking up on mobile with the same account, the Çiğ Köfte recipe already saved to her library from the web session.

---

## 5:00–8:45 — Cook & Engage on Mobile (Baran narrating, Yunus on device)

- **Library → Recipe Detail:** Saved recipe opened from Library tab; favorite heart already filled (state synced from web session).
- **Cooking Mode:** Step-by-step mode launched; video sought to the correct timestamp on each Next/Previous tap. Video playback was smooth on the demo device (Pixel 6a).
- **Serving size adjustment:** ×2 applied; ingredient quantities updated inline.
- **Allergen info:** Allergen chips (sesame, gluten) visible on the detail page; no allergen profile set for Deniz so no exclusion filter was active — noted by an evaluator, explained that the allergen profile lives in Settings.
- **Comment + Rating:** 5-star rating submitted, then comment posted. The `RATING_REQUIRED` guard was not triggered (rating had already been submitted), so the flow went straight to comment box — worked correctly.
- **Language switch (TR → EN):** Switched mid-session in Settings; recipe title and step text re-rendered in English without navigating back.

---

## 8:45–9:30 — Wrap-up (Baha, slides)

- Highlighted four key improvements over MVP: structural cultural taxonomy, bidirectional navigation, cross-cultural correlation, cross-device continuity.

---

## Q&A (9:30–11:30)

| Question | Answer given |
|----------|-------------|
| "How are cultural tags moderated — can anyone add them?" | Community users can propose tags; admin reviews and approves before they become visible. |
| "The cross-cultural link between Mochitsuki and Çiğ Köfte — is that manually curated or algorithmic?" | Currently manually curated via the shared "Social Gathering" tag; automatic suggestion based on tag co-occurrence is a possible extension. |
| "Is there a way to explore all recipes under a cultural theme across all regions at once?" | Not in the current release; discovery filters by one region at a time. Multi-region view or a heritage timeline is on the backlog. |
| "Does the substitution engine know about allergens?" | Not yet — substitution suggestions don't currently filter out the user's allergens. Flagged as a known gap. |
