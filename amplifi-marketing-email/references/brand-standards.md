# Amplifi brand standards

Visual identity standards for Amplifi. Governs how Amplifi looks: colors, and eventually typography, logo usage, spacing, and layout patterns.

Distinct from `house-style-rules.md`, which governs how Amplifi writes (words, tone, punctuation).

## Color palette

Magenta is the singular hero accent. One accent, used purposefully. High contrast (white on dark, dark on white), magenta for emphasis only.

### Brand

| Token            | Hex       | Role |
|------------------|-----------|------|
| `magenta`        | `#F005A2` | Primary accent. CTAs, key callouts, brand emphasis, error/critical. |
| `magenta-hover`  | `#C7048A` | Interactive hover/pressed state for magenta. |
| `magenta-soft`   | `#FDE5F1` | Pale magenta wash. Soft emphasis backgrounds. |
| `ink`            | `#10131E` | Dark surface default. Body text on light surfaces. |
| `black`          | `#000000` | Document/slide headers. |
| `white`          | `#FFFFFF` | Light surface default. Text/icons on dark backgrounds. |

### Neutrals (slate ramp)

| Token       | Hex       | Role |
|-------------|-----------|------|
| `slate-900` | `#10131E` | Primary text on light backgrounds (same as ink). |
| `slate-800` | `#2A2D3A` | Deep slate. Card surfaces in dark mode, heavy emphasis. |
| `slate-600` | `#4A4D5C` | Mid slate. Secondary text on light backgrounds. |
| `slate-400` | `#8B8E9A` | Light slate. Tertiary text, placeholders, disabled. |
| `slate-100` | `#E5E7EB` | Pale slate. Borders, dividers, hover surfaces. |
| `slate-50`  | `#F5F6F8` | Near-white. Subtle background surfaces. |

### Semantic (muted on purpose so magenta still wins the eye)

| Token          | Hex       | Role |
|----------------|-----------|------|
| `success`      | `#10A877` | Success indicators/icons. |
| `success-soft` | `#E0F4ED` | Success fill background. |
| `info`         | `#0EA5C4` | Info indicators/icons. |
| `info-soft`    | `#DDF2F7` | Info fill background. |
| `warning`      | `#D4A017` | Warning indicators/icons. |
| `warning-soft` | `#FAF1D9` | Warning fill background. |
| `error`        | `#F005A2` | Shares weight with brand magenta. |
| `error-soft`   | `#FDE5F1` | Error fill background. |

### Secondary accent (use sparingly)

| Token         | Hex       | Role |
|---------------|-----------|------|
| `violet`      | `#4C2BB8` | Secondary accent / second data series. |
| `violet-soft` | `#ECE7F8` | Violet fill background. |

### Data / charts (separate register so magenta stays singular)

| Token           | Hex       | Role |
|-----------------|-----------|------|
| `data-positive` | `#10A877` | Positive values. |
| `data-negative` | `#C0344A` | Disciplined red for negatives (not magenta). |
| `data-muted`    | `#8B8E9A` | Secondary series, baselines, de-emphasized data. |

## Color usage principles

- **Magenta is the singular hero.** One accent across the whole visual system. Reaching for it pulls the eye; using it everywhere makes it invisible.
- **High contrast first.** White on dark, dark on white. Color is decoration on top of a contrast foundation, not a substitute for it.
- **Semantic colors are muted by design.** Success, info, warning all sit below magenta in visual weight. This is intentional so magenta still wins.
- **Error shares with magenta.** Same hex (`#F005A2`). They occupy the same emotional register: stop, attend.
- **Charts use a separate register.** Magenta doesn't enter chart palettes (other than rare exceptions where the data is critical). Charts use neutrals, success/data-positive, and disciplined red for negatives.

## Future sections

Other brand standards get added here as the framework needs them:
- Typography (font families, scale, weight, line height)
- Logo usage (white/black variants, clear space, minimum sizes)
- Spacing system (grid, margins, gutters)
- Layout patterns (slide compositions, document layouts)
- Iconography (style, weight, sourcing)
- Imagery (photography, illustration, abstract)

Don't draft these preemptively. Add them when an actual offering or deliverable surfaces the gap.
