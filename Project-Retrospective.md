# Project Retrospective

**Project:** Roots & Recipes — Cross-generational Recipe & Food Heritage Platform  
**Team:** bounswe2026group10 (CMPE 354, Bogazici University)  
**Period:** Beginning of Spring 2026 semester through MVP Milestone (April 2026)  
**Date of retrospective:** 2026-04-16

---

## 1. Overview

Over the course of the semester, the team built and delivered the MVP of **Roots & Recipes**, a platform for preserving and sharing culinary heritage across generations. The project spans three application surfaces — a Node.js/Express backend, a React web frontend, and a React Native (Expo) mobile app — all written in TypeScript.

By the MVP deadline the team had:
- Closed **60+ issues** under the MVP Milestone across backend, frontend, mobile, devops, and documentation.
- Made **399 commits** to the repository.
- Delivered a working backend with 12 route modules (auth, recipes, discovery, ingredients, substitutions, dietary-tags, media, parse, tools, units, dish-genres, dish-varieties).
- Shipped functional web and mobile clients with recipe creation, discovery, library, profile, and i18n support.
- Deployed the full stack to DigitalOcean with Docker Compose.

---

## 2. What Went Well

### 2.1 Recipe Parsing and Structured Output
The natural-language recipe parsing pipeline — backed by structured LLM output — proved to be one of the strongest features. Users can paste or type a recipe in free-form text and the system extracts ingredients, quantities, units, tools, and steps into structured data. The structured output approach worked reliably and gave us a clean integration path between the parse endpoint and the recipe creation form.

### 2.2 Ingredient and Tool Selection via Structured Output
Ingredient catalog search and tool selection also benefit from the structured output pattern. The backend returns well-typed, normalized results and both frontends consume them cleanly. This made the create-recipe workflow feel polished despite the complexity of the underlying data model.

### 2.3 Polished UI on Both Platforms
Both the web and mobile apps achieved a visually consistent, pleasant user interface. The web frontend uses Tailwind CSS with design tokens; the mobile app uses NativeWind. Key screens — Home, Discovery, Recipe Detail, Create Recipe wizard, Library, Profile — all function well and look cohesive.

### 2.4 Recipe Lifecycle (Draft, Publish, Edit, Delete)
The full recipe lifecycle works end-to-end: users can create drafts, save incrementally, publish, edit published recipes, and delete. This was a high-risk area given the multi-step wizard and complex data model (ingredients, steps, tools, media, story), and the team delivered it robustly.

### 2.5 Team Structure and Division of Work
The team organized itself into clear backend, frontend, and mobile sub-teams. This structure was effective: issues were labeled by area, branches followed the `<area>/<type>_<description>` convention, and PRs required cross-review. The parallel workstreams allowed the team to ship across all three surfaces simultaneously. Contributors were spread across all areas with 7+ active committers throughout the semester.

### 2.6 Domain Model: Genre → Variety → Recipe Hierarchy
The dish hierarchy (DishGenre → DishVariety → Recipe) was a well-considered architectural decision. It gives users a natural way to browse food categories, discover regional varieties, and see community and cultural recipes under each variety. The backend supports this hierarchy cleanly and both frontends render it intuitively (bento grids, breadcrumbs).

### 2.7 Comprehensive Backend Test Coverage
The backend team consistently wrote unit tests alongside feature development. Nearly every endpoint has a corresponding test issue and implementation — recipe listing, recipe detail, star rating, search, dietary tags, ingredient filtering, substitutions, recipe scaling, and more. This discipline caught bugs early and gave confidence during integration.

### 2.8 Internationalization (i18n) Foundation
Both mobile and frontend have i18n infrastructure in place (i18next) with English and Turkish locale files. The mobile team completed a thorough pass translating most screens — welcome, login, register, home, search, profile, and the create-recipe wizard.

### 2.9 DevOps and Deployment
Docker Compose configuration for backend and frontend, CI workflows for mobile APK builds, and DigitalOcean deployment were completed. The team split Vite environment configs for dev vs. production API URLs, which simplified the transition from local development to the deployed environment.

---

## 3. What Went Badly / Unexpected Challenges

### 3.1 Allergen and Dietary Filter Implementation (Frontend & Mobile)
Filtering by allergen and dietary preferences is partially implemented but not fully functional on either the web or mobile client. The backend stores and serves dietary/allergen tags, but the frontend filter UI does not correctly wire these into discovery queries. This is a core feature for the target user base (people with food allergies or cultural dietary restrictions) and its incomplete state is a significant gap.

### 3.2 UI Flicker on Mobile Create Recipe Page
The mobile create-recipe wizard exhibits a visible flicker/re-render issue. This appears to be related to state management in `RecipeFormContext` causing unnecessary re-renders as the user navigates between the four wizard steps. It degrades the user experience on what should be a flagship flow.

### 3.3 Incomplete Recipe Translation (Mobile & Frontend)
While the i18n infrastructure is in place, the actual recipe content (titles, stories, ingredient names, step descriptions) is not being translated. The backend has an automated translation endpoint, but the frontend and mobile clients do not yet consume it fully. User-facing strings in locale files are translated, but dynamic content from the database is not.

### 3.4 Missing Cultural Occasion Tags (Funerals, Holidays, Weddings, Festivals)
Recipes currently lack a way to represent their cultural occasion context. A recipe for *aşure* (Noah's pudding) should be taggable as a Muharram/Ashura tradition; a *lokma* recipe should be associable with funerals or celebrations. Without cultural occasion tags, the "heritage" dimension of the platform is underrepresented. The team plans to introduce grouped occasion/event tags to address this.

### 3.5 Refresh Token Flow is Unreliable
The 401 interceptor and automatic token refresh (issue #226) was implemented, but users still get unexpectedly kicked out of their sessions after some time. The refresh token rotation or expiry timing appears to have edge cases that cause authentication failures. This creates a frustrating UX, especially during long recipe-creation sessions.

### 3.6 Ingredient Substitution Not Fully Functional
The substitution endpoint exists and has tests, but the end-to-end flow — suggesting substitutions during recipe creation or when viewing a recipe — is not fully wired up. The feature is partially implemented but not yet useful to end users.

### 3.7 Location API Architecture Mistake
An early architectural decision connected location data (country, city, district) directly to recipes rather than modeling locations as a standalone entity. This made location-based filtering impractical at first because there was no way to query or enumerate available locations independently. The team had to refactor this (issues #300, #301, #305) — removing the legacy region field from dish varieties and adding proper location fields to recipes with separate filter parameters. This cost development time that could have been avoided with better upfront data modeling.

---

## 4. Lessons Learned

| # | Lesson | Context |
|---|--------|---------|
| 1 | **Model entities independently before linking them.** | The location/region mistake taught us that filtering dimensions (locations, occasions, dietary tags) should be first-class entities with their own CRUD, not just columns on another table. |
| 2 | **Test the full auth lifecycle under real timing conditions.** | Unit tests for login/refresh passed, but the actual token expiry behavior in production-like conditions was never tested end-to-end, leading to the session-kick bug. |
| 3 | **i18n for dynamic content requires a different strategy than static strings.** | Translating UI labels via locale files is straightforward; translating user-generated recipe content requires backend translation pipelines and caching — a fundamentally different problem. |
| 4 | **Structured output from LLMs is a powerful pattern.** | Recipe parsing, ingredient matching, and tool selection all benefited from asking the model for structured JSON output. This pattern should be extended to new features (voice entry, cultural tagging). |
| 5 | **Sub-team structure works when conventions are clear.** | Branch naming, issue labeling, and PR templates kept three parallel workstreams from colliding. Invest in conventions early — they pay off throughout the project. |
| 6 | **UI polish matters but must not hide functional gaps.** | Both clients look good, but some features (allergen filtering, substitutions) have attractive UI with incomplete backend wiring. "Looks done" is not "is done." |
| 7 | **Plan cultural/domain features early.** | The absence of occasion/event tags is a gap that affects the project's identity. Domain-specific features like cultural context should be designed in the first iteration, not deferred. |

---

## 5. Action Items for Next Phase

| Priority | Action | Owner |
|----------|--------|-------|
| High | Fix allergen and dietary filtering end-to-end (backend → frontend → mobile) | Frontend + Mobile teams |
| High | Resolve refresh token reliability; add integration test for token lifecycle | Backend team |
| High | Add cultural occasion/event tag system (grouped tags: funerals, holidays, weddings, festivals, religious events) | Backend + All |
| Medium | Fix mobile create-recipe flicker (optimize RecipeFormContext re-renders) | Mobile team |
| Medium | Wire up recipe content translation from backend translation endpoint | Frontend + Mobile teams |
| Medium | Implement video annotation model and API endpoints | Backend team |
| Medium | Complete ingredient substitution flow (suggestions in recipe detail view) | Full stack |
| Lower | Integrate STT model for voice recipe entry | Backend + Mobile teams |
| Lower | Refactor location to a standalone entity if current approach proves limiting at scale | Backend team |

---

## 6. MVP Milestone by the Numbers

| Metric | Value |
|--------|-------|
| Issues closed (MVP Milestone) | 60+ |
| Total commits (semester) | 399 |
| Active contributors | 7 |
| Supported languages | 2 (EN, TR) |
---

## 7. Team Sentiment

Overall, we are satisfied with what we achieved. Building three application surfaces — backend, web, and mobile — in a single semester was ambitious, and we managed to deliver a functional MVP across all of them. We are proud of our domain model (genre → variety → recipe); it feels right and gives us a solid foundation to build on. The structured output pattern we used for recipe parsing was a real highlight for us.

Our main frustrations are around features that are "almost there" but not fully wired up — allergen filters, substitutions, and recipe translations all have pieces in place but aren't end-to-end yet. The refresh token bug that kicks users out of their sessions is also something that bothers us, especially since it hits hardest during long recipe-creation flows. The location API mistake was a tough lesson; we spent real development time refactoring something that better upfront modeling would have prevented.

Going forward, we are aligned on prioritizing the cultural dimension of our platform (occasion tags, heritage stories) and reliability (auth, filtering) over adding net-new features. We want to make what we have actually work well before we expand scope.
