# White Collar Worker / Home Cook

## User Profile

<table>
  <tr>
    <td><img src="https://github.com/user-attachments/assets/1593fca1-434d-4e2b-8a91-beb0ad8b044b" width="180"/></td>
    <td>
      <strong> Ayşe Yılmaz</strong><br>
      Female / 30 years old<br>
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
* She types "green beans" into the search bar
* The system displays the classic green bean recipe as the main result, with an "Alternatives" icon on the recipe card
* She clicks the Alternatives icon and the system navigates to a dedicated alternatives page listing different versions contributed by grandmothers and home cooks from various regions
* The system orders the recipes from highest to lowest community rating
* She applies an ingredient filter by entering the ingredients they currently have at home
* The system dynamically updates the list, filtering out recipes that require ingredients they do not have
* She browses the sorted and filtered results, read the contributor story, and watch the video demonstration of their chosen recipe
* She selects the recipe and the system displays the full recipe page with ingredients, measurements, step-by-step instructions, and serving size
* She follows the recipe and cook the dish
* After finishing, they return to the recipe page and tap "I Made This – Give Feedback"
* She submits a star rating and a written comment
* The system saves the feedback and updates the recipe's community rating

## Criteria

* 1.1.2 The user shall be able to access all features without re-logging in once authenticated.
* 1.2.1 The user shall be able to view a recipe including ingredients, tools, steps, video explanation, and story.

* 1.2.2 The system shall display alternative recipe versions belonging to the same dish variety.

* 1.4.1.1 The user shall be able to search dishes by dish name.

* 1.4.3 The user shall be able to filter dishes based on available ingredients.

* 1.5.1 The user shall be able to rate a recipe.

* 1.5.2 The user shall be able to submit a written comment as feedback for a recipe.

* 2.1.1.1 The system shall allow Learners to view recipes but not create any.

* 2.5.2 The system shall always sort community recipes based on their rating while listing them.

See [Requirements](https://github.com/bounswe/bounswe2026group10/wiki/Requirements).
## Mock-up

<table>
<tr>
<td align="center">
Screen 1 – Home Page<br>
<img src="https://github.com/user-attachments/assets/7cd1f754-77db-4fbd-913d-9f65de8871dd" width="200" height="400"/>
</td>

<td align="center">
Screen 2 – Search Results<br>
<img src="https://github.com/user-attachments/assets/a2569ab0-c658-4c53-9e06-401f66ddcb7c" width="200" height="400"/>
</td>

<td align="center">
Screen 3 – Alternatives<br>
<img src="https://github.com/user-attachments/assets/cbee5756-a90e-4abc-abf9-4ddbcc0497e3" width="200" height="400"/>
</td>
</tr>

<tr>
<td align="center">
Screen 4 – Recipe Detail<br>
<img src="https://github.com/user-attachments/assets/27030ee7-0389-463f-911b-d4c9bae2bada" width="200" height="400"/>
</td>

<td align="center">
Screen 5 – Feedback<br>
<img src="https://github.com/user-attachments/assets/250a3912-7a9a-440f-821d-0f0d1dbf3ebb" width="200" height="400"/>
</td>

<td></td>
</tr>
</table>