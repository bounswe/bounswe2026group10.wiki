## 1. Overview

This document describes the testing strategy and user acceptance criteria for the **Cross-Generational Recipe & Food Heritage Platform**. The plan covers both the **MVP (due 7 April 2026)** and the **Final Milestone (due 14 May 2026)**, with the primary focus on ensuring that the MVP delivers a correct, usable, and reliable product.

---

## 2. Testing Strategy

1. Testing Conventions
To maintain clear tracking of our testing efforts, we use the following issue-tracking conventions in our project board:

Labels: We utilize two primary labels for our testing issues:

test_unit

test_integration

Issue Structure: Every issue with implementation tag under MVP milestone represents a collection of core functionalities/features related to each other. These main issues' descriptions clearly define features (where each one has a sub-issue related to it) that needs to be completed to close the issue. For each feature an issue with label test_unit should be created after the implementation of correponding unit tests.
Before closing the main issue that contains sub issues with sub features at least single integration test should be written with a corresponding sub issue with label test_integration

For each main issue:
1. Unit Test for each sub feature
2. Integration Test for the main issue

---

## 3. User Acceptance Criteria

The following criteria define what the MVP must deliver from a **user perspective**. Each criterion is a testable statement derived from the scenario-based issues under the MVP Milestone. The MVP is considered acceptable only when **all** criteria below pass.

### Scenario 1 — Recipe Creation & Publishing

| # | Acceptance Criteria | Source |
|---|---|---|
| 1.1 | A Cook or Expert user can access a "Create New Recipe" action from the main navigation | [#120](https://github.com/bounswe/bounswe2026group10/issues/120) |
| 1.2 | The recipe creation form includes fields for title, story/history, and a free-text narrative input | [#120](https://github.com/bounswe/bounswe2026group10/issues/120) |
| 1.3 | A Learner user is blocked from accessing recipe creation features | [#120](https://github.com/bounswe/bounswe2026group10/issues/120) |
| 1.4 | A Cook can create community recipes; an Expert can create both community and cultural recipes | [#120](https://github.com/bounswe/bounswe2026group10/issues/120) |
| 1.5 | The user can publish a completed recipe to the public archive | [#120](https://github.com/bounswe/bounswe2026group10/issues/120) |
| 1.6 | The user can upload images (dish photos) and videos (technique videos) during recipe creation | [#121](https://github.com/bounswe/bounswe2026group10/issues/121) |
| 1.7 | Uploaded media is stored, linked to the recipe, and viewable after publishing | [#121](https://github.com/bounswe/bounswe2026group10/issues/121) |
| 1.8 | The system parses free-text recipe input and extracts structured ingredients (with quantities), tools, and step-by-step instructions | [#122](https://github.com/bounswe/bounswe2026group10/issues/122) |
| 1.9 | Informal/traditional measurements (e.g., "a handful", "a tea glass") are converted to standard formal units | [#123](https://github.com/bounswe/bounswe2026group10/issues/123) |
| 1.10 | Dietary and allergen tags (e.g., "Halal", "Contains Gluten") are available as selectable options during recipe creation | [#124](https://github.com/bounswe/bounswe2026group10/issues/124) |
| 1.11 | Selected tags are stored with the recipe and available to the filtering/search system | [#124](https://github.com/bounswe/bounswe2026group10/issues/124) |
| 1.12 | When a recipe is saved/published, the system automatically generates translations into supported languages | [#125](https://github.com/bounswe/bounswe2026group10/issues/125) |
| 1.13 | Published recipes are viewable in multiple supported languages by other users | [#125](https://github.com/bounswe/bounswe2026group10/issues/125) |

### Scenario 2 — Recipe Search, Filtering & Feedback

| # | Acceptance Criteria | Source |
|---|---|---|
| 2.1 | A search bar is present on the main/discovery page | [#117](https://github.com/bounswe/bounswe2026group10/issues/117) |
| 2.2 | Typing a dish name returns relevant matching results | [#117](https://github.com/bounswe/bounswe2026group10/issues/117) |
| 2.3 | The user can enter/select ingredients they have available | [#118](https://github.com/bounswe/bounswe2026group10/issues/118) |
| 2.4 | The system filters the recipe list to show only recipes makeable with the selected ingredients | [#118](https://github.com/bounswe/bounswe2026group10/issues/118) |
| 2.5 | Filter updates happen dynamically without a full page reload | [#118](https://github.com/bounswe/bounswe2026group10/issues/118) |
| 2.6 | Removing or changing ingredient selections re-updates the list accordingly | [#118](https://github.com/bounswe/bounswe2026group10/issues/118) |
| 2.7 | An authenticated user can submit a star rating on a recipe | [#119](https://github.com/bounswe/bounswe2026group10/issues/119) |
| 2.8 | The recipe's community rating is recalculated and displayed after submission | [#119](https://github.com/bounswe/bounswe2026group10/issues/119) |

### Scenario 3 — Recipe Discovery, Viewing & Interaction

| # | Acceptance Criteria | Source |
|---|---|---|
| 3.1 | A user can register a new account and log in | [#111](https://github.com/bounswe/bounswe2026group10/issues/111) |
| 3.2 | An authenticated session persists across navigation (no re-login required) | [#111](https://github.com/bounswe/bounswe2026group10/issues/111) |
| 3.3 | Learner, Cook, and Expert roles exist and are enforced on both frontend and backend | [#111](https://github.com/bounswe/bounswe2026group10/issues/111) |
| 3.4 | The user can select a cuisine region and the system displays dishes from that region | [#112](https://github.com/bounswe/bounswe2026group10/issues/112) |
| 3.5 | The user can add allergens to a filter and the system dynamically excludes dishes containing those allergens | [#112](https://github.com/bounswe/bounswe2026group10/issues/112) |
| 3.6 | Dishes are organized into a Genre → Variety → Recipe hierarchy and are navigable as such | [#112](https://github.com/bounswe/bounswe2026group10/issues/112) |
| 3.7 | All filter changes update results dynamically without full page reload | [#112](https://github.com/bounswe/bounswe2026group10/issues/112) |
| 3.8 | Selecting a dish variety shows a "Community Recipes" section and an "Expert Recipe" listing | [#113](https://github.com/bounswe/bounswe2026group10/issues/113) |
| 3.9 | Community recipes are sorted by rating (highest first) by default | [#113](https://github.com/bounswe/bounswe2026group10/issues/113) |
| 3.10 | The recipe detail page displays ingredients (with quantities), tools, and ordered steps | [#114](https://github.com/bounswe/bounswe2026group10/issues/114) |
| 3.11 | A step-by-step video guide mode presents steps sequentially with accompanying video | [#114](https://github.com/bounswe/bounswe2026group10/issues/114) |
| 3.12 | The contributor's personal story/background is displayed on the recipe detail page | [#114](https://github.com/bounswe/bounswe2026group10/issues/114) |
| 3.13 | A serving size control is visible on the recipe detail page with the contributor's default serving size | [#115](https://github.com/bounswe/bounswe2026group10/issues/115) |
| 3.14 | Changing the serving size dynamically recalculates all ingredient quantities proportionally (no page reload) | [#115](https://github.com/bounswe/bounswe2026group10/issues/115) |
| 3.15 | Clicking an ingredient shows suggested substitutes based on the ingredient ontology | [#116](https://github.com/bounswe/bounswe2026group10/issues/116) |
| 3.16 | Selecting a substitute updates the ingredient list on the page | [#116](https://github.com/bounswe/bounswe2026group10/issues/116) |