# Week 1 Meeting

**Date:** 11/02/2026 
**Time:** 23:00 

---

## Attendees
- ÖKKEŞ BERKAY ACER
- AHMET BAHA BAYRAKÇIOĞLU 
- YÜKSEL EGE BOYACI
- FURKAN  ÇOBAN 
- BARAN KORKMAZ 
- HİKMET CAN KÖSEOĞLU
- YUNUS YÜCESOY

---

## Agenda
- Define core technical features of the Cross-Generational Recipe Platform  
- Discuss NLP, ontology, and recommendation system components  
- Identify potential extensions for cook–learner matching  

---

## Discussion Notes

- **Recipe Recommendation by Available Ingredients:**  
  The system should suggest recipes based on ingredients currently available to the user.

- **Recipe Parsing & Normalization (NLP):**  
  Free-text recipes will be parsed into structured data (ingredients, quantities, steps).  
  Cultural expressions such as *“kulak memesi consistency”* will be normalized into measurable or standardized descriptions.

- **Ingredient Ontology:**  
  A structured ingredient knowledge graph will be created to model categories, properties, and relationships between ingredients.

- **Ingredient Substitution Definitions:**  
  The system should define functional substitution rules (e.g., starch can be replaced with flour depending on the recipe context and desired texture).
- **Unit Conversion Module:**  
  Automatic conversion between units (grams, cups, spoons, etc.), including region-specific measurements.

- **Complementary Dish Recommendation:**  
  - “This dish goes well with…” (side dish suggestions)  
  - “For dessert, you may try…”  
  - “If you liked this dish, you may also like…” (similar recipes)

- **Recipe Variations:**  
  Regional or ingredient-based variations of the same dish will be supported.

- **Mealtime Stories:**  
  Recipes may include cultural or personal stories to preserve heritage.

---

## Decisions Taken

- The project will include both **AI-based technical components (NLP, ontology, recommendation engine)** and **cultural preservation elements (stories, regional context)**.
- Ingredient ontology and recipe normalization were identified as core technical challenges.
- Recommendation systems (ingredient-based + similarity-based) will be included in the MVP.

---

## Action Items

- [ ] Research existing ingredient ontologies and knowledge graph structures  
- [ ] Explore NLP approaches for recipe parsing and normalization  

---