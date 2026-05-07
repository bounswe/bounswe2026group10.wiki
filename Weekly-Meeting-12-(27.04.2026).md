# Weekly Meeting 12

**Date:** 27/04/2026  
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
- Review progress from the previous implementation planning meeting  
- Evaluate completed and ongoing development tasks across backend, web, and mobile  
- Discuss integration between backend services and frontend/mobile screens  
- Identify remaining bugs and technical blockers  
- Plan the next iteration with a focus on stabilizing core user flows  

---

## Discussion Notes

- **Progress Since Previous Meeting:**  
  The team reviewed the progress made after the pre-implementation planning stage. Several tasks that were previously discussed at a structural level have now started moving into implementation. The meeting focused on checking whether the planned backend, web, and mobile improvements are progressing in a coordinated way.

- **Backend Implementation Progress:**  
  Backend-side improvements were discussed in detail. The team reviewed the planned changes for multilingual data support, allergen handling, filtering logic, and recipe-related data structures. It was emphasized that backend changes should be completed in a way that supports both web and mobile clients consistently.

- **Filtering Logic Improvements:**  
  The team continued working on improving the filtering behavior, especially for origin and allergen filters. The discussion focused on making filtering more reliable by handling logic closer to the data model instead of relying only on frontend-side checks. This is expected to reduce inconsistencies between web and mobile results.

- **Multilingual Data Structure:**  
  The implementation of Turkish and English fields was discussed as a key step for making the platform more scalable. The team agreed that multilingual support should not only affect visible text, but also recipe metadata such as tags, origins, ingredients, and story-related fields where necessary.

- **Mobile Development Progress:**  
  Mobile-related issues from previous meetings were revisited. The team discussed improvements for flickering, refresh behavior, Turkish character support, draft functionality, and filter-related bugs. The mobile team also reviewed how upcoming backend changes may affect mobile screens and API usage.

- **Web Development Progress:**  
  Web-side improvements were discussed, especially recipe detail pages, tag display, allergen filtering, and consistency with mobile behavior. The team emphasized that web and mobile should show the same recipe data and filtering results once backend-side logic is updated.

- **Core Feature Development:**  
  The team discussed the implementation progress of core user features such as favorites/personal library, comments, and recipe drafts. These features were treated as important steps toward making the platform feel more complete and interactive for users.

- **Integration Planning:**  
  Since multiple features depend on backend updates, the team discussed how to avoid integration problems. It was agreed that API expectations, data field names, and response formats should be clarified before frontend and mobile teams complete their implementations.

- **Testing and Quality Control:**  
  The team discussed the need for more systematic testing after implementation starts. Important user flows such as creating a recipe, viewing recipe details, filtering recipes, adding favorites, and commenting should be tested on both web and mobile.

- **Advanced Features Roadmap:**  
  Speech-to-text and video annotation were kept in the future roadmap. The team agreed that these features are promising, but the current priority should be completing and stabilizing the core platform features first.

---

## Decisions Taken

- The project will move from planning-focused discussions into active implementation and integration  
- Backend changes for multilingual support, allergen logic, and filtering will remain a high priority because several frontend/mobile features depend on them  
- Filtering behavior will be standardized so that web and mobile produce consistent results  
- Core user-facing features such as favorites, comments, and drafts will be advanced in the current iteration  
- API response formats and required fields will be clarified before full frontend/mobile integration  
- Testing will focus on complete user flows rather than only isolated components  
- Advanced features such as speech-to-text and video annotation will stay in the roadmap, but they will not distract from core implementation tasks  

---

## Action Items

- [ ] Continue backend implementation for multilingual recipe data  
- [ ] Finalize ingredient-level allergen logic and expose it through the relevant API endpoints  
- [ ] Improve origin filtering logic and verify that results are consistent across recipe, variety, and genre levels  
- [ ] Update web recipe detail page to display tags and multilingual fields correctly  
- [ ] Fix remaining mobile filtering and refresh-related bugs  
- [ ] Continue implementation of favorites / personal library functionality  
- [ ] Start integrating the comments system with backend support  
- [ ] Develop or finalize mobile draft functionality for recipe creation  
- [ ] Align API request and response formats between backend, web, and mobile teams  
- [ ] Test core user flows on both web and mobile after integration  
- [ ] Keep speech-to-text and video annotation as future prototype/research tasks  

---

## Next Meeting Focus

- Review completed backend updates and their integration status  
- Check whether filtering works consistently on web and mobile  
- Evaluate the progress of favorites, comments, and draft features  
- Identify remaining blockers before moving toward a more stable platform version  