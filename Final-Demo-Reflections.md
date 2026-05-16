# Final Demo Reflections — Roots & Recipes (Final Milestone)

**Date:** 2026-05-14  
**Compiled by:** bounswe2026group10

---

## What Went Well

### Recipe & Cooking Functionality
The core cooking loop — discovering a recipe, saving it, adjusting serving sizes, and following step-by-step cooking mode with video timestamps — came across as polished and complete. Evaluators did not raise any usability concerns in this area. The ingredient substitution flow, allergen tag display, rating/comment submission, and Library sync all worked without intervention during the live demo, which was the result of careful pre-seeding and rehearsal.

### Platform Architecture & Cross-Device Continuity
The cross-device handoff (web discovery → mobile cooking, same authenticated user, state synced) landed well with the audience. Explaining that Deniz's favorite and saved recipe traveled from the web session to mobile without a second login made the platform feel like a coherent product rather than two separate apps. This was a deliberate structural decision that paid off.

### Multilingual Support
EN/TR language switching mid-session — demonstrated live on both platforms — drew positive reactions. Having recipe titles, step text, tag labels, and UI strings all switch together without a reload made it feel production-ready. The work on `?lang=` injection across every API call and i18next integration was invisible to the evaluators, which is exactly what it should be.

### Cultural Tagging Concept
The idea of linking recipes across cultures via a shared theme ("Social Gathering" connecting Mochitsuki and Çiğ Köfte) resonated with evaluators and captured the platform's core mission. Showing the cross-cultural relation banner on the recipe detail page — and navigating bidirectionally between the recipe and its heritage context — demonstrated that cultural heritage was a structural feature of the data model, not just a label.

---

## What Could Be Improved

### Multi-Culture Simultaneous View
The current discovery model filters by one region at a time. During Q&A it became clear that users want to see recipes from multiple cultural traditions side by side — for example, all dishes associated with a shared theme ("harvest festivals," "new year celebrations") across different countries simultaneously. A multi-region filter or a dedicated cultural-theme overview page would directly address this.

### Cultural Heritage Timeline / Map
The connection between a recipe and its cultural roots currently lives in a tag and a text description. A visual representation — a geographic map showing where a dish tradition exists, or a historical timeline showing how a recipe evolved or migrated across cultures — would significantly deepen the heritage aspect. An interactive map with pins per cultural tag region, or a timeline view showing documented date ranges for a tradition, was mentioned both in Q&A ("The cross-cultural link — is it algorithmic?") and had been identified internally as a backlog item.

### Allergen-Aware Substitution
The substitution engine does not currently filter out the user's allergen profile when suggesting alternatives. This was flagged by an evaluator during Q&A. Since allergen data is now structured (ingredient-level), this is a tractable improvement: filter substitution candidates against the viewer's allergen list before surfacing them.

### Cross-Cultural Exploration Entry Points
There is no dedicated "Explore by Heritage" surface beyond the discovery filter. A heritage landing page — showing cultural themes as cards with geographic coverage, number of associated recipes, and a representative image — would give users an intentional starting point for cultural exploration rather than requiring them to know to set a region filter first.

### Minor UX Gaps Observed During Demo
- Dropdown flicker (~0.2 s) when the region filter is cleared on web; the variety list briefly shows empty before repopulating.
- Allergen profile not active for the demo persona (Deniz) — required an inline explanation during the mobile narration. A visible "no allergen profile set" nudge on the cooking screen would be cleaner.
- Video seek produced a subtle ~0.3 s visual delay before playback resumed on step changes; adding a loading indicator during seek would hide the gap.

---

## Process Reflections

The decision to introduce a brand-new scenario (Scenario 4 / Deniz) rather than revisiting the MVP scenarios was the right call. It forced the team to verify cross-platform continuity end-to-end and gave evaluators something genuinely new to react to.

Pre-seeding production with fixture data (Deniz account, regional taxonomy, Çiğ Köfte recipe with substitutions and video) eliminated the biggest live-demo risk. The one area where live data would have helped is if evaluators had asked to see a tag moderation flow from start to finish; having a second pending tag in the queue at demo time would have made that Q&A answer demonstrable rather than verbal.

For a future milestone, a brief live edit — e.g., proposing a new cultural tag and showing it enter the moderation queue — would make the content-creation and governance story more tangible.
