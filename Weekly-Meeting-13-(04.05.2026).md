# Weekly Meeting 13

**Date:** 04/05/2026  
**Time:** 21:00  

---

## Attendees
- ÖKKEŞ BERKAY ACER
- AHMET BAHA BAYRAKÇIOĞLU 
- YÜKSEL EGE BOYACI
- FURKAN ÇOBAN 
- BARAN KORKMAZ 
- HİKMET CAN KÖSEOĞLU
- YUNUS YÜCESOY

---

## Agenda
- Discuss the cultural heritage tagging requirement in detail  
- Decide how stories inside recipes should be tagged and surfaced in navigation  
- Review how cultural tags should interact with recipe, variety, genre, and region filtering  
- Discuss whether a separate story viewing page is necessary  
- Prepare scenario and use case materials for the wiki  
- Plan communication with Suzan Hoca for feedback and requirement clarification  

---

## Discussion Notes

- **Cultural Heritage Requirement:**  
  The team discussed the requirement related to cultural heritage representation in the platform. It was agreed that the simplest and most practical way to satisfy this requirement is to tag the stories inside recipes. Instead of creating a completely separate structure at the beginning, each recipe story can be associated with cultural heritage tags.

- **Story Tagging Approach:**  
  The team proposed that every recipe may include a story, and each story can be assigned one or more cultural tags. These tags will help the system identify which recipes are related to specific cultural practices, traditions, events, rituals, or shared cultural themes.

- **Navigator Filtering Logic:**  
  The team discussed how cultural heritage tags should work inside the navigator. When a user filters by a cultural heritage tag, such as tag **X**, the system should display related content across different hierarchy levels:
  - Recipes that directly include story tag **X**
  - Varieties that contain at least one recipe with story tag **X**
  - Genres that contain at least one variety connected to a recipe with story tag **X**

  This approach allows the system to surface cultural heritage connections not only at the recipe level, but also through higher-level groupings such as variety and genre.

- **Hierarchy-Based Discovery:**  
  The team emphasized that cultural heritage filtering should support discovery across the platform hierarchy. A tag should not only return individual recipes, but should also help users understand which broader food categories are connected to that cultural element.

- **Separate Story Page Discussion:**  
  The team discussed whether the platform should include a separate story viewing screen. The general opinion was that a separate story page may not be necessary at this stage. Since stories are already connected to recipes, displaying story information within the recipe detail page is likely simpler and more consistent with the current product flow.

- **Region-Based Tag Filtering:**  
  The team agreed that cultural tags should also be filterable by region. For example, when a user selects Türkiye as a region, the system should only show cultural tags that appear in recipes related to Türkiye. This would prevent users from seeing irrelevant tags that do not exist in the currently selected regional context.

- **Multiple Tags and Cultural Relations:**  
  The team discussed that some stories may naturally have multiple cultural tags. For example, different traditions from different regions may share similar cultural meanings, such as togetherness, celebration, or collective preparation. It was noted that this could help the system capture relationships between cultural practices, such as a local gathering tradition in Urfa and a mochi-making event in Japan being connected through the idea of community and togetherness.

- **Simplified Initial Implementation:**  
  Although multiple tags and relationship-based clustering were considered valuable, the team decided that the initial implementation should remain simple. The first version can be built around a single primary tag per story, while keeping the data model flexible enough to support multiple tags and more advanced cultural relationships later.

- **Scenario and Use Case Preparation:**  
  The team discussed preparing example scenarios and a use case scenario to explain the cultural tagging feature more clearly. Scenario 4 on the wiki was identified as the relevant page for documenting this feature and showing how users would interact with cultural heritage filtering.

- **Instructor Communication:**  
  The team discussed the need to meet with Suzan Hoca to clarify expectations and receive feedback on the proposed approach. Since the team had some delays in time management, it was decided that the communication should be polite and transparent while emphasizing that the team wants to align the implementation with the expected requirement.

---

## Decisions Taken

- Stories inside recipes will be tagged with cultural heritage tags  
- Cultural heritage filtering will work through recipe stories rather than a separate standalone story system  
- When a cultural tag is selected, matching recipes, related varieties, and related genres will be surfaced through the navigator hierarchy  
- A separate story viewing screen will not be prioritized for the initial implementation  
- Story content and cultural tags will be displayed within the recipe detail flow instead  
- Cultural tags should be filtered according to the selected region to avoid showing irrelevant tags  
- The first implementation will focus on a simple primary-tag approach, while leaving room for multiple tags and cultural relationship mapping later  
- Scenario and use case documentation will be prepared and added to the wiki  
- The team will request a meeting with Suzan Hoca for clarification and feedback before finalizing the implementation direction  

---

## Action Items

- [ ] Define the cultural heritage tag model for recipe stories  
- [ ] Decide which fields are required for storing story tags in the backend  
- [ ] Update recipe story data structure to support cultural tagging  
- [ ] Implement cultural heritage tag filtering at the recipe level  
- [ ] Extend filtering logic so that related varieties and genres are also surfaced  
- [ ] Add region-based filtering for available cultural tags  
- [ ] Decide how story and tag information will be displayed on the recipe detail page  
- [ ] Prepare example scenarios for cultural heritage discovery  
- [ ] Create or update the use case scenario for Scenario 4 on the wiki  
- [ ] Review the Scenario 4 wiki page and collect team feedback  
- [ ] Contact Suzan Hoca and request a meeting for Thursday  
- [ ] Clarify with Suzan Hoca whether the simplified cultural tagging approach satisfies the requirement  

---

## Next Meeting Focus

- Review feedback received from Suzan Hoca  
- Finalize the cultural tagging implementation plan  
- Check whether Scenario 4 and related use case documentation are complete  
- Decide whether multiple cultural tags should be supported in the first version or left as an extension  
- Begin implementation of cultural heritage filtering in the backend and navigator flow  