




## Sequence Diagram

Sequence Diagram for Use Case Scenario 1:

<img width="1026" height="753" alt="sequence_diagram" src="https://github.com/user-attachments/assets/12e8d794-60e7-4276-a30d-26253aa7d98e" />


## PlantUML Source Code

<details>
<summary>Click to expand PlantUML code</summary>

```plantuml
@startuml Sequence_Diagram

skinparam shadowing false
skinparam sequence {
  ArrowColor #555555
  LifeLineBorderColor #F57F17
  LifeLineBackgroundColor #FFFDE7
  ParticipantBorderColor #F57F17
  ParticipantBackgroundColor #FFFDE7
  ActorBorderColor #F57F17
  BoxBorderColor #E0E0E0
  BoxBackgroundColor #FAFAFA
  DividerBackgroundColor #FFF8E1
  GroupBorderColor #F57F17
}

title Use Scenario 1 Sequence Diagram

actor "Cook" as Cook

participant "RecipeController" as RC
participant "RecipeParserService" as RPS
participant "UnitConversionService" as UCS
participant "SubstitutionService" as SS
participant "AllergenDietaryService" as ADS
participant "TranslationService" as TS
database "RecipeDatabase" as DB

== 1. Create Community Recipe ==

Cook -> RC : createCommunityRecipe(recipe : Recipe)
activate RC

== 2. Parse Narrative Text ==

RC -> RPS : parseFromText(recipeText : String)
activate RPS
RPS --> RC : recipe : Recipe
deactivate RPS

== 3. Unit Conversions ==

RC -> UCS : convertUnit(traditionalUnit : String, nonTraditionalUnit : String)
activate UCS
UCS --> RC : result : double
deactivate UCS

RC -> UCS : convertTraditionalToMetric(expression : String)
activate UCS
UCS --> RC : result : double
deactivate UCS

== 4. Ingredient Substitution Suggestions ==

RC -> SS : suggestSubstitutions(ingredient : Ingredient)
activate SS
SS --> RC : substitutions : List<IngredientSubstitution>
deactivate SS

== 5. Allergen Detection & Dietary Tagging ==

RC -> ADS : detectAllergens(recipe : Recipe)
activate ADS
ADS --> RC : allergens : List<Allergen>
deactivate ADS

RC -> ADS : tagDietaryChoices(recipe : Recipe)
activate ADS
ADS --> RC : dietaryTags : List<DietaryTag>
deactivate ADS

== 6. Translation ==

RC -> TS : translateRecipe(recipe : Recipe, targetLanguage : String)
activate TS
TS --> RC : translatedRecipe : Recipe
deactivate TS

== 7. Save to Database ==

RC -> DB : save(recipe : Recipe)
activate DB
DB --> RC : confirmation
deactivate DB

RC --> Cook : recipePublished
deactivate RC

@enduml


```

</details>
