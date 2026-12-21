# Contributing to ARA 3070 — Dreamer · Villains

Thanks for helping the Dreamer dream better. This is a local-first, trilingual (EN/PT/ES) dreams & fantasy agent in a single `index.html`; contributions should keep it that way.

## Ground rules
- **Local-first, always.** No accounts, no servers, no analytics, no external requests at runtime. If a feature needs the network, it does not belong here.
- **One file agent.** The agent itself stays in `index.html`. Docs live in `docs/`, examples in `examples/`, tests in `tests/`.
- **Villains with heart.** New dream material should give villains a tender flaw, a forbidden object, or a secret kindness — menace plus melancholy, never cruelty for its own sake.

## Before you open a pull request
1. Run the test suite:

   ```bash
   node tests/run.mjs
   ```

   All checks must pass. The suite verifies the agent page, the three READMEs, the banner, and the license are present and consistent.
2. Open `index.html` locally and try your change in all three languages.
3. Keep commits small and descriptive, one logical change per commit.

## i18n parity (EN / PT-BR / ES)
Every user-facing string exists in English, Portuguese (PT-BR), and Spanish. When you add or change a string:
- Add it to all three languages in the same commit — never leave a language behind.
- Keep `README.md`, `README.pt-BR.md`, and `README.es.md` in sync: same sections, same order, same meaning.
- Mirror guide changes across the EN, PT, and ES sections of `docs/guide.md`.
- Prefer natural phrasing over literal translation, but keep names, moods, and depth levels equivalent.

## What makes a good contribution
- New dream seeds, moods, or villain archetypes with trilingual labels.
- Accessibility fixes: keyboard navigation, contrast, reduced motion.
- Documentation: clearer guide sections, new scenarios in `examples/scenarios.md` with PT/ES summaries.
- Bug fixes with a seed that reproduces the problem.

## What to avoid
- Dependencies, build steps, or frameworks.
- Tracking, fingerprinting, or storing anything beyond local browser storage.
- Machine-translated strings without a human pass.

## Reporting issues
Include your browser, the language selected, the exact dream seed, and what you expected versus what the Dreamer produced. A screenshot helps; your seeds never leave your device unless you paste them into the issue yourself.
