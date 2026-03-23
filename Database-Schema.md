# Database Schema

This document defines the database schema for the **Cross-Generational Recipe & Food Heritage Platform**.

The system uses **PostgreSQL** via **Supabase** as the primary database.

---

## Design Principles

- **UUID** primary keys for user-related entities (scalability, distributed systems compatibility)
- **SERIAL** primary keys for reference data and associative entities (simplicity, performance)
- **All timestamps in UTC** using `TIMESTAMPTZ`
- **Soft deletes** are not used; rows are hard-deleted with cascading foreign keys
- **JSONB** for flexible, schema-less data (parsing results)
- **CHECK constraints** enforce data validity at the database level
- **UNIQUE constraints** prevent duplicate entries where applicable
- **Indexes** are explicitly listed for query performance

---

# 1. Core Entities (MVP)

## 1.1 Users & Profiles

### users

Stores authentication-related user data. Managed by Supabase Auth internally, but the schema below represents the application-accessible columns.

| Column        | Type                     | Constraints                     | Description              |
|---------------|--------------------------|---------------------------------|--------------------------|
| id            | UUID                     | PK, DEFAULT gen_random_uuid()   | Unique user identifier   |
| email         | TEXT                     | NOT NULL, UNIQUE                | User email               |
| password_hash | TEXT                     | NOT NULL                        | Hashed password          |
| created_at    | TIMESTAMPTZ              | NOT NULL, DEFAULT now()         | Creation timestamp       |
| updated_at    | TIMESTAMPTZ              | NOT NULL, DEFAULT now()         | Last update timestamp    |

**Indexes:**
- `idx_users_email` — UNIQUE on `email`

---

### profiles

Stores user profile information. One-to-one with `users`.

| Column             | Type        | Constraints                                              | Description              |
|--------------------|-------------|----------------------------------------------------------|--------------------------|
| id                 | UUID        | PK, DEFAULT gen_random_uuid()                            | Profile ID               |
| user_id            | UUID        | NOT NULL, UNIQUE, FK → users(id) ON DELETE CASCADE       | References users(id)     |
| username           | TEXT        | NOT NULL, UNIQUE, CHECK(length(username) BETWEEN 3 AND 30) | Display name           |
| role               | TEXT        | NOT NULL, CHECK(role IN ('learner','cook','expert'))      | User role               |
| region             | TEXT        |                                                          | User region              |
| preferred_language | TEXT        | DEFAULT 'en'                                             | ISO 639-1 language code  |
| bio                | TEXT        | CHECK(length(bio) <= 500)                                | User bio                 |
| avatar_url         | TEXT        |                                                          | Profile picture URL      |
| created_at         | TIMESTAMPTZ | NOT NULL, DEFAULT now()                                  | Creation timestamp       |
| updated_at         | TIMESTAMPTZ | NOT NULL, DEFAULT now()                                  | Last update timestamp    |

**Indexes:**
- `idx_profiles_user_id` — UNIQUE on `user_id`
- `idx_profiles_username` — UNIQUE on `username`
- `idx_profiles_role` — on `role`
- `idx_profiles_region` — on `region`

---

## 1.2 Dish Hierarchy

### dish_genres

Top-level categories (e.g., "Soup", "Kebap").

| Column      | Type        | Constraints                 | Description  |
|-------------|-------------|-----------------------------|--------------|
| id          | SERIAL      | PK                          | Genre ID     |
| name        | TEXT        | NOT NULL, UNIQUE            | Genre name   |
| description | TEXT        |                             | Description  |

---

### dish_varieties

Specific dish types under a genre (e.g., "Lentil Soup").

| Column      | Type        | Constraints                             | Description              |
|-------------|-------------|-----------------------------------------|--------------------------|
| id          | SERIAL      | PK                                      | Variety ID               |
| genre_id    | INT         | NOT NULL, FK → dish_genres(id) ON DELETE CASCADE | References dish_genres |
| name        | TEXT        | NOT NULL                                | Dish name                |
| region      | TEXT        |                                         | Origin region            |
| description | TEXT        |                                         | Description              |

**Indexes:**
- `idx_dish_varieties_genre_id` — on `genre_id`
- `idx_dish_varieties_region` — on `region`
- `idx_dish_varieties_name` — on `name` (for search)

**Unique Constraint:**
- `uq_dish_varieties_genre_name` — UNIQUE on `(genre_id, name)` to prevent duplicate variety names within the same genre

---

## 1.3 Recipes

### recipes

Main recipe entity.

| Column          | Type        | Constraints                                                        | Description              |
|-----------------|-------------|--------------------------------------------------------------------|--------------------------|
| id              | UUID        | PK, DEFAULT gen_random_uuid()                                      | Recipe ID                |
| creator_id      | UUID        | NOT NULL, FK → profiles(id) ON DELETE CASCADE                       | Recipe author            |
| dish_variety_id | INT         | NOT NULL, FK → dish_varieties(id) ON DELETE RESTRICT                | References dish variety  |
| title           | TEXT        | NOT NULL, CHECK(length(title) BETWEEN 3 AND 200)                   | Recipe title             |
| story           | TEXT        | CHECK(length(story) <= 5000)                                       | Cultural/personal story  |
| video_url       | TEXT        |                                                                    | Video URL                |
| serving_size    | INT         | NOT NULL, CHECK(serving_size BETWEEN 1 AND 100)                    | Default serving size     |
| type            | TEXT        | NOT NULL, CHECK(type IN ('community','cultural'))                   | Recipe type              |
| is_published    | BOOLEAN     | NOT NULL, DEFAULT false                                             | Draft or published       |
| average_rating  | NUMERIC(3,2)| NOT NULL, DEFAULT 0.00                                             | Cached average rating    |
| rating_count    | INT         | NOT NULL, DEFAULT 0                                                | Cached rating count      |
| created_at      | TIMESTAMPTZ | NOT NULL, DEFAULT now()                                            | Creation timestamp       |
| updated_at      | TIMESTAMPTZ | NOT NULL, DEFAULT now()                                            | Last update timestamp    |

**Indexes:**
- `idx_recipes_creator_id` — on `creator_id`
- `idx_recipes_dish_variety_id` — on `dish_variety_id`
- `idx_recipes_type` — on `type`
- `idx_recipes_is_published` — on `is_published`
- `idx_recipes_average_rating` — on `average_rating DESC` (for sorting)
- `idx_recipes_created_at` — on `created_at DESC` (for recency sorting)
- `idx_recipes_published_rating` — on `(is_published, average_rating DESC)` (composite, for listing)

---

### recipe_steps

| Column      | Type        | Constraints                                    | Description      |
|-------------|-------------|------------------------------------------------|------------------|
| id          | SERIAL      | PK                                             | Step ID          |
| recipe_id   | UUID        | NOT NULL, FK → recipes(id) ON DELETE CASCADE    | References recipe|
| step_order  | INT         | NOT NULL, CHECK(step_order >= 1)                | Step order       |
| description | TEXT        | NOT NULL                                       | Step description |

**Unique Constraint:**
- `uq_recipe_steps_order` — UNIQUE on `(recipe_id, step_order)`

**Indexes:**
- `idx_recipe_steps_recipe_id` — on `recipe_id`

---

### recipe_tools

| Column    | Type   | Constraints                                    | Description  |
|-----------|--------|------------------------------------------------|--------------|
| id        | SERIAL | PK                                             | Tool ID      |
| recipe_id | UUID   | NOT NULL, FK → recipes(id) ON DELETE CASCADE    | References recipe |
| name      | TEXT   | NOT NULL                                       | Tool name    |

**Unique Constraint:**
- `uq_recipe_tools_name` — UNIQUE on `(recipe_id, name)` to prevent duplicate tools per recipe

**Indexes:**
- `idx_recipe_tools_recipe_id` — on `recipe_id`

---

### recipe_media

| Column    | Type   | Constraints                                          | Description  |
|-----------|--------|------------------------------------------------------|--------------|
| id        | SERIAL | PK                                                   | Media ID     |
| recipe_id | UUID   | NOT NULL, FK → recipes(id) ON DELETE CASCADE          | References recipe |
| url       | TEXT   | NOT NULL                                             | Media URL    |
| type      | TEXT   | NOT NULL, CHECK(type IN ('image','video'))             | Media type   |
| created_at| TIMESTAMPTZ | NOT NULL, DEFAULT now()                          | Upload timestamp |

**Indexes:**
- `idx_recipe_media_recipe_id` — on `recipe_id`

---

## 1.4 Ingredients & Allergens

### ingredients

| Column | Type   | Constraints        | Description     |
|--------|--------|--------------------|-----------------|
| id     | SERIAL | PK                 | Ingredient ID   |
| name   | TEXT   | NOT NULL, UNIQUE   | Ingredient name |

**Indexes:**
- `idx_ingredients_name` — on `name` (for search/autocomplete)
- `idx_ingredients_name_trgm` — GIN trigram index on `name` (for partial text search; requires `pg_trgm` extension)

---

### allergens

| Column | Type   | Constraints        | Description   |
|--------|--------|--------------------|---------------|
| id     | SERIAL | PK                 | Allergen ID   |
| name   | TEXT   | NOT NULL, UNIQUE   | Allergen name |

---

### ingredient_allergens

Maps ingredients to their allergens (many-to-many).

| Column        | Type | Constraints                                        | Description          |
|---------------|------|----------------------------------------------------|----------------------|
| ingredient_id | INT  | NOT NULL, FK → ingredients(id) ON DELETE CASCADE    | References ingredient|
| allergen_id   | INT  | NOT NULL, FK → allergens(id) ON DELETE CASCADE      | References allergen  |

**Primary Key:** `(ingredient_id, allergen_id)`

**Indexes:**
- `idx_ingredient_allergens_allergen_id` — on `allergen_id` (reverse lookup)

---

### recipe_ingredients

| Column        | Type   | Constraints                                         | Description          |
|---------------|--------|-----------------------------------------------------|----------------------|
| id            | SERIAL | PK                                                  | Row ID               |
| recipe_id     | UUID   | NOT NULL, FK → recipes(id) ON DELETE CASCADE         | References recipe    |
| ingredient_id | INT    | NOT NULL, FK → ingredients(id) ON DELETE RESTRICT    | References ingredient|
| quantity      | NUMERIC(10,3) | NOT NULL, CHECK(quantity > 0)                 | Amount               |
| unit          | TEXT   | NOT NULL                                            | Unit (g, cup, etc.)  |

**Unique Constraint:**
- `uq_recipe_ingredients` — UNIQUE on `(recipe_id, ingredient_id)` to prevent duplicate ingredients per recipe

**Indexes:**
- `idx_recipe_ingredients_recipe_id` — on `recipe_id`
- `idx_recipe_ingredients_ingredient_id` — on `ingredient_id`

---

## 1.5 Ratings & Comments

### ratings

| Column    | Type        | Constraints                                       | Description      |
|-----------|-------------|---------------------------------------------------|------------------|
| id        | SERIAL      | PK                                                | Rating ID        |
| user_id   | UUID        | NOT NULL, FK → profiles(id) ON DELETE CASCADE      | Rater            |
| recipe_id | UUID        | NOT NULL, FK → recipes(id) ON DELETE CASCADE        | Rated recipe     |
| score     | INT         | NOT NULL, CHECK(score BETWEEN 1 AND 5)             | Rating (1–5)     |
| created_at| TIMESTAMPTZ | NOT NULL, DEFAULT now()                            | Timestamp        |
| updated_at| TIMESTAMPTZ | NOT NULL, DEFAULT now()                            | Last update      |

**Unique Constraint:**
- `uq_ratings_user_recipe` — UNIQUE on `(user_id, recipe_id)` — one rating per user per recipe

**Indexes:**
- `idx_ratings_recipe_id` — on `recipe_id`
- `idx_ratings_user_id` — on `user_id`

---

### comments

| Column    | Type        | Constraints                                        | Description      |
|-----------|-------------|----------------------------------------------------|------------------|
| id        | SERIAL      | PK                                                 | Comment ID       |
| user_id   | UUID        | NOT NULL, FK → profiles(id) ON DELETE CASCADE       | Author           |
| recipe_id | UUID        | NOT NULL, FK → recipes(id) ON DELETE CASCADE         | Target recipe    |
| text      | TEXT        | NOT NULL, CHECK(length(text) BETWEEN 1 AND 2000)    | Comment content  |
| created_at| TIMESTAMPTZ | NOT NULL, DEFAULT now()                             | Timestamp        |
| updated_at| TIMESTAMPTZ |                                                    | Edit timestamp   |

**Indexes:**
- `idx_comments_recipe_id` — on `recipe_id`
- `idx_comments_user_id` — on `user_id`
- `idx_comments_recipe_created` — on `(recipe_id, created_at DESC)` (for listing)

---

# 2. Final Milestone Entities

## 2.1 Ingredient Substitution

### ingredient_substitutions

| Column        | Type   | Constraints                                          | Description            |
|---------------|--------|------------------------------------------------------|------------------------|
| id            | SERIAL | PK                                                   | Substitution ID        |
| ingredient_id | INT    | NOT NULL, FK → ingredients(id) ON DELETE CASCADE      | Original ingredient    |
| substitute_id | INT    | NOT NULL, FK → ingredients(id) ON DELETE CASCADE      | Alternative ingredient |
| description   | TEXT   |                                                      | Explanation            |
| confidence    | NUMERIC(3,2) | CHECK(confidence BETWEEN 0 AND 1)               | Match confidence score |

**Unique Constraint:**
- `uq_ingredient_substitutions` — UNIQUE on `(ingredient_id, substitute_id)`

**Check Constraint:**
- `chk_no_self_substitution` — CHECK(`ingredient_id != substitute_id`)

**Indexes:**
- `idx_ingredient_subs_ingredient_id` — on `ingredient_id`
- `idx_ingredient_subs_substitute_id` — on `substitute_id`

---

## 2.2 Parsing & Drafts

### recipe_drafts

Stores the raw input before parsing is confirmed.

| Column    | Type        | Constraints                                    | Description          |
|-----------|-------------|------------------------------------------------|----------------------|
| id        | UUID        | PK, DEFAULT gen_random_uuid()                   | Draft ID             |
| user_id   | UUID        | NOT NULL, FK → profiles(id) ON DELETE CASCADE    | Draft author         |
| raw_text  | TEXT        |                                                | Original text input  |
| audio_url | TEXT        |                                                | Original audio file  |
| created_at| TIMESTAMPTZ | NOT NULL, DEFAULT now()                        | Timestamp            |

**Indexes:**
- `idx_recipe_drafts_user_id` — on `user_id`

---

### parse_jobs

Tracks asynchronous parsing operations.

| Column    | Type        | Constraints                                        | Description          |
|-----------|-------------|----------------------------------------------------|----------------------|
| id        | UUID        | PK, DEFAULT gen_random_uuid()                       | Job ID               |
| user_id   | UUID        | NOT NULL, FK → profiles(id) ON DELETE CASCADE        | Requestor            |
| draft_id  | UUID        | FK → recipe_drafts(id) ON DELETE SET NULL            | Associated draft     |
| status    | TEXT        | NOT NULL, DEFAULT 'pending', CHECK(status IN ('pending','processing','completed','failed')) | Job status |
| input_type| TEXT        | NOT NULL, CHECK(input_type IN ('text','voice'))      | Input source         |
| result    | JSONB       |                                                    | Parsed output        |
| error_message | TEXT    |                                                    | Error details if failed |
| created_at| TIMESTAMPTZ | NOT NULL, DEFAULT now()                            | Timestamp            |
| completed_at| TIMESTAMPTZ |                                                  | Completion timestamp |

**Indexes:**
- `idx_parse_jobs_user_id` — on `user_id`
- `idx_parse_jobs_status` — on `status`

---

## 2.3 Mentorship

### mentorship_requests

| Column    | Type        | Constraints                                                              | Description          |
|-----------|-------------|--------------------------------------------------------------------------|----------------------|
| id        | UUID        | PK, DEFAULT gen_random_uuid()                                            | Request ID           |
| learner_id| UUID        | NOT NULL, FK → profiles(id) ON DELETE CASCADE                             | Learner              |
| expert_id | UUID        | NOT NULL, FK → profiles(id) ON DELETE CASCADE                             | Expert               |
| message   | TEXT        | NOT NULL, CHECK(length(message) BETWEEN 10 AND 1000)                     | Request message      |
| status    | TEXT        | NOT NULL, DEFAULT 'pending', CHECK(status IN ('pending','accepted','rejected','cancelled')) | Status |
| created_at| TIMESTAMPTZ | NOT NULL, DEFAULT now()                                                  | Timestamp            |
| updated_at| TIMESTAMPTZ | NOT NULL, DEFAULT now()                                                  | Last update          |

**Check Constraint:**
- `chk_mentorship_different_users` — CHECK(`learner_id != expert_id`)

**Indexes:**
- `idx_mentorship_learner_id` — on `learner_id`
- `idx_mentorship_expert_id` — on `expert_id`
- `idx_mentorship_status` — on `status`

---

## 2.4 Messaging

### conversations

| Column    | Type        | Constraints                     | Description      |
|-----------|-------------|---------------------------------|------------------|
| id        | UUID        | PK, DEFAULT gen_random_uuid()   | Conversation ID  |
| created_at| TIMESTAMPTZ | NOT NULL, DEFAULT now()         | Timestamp        |
| updated_at| TIMESTAMPTZ | NOT NULL, DEFAULT now()         | Last activity    |

---

### conversation_participants

Maps users to conversations (many-to-many).

| Column          | Type | Constraints                                          | Description      |
|-----------------|------|------------------------------------------------------|------------------|
| conversation_id | UUID | NOT NULL, FK → conversations(id) ON DELETE CASCADE    | Conversation     |
| user_id         | UUID | NOT NULL, FK → profiles(id) ON DELETE CASCADE         | Participant      |
| joined_at       | TIMESTAMPTZ | NOT NULL, DEFAULT now()                        | Timestamp        |

**Primary Key:** `(conversation_id, user_id)`

**Indexes:**
- `idx_conversation_participants_user_id` — on `user_id` (find user's conversations)

---

### messages

| Column          | Type        | Constraints                                          | Description      |
|-----------------|-------------|------------------------------------------------------|------------------|
| id              | UUID        | PK, DEFAULT gen_random_uuid()                         | Message ID       |
| conversation_id | UUID        | NOT NULL, FK → conversations(id) ON DELETE CASCADE     | Conversation     |
| sender_id       | UUID        | NOT NULL, FK → profiles(id) ON DELETE CASCADE          | Sender           |
| content         | TEXT        | NOT NULL, CHECK(length(content) BETWEEN 1 AND 5000)    | Message text     |
| created_at      | TIMESTAMPTZ | NOT NULL, DEFAULT now()                               | Timestamp        |

**Indexes:**
- `idx_messages_conversation_id` — on `conversation_id`
- `idx_messages_conversation_created` — on `(conversation_id, created_at DESC)` (for message listing)
- `idx_messages_sender_id` — on `sender_id`

---

## 2.5 Notifications

### notifications

| Column        | Type        | Constraints                                           | Description          |
|---------------|-------------|-------------------------------------------------------|----------------------|
| id            | UUID        | PK, DEFAULT gen_random_uuid()                          | Notification ID      |
| user_id       | UUID        | NOT NULL, FK → profiles(id) ON DELETE CASCADE           | Target user          |
| type          | TEXT        | NOT NULL, CHECK(type IN ('follow','message','mentorship_request','comment','rating')) | Notification type |
| content       | TEXT        | NOT NULL                                              | Display message      |
| is_read       | BOOLEAN     | NOT NULL, DEFAULT false                                | Read status          |
| reference_id  | UUID        |                                                       | Related entity ID    |
| reference_type| TEXT        |                                                       | Related entity type  |
| created_at    | TIMESTAMPTZ | NOT NULL, DEFAULT now()                               | Timestamp            |

**Indexes:**
- `idx_notifications_user_id` — on `user_id`
- `idx_notifications_user_unread` — on `(user_id, is_read)` WHERE `is_read = false` (partial index)
- `idx_notifications_created_at` — on `created_at DESC`

---

## 2.6 Social & Personalization

### follows

| Column       | Type | Constraints                                          | Description          |
|--------------|------|------------------------------------------------------|----------------------|
| follower_id  | UUID | NOT NULL, FK → profiles(id) ON DELETE CASCADE         | User following       |
| following_id | UUID | NOT NULL, FK → profiles(id) ON DELETE CASCADE         | User being followed  |
| created_at   | TIMESTAMPTZ | NOT NULL, DEFAULT now()                        | Timestamp            |

**Primary Key:** `(follower_id, following_id)`

**Check Constraint:**
- `chk_no_self_follow` — CHECK(`follower_id != following_id`)

**Indexes:**
- `idx_follows_following_id` — on `following_id` (find followers of a user)
- `idx_follows_follower_id` — on `follower_id` (find who a user follows)

---

### saved_recipes

| Column    | Type | Constraints                                          | Description      |
|-----------|------|------------------------------------------------------|------------------|
| user_id   | UUID | NOT NULL, FK → profiles(id) ON DELETE CASCADE         | User             |
| recipe_id | UUID | NOT NULL, FK → recipes(id) ON DELETE CASCADE           | Saved recipe     |
| created_at| TIMESTAMPTZ | NOT NULL, DEFAULT now()                        | Timestamp        |

**Primary Key:** `(user_id, recipe_id)`

**Indexes:**
- `idx_saved_recipes_user_id` — on `user_id`
- `idx_saved_recipes_recipe_id` — on `recipe_id`

---

### user_preferences

| Column              | Type   | Constraints                                    | Description          |
|---------------------|--------|------------------------------------------------|----------------------|
| user_id             | UUID   | PK, FK → profiles(id) ON DELETE CASCADE         | User                 |
| dietary_notes       | TEXT   | CHECK(length(dietary_notes) <= 1000)            | Dietary preferences  |
| excluded_allergen_ids | INT[]|                                                | Allergens to exclude |
| updated_at          | TIMESTAMPTZ | NOT NULL, DEFAULT now()                   | Last update          |

---

## 2.7 Video Annotations

### video_annotations

| Column    | Type        | Constraints                                    | Description          |
|-----------|-------------|------------------------------------------------|----------------------|
| id        | SERIAL      | PK                                             | Annotation ID        |
| recipe_id | UUID        | NOT NULL, FK → recipes(id) ON DELETE CASCADE    | Recipe               |
| timestamp | NUMERIC(10,2) | NOT NULL, CHECK(timestamp >= 0)              | Time in video (seconds) |
| note      | TEXT        | NOT NULL, CHECK(length(note) BETWEEN 1 AND 500)| Annotation text      |
| created_at| TIMESTAMPTZ | NOT NULL, DEFAULT now()                        | Timestamp            |

**Indexes:**
- `idx_video_annotations_recipe_id` — on `recipe_id`
- `idx_video_annotations_recipe_timestamp` — on `(recipe_id, timestamp)` (ordered lookup)

---

# 3. Relationships Summary

```
users 1 ──── 1 profiles
profiles 1 ──── 0..* recipes
profiles 1 ──── 0..* ratings
profiles 1 ──── 0..* comments
profiles 1 ──── 0..* mentorship_requests (as learner or expert)
profiles *..* ──── conversations (via conversation_participants)
profiles *..* ──── profiles (via follows)
profiles *..* ──── recipes (via saved_recipes)

dish_genres 1 ──── 1..* dish_varieties
dish_varieties 1 ──── 0..* recipes

recipes 1 ──── 1..* recipe_ingredients
recipes 1 ──── 1..* recipe_steps
recipes 1 ──── 0..* recipe_tools
recipes 1 ──── 0..* recipe_media
recipes 1 ──── 0..* ratings
recipes 1 ──── 0..* comments
recipes 1 ──── 0..* video_annotations

recipe_ingredients *..1 ──── ingredients
ingredients *..* ──── allergens (via ingredient_allergens)
ingredients 1 ──── 0..* ingredient_substitutions

conversations 1 ──── 0..* messages
```

---

# 4. Database Functions & Triggers

### Auto-update `updated_at`

```sql
CREATE OR REPLACE FUNCTION update_updated_at_column()
RETURNS TRIGGER AS $$
BEGIN
  NEW.updated_at = now();
  RETURN NEW;
END;
$$ LANGUAGE plpgsql;
```

Apply to all tables with `updated_at`:

```sql
CREATE TRIGGER trg_users_updated_at BEFORE UPDATE ON users
  FOR EACH ROW EXECUTE FUNCTION update_updated_at_column();

CREATE TRIGGER trg_profiles_updated_at BEFORE UPDATE ON profiles
  FOR EACH ROW EXECUTE FUNCTION update_updated_at_column();

CREATE TRIGGER trg_recipes_updated_at BEFORE UPDATE ON recipes
  FOR EACH ROW EXECUTE FUNCTION update_updated_at_column();

CREATE TRIGGER trg_ratings_updated_at BEFORE UPDATE ON ratings
  FOR EACH ROW EXECUTE FUNCTION update_updated_at_column();

CREATE TRIGGER trg_mentorship_updated_at BEFORE UPDATE ON mentorship_requests
  FOR EACH ROW EXECUTE FUNCTION update_updated_at_column();

CREATE TRIGGER trg_conversations_updated_at BEFORE UPDATE ON conversations
  FOR EACH ROW EXECUTE FUNCTION update_updated_at_column();

CREATE TRIGGER trg_user_preferences_updated_at BEFORE UPDATE ON user_preferences
  FOR EACH ROW EXECUTE FUNCTION update_updated_at_column();
```

### Auto-update `average_rating` and `rating_count` on recipes

```sql
CREATE OR REPLACE FUNCTION update_recipe_rating()
RETURNS TRIGGER AS $$
BEGIN
  UPDATE recipes SET
    average_rating = COALESCE((
      SELECT ROUND(AVG(score)::numeric, 2) FROM ratings WHERE recipe_id = COALESCE(NEW.recipe_id, OLD.recipe_id)
    ), 0),
    rating_count = (
      SELECT COUNT(*) FROM ratings WHERE recipe_id = COALESCE(NEW.recipe_id, OLD.recipe_id)
    )
  WHERE id = COALESCE(NEW.recipe_id, OLD.recipe_id);
  RETURN NULL;
END;
$$ LANGUAGE plpgsql;

CREATE TRIGGER trg_rating_insert AFTER INSERT ON ratings
  FOR EACH ROW EXECUTE FUNCTION update_recipe_rating();

CREATE TRIGGER trg_rating_update AFTER UPDATE ON ratings
  FOR EACH ROW EXECUTE FUNCTION update_recipe_rating();

CREATE TRIGGER trg_rating_delete AFTER DELETE ON ratings
  FOR EACH ROW EXECUTE FUNCTION update_recipe_rating();
```

---

# 5. Required Extensions

```sql
CREATE EXTENSION IF NOT EXISTS "pgcrypto";   -- gen_random_uuid()
CREATE EXTENSION IF NOT EXISTS "pg_trgm";    -- trigram search for ingredients
```

---

# 6. Notes

- **Supabase Auth** manages the `users` table internally; the schema above represents the logical structure. In practice, you may reference `auth.users(id)` from Supabase.
- **Row Level Security (RLS)** should be enabled on all tables in Supabase to enforce access control at the database level.
- **Quantity type** uses `NUMERIC(10,3)` instead of `FLOAT` to avoid floating-point precision issues with ingredient measurements.
- **Cascade rules**: User deletion cascades to profiles, which cascades to all user-generated content. Ingredient deletion is restricted if recipes reference it (to prevent data loss).
- **Conversation model**: Uses a separate `conversation_participants` join table instead of embedding participant IDs, which supports future group conversations and proper foreign key enforcement.