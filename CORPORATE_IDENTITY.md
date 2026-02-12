# AskUI Corporate Identity

---

## Brand Essentials

| Property | Value |
|----------|-------|
| Company Name | askui GmbH |
| Tagline | Enterprise Computer Use Agent Infrastructure |
| Website | [askui.com](https://askui.com) |
| GitHub | [github.com/askui](https://github.com/askui/vision-agent) |

---

## Color System

### Primary Palette

| Role | Hex | OKLCH | Usage |
|------|-----|-------|-------|
| **Primary** | `#16a34a` | `oklch(0.62 0.19 150)` | CTAs, buttons, links, accents |
| **Foreground** | `#09090b` | `oklch(0.15 0 0)` | Headlines, primary text |
| **Muted Foreground** | `#71717a` | `oklch(0.55 0 0)` | Secondary text, captions |
| **Background** | `#ffffff` | `oklch(0.99 0 0)` | Page background |
| **Muted Background** | `#f4f4f5` | `oklch(0.97 0 0)` | Cards, sections |
| **Border** | `#e4e4e7` | `oklch(0.92 0 0)` | Dividers, card borders |

### Extended Palette

| Role | Hex | OKLCH | Usage |
|------|-----|-------|-------|
| **Logo Purple** | `#282650` | — | Logo mark, brand identity |
| **Success** | `#22c55e` | `oklch(0.55 0.20 142)` | Checkmarks, positive states |
| **Destructive** | `#dc2626` | `oklch(0.577 0.245 27.325)` | Errors, warnings |
| **Info** | `#3b82f6` | `oklch(0.50 0.20 255)` | Informational messages |
| **Warning** | `#f59e0b` | `oklch(0.68 0.18 55)` | Caution states |

### Dark Mode Palette

| Role | Hex | OKLCH |
|------|-----|-------|
| **Primary** | `#22c55e` | `oklch(0.65 0.20 150)` |
| **Foreground** | `#fafafa` | `oklch(0.985 0 0)` |
| **Background** | `#09090b` | `oklch(0.145 0 0)` |
| **Muted Foreground** | `#a1a1aa` | `oklch(0.708 0 0)` |
| **Muted Background** | `#27272a` | `oklch(0.269 0 0)` |
| **Border** | `#27272a` | `oklch(0.269 0 0)` |

Dark mode is activated via the `.dark` CSS class on the root element. See `assets/colors.css` (hex) or `assets/theme-blazor.css` (OKLCH) for the full variable set.

### Text Hierarchy

| Level | Hex | Opacity | Usage |
|-------|-----|---------|-------|
| Primary | `#09090b` | 100% | Headlines, body text |
| Secondary | `#52525b` | 100% | Descriptions, metadata |
| Tertiary | `#71717a` | 100% | Captions, placeholders |
| Disabled | `#a1a1aa` | 100% | Inactive elements |

---

## Typography

### Font Family

```css
font-family: Inter, -apple-system, "system-ui", "Segoe UI", Roboto, Helvetica, Arial, sans-serif;
```

### Type Scale

| Element | Size | Weight | Line Height |
|---------|------|--------|-------------|
| Display | 60px | 700 | 1.1 |
| H1 | 48px | 700 | 1.2 |
| H2 | 36px | 600 | 1.3 |
| H3 | 24px | 600 | 1.4 |
| H4 | 18px | 600 | 1.5 |
| Body | 16px | 400 | 1.6 |
| Small | 14px | 400 | 1.5 |
| Caption | 12px | 500 | 1.4 |

### Font Weights

| Weight | Name | Usage |
|--------|------|-------|
| 400 | Regular | Body text |
| 500 | Medium | Labels, captions |
| 600 | Semi-Bold | Subheadings |
| 700 | Bold | Headlines, CTAs |

---

## Logo

### Mark

The AskUI logo consists of a geometric mark (icon) and wordmark. The mark represents connected nodes symbolizing intelligent automation.

**Primary Color:** `#282650` (Logo Purple)

### SVG Logo Mark

```svg
<svg viewBox="0 0 140 140" fill="none" xmlns="http://www.w3.org/2000/svg">
  <path fill-rule="evenodd" clip-rule="evenodd" 
    d="M140.862 70.482C140.862 109.231 109.45 140.643 70.702 140.643C31.953 140.643 0.541 109.231 0.541 70.482C0.541 31.733 31.953 0.321 70.702 0.321C109.45 0.321 140.862 31.733 140.862 70.482ZM80.975 26.991C77.985 24.001 73.93 22.321 69.701 22.321C65.473 22.321 61.418 24.001 58.428 26.991C55.438 29.981 53.758 34.037 53.758 38.265V54.209H37.814C33.586 54.209 29.53 55.889 26.54 58.879C23.55 61.869 21.871 65.924 21.871 70.153C21.871 74.381 23.55 78.436 26.54 81.426C29.53 84.416 33.586 86.096 37.814 86.096C42.043 86.096 46.098 84.416 49.088 81.426C52.078 78.436 53.758 74.381 53.758 70.153V54.209H85.645V86.096H69.701C66.548 86.096 63.465 87.032 60.843 88.783C58.222 90.535 56.178 93.025 54.972 95.939C53.765 98.852 53.449 102.057 54.065 105.15C54.68 108.243 56.198 111.083 58.428 113.313C60.657 115.543 63.498 117.061 66.591 117.676C69.684 118.292 72.889 117.976 75.802 116.769C78.716 115.563 81.206 113.519 82.958 110.897C84.709 108.276 85.645 105.193 85.645 102.04V86.096C103.256 86.096 117.533 71.82 117.533 54.209H85.645V38.265C85.645 34.036 83.965 29.981 80.975 26.991Z" 
    fill="#282650"/>
</svg>
```

### Logo Sizing

| Context | Size | Use Case |
|---------|------|----------|
| Hero | 64px | Landing page hero |
| Header | 32px | Navigation bar |
| Footer | 24px | Page footer |
| Favicon | 16px | Browser tab |

### Clear Space

Maintain minimum clear space equal to the height of the "k" in "AskUI" around the logo.

### Logo on Backgrounds

| Background | Logo Color |
|------------|------------|
| White/Light | `#282650` (Logo Purple) |
| Dark | `#ffffff` (White) |
| Image | Use version with best contrast |

---

## Spacing

### Base Unit

4px base unit (`0.25rem`)

### Scale

| Token | Value | Usage |
|-------|-------|-------|
| xs | 4px | Tight spacing |
| sm | 8px | Component padding |
| md | 16px | Default spacing |
| lg | 24px | Section padding |
| xl | 32px | Large gaps |
| 2xl | 48px | Section margins |
| 3xl | 64px | Page sections |

### Border Radius

| Token | Value | Usage |
|-------|-------|-------|
| none | 0 | Sharp edges |
| sm | 4px | Small elements |
| md | 8px | Buttons, cards |
| lg | 12px | Large cards |
| full | 9999px | Pills, avatars |

---

## Components

### Buttons

**Primary (Green)**

```css
background: #16a34a;
color: #ffffff;
border-radius: 6px;
font-weight: 600;
padding: 10px 20px;
```

**Secondary (Dark)**

```css
background: #09090b;
color: #ffffff;
border-radius: 6px;
font-weight: 600;
padding: 10px 20px;
```

**Outline**

```css
background: transparent;
color: #09090b;
border: 1px solid #e4e4e7;
border-radius: 6px;
font-weight: 600;
padding: 10px 20px;
```

### Cards

```css
background: #ffffff;
border: 1px solid #e4e4e7;
border-radius: 8px;
padding: 24px;
```

### Links

```css
color: #16a34a;
text-decoration: none;
font-weight: 500;
```

---

## CSS Variables

### Hex (for HTML/CSS projects)

See `assets/colors.css` — includes all color, typography, spacing, and shadow variables.

```css
:root {
  --primary: #16a34a;
  --primary-foreground: #ffffff;
  --foreground: #09090b;
  --muted: #71717a;
  --muted-bg: #f4f4f5;
  --background: #ffffff;
  --border: #e4e4e7;
  --ring: #16a34a;
  --radius: 8px;
}
```

### OKLCH (for Blazor / BlazorBlueprint projects)

See `assets/theme-blazor.css` — includes all design tokens in OKLCH color space with full dark mode support.

```css
:root {
  --primary: oklch(0.62 0.19 150);
  --primary-foreground: oklch(1 0 0);
  --foreground: oklch(0.15 0 0);
  --muted: oklch(0.97 0 0);
  --muted-foreground: oklch(0.55 0 0);
  --background: oklch(0.99 0 0);
  --border: oklch(0.92 0 0);
  --ring: oklch(0.62 0.19 150);
  --radius: 0.5rem;
}
```

See [`BLAZOR.md`](BLAZOR.md) for the full Blazor integration guide.

---

## Trust Badges

Standard enterprise credentials to display:

```
ISO 27001 Certified · GDPR Compliant · On-Premise Available
```

With icons:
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
| Hero Headline | 72-84px | 700 |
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

### Hex Colors

```
Primary Green:    #16a34a
Foreground:       #09090b
Muted Text:       #71717a
Border:           #e4e4e7
Background:       #ffffff
Muted Background: #f4f4f5
Logo Purple:      #282650
Success:          #22c55e
```

### TypeScript Constants

```typescript
const colors = {
  primary: '#16a34a',
  foreground: '#09090b',
  muted: '#71717a',
  border: '#e4e4e7',
  background: '#ffffff',
  mutedBg: '#f4f4f5',
  logo: '#282650',
  success: '#22c55e',
} as const;
```

---

*Based on askui.com · Last updated: February 2026*
