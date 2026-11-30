# AskUI Corporate Identity

The reference implementation of this identity is **[askui.com](https://askui.com)**.
Where this document and the site disagree, the site is right and this
document is stale. Values below are read out of the site's shell, not
designed here.

---

## Brand Essentials

| Property | Value |
|----------|-------|
| Company Name | askui GmbH |
| Tagline | Enterprise Computer Use Agent Infrastructure |
| Website | [askui.com](https://askui.com) |
| GitHub | [github.com/askui](https://github.com/askui/vision-agent) |

---

## The three rules

Everything below is downstream of these. If a decision is not covered by
the tables, decide with these.

**1. One hue.** The green marks an action, and it marks a pass. Nothing
else on the surface carries colour. Because the accent and the verdict
share a hue, **a verdict never relies on colour alone** — PASSED, FAILED
and WARN are always written out next to the mark.

**2. Dark means evidence.** A dark panel says the content is a real run
artifact: a log, a report, a terminal. Dark is not a theme and not a
mood. If the content is not evidence, it is not dark.

**3. Show, don't explain.** A section is a visual with a one-line caption
and a link to the detail. Prose is the last resort, not the first.

---

## Color System

The ramp is neutral and keyed to the near-black used for evidence
panels. It is deliberately **not** a blue-tinted grey and **not** a warm
bone tint: photography carries the warmth, the interface stays out of
the way.

### Core palette

| Role | Hex | On background | Usage |
|------|-----|---------------|-------|
| **Primary** | `#15803d` | 4.8:1 | Actions, links, pass verdicts |
| **Primary hover** | `#116a33` | 6.4:1 | Hover and active |
| **Primary soft** | `#eef5f0` | — | Large tinted panels |
| **Primary line** | `#d3e5da` | — | Borders on tinted panels |
| **Foreground** | `#151514` | 17.5:1 | Headlines, primary text |
| **Body** | `#3e3f3e` | 10.1:1 | Body copy, descriptions |
| **Muted** | `#6f706f` | 4.8:1 | Captions, metadata |
| **Faint** | `#9c9d9b` | 2.6:1 | **Non-text only** — see below |
| **Background** | `#fafafa` | — | Page. Not pure white |
| **Raised** | `#f1f1f0` | — | Bands, cards, hover fills |
| **Border** | `#e6e6e4` | — | Hairlines |
| **Border subtle** | `#efefee` | — | Interior dividers |

> **`--faint` is not a text colour.** At 2.6:1 it is below WCAG AA at
> every size. Use it for rules, disabled marks and decorative ticks. The
> lightest grey that carries text is `--muted`.

> **`--muted` on `--raised` is 4.4:1**, just under AA. On a raised
> surface, step text up to `--body`.

### Status

There is one green, so success and primary are the same value.

| Role | Hex | Background | Contrast |
|------|-----|------------|----------|
| **Success / pass** | `#15803d` | `#edf4ed` | 4.5:1 |
| **Destructive / fail** | `#dc2626` | `#fdeaea` | 4.2:1 |
| **Warning** | `#b45309` | `#fdf1e1` | 4.5:1 |
| **Info** | `#2c5c8f` | `#eef3f8` | — |

`--info` has no use on askui.com and exists for product surfaces only.

### Evidence scope

The dark register. Only for real run artifacts.

| Role | Hex | On `--scope` |
|------|-----|--------------|
| **Scope** | `#131312` | — |
| **Scope raised** | `#1a1a19` | — |
| **Scope line** | `#2a2a28` | — |
| **Scope text** | `#d7d7d4` | 12.9:1 |
| **Scope muted** | `#85857f` | 5.0:1 |
| **OK** | `#4ade80` | 10.7:1 |
| **Warn** | `#fbbf24` | 11.1:1 |
| **Bad** | `#f87171` | 6.7:1 |

### Run surfaces

Lab graph paper. The ruled field is the measurement rule of a plotted
run, so it goes *under* evidence and is never a page texture.

| Role | Hex |
|------|-----|
| **Term** | `#f7f8fa` |
| **Term raised** | `#eef1f5` |
| **Term line** | `#dfe3ea` |
| **Term rule** | `rgba(21, 30, 45, 0.055)` at 22px |
| **Term text** | `#333a44` |
| **Term muted** | `#79818e` |

### AskUI Desktop screen values

AskUI Desktop departs from the palette above in four places. The brand values
stay as they are: they are read out of askui.com, and the site is right. These
are the values the desktop app uses on screen, decided on 2026-11-24 because
the brand values read as a grey veil in a working app. The app's design system
holds them (`src/AskUI.DesignSystem/wwwroot/css/tokens.css` in
askui/integrated-task-platform, design 0056).

| Token | Brand | AskUI Desktop | Why |
|---|---|---|---|
| `--primary` | `#15803d` | `#00843d` (hover `#006e33`, soft `#eef5f0`) | The brand green read dull on screen. White type on it is 4.8:1. Button labels are set in 600. |
| `--background`, `--card` | `#fafafa` | `#ffffff` | The content plane is white. The rail and panes are one step darker (`#f4f4f3`), so the content stands out from the frame. |
| `--muted-foreground` | `#6f706f` | `#5c5d5c` | Secondary text has to read, not recede: 6.6:1 on white. |
| Running text | `--foreground` | `--body-foreground` `#2f302f` | Headings and values stay `#111110`; long text is one step softer. |

Two rules the app adds on top of rule 1:

- **A status is an icon in its tone plus its word.** Each tone has its own
  icon (a tick for passed, a triangle for warning, a cross for failed …), so a
  state reads by shape as well as colour. Only the icon carries the colour; the
  word stays in body text, so it meets 4.5:1 in every tone. Where a row only
  counts outcomes (the run history), the icon and the number stand alone and
  the word is in the tooltip.
- **Structure comes from hairlines and space.** No shadows, and no lines
  between sections: each section opens with its heading.

If the brand adopts any of these values for the site, change the palette
above and drop its row here.

### Dark

askui.com has **no dark mode**. The `.dark` block in `assets/colors.css`
is derived from the evidence scope so the desktop products read as the
same family. Activate with the `.dark` class on the root element.

---

## Typography

Three families, each with a job.

| Family | Role |
|--------|------|
| **Inter** | Everything by default |
| **Source Serif 4** | Statement headlines only. Never body copy, never a label |
| **JetBrains Mono** | Machine facts: indices, IDs, verdicts, eyebrows |

### Type scale

Headlines are fluid so they hold from 360px to 1320px without a
breakpoint.

| Element | Size | Weight | Line height | Tracking |
|---------|------|--------|-------------|----------|
| H1 | `clamp(38px, 5vw, 60px)` | 600 | 1.04 | -0.025em |
| H2 | `clamp(26px, 3vw, 35px)` | 600 | 1.12 | -0.02em |
| H3 | 17px | 600 | — | -0.01em |
| Lead | `clamp(16px, 1.3vw, 18px)` | 400 | 1.6 | — |
| Body | 16px | 400 | 1.65 | — |
| Small | 13.5px | 400 | 1.6 | — |
| Mono | 12px | 400 | — | 0.01em |
| Eyebrow | 11.5px | 500 | — | 0.14em, uppercase |

**600 is the weight ceiling.** Nothing on the site is 700. Headlines get
their authority from size and tracking, not from weight.

Headlines carry a `max-width` in `em` (16em on H1, 22em on H2) so the
measure stays readable no matter how wide the viewport gets.

### The eyebrow

The section kicker is mono, uppercase, wide-tracked, and prefixed with a
14×2px green tick. On a text-only section that tick is the only colour
on screen — the words themselves stay grey. Suppress the tick where it
would fight a photograph or a tinted panel.

---

## Logo

The mark is a set of connected nodes: intelligent automation.

### Colour

| Context | Value | File |
|---------|-------|------|
| Light backgrounds | `#14181d` (ink) | `assets/logo-dark.svg` |
| Dark backgrounds | `#ffffff` | `assets/logo-light.svg` |
| Legacy / print | `#282650` (purple) | `assets/askui-logo-primary.svg` |

**askui.com sets the mark in ink `#14181d`, not purple.** The site is
monochrome by rule — the only hue on any page is the green — and a
purple mark would be the single exception. The purple asset is retained
for material that predates this, and for print.

### Sizing

| Context | Size |
|---------|------|
| Hero | 64px |
| Header | 32px |
| Footer | 24px |
| Favicon | 16px |

### Clear space

Minimum clear space equal to the height of the "k" in "AskUI".

---

## Layout

| Token | Value |
|-------|-------|
| Container | 1320px |
| Container padding | 28px |
| Section | 76px vertical |
| Section (tight) | 52px vertical |
| Anchor offset | 84px (the header is sticky) |

Sections are separated by a **1px rule** or by a **background step** to
`--raised` — not by whitespace alone, and not by shadows.

### Hairline grids

Cards in a row share their rules. The grid has a `1px` gap and a border
in `--border`; the cells sit on `--card` and the background shows
through the gap. Rules never double up, and the block reads as one
ruled table rather than as floating cards.

```css
.grid { display: grid; gap: 1px; background: var(--border); border: 1px solid var(--border); }
.grid > * { background: var(--card); padding: 24px 22px; }
```

### Spacing

4px base unit.

| Token | Value |
|-------|-------|
| xs | 4px |
| sm | 8px |
| md | 16px |
| lg | 24px |
| xl | 32px |
| 2xl | 48px |
| 3xl | 64px |

### Border radius

| Token | Value | Usage |
|-------|-------|-------|
| sm | 4px | Chips, small marks |
| **default** | **6px** | **Buttons, panels** |
| lg | 10px | Large cards, windows |
| full | 9999px | Avatars only |

Verdict markers are **square** — 0 radius. A pill reads as a badge; a
square reads as a stamp.

### Elevation

Structure comes from hairlines and background steps. Shadows are used
sparingly and never to separate a card from the page.

---

## Components

### Buttons

6px radius, weight 500, and a 1px border on every variant so solid and
outline buttons share an optical baseline.

**Primary**

```css
background: #15803d;
border: 1px solid #15803d;
color: #ffffff;
border-radius: 6px;
font-size: 14px;
font-weight: 500;
padding: 11px 20px;
/* hover: background #116a33, translateY(-1px) */
```

**Ghost**

```css
background: transparent;
border: 1px solid #e6e6e4;
color: #151514;
border-radius: 6px;
font-size: 14px;
font-weight: 500;
padding: 11px 20px;
/* hover: background #f1f1f0, border-color #6f706f, translateY(-1px) */
```

| Size | Font | Padding |
|------|------|---------|
| sm | 13px | 8px 15px |
| default | 14px | 11px 20px |
| lg | 15px | 13px 24px |

**Link**

```css
color: #151514;
font-size: 14px;
font-weight: 500;
text-decoration: none;
/* hover: color #116a33, underline, text-underline-offset 4px */
```

Note the link is **ink, not green**, until hover. Green link text inside
a paragraph would break rule 1.

### Verdict marker

```css
background: #edf4ed;
color: #15803d;
font-family: 'JetBrains Mono';
font-size: 11px;
font-weight: 500;
letter-spacing: 0.06em;
padding: 3px 8px;
/* no border-radius */
```

The word is part of the component. `PASSED`, `FAILED`, `WARN` — a mark
without its word is not a verdict.

### Cards

```css
background: #fafafa;
border: 1px solid #e6e6e4;
padding: 24px 22px;
```

No radius by default, no shadow. Prefer a hairline grid over a row of
separate cards.

### Evidence panel

```css
background: #131312;
border: 1px solid #2a2a28;
color: #d7d7d4;
font-family: 'JetBrains Mono';
font-size: 12.5px;
line-height: 1.75;
```

With a title bar in `#1a1a19`, uppercase, `#85857f`, 11px, tracked
0.08em.

### Focus

```css
:focus-visible { outline: 2px solid #151514; outline-offset: 2px; }
```

The ring is **ink, not green** — green is reserved for actions and
verdicts, and a focus ring is neither.

---

## Voice

The register is an infrastructure vendor that publishes its numbers.

- Every word earns its place.
- No em-dashes. No exclamation marks.
- Claims trace to a case study or they do not ship.
- Sales is demo-led; downloads are offered, not gated.
- Write the verdict, don't imply it.

---

## Accessibility

The palette is checked by walking the running site: every route, every
text node, computed foreground against its nearest opaque background,
against the WCAG AA threshold for that node's size and weight.

Two rules carry most of the weight:

1. `--faint` is never text.
2. On `--raised`, text steps up from `--muted` to `--body`.

Green passes in both directions — `#15803d` is 4.8:1 as text on the
background and 5.0:1 under white button type.

> A previous revision of this document specified `#16a34a` as the
> primary. That value is **3.3:1 both as green text and under white
> button type**, so it failed AA in both roles it was assigned. It is
> not part of the identity.

---

## CSS Variables

### Hex (for HTML/CSS projects)

See `assets/colors.css` — colours, typography, spacing, layout and the
component classes above.

```css
:root {
  --primary: #15803d;
  --primary-hover: #116a33;
  --primary-foreground: #ffffff;
  --foreground: #151514;
  --body: #3e3f3e;
  --muted: #6f706f;
  --background: #fafafa;
  --raised: #f1f1f0;
  --border: #e6e6e4;
  --ring: #151514;
  --radius: 6px;
}
```

### OKLCH (for Blazor / BlazorBlueprint projects)

See `assets/theme-blazor.css`. See [`BLAZOR.md`](BLAZOR.md) for the full
integration guide.

---

## Trust Badges

```
ISO 27001 Certified · GDPR Compliant · On-Premise Available
```

- ✓ ISO 27001 Certified
- ✓ GDPR Compliant
- ✓ On-Premise Available
- ✓ BYOM Support (Bring Your Own Model)

---

## Social Links

| Platform | URL |
|----------|-----|
| GitHub | github.com/askui/vision-agent |
| X (Twitter) | x.com/ask_ui |
| LinkedIn | linkedin.com/company/askui |
| YouTube | youtube.com/@askui4398 |
| Email | info@askui.com |

---

## Presentation Slides

### Dimensions

| Property | Value |
|----------|-------|
| Width | 1920px |
| Height | 1080px |
| Aspect Ratio | 16:9 |

### Type Scale (Presentations)

| Element | Size | Weight |
|---------|------|--------|
| Hero Headline | 72-84px | 600 |
| Slide Title | 48-56px | 600 |
| Subheading | 28-32px | 400 |
| Body | 20-24px | 400 |
| Caption | 14-16px | 500 |

### Margins

| Side | Value |
|------|-------|
| Left/Right | 120px |
| Top | 100px |
| Bottom | 80px |

---

## Quick Reference

```
Primary Green:  #15803d
Primary Hover:  #116a33
Foreground:     #151514
Body:           #3e3f3e
Muted:          #6f706f
Border:         #e6e6e4
Background:     #fafafa
Raised:         #f1f1f0
Evidence:       #131312
Logo Ink:       #14181d
```

```typescript
const colors = {
  primary: '#15803d',
  primaryHover: '#116a33',
  foreground: '#151514',
  body: '#3e3f3e',
  muted: '#6f706f',
  border: '#e6e6e4',
  background: '#fafafa',
  raised: '#f1f1f0',
  scope: '#131312',
  logo: '#14181d',
} as const;
```

---

*Synced from askui.com · Last updated: August 2026*
