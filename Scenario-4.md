# Discovering Recipes by Cultural Event

## User Profile

| | |
|---|---|
| 🍲 | **Deniz Aydın** <br> Curious Home Cook <br> Female / 29 years old <br> Marketing professional living in Istanbul, Turkey <br> Loves learning about food traditions across cultures <br> Registered user of the platform with the **Learner** role |

---

## Goals

- Wants to explore recipes from other cultures and discover what occasions they are tied to.
- Wants to find recipes from her own region (Turkey) that mirror cultural events she has seen elsewhere.
- Wants the navigator to let her filter by **cultural event tags** (e.g. *Wedding*, *Social Gathering*, *Sıra Gecesi*) in addition to region.
- Wants the story of each recipe to explain the cultural context behind the event.

---

## Pre-Conditions

- Deniz is logged in to the platform as a **Learner**.
- Recipes on the platform have been tagged with curated **cultural-event tags** (e.g. Mochitsuki is tagged *Social Gathering*; a Çiğ Köfte recipe is tagged *Sıra Gecesi* and *Social Gathering*).
- The cultural-tag taxonomy supports region-scoping — picking *Japan* surfaces Japan-relevant tags; picking *Turkey* surfaces Turkey-relevant ones.
- The system supports cascade filtering: filtering by a cultural tag returns matching **recipes**, every **dish variety** with at least one such recipe, and every **dish genre** with at least one such variety.

---

## Main Flow

- Deniz opens the application and navigates to the **Search & Browse** screen.
- She opens the filter sheet and sets **Region = Japan**, then applies.
- The system shows Japanese dish varieties; Deniz taps **Mochitsuki**.
- The system displays the Mochitsuki dish-variety detail; she taps the featured recipe.
- The system displays the Mochitsuki recipe; Deniz scrolls to the **Story** section.
- Below the story, she sees a row of cultural-tag chips; the **Social Gathering** chip catches her eye.
- Deniz returns to the navigator and reopens the filter sheet.
- She changes **Region** from *Japan* to **Turkey**.
- The cultural-tag chip list **re-renders** to show only Turkey-scoped tags plus global tags.
- Deniz selects the **Social Gathering** tag and applies the filter.
- The system performs the cascade match and shows results: **Stews / Salads** genres surface, with **Çiğ Köfte** as a dish variety and a recipe **"Çiğ Köfte for Sıra Gecesi"** at the top.
- Deniz opens the recipe; she sees the **Sıra Gecesi** and **Social Gathering** chips beneath the story.
- She reads the story and learns that *sıra gecesi* is a Şanlıurfa tradition where friends take turns hosting evenings of folk music, conversation, and food — with çiğ köfte as the centrepiece.

---

## Criteria

### Functional Requirements

* The user shall be able to filter recipes by **cultural event tag** in the search filter sheet.
* The cultural-tag chip list shall **re-render to be region-scoped** whenever the region filter changes.
* The system shall apply a **cascade rule**: filtering by tag *X* returns every recipe with tag *X*, every dish variety with at least one such recipe, and every dish genre with at least one such variety.
* Recipe Detail shall render selected cultural-tag chips below the **Story** section.
* Tapping a cultural-tag chip in the Story shall open the navigator pre-filtered by that tag and the recipe's region.
* The cultural-tag taxonomy shall be **curated and translatable** (no free-form input in v1).
* Cultural recipes shall require **at least one cultural tag** at creation time.

### Non-Functional Requirements

* Filter results shall update without a full page reload.
* Tag labels shall be available in all supported locales (EN/TR for v1).

---