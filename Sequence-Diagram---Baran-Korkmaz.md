## Sequence Diagram

This is a sequence diagram for the scenario 1:
<img width="1988" height="2978" alt="aa" src="https://github.com/user-attachments/assets/b168d522-d303-4c76-8d0f-0d61d1a88f92" />


## PlantUML Source Code

<details>
<summary>Click to expand PlantUML code</summary>

```plantuml
@startuml Sequence_Diagram_Scenario1

skinparam sequenceArrowThickness 1.5
skinparam sequenceParticipantBackgroundColor #FFFDE7
skinparam sequenceParticipantBorderColor #F57F17
skinparam sequenceLifeLineBorderColor #F57F17
skinparam sequenceArrowColor #555555
skinparam sequenceGroupBorderColor #F57F17
skinparam sequenceGroupBackgroundColor #FFF9E6
skinparam shadowing false
skinparam noteBorderColor #F57F17
skinparam noteBackgroundColor #FFFDE7

title Scenario 1: Retired Teacher (Cook) Shares Heritage Recipe

actor "Elif (Cook)" as Cook

box "System" #F5F5F5
  participant "RecipeController" as RC
  participant "RecipeParserService" as RPS
  participant "UnitConversionService" as UCS
  participant "TranslationService" as TS
  participant "SubstitutionService" as SS
  participant "AllergenDietaryService" as ADS
end box

box "Database" #E8F5E9
  participant "RecipeRepository" as RR
  participant "MediaRepository" as MR
  participant "IngredientRepository" as IR
end box

== Recipe Creation ==

Cook -> RC : createCommunityRecipe()
activate RC

  RC -> RR : saveRecipeDraft(recipe)
  activate RR
  RR --> RC : recipeId
  deactivate RR

== Upload Media ==

Cook -> RC : uploadMedia(videoFile, photoFiles)
activate RC
  RC -> MR : saveMedia(mediaFiles)
  activate MR
  MR --> RC : mediaList
  deactivate MR
  RC -> RR : attachMedia(recipeId, mediaList)
  activate RR
  RR --> RC : ok
  deactivate RR
RC --> Cook : mediaUploadConfirmed
deactivate RC

== Input Narrative Text ==

Cook -> RC : inputNarrativeText(rawText)
activate RC

  RC -> RPS : parseFromText(rawText)
  activate RPS
    note right of RPS
      Auto-parses narrative into
      structured sections:
      ingredients, tools, steps
    end note
    RPS -> IR : lookupIngredients(parsedNames)
    activate IR
    IR --> RPS : ingredientList
    deactivate IR
    RPS --> RC : parsedRecipe (RecipeIngredient[], Step[], Tool[])
  deactivate RPS

  ' Unit Conversion (automatic)
  RC -> UCS : convertUnit(value, fromUnit, toUnit)
  activate UCS
  note right of UCS
    Automatically converts
    traditional → metric /
    imperial / standardized units
  end note
  UCS --> RC : convertedIngredients
  deactivate UCS

  ' Translation (automatic)
  RC -> TS : translateRecipe(recipe, targetLanguage)
  activate TS
  TS --> RC : translatedRecipe
  deactivate TS

  ' Substitution suggestions (automatic)
  RC -> SS : suggestSubstitutions(ingredient)
  activate SS
  note right of SS
    Example:
    Pepper Paste →
    Tomato Paste + Smoked Paprika
  end note
  SS -> IR : readSubstitutions(ingredientId)
  activate IR
  IR --> SS : IngredientSubstitution[]
  deactivate IR
  SS --> RC : substitutionList
  deactivate SS

  ' Allergen & Dietary tagging (automatic)
  RC -> ADS : detectAllergens(recipe)
  activate ADS
  ADS --> RC : allergenList
  deactivate ADS

  RC -> ADS : tagDietaryChoices(recipe)
  activate ADS
  ADS --> RC : dietaryTags
  deactivate ADS

  RC -> RR : saveParsedDraft(recipeId, parsedRecipe)
  activate RR
  RR --> RC : ok
  deactivate RR

RC --> Cook : showParsedDraft(ingredients, tools, steps)
deactivate RC

== Input Recipe Story ==

Cook -> RC : inputRecipeStory(storyText)
activate RC
  RC -> RR : saveStory(recipeId, Story{text, type=PERSONAL})
  activate RR
  RR --> RC : ok
  deactivate RR
RC --> Cook : storyConfirmed
deactivate RC

== Review Parsed Draft ==

Cook -> RC : reviewParsedDraft(recipeId)
activate RC
  RC -> RR : getParsedDraft(recipeId)
  activate RR
  RR --> RC : draftRecipe
  deactivate RR
RC --> Cook : displayDraft(ingredients, tools, steps)
deactivate RC

== Review Substitution Suggestion ==

Cook -> RC : reviewSubstitutionSuggestions(recipeId)
activate RC
  RC -> RR : getSubstitutions(recipeId)
  activate RR
  RR --> RC : substitutionList
  deactivate RR
RC --> Cook : displaySubstitutions(substitutionList)
deactivate RC

Cook -> RC : approveSubstitution(recipeId, substitutionId)
activate RC
  RC -> RR : saveApprovedSubstitution(recipeId, substitutionId)
  activate RR
  RR --> RC : ok
  deactivate RR
RC --> Cook : substitutionApproved
deactivate RC

== Review Unit Conversions ==

Cook -> RC : reviewUnitConversions(recipeId)
activate RC
  RC -> RR : getConvertedIngredients(recipeId)
  activate RR
  RR --> RC : convertedIngredients
  deactivate RR
RC --> Cook : displayUnitOptions(metric, imperial, standardized)
deactivate RC

Cook -> RC : confirmUnitPreference(unit: "metric")
activate RC
  RC -> RR : updateIngredientUnits(recipeId, preferredUnit)
  activate RR
  RR --> RC : ok
  deactivate RR
RC --> Cook : unitsUpdated
deactivate RC

== Verify Translations ==

Cook -> RC : verifyTranslations(recipeId)
activate RC
  RC -> RR : getTranslatedRecipe(recipeId)
  activate RR
  RR --> RC : translatedRecipe
  deactivate RR
RC --> Cook : displayTranslations(translatedRecipe)
deactivate RC

Cook -> RC : confirmTranslations(recipeId)
activate RC
  RC -> RR : markTranslationsVerified(recipeId)
  activate RR
  RR --> RC : ok
  deactivate RR
RC --> Cook : translationsConfirmed
deactivate RC

== Review Dietary & Allergen Tags ==

Cook -> RC : reviewDietaryAllergenTags(recipeId)
activate RC
  RC -> RR : getTaggedRecipe(recipeId)
  activate RR
  RR --> RC : allergenList, dietaryTags
  deactivate RR
RC --> Cook : displayTags(allergenList, dietaryTags)
deactivate RC

Cook -> RC : confirmTags(recipeId)
activate RC
  RC -> RR : markTagsReviewed(recipeId)
  activate RR
  RR --> RC : ok
  deactivate RR
RC --> Cook : tagsConfirmed
deactivate RC

== Publish to Archive ==

Cook -> RC : publishRecipe(recipeId)
activate RC
  RC -> RR : setRecipeStatus(recipeId, type=COMMUNITY, published=true)
  activate RR
  RR --> RC : publishedRecipe
  deactivate RR
RC --> Cook : recipePublishedConfirmation
deactivate RC

@enduml

</details>