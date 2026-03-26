## 1. Overview

This document describes the testing strategy and user acceptance criteria for the **Cross-Generational Recipe & Food Heritage Platform**. The plan covers both the **MVP (due 7 April 2026)** and the **Final Milestone (due 14 May 2026)**, with the primary focus on ensuring that the MVP delivers a correct, usable, and reliable product.

---

## 2. Testing Strategy

### 2.1 Unit Testing

**Scope:** Individual functions, utility helpers, and isolated business logic on both backend and frontend.

**Backend:**
- Test authentication logic (registration validation, token generation, password hashing).
- Test recipe CRUD operations in isolation (creation validation, publish rules, role-based access).
- Test serving size recalculation logic (proportional scaling of ingredient quantities).
- Test search and filtering query builders (allergen exclusion, region filtering, ingredient matching).
- Test rating aggregation (average score computation after new ratings).

**Frontend:**
- Test UI utility functions (form validation, input sanitization).
- Test state management logic (recipe form state, auth state transitions).
- Test component rendering with various props (recipe card with/without image, empty states).

**Tools:** Jest (backend + frontend), React Testing Library (frontend components).

### 2.2 Integration Testing

**Scope:** Interactions between modules and between frontend and backend through the API.

- Test full authentication flow: register → login → access protected endpoint → logout.
- Test recipe lifecycle: create draft → add ingredients/steps → publish → view as another user.
- Test rating and comment flow: authenticate → rate a recipe → verify average updates → post a comment → verify comment appears.
- Test search integration: create recipes with specific attributes → search/filter → verify correct results returned.
- Test profile update flow: update profile fields → verify changes reflected in `/profiles/me` and public profile.
- Test authorization rules: learner attempting to create a recipe returns 403, cook attempting to create a cultural recipe returns 403.

**Tools:** Supertest (API integration tests), Playwright or Cypress (end-to-end frontend tests).

### 2.3 API Testing

**Scope:** Verify that every MVP API endpoint conforms to the Backend API Specification.

- Validate response envelope format (`success`, `data`, `error` fields) for all endpoints.
- Validate correct HTTP status codes (201 for creation, 204 for deletion, 400/401/403/404 for errors).
- Validate pagination structure on list endpoints (`page`, `limit`, `totalItems`, `totalPages`).
- Validate request body validation (missing required fields, invalid types, boundary values).
- Validate authentication enforcement (requests without token to protected endpoints return 401).

**Endpoints to cover in MVP:**
- `POST /auth/register`, `POST /auth/login`, `POST /auth/logout`, `POST /auth/refresh`, `GET /auth/me`
- `GET /profiles/me`, `PATCH /profiles/me`, `GET /profiles/:userId`
- `GET /dish-genres`, `GET /dish-varieties`, `GET /dish-varieties/:id`
- `POST /recipes`, `GET /recipes`, `GET /recipes/:id`, `PATCH /recipes/:id`, `DELETE /recipes/:id`, `POST /recipes/:id/publish`
- `POST /recipes/:id/recalculate-servings`
- `GET /ingredients`, `GET /ingredients/:id`, `GET /allergens`
- `POST /recipes/:id/ratings`, `GET /recipes/:id/ratings/me`, `DELETE /recipes/:id/ratings/me`
- `GET /recipes/:id/comments`, `POST /recipes/:id/comments`, `PATCH /comments/:commentId`, `DELETE /comments/:commentId`
- `POST /media/upload`, `POST /recipes/:id/media`, `GET /recipes/:id/media`, `DELETE /recipes/:id/media/:mediaId`
- `GET /discovery/recipes`
- `GET /health`, `GET /meta/regions`

**Tools:** Postman collections (manual + automated via Newman), Supertest (automated in CI).

### 2.4 Mock Data Strategy

Since the platform will not have real user data at MVP launch, we will use a seeded mock dataset for testing and demos:

- **Users:** At least 3 mock users (one per role: learner, cook, expert) with pre-populated profiles.
- **Recipes:** At least 10 sample recipes across different dish genres and regions, including both published and draft recipes.
- **Ingredients & Allergens:** Pre-seeded ingredient list with allergen associations.
- **Dish Genres & Varieties:** Pre-seeded categories (e.g., Soup, Salad, Dessert) with dish varieties (e.g., Lentil Soup, Caesar Salad).
- **Ratings & Comments:** Sample ratings and comments distributed across recipes.

Mock data will be loaded via a database seed script that runs in the test and staging environments.

### 2.5 End-to-End (E2E) Testing

**Scope:** Simulate real user journeys through the full application stack.

- A new user registers, logs in, browses recipes, views a recipe detail page, and leaves a rating and comment.
- A cook registers, creates a recipe draft, adds ingredients and steps, publishes it, and verifies it appears in the listing.
- A user searches for recipes by ingredient, filters by allergen, and sorts by rating.

**Tools:** Playwright (preferred) or Cypress.

### 2.6 CI/CD Integration

All tests will be integrated into the GitHub Actions pipeline:
- Unit tests and API tests run on every push and pull request.
- E2E tests run on merges to the `main` and `develop` branches.
- Build and lint checks run on every push.
- Test results are reported in pull request checks.

---

## 3. Test Plan Coverage — User Acceptance Criteria

This section defines the **user acceptance criteria** for the MVP. These criteria describe what the system must do correctly from a user's perspective to be considered acceptable. Each criterion maps to one or more MVP features and will be validated through the testing strategies described above.

### 3.1 User Management

| ID | Acceptance Criterion | Validation Method |
|----|----------------------|-------------------|
| UAC-1 | A new user can register with email, password, username, and role selection (learner/cook/expert). | E2E test, API test |
| UAC-2 | A registered user can log in with valid credentials and receive an access token. | E2E test, API test |
| UAC-3 | An authenticated session persists across page refreshes without requiring re-login. | E2E test |
| UAC-4 | A user can view and update their own profile (username, region, bio, avatar). | E2E test, API test |
| UAC-5 | A user can view another user's public profile (without email). | API test |
| UAC-6 | Invalid registration attempts (duplicate email, short password) return clear error messages. | API test |

### 3.2 Recipe Viewing

| ID | Acceptance Criterion | Validation Method |
|----|----------------------|-------------------|
| UAC-7 | Any user (including unauthenticated) can browse a list of published recipes. | E2E test |
| UAC-8 | A recipe detail page displays title, ingredients (with quantities and units), preparation steps, tools, optional story, and optional video link. | E2E test |
| UAC-9 | Recipes can be sorted by average rating and by recency. | E2E test, API test |
| UAC-10 | The recipe listing correctly shows average rating, rating count, and comment count. | API test |

### 3.3 Recipe Creation

| ID | Acceptance Criterion | Validation Method |
|----|----------------------|-------------------|
| UAC-11 | A cook or expert can create a new recipe with title, ingredients, steps, and optional fields. | E2E test, API test |
| UAC-12 | A recipe can be saved as a draft before publishing. | API test |
| UAC-13 | A draft recipe is only visible to its creator. | API test (verify 404 for other users) |
| UAC-14 | Publishing a recipe requires at least one ingredient and one step. | API test (verify 400 for incomplete recipe) |
| UAC-15 | A learner cannot create recipes (receives 403 Forbidden). | API test |
| UAC-16 | Only experts can create cultural recipes; cooks attempting it receive 403. | API test |

### 3.4 Search & Filtering

| ID | Acceptance Criterion | Validation Method |
|----|----------------------|-------------------|
| UAC-17 | A user can search recipes by dish name (partial text match). | E2E test, API test |
| UAC-18 | A user can search/filter recipes by ingredient. | API test |
| UAC-19 | A user can filter recipes to exclude specific allergens. | API test |
| UAC-20 | A user can filter recipes by region. | API test |
| UAC-21 | Search results are paginated and follow the standard pagination format. | API test |

### 3.5 Recipe Interaction (Ratings & Comments)

| ID | Acceptance Criterion | Validation Method |
|----|----------------------|-------------------|
| UAC-22 | An authenticated user can rate a recipe (1–5 score). | E2E test, API test |
| UAC-23 | A user can only have one rating per recipe; re-rating updates the existing score. | API test |
| UAC-24 | A user cannot rate their own recipe. | API test (verify 403) |
| UAC-25 | The recipe's average rating updates after a new rating is submitted. | Integration test |
| UAC-26 | An authenticated user can post a comment on a recipe. | E2E test, API test |
| UAC-27 | A user can edit or delete their own comments. | API test |
| UAC-28 | Comments are displayed in chronological order with pagination. | API test |

### 3.6 Serving Size Adjustment

| ID | Acceptance Criterion | Validation Method |
|----|----------------------|-------------------|
| UAC-29 | A user can request recalculated ingredient quantities for a different serving size. | API test |
| UAC-30 | Ingredient quantities scale proportionally (e.g., halving servings halves all quantities). | Unit test, API test |

### 3.7 Media

| ID | Acceptance Criterion | Validation Method |
|----|----------------------|-------------------|
| UAC-31 | A recipe creator can upload images (JPEG, PNG, WebP up to 10MB) to their recipe. | API test |
| UAC-32 | Uploaded media is visible on the recipe detail page. | E2E test |
| UAC-33 | A recipe creator can remove media from their recipe. | API test |

### 3.8 Accessibility & UI

| ID | Acceptance Criterion | Validation Method |
|----|----------------------|-------------------|
| UAC-34 | The UI is responsive and works on mobile, tablet, and desktop viewports. | Manual testing, E2E test with different viewports |
| UAC-35 | Text is large and readable; navigation is clear for older users. | Manual usability testing |
| UAC-36 | The UI supports keyboard navigation for core flows (login, browse, view recipe). | Manual testing |

### 3.9 Infrastructure

| ID | Acceptance Criterion | Validation Method |
|----|----------------------|-------------------|
| UAC-37 | The `GET /health` endpoint returns `{"status": "ok"}` on the deployed environment. | Automated health check |
| UAC-38 | The CI/CD pipeline runs linting and tests on every push. | Verify via GitHub Actions logs |
| UAC-39 | The application is deployable via Docker Compose. | DevOps verification |

---

## 4. Scenarios for User Acceptance Testing

The following scenarios combine multiple acceptance criteria into realistic user journeys. These will be used for manual and automated E2E testing:

### Scenario A: New User Discovers and Interacts with a Recipe
1. User opens the homepage and sees a list of published recipes (UAC-7).
2. User registers a new account as a learner (UAC-1).
3. User logs in (UAC-2).
4. User searches for "lentil soup" (UAC-17).
5. User filters results to exclude "gluten" allergen (UAC-19).
6. User clicks on a recipe and sees full details (UAC-8).
7. User adjusts serving size from 4 to 2 and sees updated quantities (UAC-29, UAC-30).
8. User rates the recipe 4 out of 5 (UAC-22).
9. User writes a comment (UAC-26).
10. User refreshes the page and remains logged in (UAC-3).

### Scenario B: Cook Creates and Publishes a Recipe
1. User registers as a cook (UAC-1).
2. User creates a new recipe draft with title and ingredients (UAC-11, UAC-12).
3. User saves the draft and comes back later to add steps.
4. User attempts to publish without steps — receives an error (UAC-14).
5. User adds steps and publishes successfully.
6. User verifies the recipe appears in the public listing (UAC-7).
7. User uploads an image to the recipe (UAC-31).
8. Another user views the recipe and sees the image (UAC-32).

### Scenario C: Role-Based Access Control
1. A learner attempts to create a recipe — receives 403 (UAC-15).
2. A cook attempts to create a cultural recipe — receives 403 (UAC-16).
3. An expert creates a cultural recipe — succeeds (UAC-11, UAC-16 inverse).
4. A user attempts to rate their own recipe — receives 403 (UAC-24).
5. A user attempts to edit another user's comment — receives 403 (UAC-27 inverse).

---

## 5. Final Milestone Testing Extensions

For the Final Milestone, the test plan will be extended to cover:

- **Recipe Parsing Tests:** Validate that free-form text and voice input produce correctly structured recipe drafts.
- **Normalization Tests:** Verify that informal measurements are converted to standard units.
- **Translation Tests:** Confirm recipe content is correctly translated to supported languages.
- **Ingredient Substitution Tests:** Validate substitution suggestions and recipe ingredient replacement.
- **Mentorship & Messaging Tests:** Test the full mentorship request lifecycle and conversation messaging.
- **Notification Tests:** Verify notifications are generated for follows, comments, ratings, and mentorship requests.
- **Social (Follow) Tests:** Test follow/unfollow and follower/following list retrieval.
- **Performance Tests:** Load testing to ensure the platform handles concurrent users under expected load.

---

## 6. Summary

| Testing Layer | MVP Coverage | Tools |
|---------------|-------------|-------|
| Unit Testing | Auth logic, recipe validation, serving calculation, rating aggregation | Jest |
| Integration Testing | Full auth flow, recipe lifecycle, rating+comment flow, search flow | Supertest, Jest |
| API Testing | All 30+ MVP endpoints against spec | Postman/Newman, Supertest |
| E2E Testing | 3 core user scenarios (discovery, creation, RBAC) | Playwright |
| Mock Data | Seeded dataset (3 users, 10 recipes, genres, allergens) | Database seed script |
| CI/CD | All tests in GitHub Actions pipeline | GitHub Actions |
| Manual Testing | Accessibility, usability for older users | Manual with checklist |
