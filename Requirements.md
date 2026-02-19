# Functional Requirements
1. User Management  
* 1.1.1 The system shall allow users to register and log in.  
* 1.1.2 The system shall support Cook and Learner roles.  
* 1.1.3 The system shall maintain the user's authenticated session so that a previously registered user can access all features without re-logging in.

2. Recipe Management  
* 2.1.1 The system shall allow users to create and view recipes.  
* 2.1.2 The system shall parse free-text recipes into structured format.  
* 2.1.3 The system shall display the primary recipe result with an "Alternatives" icon that navigates the user to a dedicated alternatives page.  
* 2.1.4 The system shall display alternative recipe versions on a separate page, each showing contributor name, region, rating, and a video thumbnail.  
* 2.1.5 The system shall display full recipe details including an ingredient list with measurements, step-by-step cooking instructions, and serving size.  
* 2.1.6 The system shall provide a video demonstration with technique annotations for each recipe.  
* 2.1.7 The system shall display a contributor story alongside each recipe, providing cultural and personal context from the recipe's source.

3. Recipe Normalization  
* 3.1.1 The system shall normalize informal cooking expressions.  
* 3.1.2 The system shall convert measurement units automatically.

4. Ingredient Ontology & Substitution  
* 4.1.1 The system shall maintain ingredient relationships.  
* 4.1.2 The system shall suggest ingredient substitutions.

5. Recommendation System  
* 5.1.1 The system shall recommend recipes based on available ingredients.  
* 5.1.2 The system shall suggest similar and complementary dishes.  
* 5.1.3 The user shall be able to search for recipes by dish name or ingredient keyword.  
* 5.1.4 The user shall be able to sort alternative recipes by community rating (most liked), newest, or regional origin.  
* 5.1.5 The user shall be able to filter alternative recipes based on ingredients they currently have available.  
* 5.1.6 The system shall dynamically update the displayed recipe list in real time as the user applies or removes ingredient filters.

6. Feedback & Rating  
* 6.1.1 The user shall be able to submit a star rating and written comment as feedback after cooking a recipe.  
* 6.1.2 The system shall update the recipe's community rating upon receiving new user feedback.

# Non-Functional Requirements
1. Performance  
* 1.1.1 The system shall provide search results within an acceptable response time.

2. Usability  
* 2.1.1 The system shall provide a simple and accessible interface.

3. Scalability  
* 3.1.1 The system shall support future growth in users and data.