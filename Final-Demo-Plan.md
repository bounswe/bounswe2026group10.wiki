# Final Demo Plan — Cross-Generational Recipe & Food Heritage Platform (Roots & Recipes)

**Final Milestone Demo Date:** 14 May 2026

**Total Demo Length:** 10 minutes + 2 min Q&A

**Platforms Demonstrated:** Web (React + TypeScript on Vercel) and Mobile (React Native + Expo)

**Backend / Data:** Node.js (TypeScript) + Supabase (PostgreSQL, Auth, Storage)

## 1. Goals of This Demo

The MVP demo already covered Scenarios 1, 2 and 3 (Elif's recipe creation, Ayşe's "alternatives" search, Hans's allergen-filter discovery). For the Final Milestone we deliberately leave those alone and tell **one new end-to-end story — Scenario 4 — across both platforms**. This gives the audience genuinely new material and squarely targets the two biggest pieces of MVP / stakeholder feedback: cultural depth and structural cultural relations.

## 2. Demo Structure (10 minutes)

One scenario, one persona (**Deniz Aydın**, Learner), shown on **Web first** (deep cultural discovery uses screen real estate well) and continued on **Mobile** (the cooking / engagement half — the natural place for a phone). Same logged-in user; the mobile leg picks up the recipe Deniz saved on the web.

| Time | Section | Platform | Presenter / Controller |
|------|---------|----------|------------------------|
| 0:00 – 0:30 | Introduction & "what's new since MVP" | Slide | **Baha** |
| 0:30 – 4:45 | **Scenario 4 — Part 1: Cultural discovery** | **Web** | **Hikmet** narrates / **Berkay** drives browser |
| 4:45 – 5:00 | Transition | — | **Baha** |
| 5:00 – 8:45 | **Scenario 4 — Part 2: Cook & engage on the go** | **Mobile**  | **Baran** narrates / **Yunus** drives device |
| 8:45 – 9:30 | Wrap-up: improvements since MVP + live deployed URL + monitoring | Slide | **Baha** |


## 3. User Scenario (Scenario 4 — extended cross-platform)

[Scenario 4 Link](https://github.com/bounswe/bounswe2026group10/wiki/Scenario-4)

*Persona:* Deniz Aydın, 29, marketing professional from Istanbul, *Learner* role. Curious about food traditions across cultures; wants to understand cultural significance, not just recipes.

*Top-level goal:* Find a Turkish recipe that mirrors a Social Gathering tradition she discovered in Japanese cuisine, then actually cook it tonight.

*Why split the scenario across web and mobile:* Deniz's discovery happens at her desk on the web (where region/tag exploration is comfortable on a wide screen). She then walks into the kitchen with her phone and uses the *same logged-in account* to cook from the saved recipe — exactly the cross-device journey we want the audience to feel.

*Features touched (whole journey):*
Region-scoped cultural-event tag taxonomy · cascade filtering (region → genre → variety → recipe) · bidirectional recipe ↔️ heritage navigation · save-to-favourites cross-device sync · serving-size recalculation · ingredient substitution (cumin → black pepper) · language switch (TR ↔️ EN) · step-by-step video guide on mobile · rating + comment.

## 4. Demo Script

### 0:00 – 0:30 (Baha) — Introduction
Open on a slide titled **"Roots & Recipes — Final Milestone"**. One sentence on vision: *"a cross-generational platform that preserves traditional recipes, techniques and food stories from elder cooks."* One sentence framing the demo: *"At the MVP we walked you through three scenarios. Today we'll show one brand-new end-to-end journey that lives across web and mobile — and that puts cultural meaning, the area you pushed us hardest on, at the centre."* Hand off to Hikmet.

### 0:30 – 4:45 (Hikmet narrates · Berkay drives browser) — Scenario 4 · Part 1: Web · Cultural discovery

> Browser tab opens **already authenticated** as Deniz (Learner). Discovery page loaded.

- **0:30 – 0:55** Hikmet (in character as Deniz): *"I'm Deniz. I love understanding the cultural meaning behind dishes. Tonight I want to find something tied to a social-gathering tradition — but I want to start by exploring how other cultures handle it first."* Berkay opens the **Search & Browse** screen.
- **0:55 – 1:35** Berkay sets **Region = Japan**. The cultural-event tag panel re-renders with Japan-specific tags: *"Mochitsuki", "Hanami", "New Year", "Social Gathering"*. Berkay clicks **Mochitsuki** to filter; the catalogue updates to Japanese rice-pounding recipes. Berkay opens the top result and Hikmet narrates: *"This is the part the team rebuilt after the stakeholder meeting — the cultural taxonomy isn't a tag we typed in once; it's region-scoped knowledge that lives in the data model."*
- **1:35 – 2:10** On the Mochitsuki recipe page, Berkay scrolls to the **Story** section. Hikmet points to the **"Social Gathering" heritage card** under the narrative. *"This is the bidirectional link you asked for — every cultural tag is also a destination."* Berkay clicks the card; the platform navigates to the **Social Gathering heritage page** (cross-cultural overview). Berkay clicks back.
- **2:10 – 2:50** Hikmet: *"Now I'll do the experiment. I'll switch the region to Turkey and see what 'Social Gathering' looks like at home."* Berkay changes **Region = Turkey**. Tags re-render to *"Sıra Gecesi", "Wedding", "Social Gathering", "Bayram"*. Berkay clicks **Social Gathering** — results show Stews / Salads / Mezes; **Çiğ Köfte** rises to the top.
- **2:50 – 3:25** Berkay opens **Çiğ Köfte (Hikmet's version, 4.8★)**. Hikmet: *"There it is — Mochitsuki and Çiğ Köfte, two completely different cuisines, surfaced because they share a Social Gathering meaning. That's the cross-cultural correlation the stakeholder asked for."* Berkay scrolls to the **"Sıra Gecesi"** heritage card under the story and clicks it: the platform navigates to a page describing the Şanlıurfa folk-music tradition with çiğ köfte at its centre. Back to the recipe.
- **3:25 – 3:55** Berkay changes serving size **4 → 2**; ingredient quantities recalculate live. Hikmet: *"It's just me at home tonight."*
- **3:55 – 4:20** Berkay clicks **Language: TR → EN**; the recipe + heritage card re-render in English. Hikmet: *"This is the same content — translated, not duplicated."*
- **4:20 – 4:45** Berkay clicks **★ Save** (the recipe is added to Deniz's favourites, synced to her account). Hikmet: *"I'm done at my desk. I'll pick this up on my phone in the kitchen."*

### 4:45 – 5:00 (Baha) — Transition
*"Same Deniz, same account, now on her phone in the kitchen. Watch how the cultural context follows her across devices."*

### 5:00 – 8:45 (Baran narrates · Yunus drives mobile) — Scenario 4 · Part 2: Mobile · Cook & engage

> Mobile device mirrored to the projector. App **already authenticated** as the same Deniz account. Home screen visible.

- **5:00 – 5:25** Yunus taps the **Favourites** tab. Çiğ Köfte appears at the top — saved 4 minutes ago from the web. Baran: *"The whole journey carries over — the saved language, the recalculated serving size for two, the substitution preferences. None of that is local to a device."* Yunus opens the recipe.
- **5:25 – 5:55** Yunus scrolls to the **Ingredients** section. Baran: *"I just realised I don't have cumin."* Yunus taps the cumin chip → the substitution sheet opens with **black pepper** suggested. Yunus accepts; the ingredient list updates.
- **5:55 – 6:35** Yunus taps **Start cooking → Step-by-step video guide**. The first step plays as a short clip. Baran narrates one or two steps as Yunus advances. *"Each step has its own video — designed for the kitchen, not for reading on a laptop."*
- **6:35 – 7:10** Mid-recipe, Yunus taps the **"Sıra Gecesi" heritage card** that's pinned at the bottom of the recipe view. The mobile heritage page opens with the same content from the web. Baran: *"Cultural context isn't a 'web only' feature — it's right there while you cook."* Yunus taps back to the recipe.
- **7:10 – 7:40** Yunus taps **Language: EN → TR** to read the original Turkish version. The recipe re-renders in TR; the heritage card under the story does the same. Baran: *"Both directions, fully translated."*
- **7:40 – 8:15** Yunus taps **"I made this — give feedback"**. Star rating sheet opens. Yunus selects **5★** and types a one-line comment in Turkish. Yunus submits; the recipe's average rating updates from **4.8 → 4.81** on the same screen.
- **8:15 – 8:45** Yunus taps **"Ask the author"** on the recipe header — the mentorship-request sheet opens (this is the new learner ↔️ expert connection added for the final milestone). Yunus sends a short pre-typed question. A confirmation toast appears: *"Request sent to Hikmet."* Baran: *"Deniz now has a path to the human behind the recipe — that's how cultural transmission becomes two-way."*

### 8:45 – 9:30 (Baha) — Wrap-up
Single slide titled **"What changed since the MVP"** with four bullets:
1. **Cultural taxonomy is structural** (region-scoped tags, not static labels).
2. **Bidirectional recipe ↔️ heritage navigation** is live on both web and mobile.
3. **Cross-cultural correlations** demonstrated (Mochitsuki ↔️ Çiğ Köfte via *Social Gathering*).
4. **Cross-device continuity**: same Deniz account, web → mobile, no re-login, no re-discovery.

Read out the deployed `https://` URL on screen and remind the audience the recipe they just saw is publicly reachable. Hand to Q&A.


## 5. Demo-Data Strategy

⁠All demo data is *pre-seeded into production Supabase* before the demo. No live data entry occurs during the presentation.

*User account (the only one we need on stage):*
•⁠  ⁠*Deniz Aydın* — Learner role. Already signed in on *one web browser tab* and on the *mobile device*. Same Supabase session across both clients so the favourites / language / serving-size state syncs visibly.

*Pre-populated cultural content (the spine of the scenario):*
•⁠  ⁠*Region taxonomy* populated with at least Japan, Turkey, Italy, Mexico so the region dropdown looks alive (only Japan and Turkey are clicked on stage).
•⁠  ⁠*Cultural-event tags* wired per region:
  - Japan: Mochitsuki, Hanami, New Year, *Social Gathering*.
  - Turkey: *Sıra Gecesi, Wedding, Bayram, **Social Gathering*.
•⁠  ⁠*Heritage entries* with rich content (story, region, related recipes), including:
  - *Sıra Gecesi* — Şanlıurfa folk-music gathering, çiğ köfte at its centre.
  - *Mochitsuki* — Japanese New Year rice-pounding tradition.
  - *Social Gathering* — cross-cultural overview page (the cross-correlation hub).
•⁠  ⁠*Recipes seeded with cultural links:*
  - *Çiğ Köfte (by Hikmet, 4.8★, 27 ratings)* — tagged Sıra Gecesi + Social Gathering; full TR + EN content; story; step-by-step video for every step.
  - At least *2 other Çiğ Köfte variants* at lower ratings so the "sorted by rating" order is visibly meaningful.
  - *Mochitsuki recipe* — tagged Mochitsuki + Social Gathering; story; one heritage card.
  - A handful of unrelated Turkish and Japanese recipes so the catalogue isn't suspiciously empty when filters are removed.

*Demo-specific fixtures the script depends on:*
•⁠  ⁠*Substitution mapping* cumin ↔️ black pepper configured in the ingredient ontology table.
•⁠  ⁠*Multilingual fixtures: Çiğ Köfte recipe + Sıra Gecesi heritage page available in both **TR and EN* with human-reviewed translations (no live machine translation on stage).
•⁠  ⁠*Step-by-step video clips* uploaded for the Çiğ Köfte recipe (one short clip per step, optimised for mobile).
•⁠  ⁠*Bidirectional links* verified: every cultural-event tag clicked in the script lands on a populated heritage page; every heritage page lists its related recipes.
•⁠  ⁠*Mentorship inbox* of the recipe author Hikmet is *empty at demo start*, so when Deniz taps "Ask the author" on mobile we can (off-stage if asked in Q&A) open Hikmet's account and prove the message landed.

## 6. Role Assignments

| Person | Demo Role |
|--------|-----------|
| **Ahmet Baha Bayrakçıoğlu** | Intro, transition, wrap-up; **timekeeper** |
| **Hikmet Can Köseoğlu** | Web-half narrator (plays *Deniz* on the laptop); Q&A on product / cultural data model |
| **Ökkeş Berkay Acer** | Web-half controller (drives the browser); Q&A on frontend |
| **Baran Korkmaz** | Mobile-half narrator (continues *Deniz* on the phone); Q&A on mobile |
| **Yunus Yücesoy** | Mobile-half controller (drives the device, owns mirroring); Q&A on infra & deployment |
| **Yüksel Ege Boyacı** | **Note-taker** during the demo; on-call Q&A for translation / serving-size flow |
| **Furkan Çoban** | **Audience observer** (reactions / questions to flag); demo-data owner; Q&A on backend |
