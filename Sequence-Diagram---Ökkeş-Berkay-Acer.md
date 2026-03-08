## Sequence Diagram

This is a sequence diagram for the scenario 2:

![Scenario2_WhiteCollarWorker_HomeCook](https://github.com/user-attachments/assets/7de908e0-2859-4f7b-9f98-efb0eafdda85)




## PlantUML Source Code

<details>
<summary>Click to expand PlantUML code</summary>

```plantuml
@startuml Scenario2_WhiteCollarWorker_HomeCook

title Scenario 2 - White Collar Worker / Home Cook\nSequence Diagram (Main Flow)

skinparam sequenceArrowThickness 1.5
skinparam sequenceParticipantBorderColor #333333
skinparam sequenceParticipantBackgroundColor #E8F4FD
skinparam sequenceParticipantFontStyle Bold
skinparam sequenceParticipantFontSize 12
skinparam sequenceGroupBorderColor #E6A817
skinparam sequenceGroupBackgroundColor #FFF9E6
skinparam sequenceGroupFontColor #7A5800
skinparam sequenceGroupFontStyle Bold
skinparam sequenceLifeLineBorderColor #AAAAAA
skinparam sequenceMessageFontSize 11
skinparam backgroundColor white
skinparam shadowing false

actor "Ayşe Yılmaz\n(Learner)" as User
participant "RecipeSearchUI" as UI
participant "RecipeBrowseService" as Service
participant "DishVariety" as DV
participant "Recipe" as R
participant ":Learner\n(logged-in User)" as LU
participant "Rating" as RT
participant "Comment" as CM

== Access & Search ==

User -> UI : open platform (session active)
User -> UI : search dish by name\n("green beans")
UI -> Service : searchDish("green beans")
Service -> DV : searchDish("green beans")
DV --> Service : List<DishVariety>
Service -> R : getRecipes()
R --> Service : mainRecipe
Service --> UI : search results\n(main recipe + alternatives link)
UI --> User : display search results

== View Alternatives & Sort ==

User -> UI : click Alternatives
UI -> Service : getAlternativeVersions(dishVariety)
Service -> R : getAlternativeVersions()
R --> Service : List<Recipe>
Service -> R : sortRecipes("rating")
R --> Service : sorted list
Service --> UI : alternative recipes\n(sorted by rating)
UI --> User : show alternatives list

== Filter by Ingredients ==

User -> UI : set filter\n(available ingredients)
UI -> Service : filterByIngredients(dishVariety, ingredients)
Service -> R : getAlternativeVersions()
R --> Service : List<Recipe>
Service -> R : exclude recipes requiring\nmissing ingredients
R --> Service : filtered list
Service --> UI : filtered list
UI --> User : updated list

== View Full Recipe Detail ==

User -> UI : select recipe
UI -> Service : getRecipeDetail(recipe)
Service -> R : getIngredients()
R --> Service : List<RecipeIngredient>
Service -> R : getSteps()
R --> Service : List<Step>
Service -> R : getTools()
R --> Service : List<Tool>
Service -> R : getStory()
R --> Service : Story
Service -> R : getVideo()
R --> Service : Video
Service --> UI : full recipe detail
UI --> User : display ingredients, tools,\nsteps, serving size, story, video

== Submit Feedback ==

User -> UI : "I Made This – Give Feedback"
User -> UI : submit star rating\n(1-5 stars)
UI -> Service : rateRecipe(recipe, stars)
Service -> LU : rateRecipe(recipe, stars)
LU -> RT : create(stars, user, recipe)
RT --> LU : ok
LU --> Service : ok
Service -> Service : system updates\nrecipe community rating
Service --> UI : saved
UI --> User : recipe rating updated

User -> UI : submit written comment
UI -> Service : submitComment(recipe, text)
Service -> LU : submitComment(recipe, text)
LU -> CM : create(text, user, recipe)
CM --> LU : ok
LU --> Service : ok
Service --> UI : saved
UI --> User : "Feedback saved"

@enduml


```

</details>
