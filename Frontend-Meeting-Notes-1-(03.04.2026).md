# 📋 Meeting Notes — April 3, 2026
 
---
 
## 🎨 FRONTEND
 
### Discovery Page
- Search section will display **genre + variety** together (recipe list will not appear directly)
- When a variety is clicked:
  - The **cultural recipe** for that dish will be shown first
  - Other cultural recipes will be listed below
 
### Home Page
- Genres will be listed
- **"Community Picks"** section → highest-rated recipes will be displayed here
 
### Create Recipe Page
- **First page:** Free text and voice recipe input options
- "Description" field will be removed → recipe content will be entered directly
- **Genre** and **variety** fields will be mandatory
- Ingredients:
  - Only existing ingredients can be selected
  - Option to add missing ingredients
  - **Unit** and **tool** data will be fetched from the backend
- Steps must include a **timestamp**
  - If a video is uploaded, timestamp will not be required
- **Multi-language support (TR/EN):**
  - Example: Ayşe Teyze enters a recipe in Turkish → Hans can read and cook it in English
 
---
 
## ⚙️ BACKEND
 
### Recipe CRUD
- **Timestamp** support during recipe creation
- Endpoint to fetch recipes **by variety**
- Recipe **filtering** by variety
 
### Data Model / API
- Endpoint needed for **unit** and **tool** data (to be served to frontend)
- Genre and variety will be added as required fields on the recipe model
 
### Multi-Language Support (i18n)
- Recipes will have **full Turkish and English** language support
- Users will create recipes in their own language; other users can read them in theirs
- Flow: Ayşe creates a recipe → Hans views it (in a different language)
 
### Search & Discovery
- Search endpoint will work based on **genre + variety**
- Endpoint needed to return **highest-rated** recipes for community picks
 
---
 
## ✅ Action Items Summary
 
| # | Task | Side | Priority |
|---|------|------|----------|
| 1 | Genre + variety search UI on Discovery page | Frontend | High |
| 2 | Cultural recipe ordering on variety click | Frontend | High |
| 3 | Genre list + community picks on Home page | Frontend | High |
| 4 | Create recipe: free text + voice input first page | Frontend | High |
| 5 | Create recipe: genre & variety as required fields | Frontend | High |
| 6 | Timestamp input on steps (when no video) | Frontend | Medium |
| 7 | Fetch unit & tool data from backend | Frontend | Medium |
| 8 | Multi-language UI support (TR/EN) | Frontend | High |
| 9 | Timestamp support on recipe create endpoint | Backend | High |
| 10 | Fetch recipes by variety endpoint | Backend | High |
| 11 | Genre + variety search endpoint | Backend | High |
| 12 | Unit & tool data API endpoint | Backend | Medium |
| 13 | Recipe multi-language (i18n) infrastructure | Backend | High |
| 14 | Community picks (highest rated) endpoint | Backend | Medium |