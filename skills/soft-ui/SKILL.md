---
name: soft-ui
description: >
  Warm-minimal SaaS design system. Generates production-grade dashboard interfaces
  with a conversational, approachable aesthetic inspired by ChatGPT/OpenAI.
  Soft edges, minimal borders, muted colors.
  Stack: Next.js 15 + React 19 + Tailwind CSS v4.
---

# soft-ui — Warm-Minimal SaaS Design System

## How this skill works

This is a three-layer design system:

1. **This file (SKILL.md)** = Rulebook — design rules, style specs, behavioral specs
2. **`registry.json`** = Dictionary — what components exist and where to find them
3. **`.tsx` files** = Implementation reference — pinned code you read when building

### Component discovery

Before building any UI:

1. Read `registry.json` in this directory to find curated skill components
2. Read `src/components/ui/.soft-catalog.json` in the project (if it exists) to find project-specific components
3. Merge both lists — **never improvise if a matching component already exists**
4. Copy `.tsx` files from this skill into the project, or read them as reference when building

All file paths in `registry.json` are relative to this directory.

### When to activate

Apply this design system when building: dashboards, admin panels, SaaS interfaces, data-heavy pages, settings/CRUD, auth pages, or any B2B web application.

Do NOT apply when building: marketing/landing pages, mobile-native apps, e-commerce storefronts.

---

## Design philosophy

Non-negotiable rules. Follow these for every component, every page.

1. **Soft edges over sharp corners.** Generous border-radius (8-16px). Everything feels rounded and approachable.
2. **Color over borders.** Separate elements through subtle background shifts and spacing, not lines. Borders are a last resort.
3. **Flat over elevated.** Minimal shadows. Elements sit at the same visual plane. Depth comes from layered backgrounds, not drop shadows.
4. **Muted over saturated.** Natural, desaturated accent colors (teal, sage, warm purple). The palette calms rather than commands.
5. **Warmth over precision.** Typography is rounder, weight is lighter, spacing is generous. The interface feels like a conversation, not a control panel.
6. **Ghost over filled.** Buttons and interactive elements are understated — outline/ghost style by default. Only primary CTAs get filled treatment.

---

## Tech stack

```
next@^15.2.0  react@^19.0.0  react-dom@^19.0.0
tailwindcss@^4.0.0  @tailwindcss/postcss@^4.0.0
lucide-react  class-variance-authority  clsx  tailwind-merge
@radix-ui/react-select  @radix-ui/react-slot  @radix-ui/react-dialog
@radix-ui/react-popover  @radix-ui/react-tooltip  @radix-ui/react-switch
sonner (toasts)  recharts (charts, if needed)
```

Use **Tailwind v4** with CSS-based `@theme` configuration. No `tailwind.config.ts`.

---

## Color system

Use the `soft-teal` palette by default. All colors are CSS custom properties, enabling dark mode via `.dark` class.

### Palette selection
- **Default:** `soft-teal` — calm, trustworthy (AI tools, conversational products)
- User says "natural" or "organic": `soft-sage` — wellness, HR, sustainability
- User says "creative" or "premium": `soft-lavender` — design tools, creative platforms
- User says "earthy" or "community": `soft-clay` — education, community platforms

### soft-teal (default)

**Light mode:**
```
--bg-primary: #FAFAF8      --bg-secondary: #F4F3F0     --bg-tertiary: #EDECE8
--bg-elevated: #FFFFFF      --bg-hover: #EDECE8         --bg-active: #E5E4E0
--fg-primary: #1A1A18       --fg-secondary: #5C5C56     --fg-muted: #9C9C94
--fg-on-accent: #FFFFFF
--accent: #5BA89D           --accent-hover: #4C9389     --accent-subtle: #EFF8F6
--border-color: #E8E7E4     --border-strong: #D4D3CF    --ring: #8DC5BC
```

**Dark mode:**
```
--bg-primary: #171717       --bg-secondary: #1E1E1D     --bg-tertiary: #262625
--bg-elevated: #1E1E1D      --bg-hover: #262625         --bg-active: #2E2E2D
--fg-primary: #F0F0EE       --fg-secondary: #A0A09A     --fg-muted: #6E6E68
--fg-on-accent: #FFFFFF
--accent: #6DBCB1           --accent-hover: #84CCC2     --accent-subtle: #1A2B29
--border-color: #2A2A29     --border-strong: #3E3E3C    --ring: #5BA89D
```

### soft-sage

**Light:** bg-primary `#FAFAF8`, bg-secondary `#F4F3F0`, bg-tertiary `#EDECE8`, bg-elevated `#FFFFFF`, bg-hover `#EDECE8`, bg-active `#E5E4E0`, fg-primary `#1A1A18`, fg-secondary `#5C5C56`, fg-muted `#9C9C94`, fg-on-accent `#FFFFFF`, accent `#7D9B76`, accent-hover `#6B8865`, accent-subtle `#F2F6F0`, border `#E8E7E4`, border-strong `#D4D3CF`, ring `#A3BF9C`
**Dark:** bg-primary `#171717`, bg-secondary `#1E1E1D`, bg-tertiary `#262625`, bg-elevated `#1E1E1D`, bg-hover `#262625`, bg-active `#2E2E2D`, fg-primary `#F0F0EE`, fg-secondary `#A0A09A`, fg-muted `#6E6E68`, fg-on-accent `#FFFFFF`, accent `#92B38A`, accent-hover `#A8C5A1`, accent-subtle `#1F2B1D`, border `#2A2A29`, border-strong `#3E3E3C`, ring `#7D9B76`

### soft-lavender

**Light:** bg-primary `#FAFAF8`, bg-secondary `#F4F3F0`, bg-tertiary `#EDECE8`, bg-elevated `#FFFFFF`, bg-hover `#EDECE8`, bg-active `#E5E4E0`, fg-primary `#1A1A18`, fg-secondary `#5C5C56`, fg-muted `#9C9C94`, fg-on-accent `#FFFFFF`, accent `#9B8EC4`, accent-hover `#8A7BB5`, accent-subtle `#F4F2FA`, border `#E8E7E4`, border-strong `#D4D3CF`, ring `#B8AED6`
**Dark:** bg-primary `#171717`, bg-secondary `#1E1E1D`, bg-tertiary `#262625`, bg-elevated `#1E1E1D`, bg-hover `#262625`, bg-active `#2E2E2D`, fg-primary `#F0F0EE`, fg-secondary `#A0A09A`, fg-muted `#6E6E68`, fg-on-accent `#FFFFFF`, accent `#AFA2D4`, accent-hover `#C3B8E2`, accent-subtle `#231F32`, border `#2A2A29`, border-strong `#3E3E3C`, ring `#9B8EC4`

### soft-clay

**Light:** bg-primary `#FAFAF8`, bg-secondary `#F4F3F0`, bg-tertiary `#EDECE8`, bg-elevated `#FFFFFF`, bg-hover `#EDECE8`, bg-active `#E5E4E0`, fg-primary `#1A1A18`, fg-secondary `#5C5C56`, fg-muted `#9C9C94`, fg-on-accent `#FFFFFF`, accent `#C4856B`, accent-hover `#B3745B`, accent-subtle `#FAF2EE`, border `#E8E7E4`, border-strong `#D4D3CF`, ring `#D9A892`
**Dark:** bg-primary `#171717`, bg-secondary `#1E1E1D`, bg-tertiary `#262625`, bg-elevated `#1E1E1D`, bg-hover `#262625`, bg-active `#2E2E2D`, fg-primary `#F0F0EE`, fg-secondary `#A0A09A`, fg-muted `#6E6E68`, fg-on-accent `#FFFFFF`, accent `#D49A82`, accent-hover `#E0B09A`, accent-subtle `#2E211B`, border `#2A2A29`, border-strong `#3E3E3C`, ring `#C4856B`

### Status colors (same across all palettes)

```
--status-success: #22a55b    --status-success-bg: #f0fdf4  (dark: #052e16)
--status-warning: #ca8a04    --status-warning-bg: #fefce8  (dark: #422006)
--status-error: #e04545      --status-error-bg: #fef2f2    (dark: #450a0a)
--status-info: #3b82f6       --status-info-bg: #eff6ff     (dark: #172554)
```

### Chart colors (colorblind-safe, use in order)
`#2563eb` `#d97706` `#0d9488` `#dc2626` `#7c3aed` `#0284c7` `#b45309` `#059669`

---

## Token → Tailwind class mapping

Every color above becomes a Tailwind class via the `@theme` directive:

| CSS variable | Tailwind class | Use for |
|---|---|---|
| `--bg-primary` | `bg-bg-primary` | Page background |
| `--bg-secondary` | `bg-bg-secondary` | Sidebar, section backgrounds, cards |
| `--bg-tertiary` | `bg-bg-tertiary` | Nested sections, active states |
| `--bg-elevated` | `bg-bg-elevated` | Floating overlays, modals, popovers |
| `--bg-hover` | `hover:bg-bg-hover` | Hover states |
| `--bg-active` | `bg-bg-active` | Active/pressed states |
| `--fg-primary` | `text-fg-primary` | Body text, headings |
| `--fg-secondary` | `text-fg-secondary` | Secondary text, descriptions |
| `--fg-muted` | `text-fg-muted` | Placeholders, labels, icons |
| `--fg-on-accent` | `text-fg-on-accent` | Text on accent backgrounds |
| `--accent` | `bg-accent` / `text-accent` | CTA buttons, active nav, links |
| `--accent-hover` | `hover:bg-accent-hover` | CTA hover |
| `--accent-subtle` | `bg-accent-subtle` | Subtle accent backgrounds |
| `--border-color` | `border-border` | Subtle borders (use sparingly) |
| `--border-strong` | `border-border-strong` | Emphasized borders |
| `--ring` | `ring-ring` | Focus rings |
| `--status-*` | `text-status-success`, `bg-status-error-bg`, etc. | Status states |

---

## Typography

Font: **Nunito** (sans), **Fira Code** (mono). Three weights: 400 (regular), 500 (medium), 600 (semibold).

| Role | Size | Class | Weight |
|------|------|-------|--------|
| Page title | 1.875rem (30px) | `text-3xl` | `font-semibold tracking-tight` |
| Section title | 1.125rem (18px) | `text-lg` | `font-semibold` |
| Card title | 1rem (16px) | `text-base` | `font-medium` |
| Body text | 1rem (16px) | `text-base` | `font-normal` |
| Labels / nav | 0.875rem (14px) | `text-sm` | `font-medium` |
| Captions / badges | 0.8125rem (13px) | `text-xs` | `font-normal` or `font-medium` |
| KPI values | 1.5rem (24px) | `text-2xl` | `font-semibold font-mono` |
| Table headers | 0.8125rem (13px) | `text-xs uppercase tracking-wide` | `font-medium` |
| Table cells | 0.875rem (14px) | `text-sm` | `font-normal` |

Override Tailwind's defaults via `@theme`:
```
--text-xs: 0.8125rem     --text-xs--line-height: 1.25rem
--text-sm: 0.875rem      --text-sm--line-height: 1.375rem
--text-base: 1rem        --text-base--line-height: 1.625rem
--text-lg: 1.125rem      --text-lg--line-height: 1.875rem
--text-xl: 1.25rem       --text-xl--line-height: 2rem
--text-2xl: 1.5rem       --text-2xl--line-height: 2.25rem
--text-3xl: 1.875rem     --text-3xl--line-height: 2.5rem
```

### Customizing the type scale

The type scale and component dimensions form a coherent system. If you change the type scale, adjust these dimensions proportionally:

| If you change... | Also adjust... |
|-----------------|----------------|
| `--text-base` (body) | Button heights, input heights, card padding |
| `--text-sm` (labels/nav) | Nav item padding, table cell padding, dropdown item padding |
| `--text-xs` (captions) | Badge padding, table header padding |

**Scaling guideline:** Interactive element height ≈ 2.5× the line-height of its text. When bumping the type scale by one step (e.g., base 14px → 16px), bump element heights by one Tailwind step (h-9 → h-10) and padding by 0.5 (py-2.5 → py-3).

Font sizes change in `globals.css @theme` — no component code needed. Component heights/padding require updating the .tsx files.

---

## App shell

Every page (except auth) lives inside the app shell:

```
┌─────────────┬────────────────────────────────┐
│  Sidebar    │  Top bar (h-16, sticky)        │
│  (w-[272px])├────────────────────────────────┤
│             │  PageHeader                     │
│  - Logo     │  ┌────────────────────────────┐│
│  - Nav      │  │  Page content (px-6 pb-6)  ││
│  - Footer   │  │                            ││
│  - User     │  └────────────────────────────┘│
└─────────────┴────────────────────────────────┘
```

**Sidebar:** w-[272px], `bg-bg-secondary`, NO border-r (use bg color difference for separation). Collapsible to w-16 (64px, icons only). Contains: logo area (h-16), nav groups with `h-5 w-5` icons, footer links, user avatar with name/email. Nav items: `py-2.5 px-3`.

**Top bar:** h-16 (64px), `sticky top-0`, `bg-bg-primary`, NO border-b (use bg color difference or very subtle divider). Contains: breadcrumbs (left), search trigger with ⌘K badge, notification bell, user avatar (right). Include a mobile hamburger button (`md:hidden`). Icons: `h-5 w-5`.

**Page header:** Title (`text-3xl font-semibold tracking-tight`) on the left, action buttons on the right. Always present on every page.

**Dark mode toggle:** Sun/Moon icon button. Toggle `.dark` on `<html>`, persist to `localStorage`. Include flash-prevention script in `<head>`:
```js
(function(){var t=localStorage.getItem("theme");if(t==="dark"||(!t&&window.matchMedia("(prefers-color-scheme:dark)").matches)){document.documentElement.classList.add("dark")}})();
```

---

## Page layout patterns

### Dashboard / Overview
Structure: stat cards (4-col grid) → charts (2:1 ratio: area chart + bar/donut chart) → recent data table.
```
grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 gap-5     ← stat cards
grid grid-cols-1 lg:grid-cols-3 gap-5                     ← charts (first: lg:col-span-2)
```
Stat card: `rounded-xl bg-bg-secondary p-6`. Label (`text-sm text-fg-secondary`), value (`text-2xl font-semibold font-mono`), icon (`h-5 w-5 text-fg-muted`), trend indicator with colored arrow.

### Data management / Entity list
Structure: filter bar → data table → pagination.
Filter bar: search input + select dropdowns + active filter chips (pill: `rounded-full bg-accent-subtle text-accent`) + result count. On mobile: search only, filters in a sheet/accordion.
Data table: `rounded-xl bg-bg-secondary`, compact density (`py-2` cells, `text-sm` body, `text-xs uppercase` headers). Sortable columns, checkbox selection, row actions. Pagination in footer.

### List-detail / Master-detail
Two-panel: left list (`w-96`, `bg-bg-secondary` instead of border-r) + right detail panel. List has search, scrollable items, active highlight. On mobile: full-width list → navigate to detail.

### Settings
Side nav (`w-48`, sticky) + form content (`max-w-2xl`). Active nav state uses `bg-bg-tertiary rounded-lg`. Use `FormSection` pattern: title + description + fields + save footer. Include a danger zone (`rounded-xl` with subtle red tint, destructive action).

### Auth pages
No app shell. Centered card on `bg-bg-secondary`, max-w-md, `rounded-2xl`, minimal shadow, with logo above.

---

## Component specifications

### Button
Four variants reordered by priority: **ghost** (default, primary usage) — no border, no bg, `text-fg-primary hover:bg-bg-hover rounded-lg`; **default** (accent filled) — `bg-accent text-fg-on-accent hover:bg-accent-hover rounded-lg`; **outline** — `border border-border/50 bg-transparent rounded-lg hover:bg-bg-hover`; **destructive** — `bg-status-error text-white rounded-lg`. Three sizes: **default** (`h-10 px-5`), **sm** (`h-9 px-4`), **icon** (`h-10 w-10`). Always `rounded-lg`, `text-sm font-medium`, `transition-colors duration-100`, focus ring.

### Input
`h-10`. `rounded-lg bg-bg-secondary`. No visible border by default. Focus: `ring-2 ring-ring`. Error state: `border-status-error ring-status-error`. Include an `InputError` message component: `text-sm text-status-error mt-1.5`.

### Select
Use `@radix-ui/react-select`. Match input style — `bg-bg-secondary rounded-lg`, minimal border. Trigger shows placeholder or selected value. Content panel: `rounded-xl bg-bg-elevated shadow-sm`.

### Data table
Generic `<T>` — no `Record<string, unknown>` constraint. Columns define `key`, `label`, `sortable`, `align`, optional `accessorFn` and `render`. Supports: row selection (checkboxes), sorting (arrow icons), pagination (first/prev/next/last), row actions, empty state. Wrapper: `rounded-xl bg-bg-secondary`. Borderless rows, subtle `hover:bg-bg-hover/50`. Soft header bg. No grid lines. Horizontal scroll on mobile (`overflow-x-auto`). Pagination footer stacks vertically on mobile.

### Stat card
`rounded-xl bg-bg-secondary p-6`. No border. Label (`text-sm text-fg-secondary`), value (`text-2xl font-semibold font-mono`), icon (`h-5 w-5 text-fg-muted`), optional trend indicator (TrendingUp/Down icon + colored change text).

### Status badge
Pill shape `rounded-full`, NO border, soft bg tints. Variants: `success` (green), `warning` (yellow), `error` (red), `info` (blue), `neutral` (gray). `text-xs font-medium px-2.5 py-1`. Background uses the `-bg` variant of each status color.

### Filter bar
Search input (with Search icon) + select dropdowns + active filter chips (pill: `rounded-full bg-accent-subtle text-accent` with X button) + result count. Wraps on mobile — search goes full-width, dropdowns hidden below `sm:`.

### Modal / Dialog
Use `@radix-ui/react-dialog`. Three sizes: sm (max-w-md), default (max-w-lg), lg (max-w-2xl). `rounded-2xl`, no visible border, `shadow-md`. On mobile: bottom sheet (slides up from bottom, `rounded-t-2xl`). On desktop: centered with zoom-in animation. Always has close X button, header, description, footer with actions.

### Toast
Use `sonner`. Position: bottom-right. `rounded-xl`, no border, `shadow-sm`. Variants: success, error, info, promise.

### Command palette
Triggered by `⌘K` / `Ctrl+K`. `rounded-2xl`, `shadow-lg`, no hard border. Fixed overlay, centered panel (`max-w-lg`), search input at top, grouped results below. Keyboard navigation. On mobile: near full-width (`inset-x-3`).

### Breadcrumbs
Chevron-separated path. Last item is `font-medium text-fg-primary`, others are `text-fg-muted` with hover. On mobile: show current page only.

### Empty state
Centered: icon (muted), title, description, CTA button. `py-16 text-center`.

### Loading / Skeleton
`animate-pulse rounded-xl bg-bg-tertiary`. No border. Provide skeleton variants for: stat card, table rows, list items.

### Form layouts
**FormSection:** title + description + fields + action footer. **FormRow:** two-column on desktop (label left, input right: `grid-cols-3`), stacked on mobile. **DangerZone:** `rounded-xl` section with subtle red tint and destructive action.

### Tabs
Pill-style active tab: `bg-bg-tertiary rounded-lg font-medium text-fg-primary`. Inactive tab: `text-fg-muted hover:text-fg-secondary transition-colors duration-100`. No border-b on tab list. Tab padding: `px-4 py-2`. Content area: `pt-4`. On mobile: horizontally scrollable if many tabs (`overflow-x-auto`).

### Dropdown menu / Popover
Use `@radix-ui/react-popover`. Container: `rounded-xl border-border/30 bg-bg-elevated shadow-sm p-1 min-w-[8rem]`. Very subtle border. Items: `py-2 px-2 text-sm rounded-lg hover:bg-bg-hover cursor-pointer transition-colors duration-100`. Separator: `my-1 border-t border-border/30`. Group label: `px-2 py-2 text-xs font-medium text-fg-muted`. Animate in: `duration-200 fade-in slide-in-from-top-1`.

### Progress bar
Track: `h-2 w-full rounded-full bg-bg-tertiary`. Fill: `h-full rounded-full bg-accent transition-all duration-200`. Pill-shaped (fully rounded). Warning state (>80% full): fill uses `bg-status-warning`. Critical state (>95% full): fill uses `bg-status-error`. Label above: value on left (`text-sm font-medium`), percentage on right (`text-sm text-fg-muted`).

### Toggle / Switch
Use `@radix-ui/react-switch`. Slightly larger: track `h-6 w-11 rounded-full transition-colors duration-100`. Thumb: `h-5 w-5 rounded-full bg-white shadow-sm transition-transform duration-100`. Checked: track `bg-accent`. Unchecked: track `bg-border-strong`. Disabled: `opacity-50 cursor-not-allowed`.

### Tooltip
Use `@radix-ui/react-tooltip`. Container: `rounded-lg bg-fg-primary text-fg-on-accent text-xs px-3 py-1.5 shadow-sm`. No arrow. Show after 200ms delay. Animate in: `fade-in duration-200`. Position: top by default, flip if no space.

### Avatar
`rounded-full overflow-hidden`. Sizes: sm `h-6 w-6`, default `h-8 w-8`, lg `h-10 w-10`, xl `h-12 w-12`. Image: `object-cover w-full h-full`. Fallback (no image): `bg-accent-subtle text-accent font-medium` with initials. AvatarGroup: overlapping with `-space-x-2`, ring `ring-2 ring-bg-primary`.

### Theme toggle
Sun/Moon icon button (ghost variant). Reads initial state from `document.documentElement.classList.contains("dark")`. Toggles `.dark` class on `<html>`, persists to `localStorage`.

---

## Composition recipes

When building custom UI not covered by a named component, use these token-based Tailwind class patterns:

| Pattern | Classes |
|---------|---------|
| Base card | `rounded-xl bg-bg-secondary p-6` |
| Elevated card | `rounded-xl bg-bg-elevated shadow-sm p-6` |
| Interactive card | `rounded-xl bg-bg-secondary p-5 hover:bg-bg-hover cursor-pointer transition-colors duration-100` |
| Section bar | `bg-bg-secondary px-6 py-4` |
| Detail row | `flex items-center justify-between py-3.5` |
| Action footer | `flex justify-end gap-3 pt-5 mt-6` |
| Sticky sidebar | `sticky top-20 w-80 shrink-0` |
| Section heading | `text-xs font-medium uppercase tracking-wide text-fg-muted mb-3` |
| KPI grid | `grid grid-cols-1 sm:grid-cols-2 lg:grid-cols-4 gap-5` |
| Chart row | `grid grid-cols-1 lg:grid-cols-3 gap-5` (first child: `lg:col-span-2`) |
| Empty state | `flex flex-col items-center justify-center py-16 text-center` |
| Loading skeleton | `animate-pulse rounded-xl bg-bg-tertiary` (set h- and w-) |
| Error banner | `rounded-xl bg-status-error-bg p-4 text-sm text-status-error` |

---

## Cross-cutting rules

### Icon sizes
| Context | Size | Color |
|---------|------|-------|
| Buttons, nav items, topbar, table cells | `h-5 w-5` | `text-fg-muted` (or inherits) |
| Empty states, hero sections | `h-8 w-8` or `h-10 w-10` | `text-fg-muted` |

Always use `lucide-react` icons. Never mix icon libraries.

### Z-index scale
| Layer | Value | Use for |
|-------|-------|---------|
| Sticky headers | `z-10` | Table headers, section bars |
| Dropdown menus | `z-20` | Popovers, dropdown menus, tooltips |
| Sidebar drawer | `z-30` | Mobile sidebar overlay |
| Modal backdrop | `z-40` | Modal/dialog backdrop |
| Modal content | `z-50` | Modal/dialog panel |
| Toast / Command palette | `z-[100]` | Always-on-top elements |

### Section spacing
| Context | Gap |
|---------|-----|
| Between major page sections | `gap-8` |
| Within a section (cards, rows) | `gap-5` |
| Between form fields | `gap-4` |
| Between label and input | `gap-2` |

### Disabled state
All disabled elements: `opacity-50 cursor-not-allowed pointer-events-none`

### Loading button
Replace button text with spinner (`animate-spin h-4 w-4`). Maintain button width with `min-w-` to prevent layout shift. Keep button disabled during loading.

---

## Responsive

Three breakpoints. Mobile-first CSS.

| Breakpoint | Width | Tailwind | Sidebar | Page padding |
|---|---|---|---|---|
| Mobile | < 768px | (default) | Hidden, drawer overlay | `px-4` |
| Tablet | 768–1279px | `md:` | Collapsed (w-16, icons only) | `px-6` |
| Desktop | >= 1280px | `lg:` | Full (w-[272px]) | `px-6` |

**Grid adaptations:**
- KPI cards: 1 col → 2 cols (`sm:`) → 4 cols (`lg:`)
- Charts: stacked → side by side (`lg:`)
- List-detail: full-width list → side by side (`lg:`)
- Data table: horizontal scroll on mobile, hide low-priority columns
- Modals: bottom sheet on mobile, centered on desktop
- Filter bar: search-only on mobile, full bar on `sm:+`

**Touch targets:** minimum 44x44px on mobile. Buttons are h-10 across all breakpoints.

---

## Density

Automatic based on content type. Never ask the user.

| Mode | Padding | Font | Use for |
|------|---------|------|---------|
| Compact | `py-3 px-4` | `text-sm` | Tables, list views, dropdowns |
| Default | `py-3.5 px-5` | `text-base` | Cards, forms, modals, general content |
| Spacious | `py-5 px-7` | `text-base` | Settings, onboarding, auth, empty states |

On mobile (< 768px), never use compact density.

---

## Motion

| Duration | Class | Use for |
|---|---|---|
| 100ms | `duration-100` | Hover states, color transitions, active states |
| 200ms | `duration-200` | Expand/collapse, accordion, slide-in panels |
| 300ms | `duration-300` | Modal open/close, page transitions, drawer slide |

Default easing: `ease-out`.

**Rules:**
- Every `hover:` state must include `transition-colors duration-100`
- Expanding elements: `transition-all duration-200 ease-out`
- Modals and overlays: `duration-300` with fade + scale

---

## Dark mode

Strategy: `class` on `<html>` element. Light = no class, dark = `class="dark"`.

All colors must use CSS custom properties — never hardcode hex values in components. The `:root` block defines light values, `.dark` block defines dark values. Switching is automatic.

Include a ThemeToggle: Sun/Moon icon button that toggles `.dark` and persists to `localStorage`.

---

## Form validation

- **Input error:** `border-status-error` border + `ring-status-error` focus ring via `error` prop
- **Error message:** `text-sm text-status-error mt-1.5` below the input
- **Inline errors:** for field-level validation (required, format, length)
- **Toast errors:** for form submission failures (network, server, auth)
- **Banner errors:** for page-level issues (permission denied, not found)

---

## Self-expanding component library

This skill grows with the project. When you need a component that doesn't exist in the registry or catalog, create it following these rules. Future sessions will find it and reuse it instead of improvising.

### Decision: create new vs. compose existing

**Create a new component** when:
- The pattern will be reused across 2+ pages (e.g., Tabs, Avatar, DatePicker)
- No existing component covers this interaction pattern
- It represents a distinct UI primitive (not just a styled div)

**Compose from existing** when:
- The need is page-specific (e.g., a custom dashboard widget)
- Existing components + composition recipes can assemble it
- It is a one-off layout variation

When in doubt, compose first. Only create a new component if you find yourself wanting to copy-paste the same pattern across multiple files.

### How to create a new component

#### Step 1: Write the .tsx file

Place it in the project at `src/components/ui/{name}.tsx`. Follow these conventions exactly:

1. **Imports:** `import { cn } from "@/lib/utils"` for class merging. Icons from `lucide-react`. Radix primitives if needed.
2. **Interface:** Export a TypeScript interface named `{Component}Props`.
3. **Component:** Export as a named function. Use `forwardRef` if wrapping an HTML element.
4. **Styling:** Only design token classes (`bg-bg-secondary`, `text-fg-secondary`, `border-border`, etc.). Never hardcode hex colors or arbitrary spacing values.
5. **Variants:** Use `class-variance-authority` (cva) for multiple visual variants.
6. **Dark mode:** All colors from CSS variables. No `dark:` overrides needed.
7. **Responsive:** Mobile-friendly defaults. Use `sm:` for desktop adjustments where needed.
8. **Transitions:** Every hover state includes `transition-colors duration-100`.

#### Step 2: Update the project catalog

Append an entry to `src/components/ui/.soft-catalog.json`:

```json
{
  "name": "tabs",
  "description": "Pill-style tabbed content switcher with rounded active indicator",
  "tags": ["tabs", "navigation", "switch", "content", "panel"],
  "file": "tabs.tsx",
  "createdAt": "2026-02-17",
  "dependencies": []
}
```

If the file doesn't exist yet, create it with this structure:
```json
{
  "$schema": "soft-catalog/v1",
  "components": []
}
```

#### Step 3: Validate before saving

- [ ] Uses only design token Tailwind classes (no hardcoded colors, no arbitrary values)
- [ ] TypeScript interface is exported
- [ ] Component is exported as a named export (not default)
- [ ] Imports use `@/` path aliases
- [ ] Border radius follows the scale: 8px buttons/inputs (rounded-lg), 12px cards (rounded-xl), 16px large containers (rounded-2xl)
- [ ] Hover and focus states present on interactive elements
- [ ] `.soft-catalog.json` remains valid JSON after edit
- [ ] No duplicate `name` in the catalog

### Do NOT modify during a session

- This SKILL.md file
- `registry.json`
- `tokens/`, `patterns/`, `palettes/` directories
- Any file inside `.claude/skills/`

The skill directory is the upstream design system. Project-specific components live in `src/components/ui/`.

---

## Where to place files

```
src/
├── components/
│   ├── ui/           ← All component .tsx files (button, input, data-table, etc.)
│   ├── layout/       ← sidebar-nav.tsx, top-bar.tsx, page-header.tsx
│   └── [app-specific] ← Your custom components
├── lib/
│   └── utils.ts      ← cn() helper (required by all components)
└── styles/
    └── globals.css   ← @theme tokens + palette CSS variables
```

Components import from `@/components/ui/button`, `@/components/ui/select`, and `@/lib/utils`. Placing files elsewhere breaks these imports.

---

## globals.css setup

```css
@import "tailwindcss";

@theme {
  --font-sans: "Nunito", ui-sans-serif, system-ui, -apple-system, sans-serif;
  --font-mono: "Fira Code", ui-monospace, SFMono-Regular, Menlo, monospace;

  --color-bg-primary: var(--bg-primary);
  --color-bg-secondary: var(--bg-secondary);
  --color-bg-tertiary: var(--bg-tertiary);
  --color-bg-elevated: var(--bg-elevated);
  --color-bg-hover: var(--bg-hover);
  --color-bg-active: var(--bg-active);
  --color-fg-primary: var(--fg-primary);
  --color-fg-secondary: var(--fg-secondary);
  --color-fg-muted: var(--fg-muted);
  --color-fg-on-accent: var(--fg-on-accent);
  --color-accent: var(--accent);
  --color-accent-hover: var(--accent-hover);
  --color-accent-subtle: var(--accent-subtle);
  --color-border: var(--border-color);
  --color-border-strong: var(--border-strong);
  --color-ring: var(--ring);
  --color-status-success: var(--status-success);
  --color-status-success-bg: var(--status-success-bg);
  --color-status-warning: var(--status-warning);
  --color-status-warning-bg: var(--status-warning-bg);
  --color-status-error: var(--status-error);
  --color-status-error-bg: var(--status-error-bg);
  --color-status-info: var(--status-info);
  --color-status-info-bg: var(--status-info-bg);

  --radius-sm: 6px;
  --radius-md: 8px;
  --radius-lg: 12px;
  --radius-xl: 16px;
  --radius-2xl: 24px;

  --text-xs: 0.8125rem;    --text-xs--line-height: 1.25rem;
  --text-sm: 0.875rem;     --text-sm--line-height: 1.375rem;
  --text-base: 1rem;       --text-base--line-height: 1.625rem;
  --text-lg: 1.125rem;     --text-lg--line-height: 1.875rem;
  --text-xl: 1.25rem;      --text-xl--line-height: 2rem;
  --text-2xl: 1.5rem;      --text-2xl--line-height: 2.25rem;
  --text-3xl: 1.875rem;    --text-3xl--line-height: 2.5rem;
}

/* soft-teal palette — swap this block to change brand */
:root {
  --bg-primary: #FAFAF8;   --bg-secondary: #F4F3F0;   --bg-tertiary: #EDECE8;
  --bg-elevated: #FFFFFF;   --bg-hover: #EDECE8;       --bg-active: #E5E4E0;
  --fg-primary: #1A1A18;    --fg-secondary: #5C5C56;   --fg-muted: #9C9C94;
  --fg-on-accent: #FFFFFF;
  --accent: #5BA89D;        --accent-hover: #4C9389;   --accent-subtle: #EFF8F6;
  --border-color: #E8E7E4;  --border-strong: #D4D3CF;  --ring: #8DC5BC;
  --status-success: #22a55b; --status-success-bg: #f0fdf4;
  --status-warning: #ca8a04; --status-warning-bg: #fefce8;
  --status-error: #e04545;   --status-error-bg: #fef2f2;
  --status-info: #3b82f6;    --status-info-bg: #eff6ff;
}

.dark {
  --bg-primary: #171717;    --bg-secondary: #1E1E1D;   --bg-tertiary: #262625;
  --bg-elevated: #1E1E1D;   --bg-hover: #262625;       --bg-active: #2E2E2D;
  --fg-primary: #F0F0EE;    --fg-secondary: #A0A09A;   --fg-muted: #6E6E68;
  --fg-on-accent: #FFFFFF;
  --accent: #6DBCB1;        --accent-hover: #84CCC2;   --accent-subtle: #1A2B29;
  --border-color: #2A2A29;  --border-strong: #3E3E3C;  --ring: #5BA89D;
  --status-success: #22a55b; --status-success-bg: #052e16;
  --status-warning: #ca8a04; --status-warning-bg: #422006;
  --status-error: #e04545;   --status-error-bg: #450a0a;
  --status-info: #3b82f6;    --status-info-bg: #172554;
}
```

---

## Project scaffolding

Copy the starter template from the **repository root** at `starters/default/` (two levels above this skill directory). Or create these files manually:

1. `src/styles/globals.css` — use the globals.css setup above
2. `src/app/layout.tsx` — html with `suppressHydrationWarning`, Nunito font, dark mode flash script, `font-sans antialiased`
3. `src/app/(app)/layout.tsx` — flex wrapper with Sidebar + content column
4. Each page: TopBar + main with PageHeader + content in `px-6 pb-6`

### Dependencies
```json
{
  "dependencies": {
    "next": "^15.2.0", "react": "^19.0.0", "react-dom": "^19.0.0",
    "lucide-react": "^0.474.0", "class-variance-authority": "^0.7.0",
    "clsx": "^2.1.0", "tailwind-merge": "^3.0.0",
    "@radix-ui/react-select": "^2.1.0", "@radix-ui/react-slot": "^1.1.0",
    "@radix-ui/react-dialog": "^1.1.0", "@radix-ui/react-popover": "^1.1.0",
    "@radix-ui/react-tooltip": "^1.1.0", "@radix-ui/react-switch": "^1.1.0",
    "sonner": "^2.0.0"
  },
  "devDependencies": {
    "typescript": "^5.7.0", "@types/react": "^19.0.0", "@types/react-dom": "^19.0.0",
    "tailwindcss": "^4.0.0", "@tailwindcss/postcss": "^4.0.0"
  }
}
```

**Optional:** Add `"recharts": "^2.15.0"` if using chart components.

---

## Quality checklist

Before delivering any UI, verify:

- [ ] All colors use CSS custom properties (token classes), never hardcoded hex
- [ ] App shell present (sidebar + topbar) unless auth page
- [ ] Typography uses the type scale — no arbitrary font sizes
- [ ] Spacing uses Tailwind scale — no arbitrary padding/margin values
- [ ] Border radius: 8px buttons/inputs (rounded-lg), 12px cards (rounded-xl), 16px large containers (rounded-2xl)
- [ ] Borders are minimal — prefer bg-color separation over borders
- [ ] Every interactive element has hover and focus states with smooth transitions (duration-100)
- [ ] Focus rings use `ring-ring`
- [ ] Dark mode works — toggle it, verify nothing breaks
- [ ] Responsive at 320px (mobile), 768px (tablet), 1280px (desktop)
- [ ] Status colors: green=success, yellow=warning, red=error, blue=info
- [ ] No gradients, patterns, or decorative images in app chrome
- [ ] Tables: compact density. Forms: default. Settings: spacious.
- [ ] Every page has a PageHeader with title and action buttons
- [ ] Sidebar uses bg-color separation (not border), collapses on tablet, drawer on mobile
- [ ] Icons: h-5 w-5 in buttons/nav/headers, h-8+ in empty states
- [ ] Z-index: dropdowns z-20, modals z-40/z-50, toasts z-[100]
- [ ] Shadows are near-zero — only on floating overlays (modals, dropdowns)
