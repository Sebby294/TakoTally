# Contributing to TakoTally

Thank you for contributing to **TakoTally** (Team OnBreak – CSC 106). Please follow these branching, commit, and pull request conventions to keep our repository clean and aligned with `STYLE_GUIDE.md`.

## Branching Conventions
Never push changes directly to `main`. Create a descriptive branch from `main` for each task:
- `feature/<short-description>` — new features or functional updates (e.g., `feature/inventory-filter`)
- `fix/<short-description>` — bug fixes or UI/database corrections (e.g., `fix/offline-sync-banner`)
- `docs/<short-description>` — documentation updates (e.g., `docs/contributing-guide`)

## Commit Message Guidelines
Write clear, concise commit messages in the imperative mood explaining **what** changed and **why**:
- Good: `Add input validation for item quantity updates`
- Good: `Document Supabase migration order in README`
- Avoid: `update file`, `fix stuff`, `changes`

## Pull Request & Code Review Process
1. Push your branch to GitHub and open a **Pull Request (PR)** targeting `main`.
2. Summarize what was changed and reference any related SRS requirement (e.g., `FR-01`) in the PR description.
3. Verify your code follows `STYLE_GUIDE.md`, includes docstrings on public functions, and contains no private secrets or `service_role` keys.
4. Complete the review questions in `LW10_PEER_REVIEW.md` as a PR comment before merging into `main`.
