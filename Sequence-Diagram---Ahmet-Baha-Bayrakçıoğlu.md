## Sequence Diagram

This is a sequence diagram for the scenario 3:

<img width="1238" height="3494" alt="sequence" src="https://github.com/user-attachments/assets/ef356a18-a49d-4f99-b54f-90b817cba5ce" />



## PlantUML Source Code

<details>
<summary>Click to expand PlantUML code</summary>

```plantuml
@startuml Sequence_Diagram_Scenario3_Hans

title Scenario 3 - Hans Müller Discovers and Cooks a Turkish Recipe

skinparam shadowing false
skinparam roundcorner 10
skinparam maxMessageSize 140
skinparam ParticipantPadding 20
skinparam BoxPadding 10
skinparam sequence {
    ArrowColor #555555
    LifeLineBorderColor #666666
    ParticipantBorderColor #666666
    ParticipantBackgroundColor #FFF8DC
    ActorBorderColor #666666
    ActorBackgroundColor #E8F0FE
}

actor "Hans Müller\n: Learner" as Hans
boundary "Frontend Application" as UI

box "Domain / Service Layer" #EAF4FF
    control "DiscoveryService" as DS
    control "RecipeService" as RS
    control "IngredientService" as IS
    control "MediaService" as MS
end box

database "Platform Data" as DB

== 1. Browse by Cuisine Region ==
Hans -> UI : openRecipeDiscoveryPage()
UI --> Hans : displayDiscoveryPage()

Hans -> UI : selectRegion("Turkey")
UI -> DS : getRecipesByRegion("Turkey")
activate DS
DS -> DB : query DishVariety / Recipe by region
DB --> DS : Turkish recipes\n(Lahmacun, Dolma, Kebab, ...)
DS --> UI : filtered recipe list
deactivate DS
UI --> Hans : displayTurkishRecipes()

== 2. Filter Recipes by Allergen ==
Hans -> UI : addAllergenFilter("Mushroom")
UI -> DS : filterRecipesByAllergen(currentRecipes, "Mushroom")
activate DS
DS -> DB : exclude recipes containing\nIngredient linked to Allergen("Mushroom")
DB --> DS : safe recipe list
DS --> UI : allergen-safe recipes
deactivate DS
UI --> Hans : displayUpdatedRecipes()

== 3. Browse Recipe Categories and Select Dish Variety ==
Hans -> UI : browseRecipeCategories()
UI -> DS : getDishGenres()
activate DS
DS -> DB : fetch DishGenre list
DB --> DS : categories
DS --> UI : category list
deactivate DS
UI --> Hans : displayCategories()

Hans -> UI : selectDishGenre("Kebab")
UI -> DS : getDishVarieties("Kebab")
activate DS
DS -> DB : fetch DishVariety for genre = Kebab
DB --> DS : Eggplant Kebab,\nTray Kebab, Adana Kebab, ...
DS --> UI : kebab varieties
deactivate DS
UI --> Hans : displayDishVarieties()

Hans -> UI : selectDishVariety("Adana Kebab")
UI -> RS : getRecipesForDishVariety("Adana Kebab")
activate RS
RS -> DB : fetch Recipe list with ratings
DB --> RS : Baha's, Baran's,\nHikmet's recipes + ratings
RS --> UI : community recipes sorted by rating
deactivate RS
UI --> Hans : displayCommunityRecipesWithRatings()

== 4. Select Highest Rated Recipe ==
Hans -> UI : selectRecipe("Hikmet's Adana Kebab")
UI -> RS : getRecipeDetails(hikmetRecipeId)
activate RS
RS -> DB : fetch Recipe + RecipeIngredient + Step + Video + Story
DB --> RS : complete recipe details\n(default servingSize = 2)
RS --> UI : recipe details
deactivate RS
UI --> Hans : displayRecipePage()

== 5. Adjust Serving Size ==
Hans -> UI : adjustServingSize(1)
UI -> RS : recalculateQuantities(hikmetRecipeId, 1)
activate RS
RS -> DB : fetch RecipeIngredient list
DB --> RS : ingredient quantities for 2 servings
RS --> RS : scale each RecipeIngredient
RS --> UI : recalculated ingredient quantities
deactivate RS
UI --> Hans : displayUpdatedIngredientQuantities()

== 6. View Ingredient Substitution and Select Substitute ==
Hans -> UI : clickIngredient("Cumin")
UI -> IS : getSubstitutions("Cumin")
activate IS
IS -> DB : fetch IngredientSubstitution\nfor original = Cumin
DB --> IS : Black Pepper
IS --> UI : suggested substitutes
deactivate IS
UI --> Hans : displaySubstituteSuggestion("Black Pepper")

Hans -> UI : selectSubstitute("Black Pepper")
UI -> IS : applySubstitution(hikmetRecipeId,\n"Cumin", "Black Pepper")
activate IS
IS -> DB : update ingredient list with substitute
DB --> IS : updated ingredient list
IS --> UI : updated ingredient list
deactivate IS
UI --> Hans : displayUpdatedIngredientList()

== 7. Start Step-by-Step Video Guide ==
Hans -> UI : startStepByStepVideoGuide()
UI -> MS : getVideoGuide(hikmetRecipeId)
activate MS
MS -> DB : fetch Video + Annotation + Step
DB --> MS : video guide data
MS --> UI : ordered steps with video annotations
deactivate MS
UI --> Hans : playVideoGuide()

loop for each cooking step
    Hans -> UI : nextStep()
    UI -> MS : getNextAnnotatedStep()
    activate MS
    MS --> UI : step description + video timestamp
    deactivate MS
    UI --> Hans : displayStepWithVideoAnnotation()
end

== 8. Read Recipe Story ==
Hans -> UI : openRecipeStory()
UI -> RS : getRecipeStory(hikmetRecipeId)
activate RS
RS -> DB : fetch Story
DB --> RS : Hikmet's personal story
RS --> UI : story content
deactivate RS
UI --> Hans : displayRecipeStory()

== 9. Finish Cooking ==
Hans -> UI : finishCooking()
UI --> Hans : mealCompleted()

@enduml
```

</details>
