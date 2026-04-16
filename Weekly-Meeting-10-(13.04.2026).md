**Date:** 15/04/2026  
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
- Review current issues and bugs across mobile, web, and backend  
- Discuss feature implementations and system improvements  
- Define next technical steps for platform enhancement  

---

## Discussion Notes

- **Cultural Tagging:**  
  Introduce cultural tags for recipes and stories to improve categorization and discovery.

- **Bug Fixes Identified:**  
  - Mobile APK flickering issue  
  - Web mobile allergen filtering not functioning correctly  
  - Mobile origin filtering issue (Turkey → Istanbul not returning results)  
  - Turkish character support issues on mobile  
  - General refresh issues on mobile/web  

- **Filtering & Data Logic Improvements:**  
  - Change origin filtering logic to operate at the recipe level and cascade through variety and genre  
  - Move allergen logic to ingredient-level processing in the backend  

- **Language Support:**  
  - Activate multilingual support  
  - Store objects with both Turkish (TR) and English (EN) fields  

- **Feature Implementations:**  
  - Speech-to-text integration for voice-based recipes  
  - Add to favorites / personal library functionality  
  - Comments system implementation  
  - Web tag display in recipe detail screen  
  - Mobile draft functionality for recipes  

- **Advanced Features:**  
  - Video annotation: extract timestamps from recipe videos based on steps  

---

## Decisions Taken

- Backend logic for allergens will be refactored to ingredient-level for better accuracy  
- Multilingual support (TR/EN) will be implemented across stored data  
- Priority will be given to fixing critical mobile and filtering-related bugs  
- Core user features (favorites, comments, drafts) will be implemented in upcoming iterations  
- Video annotation and speech-to-text features are considered valuable extensions and will be explored further  

---

## Action Items

- [ ] Fix identified mobile and web bugs  
- [ ] Refactor allergen logic to ingredient-level in backend  
- [ ] Implement multilingual data structure (TR/EN fields)  
- [ ] Develop favorites/library feature  
- [ ] Implement comments system  
- [ ] Explore speech-to-text integration  
- [ ] Research and prototype video annotation system  
- [ ] Implement mobile draft functionality  

---