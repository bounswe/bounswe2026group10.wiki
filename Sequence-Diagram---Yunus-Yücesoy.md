




## Sequence Diagram

This is a sequence diagram for the scenario 2:

<img width="1392" alt="Scenario2_Sequence" src="https://github.com/user-attachments/assets/0dd4d7a6-f972-4a21-afd7-01d8e04feca2" />



## PlantUML Source Code

<details>
<summary>Click to expand PlantUML code</summary>

```plantuml
@startuml Scenario2_Sequence
!theme plain
skinparam sequenceMessageAlign center
skinparam responseMessageBelowArrow true
skinparam shadowing false
skinparam backgroundColor #FFFFFF

title Scenario 2 – White Collar Worker / Home Cook\nSequence Diagram (Main Flow)

actor "Ayşe Yılmaz\n(Learner)" as Learner
participant "RecipeSearchUI" as UI
participant "RecipeBrowseService" as Service
participant "DishVariety" as DV
participant "Recipe" as Recipe
participant ":Learner\n(logged-in User)" as AuthUser
participant "Rating" as Rating
participant "Comment" as Comment

== Access & Search ==
Learner -> UI : open platform (session active)
activate UI

Learner -> UI : search dish by name\n("green beans")
UI -> Service : searchDish("green beans")
activate Service
Service -> AuthUser : searchDish("green beans")
activate AuthUser
AuthUser --> Service : List<DishVariety>
deactivate AuthUser
Service -> DV : getRecipes()
activate DV
DV --> Service : mainRecipe
deactivate DV
Service --> UI : search results\n(main recipe + alternatives link)
deactivate Service
UI --> Learner : display search results

== View Alternatives & Sort ==
Learner -> UI : click Alternatives
UI -> Service : getAlternativeVersions(dishVariety)
activate Service
Service -> DV : getAlternativeVersions()
activate DV
DV --> Service : List<Recipe>
deactivate DV
Service -> DV : sortRecipes("rating")
activate DV
DV --> Service : sorted list
deactivate DV
Service --> UI : alternative recipes\n(sorted by rating)
deactivate Service
UI --> Learner : show alternatives list

== Filter by Ingredients ==
Learner -> UI : set filter\n(available ingredients)
UI -> Service : filterByIngredients(dishVariety, ingredients)
activate Service
Service -> DV : getAlternativeVersions()
activate DV
DV --> Service : List<Recipe>
deactivate DV
note right of Service : exclude recipes requiring\nmissing ingredients
Service --> UI : filtered list
deactivate Service
UI --> Learner : updated list

== View Full Recipe Detail ==
Learner -> UI : select recipe
UI -> Service : getRecipeDetail(recipe)
activate Service
Service -> Recipe : getIngredients()
activate Recipe
Recipe --> Service : List<RecipeIngredient>
deactivate Recipe
Service -> Recipe : getSteps()
activate Recipe
Recipe --> Service : List<Step>
deactivate Recipe
Service -> Recipe : getTools()
activate Recipe
Recipe --> Service : List<Tool>
deactivate Recipe
Service -> Recipe : getStory()
activate Recipe
Recipe --> Service : Story
deactivate Recipe
Service -> Recipe : getVideo()
activate Recipe
Recipe --> Service : Video
deactivate Recipe
Service --> UI : full recipe detail
deactivate Service
UI --> Learner : display ingredients, tools,\nsteps, serving size, story, video

== Submit Feedback ==
Learner -> UI : "I Made This – Give Feedback"
Learner -> UI : submit star rating\n(1-5 stars)
UI -> Service : rateRecipe(recipe, stars)
activate Service
Service -> AuthUser : rateRecipe(recipe, stars)
activate AuthUser
AuthUser -> Rating : create(stars, user, recipe)
activate Rating
Rating --> AuthUser : ok
deactivate Rating
note right of Service : system updates\nrecipe community rating
AuthUser --> Service : ok
deactivate AuthUser
Service --> UI : saved
deactivate Service

Learner -> UI : submit written comment
UI -> Service : submitComment(recipe, text)
activate Service
Service -> AuthUser : submitComment(recipe, text)
activate AuthUser
AuthUser -> Comment : create(text, user, recipe)
activate Comment
Comment --> AuthUser : ok
deactivate Comment
AuthUser --> Service : ok
deactivate AuthUser
Service --> UI : saved
deactivate Service

UI --> Learner : "Feedback saved"
UI --> Learner : recipe rating updated

@enduml

```

</details>
