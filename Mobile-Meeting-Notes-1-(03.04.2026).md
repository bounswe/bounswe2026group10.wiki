# Mobile Meeting Notes - Week 1 (03.04.2026)

**Date:** 03/04/2026  
**Time:** 13.20  

---

## Attendees
- YÜKSEL EGE BOYACI
- HİKMET CAN KÖSEOĞLU

---

## Agenda
- Review mobile development requirements for upcoming deployment  
- Align on navigation flow and MVP priorities  
- Discuss API integration structure and required testing  

---

## Discussion Notes

- **Deployment Preparation:**  
  The app needs to be prepared for deployment, specifically optimized for Android devices with dimensions similar to an iPhone 16. UI adjustments will be prioritized in the first sprint.

- **Scenario Review:**  
  Scenario 1 must be fully demonstrable. The required navigation flow is:  
  **Search → Dish Types → Variety → Recipe**  
  Ensuring this flow functions end-to-end is essential for the MVP.

- **API Call Structure:**  
  API requests will be placed under the **`api`** folder for debugging and maintainability.

- **PR & Merge:**  
  The current PR will be merged, and development will continue on the updated main branch.

- **Authentication:**  
  Temporary test credentials will be used during development:  
  - Email: **a@a.com**  
  - Password: **aaaaaaaa**

- **Unit Tests:**  
  Adding unit tests is mandatory, and maintaining proper coverage is important for post-MVP stability.

- **Home Page Logic:**  
  The task to display genres directly on the Home screen will be addressed during this sprint.

---

## Decisions Taken
- Scenario 1 (Search → Dish Types → Variety → Recipe) will be the primary MVP focus.  
- UI will be optimized for Android deployment.  
- API calls will be organized under the `api/` folder.  
- The open PR will be merged before continuing development.  
- Test credentials will be used for temporary authentication.  
- Unit tests must be added.  
- Home page genre display logic will be implemented this week.

---

## Action Items
- [ ] Complete Android-oriented UI optimizations  
- [ ] Implement Scenario 1 end-to-end  
- [ ] Move all API calls into the `api/` folder  
- [ ] Merge the current PR  
- [ ] Integrate temporary test authentication  
- [ ] Add required unit tests  
- [ ] Implement genre display on the Home page  