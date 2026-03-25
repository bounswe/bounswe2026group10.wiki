# Backend Meeting Notes - Week 1 (25.03.2026)

**Date:** 25/03/2026
**Time:** 18.00

---

## Attendees
- AHMET BAHA BAYRAKÇIOĞLU
- FURKAN ÇOBAN
- BARAN KORKMAZ

---

## Agenda
- Review the Backend API Specification and Database Schema documents
- Discuss parallel work distribution for the MVP sprint
- Align on initial infrastructure and database setup priorities

---

## Discussion Notes
- **API Specification Review:**
  The team reviewed the Backend API Specification document together. Endpoint groupings (auth, recipes, comments, ratings) were discussed to make sure everyone has a shared understanding of the API surface before implementation begins.

- **Database Schema Walkthrough:**
  The Database Schema diagrams were examined in detail. Table structures for users, recipes, ingredients, ratings, and comments were reviewed. The team confirmed that the schema aligns with the MVP feature scope and identified which tables need to be created first.

- **Parallel Workflow Discussion:**
  The team discussed how to divide backend work so that tasks can proceed in parallel without creating merge conflicts or blocking dependencies. The goal is to have database tables, containerization, and API development running simultaneously during the first sprint.

---

## Decisions Taken
- Initial database tables will be created in Supabase as the first priority, following the agreed schema.
- Backend Dockerization (Dockerfile and CI pipeline) will be set up in parallel with database work.
- Core API endpoint implementation will begin once the database tables are available.

---

## Action Items
- [ ] Create initial Supabase tables based on the database schema
- [ ] Set up backend Dockerfile and configure GitHub Actions CI pipeline
- [ ] Begin implementing core CRUD API endpoints for recipes