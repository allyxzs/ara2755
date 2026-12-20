# Contributing to ARA 2755 — Elephant Tracker

Thank you for helping improve this local-first, trilingual (EN/PT/ES) elephant tracker.

## Principles
- **Local-first:** the page must work offline from `index.html`, with no account, tracking, analytics or required network calls. Sensitive elephant locations must never leave the user's device by default.
- **i18n parity:** every user-facing string added in English must also be added in Portuguese (pt-BR) and Spanish (es) in the same change. Keep headings, prompts and exported labels aligned across `README.md`, `README.pt-BR.md` and `README.es.md`.
- **Safety first:** tracking advice must keep people at a distance and must never encourage approaching elephants or publishing real-time locations.

## Running tests
```sh
node tests/run.mjs
```
All checks must pass before you open a pull request. Add a check when you add a language string, a file, or a workflow.

## Making changes
1. Fork and branch from `main`.
2. Keep commits small and specific, one concern per commit.
3. Update `docs/guide.md` and `examples/scenarios.md` when behaviour changes, in all three languages.
4. Describe what you changed, how you tested it, and any translation choices in the pull request.

## Content guidelines
Use real, specific elephant-tracking detail (sign types, ageing, wind, water and forage anchors) rather than generic filler. Mark uncertainty honestly and prefer generalized areas over exact coordinates in every example.
