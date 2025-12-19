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

| Role | Hex | RGB | HSL | Usage |
|------|-----|-----|-----|-------|
| **Primary** | `#16a34a` | 22, 163, 74 | 142° 71% 45% | CTAs, buttons, links, accents |
| **Foreground** | `#09090b` | 9, 9, 11 | 240° 10% 4% | Headlines, primary text |
| **Muted Foreground** | `#71717a` | 113, 113, 122 | 240° 5% 45% | Secondary text, captions |
| **Background** | `#ffffff` | 255, 255, 255 | 0° 0% 100% | Page background |
| **Muted Background** | `#f4f4f5` | 244, 244, 245 | 240° 5% 96% | Cards, sections |
| **Border** | `#e4e4e7` | 228, 228, 231 | 240° 5% 90% | Dividers, card borders |

### Extended Palette

| Role | Hex | RGB | Usage |
|------|-----|-----|-------|
| **Logo Purple** | `#282650` | 40, 38, 80 | Logo mark, brand identity |
| **Success** | `#22c55e` | 34, 197, 94 | Checkmarks, positive states |
| **Destructive** | `#dc2626` | 220, 38, 38 | Errors, warnings |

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

```css
:root {
  /* Colors */
  --primary: 142 71% 45%;
  --primary-foreground: 0 0% 100%;
  
  --secondary: 240 5% 96%;
  --secondary-foreground: 240 10% 4%;
  
  --muted: 240 5% 96%;
  --muted-foreground: 240 5% 45%;
  
  --accent: 142 71% 45%;
  --accent-foreground: 0 0% 100%;
  
  --destructive: 0 84% 60%;
  
  --background: 0 0% 100%;
  --foreground: 240 10% 4%;
  
  --card: 0 0% 100%;
  --card-foreground: 240 10% 4%;
  
  --border: 240 5% 90%;
  --ring: 142 71% 45%;
  
  /* Spacing */
  --radius: 0.5rem;
}
```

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

*Based on askui.com · Last updated: December 2024*
