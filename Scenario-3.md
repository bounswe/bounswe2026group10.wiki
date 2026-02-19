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
> *(To be updated)*


- **1.1 – User Management:** The system shall allow users to register and log in. The system shall support Cook and Learner roles.
- **2.1 – Recipe Management:** The system shall allow users to view recipes.
- **2.2 – Recipe Management:** The system shall parse free-text recipes into a structured format (ingredient list, steps, serving size).
- **3.2 – Recipe Normalization:** The system shall convert measurement units automatically (adjusting quantities based on serving size changes).
- **4.1 – Ingredient Ontology & Substitution:** The system shall maintain ingredient relationships (allergen tagging for mushroom filtering).
- **4.2 – Ingredient Ontology & Substitution:** The system shall suggest ingredient substitutions (black pepper as a substitute for cumin).
- **5.1 – Recommendation System:** The system shall recommend recipes based on filters such as region and allergen restrictions.
- **NFR 2.1 – Usability:** The system shall provide a simple and accessible interface (allergen filter, serving size control, step-by-step video).

---

## Mock-up

<img width="853" height="533" alt="1" src="https://github.com/user-attachments/assets/1e079ec9-73eb-47b6-a427-d0d45ce10c24" />
<img width="853" height="533" alt="2" src="https://github.com/user-attachments/assets/e3b6a503-c821-4850-8e94-27798e5acb29" />
<img width="853" height="533" alt="4" src="https://github.com/user-attachments/assets/ac9669bb-be41-4c85-84af-2d04aa3e69d5" />
<img width="853" height="533" alt="3" src="https://github.com/user-attachments/assets/0c4e8b26-8eae-439d-a0cc-4cc1d60d0e07" />
<img width="853" height="533" alt="5" src="https://github.com/user-attachments/assets/3f3d7985-e0ee-460f-908e-a15fd378ace9" />





