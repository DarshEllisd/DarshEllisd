# Design System — Darsh Verma (Minimal Editorial)

Extracted statically from `portfolio website/style.css` (`darshverma.xyz`), with a paired GitHub Dark adaptation so the GitHub profile README and future personal site share one cohesive visual identity.

## 1. Aesthetic & Principles

- **Tone:** Minimal, calm, technical-editorial. No noisy badge walls, gradients clutter, or flashing GIFs.
- **Hierarchy:** Typography, whitespace, and subtle hairline dividers carry the structure. Color is reserved almost exclusively for one restrained indigo accent.
- **Dual-mode parity:** Every visual asset shipped to GitHub provides both light and dark variants via `<picture>` and `prefers-color-scheme`.

## 2. Color Tokens

### Light Mode (Source: `darshverma.xyz`)

| Role | Token | Value | Usage |
| :--- | :--- | :--- | :--- |
| Canvas background | `--color-bg` | `#fafafa` | Page & light SVG background |
| Surface | `--color-surface` | `#ffffff` | Cards, elevated containers |
| Text primary | `--color-text` | `#1a1a2e` | Display titles, headings, primary copy |
| Text muted | `--color-text-muted` | `#64748b` | Body copy, subtitles, descriptions |
| Text subtle | `--color-text-subtle` | `#94a3b8` | Meta labels, timestamps, footer |
| Accent primary | `--color-accent` | `#6366f1` | Eyebrow labels, anchor ticks, links, key highlights |
| Accent hover | `--color-accent-hover` | `#818cf8` | Interactive hover states |
| Accent soft | `--color-accent-soft` | `rgba(99, 102, 241, 0.08)` | Subtle pill or icon highlight fills |
| Border hairline | `--color-border` | `rgba(0, 0, 0, 0.06)` | Dividers, card borders |
| Border hover | `--color-border-hover` | `rgba(0, 0, 0, 0.12)` | Active border emphasis |

### Dark Mode (GitHub README Adaptation)

| Role | Token | Value | Usage |
| :--- | :--- | :--- | :--- |
| Canvas background | `--color-bg-dark` | `#0d1117` | Matches GitHub dark canvas seamlessly |
| Surface | `--color-surface-dark` | `#161b22` | Stat cards, subtle panels |
| Text primary | `--color-text-dark` | `#e6edf3` | Display titles, headings |
| Text muted | `--color-text-muted-dark` | `#8b949e` | Subtitles, body copy |
| Text subtle | `--color-text-subtle-dark` | `#6e7681` | Secondary metadata |
| Accent primary | `--color-accent-dark` | `#818cf8` | Accessible indigo on dark canvas |
| Border hairline | `--color-border-dark` | `rgba(240, 246, 252, 0.10)` | Hairline dividers and card frames |

## 3. Typography

- **Display / Body:** `Inter`, `-apple-system`, `BlinkMacSystemFont`, `'Segoe UI'`, sans-serif
- **Mono / Labels:** `'JetBrains Mono'`, `'Fira Code'`, ui-monospace, monospace
- **Scale & Tracking:**
  - Display name: `40px`–`56px`, weight `700`, line-height `1.05`, tracking `-0.03em`
  - Section title: `28px`–`40px`, weight `700`, line-height `1.2`
  - Eyebrow label: `11px`–`13px` monospace, weight `500`, uppercase, tracking `0.10em`, prefixed with a `20px × 2px` indigo rule (`.section-label::before`)
  - Body copy: `15px`–`16px`, weight `400`, line-height `1.7`

## 4. Spacing & Geometry

- **Rhythm:** 4px/8px grid (`4`, `8`, `16`, `24`, `32`, `48`, `64`, `96` px)
- **Container width:** `880px` (GitHub README desktop canvas) / `1100px` (portfolio web)
- **Border radius:** `6px` (`--radius-sm`), `10px` (`--radius-md`), `16px` (`--radius-lg`), `9999px` (pill)
- **Motion (web only):** `cubic-bezier(0.16, 1, 0.3, 1)` — `150ms` fast / `300ms` base / `500ms` slow

## 5. Key Components

- **Section Label:** Short horizontal indigo accent rule (`20px × 2px`, rounded) + uppercase monospace label.
- **Minimal Header Banner (GitHub SVG, `880 × 140`):** Eyebrow label + crisp display wordmark + one-line focus subtitle + full-width hairline divider with a left-aligned indigo accent tick.
- **Stats Strip (GitHub README):** Minimal flat/transparent theme-matched stat cards (no heavy gradients or glowing borders), hairline frame, `#6366f1` / `#818cf8` accent icons only.
- **Section Divider (`880 × 16`):** Hairline stroke with a `24px` indigo anchor mark on the left.
