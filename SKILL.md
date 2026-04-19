---
name: nerv-os-terminal
description: Build web interfaces, terminal UIs, dashboards, and components in the NERV-OS warm retrofuturistic aesthetic — inspired by Neon Genesis Evangelion's NERV operations consoles, the magi-theme, and cyberpunk terminal culture. Use this skill whenever the user asks for an Evangelion-inspired UI, a retro-futuristic terminal, a warm cyberpunk dashboard, a CRT terminal aesthetic, a NERV/MAGI-themed interface, or anything described as "warm neon", "retrofuturistic terminal", "Eva-style", or "anime cockpit HUD". Also trigger when the user references evangelion.nvim, magi-theme, nerv-ui, or asks for a design that feels like "a CRT at 2AM". This skill covers design tokens, typography, syntax highlighting, component patterns, CRT effects, emergency mode, and composition rules.
---

# NERV-OS Terminal Design System

A warm retrofuturistic design system inspired by the NERV operations consoles from Neon Genesis Evangelion. This is NOT cold cyberpunk — it runs warm. Amber phosphors, not blue LEDs. Worn CRT surfaces, not sterile chrome.

## Design Philosophy

Three pillars guide every decision:

**Density** — The Eva UI works because it's dense. Information overlaps, cascades, and competes for attention. The rhythm and texture of data matters more than any single readout. Pack it in. Don't leave empty space where data could live.

**Friction** — Good terminal UI creates narrative tension. Don't simplify everything — amplify what matters. Let warnings feel urgent, let data feel alive, let the system breathe. Use animations sparingly but purposefully (blinking cursors, breathing status dots, flashing emergency labels).

**Warmth** — Every dark background has a subtle purple undertone. Every accent skews warm. The glow of a CRT at 2AM, not a sterile lab display. The palette is amber/orange primary with cyan as the cool counterpoint — never cold blue as primary.

> "The interfaces aren't meant to be read; they're meant to be believed.
> The viewer doesn't need to know what the 'Magi System' or 'A.T. Field' actually means —
> the rhythm and density of the data feels right."

## Fonts

Load these from Google Fonts:

```
Saira Extra Condensed:wght@400;500;600;700;800
JetBrains Mono:ital,wght@0,300;0,400;0,500;0,600;0,700;1,400
Noto Serif Display:wght@600;700;800;900
Shippori Mincho B1:wght@500;700;800
```

| Token        | Family                  | Role                                                    |
|-------------|-------------------------|---------------------------------------------------------|
| `--display` | Saira Extra Condensed   | Headings, HUD stats, labels. ALWAYS uppercase. ALWAYS letter-spaced (2-4px). Military instrumentation feel — tall, compressed, authoritative. |
| `--mono`    | JetBrains Mono          | Terminal text, code, data readouts. The workhorse. Use weight 400 on dark backgrounds — bold renders too heavy on dark. |
| `--serif`   | Noto Serif Display      | Rare dramatic moments only. Title cards, splash screens. Use sparingly — once per page maximum. |
| `--jp`      | Shippori Mincho B1      | Functional Japanese labels, section markers, emergency callouts. Traditional mincho style grounds the retrofuturism. Not decorative — purposeful. |

### Type Scale

| Level      | Family   | Size  | Weight | Letter-spacing | Notes                           |
|-----------|----------|-------|--------|----------------|---------------------------------|
| Display XL | display  | 42px  | 800    | 2px            | Page titles                     |
| Display LG | display  | 28px  | 700    | 1.5px          | Section headers                 |
| Display MD | display  | 18px  | 600    | 2px            | Subsection headers              |
| Label      | display  | 10px  | 700    | 3px            | Small caps labels, card headers |
| Mono LG    | mono     | 14px  | 400    | 0              | Primary code/terminal           |
| Mono MD    | mono     | 12px  | 400    | 0              | Secondary terminal, body text   |
| Mono SM    | mono     | 10px  | 400    | 0              | Metadata, timestamps            |

**Critical rules:**
- ALL display text is uppercase with letter-spacing. No exceptions.
- Mono body text uses weight 400, never 700 — light text on dark looks heavier.
- Use `font-variant-numeric: tabular-nums` on all data/stat readouts so numbers align.
- Japanese text uses `--jp` font at 11-14px, weight 500-700, for labels only.

## Color System

Read `references/tokens.css` for the full CSS custom properties. Here is the semantic mapping:

### Backgrounds (warm purple-black)
A 7-step scale from void (#05040A) to highlight (#3E3648). Every step has a subtle purple undertone — never pure neutral black. This is critical to the warm feel.

### Color Ramps

| Ramp         | Token prefix | Primary use                         | Key stop    |
|-------------|-------------|-------------------------------------|-------------|
| Warm Amber  | `--a`       | Commands, cursor, prompt, active UI | `--a400` #F59B2D |
| Signal Orange| `--o`      | Keywords, urgency, hot accent       | `--o400` #F06800 (from magi-theme) |
| NERV Cyan   | `--c`       | Data readouts, paths, types         | `--c400` #0CC0B8 |
| Eva Purple  | `--p`       | Unit-01, properties, builtins       | `--p400` #9570C7 |
| Terminal Green| `--g`      | Success, nominal, online            | `--g300` #50FF10 |
| MAGI Yellow | `--y`       | Constants, data highlights          | `--y300` #F4B000 |
| Alert Red   | `--r`       | Critical errors, breaches           | `--r400` #C80010 |
| Warm Neutral| `--n`       | Text, borders, muted elements       | `--n400` #887468 |

Each ramp has stops from 50 (lightest) to 900 (darkest). On dark backgrounds, use 200-400 for text, 700-900 for subtle fills and borders.

### Semantic Tokens

```css
--text:    #E0D8CC;       /* primary text — warm off-white, never pure white */
--text-2:  var(--n400);   /* secondary text */
--text-3:  var(--n600);   /* muted/disabled text */
--accent:  var(--a400);   /* primary accent */
--data:    var(--c400);   /* data/info accent */
--border:  rgba(255,255,255,0.05);  /* subtle borders */
--border-2: rgba(255,255,255,0.09); /* stronger borders */
```

**Never use pure white (#FFFFFF) for text.** Always use the warm off-white `--text` (#E0D8CC).
**Never use pure black (#000000) for backgrounds.** Always use the purple-tinted `--void` (#05040A).

## Syntax Highlighting

| Token     | Color           | Mapped to        |
|----------|----------------|------------------|
| keyword  | `--o400` orange | import, const, async, return, if, for |
| function | `--a300` amber  | function names, method calls |
| type     | `--c400` cyan   | type names, interfaces, classes |
| string   | `--g300` green  | string literals |
| number   | `--y300` yellow | numeric literals |
| property | `--p300` purple | object properties, attributes |
| constant | `--c300` cyan-light | UPPER_CASE constants |
| builtin  | `--p400` purple | built-in types (number, string, boolean) |
| comment  | `--n600` muted  | comments, always italic |
| operator | `--text-2`      | =, =>, +, -, punctuation |
| bracket  | `--n500`        | (), {}, [] |

## CRT Effects

Apply these as fixed overlays on the `<body>`:

**Scanlines** — Repeating 2px transparent / 2px rgba(0,0,0,0.035) horizontal lines. Subtle, not aggressive.

**Vignette** — Radial gradient from transparent at center (55%) to rgba(5,4,10,0.45) at edges. Creates warm-center-cold-edge monitor falloff.

```css
.crt-scanlines {
  position: fixed; inset: 0; z-index: 9999; pointer-events: none;
  background: repeating-linear-gradient(0deg,
    transparent, transparent 2px,
    rgba(0,0,0,0.035) 2px, rgba(0,0,0,0.035) 4px);
}
.crt-vignette {
  position: fixed; inset: 0; z-index: 9998; pointer-events: none;
  background: radial-gradient(ellipse at 50% 50%,
    transparent 55%, rgba(5,4,10,0.45) 100%);
}
```

## Component Patterns

### Terminal Window
- Dark background (`--deep`), 1px border (`--border-2`), rounded corners (10px)
- Title bar: surface background, dots (red/amber/green), title in muted label text, tabs on the right
- Body: 18px padding, 12px mono font, 1.75 line-height
- Prompt format: `user@host path (branch) ❯ command`
  - user → amber, host → purple, path → cyan, branch → green, chevron → orange bold

### Prompt Colors
```
rei@nerv ~/projects/magi (main) ❯ command
^^^       ^^^^^^^^^^^^^^^^^^^  ^^^^   ^
amber     purple  cyan         green  orange
```

### Buttons
- Small (6px 14px), 4px radius, mono font 10px, 1px border
- Primary: amber-700 bg, amber-100 text, amber-600 border
- Secondary: cyan-800 bg, cyan-200 text, cyan-700 border
- Ghost: transparent bg, text-2 color, border-2 border
- Danger: red-800 bg, red-200 text, red-700 border
- Hover: lighten one stop + add faint glow shadow

### Status Indicators
- 6px dot with matching box-shadow glow (0 0 6px at 40% opacity)
- ok = green-300, warn = yellow-300, error = red-400, info = cyan-400
- Label in text-2, value right-aligned in matching color, tabular-nums

### Alerts
- Left border 3px, 5px radius, 7px 14px padding, 10.5px font
- info: cyan-400 border, cyan-200 text, rgba(12,192,184,0.04) bg
- success: green-300 border, green-200 text, rgba(80,255,16,0.03) bg
- warning: yellow-300 border, yellow-200 text, rgba(244,176,0,0.04) bg
- error: red-400 border, red-200 text, rgba(200,0,16,0.04) bg
- Icon (i, +, !, ×) in bold 12px, 14px width, flex-shrink 0

### HUD Panel
- Surface background, border, 8px radius
- Header bar: raised bg, display font 10px label (letter-spaced 2.5px uppercase), right-aligned "● Live" in green with breathing animation
- Grid of stats: display font 32px/800 for values, 9px/700 labels
- Colors per stat: amber for uptime, cyan for counts, purple for nodes, red for alerts

### Progress Bars
- 3px height, hover-color bg, rounded
- Fill with matching glow box-shadow (0 0 6px at 25% opacity)
- Meta row: 9px flex between label (text-2) and value (text, tabular-nums)

### Badges
- Pill shape (99px radius), 1px 8px padding, 8px font, weight 700
- Uppercase, letter-spaced 0.5px
- Each color: 900 bg, 200 text, 800 border (from same ramp)

### Inputs
- Deep background, 1px subtle border, 4px radius, mono 11px
- Focus: cyan-700 border + 2px rgba(12,192,184,0.08) ring
- Labels: 8px uppercase, 2px letter-spacing, text-3 color

### Cards
- Surface bg, 1px border, 8px radius, 18px padding
- Card label: display font 10px, weight 700, 2.5px letter-spacing, uppercase, text-3

## Emergency Mode

When displaying critical/emergency states:

- 2px red-700 border instead of subtle border
- Diagonal hazard stripes: repeating-linear-gradient(-45deg, transparent 18px, rgba(200,0,16,0.025) 18px-36px)
- Header bar: red-900 bg, display font 12px/800, letter-spacing 3px, text in red-200 with FLASHING animation (2s ease-in-out infinite, 1.0 → 0.4 opacity)
- Japanese emergency label on right: Shippori Mincho, red-400
- Body: 11px, red-200 text, red-400 for inline code/emphasis

Classic emergency labels:
- `第壱種戦闘配置` — "Battle stations, Level 1"
- `緊急` — "Emergency"
- `警告` — "Warning"

## Composition Rules

1. **Use 1px borders, never 2px** (except emergency mode). Keep borders at rgba(255,255,255,0.05-0.09).
2. **Use 1px gap grids** with background color showing through as dividers (not borders on individual cells).
3. **Glows are warm and faint**: 0 0 30px at 8% opacity maximum. Never flashy neon.
4. **Animations**: only cursor blink (1.1s step-end), status breathing (3s ease-in-out), and emergency flash (2s). Nothing else moves.
5. **Data density**: prefer compact layouts. 6-8px gaps, 14-18px padding. If it looks spacious, add more information.
6. **Japanese labels**: use as section markers (jp-label on section headers), emergency callouts, and footer signatures. Always functional, never decorative weeb bait.
7. **Footer**: centered, display font 10px label, Japanese proverb underneath in jp font.
8. **Section headers**: number (orange) + display title (uppercase) + jp label (right-aligned, muted). 1px border-bottom.
9. **Divider lines**: gradient from transparent → cyan-900 → amber-700 → amber-500 → amber-700 → cyan-900 → transparent. 1px height, 50% opacity.

## Reference

For the complete CSS custom properties (all color stops, glow definitions, and variable declarations), read `references/tokens.css`.

For a full rendered HTML example showing all components in context, read `references/example.html`.
