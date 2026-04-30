# Glossary

* **Dish Genre:** A categorical name for grouping __dish varieties__ that can be grouped under the same term such as "soup" or "kebap".
* **Dish Variety:** A categorical name for grouping __recipes__ that can be grouped under the same term such as "lentil soup" or "adana kebap".
* **Recipe:** The concrete entity that contains the information like ingredients and steps for cooking.
* **Dish:** A generic term used for describing a __dish genre__, __dish variety__ or a __recipe__. If the term dish is being used, it means the statement is valid for __dish genre__, __dish variety__ and __recipe__.
* **Community Recipe:** A recipe that can be created by both __Cook__ and __Expert__ users, the story of the recipe can be either personal or cultural&historical.
* **Cultural Recipe:** A recipe that can be created by only __Expert__ users, the story of the recipe should be cultural&historical.
* **Learner:** A user role, where user is not allowed to create recipes but view them.
* **Cook:** A user role, where user is not allowed to create __cultural__ recipes but __community__ recipes.
* **Expert:** A user role, where user is allowed to create both __cultural__ and __community__ recipes.

---

# Functional Requirements

## 1. User Requirements

### 1.1 User Management

* 1.1.1 The user shall be able to register and log in.
* 1.1.2 The user shall be able to access all features without re-logging in once authenticated.

---

### 1.2 Recipe Viewing

* 1.2.1 The user shall be able to view a recipe including the following components:
  * 1.2.1.1 Ingredients
  * 1.2.1.2 Tools
  * 1.2.1.3 Steps
  * 1.2.1.4 Video Explanation
    * 1.2.1.4.1 The system shall support technique annotations within recipe videos.
  * 1.2.1.5 Story

* 1.2.2 The system shall display alternative recipe versions belonging to the same dish variety.
* 1.2.3 The user shall be able to specify a desired serving size for a recipe.
* 1.2.4 The system shall allow sorting alternative recipes based on rating, recency, or region.

---

### 1.3 Recipe Creation

* 1.3.1 The user shall be able to create a recipe if user's role permits it.
* 1.3.2 The user shall be able to attach media files (images and videos) to a recipe.
* 1.3.3 The system shall allow users to save a recipe as a draft before publishing.
* 1.3.4 The user shall be able to publish a completed recipe to the public database.

---

### 1.4 Dish Search & Filtering

* 1.4.1 The user shall be able to search dishes by:
  * 1.4.1.1 Dish Name
  * 1.4.1.2 Ingredients
  * 1.4.1.3 Region
* 1.4.2 The user shall be able to filter dishes based on allergen information.
* 1.4.3 The user shall be able to filter dishes based on available ingredients.
* 1.4.4 The system shall dynamically update displayed dishes as filters are applied or removed.
* 1.4.5 The system shall exclude dishes containing user-specified allergens from results.
* 1.4.6 The system shall allow recipes to be tagged with dietary and allergen information.

---

### 1.5 Recipe Interaction

* 1.5.1 The user shall be able to rate a recipe.
* 1.5.2 The user shall be able to submit written feedback (comments) for a recipe.

---

### 1.6 Cultural Tagging

* 1.6.1 The user shall be able categorize stories of his/her recipes 
* 1.6.2 The user shall be able to view the story category of inspected recipe

---

## 2. System Requirements

### 2.1 Profiles

* 2.1.1 The system shall support **Learner**, **Cook** and **Expert** profiles.
  * 2.1.1.1 The system shall allow Learners to view recipes but not create any.
  * 2.1.1.2 The system shall allow Cooks to create **community recipes** plus allowances of Learners.
  * 2.1.1.3 The system shall allow Experts to create **cultural recipes** plus allowances of Cooks.

---

### 2.2 Recipe Normalization

* 2.2.1 The system shall convert informal expression in recipes to formal expressions based on user's:
  * 2.2.1.1 Region
  * 2.2.1.2 Profile
* 2.2.2 The system shall convert measurement units used in ingredients in recipes based on user's region.
* 2.2.3 The system shall normalize ingredient quantities based on recipe serving and desired user serving.
* 2.2.4 The system shall dynamically update ingredient quantities when the user changes the desired serving size.
* 2.2.5 The system shall support multilingual representation of recipes.
* 2.2.6 The system shall provide automated translation of recipe content between supported languages.

---

### 2.3 Ingredient Substitution

* 2.3.1 The system shall hold ingredient relations based on ingredient ontology.
* 2.3.2 The system shall be able to suggest substitutes for an ingredient.

---

### 2.4 Recipe Parsing

* 2.4.1 The system shall be able to parse the followings and convert them to a formatted recipe:
  * 2.4.1.1 Free-form text
  * 2.4.1.2 Voice recording

---

### 2.5 Recipe Storage & Listing

* 2.5.1 The system shall hold a hierarchy of Dish Genre, Dish Variety and Recipe.
  * 2.5.1.1 Every dish variety should belong to a dish genre.
  * 2.5.1.2 Every recipe should belong to a dish variety.
* 2.5.2 The system shall always sort community recipes based on their rating while listing them.

---

# Non-Functional Requirements

## 1. Performance

* 1.1.1 The system shall provide search results within an acceptable response time.
* 1.1.2 The system shall update ingredient quantities dynamically without requiring a full page reload.

---

## 2. Usability

* 2.1.1 The system shall provide a simple and accessible interface.

---

## 3. Scalability

* 3.1.1 The system shall support future growth in users and data.

