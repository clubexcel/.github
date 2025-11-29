# Club Excel GitHub Governance & Operations Manual

## 1. Introduction
Welcome to the **Club Excel** GitHub Organization. As a technical club, we adhere to professional software engineering standards. This document outlines the mandatory protocols for all members to ensure code quality, security, and seamless collaboration.

## 2. Repository Structure & Standards

All repositories within the organization must adhere to a clean and predictable structure.

### 2.1 Naming Conventions
- **Repositories:** Use `kebab-case`. (e.g., `event-registration-portal`, `app-backend`, `club-excel-website`).
- **Descriptive:** Names should clearly indicate the project's purpose.

### 2.2 Mandatory Files
Every repository **must** contain the following files at the root level:
- **`README.md`**: Project title, description, setup steps, and tech stack.
- **`.gitignore`**: To exclude `node_modules`, `dist`, and system files.
- **`LICENSE`**: Use the **MIT License** (unless otherwise specified).
- **`CONTRIBUTING.md`**: Setup instructions for developers.

## 3. Branching Strategy

We follow a strict branching model. **Direct pushes to the `main` (or `master`) branch are strictly prohibited.**

### 3.1 Mandatory Branch Types
All members must use the following naming conventions when creating branches:

| Branch Name | Type | Source Branch | Description |
| :--- | :--- | :--- | :--- |
| **`main`** (or `master`) | **Production** | N/A | Production-ready code. **Protected.** No direct edits allowed. |
| **`develop`** | **Integration** | `main` | Testing environment. All features merge here first. |
| **`feature/*`** | **Feature** | `develop` | For new features.<br>Ex: `feature/user-auth` |
| **`bugfix/*`** | **Fix** | `develop` | For standard bug fixes.<br>Ex: `bugfix/nav-alignment` |
| **`hotfix/*`** | **Urgent** | `main` | **Urgent** production fixes only.<br>Ex: `hotfix/security-patch` |

### 3.2 The Workflow
1. **Start:** Checkout `develop` and pull the latest changes.
   `git checkout develop && git pull origin develop`
2. **Create:** Create your branch based on the work type.
   `git checkout -b feature/my-cool-feature`
3. **Work:** Write code and commit.
4. **Push:** Push your branch to GitHub.
   `git push origin feature/my-cool-feature`
5. **Merge:** Open a Pull Request (PR) to merge your branch into `develop`.

## 4. Commit Message Conventions

We adhere to the **Conventional Commits** specification.

### Format
`type(scope): subject`

### Types
- **feat**: A new feature
- **fix**: A bug fix
- **docs**: Documentation only changes
- **style**: Formatting (white-space, etc.)
- **refactor**: Code change that neither fixes a bug nor adds a feature
- **test**: Adding missing tests
- **chore**: Maintenance tasks

**Examples:**
> `feat(auth): add google login`
> `fix(ui): adjust button padding on mobile`

## 5. Pull Requests (PR) & Code Review

### 5.1 PR Requirements
- **Title:** Must follow commit convention (e.g., `feat: Add Dashboard`).
- **Description:** Explain *what* changed and *why*.
- **Screenshots:** Mandatory for UI changes.
- **Linking:** Link the PR to the Issue (e.g., "Closes #10").

### 5.2 Approval Process
- **Reviewers:** At least **1** approval is required before merging.
- **Checks:** CI/CD checks (linting/tests) must pass.
- **No Self-Merge:** You cannot approve or merge your own PR.

## 6. Issue Management

- **Labels:**
    - `bug`: Something isn't working.
    - `enhancement`: New feature request.
    - `good first issue`: Good for beginners.
- **Rule:** Do not start coding until an Issue is created and assigned to you.

## 7. Security Policies

- **2FA:** Two-Factor Authentication is **mandatory** for all members.
- **Secrets:** NEVER commit API keys or passwords. Use `.env` files locally and GitHub Secrets for deployment.
- **Access:** Only Club Leads have Admin access.

## 8. Quality Standards & CI/CD

- **Linting:** Code must be linted (ESLint, Prettier, etc.) before pushing.
- **Testing:** Critical functions should have unit tests.
- **Build:** The code must build successfully without errors.

## 9. Code of Conduct

- **Respect:** Critique the code, not the person.
- **Growth:** Seniors must mentor Juniors during code reviews.
- **Integrity:** No plagiarism. Credit external sources if used.

## 10. Repository Lifecycle

- **Active:** Currently in development.
- **Archived:** Old projects/hackathon repos must be marked "Archived" (read-only).
- **Releases:** Tag versions (e.g., `v1.0.0`) when deploying to production.
