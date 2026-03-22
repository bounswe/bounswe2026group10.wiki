# MVP & Final Milestones | Cross-Generational Recipe Platform

## Project Context

The **Cross-Generational Recipe & Food Heritage Platform** aims to preserve culinary traditions by allowing elders and local communities to record and share their recipes, cooking techniques, and food stories.

The platform will allow different user roles — **Learners, Cooks, and Experts** — to create and explore recipes, rate and comment on dishes, and discover regional food heritage.

Features such as **voice-based recipe parsing, ingredient substitution suggestions, multilingual translation, and learner–expert matching** are planned for the full product, but development will be staged in two milestones as required by **Lab 5**.

---

# Milestone 1: Minimum Viable Product (MVP)

**Due date:** 7 April 2026

## Objectives

The MVP delivers a functional core of the platform that users can interact with.

It focuses on the most basic features needed to validate the concept:

- user management
- viewing and creating recipes
- basic search and filtering
- simple rating and commenting

Non-essential functions such as **voice transcription, advanced normalization, or ingredient substitution** are deferred to the final milestone.

---

## Feature Scope

### User Management

- User registration
- User login
- Profile view
- Authenticated sessions persist without re-logging in

### Recipe Viewing

Display recipes including:

- ingredients
- tools
- preparation steps
- optional video link
- optional story

Users can sort recipes by:

- rating
- recency

### Recipe Creation

Cooks and Experts can create community recipes including:

- title
- ingredients
- steps
- optional images

Draft recipes can be saved before publishing.

### Search & Filtering

Users can search recipes by:

- dish name
- ingredient

Users can filter recipes by:

- allergens
- region

### Recipe Interaction

Users can:

- rate recipes
- comment on recipes

Ratings will be averaged to determine recipe ranking.

### Accessible UI

The interface will include:

- responsive design
- large readable fonts
- clear navigation for older users

### Infrastructure

The system will include:

- separate backend and frontend services
- API-based communication
- containerized deployment
- CI/CD pipeline

---

# Tasks by Area

## Backend

**Responsible:**  
Ahmet Baha Bayrakçıoğlu  
Baran Korkmaz  
Furkan Çoban  

Tasks:

- Design the initial database schema
  - users
  - profiles
  - dishes
  - recipes
  - ratings
  - comments
- Implement authentication endpoints
  - register
  - login
- Implement RESTful API endpoints for recipe CRUD
  - create recipe
  - read recipe
  - update recipe
  - delete recipe
- Implement search and filtering endpoints
- Implement rating and comment endpoints
- Update recipe score after ratings
- Write unit tests for critical endpoints
- Document API routes using OpenAPI / Swagger

---

## Frontend

**Responsible:**  
Ökkeş Berkay Acer  
Yüksel Ege Boyacı  
Hikmet Can Köseoğlu  
Yunus Yücesoy

Tasks:

- Create a simple responsive UI layout
- Implement registration and login pages
- Connect frontend forms to backend authentication
- Implement recipe listing page
- Implement recipe detail page including
  - ingredients
  - tools
  - preparation steps
  - comments
  - rating component
- Develop recipe creation form
- Implement draft saving
- Ensure accessibility with
  - large fonts
  - high contrast
  - keyboard navigation
- Conduct usability tests with representative users

---

## DevOps

**Responsible:**  
Furkan Çoban  
Yunus Yücesoy

Tasks:

- Structure repository into backend and frontend projects
- Enforce branch naming and commit conventions
- Create Dockerfiles for services
- Configure `docker-compose`
- Configure CI pipeline using GitHub Actions
- Run linting and tests on each push
- Build Docker images automatically
- Deploy staging environment (AWS / Heroku etc.)
- Manage environment variables securely
- Monitor build and deployment logs

---

## Deliverables for MVP

- Deployable web application
- Core recipe management functionality
- Search and filtering
- Rating and comment system
- CI/CD pipeline
- Dockerized deployment
- API documentation
- Basic user manual

---

# Milestone 2: Final Product

**Due date:** 14 May 2026

## Objectives

The final milestone expands the MVP into a **complete cultural recipe platform**.

It introduces advanced features including:

- voice-based recipe parsing
- ingredient substitution
- multilingual support
- user role hierarchy
- learner–expert matching
- personalization features

Performance, scalability, and security improvements will also be implemented.

---

# Feature Scope

## Recipe Parsing

The system will accept:

- free-form text recipes
- voice recordings

Recipes will be converted into structured data using:

- speech-to-text
- natural language processing

Voice transcription is intentionally excluded from the MVP and implemented here.

---

## Normalization & Conversions

The platform will:

- normalize informal ingredient descriptions
- convert measurement units
- dynamically adjust ingredient quantities when serving size changes

Recipes will also support **multilingual representation and translation**.

---

## Ingredient Substitution

The system will:

- model ingredient ontology
- suggest substitute ingredients when necessary

---

## User Role Hierarchy & Matching

The system will support three roles:

### Learner
- explores recipes
- rates recipes
- requests mentorship

### Cook
- publishes recipes

### Expert
- provides guidance
- mentors learners

---

## Advanced Search & Discovery

Users will be able to search recipes using:

- allergen filters
- dietary tags
- region
- available ingredients

Recommendation systems will use user ratings and preferences.

---

## Media & Annotations

Users can upload:

- cooking videos
- annotated techniques

---

## Notifications & Messaging

Users can:

- follow cooks and experts
- receive notifications
- send mentorship requests

---

## Personalization & Profiles

User profiles will include:

- dietary preferences
- allergen lists
- favourite cuisines
- saved recipes

---

## Performance & Security Improvements

Infrastructure improvements will include:

- caching
- rate limiting
- HTTPS configuration
- scalable deployment architecture

---

# Tasks by Area

## Backend

**Responsible:**  
Ahmet Baha Bayrakçıoğlu  
Baran Korkmaz  
Furkan Çoban  

Tasks:

- Integrate speech-to-text services (Whisper / Google Cloud Speech)
- Implement recipe parsing system
- Extend database schema for ingredient ontology
- Implement ingredient substitution logic
- Implement measurement normalization services
- Add translation services
- Implement role-based access control
- Implement learner–expert matching
- Implement advanced search and recommendation APIs
- Implement video metadata endpoints
- Implement messaging and notification APIs
- Optimize database queries
- Perform load testing

---

## Frontend

**Responsible:**  
Ökkeş Berkay Acer  
Yüksel Ege Boyacı  
Hikmet Can Köseoğlu  
Yunus Yücesoy

Tasks:

- Implement voice recipe input interface
- Implement ingredient substitution UI
- Implement serving size adjustment
- Implement translation toggle
- Create role-based dashboards
- Implement mentorship matching interface
- Implement video upload and annotation interface
- Implement messaging system UI
- Improve accessibility
- Conduct cross-browser testing

---

## DevOps

**Responsible:**  
Furkan Çoban  
Yunus Yücesoy

Tasks:

- Integrate external AI services
- Extend CI/CD pipeline for integration testing
- Deploy scalable infrastructure
- Implement caching (Redis / CDN)
- Configure HTTPS
- Implement monitoring tools (Prometheus / Grafana)
- Implement logging
- Apply security best practices
- Prepare staging and production environments

---

# Deliverables for Final Milestone

- Fully featured deployed platform
- Voice-based recipe input
- Ingredient substitution system
- Multilingual recipe support
- Expert mentorship system
- Production-ready infrastructure
- Comprehensive documentation
- Updated wiki pages
- Integration and performance tests
- Final project presentation

---

# Role Assignments Summary

| Member | Primary Role | MVP Responsibilities | Final Milestone Focus |
|------|------|------|------|
| **Ahmet Baha Bayrakçıoğlu** | Backend | Database design, authentication, recipe CRUD APIs| NLP parser, normalization services, role-based access control |
| **Baran Korkmaz** | Backend | API design, rating/comment endpoints, testing | Speech-to-text integration, messaging APIs |
| **Ökkeş Berkay Acer** | Frontend | UI design, recipe listing/detail pages | Voice input UI, ingredient substitution UI |
| **Yüksel Ege Boyacı** | Frontend | Registration/login pages, recipe creation form | Translation toggle, profile dashboards |
| **Hikmet Can Köseoğlu** | Frontend | Navigation, search/filter UI, accessibility | Messaging interface, personalization features |
| **Furkan Çoban** | DevOps/Backend | Docker setup, CI pipeline, search/filter endpoints | Service integration, scalable infrastructure |
| **Yunus Yücesoy** | DevOps/Frontend | CI/CD pipelines, environment setup, web UI development | Security and observability, monitoring, advanced frontend features |
---

# Notes

- The **MVP milestone** prioritizes delivering a usable product quickly.
- Advanced features are intentionally postponed to the **Final Milestone**.
- Detailed implementation tasks will be tracked using the **GitHub Project board**.
- Requirements may evolve based on stakeholder feedback and usability testing.