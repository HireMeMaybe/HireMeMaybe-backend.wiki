# Engineering Workflow & Collaboration Guidelines

A concise, practical guide for how we branch, commit, automate, track work, and document across our repos.

---

## 1. Branch Naming

### Pattern
`<type>/<scope>/<short-kebab-description>`

### Types
* **feat** – new user-facing feature
* **fix** – bug fix
* **refactor** – code change that neither fixes a bug nor adds a feature
* **perf** – performance improvement
* **chore** – tooling, deps, configs, housekeeping
* **docs** – documentation only
* **ops** – infra/DevOps/scripts
* **test** – add or improve tests
* **ci** – CI/CD pipeline changes

### Examples
* `feat/search/search-bar`
* `fix/auth/refresh-token-expiry`
* `refactor/api/user-service-split`
* `ops/vercel/deploy-hook-config`
* `ci/sonarqube/add-project-key`

### Rules
* Use lowercase and kebab-case
* Keep scope aligned to a domain, package, or feature area
* Keep description under ~5 words
* One issue → one branch (link the issue in PR)

---

## 2. Commit Messages (Conventional Commits)

### Format
`<type>(<optional-scope>): <summary in imperative>`

### Examples
* `feat(search): add search bar with debounced query`
* `fix(auth): handle expired refresh token properly`
* `refactor(api): extract user repository`
* `chore(deps): bump nextjs to 14.2.5`
* `ci(sonarqube): configure sonar-project properties`
* `docs(readme): add setup instructions`

### Guidelines
* Summary ≤ 72 chars, present tense: "add", "fix", "update"

---

## 3. Pull Requests

### Title
Implicit explanation of what this PR does

### Checklist
* Linked issue and GitHub Project item
* Screenshots for UI changes
* Tests added/updated
* Passing CI (build, tests, SonarQube quality gate)
* Small, focused PRs whenever possible

### Template (`.github/pull_request_template.md`)
```markdown

## Description

The description for the changes in this pull request.

## Functional Acceptance Criteria (Not required for Documentation update)

Expected behaviour and acceptance criteria of work in this pull request.

## Checklist
- [ ] Linked issue
- [ ] Linked GitHub Project item
- [ ] Tests added/updated
- [ ] CI green (build, tests, SonarQube)
- [ ] My code follows the Coding Guidelines.

## Screenshots / Demos
-
-
```
## 4. GitHub Actions (CI/CD)

### 4.1 Golang linting using `golangci-lint`
### 4.2 Testing backend logic, using `go test`

## 5. GitHub Projects (Tasks & Tracking)

### Principles
- Every task/issue is tracked in GitHub Projects
- Each issue must have: title, description, labels, assignee, estimate (optional), status

### Workflow
1. Create or update an issue
2. Add it to the appropriate Project board
3. Move through columns (Backlog → In Progress → In Review → Done)
4. Link the issue in the PR

### Issue Template (`.github/ISSUE_TEMPLATE/feature.yml`)
```yaml
name: Feature request
description: Suggest an idea for this project
title: "feat: "
labels: [feat]
body: [description] (optional)
```

## 6. Sprint Planning & Retrospective (Notion)

### Sprint Planning
- Define Sprint Goal
- Select issues into Sprint Backlog
- Capacity & estimates
- Risks & dependencies

### During Sprint
- Daily async updates → blockers, progress
- Keep GitHub Project statuses accurate

### Retrospective
- What went well
- What didn’t go well
- Action items (owner + due date)
- Metrics (throughput, carryover, build health)

### Notion Template
# Sprint N (YYYY-MM-DD → YYYY-MM-DD)

## Goal
- Define the main goal of the sprint in 1–2 sentences

## Backlog (linked GitHub view)
- [ ] Task 1
- [ ] Task 2
- [ ] Task 3

## Risks / Dependencies
- List risks or external dependencies here

## Retro

### Went well ✅
- Item 1
- Item 2

### Didn't go well ❌
- Item 1
- Item 2

### Actions 🔧
- [ ] Action item — Owner — Due Date
- [ ] Another action — Owner — Due Date

## 8. Branch Protection & Enforcements

- Require PR reviews (≥1)
- Require status checks: build/tests + SonarQube Quality Gate
- Enforce linear history (squash & merge preferred)
- Disallow direct pushes to prod and main

---

## 9. Folder & Config Quick Checklist

- `.github/workflows/` → CI (tests, Sonar, notify)
- `.github/ISSUE_TEMPLATE/` → issue templates
- `.github/pull_request_template.md`
- `sonar-project.properties`
- `CODEOWNERS`
- `CONTRIBUTING.md`
- `README.md`

---

## 10. TL;DR

- Branch: `type/scope/short-desc`
- Commit: Conventional Commits
- PR: small, summary
- CI: tests + Sonar; Vercel deploy → Discord notify
- Track: GitHub Projects is the source of truth
- Docs: GitHub Wiki per repo
- Sprints: Plan & retro in Notion
