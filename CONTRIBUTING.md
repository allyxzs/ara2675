# Contributing to ARA 2675 — Mountaineer · Solstices

Thank you for helping improve this local-first, trilingual (EN/PT/ES) earth & climate agent.

## Ground rules
- **Local-first:** the page must work offline from `index.html` with no account, tracking, analytics or network calls for core features. User data stays in the browser.
- **Trilingual parity (i18n):** every user-visible string must exist in English, Portuguese (PT-BR) and Spanish (ES) with equivalent meaning. When you add or change a label, hint, result or error message, update all three languages in the same change — never leave one language behind.
- **Specific, real content:** examples should stay true to the Mountaineer role and the Solstices theme (daylight windows, turnaround times, altitude, snow and sun exposure), with realistic numbers and safety caveats.

## Running the tests
```sh
node tests/run.mjs
```
The test script checks the repository structure and content parity. It must pass before you open a pull request; CI runs the same command on every push and pull request.

## Making a change
1. Fork the repository and create a branch from `main`.
2. Make a focused change: one feature, fix or translation pass per pull request.
3. Run `node tests/run.mjs` and open `index.html` locally to check all three languages.
4. Describe what changed, why, and how you tested it. Mention any string you could not translate so a reviewer can help.

## Documentation
Keep `README.md`, `README.pt-BR.md`, `README.es.md`, `docs/guide.md` and `examples/scenarios.md` in sync with behaviour changes, in all three languages.

## Safety
Planning content must never present estimates as guarantees. Keep turnaround, weather and avalanche caveats explicit.
