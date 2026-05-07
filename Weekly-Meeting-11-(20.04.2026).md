**Date:** 20/04/2026  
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
- Review progress since the previous weekly meeting  
- Discuss the implementation plan before starting development  
- Clarify responsibilities across mobile, web, and backend teams  
- Prioritize core features, bug fixes, and data model improvements  
- Define the next steps for the upcoming implementation phase  

---

## Discussion Notes

- **Progress Review:**  
  The team reviewed the issues and feature ideas discussed in the previous meeting. Critical bugs and missing features were grouped according to their impact on the user experience and implementation complexity.

- **Pre-Implementation Planning:**  
  Before starting implementation, the team discussed the importance of clarifying the overall system structure, expected data flow, and responsibilities between backend, web, and mobile. It was agreed that defining a clear implementation roadmap would reduce conflicts and make development more efficient.

- **Task Prioritization:**  
  Features and bugs were prioritized based on their importance for the platform’s core functionality. Filtering-related problems, multilingual data support, and mobile usability issues were considered high priority.

- **Backend Data Model Improvements:**  
  The team discussed how the backend data structure should be updated before new features are implemented. In particular, multilingual fields and ingredient-level allergen logic were identified as structural changes that should be handled carefully to avoid future inconsistencies.

- **Filtering Logic:**  
  The origin and allergen filtering problems were discussed in more detail. The team agreed that filtering logic should be made more consistent across web and mobile, and backend-side improvements should support more accurate results.

- **Multilingual Support:**  
  The team discussed how Turkish and English content should be stored and displayed. It was decided that objects should include both TR and EN fields where necessary, so that multilingual support can be expanded more easily in later stages.

- **Feature Planning:**  
  The team reviewed upcoming core user features such as favorites, comments, recipe drafts, and tag display. These features were discussed in terms of both frontend requirements and backend support.

- **Mobile and Web Synchronization:**  
  Since similar issues exist across mobile and web, the team emphasized the importance of keeping behavior consistent between platforms, especially for filtering, refreshing, and recipe detail pages.

- **Advanced Feature Exploration:**  
  Speech-to-text and video annotation features were discussed as valuable additions. However, the team decided that these features should be explored after the core platform functionality becomes more stable.

---

## Decisions Taken

- Implementation will start after clarifying the required backend data structure and feature dependencies  
- High-priority bugs related to mobile behavior, filtering, and refresh issues will be addressed first  
- Backend changes such as multilingual fields and ingredient-level allergen logic will be handled before dependent frontend features  
- Responsibilities will be distributed across mobile, web, and backend to avoid overlapping work  
- Core features such as favorites, comments, and drafts will be implemented step by step in the upcoming iterations  
- Advanced features such as speech-to-text and video annotation will remain in the roadmap, but will not block the current implementation phase  
- The team will focus on showing steady progress by completing core fixes and preparing the platform for feature expansion  

---

## Action Items

- [ ] Finalize the implementation roadmap for the upcoming iteration  
- [ ] Assign backend, web, and mobile responsibilities clearly  
- [ ] Review and update backend data models for multilingual support  
- [ ] Prepare ingredient-level allergen logic before frontend integration  
- [ ] Fix high-priority mobile and web filtering bugs  
- [ ] Improve consistency between mobile and web refresh behavior  
- [ ] Start implementation of favorites / personal library feature  
- [ ] Plan backend and frontend requirements for the comments system  
- [ ] Prepare mobile draft functionality for recipe creation  
- [ ] Keep speech-to-text and video annotation features as research/prototype items  

---