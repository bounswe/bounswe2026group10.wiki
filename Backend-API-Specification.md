# Backend API Specification

This document defines the REST API endpoints for the **Cross-Generational Recipe & Food Heritage Platform**.

All endpoints return JSON. Authenticated endpoints require a valid `Authorization: Bearer <token>` header.

The APIs are divided into two phases:
- **MVP (Minimum Viable Product)** — Due: 7 April 2026
- **Final Milestone** — Due: 14 May 2026

---

## Common Response Envelope

All responses follow this structure:

```json
{
  "success": true,
  "data": { ... },
  "error": null
}
```

Error responses:

```json
{
  "success": false,
  "data": null,
  "error": {
    "code": "VALIDATION_ERROR",
    "message": "Human-readable message"
  }
}
```

## Common HTTP Status Codes

| Code | Meaning |
|------|---------|
| 200  | OK |
| 201  | Created |
| 204  | No Content (successful DELETE) |
| 400  | Bad Request / Validation Error |
| 401  | Unauthorized (missing or invalid token) |
| 403  | Forbidden (insufficient role) |
| 404  | Not Found |
| 409  | Conflict (duplicate resource) |
| 422  | Unprocessable Entity |
| 500  | Internal Server Error |

## Pagination

All list endpoints support pagination via query parameters:

| Param  | Type | Default | Description |
|--------|------|---------|-------------|
| page   | INT  | 1       | Page number (1-indexed) |
| limit  | INT  | 20      | Items per page (max 100) |

Paginated responses include:

```json
{
  "data": [ ... ],
  "pagination": {
    "page": 1,
    "limit": 20,
    "totalItems": 142,
    "totalPages": 8
  }
}
```

---

# MVP API Endpoints

## 1. Authentication

Since the project uses **Supabase Auth**, these endpoints wrap Supabase's built-in auth methods.

---

### POST /auth/register

Register a new user.

**Auth required:** No

**Request Body:**

```json
{
  "email": "string (required, valid email)",
  "password": "string (required, min 8 chars)",
  "username": "string (required, 3-30 chars, unique)",
  "role": "string (required, one of: learner | cook | expert)"
}
```

**Success Response:** `201 Created`

```json
{
  "success": true,
  "data": {
    "userId": "uuid",
    "email": "string",
    "username": "string",
    "role": "string",
    "accessToken": "string",
    "refreshToken": "string"
  }
}
```

**Error Responses:**
- `400` — Invalid input
- `409` — Email or username already exists

---

### POST /auth/login

Login with email and password.

**Auth required:** No

**Request Body:**

```json
{
  "email": "string (required)",
  "password": "string (required)"
}
```

**Success Response:** `200 OK`

```json
{
  "success": true,
  "data": {
    "userId": "uuid",
    "accessToken": "string",
    "refreshToken": "string"
  }
}
```

**Error Responses:**
- `401` — Invalid credentials

---

### POST /auth/logout

Logout and invalidate session.

**Auth required:** Yes

**Request Body:** None

**Success Response:** `204 No Content`

---

### POST /auth/refresh

Refresh an expired access token.

**Auth required:** No

**Request Body:**

```json
{
  "refreshToken": "string (required)"
}
```

**Success Response:** `200 OK`

```json
{
  "success": true,
  "data": {
    "accessToken": "string",
    "refreshToken": "string"
  }
}
```

---

### GET /auth/me

Get current authenticated user.

**Auth required:** Yes

**Success Response:** `200 OK`

```json
{
  "success": true,
  "data": {
    "userId": "uuid",
    "email": "string",
    "username": "string",
    "role": "string",
    "createdAt": "ISO 8601"
  }
}
```

---

## 2. Profiles

---

### GET /profiles/me

Get current user's full profile.

**Auth required:** Yes

**Success Response:** `200 OK`

```json
{
  "success": true,
  "data": {
    "id": "uuid",
    "userId": "uuid",
    "username": "string",
    "role": "learner | cook | expert",
    "region": "string | null",
    "preferredLanguage": "string | null",
    "bio": "string | null",
    "avatarUrl": "string | null",
    "createdAt": "ISO 8601"
  }
}
```

---

### PATCH /profiles/me

Update current user's profile.

**Auth required:** Yes

**Request Body (all fields optional):**

```json
{
  "username": "string (3-30 chars, unique)",
  "region": "string",
  "preferredLanguage": "string (ISO 639-1, e.g. 'en', 'tr')",
  "bio": "string (max 500 chars)",
  "avatarUrl": "string (valid URL)"
}
```

**Success Response:** `200 OK` — returns updated profile object.

**Error Responses:**
- `400` — Validation error
- `409` — Username already taken

---

### GET /profiles/:userId

Get public profile of a user.

**Auth required:** No

**Path Params:** `userId` (UUID)

**Success Response:** `200 OK` — returns public profile fields (no email).

**Error Responses:**
- `404` — User not found

---

## 3. Dish Discovery

---

### GET /dish-genres

List all dish genres (top-level categories).

**Auth required:** No

**Success Response:** `200 OK`

```json
{
  "success": true,
  "data": [
    {
      "id": 1,
      "name": "Soup",
      "description": "string | null",
      "varieties": [
        {
          "id": 1,
          "name": "Traditional Lentil Soup",
          "genre_id": 1
        }
      ]
    }
  ]
}

```

---

### GET /dish-varieties

List dish varieties with optional filters.

**Auth required:** No

**Query Params:**

| Param             | Type   | Description |
|-------------------|--------|-------------|
| genreId           | INT    | Filter by genre |
| region            | STRING | Filter by origin region |
| search            | STRING | Search by name (partial match) |
| excludeAllergenIds| STRING | Comma-separated allergen IDs to exclude |
| ingredientIds     | STRING | Comma-separated ingredient IDs to include |
| page              | INT    | Page number |
| limit             | INT    | Items per page |

**Success Response:** `200 OK` — paginated list of dish varieties.

```json
{
  "success": true,
  "data": [
    {
      "id": 1,
      "genreId": 1,
      "genreName": "Soup",
      "name": "Lentil Soup",
      "region": "Turkey",
      "description": "string"
    }
  ],
  "pagination": { ... }
}
```

---

### GET /dish-varieties/:id

Get details of a specific dish variety, including its recipes summary.

**Auth required:** No

**Path Params:** `id` (INT)

**Success Response:** `200 OK`

```json
{
  "success": true,
  "data": {
    "id": 1,
    "genreId": 1,
    "genreName": "Soup",
    "name": "Lentil Soup",
    "region": "Turkey",
    "description": "string",
    "recipeCount": 12,
    "averageRating": 4.3
  }
}
```

---

## 4. Recipes

---

### POST /recipes

Create a new recipe.

**Auth required:** Yes  
**Roles allowed:** cook, expert  
**Additional rule:** Only `expert` can set `type: "cultural"`.

**Request Body:**

```json
{
  "dishVarietyId": "int (required)",
  "title": "string (required, 3-200 chars)",
  "story": "string (optional, max 5000 chars)",
  "videoUrl": "string (optional, valid URL)",
  "servingSize": "int (required, 1-100)",
  "type": "string (required, one of: community | cultural)",
  "isPublished": "boolean (optional, default false)",
  "ingredients": [
    {
      "ingredientId": "int (required)",
      "quantity": "number (required, > 0)",
      "unit": "string (required)"
    }
  ],
  "steps": [
    {
      "stepOrder": "int (required, >= 1)",
      "description": "string (required)"
    }
  ],
  "tools": [
    {
      "name": "string (required)"
    }
  ]
}
```

**Success Response:** `201 Created`

```json
{
  "success": true,
  "data": {
    "id": "uuid",
    "creatorId": "uuid",
    "dishVarietyId": 1,
    "title": "string",
    "story": "string | null",
    "videoUrl": "string | null",
    "servingSize": 4,
    "type": "community",
    "isPublished": false,
    "ingredients": [ ... ],
    "steps": [ ... ],
    "tools": [ ... ],
    "createdAt": "ISO 8601"
  }
}
```

**Error Responses:**
- `400` — Validation error
- `403` — Learner trying to create, or Cook trying to create cultural recipe

---

### GET /recipes

List recipes with filters.

**Auth required:** No

**Query Params:**

| Param         | Type   | Description |
|---------------|--------|-------------|
| dishVarietyId | INT    | Filter by dish variety |
| region        | STRING | Filter by origin region |
| creatorId     | UUID   | Filter by recipe creator |
| type          | STRING | `community` or `cultural` |
| sort          | STRING | `rating` (default), `recency` |
| page          | INT    | Page number |
| limit         | INT    | Items per page |

**Note:** Only published recipes (`isPublished = true`) are returned. Drafts are only visible to their creator via `creatorId` filter when authenticated.

**Success Response:** `200 OK` — paginated list.

```json
{
  "success": true,
  "data": [
    {
      "id": "uuid",
      "title": "string",
      "creatorId": "uuid",
      "creatorUsername": "string",
      "dishVarietyId": 1,
      "dishVarietyName": "Lentil Soup",
      "servingSize": 4,
      "type": "community",
      "averageRating": 4.2,
      "ratingCount": 15,
      "commentCount": 8,
      "createdAt": "ISO 8601"
    }
  ],
  "pagination": { ... }
}
```

---

### GET /recipes/:id

Get full recipe details.

**Auth required:** No (but drafts require auth and ownership)

**Path Params:** `id` (UUID)

**Success Response:** `200 OK`

```json
{
  "success": true,
  "data": {
    "id": "uuid",
    "creatorId": "uuid",
    "creatorUsername": "string",
    "dishVarietyId": 1,
    "dishVarietyName": "Lentil Soup",
    "genreName": "Soup",
    "title": "string",
    "story": "string | null",
    "videoUrl": "string | null",
    "servingSize": 4,
    "type": "community",
    "isPublished": true,
    "averageRating": 4.2,
    "ratingCount": 15,
    "ingredients": [
      {
        "id": 1,
        "ingredientId": 10,
        "ingredientName": "Red Lentils",
        "quantity": 200,
        "unit": "g",
        "allergens": ["gluten"]
      }
    ],
    "steps": [
      {
        "id": 1,
        "stepOrder": 1,
        "description": "Wash and drain lentils."
      }
    ],
    "tools": [
      {
        "id": 1,
        "name": "Pot"
      }
    ],
    "media": [
      {
        "id": 1,
        "url": "string",
        "type": "image"
      }
    ],
    "createdAt": "ISO 8601",
    "updatedAt": "ISO 8601"
  }
}
```

---

### PATCH /recipes/:id

Update a recipe.

**Auth required:** Yes  
**Authorization:** Must be the recipe creator.

**Request Body:** Same fields as POST (all optional). Include only fields to update.

**Success Response:** `200 OK` — returns updated recipe.

**Error Responses:**
- `403` — Not the owner
- `404` — Recipe not found

---

### DELETE /recipes/:id

Delete a recipe.

**Auth required:** Yes  
**Authorization:** Must be the recipe creator.

**Success Response:** `204 No Content`

**Error Responses:**
- `403` — Not the owner
- `404` — Recipe not found

---

### POST /recipes/:id/publish

Publish a draft recipe. Validates completeness (requires at least 1 ingredient and 1 step).

**Auth required:** Yes  
**Authorization:** Must be the recipe creator.

**Success Response:** `200 OK`

```json
{
  "success": true,
  "data": {
    "id": "uuid",
    "isPublished": true
  }
}
```

**Error Responses:**
- `400` — Recipe incomplete (missing ingredients or steps)
- `403` — Not the owner
- `409` — Already published

---

## 5. Serving Adjustment

---

### POST /recipes/:id/recalculate-servings

Recalculate ingredient quantities for a desired serving size.

**Auth required:** No

**Path Params:** `id` (UUID)

**Request Body:**

```json
{
  "desiredServings": "int (required, 1-100)"
}
```

**Success Response:** `200 OK`

```json
{
  "success": true,
  "data": {
    "originalServings": 4,
    "desiredServings": 2,
    "ingredients": [
      {
        "ingredientId": 10,
        "ingredientName": "Red Lentils",
        "originalQuantity": 200,
        "adjustedQuantity": 100,
        "unit": "g"
      }
    ]
  }
}
```

---

## 6. Ingredients & Allergens

---

### GET /ingredients

List/search ingredients (for autocomplete).

**Auth required:** No

**Query Params:**

| Param  | Type   | Description |
|--------|--------|-------------|
| search | STRING | Name search (partial, min 2 chars) |
| page   | INT    | Page number |
| limit  | INT    | Items per page (default 20) |

**Success Response:** `200 OK`

```json
{
  "success": true,
  "data": [
    {
      "id": 1,
      "name": "Red Lentils",
      "allergens": [
        { "id": 1, "name": "Gluten" }
      ]
    }
  ],
  "pagination": { ... }
}
```

---

### GET /ingredients/:id

Get ingredient details including allergen info.

**Auth required:** No

**Success Response:** `200 OK`

```json
{
  "success": true,
  "data": {
    "id": 1,
    "name": "Red Lentils",
    "allergens": [
      { "id": 1, "name": "Gluten" }
    ]
  }
}
```

---

### GET /allergens

List all allergens.

**Auth required:** No

**Success Response:** `200 OK`

```json
{
  "success": true,
  "data": [
    { "id": 1, "name": "Gluten" },
    { "id": 2, "name": "Dairy" },
    { "id": 3, "name": "Nuts" }
  ]
}
```

---

## 7. Ratings

---

### POST /recipes/:id/ratings

Submit a rating for a recipe.

**Auth required:** Yes  
**Constraint:** One rating per user per recipe. If the user has already rated, this endpoint updates the existing rating (upsert).

**Request Body:**

```json
{
  "score": "int (required, 1-5)"
}
```

**Success Response:** `201 Created` (new) or `200 OK` (updated)

```json
{
  "success": true,
  "data": {
    "id": 1,
    "userId": "uuid",
    "recipeId": "uuid",
    "score": 5,
    "createdAt": "ISO 8601"
  }
}
```

**Error Responses:**
- `400` — Invalid score
- `403` — Cannot rate your own recipe
- `404` — Recipe not found

---

### GET /recipes/:id/ratings/me

Get the current user's rating for this recipe.

**Auth required:** Yes

**Success Response:** `200 OK` — returns rating or `null` if not rated.

---

### DELETE /recipes/:id/ratings/me

Delete the current user's rating.

**Auth required:** Yes

**Success Response:** `204 No Content`

---

## 8. Comments

---

### GET /recipes/:id/comments

Get comments for a recipe.

**Auth required:** No

**Query Params:**

| Param | Type | Description |
|-------|------|-------------|
| sort  | STRING | `newest` (default), `oldest` |
| page  | INT    | Page number |
| limit | INT    | Items per page |

**Success Response:** `200 OK` — paginated list.

```json
{
  "success": true,
  "data": [
    {
      "id": 1,
      "userId": "uuid",
      "username": "string",
      "avatarUrl": "string | null",
      "text": "string",
      "createdAt": "ISO 8601",
      "updatedAt": "ISO 8601 | null"
    }
  ],
  "pagination": { ... }
}
```

---

### POST /recipes/:id/comments

Add a comment.

**Auth required:** Yes

**Request Body:**

```json
{
  "text": "string (required, 1-2000 chars)"
}
```

**Success Response:** `201 Created`

---

### PATCH /comments/:commentId

Update a comment.

**Auth required:** Yes  
**Authorization:** Must be the comment author.

**Request Body:**

```json
{
  "text": "string (required, 1-2000 chars)"
}
```

**Success Response:** `200 OK`

---

### DELETE /comments/:commentId

Delete a comment.

**Auth required:** Yes  
**Authorization:** Must be the comment author.

**Success Response:** `204 No Content`

---

## 9. Media

---

### POST /media/upload

Upload a media file to Supabase Storage.

**Auth required:** Yes

**Request:** `multipart/form-data`

| Field | Type | Description |
|-------|------|-------------|
| file  | FILE | Image (JPEG, PNG, WebP, max 10MB) or Video (MP4, max 100MB) |

**Success Response:** `201 Created`

```json
{
  "success": true,
  "data": {
    "url": "string (public URL)",
    "type": "image | video",
    "size": 204800
  }
}
```

---

### POST /recipes/:id/media

Attach an uploaded media to a recipe.

**Auth required:** Yes  
**Authorization:** Must be the recipe creator.

**Request Body:**

```json
{
  "url": "string (required, the uploaded media URL)",
  "type": "string (required, image | video)"
}
```

**Success Response:** `201 Created`

---

### GET /recipes/:id/media

Get all media attached to a recipe.

**Auth required:** No

**Success Response:** `200 OK`

```json
{
  "success": true,
  "data": [
    {
      "id": 1,
      "url": "string",
      "type": "image",
      "createdAt": "ISO 8601"
    }
  ]
}
```

---

### DELETE /recipes/:id/media/:mediaId

Remove media from a recipe.

**Auth required:** Yes  
**Authorization:** Must be the recipe creator.

**Success Response:** `204 No Content`

---

## 10. Search & Discovery

---

### GET /discovery/recipes

Advanced recipe search with multiple filter combinations.

**Auth required:** No

**Query Params:**

| Param                | Type   | Description |
|----------------------|--------|-------------|
| search               | STRING | Free-text search across recipe title, dish variety name |
| region               | STRING | Filter by region |
| dishVarietyId        | INT    | Filter by dish variety |
| genreId              | INT    | Filter by genre |
| ingredientIds        | STRING | Comma-separated, must contain ALL listed ingredients |
| excludeAllergenIds   | STRING | Comma-separated, exclude recipes with these allergens |
| availableIngredientIds| STRING | Comma-separated, show recipes makeable with these ingredients |
| type                 | STRING | `community` or `cultural` |
| sort                 | STRING | `rating` (default), `recency`, `relevance` |
| page                 | INT    | Page number |
| limit                | INT    | Items per page |

**Success Response:** `200 OK` — same paginated format as `GET /recipes`.

---

## 11. Utility (MVP)

---

### GET /health

Health check.

**Auth required:** No

**Success Response:** `200 OK`

```json
{
  "status": "ok",
  "timestamp": "ISO 8601"
}
```

---

### GET /meta/regions

List available regions.

**Auth required:** No

**Success Response:** `200 OK`

```json
{
  "success": true,
  "data": ["Turkey", "Greece", "Italy", "Mexico", "India", "Japan"]
}
```

---

# Final Milestone API Endpoints

All MVP endpoints remain available. The following are added.

---

## 12. Recipe Parsing

---

### POST /parsing/text

Parse free-form text into a structured recipe draft.

**Auth required:** Yes  
**Roles allowed:** cook, expert

**Request Body:**

```json
{
  "text": "string (required, the raw free-form recipe text)"
}
```

**Success Response:** `200 OK`

```json
{
  "success": true,
  "data": {
    "jobId": "uuid",
    "status": "completed",
    "parsed": {
      "title": "string | null",
      "ingredients": [
        { "name": "string", "quantity": "number | null", "unit": "string | null" }
      ],
      "steps": [
        { "stepOrder": 1, "description": "string" }
      ],
      "tools": ["string"],
      "servingSize": "int | null"
    }
  }
}
```

---

### POST /parsing/voice

Parse a voice recording into a structured recipe draft.

**Auth required:** Yes  
**Roles allowed:** cook, expert

**Request:** `multipart/form-data`

| Field    | Type   | Description |
|----------|--------|-------------|
| audio    | FILE   | Audio file (WAV, MP3, M4A, max 25MB) |
| language | STRING | ISO 639-1 code (e.g. `tr`, `en`) |

**Success Response:** `200 OK` — same structure as `/parsing/text`, with additional `transcription` field.

```json
{
  "success": true,
  "data": {
    "jobId": "uuid",
    "status": "completed",
    "transcription": "string (the raw transcribed text)",
    "parsed": { ... }
  }
}
```

---

### POST /parsing/confirm

Confirm a parsed result and create a recipe draft.

**Auth required:** Yes

**Request Body:**

```json
{
  "jobId": "uuid (required)",
  "dishVarietyId": "int (required)",
  "corrections": {
    "title": "string (optional override)",
    "ingredients": [ ... ],
    "steps": [ ... ]
  }
}
```

**Success Response:** `201 Created` — returns a draft recipe (same as `POST /recipes` response with `isPublished: false`).

---

## 13. Normalization & Translation

---

### POST /recipes/:id/normalize

Normalize informal measurements in a recipe (e.g., "a pinch" → "1 g").

**Auth required:** Yes  
**Authorization:** Must be the recipe creator.

**Request Body:**

```json
{
  "targetRegion": "string (optional, defaults to user's region)"
}
```

**Success Response:** `200 OK`

```json
{
  "success": true,
  "data": {
    "normalizedIngredients": [
      {
        "ingredientId": 10,
        "originalText": "a handful of lentils",
        "normalizedQuantity": 50,
        "normalizedUnit": "g"
      }
    ]
  }
}
```

---

### POST /recipes/:id/convert-units

Convert ingredient units based on target region.

**Auth required:** No

**Request Body:**

```json
{
  "targetRegion": "string (required, e.g. 'US', 'TR', 'UK')"
}
```

**Success Response:** `200 OK`

```json
{
  "success": true,
  "data": {
    "convertedIngredients": [
      {
        "ingredientId": 10,
        "originalQuantity": 200,
        "originalUnit": "g",
        "convertedQuantity": 7.05,
        "convertedUnit": "oz"
      }
    ]
  }
}
```

---

### POST /recipes/:id/translate

Translate recipe content to a target language.

**Auth required:** No

**Request Body:**

```json
{
  "targetLanguage": "string (required, ISO 639-1, e.g. 'en', 'tr')"
}
```

**Success Response:** `200 OK`

```json
{
  "success": true,
  "data": {
    "translatedTitle": "string",
    "translatedStory": "string | null",
    "translatedSteps": [
      { "stepOrder": 1, "description": "string" }
    ],
    "translatedIngredients": [
      { "ingredientId": 10, "name": "string" }
    ]
  }
}
```

---

## 14. Ingredient Substitution

---

### GET /ingredients/:id/substitutions

Get known substitutes for an ingredient.

**Auth required:** No

**Success Response:** `200 OK`

```json
{
  "success": true,
  "data": [
    {
      "id": 1,
      "substituteId": 15,
      "substituteName": "Green Lentils",
      "description": "Similar texture, slightly nuttier flavor"
    }
  ]
}
```

---

### POST /substitutions/suggest

AI-powered substitution suggestion based on recipe context.

**Auth required:** No

**Request Body:**

```json
{
  "ingredientId": "int (required)",
  "recipeId": "uuid (optional, for context)",
  "reason": "string (optional, e.g. 'allergy', 'unavailable', 'dietary')"
}
```

**Success Response:** `200 OK`

```json
{
  "success": true,
  "data": [
    {
      "substituteId": 15,
      "substituteName": "Green Lentils",
      "confidence": 0.92,
      "notes": "Use same quantity; cook 5 minutes longer."
    }
  ]
}
```

---

### POST /recipes/:id/replace-ingredient

Replace an ingredient in a recipe with a substitute.

**Auth required:** Yes  
**Authorization:** Must be the recipe creator.

**Request Body:**

```json
{
  "originalIngredientId": "int (required)",
  "substituteIngredientId": "int (required)",
  "newQuantity": "number (optional)",
  "newUnit": "string (optional)"
}
```

**Success Response:** `200 OK` — returns updated recipe.

---

## 15. Mentorship & Matching

---

### GET /experts

List available experts, optionally filtered.

**Auth required:** Yes

**Query Params:**

| Param  | Type   | Description |
|--------|--------|-------------|
| region | STRING | Filter by region |
| search | STRING | Search by username |
| page   | INT    | Page number |
| limit  | INT    | Items per page |

**Success Response:** `200 OK` — paginated list of expert profiles.

---

### POST /mentorship-requests

Create a mentorship request from a learner to an expert.

**Auth required:** Yes  
**Roles allowed:** learner

**Request Body:**

```json
{
  "expertId": "uuid (required)",
  "message": "string (required, 10-1000 chars)"
}
```

**Success Response:** `201 Created`

```json
{
  "success": true,
  "data": {
    "id": "uuid",
    "learnerId": "uuid",
    "expertId": "uuid",
    "message": "string",
    "status": "pending",
    "createdAt": "ISO 8601"
  }
}
```

---

### GET /mentorship-requests/me

Get the current user's mentorship requests (sent or received depending on role).

**Auth required:** Yes

**Query Params:**

| Param  | Type   | Description |
|--------|--------|-------------|
| status | STRING | `pending`, `accepted`, `rejected` |
| page   | INT    | Page number |
| limit  | INT    | Items per page |

**Success Response:** `200 OK` — paginated list.

---

### PATCH /mentorship-requests/:id

Accept, reject, or cancel a mentorship request.

**Auth required:** Yes  
**Authorization:** Expert can accept/reject. Learner can cancel.

**Request Body:**

```json
{
  "status": "string (required, one of: accepted | rejected | cancelled)"
}
```

**Success Response:** `200 OK`

---

## 16. Messaging

---

### GET /conversations

List conversations for the current user.

**Auth required:** Yes

**Success Response:** `200 OK`

```json
{
  "success": true,
  "data": [
    {
      "id": "uuid",
      "participants": [
        { "userId": "uuid", "username": "string", "avatarUrl": "string | null" }
      ],
      "lastMessage": {
        "content": "string",
        "senderId": "uuid",
        "createdAt": "ISO 8601"
      },
      "createdAt": "ISO 8601"
    }
  ]
}
```

---

### POST /conversations

Create a new conversation (or return existing if one exists between the two users).

**Auth required:** Yes

**Request Body:**

```json
{
  "participantId": "uuid (required)"
}
```

**Success Response:** `201 Created` or `200 OK` (if already exists)

---

### GET /conversations/:id/messages

Get messages in a conversation.

**Auth required:** Yes  
**Authorization:** Must be a participant.

**Query Params:**

| Param  | Type   | Description |
|--------|--------|-------------|
| before | STRING | ISO 8601 timestamp for cursor-based pagination |
| limit  | INT    | Items per page (default 50) |

**Success Response:** `200 OK`

```json
{
  "success": true,
  "data": [
    {
      "id": "uuid",
      "senderId": "uuid",
      "senderUsername": "string",
      "content": "string",
      "createdAt": "ISO 8601"
    }
  ]
}
```

---

### POST /conversations/:id/messages

Send a message.

**Auth required:** Yes  
**Authorization:** Must be a participant.

**Request Body:**

```json
{
  "content": "string (required, 1-5000 chars)"
}
```

**Success Response:** `201 Created`

---

## 17. Notifications

---

### GET /notifications

List notifications for the current user.

**Auth required:** Yes

**Query Params:**

| Param  | Type    | Description |
|--------|---------|-------------|
| unread | BOOLEAN | Filter unread only |
| page   | INT     | Page number |
| limit  | INT     | Items per page |

**Success Response:** `200 OK`

```json
{
  "success": true,
  "data": [
    {
      "id": "uuid",
      "type": "follow | message | mentorship_request | comment | rating",
      "content": "string",
      "isRead": false,
      "referenceId": "uuid | null",
      "referenceType": "string | null",
      "createdAt": "ISO 8601"
    }
  ],
  "pagination": { ... }
}
```

---

### PATCH /notifications/:id/read

Mark a notification as read.

**Auth required:** Yes

**Success Response:** `200 OK`

---

### POST /notifications/read-all

Mark all notifications as read.

**Auth required:** Yes

**Success Response:** `200 OK`

---

## 18. Social (Follows)

---

### POST /users/:id/follow

Follow a user.

**Auth required:** Yes

**Success Response:** `201 Created`

**Error Responses:**
- `400` — Cannot follow yourself
- `409` — Already following

---

### DELETE /users/:id/follow

Unfollow a user.

**Auth required:** Yes

**Success Response:** `204 No Content`

---

### GET /users/:id/followers

Get a user's followers.

**Auth required:** No

**Success Response:** `200 OK` — paginated list of user profiles.

---

### GET /users/:id/following

Get users that a user follows.

**Auth required:** No

**Success Response:** `200 OK` — paginated list of user profiles.

---

## 19. Saved Recipes & Personalization

---

### POST /recipes/:id/save

Save a recipe to the user's collection.

**Auth required:** Yes

**Success Response:** `201 Created`

---

### DELETE /recipes/:id/save

Remove a saved recipe.

**Auth required:** Yes

**Success Response:** `204 No Content`

---

### GET /profiles/me/saved-recipes

Get the current user's saved recipes.

**Auth required:** Yes

**Query Params:**

| Param | Type | Description |
|-------|------|-------------|
| sort  | STRING | `newest` (default), `rating` |
| page  | INT    | Page number |
| limit | INT    | Items per page |

**Success Response:** `200 OK` — paginated list of recipe summaries.

---

### PATCH /profiles/me/preferences

Update the current user's dietary and personalization preferences.

**Auth required:** Yes

**Request Body:**

```json
{
  "dietaryNotes": "string (optional, max 1000 chars)",
  "excludedAllergenIds": [1, 3]
}
```

**Success Response:** `200 OK`

---

## 20. Video Annotations

---

### POST /recipes/:id/video-annotations

Add a technique annotation to a recipe's video.

**Auth required:** Yes  
**Roles allowed:** cook, expert  
**Authorization:** Must be the recipe creator.

**Request Body:**

```json
{
  "timestamp": "number (required, seconds, >= 0)",
  "note": "string (required, 1-500 chars)"
}
```

**Success Response:** `201 Created`

```json
{
  "success": true,
  "data": {
    "id": 1,
    "recipeId": "uuid",
    "timestamp": 45.5,
    "note": "Fold the dough gently to keep air pockets",
    "createdAt": "ISO 8601"
  }
}
```

---

### GET /recipes/:id/video-annotations

Get all video annotations for a recipe.

**Auth required:** No

**Success Response:** `200 OK`

```json
{
  "success": true,
  "data": [
    {
      "id": 1,
      "timestamp": 45.5,
      "note": "string"
    }
  ]
}
```

---

### DELETE /recipes/:id/video-annotations/:annotationId

Delete a video annotation.

**Auth required:** Yes  
**Authorization:** Must be the recipe creator.

**Success Response:** `204 No Content`

---

## 21. Utility (Final)

---

### GET /meta/languages

List supported languages.

**Auth required:** No

**Success Response:** `200 OK`

```json
{
  "success": true,
  "data": [
    { "code": "en", "name": "English" },
    { "code": "tr", "name": "Türkçe" },
    { "code": "es", "name": "Español" }
  ]
}
```

---

### GET /meta/roles

List user roles and their permissions.

**Auth required:** No

**Success Response:** `200 OK`

```json
{
  "success": true,
  "data": [
    {
      "role": "learner",
      "permissions": ["view_recipes", "rate", "comment", "request_mentorship"]
    },
    {
      "role": "cook",
      "permissions": ["view_recipes", "rate", "comment", "create_community_recipe"]
    },
    {
      "role": "expert",
      "permissions": ["view_recipes", "rate", "comment", "create_community_recipe", "create_cultural_recipe", "mentor"]
    }
  ]
}
```