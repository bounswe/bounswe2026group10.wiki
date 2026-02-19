# White Collar Worker / Home Cook

## User Profile

<table>
  <tr>
    <td><img src="https://github.com/user-attachments/assets/1593fca1-434d-4e2b-8a91-beb0ad8b044b" width="180"/></td>
    <td>
      <strong>White Collar Worker / Home Cook</strong><br>
      Female / ~30 years old<br>
      Office professional living alone in the city<br>
      Moderate cooking experience, comfortable with traditional dishes<br>
      Interested in exploring new recipe variations<br>
      Registered user of the platform with the <strong>Learner</strong> role
    </td>
  </tr>
</table>

## Goals
* Wants to try a different version of a green bean dish after coming home from work
* Finds the recipe and sorts the alternatives by most liked
* Filters the alternatives based on the ingredients they have at home
* Cooks the selected recipe by following the instructions
* Leaves feedback after cooking

## Pre-Conditions
* User is already registered on the platform
* The platform contains multiple green bean recipe variations uploaded by community members
* Recipes have associated ratings and user reviews
* Available ingredients can be entered manually during filtering

## Scenario
* User opens the platform after coming home from work, their session is active and they are already logged in
* They type "green beans" into the search bar
* The system displays the classic green bean recipe as the main result, with an "Alternatives" icon on the recipe card
* They click the Alternatives icon and the system navigates to a dedicated alternatives page listing different versions contributed by grandmothers and home cooks from various regions
* They apply the "Most Liked" sort option and the system re-orders the recipes from highest to lowest community rating
* They apply an ingredient filter by entering the ingredients they currently have at home
* The system dynamically updates the list, filtering out recipes that require ingredients they do not have
* They browse the sorted and filtered results, read the contributor story, and watch the video demonstration of their chosen recipe
* They select the recipe and the system displays the full recipe page with ingredients, measurements, step-by-step instructions, and serving size
* They follow the recipe and cook the dish
* After finishing, they return to the recipe page and tap "I Made This – Give Feedback"
* They submit a star rating and a written comment
* The system saves the feedback and updates the recipe's community rating

## Criteria
* 1.1.3 The system shall maintain the user's authenticated session so that a previously registered user can access all features without re-logging in.
* 2.1.3 The system shall display the primary recipe result with an "Alternatives" icon that navigates the user to a dedicated alternatives page.
* 2.1.4 The system shall display alternative recipe versions on a separate page, each showing contributor name, region, rating, and a video thumbnail.
* 2.1.5 The system shall display full recipe details including an ingredient list with measurements, step-by-step cooking instructions, and serving size.
* 2.1.6 The system shall provide a video demonstration with technique annotations for each recipe.
* 2.1.7 The system shall display a contributor story alongside each recipe, providing cultural and personal context from the recipe's source.
* 5.1.3 The user shall be able to search for recipes by dish name or ingredient keyword.
* 5.1.4 The user shall be able to sort alternative recipes by community rating (most liked), newest, or regional origin.
* 5.1.5 The user shall be able to filter alternative recipes based on ingredients they currently have available.
* 5.1.6 The system shall dynamically update the displayed recipe list in real time as the user applies or removes ingredient filters.
* 6.1.1 The user shall be able to submit a star rating and written comment as feedback after cooking a recipe.
* 6.1.2 The system shall update the recipe's community rating upon receiving new user feedback.

See [Requirements](https://github.com/bounswe/bounswe2026group10/wiki/Requirements).

## Mock-up

| Screen 1 – Home Page | Screen 2 – Search Results | Screen 3 – Alternatives | Screen 4 – Recipe Detail | Screen 5 – Feedback |
|---|---|---|---|---|
| <img src="https://github.com/user-attachments/assets/7cd1f754-77db-4fbd-913d-9f65de8871dd" width="150"/> | <img src="https://github.com/user-attachments/assets/a2569ab0-c658-4c53-9e06-401f66ddcb7c" width="150"/> | <img src="https://github.com/user-attachments/assets/cbee5756-a90e-4abc-abf9-4ddbcc0497e3" width="150"/> | <img src="https://github.com/user-attachments/assets/27030ee7-0389-463f-911b-d4c9bae2bada" width="150"/> | <img src="https://github.com/user-attachments/assets/250a3912-7a9a-440f-821d-0f0d1dbf3ebb" width="150"/> |