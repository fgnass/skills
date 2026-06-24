# skills

A growing collection of [agent skills](https://docs.claude.com/en/docs/claude-code/skills) for day-to-day development work.

## Install

Add a skill to your project with the [`skills`](https://www.npmjs.com/package/skills) CLI:

```sh
npx skills@latest add fgnass/skills/improve-frontend-architecture
```

To browse and add interactively from this repo:

```sh
npx skills@latest add fgnass/skills
```

## Skills

### [improve-frontend-architecture](improve-frontend-architecture/SKILL.md)

Analyze a **React or Preact** frontend and surface consolidation opportunities. Moves that turn scattered, hand-rolled UI into a small set of reusable **primitives** and **components** driven by **variants** and **tokens**, with one consistent way to reach the backend.

It detects the existing stack (UI library, variant handling, data layer, linting), walks the codebase against a set of checks (duplicated UI, underused primitives, className branching that wants a variant library, one-off Tailwind values, mixed backend access, and more), and presents findings as a self-contained HTML report with before/after diffs, recommendation-strength badges, and effort tags. With your approval it applies the picks incrementally, verifying visual changes against a screenshot baseline.

→ [`improve-frontend-architecture/SKILL.md`](improve-frontend-architecture/SKILL.md)
