# Class Diagram

## Overview

This page presents the elementary class diagram for the **Cross-Generational Recipe & Food Heritage Platform**. The classes were identified by analyzing the fundamental use cases (recipe creation, dish search & filtering, recipe viewing, recipe interaction, discovery, and customization) along with the [Requirements](https://github.com/bounswe/bounswe2026group10/wiki/Requirements) and the [Use Case Diagram (Final)](https://github.com/bounswe/bounswe2026group10/wiki/Use-Case-Diagram-(Final)).

---

## Class Diagram

<img width="1470" alt="Class_Diagram" src="https://github.com/user-attachments/assets/af77c9d0-a5b6-4962-bfff-ee437c790f07" />

---

## Key Classes & Rationale

### User Hierarchy

| Class | Description | Key Requirement |
| --- | --- | --- |
| **User** (abstract) | Base class with common fields (username, email, region, preferredLanguage, allergens) and shared behavior (register, login, searchDish, filterByAllergen, filterByIngredients, viewRecipe, adjustServingSize, rateRecipe, submitComment). | 1.1.1, 1.1.2, 1.4.1, 1.4.2, 1.4.3, 1.5 |
| **Learner** | Can view recipes but cannot create any. | 2.1.1.1 |
| **Cook** | Extends Learner; can create **community recipes** via `createCommunityRecipe()`. | 1.3.1, 2.1.1.2 |
| **Expert** | Extends Cook; can additionally create **cultural recipes** via `createCulturalRecipe()`. | 1.3.1, 2.1.1.3 |

### Dish Hierarchy

| Class | Description | Key Requirement |
| --- | --- | --- |
| **DishGenre** | Top-level grouping (e.g., "Soup", "Kebap"). Every dish variety must belong to a genre. | 2.5.1, 2.5.1.1 |
| **DishVariety** | A specific dish type within a genre (e.g., "Lentil Soup", "Adana Kebap"). Holds multiple recipe versions sortable by rating, recency, or region via `sortRecipes()`. | 2.5.1, 2.5.1.2, 1.2.2, 1.2.4 |

### Recipe & Components

| Class | Description | Key Requirement |
| --- | --- | --- |
| **Recipe** | Core entity containing title, serving size, average rating, and type (COMMUNITY/CULTURAL). Provides methods for recalculating quantities, getting substitutions, and fetching translations. Community recipes are always sorted by rating when listed. | 1.2.1, 1.2.3, 2.2.3, 2.3, 2.5.2 |
| **RecipeIngredient** | Association class linking a Recipe to an Ingredient with quantity, unit, and original text. Supports unit conversion via `convertUnit()` and quantity scaling via `scaleQuantity()`. | 2.2.2, 2.2.3, 2.2.4 |
| **Ingredient** | Represents a raw ingredient with allergen info. Provides `getSubstitutes()` for ingredient substitution. | 2.3.1, 2.3.2 |
| **Step** | A numbered cooking step with a description and an optional video timestamp for synchronization with the recipe video. | 1.2.1.3 |
| **Tool** | Kitchen tools/equipment referenced by a recipe. | 1.2.1.2 |
| **Story** | Personal or cultural narrative attached to a recipe (typed as PERSONAL or CULTURAL). Community recipes may have personal or cultural stories; cultural recipes must have a CULTURAL story. | 1.2.1.5, Glossary |
| **Video** | Video demonstration linked to a recipe, with `getAnnotations()` to retrieve technique annotations. | 1.2.1.4, 1.2.1.4.1 |
| **Annotation** | Technique annotation within a video at a specific timestamp. | 1.2.1.4.1 |
| **Media** | Additional photos or media uploaded alongside a recipe. | Use Case: Upload Media |

### Interaction

| Class | Description | Key Requirement |
| --- | --- | --- |
| **Rating** | Star rating given by a user to a recipe. Used to determine community recipe listing order. | 1.5.1, 2.5.2 |
| **Comment** | Written feedback submitted by a user for a recipe. | 1.5.2 |

### Supporting Classes

| Class | Description | Key Requirement |
| --- | --- | --- |
| **Allergen** | Represents allergen types; linked to both Ingredients and Users. Drives allergen-based filtering to exclude dishes from results. | 1.4.2, 1.4.4, 1.4.5 |
| **IngredientSubstitution** | Maps an original ingredient to a substitute with context and notes, based on ingredient ontology. | 2.3.1, 2.3.2 |
| **RecipeType** (enum) | COMMUNITY or CULTURAL. Determines who can create the recipe and what story type it requires. | Glossary, 2.1.1.2, 2.1.1.3 |
| **StoryType** (enum) | PERSONAL or CULTURAL. Describes the nature of the story attached to a recipe. | Glossary |

---

## Relationships Summary

- **DishGenre** 1 ──── 1..\* **DishVariety** (a genre contains one or more varieties; req. 2.5.1.1)
- **DishVariety** 1 ──── 1..\* **Recipe** (a variety has one or more recipe versions; req. 2.5.1.2)
- **User** 1 ──── 0..\* **Recipe** (a user creates zero or more recipes, subject to role; req. 1.3.1)
- **Recipe** 1 ──── 1..\* **RecipeIngredient** (a recipe contains at least one ingredient)
- **RecipeIngredient** ──── 1 **Ingredient** (each recipe ingredient refers to exactly one ingredient)
- **Recipe** 1 ──── 1..\* **Step** (a recipe has at least one step)
- **Recipe** 1 ──── 0..\* **Tool** (a recipe may use tools)
- **Recipe** 1 ──── 0..1 **Story** (a recipe may have a story; cultural recipes must have a CULTURAL story)
- **Recipe** 1 ──── 0..1 **Video** (a recipe may have a video)
- **Recipe** 1 ──── 0..\* **Media** (a recipe may include additional media)
- **Video** 1 ──── 0..\* **Annotation** (a video may have technique annotations; req. 1.2.1.4.1)
- **User** 1 ──── 0..\* **Rating** / **Comment** (users can rate and comment; req. 1.5.1, 1.5.2)
- **Recipe** 1 ──── 0..\* **Rating** / **Comment** (recipes receive ratings and comments)
- **Ingredient** 1 ──── 0..\* **Allergen** (ingredients may contain allergens; req. 1.4.2)
- **Ingredient** 1 ──── 0..\* **IngredientSubstitution** (ingredients have possible substitutes; req. 2.3.1, 2.3.2)
- **DishVariety** sorts its **Recipe** list by rating, recency, or region via `sortRecipes()` (req. 1.2.4); community recipes are always listed by rating (req. 2.5.2)
- **User.allergens** drives dynamic filtering — dishes containing user-specified allergens are excluded from search results (req. 1.4.4, 1.4.5)

---

## PlantUML Source Code

<details>
<summary>Click to expand PlantUML code</summary>

```plantuml
@startuml Class_Diagram

skinparam classAttributeIconSize 0
skinparam shadowing false
skinparam class {
  BackgroundColor #FFFDE7
  BorderColor #F57F17
  ArrowColor #555555
}
skinparam nodesep 60
skinparam ranksep 40

title Cross-Generational Recipe & Food Heritage Platform\nElementary Class Diagram

' ══════════════════════════════════════════════
' USER HIERARCHY
' ══════════════════════════════════════════════

abstract class User {
  - userId : Long
  - username : String
  - email : String
  - passwordHash : String
  - region : String
  - preferredLanguage : String
  - allergens : List<Allergen>
  + register() : void
  + login() : void
  + searchDish(query : String) : List<DishVariety>
  + filterByAllergen(allergen : Allergen) : List<DishVariety>
  + filterByIngredients(ingredients : List<Ingredient>) : List<Recipe>
  + viewRecipe(recipe : Recipe) : RecipeDetail
  + adjustServingSize(recipe : Recipe, servings : int) : RecipeDetail
  + rateRecipe(recipe : Recipe, stars : int) : void
  + submitComment(recipe : Recipe, text : String) : void
}

class Learner {
}

class Cook {
  + createCommunityRecipe(input : RecipeInput) : Recipe
}

class Expert {
  + createCulturalRecipe(input : RecipeInput) : Recipe
}

User <|-- Learner
User <|-- Cook
Cook <|-- Expert

' ══════════════════════════════════════════════
' DISH HIERARCHY
' ══════════════════════════════════════════════

class DishGenre {
  - genreId : Long
  - name : String
  - description : String
  + getVarieties() : List<DishVariety>
}

class DishVariety {
  - varietyId : Long
  - name : String
  - region : String
  - description : String
  + getRecipes() : List<Recipe>
  + getAlternativeVersions() : List<Recipe>
  + sortRecipes(criteria : String) : List<Recipe>
}

DishGenre "1" o-- "1..*" DishVariety : contains >

' ══════════════════════════════════════════════
' RECIPE & RELATED CLASSES
' ══════════════════════════════════════════════

class Recipe {
  - recipeId : Long
  - title : String
  - servingSize : int
  - createdAt : Date
  - averageRating : double
  - type : RecipeType
  + getIngredients() : List<RecipeIngredient>
  + getSteps() : List<Step>
  + getStory() : Story
  + getVideo() : Video
  + getTools() : List<Tool>
  + recalculateQuantities(desiredServings : int) : List<RecipeIngredient>
  + getSubstitutions(ingredient : Ingredient) : List<Ingredient>
  + getTranslation(language : String) : Recipe
}

enum RecipeType {
  COMMUNITY
  CULTURAL
}

class RecipeIngredient {
  - quantity : double
  - unit : String
  - originalText : String
  + convertUnit(targetUnit : String) : RecipeIngredient
  + scaleQuantity(factor : double) : RecipeIngredient
}

class Ingredient {
  - ingredientId : Long
  - name : String
  - allergenInfo : List<Allergen>
  + getSubstitutes() : List<Ingredient>
}

class Step {
  - stepNumber : int
  - description : String
  - videoTimestamp : int
}

class Tool {
  - toolId : Long
  - name : String
}

class Story {
  - storyId : Long
  - text : String
  - storyType : StoryType
  - author : User
}

enum StoryType {
  PERSONAL
  CULTURAL
}

class Video {
  - videoId : Long
  - url : String
  - duration : int
  + getAnnotations() : List<Annotation>
}

class Annotation {
  - annotationId : Long
  - timestamp : int
  - technique : String
  - description : String
}

class Media {
  - mediaId : Long
  - url : String
  - mediaType : String
  - uploadedAt : Date
}

' ══════════════════════════════════════════════
' INTERACTION CLASSES
' ══════════════════════════════════════════════

class Rating {
  - ratingId : Long
  - stars : int
  - createdAt : Date
}

class Comment {
  - commentId : Long
  - text : String
  - createdAt : Date
}

' ══════════════════════════════════════════════
' ALLERGEN
' ══════════════════════════════════════════════

class Allergen {
  - allergenId : Long
  - name : String
  - description : String
}

' ══════════════════════════════════════════════
' SUBSTITUTION / ONTOLOGY
' ══════════════════════════════════════════════

class IngredientSubstitution {
  - original : Ingredient
  - substitute : Ingredient
  - context : String
  - notes : String
}

' ══════════════════════════════════════════════
' RELATIONSHIPS
' ══════════════════════════════════════════════

DishVariety "1" o-- "1..*" Recipe : has >
User "1" -- "0..*" Recipe : creates >
Recipe "1" *-- "1..*" RecipeIngredient : contains >
RecipeIngredient "1" -- "1" Ingredient : refers to >
Recipe "1" *-- "1..*" Step : has >
Recipe "1" -- "0..*" Tool : uses >
Recipe "1" -- "0..1" Story : has >
Recipe "1" -- "0..1" Video : has >
Recipe "1" -- "0..*" Media : includes >
Video "1" -- "0..*" Annotation : has >

User "1" -- "0..*" Rating : gives >
Recipe "1" -- "0..*" Rating : receives >
User "1" -- "0..*" Comment : writes >
Recipe "1" -- "0..*" Comment : receives >

Ingredient "1" -- "0..*" Allergen : may contain >
Ingredient "1" -- "0..*" IngredientSubstitution : has >

Recipe -- RecipeType
Story -- StoryType

@enduml
```

</details>
