# Erasmus Learner Discovers Turkish Cuisine

## User Profile

| | |
|---|---|
| ![Hans Müller](https://encrypted-tbn0.gstatic.com/images?q=tbn:ANd9GcTVoePonpCbpp3cBXp1C-bQeg6KDrWhTUE9XA&s) | **Hans Müller** <br> Erasmus Exchange Student <br> Male / 22 years old <br> Computer Science student from Berlin, Germany, currently studying at a Turkish university <br> Has a mushroom allergy <br> Curious about local culture and food <br> Registered user of the platform with the **Learner** role |

---

## Goals

- Wants to explore authentic Turkish recipes to better understand Turkish culture during his Erasmus exchange.
- Needs to filter out recipes containing allergens (specifically mushrooms) to ensure safe meal preparation.
- Wants to find a community-shared recipe with a good rating he can trust.
- Wants to cook for himself alone, so needs to adjust serving sizes accordingly.
- Needs a substitute for a missing ingredient (cumin) and wants the app to suggest one.
- Wants to follow a step-by-step guided video recipe while cooking.
- Is interested in the personal story behind the recipe he chose.

---

## Pre-Conditions

- Hans is already registered and logged in to the platform as a **Learner**.
- Community members Baha, Baran, and Hikmet have already published their Adana Kebab recipes on the platform, with ratings available.
- Hikmet's recipe has the highest community rating among the three.
- Hikmet has also written a personal story/blog post attached to his recipe.
- The system has ingredient substitution data mapping cumin to black pepper as a suggested alternative.
- The system supports region-based recipe filtering and allergen filtering.

---

## Main Flow

- Hans opens the application and navigates to the recipe discovery page.
- Hans selects **Turkey** as the cuisine region from the region selector.
- The system displays a list of Turkish recipes (e.g., Lahmacun, Dolma, Kebab, etc.).
- Hans navigates to the allergen filter section and adds **Mushroom** to his allergen list.
- The system re-filters the displayed recipes and removes all recipes containing mushrooms from the results.
- Hans browses the filtered list and selects the **Kebab** category.
- The system displays a list of kebab varieties (e.g., Eggplant Kebab, Tray Kebab, Adana Kebab, etc.).
- Hans selects **Adana Kebab**.
- The system displays the **"Adana Kebab's from the Community"** section, showing recipes by Baha, Baran, and Hikmet with their respective ratings.
- Hans reviews the ratings and selects **Hikmet's Adana Kebab recipe**, which has the highest rating.
- The system displays Hikmet's recipe, which is written for **2 servings** by default.
- Hans changes the serving size to **1 person** using the serving size control.
- The system automatically recalculates and updates all ingredient quantities proportionally.
- Hans reviews the ingredient list and notices he does not have **cumin**.
- Hans clicks on the cumin ingredient and views the system's suggested substitutions.
- The system suggests **black pepper** as a substitute for cumin.
- Hans selects black pepper as the substitute, and the system updates the ingredient list accordingly.
- Hans prepares all the listed ingredients and begins the cooking process.
- Hans starts the **step-by-step video guide** provided by the system for Hikmet's recipe.
- The system presents each step sequentially with accompanying video footage.
- While the kebab is cooking, Hans navigates to the **story section** of Hikmet's recipe page.
- Hans reads Hikmet's personal story and background about his Adana Kebab recipe.
- The cooking timer completes; Hans finishes the final steps and enjoys his meal.

---

## Criteria

---

### Functional Requirements

#### 1. User Management

* 1.1.1 The user shall be able to register and log in.
* 1.1.2 The user shall be able to access all features without re-logging in once authenticated.
* 1.1.3 The system shall support Learner, Cook, and Expert roles with role-based permissions.

---

#### 2. Recipe Viewing & Interaction

* 2.1.1 The user shall be able to view a recipe including ingredients, tools, steps, video explanation, and story.
* 2.1.2 The system shall support technique annotations within recipe videos.
* 2.1.3 The system shall display alternative recipe versions belonging to the same dish variety.
* 2.1.4 The user shall be able to sort alternative recipes based on rating, recency, or region.
* 2.1.5 The user shall be able to specify a desired serving size for a selected recipe.
* 2.1.6 The system shall normalize ingredient quantities based on recipe serving and desired user serving.
* 2.1.7 The system shall dynamically update ingredient quantities when the serving size is changed.

---

#### 3. Recipe Normalization & Parsing

* 3.1.1 The system shall convert informal expressions in recipes to formal expressions based on user region and profile.
* 3.1.2 The system shall convert measurement units used in ingredients based on user region.
* 3.1.3 The system shall be able to parse free-form text and voice recordings into a formatted recipe.

---

#### 4. Ingredient Ontology & Substitution

* 4.1.1 The system shall hold ingredient relations based on ingredient ontology.
* 4.1.2 The system shall suggest substitutes for an ingredient.
* 4.1.3 The user shall be able to view suggested substitutions for a selected ingredient.
* 4.1.4 The user shall be able to select a suggested substitute, and the system shall update the ingredient list accordingly.

---

#### 5. Search, Filtering & Discovery

* 5.1.1 The user shall be able to search dishes by name, ingredients, or region.
* 5.1.2 The user shall be able to filter dishes based on allergen information.
* 5.1.3 The user shall be able to filter dishes based on available ingredients.
* 5.1.4 The system shall dynamically update the displayed dish list as filters are applied or removed.
* 5.1.5 The system shall exclude dishes containing user-specified allergens from displayed results.
* 5.1.6 The system shall always sort community recipes based on their rating while listing them.

---

#### 6. Feedback & Rating

* 6.1.1 The user shall be able to rate a recipe.
* 6.1.2 The user shall be able to submit written feedback for a recipe.

---

### Non-Functional Requirements

#### 1. Performance

* 1.1.1 The system shall provide search and filtering results within an acceptable response time.
* 1.1.2 The system shall update ingredient quantities dynamically without requiring a full page reload.

---

#### 2. Usability

* 2.1.1 The system shall provide a simple and accessible interface.

---

#### 3. Scalability

* 3.1.1 The system shall support future growth in users and data.


---

## Mock-up




<img width="801" height="501" alt="1" src="https://github.com/user-attachments/assets/1226a856-a0da-490b-99c6-ca285ff1d502" />
<img width="801" height="501" alt="2" src="https://github.com/user-attachments/assets/1bbcc852-8202-4c48-aff4-57ccc79ec597" />
<img width="801" height="501" alt="3" src="https://github.com/user-attachments/assets/00354270-81ff-4c3d-86f4-e9a3b0360de5" />
<img width="801" height="501" alt="4" src="https://github.com/user-attachments/assets/695cde06-9a0c-4dbb-8718-8acad80cec23" />
<img width="801" height="501" alt="5" src="https://github.com/user-attachments/assets/4fd3b545-00db-4637-a086-d6ec188787d9" />




