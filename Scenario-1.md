# User Profile

<img src="https://github.com/user-attachments/assets/d65a1126-2040-4055-9c08-a9141e71423d" align="right" width="180"/>

- **Name:** Elif  
- **Age:** 68  
Elif is a retired teacher and a beloved *“neighborhood cook”* in Istanbul.  
She is tech-literate but prefers intuitive, large-scale web interfaces.  

She is deeply sentimental and wants to ensure her grandmother's specific technique for **Kayseri Yağlaması** is preserved for future generations.  

She values:
- Cultural authenticity  
- Precise, structured instructions  
- Preservation of culinary heritage  

---

# Goals

Elif wants to digitize her family’s oral recipe using the web platform.

Her motivations are:
- Create a recipe of her grandson's favorite food.
- Share the recipe with her grandson living abroad.
- Ensure access to automated unit conversions that standardize traditional measurements such as “handfuls.”
- Enable localized ingredient substitutions in English.
- Preserve culinary tradition in a structured digital format.
---

# Pre-Conditions

- Elif is logged into the web platform via her desktop browser.  
- The platform’s **Recipe Parser**, **Unit Conversion Engine**, and **Translation Engine** are active.  
- Elif has the recipe’s media files (video and photos) ready on her computer.  

---

# Main Flow

## 1. Initiate Upload
From the Main Navigation sidebar, the user clicks **"Create New Heritage Recipe"** (Screen 0).

## 2. Recipe Documentation
The user enters:
- Recipe Title  
- Story / History of the dish  

into the provided text areas.

## 3. Narrative Input
The user types the recipe in free-text format into the **"Narrative Input"** box, including traditional “eye-measurement” style instructions.

## 4. Media Attachment
The user uploads:
- Technique video  
- Final dish photos  

using the **"Drag & Drop"** upload area (Screen 1).

## 5. The Parsing Workshop
The user clicks **"Next"** to trigger the AI system.

A split-screen interface appears where the system extracts:
- Ingredients  
- Tools  
- Instructions  

from the raw text (Screen 2).

## 6. Refine & Convert
The user opens **"Unit Settings"** to verify that traditional measurements were correctly converted into:
- Metric units  
- Imperial units  
- Standardized measurements  

## 7. Dietary & Translation
The user:
- Reviews **"Dietary & Allergen Tags"** (e.g., Halal, Contains Gluten)  
- Selects **English** and **Turkish** from the available language options (Screen 3)

## 8. Substitution Approval
The system suggests an ingredient substitution:

> "Tomato Paste + Smoked Paprika" for international users.

The user reviews and approves the substitution.

## 9. Publish
The user clicks **"Publish to Archive"** to save the recipe to the public heritage database.

---


# Criteria

- **2.4.1.1:** The system shall parse free-text web inputs into structured ingredients and procedural steps.

- **2.2.2:** The system shall provide automatic measurement unit conversion based on the user's region.

- **2.2.5 / FR-2.2.6:** The system shall support multilingual recipe representation and automated translation.

- **1.4.6:** The system shall allow tagging recipes with dietary and allergen information.

- **2.3.2:** The system shall suggest ingredient substitutions based on a culinary ontology.

- **1.3.2:** The system shall allow attaching media files (images and videos) to recipes.

- **1.3.3:** The system shall allow saving a recipe as a draft before publishing.

- **1.3.4:** The system shall allow publishing recipes to the public archive.
---

# Mock-up Descriptions

## Screen 0 – Main Navigation
Desktop view with a sidebar menu containing the **"Create New Heritage Recipe"** action.
<img width="1000" alt="image" src="https://github.com/user-attachments/assets/89e85918-d0ad-4101-85a0-d676dfa9d5c5" />

## Screen 1 – Recipe Entry Dashboard
This interface allows the user to input the raw heritage data for processing:

Information Fields: User specifies the category (Kayseri Yaglaması), regional origin (Turkiye/Kayseri), and a personal recipe title.

Story & Narrative: Dedicated text areas are used to record the cultural history of the dish and the free-text recipe instructions.

Media & Preferences: Features a drag-and-drop zone for video/photo uploads and checkboxes for dietary filters such as Halal and Gluten allergen warnings.

Workflow Action: The user clicks "Next: Parse & Review" to initiate the AI-driven structural analysis of the input.
<img width="1000"  alt="image" src="https://github.com/user-attachments/assets/be76f5f7-be9d-4594-bbf5-b28b8e594f97" />

## Screen 2 – The Parsing Workshop
This interface acts as the workspace where AI transforms the user's raw input into a structured recipe:

Side-by-Side Comparison: Features a dual-panel layout with the user’s "Your Raw Text" on the left and the AI-generated "Normalized Version (Draft)" on the right.

Unit Conversion: Includes a "Unit Display" selector in the top-right corner to toggle between Metric, Imperial, and Traditional measurement systems.

Structured Components: Organizes the draft into clear, distinct sections for Ingredients (with quantities), Tools, and chronological Steps.

Workflow Navigation: Provides a "Next: Review & Publish" button to proceed to the final verification stage once the parsing is reviewed.
<img width="1000"  alt="image" src="https://github.com/user-attachments/assets/ae3c160c-f05a-45c9-aa0c-2f274723e0b5" />

## Screen 3 – Review & Finalize

This is the final verification stage before the recipe is shared:

Language Toggle: The user can switch the view between [English] and [Turkish] translations.

Substitution Box: Displays localized ingredient alternatives, such as using "Tomato paste + Smoked Paprika" if pepper paste is unavailable.

Final Actions: Provides options to "Save as Draft" or "Publish to Archive" to finalize the legacy preservation.
<img width="1000" alt="image" src="https://github.com/user-attachments/assets/d15c459f-e83f-4dba-9858-63b55e84e308" />
## Screen 4 – Publication Confirmation

This screen confirms the successful upload and provides sharing options:

Status Message: Displays a clear "Recipe Successfully Published!" notification.

Sharing Tools: Provides a direct archive link to copy and social sharing buttons (Facebook, E-mail, WhatsApp).

Next Steps: Offers quick navigation to view the published card, add another recipe, or return to the home page.
<img width="1000"  alt="image" src="https://github.com/user-attachments/assets/51ba09a3-635e-4bb2-bb2b-9d11c0b35ea5" />

