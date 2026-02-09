# Coding Standards

## Language & Tools

* **Language:** Python 3.9+
* **Linter & Formatter:** Ruff

## Code Repository

We will be using GitHub to host our remote repository. We will be making commits and pull requests to this repository. Active development will take place on feature branches. Changes will only be made to the main branch after a successful build, and after being reviewed by at least two other members.

## Branching Strategy

We use a simple 3-branch workflow:

- `main` is release-ready and should remain stable.
- `dev` is the shared integration branch where reviewed feature work is combined.
- `feature/*` branches are short-lived branches for individual tasks and improvements.

### Workflow

1. Create `feature/*` from `dev`.
2. Open a PR from `feature/*` into `dev` for review and CI checks.
3. Merge into `dev` once approved and passing checks.
4. When `dev` is stable, open a PR from `dev` into `main` for release.

### Diagram

feature/*  →  dev  →  main
  (PR)        (review + CI)  (release)

### Why this helps

This keeps `main` stable, forces integration issues to surface in `dev` before release and allows teammates to work in parallel on isolated `feature/*` branches without constant conflicts.

## Pull Requests

* Each pull request will be reviewed by at least two other developers before any changes can be pushed to the main branch.
* Continuous integration will ensure changes are only pushed to the main branch after a successful build.

## Definition of Done

A task or feature will be considered "Done" when it meets the following criteria:

* Committed code passes all unit tests.
* Committed code has been peer-reviewed and approved by at least one other team member.
* Relevant documentation has been updated.
* Changes to written documents have been reviewed and approved by multiple team members.

## Team AI Policy

Any usage of generative AI in this project will adhere to the Course Syllabus Gen AI policy. Namely, all AI-generated content will be refined and validated before being shipped. Required code reviews for pull requests will help honor this policy. Where necessary, AI will be cited as a source.
