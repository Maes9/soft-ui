# Dark Mode

Class-based dark mode using CSS custom properties for the soft design system. Toggle via `class="dark"` on `<html>`.

## Implementation

### 1. Tailwind v4 theme + CSS custom properties in globals.css

```css
@import "tailwindcss";

/* Register tokens with Tailwind v4 via @theme */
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
}

:root {
  /* Light mode — soft-teal palette, warm neutrals with muted teal accent */
  --bg-primary: #ffffff;
  --bg-secondary: #faf9f7;
  --bg-tertiary: #f3f1ee;
  --bg-elevated: #ffffff;
  --bg-hover: #f3f1ee;
  --bg-active: #eae7e3;
  --fg-primary: #1a1a1a;
  --fg-secondary: #525252;
  --fg-muted: #a3a3a3;
  --fg-on-accent: #ffffff;
  --accent: #0d9488;
  --accent-hover: #0f766e;
  --accent-subtle: #f0fdfa;
  --border: #e7e5e4;
  --border-strong: #d6d3d1;
  --ring: #5eead4;

  /* Status colors — shared across modes */
  --status-success: #16a34a;
  --status-success-bg: #f0fdf4;
  --status-warning: #ca8a04;
  --status-warning-bg: #fefce8;
  --status-error: #dc2626;
  --status-error-bg: #fef2f2;
  --status-info: #2563eb;
  --status-info-bg: #eff6ff;
}

.dark {
  /* Dark mode — soft-teal palette, warm dark neutrals with lighter teal accent */
  --bg-primary: #171717;
  --bg-secondary: #1c1c1c;
  --bg-tertiary: #262626;
  --bg-elevated: #292929;
  --bg-hover: #292929;
  --bg-active: #333333;
  --fg-primary: #f5f5f4;
  --fg-secondary: #a8a29e;
  --fg-muted: #78716c;
  --fg-on-accent: #ffffff;
  --accent: #2dd4bf;
  --accent-hover: #5eead4;
  --accent-subtle: #042f2e;
  --border: #2e2e2e;
  --border-strong: #404040;
  --ring: #0d9488;

  /* Status colors — dark mode backgrounds */
  --status-success-bg: #052e16;
  --status-warning-bg: #422006;
  --status-error-bg: #450a0a;
  --status-info-bg: #172554;
}
```

### 2. Toggle component

```tsx
"use client";

import { useEffect, useState } from "react";
import { Moon, Sun } from "lucide-react";
import { Button } from "@/components/ui/button";

export function ThemeToggle() {
  const [dark, setDark] = useState(false);

  useEffect(() => {
    const isDark = document.documentElement.classList.contains("dark");
    setDark(isDark);
  }, []);

  function toggle() {
    const next = !dark;
    setDark(next);
    document.documentElement.classList.toggle("dark", next);
    localStorage.setItem("theme", next ? "dark" : "light");
  }

  return (
    <Button variant="ghost" size="icon" onClick={toggle}>
      {dark ? <Sun className="h-4 w-4" /> : <Moon className="h-4 w-4" />}
    </Button>
  );
}
```

### 3. Prevent flash on load

```tsx
// In <head> of layout.tsx or via a script tag
<script dangerouslySetInnerHTML={{
  __html: `
    (function() {
      var theme = localStorage.getItem('theme');
      if (theme === 'dark' || (!theme && window.matchMedia('(prefers-color-scheme: dark)').matches)) {
        document.documentElement.classList.add('dark');
      }
    })();
  `,
}} />
```

## Dark mode design rules

1. **Never invert colors.** Dark mode is NOT light mode with inverted colors. Use the dedicated dark palette tokens.
2. **Reduce shadow intensity.** In dark mode, shadows are near-invisible. Use border and subtle background shifts for elevation.
3. **Accent colors lighten slightly.** The accent should be slightly brighter in dark mode for readability.
4. **Status colors stay the same.** Success green, error red, etc. remain the same hue. Only their background tints change.
5. **Images and charts.** Consider reducing brightness/opacity of images. Chart colors stay the same.
6. **Borders become more important.** In dark mode, borders are the primary visual separator. Make sure they're visible but subtle.

## Do / Don't

- **Do** use CSS custom properties for ALL colors — never hardcode hex in components
- **Do** test both modes during development
- **Do** respect `prefers-color-scheme` as default
- **Don't** use `dark:` Tailwind prefix directly — use CSS variables instead (they auto-switch)
- **Don't** use pure white (#ffffff) text on dark backgrounds — use the fg-primary token
- **Don't** forget scrollbar styling in dark mode
