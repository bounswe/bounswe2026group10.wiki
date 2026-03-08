## Sequence Diagram

This is a sequence diagram for the scenario 2:


<img width="1223" height="2806" alt="image" src="https://github.com/user-attachments/assets/2f8f52e9-37ad-42bb-95d3-b64214b1b9fd" />


## PlantUML Source Code

<details>
<summary>Click to expand PlantUML code</summary>

```plantuml
@startuml Sequence_Diagram_Scenario2_Final

skinparam sequenceArrowThickness 2
skinparam roundcorner 10
skinparam maxmessagesize 160

skinparam participant {
  BackgroundColor #FFFDE7
  BorderColor #F57F17
}
skinparam actor {
  BackgroundColor #FFFDE7
  BorderColor #F57F17
}
skinparam sequence {
  ArrowColor #555555
  LifeLineBorderColor #F57F17
  GroupBorderColor #F57F17
  GroupBackgroundColor #FFF9C4
  DividerBackgroundColor #FFF3E0
  DividerBorderColor #F57F17
}

title Scenario 2 – White Collar Worker / Home Cook\nAyşe Yılmaz (Learner) Finds and Cooks a Green Bean Recipe

actor "Ayşe Yılmaz\n(Learner)" as Ayse

box "System" #F9FBE7
  participant "RecipeController" as RC
  participant "AllergenDietaryService" as ADS
  participant "UnitConversionService" as UCS
end box

box "Database" #E8F5E9
  participant "RecipeRepository" as RR
  participant "IngredientRepository" as IR
  participant "MediaRepository" as MR
end box

== 1. Access Platform ==

Ayse -> RC : openPlatform()
RC --> Ayse : homePage

== 2. Search Dish by Name ==

Ayse -> RC : searchDish(query : String)
RC -> RR : findDishVarietyByName(query : String)
RR --> RC : DishVariety
RC -> RR : getRecipes()
RR --> RC : List<Recipe>
RC --> Ayse : List<Recipe>

== 3. View Alternatives & Sort by Rating ==

Ayse -> RC : getAlternativeVersions(dishVariety : DishVariety)
RC -> RR : getAlternativeVersions(dishVariety : DishVariety)
RR --> RC : List<Recipe>
RC -> RR : sortRecipes(criteria : String)
RR --> RC : List<Recipe>
RC --> Ayse : List<Recipe>

== 4. Filter by Available Ingredients ==

Ayse -> RC : filterByIngredients(ingredients : List<Ingredient>)
RC -> IR : lookupIngredients(ingredients : List<Ingredient>)
IR --> RC : List<Ingredient>
RC -> RR : getAlternativeVersions(dishVariety : DishVariety)
RR --> RC : List<Recipe>

loop for each Recipe in List<Recipe>
  RC -> IR : getRequiredIngredients(recipe : Recipe)
  IR --> RC : List<Ingredient>
  RC -> RC : exclude if required ⊄ available
end

RC --> Ayse : filtered List<Recipe>

== 5. Read Story & Watch Video ==

Ayse -> RC : getStory(recipe : Recipe)
RC -> RR : fetchStory(recipe : Recipe)
RR --> RC : Story
RC --> Ayse : Story

Ayse -> RC : getVideo(recipe : Recipe)
RC -> MR : fetchVideo(recipe : Recipe)
MR --> RC : Video
RC -> MR : getAnnotations(video : Video)
MR --> RC : List<Annotation>
RC --> Ayse : Video + List<Annotation>

== 6. View Full Recipe Detail ==

Ayse -> RC : viewRecipe(recipe : Recipe)
RC -> RR : getIngredients(recipe : Recipe)
RR --> RC : List<RecipeIngredient>
RC -> UCS : convertUnit(value : double, from : String, to : String)
UCS --> RC : double
RC -> RR : getSteps(recipe : Recipe)
RR --> RC : List<Step>
RC -> RR : getTools(recipe : Recipe)
RR --> RC : List<Tool>
RC -> ADS : detectAllergens(recipe : Recipe, allergen : Allergen)
ADS -> IR : lookupAllergenInfo(recipe : Recipe, allergen : Allergen)
IR --> ADS : List<Allergen>
ADS --> RC : List<Recipe>
RC --> Ayse : RecipeDetail

== 7. Ayşe Cooks the Dish ==

note over Ayse #FFF9C4
  Ayşe follows step-by-step instructions,
  referring to the video at relevant timestamps.
  (No system interaction during cooking.)
end note

== 8. Submit Feedback ==

Ayse -> RC : rateRecipe(recipe : Recipe, stars : int)
RC -> RR : saveRating(recipe : Recipe, user : User, stars : int)
RR --> RC : ok
RC -> RR : recalculateAverageRating(recipe : Recipe)
RR --> RC : double
RC --> Ayse : ok

Ayse -> RC : submitComment(recipe : Recipe, text : String)
RC -> RR : saveComment(recipe : Recipe, user : User, text : String)
RR --> RC : ok
RC --> Ayse : ok

@enduml

```

</details>
