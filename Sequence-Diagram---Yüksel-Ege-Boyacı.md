Scenario 3 - Class Diagram
<img width="2163" alt="Scenario_3_Sequence_Diagram" src="https://github.com/user-attachments/assets/dd326b93-71d1-48d0-bb15-6eab01635851" />


## PlantUML Source Code

<details>
<summary>Click to expand PlantUML code</summary>

```plantuml
```
@startuml Scenario_3_Sequence_Diagram
title Scenario 3: Erasmus Learner Discovers Turkish Cuisine\nHans Müller (Learner)

skinparam sequenceMessageAlign center
skinparam responseMessageBelowArrow true
skinparam maxMessageSize 220
skinparam sequenceGroupBorderColor #555555
skinparam sequenceGroupBackgroundColor #F5F5F5
skinparam noteBorderColor #888888
skinparam noteBackgroundColor #FFFDE7
skinparam ParticipantPadding 20
skinparam BoxPadding 15

actor "Hans Müller\n(Learner)" as Hans
participant "UI / Frontend" as UI
participant "Learner" as LearnerObj
participant "DishVariety" as DishVarietyObj
participant "Recipe" as RecipeObj
participant "RecipeIngredient" as RecIngObj
participant "AllergenDietaryService" as AllergenSvc
participant "SubstitutionService" as SubSvc
participant "Video" as VideoObj
participant "Story" as StoryObj
database "Platform DB" as DB

== Pre-condition: Hans is already authenticated ==

note over Hans, DB
  Hans is already registered and logged in as a Learner.
  allergens : List<Allergen> = [] initially.
  Session token is stored client-side.
end note

Hans -> UI: Open application & navigate to\nRecipe Discovery page
UI -> DB: fetch Learner profile (sessionToken)
DB --> UI: Learner { userId, username,\nallergens:[], dietaryChoices:[] }

== Discovery: Browse Recipes by Cuisine Region ==

group Browse Recipes by Cuisine Region [FR 5.1.1, 5.1.4]
  Hans -> UI: Select region = "Turkey"
  UI -> LearnerObj: searchDish(query="Turkey")
  LearnerObj -> DB: query(region="Turkey")
  DB --> LearnerObj: List<DishVariety>\n[Lahmacun, Dolma, Kebab, Baklava, ...]
  LearnerObj --> UI: turkishDishVarieties[]
  UI --> Hans: Display Turkish recipe list
end

== Allergen Filtering ==

group Filter Recipes by Allergen [FR 5.1.2, 5.1.4, 5.1.5]
  Hans -> UI: Navigate to allergen filter,\nadd allergen = "Mushroom"

  UI -> LearnerObj: filterByAllergen(allergen=Allergen{name:"Mushroom"})
  LearnerObj -> AllergenSvc: filterByAllergen(recipes=turkishDishVarieties,\nallergen=Allergen{name:"Mushroom"})
  AllergenSvc -> DB: getRecipesByAllergen("Mushroom")
  DB --> AllergenSvc: recipesContainingMushroom[]
  AllergenSvc -> AllergenSvc: exclude mushroom-containing recipes
  AllergenSvc --> LearnerObj: filteredDishVarieties[]\n(mushroom-free Turkish dishes)
  LearnerObj --> UI: filteredDishVarieties[]
  UI --> Hans: Dynamically update displayed list\n(mushroom recipes removed)

  note right of Hans
    FR 5.1.5: Dishes containing
    Mushroom excluded from results.
  end note
end

== Recipe Category Selection ==

group Select Dish Variety → Browse Recipe Categories [FR 5.1.1]
  Hans -> UI: Click "Kebab" category from filtered list
  UI -> LearnerObj: searchDish(query="Kebab")
  LearnerObj -> DB: query(category="Kebab", region="Turkey",\nexclude_allergen="Mushroom")
  DB --> LearnerObj: kebabVarieties : List<DishVariety>\n[Eggplant Kebab, Tray Kebab, Adana Kebab, ...]
  LearnerObj --> UI: kebabVarieties[]
  UI --> Hans: Display kebab varieties list

  Hans -> UI: Select "Adana Kebab"
  UI -> DishVarietyObj: getRecipes()
  DishVarietyObj --> UI: allAdanaRecipes : List<Recipe>
  UI -> DishVarietyObj: sortRecipes(criteria="rating")
  DishVarietyObj -> DB: query(dishVariety="Adana Kebab",\nsortBy=averageRating DESC)
  DB --> DishVarietyObj: sortedRecipes [\n  {recipeId:301, author:"Hikmet", averageRating:4.9},\n  {recipeId:302, author:"Baha",   averageRating:4.5},\n  {recipeId:303, author:"Baran",  averageRating:4.2}\n]
  DishVarietyObj --> UI: communityRecipes[] sorted by rating
  UI --> Hans: Display "Adana Kebab's from the Community"\nHikmet (4.9★) · Baha (4.5★) · Baran (4.2★)
end

== Recipe Selection: Highest Rated ==

group View Community Recipes with Ratings → Select Highest Rated Recipe [FR 2.1.3, 2.1.4, 5.1.6]
  note over Hans
    Hans reviews ratings; selects
    Hikmet's recipe (recipeId=301, highest rated).
  end note

  Hans -> UI: Select Hikmet's Adana Kebab (recipeId=301)
  UI -> LearnerObj: viewRecipe(recipe=Recipe{recipeId:301})
  LearnerObj -> RecipeObj: getIngredients()
  RecipeObj -> DB: fetchRecipeIngredients(recipeId=301)
  DB --> RecipeObj: ingredients : List<RecipeIngredient>\n[ {Lamb mince, qty:400, unit:"g"},\n  {Cumin, qty:2, unit:"tsp"},\n  {Red pepper flakes, qty:1, unit:"tsp"}, ... ]
  RecipeObj --> LearnerObj: ingredients (for servingSize=2)

  LearnerObj -> RecipeObj: getSteps()
  DB --> RecipeObj: steps : List<Step>
  RecipeObj --> LearnerObj: steps[]

  LearnerObj --> UI: recipeDetails\n{ recipeId:301, servingSize:2,\n  ingredients[], steps[], video, story }
  UI --> Hans: Display Hikmet's Adana Kebab\n(ingredients for 2 servings by default)
end

== Customization: Adjust Serving Size ==

group Adjust Serving Size → View Recalculated Ingredient Quantities [FR 2.1.5, 2.1.6, 2.1.7, NFR 1.1.2]
  Hans -> UI: Change serving size: 2 → 1
  UI -> LearnerObj: adjustServingSize(recipe=Recipe{recipeId:301}, servings=1)
  LearnerObj -> RecipeObj: recalculateQuantities(desiredServings=1)
  RecipeObj -> RecipeObj: scaleFactor = desiredServings / servingSize\n= 1 / 2 = 0.5

  loop for each RecipeIngredient in ingredients
    RecipeObj -> RecIngObj: scaleQuantity(factor=0.5)
    RecIngObj --> RecipeObj: scaledIngredient
  end

  RecipeObj --> LearnerObj: updatedIngredients : List<RecipeIngredient>\n[ {Lamb mince, qty:200, unit:"g"},\n  {Cumin, qty:1, unit:"tsp"},\n  {Red pepper flakes, qty:0.5, unit:"tsp"}, ... ]
  LearnerObj --> UI: updatedIngredients[]
  UI --> Hans: Dynamically update ingredient list\n(no full page reload)

  note right of UI
    NFR 1.1.2: Quantities updated
    dynamically without full page reload.
  end note
end

== Customization: Ingredient Substitution ==

group View Ingredient Substitution → Select Substitute [FR 4.1.1, 4.1.2, 4.1.3, 4.1.4]
  Hans -> UI: Click on "Cumin" ingredient
  UI -> RecIngObj: getSubstitutes()
  RecIngObj -> SubSvc: suggestSubstitutions(ingredient=Ingredient{name:"Cumin"})
  SubSvc -> DB: queryOntology(ingredientId="Cumin")
  DB --> SubSvc: substitutions : List<IngredientSubstitution>\n[ {original:Cumin, substitute:BlackPepper, context:"Spice", notes:"Similar warmth"},\n  {original:Cumin, substitute:Caraway,    context:"Spice", notes:"Milder aroma"} ]
  SubSvc --> RecIngObj: substitutions[]
  RecIngObj --> UI: substitutions[]
  UI --> Hans: Display substitution panel\n"Substitute for Cumin:\n· Black Pepper (High suitability)\n· Caraway (Medium suitability)"

  Hans -> UI: Select "Black Pepper" as substitute
  UI -> RecipeObj: getSubstitutions(ingredient=Ingredient{name:"Cumin"})
  RecipeObj -> RecIngObj: update ingredient reference\n(Cumin → BlackPepper)
  RecIngObj --> RecipeObj: updated RecipeIngredient
  RecipeObj --> UI: updatedIngredients[]\n(Cumin replaced by Black Pepper)
  UI --> Hans: Ingredient list updated\n(Cumin → Black Pepper)
end

== Cooking Experience: Step-by-Step Video Guide ==

group Start Step-by-Step Video Guide → Follow Steps with Video Annotations [FR 2.1.1, 2.1.2]
  Hans -> UI: Prepare ingredients, begin cooking\nClick "Start Step-by-Step Video Guide"
  UI -> RecipeObj: getVideo()
  RecipeObj -> DB: fetchVideo(recipeId=301)
  DB --> RecipeObj: Video { videoId:101, url:"...", duration:900,\nannotations:[] }
  RecipeObj --> UI: video : Video

  UI -> VideoObj: getAnnotations()
  VideoObj -> DB: fetchAnnotations(videoId=101)
  DB --> VideoObj: annotations : List<Annotation>\n[ {timestamp:30,  technique:"Kneading Technique"},\n  {timestamp:120, technique:"Shaping Technique"},\n  {timestamp:300, technique:"Grilling Technique"}, ... ]
  VideoObj --> UI: annotations[]

  UI -> RecipeObj: getSteps()
  RecipeObj --> UI: steps : List<Step>\n[ {stepNo:1, desc:"Mix lamb mince with spices", videoTimestamp:0},\n  {stepNo:2, desc:"Shape into kebabs on skewers", videoTimestamp:120},\n  {stepNo:3, desc:"Grill over charcoal", videoTimestamp:300}, ... ]

  UI --> Hans: Display Step 1 with video footage\n+ technique annotation overlay

  loop Each cooking step [FR 2.1.2]
    Hans -> UI: Click "Next Step"
    UI -> UI: advance to next Step in steps[]
    UI --> Hans: Display next step with synced video clip\n+ technique annotation overlay at videoTimestamp
  end
end

== Cooking Experience: Read Recipe Story ==

group Read Recipe Story [FR 2.1.1]
  note over Hans
    While kebab is cooking on the grill,
    Hans navigates to the Story tab.
  end note

  Hans -> UI: Navigate to "Story" tab on\nHikmet's recipe page
  UI -> RecipeObj: getStory()
  RecipeObj -> DB: fetchStory(recipeId=301)
  DB --> RecipeObj: Story { storyId:501, storyType:PERSONAL,\nauthor:Hikmet,\ntext:"Growing up in Adana, my grandmother\nalways insisted on hand-kneading..." }
  RecipeObj --> UI: story : Story
  UI --> Hans: Display Hikmet's personal story\nand background about his Adana Kebab
end

== Completion ==

note over Hans
  Cooking timer completes.
  Hans finishes the final steps
  and enjoys his Adana Kebab meal.
end note

@enduml
```

</details>