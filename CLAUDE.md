# soft-ui

Warm minimal design system skill for Claude Code. Generates approachable, conversational dashboard interfaces with rounded corners, minimal borders, and muted natural palettes.

## Repository structure

- `skills/soft-ui/` — The Claude Code skill (copy to `.claude/skills/soft-ui/` in your project)
- `starters/default/` — Starter template for new projects

## The skill

### Three-layer architecture

1. **SKILL.md** = Rulebook — design philosophy, rules, component specs, self-expansion instructions
2. **registry.json** = Dictionary — what components exist and where to find them
3. **.tsx files** = Implementation reference — pinned code the AI reads when building

### Self-expanding

When the agent needs a component that doesn't exist, it creates the .tsx file following SKILL.md rules, registers it in `.clarity-catalog.json`, and future sessions reuse it. The library grows with the project.

### Key files

- `skills/soft-ui/SKILL.md` — Rulebook: design rules, component specs, self-expansion instructions
- `skills/soft-ui/registry.json` — Component registry with names, tags, and file paths
- `skills/soft-ui/components/` — 27 `.tsx` source files (copy-paste ready)
- `skills/soft-ui/layouts/` — 6 `.tsx` layout reference implementations
- `skills/soft-ui/tokens/` — JSON design tokens (source of truth for all values)
- `skills/soft-ui/patterns/` — Cross-cutting guidance (responsive, density, dark mode, a11y, composition)
- `skills/soft-ui/palettes/` — 4 palette selection guides (soft-teal, soft-sage, soft-lavender, soft-clay)

**Stack:** Next.js 15 + React 19 + Tailwind CSS v4

## Starter template

```bash
cp -r starters/default my-new-project
cd my-new-project
npm install
npm run dev
```

The starter includes the app shell (sidebar + topbar), base UI components, and all design tokens pre-configured with the soft-teal palette.

## Development

- Do not modify files in `skills/` without updating `SKILL.md` and `registry.json`
- Token JSON files in `skills/soft-ui/tokens/` are the source of truth for all design values
- Component `.tsx` files in `skills/soft-ui/components/` must be self-contained and copy-paste ready
- The starter template is self-contained — copy it entirely to start a new project
