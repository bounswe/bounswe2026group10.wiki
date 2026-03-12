# Lab Report - Stub App Completion

## Stub App Completion

All team members managed to finish their parts (button, Dockerfile, merge to feature/stub-app):

| Member | Button | Task | Status |
|--------|--------|------|--------|
| Hikmet Can Köseoğlu| Button 1 - USD/TRY Rate | Fetches live USD/TRY exchange rate | ✅ Complete |
| Furkan Çoban | Button 2 - Weather API | Weather API | ✅ Complete |
| Ahmet Baha Bayrakçıoğlu | Button 3 - Random Joke | Fetches and displays a random joke (Ahmet Baha Bayrakçıoğlu) | ✅ Complete |
| Baran Korkmaz | Button 4 - Random Football Player | Fetches and displays a random football player | ✅ Complete |
| Yunus Yücesoy | Button 5 - Countries| Country Explorer | ✅ Complete |
| **Ökkeş Berkay Acer** | **Button 6 - Fetch Cat Fact** | **Fetches a random cat fact from the Cat Fact API and opens it in a styled new page** | **✅ Complete** |
| Yüksel Ege Boyacı | Button 7 - Global Commodities | Opens a live commodities dashboard | ✅ Complete |

## Planning Situation

[Brief description of your planning situation for the term]

## Conventions

### Branching

**Format:** `<area>/<type>/<short-description>`

| Area | Use for |
|------|---------|
| `frontend` | UI, client-side code |
| `backend` | Server, API, database |
| `docs` | Documentation only (no area prefix needed) |

| Type | Use for |
|------|---------|
| `feature` | New functionality |
| `fix` | Bug fixes |
| `refactor` | Code restructuring |

**Rules:**
- Lowercase and hyphens only — no underscores or spaces
- Keep the description short and meaningful (3–5 words)
- `docs` branches need no area prefix
- Always branch off `main`
- Delete the branch after merging

### Commits

Follows the [Conventional Commits](https://www.conventionalcommits.org/) specification.

**Format:** `<type>(<scope>): <short message>`

| Type | Use for |
|------|---------|
| `feat` | A new feature |
| `fix` | A bug fix |
| `refactor` | Code change that neither fixes a bug nor adds a feature |
| `test` | Adding or fixing tests |
| `docs` | Documentation only changes |
| `style` | Formatting, whitespace, missing semicolons — no logic change |

**Rules:**
- Scope is optional but recommended — use the affected area (`auth`, `api`, `ui`, `db`, etc.)
- Message in **imperative mood**: *"add"* not *"added"* or *"adds"*
- Keep the full line under 72 characters
- No period at the end

### Pull Requests

**Format:** `[Area/Type] Short description of what this PR does`
## Team Structure and Roles

The team has been organized with dedicated roles to ensure clear ownership and efficient collaboration. Each member is assigned a primary role, and everyone is expected to participate in cross-functional code reviews to maintain shared understanding of the full codebase.

| Role | Member |
|------|--------|
| **Backend** | Ahmet Baha Bayrakçıoğlu |
| **Backend** | Baran Korkmaz |
| **Frontend** | Ökkeş Berkay Acer |
| **Frontend** | Yüksel Ege Boyacı |
| **Frontend** | Hikmet Can Köseoğlu |
| **DevOps** | Furkan Çoban |						                                                                                                                                                                                                                                 | **DevOps** | Yunus Yücesoy |

- **Backend (2 members):** Responsible for server-side logic, API design, and database management.
- **Frontend (3 members):** Responsible for UI development, client-side logic, and user experience.
- **DevOps (2 member):** Responsible for CI/CD pipelines, Docker configuration, deployment, and infrastructure.
- **Cross-functional reviews:** All team members are expected to participate in code reviews across all areas to ensure shared knowledge and code quality.
**PR Description Template:**
## Individual Contributions

### Ökkeş Berkay Acer

- **Button 6 — Fetch Cat Fact:** Implemented the `onButton6Click()` handler in `handlers.js` that calls the [Cat Fact API](https://catfact.ninja/fact) using the Fetch API. On click, it opens a new browser tab with a custom-designed cat-themed page displaying the fetched fact. The page features a bouncing cat emoji, a purple/pink gradient background, a golden fact card with dashed border, paw print decorations, and a close button.
- **Dockerfile & .dockerignore:** Contributed to the Docker setup using `nginx:alpine` to serve the static app. Added a `.dockerignore` file to exclude unnecessary files from the build context.
- Updated `config.js` to set the Button 6 label to "Fetch Cat Fact".
- [#87](https://github.com/bounswe/bounswe2026group10/issues/87) — Opened an issue to agree on a consistent branch naming convention to keep the repository organized and make collaboration easier.
- [#86](https://github.com/bounswe/bounswe2026group10/issues/86) — Opened an issue to agree on a commit naming convention following the Conventional Commits format, to maintain a consistent and readable commit history.
- Collaborated on establishing project-wide development conventions, including Pull Request (PR) standards, branch naming strategies, and commit message formats [#85](https://github.com/bounswe/bounswe2026group10/issues/85), [#86](https://github.com/bounswe/bounswe2026group10/issues/86), [#87](https://github.com/bounswe/bounswe2026group10/issues/87). Contributed to the definition of a consistent Git workflow to ensure code quality, maintainability, and clear version history across the repository.

### Ahmet Baha Bayrakçıoğlu
- Added button 3 implementation with a public api [#93](https://github.com/bounswe/bounswe2026group10/issues/93).
- ⁠Creating branch named as Stub-App [#81](https://github.com/bounswe/bounswe2026group10/issues/81).
- ⁠Decide on Branch Naming Convention [#87](https://github.com/bounswe/bounswe2026group10/issues/102).

### Yüksel Ege Boyacı
- Implemented an API connection to fetch and display global commodity prices [#100](https://github.com/bounswe/bounswe2026group10/issues/100). Created a dedicated page and integrated real-time data fetching to provide users with up-to-date market information, ensuring seamless navigation and data presentation.

- Collaborated on establishing project-wide development conventions, including Pull Request (PR) standards, branch naming strategies, and commit message formats [#85](https://github.com/bounswe/bounswe2026group10/issues/85), [#86](https://github.com/bounswe/bounswe2026group10/issues/86), [#87](https://github.com/bounswe/bounswe2026group10/issues/87). Contributed to the definition of a consistent Git workflow to ensure code quality, maintainability, and clear version history across the repository.

- Participated in the decision-making process for team structure and role distribution [#84](https://github.com/bounswe/bounswe2026group10/issues/84). Helped define the organizational framework for the group, ensuring that responsibilities are clearly assigned and aligned with individual strengths and project requirements.

- Assisted in selecting the technology stack for development [#83](https://github.com/bounswe/bounswe2026group10/issues/83). Evaluated various frameworks and tools to determine the most efficient and scalable architecture for the project's technical requirements.

- Participated in the team discussion and created the implementation plan outlining the goals and deliverables for the MVP milestone [#88](https://github.com/bounswe/bounswe2026group10/issues/88).

### Furkan Çoban
 - Helped with creating the Stub-App branch for lab 5 #81. Set up the initial branch structure to enable parallel development across the team.
 - Implemented a weather feature for Istanbul #101. Added a weather button that fetches and displays live data from the OpenMeteo API, updating Button 2’s label in config.js and integrating the API call on click.


### Baran Korkmaz
- Sent the drafted stakeholder emails to the relevant parties and am currently awaiting responses [#80](https://github.com/bounswe/bounswe2026group10/issues/80).
- Created the feature/stub-app branch to serve as the base for the stub application collective work [#81](https://github.com/bounswe/bounswe2026group10/issues/81).
- Participated in the team structure discussion and decided on roles and sub-teams. Took on the role of backend developer within the - -specialized sub-teams structure [#84](https://github.com/bounswe/bounswe2026group10/issues/84).
- Participated in the team discussion and defined pull request conventions to be followed throughout the project [#85](https://github.com/bounswe/bounswe2026group10[text](url)/issues/85).
- Participated in the team discussion and decided on a commit naming convention to be used across the repository [#86](https://github.com/bounswe/bounswe2026group10/issues/86).
- Participated in the team discussion and decided on a branch naming convention to be used across the repository [#87](https://github.com/bounswe/bounswe2026group10/issues/87).
- Participated in the team discussion and created the implementation plan outlining the goals and deliverables for the MVP milestone [#88](https://github.com/bounswe/bounswe2026group10/issues/88).
- Implemented button 4 for the stub application, which sends a request to a public API and displays a random player result on a new page [#102](https://github.com/bounswe/bounswe2026group10/issues/102).

### Hikmet Can Köseoğlu
- Implemented Button 1 on Stub App [#103](https://github.com/bounswe/bounswe2026group10/issues/103)
- Created the lab report creation issue [#99](https://github.com/bounswe/bounswe2026group10/issues/99)
- Created the wiki page on development guidelines regarding the naming conventions and merging procedures [#89](https://github.com/bounswe/bounswe2026group10/issues/89)

### Yunus Yücesoy
- **Button 5 — Country Explorer:** Implemented the `onButton5Click()` handler in `handlers.js` that navigates to `countries.html`. The page fetches data from the [REST Countries API](https://restcountries.com) and displays Turkey by default. A sidebar allows switching between 4 countries (Turkey, Germany, Japan, Brazil), dynamically updating flag, capital, population, currency, languages, and more. [#97](https://github.com/bounswe/bounswe2026group10/issues/97)
- **Dockerfile:** Contributed to the Docker setup using `nginx:alpine` to serve the static app on port 80.
- Updated `config.js` to set the Button 5 label to "Countries".
- Participated in team discussions on branch naming [#87](https://github.com/bounswe/bounswe2026group10/issues/87), commit conventions [#86](https://github.com/bounswe/bounswe2026group10/issues/86), PR standards [#85](https://github.com/bounswe/bounswe2026group10/issues/85), team structure [#84](https://github.com/bounswe/bounswe2026group10/issues/84), and the creation of the `feature/stub-app` branch [#81](https://github.com/bounswe/bounswe2026group10/issues/81).