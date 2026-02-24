# Functional Requirements

## 1. User Requirements

### 1.1 User Management

* 1.1.1 The user shall be able to register and log in.
* 1.1.2 The user shall be able to access all features without re-logging in once authenticated.

### 1.2 Recipe Viewing
* 1.2.1 The user shall be able to view a recipe including the following components:
  * 1.2.1.1 Ingredients
  * 1.2.1.2 Tools
  * 1.2.1.3 Steps
  * 1.2.1.4 Video Explanation
  * 1.2.1.5 Recipe Story


### 1.3 Recipe Creation
* 1.3.1 The user shall be able to create a recipe.

### 1.4 Recipe Search & Filtering
* 1.4.1 The user shall be able to search recipes by:
  * 1.4.1.1 Recipe Name
  * 1.4.1.2 Ingredients
  * 1.4.1.3 Region
* 1.4.2 The user shall be able to filter recipes based on allergen information 
  

### 1.5 Recipe Interaction
* 1.5.1 The user shall be able to rate a recipe

## 2. System Requirements

### 2.1 Profiles
* 2.1.1 The system shall support **Learner**, **Cook** and **Expert** profiles.
  * 2.1.1.1 The system shall allow Learners to view recipes but not create any.
  * 2.1.1.2 The system shall allow Cooks to create **community recipes** plus allowances of Learners.
  * 2.1.1.3 The system shall allow Experts to create **cultural recipes** plus allowances of Cooks

### 2.2 Recipe Normalization
* 2.2.1 The system shall convert informal expression in recipes to formal expressions based on user's:
  * 2.2.1.1 Region
  * 2.2.1.2 Profile
* 2.2.2 The system shall convert measurement units used in ingredients in recipes based on user's region
* 2.2.3 The system shall normalize ingredient quantities based on recipe serving and desired user serving

### 2.3 Ingredient Substitution
* 2.3.1 The system shall hold ingredient relations based on ingredient ontology
* 2.3.2 The system shall be able to sugget substitutes for an ingredient

### 2.4 Recipe Parsing
* 2.4.1 The system shall be able to parse the followings and convert them to a formatted recipe:
  * 2.4.1.1 Free-form text
  * 2.4.1.2 Voice recording

### 2.5 Recipe Storage & Listing
* The system shall store every recipe following the hierarchy of Dish Genre -> Dish Variety -> Recipe
* The system shall always sort community recipes based on their rating while listing them
# Non-Functional Requirements

## 1. Performance

* 1.1.1 The system shall provide search results within an acceptable response time.

## 2. Usability

* 2.1.1 The system shall provide a simple and accessible interface.

## 3. Scalability

* 3.1.1 The system shall support future growth in users and data.

  
* 1.2.1 The user shall be able to view a recipe including the ingredients, tools, steps,the video explanation and the story belonging to the recipe
* 1.2.2 The user shall be able to create recipes by providing ingredients, steps, tools, a video explanation and a story.
* 1.2.3 The user shall be able to search for recipes by dish name or ingredient keyword.
* 1.2.4 The user shall be able to filter alternative recipes based on ingredients they currently have available.
* 1.2.5 The user shall be able to submit a star rating for a recipe.

## 2. System Requirements

### 2.1 User Management

* 2.1.1 The system shall support Cook, Learner and Expert roles.
* 2.1.2 The system shall maintain the user's authenticated session so that a previously registered user can access all features without re-logging in.

### 2.2 Recipe Management

* 2.2.1 The system shall parse free-text recipes into structured format, extracting ingredients, tools and steps.
* 2.2.2 The system shall be able to find alternative recipes for a given recipe 

### 2.3 Recipe Normalization

* 2.3.1 The system shall normalize informal cooking expressions based on user's selected language.
* 2.3.2 The system shall convert measurement units automatically based on user's selected language.

### 2.4 Ingredient Ontology & Substitution

* 2.4.1 The system shall be able to find substitutes for:
  * 2.4.1.1 When user reports missing ingredient
  * 2.4.1.2 When an ingredient is considered local and not available in the user's region
