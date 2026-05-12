# Weekly Meeting 14

**Date:** 11/05/2026  
**Time:** 21:00

## Attendees
- ÖKKEŞ BERKAY ACER
- AHMET BAHA BAYRAKÇIOĞLU
- YÜKSEL EGE BOYACI
- FURKAN ÇOBAN
- BARAN KORKMAZ
- HİKMET CAN KÖSEOĞLU
- YUNUS YÜCESOY

## Agenda
- Review final milestone completion status across all areas
- Align on remaining open issues and assign ownership
- Discuss demo preparation and rehearsal plan
- Confirm README and documentation are up to date
- Conduct a short project retrospective as the final meeting

## Discussion Notes

### Final Milestone Status Review
The team reviewed the overall status of the final milestone. Each area lead reported that the majority of their assigned issues had been resolved or were in the final stages of merging. The team agreed to spend the meeting synchronizing on remaining gaps and making sure everything is demo-ready by the end of the week.

### Backend — Language-Aware Endpoints
Ahmet Baha reported that the allergen filter issue (#518, #521) was resolved and that allergen exclusion is now correctly derived from ingredient-level allergen associations. Furkan shared that tool translations and language-aware recipe names were added via a new migration (#538). Baran reported progress on the Accept-Language header support for static endpoints so that genre, variety, tool, and ingredient names are served in the correct language depending on the client locale. A related backend feature to search recipes by both their authored and translated titles (#581) was also completed.

### Frontend — UI Polish and Feature Completion
Yunus reported closing a batch of UI polish issues: the create recipe step indicator was showing x/4 instead of x/5 (#568), the review step was listing counts instead of the actual ingredient and tool lists (#569), the discovery recipe card type badge was not being translated on Turkish locale (#567), and the discovery filter was displaying a grammatically incorrect Turkish label (#570). These were bundled into a single PR (#576). In addition, allergens are now shown as tags on the recipe detail page (#580, #583), and the discovery filter dropdowns now use the /discovery/locations endpoint instead of hardcoded values (#563). Berkay reported that integration tests for the service layer were added (#543) and that the create recipe review step now shows standardized units (#559).

### Frontend — Video Guide and Drafts
Yunus mentioned that video step annotations and voice input for recipe creation were completed (#528). Berkay confirmed that draft saving with publish and delete actions is now available on the profile page (#519), addressing a long-standing request from the product flow.

### Mobile — Feature Completion
Hikmet reported that the cultural tag API integration is live (#527) and that favorites with the Library tab are fully functional (#525). He also completed the video guide feature where tapping Next or Previous seeks the video to the corresponding step timestamp (#579, #582). Ege reported that the voice recording flow is connected to the recipe-audio endpoint (#520), the filter propagation across search navigation levels was fixed (#516), empty image placeholders on variety cards in the search screen were resolved (#572, #577), and a layout bug where variety card text was not centered and recipe metadata tags overflowed the screen was fixed (#578, #584).

### Documentation and DevOps
Furkan confirmed that the README was updated to reflect the final deliverables (#573, #574) and that Playwright E2E test scenarios were added for acceptance tests AT-01, AT-06, AT-07, and AT-08 (#564, #565). The team agreed that this brings the test coverage to a level that adequately demonstrates the platform's core user journeys.

### Demo Preparation
The team discussed the final demo plan. It was agreed that the demo should walk through the full user journey: registration and login, recipe discovery with filters (cultural tags, allergens, available ingredients, region), recipe detail with video guide and allergen tags, recipe creation with voice input and multi-step flow, and profile with favorites and drafts. The team noted that both the web frontend and the mobile app should be showcased. Responsibilities for presenting each section were discussed informally.

### Project Retrospective
As this is the last weekly team meeting for the project, the team briefly reflected on the semester. The team acknowledged that the project scope was ambitious and that the final weeks required significant effort to close all open issues. Communication between backend and frontend/mobile teams was noted as an area that improved over time, particularly after introducing the CLAUDE.md documentation and aligning on API contracts early. The team appreciated the collaborative atmosphere and expressed satisfaction with the final state of the product.

## Decisions Taken
- All remaining open issues assigned to the Final Milestone are to be merged before the demo
- The demo will cover the full user journey across both web and mobile
- README and all documentation are confirmed up to date
- E2E test scenarios AT-01, AT-06, AT-07, and AT-08 are in place and passing
- No new features will be introduced after this meeting; only bug fixes are permitted
- The team will not hold further weekly meetings; communication switches to async via the group channel

## Action Items
- [ ] Merge any remaining open PRs linked to Final Milestone issues
- [ ] Perform a final smoke test of the deployed backend with Accept-Language header
- [ ] Verify allergen filtering works end-to-end on both web and mobile
- [ ] Confirm the video guide step-seek feature works correctly on the demo device
- [ ] Rehearse the demo flow and ensure all team members know their sections
- [ ] Confirm the README accurately reflects the final project state
- [ ] Archive meeting notes and wiki pages as part of final deliverables

## Next Meeting Focus
This was the final weekly meeting for the Roots & Recipes project. There are no further scheduled weekly meetings. The team will continue communicating asynchronously until the final demo.