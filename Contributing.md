# Contributing
 
## Branch workflow
 
<img width="680" height="300" alt="git_branching_release_flow" src="https://github.com/user-attachments/assets/eda62dfe-fd37-4b29-a35d-7e7d5a8edc16" />

 
Every change lives on a short-lived branch and goes through a pull request into `dev`. `dev` is merged into `main` for a release, and after that a fresh `dev` is created from `main`.
 
## Branches
 
Format: `<type>/<issue-number>-<short-kebab-description>`

_type isn't required for branch names but its preferred._
 
| Branch | Issue | Meaning |
|---|---|---|
| `feat/12-login-form` | #12 | New feature |
| `fix/15-survey-export` | #15 | Bug fix |
| `refactor/18-booking-service` | #18 | Restructure without behaviour change |
| `docs/19-wiki-contributing` | #19 | Documentation only |
| `chore/23-bump-dependencies` | #23 | Tooling, config, dependencies |
 
Rules:
 
- Every branch starts from an issue. No issue yet? Create one first.
- The number in the branch name is the issue it closes.
- The description is a shortened form of the issue title.
- Branch from an up-to-date `dev`.
- Lowercase, hyphens only, no spaces, English only.
- One branch per concern.
- Delete the branch after merge.
## Commit messages
 
Format: [Conventional Commits](https://www.conventionalcommits.org/)
 
```
<type>(<optional scope>): <summary>
```
 
Examples:
 
```
feat(auth): add password reset flow
fix(export): escape commas in csv cells
refactor(booking): extract availability check
docs: add contributing guide
chore: bump typescript to 5.6
```
 
Rules:
 
- Types: `feat`, `fix`, `refactor`, `docs`, `test`, `chore`, `perf`, `ci`.
- Summary in imperative mood: "add", not "added" or "adds".
- Lowercase, no trailing period, 72 characters or fewer.
- Breaking change: add `!` after the type, e.g. `feat(api)!: rename survey id field`.
- Explain the why in the body when the summary is not enough.
## Pull requests
 
- Target branch: `dev`. Never open a feature PR against `main`.
- Title follows the commit format, since it becomes the squash commit message.
- Keep PRs small enough to review in one sitting.
- Link the issue from the branch name in the description: `Closes #12`.
- Open as a draft while work is in progress.
- At least one approval before merge.
- All checks must pass before merge.
- Resolve every review comment before merging.
- Squash and merge only.
### PR description template
 
```markdown
## What
One or two sentences on what changed.
 
## Why
The problem this solves. Link the issue.
 
## How to verify
Steps a reviewer can follow.
```
 
## Releasing dev to main
 
`dev` is merged into `main` when a release is ready. Because the merge is a squash, `dev` and `main` end up with different histories, so `dev` must be recreated afterwards.
 
1. Open a PR from `dev` to `main` titled `release: <version or sprint>`.
2. Get approval, wait for green checks, then squash and merge.
3. Delete `dev`.
4. Create a new `dev` from `main`:
```
   git checkout main
   git pull
   git checkout -b dev
   git push -u origin dev
```
 
5. Everyone rebases their open branches onto the new `dev`.
Rules:
 
- Do not merge anything else into `dev` between steps 2 and 4.
- Announce the new `dev` to the team once step 4 is done.
- Rebase open feature branches after the new `dev` exists:
```
git fetch origin
git rebase --onto origin/dev <old-dev-tip> <your-branch>
```
 
## Review etiquette
 
- Reviewers respond within one working day.
- Prefix nitpicks with `nit:` so the author knows they are optional.
- Authors do not merge their own PR without an approval.
## Quick checklist
 
```
[ ] Issue exists
[ ] Branch named <type>/<issue-number>-<description>
[ ] Branch cut from dev
[ ] Commits follow Conventional Commits
[ ] PR targets dev
[ ] PR title follows commit format
[ ] Issue linked
[ ] Checks green
[ ] One approval
```
 