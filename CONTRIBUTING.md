# Contributing to OR/Studio

Thanks for helping. OR/Studio is a small project maintained by one person, so a short, focused change is the easiest to review.

## Set up

```bash
git clone https://github.com/Jay-Naik2526/or-studio.git
cd or-studio
npm install
npm run dev        # http://localhost:5173
```

Node 18 or newer is fine.

## Before you open a pull request

```bash
npm test           # unit and property tests
npm run typecheck  # strict TypeScript
npm run build      # must succeed
```

All three must pass.

## Where things live

- `src/core` holds the solvers. They are pure TypeScript with no React or DOM, so they are easy to test.
- `src/components` holds the screens and visualisations.
- `src/data/library.ts` holds the worked problem library. Every entry has a `check` value that the tests re-derive.
- `tests/unit` holds the tests. Solvers are checked against independent oracles (brute force, duality, a second algorithm), not against themselves.

## Good first contributions

- Add a textbook problem to `src/data/library.ts` with its known answer in `check`. The test suite will verify it.
- Improve an explanation string for a step, or name a common misconception for tutor mode.
- Report an input that crashes or freezes a module, with the exact input.
- Look at the issues labelled `good first issue`.

## Rules of the road

- **Exactness first.** Do not introduce floating point into a solver that is exact today. Use the `Rational` type in `src/core/math`.
- **Add a test** with every change to a solver. If you fix a bug, add the case that failed.
- **Keep the app offline.** No network calls, no account, no tracking.
- Keep a pull request to one change, and say what you checked.

## Reporting a bug

Open an issue with the module, the exact input (or the share link from the app), what you expected and what happened.
