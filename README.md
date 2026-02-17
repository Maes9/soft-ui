# soft-ui

Warm minimal design system skill for [Claude Code](https://claude.ai/claude-code). Generates approachable, conversational dashboard interfaces — the kind you see in ChatGPT, Notion, and Craft.

Copy the skill into your project. Every component Claude builds follows the same warm, rounded, borderless aesthetic. The library self-expands as your project grows — no component gaps, no drift.

## What you get

| Layer | Purpose | Size |
|-------|---------|------|
| **SKILL.md** | Rulebook — design philosophy, rules, component specs, self-expansion protocol | ~680 lines |
| **registry.json** | Dictionary — what exists and where to find it | 27 components, 6 layouts |
| **`.tsx` files** | Implementation reference — pinned code the AI reads when building | 33 files |

Plus: 6 design token files, 5 cross-cutting pattern guides, 4 palette options.

## Quick start

### 1. Install the skill

```bash
# Clone the repo
git clone https://github.com/Maes9/soft-ui.git

# Copy the skill to your project
cp -r soft-ui/skills/soft-ui your-project/.claude/skills/soft-ui
```

### 2. Start a new project (optional)

```bash
cp -r soft-ui/starters/default my-new-project
cd my-new-project
npm install
npm run dev
```

### 3. Build with Claude

Open Claude Code in your project and start building. Claude reads the skill automatically and produces consistent warm-minimal UIs.

## Design philosophy

1. **Soft edges over sharp corners.** Generous border-radius (8-16px). Everything feels rounded and approachable.
2. **Color over borders.** Separate elements through subtle background shifts and spacing, not lines.
3. **Flat over elevated.** Minimal shadows. Elements sit at the same visual plane.
4. **Muted over saturated.** Natural, desaturated accent colors. The palette calms rather than commands.
5. **Warmth over precision.** Typography is rounder, weight is lighter, spacing is generous.
6. **Ghost over filled.** Buttons and interactive elements are understated by default.

## Palettes

| Palette | Accent | Personality | Use case |
|---------|--------|-------------|----------|
| **soft-teal** (default) | `#5BA89D` | Calm, trustworthy | AI tools, conversational products |
| **soft-sage** | `#7D9B76` | Organic, grounded | Wellness, HR, sustainability |
| **soft-lavender** | `#9B8EC4` | Creative, gentle | Creative tools, design platforms |
| **soft-clay** | `#C4856B` | Earthy, approachable | Community platforms, education |

Switch palettes by updating the CSS variables in `globals.css`.

## Architecture

```
skills/soft-ui/
├── SKILL.md              ← Rulebook: philosophy, rules, specs, self-expansion
├── registry.json         ← Dictionary: 27 components + 6 layouts + 5 patterns
├── components/           ← 27 .tsx source files
├── layouts/              ← 6 .tsx layout references
├── tokens/               ← 6 JSON design token files
├── patterns/             ← 5 cross-cutting guides
└── palettes/             ← 4 palette selection guides
```

## How it works

**Three-layer architecture:**

1. **SKILL.md** is the rulebook. It contains design philosophy, component behavioral specs, and self-expansion instructions. Claude reads this first to understand the aesthetic.

2. **registry.json** is the dictionary. It maps component names to file paths. When Claude needs a component, it checks the registry before building anything.

3. **.tsx files** are implementation references. They contain pinned, production-ready code that Claude pattern-matches against. This prevents cross-session drift.

**Self-expanding:** When your project needs a component that doesn't exist yet, Claude creates it following the SKILL.md rules, writes it to your project's `src/components/ui/`, and registers it in a local catalog. Future sessions find and reuse it automatically.

## Components (27)

**Core:** Button, Input, Select, StatusBadge, Toggle, Tabs, Avatar

**Data:** DataTable, StatCard, FilterBar, ProgressBar, Charts (Area, Bar, Donut)

**Navigation:** SidebarNav, TopBar, Breadcrumbs, DropdownMenu

**Feedback:** ModalDialog, ToastNotification, Tooltip, CommandPalette, EmptyState, LoadingState

**Layout:** PageHeader, FormLayouts, ThemeToggle

## Tech stack

- Next.js 15 (App Router)
- React 19
- Tailwind CSS v4 (`@theme` design tokens)
- TypeScript (strict)
- Radix UI primitives (Select, Dialog, Popover, Tooltip, Switch)
- Recharts (charts)
- Lucide React (icons)
- class-variance-authority (component variants)
- Nunito (primary font) + Fira Code (mono font)

## Related

- [clarity-ui](https://github.com/Maes9/clarity-ui) — B2B SaaS design system skill (Stripe/Linear aesthetic)

## License

MIT
