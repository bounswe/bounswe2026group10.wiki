# Class Diagram

## Overview

This page presents the elementary class diagram for the **Cross-Generational Recipe & Food Heritage Platform**. The classes were identified by analyzing the fundamental use cases (recipe creation, dish search & filtering, recipe viewing, recipe interaction, discovery, and customization) along with the [Requirements](https://github.com/bounswe/bounswe2026group10/wiki/Requirements) and the [Use Case Diagram (Final)](https://github.com/bounswe/bounswe2026group10/wiki/Use-Case-Diagram-(Final)).

---

## Class Diagram


<img width="1471" height="622" alt=Class_Diagram" src="https://github.com/user-attachments/assets/7751c9da-d24a-49a9-912a-5043b12498ef" />



---

## Key Classes & Rationale

### User Hierarchy

| Class | Description | Key Requirement |
|-------|-------------|-----------------|
| **User** (abstract) | Base class with common fields (username, email, region, preferredLanguage, allergens) and shared behavior (register, login, search, filter, rate, comment, adjust serving size). | 1.1.1, 1.1.2, 1.4, 1.5 |
| **Learner** | Can view recipes but cannot create any. | 2.1.1.1 |
| **Cook** | Extends Learner capabilities; can create **community recipes**. | 2.1.1.2 |
| **Expert** | Extends Cook; can additionally create **cultural recipes**. | 2.1.1.3 |

### Dish Hierarchy

| Class | Description | Key Requirement |
|-------|-------------|-----------------|
| **DishGenre** | Top-level grouping (e.g., "Soup", "Kebap"). | 2.5.1 |
| **DishVariety** | A specific dish type within a genre (e.g., "Lentil Soup", "Adana Kebap"). Each variety can have multiple recipe versions. | 2.5.1, 1.2.2 |

### Recipe & Components

| Class | Description | Key Requirement |
|-------|-------------|-----------------|
| **Recipe** | Core entity containing title, serving size, average rating, type (COMMUNITY/CULTURAL), and methods for recalculating quantities, getting substitutions, and translations. | 1.2.1, 1.2.3, 2.2, 2.3 |
| **RecipeIngredient** | Association class linking a Recipe to an Ingredient with quantity, unit, and original text. Supports unit conversion and scaling. | 2.2.2, 2.2.3, 2.2.4 |
| **Ingredient** | Represents a raw ingredient with allergen info and substitution capability. | 2.3.1, 2.3.2 |
| **Step** | A numbered cooking step, linked to a video timestamp for annotations. | 1.2.1.3 |
| **Tool** | Kitchen tools/equipment referenced by a recipe. | 1.2.1.2 |
| **Story** | Personal or cultural narrative attached to a recipe (typed as PERSONAL or CULTURAL). | 1.2.1.5, Elicitation Q1 |
| **Video** | Video demonstration with annotations for cooking techniques. | 1.2.1.4, 1.2.1.4.1 |
| **Annotation** | Technique annotation within a video at a specific timestamp. | 1.2.1.4.1 |
| **Media** | Additional photos or media uploaded with a recipe. | Use Case: Upload Media |

### Interaction

| Class | Description | Key Requirement |
|-------|-------------|-----------------|
| **Rating** | Star rating given by a user to a recipe. | 1.5.1 |
| **Comment** | Written feedback/comment on a recipe. | 1.5.2 |

### Supporting Classes

| Class | Description | Key Requirement |
|-------|-------------|-----------------|
| **Allergen** | Represents allergen types; linked to both Ingredients and Users for filtering. | 1.4.2, 1.4.5 |
| **IngredientSubstitution** | Maps original ingredients to substitutes with context and notes. | 2.3.1, 2.3.2 |
| **RecipeType** (enum) | COMMUNITY or CULTURAL. | Glossary |
| **StoryType** (enum) | PERSONAL or CULTURAL. | Elicitation Q1 |

---

## Relationships Summary

- **DishGenre** 1 ──── 1..* **DishVariety** (a genre contains one or more varieties)
- **DishVariety** 1 ──── 1..* **Recipe** (a variety has one or more recipe versions)
- **User** 1 ──── 0..* **Recipe** (a user creates zero or more recipes)
- **Recipe** 1 ──── 1..* **RecipeIngredient** (a recipe contains at least one ingredient)
- **RecipeIngredient** ──── 1 **Ingredient** (each recipe ingredient refers to exactly one ingredient)
- **Recipe** 1 ──── 1..* **Step** (a recipe has at least one step)
- **Recipe** 1 ──── 0..* **Tool** (a recipe may use tools)
- **Recipe** 1 ──── 0..1 **Story** (a recipe may have a story)
- **Recipe** 1 ──── 0..1 **Video** (a recipe may have a video)
- **Recipe** 1 ──── 0..* **Media** (a recipe may include additional media)
- **Video** 1 ──── 0..* **Annotation** (a video may have technique annotations)
- **User** 1 ──── 0..* **Rating** / **Comment** (users can rate and comment)
- **Recipe** 1 ──── 0..* **Rating** / **Comment** (recipes receive ratings and comments)
- **Ingredient** 1 ──── 0..* **Allergen** (ingredients may contain allergens)
- **Ingredient** 1 ──── 0..* **IngredientSubstitution** (ingredients have possible substitutes)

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
