## Branching Strategy

- **main**  
  - Represents the production-ready code.  
  - All releases are ultimately merged into this branch.
  - No direct commits.

- **dev**  
  - Serves as the integration branch for features, bug fixes, and improvements.  
  - All work should be merged into `dev` first and thoroughly tested before merging into `main`.
  - Avoid force pushs.

- **feat/***  
  - Feature branches.  
  - Use this prefix when working on a new feature.  
  - Example: `feat/user-authentication`

- **bugfix/***  
  - Bug fix branches.  
  - Use this prefix when addressing non-critical bugs.  
  - Example: `bugfix/login-error`

- **hotfix/***  
  - Hotfix branches.  
  - Use this prefix for urgent fixes that must go directly to production.  
  - Example: `hotfix/payment-crash`

- **release/***  
  - Release branches.  
  - Use this prefix for preparing a new production release.  
  - Example: `release/v1.2.0`

### Branch Creation
- **Always branch off from `dev`** when starting new work (feature, bugfix, or hotfix), except for urgent production fixes which may branch from `main` and then be merged back into `dev`.

---

## Commit Strategy
- Start with a lower letter.
- Use the present tense ("add feature" not "added feature").
- Should clearly indicate the change.
#### Commit Message Format
- Follow a commit message format like:  
  `type(scope): short description`  
  For example: `feat(auth): add JWT authentication`

### Prefix Keywords
- **`feat`**: Introduces a new feature.
- **`fix`**: Bug fix.
- **`docs`**: Documentation changes.
- **`style`**: Code style changes (formatting, missing semicolons, etc.).
- **`refactor`**: Code changes that neither add features nor fix bugs.
- **`test`**: Adding or updating tests.

---

## Pull Request (PR) Guidelines
- Clearly explain the purpose and changes.
- Open a PR against `dev` for merging feature and bugfix branches.
- All PRs must be reviewed by at least one other team member.
- Once the PR is approved, the creator should merge it and delete the feature/bugfix branch.
- For hotfixes, once the urgent fix is applied and tested, merge the branch into both `main` and `dev`.
---

## Merging Strategy

- **Squash Merges:** Use squash merging for feat branches to maintain a clean history.
- **Rebasing:** Use rebasing on local branches to keep history linear. Avoid rebasing branches that have been shared.

---

## Tagging and Versioning

- **Semantic Versioning:** Follow the format MAJOR.MINOR.PATCH.
- **Annotated Tags:** Use annotated tags to mark release points for clarity.

---

## Resolving Conflicts
- If a branch has conflicts with master, it's the responsibility of the branch's owner to resolve them.
- Always rebase your branch with main/dev to solve conflicts, instead of merging main into your branch.

## Other Best Practices
- **Small Commits**: A commit should address a single problem.
- **Regular Pulls:** Frequently pull (`git pull --rebase`) from the remote repository to keep your branch updated.
- **Avoid Large PRs:** Try to make small, focused PRs. This makes reviewing easier and faster.
---
