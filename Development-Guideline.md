<html><head></head><body><h1>Git Conventions</h1>
<blockquote>
<p>Guidelines for branching, commits, and pull requests.</p>
</blockquote>
<hr>
<h2>🌿 Branching</h2>
<p><strong>Format:</strong> <code>&lt;area&gt;/&lt;type&gt;/&lt;short-description&gt;</code></p>

Area | Use for
-- | --
frontend | UI, client-side code
backend | Server, API, database
docs | Documentation only (no area prefix needed)


<p><strong>Examples:</strong></p>
<pre><code>[Frontend/Feature] Add user authentication flow
[Frontend/Fix] Correct login redirect on session expiry
[Frontend/Refactor] Simplify cart calculation logic
[Backend/Feature] Add JWT refresh token endpoint
[Backend/Fix] Resolve payment gateway crash on timeout
[Backend/Refactor] Simplify error handling middleware
[Docs] Update API endpoint documentation
</code></pre>
<h3>PR Description Template</h3>
<pre><code class="language-markdown">## What does this PR do?
&lt;!-- One or two sentences summarizing the change --&gt;

## How to test
&lt;!-- Steps to verify the change works correctly --&gt;

## Related issue
Closes #&lt;issue-number&gt;
</code></pre>
<p><strong>Rules:</strong></p>
<ul>
<li>Always link to a related issue if one exists (<code>Closes #42</code>)</li>
<li>At least <strong>1 reviewer</strong> required before merging</li>
<li>Squash commits on merge to keep history clean</li>
</ul>
<hr>
<h2>🗂️ Branch Structure</h2>
<pre><code>main                          ← production-ready, always stable
frontend/feature/...          ┐
frontend/fix/...               |
frontend/refactor/...          |
backend/feature/...            ├ branch off main, PR back into main
backend/fix/...                |
backend/refactor/...           |
docs/...                      ┘
</code></pre></body></html># Git Conventions

> Guidelines for branching, commits, and pull requests.

---

## 🌿 Branching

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

**Examples:**
```
frontend/feature/user-authentication
frontend/fix/login-redirect-loop
frontend/refactor/simplify-cart-logic
backend/feature/jwt-refresh-token
backend/fix/payment-gateway-crash
backend/refactor/error-handling-middleware
docs/update-api-docs
```

**Rules:**
- Lowercase and hyphens only — no underscores or spaces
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

## 🗂️ Branch Structure

```
main                          ← production-ready, always stable
frontend/feature/...          ┐
frontend/fix/...               |
frontend/refactor/...          |
backend/feature/...            ├ branch off main, PR back into main
backend/fix/...                |
backend/refactor/...           |
docs/...                      ┘
```