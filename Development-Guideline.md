<html><head></head><body><h1>Git Conventions</h1>
<blockquote>
<p>Guidelines for branching, commits, pull requests, and issues.</p>
</blockquote>
<hr>

## 🌿 Branching

**Format:** `<area>/<type>_<short-description>`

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

**Examples:**
```
frontend/feature_user-authentication
frontend/fix_login-redirect-loop
frontend/refactor_simplify-cart-logic
backend/feature_jwt-refresh-token
backend/fix_payment-gateway-crash
backend/refactor_error-handling-middleware
docs/update-api-docs
```

**Rules:**
- Lowercase and hyphens only — no underscores or spaces (except the `_` separating type and description)
- Keep the description short and meaningful (3–5 words)
- `docs` branches need no area prefix
- Always branch off `main`
- Delete the branch after merging

---

## ✅ Commits

Follows the [Conventional Commits](https://www.conventionalcommits.org/) specification.

**Format:** `<type>(<scope>): <short message> (<issue-ref>)`

| Type | Use for |
|------|---------|
| `feat` | A new feature |
| `fix` | A bug fix |
| `refactor` | Code change that neither fixes a bug nor adds a feature |
| `test` | Adding or fixing tests |
| `docs` | Documentation only changes |
| `style` | Formatting, whitespace, missing semicolons — no logic change |

**Examples:**
```
feat(auth): add JWT refresh token support (#142)
fix(cart): correct item count on empty state (#87)
refactor(api): simplify error handling middleware (#210)
test(user): add unit tests for profile update (#95)
docs(readme): add local setup instructions (#11)
style(global): fix indentation and trailing spaces (#300)
```

**Rules:**
- Scope is optional but recommended — use the affected area (`auth`, `api`, `ui`, `db`, etc.)
- Message in **imperative mood**: *"add"* not *"added"* or *"adds"*
- Keep the full line under 72 characters
- No period at the end
- **Always link the related issue** at the end of the message using `(#<issue-number>)`
- If no issue exists, create one before committing or use `(no-issue)` only in exceptional cases

---

## 🔀 Pull Requests

**Format:** `[Area/Type] Short description of what this PR does`

| Area | Use for |
|------|---------|
| `Frontend` | UI, client-side changes |
| `Backend` | Server, API, database changes |
| `Docs` | Documentation only (no area prefix needed) |

| Type | Use for |
|------|---------|
| `Feature` | New functionality |
| `Fix` | Bug fix |
| `Refactor` | Code restructuring |

**Examples:**
```
[Frontend/Feature] Add user authentication flow
[Frontend/Fix] Correct login redirect on session expiry
[Frontend/Refactor] Simplify cart calculation logic
[Backend/Feature] Add JWT refresh token endpoint
[Backend/Fix] Resolve payment gateway crash on timeout
[Backend/Refactor] Simplify error handling middleware
[Docs] Update API endpoint documentation
```

### PR Description Template

```markdown
## What does this PR do?
<!-- One or two sentences summarizing the change -->

## How to test
<!-- Steps to verify the change works correctly -->

## Related issue
Closes #<issue-number>
```

**Rules:**
- Always link to a related issue if one exists (`Closes #42`)
- At least **1 reviewer** required before merging
- Squash commits on merge to keep history clean

---

## 🐛 Issues

**Format:** `[AREA/TYPE] Short description of what needs to be done`

| Area | Use for |
|------|---------|
| `FRONTEND` | UI, client-side changes |
| `BACKEND` | Server, API, database changes |
| `DOCS` | Documentation only (no area prefix needed) |
| `DESIGN` | Visuals, branding, UX |

| Type | Use for |
|------|---------|
| `FEATURE` | New functionality to build |
| `FIX` | Bug or broken behavior |
| `REFACTOR` | Code restructuring |
| `TASK` | Non-code work (research, setup, decisions) |

**Examples:**
```
[FRONTEND/FEATURE] Add user authentication flow
[FRONTEND/FIX] Login redirects to blank page on session expiry
[BACKEND/FEATURE] Implement JWT refresh token endpoint
[BACKEND/FIX] Payment gateway crashes on timeout
[DESIGN/TASK] Define company visual identity
[DOCS] Add local setup instructions to README
```

### Issue Description Template
```markdown
## What is this about?
<!-- One or two sentences describing the problem or goal -->

## Details
<!-- Any extra context, screenshots, or reproduction steps -->

## Done Criteria
- [ ] ...
- [ ] ...
```

**Rules:**
- Keep the title short and actionable
- Always fill in at least one done criteria before assigning
- `DESIGN` and `TASK` type issues should still have clear done criteria
- Link related issues or PRs in the description when relevant