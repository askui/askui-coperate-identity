# AskUI UI Components

Ready-to-use UI components following the AskUI design system. Copy and paste these into your projects.

These are read out of [askui.com](https://askui.com), which is the
reference implementation. Three rules govern everything here, and they
resolve most questions the snippets do not:

1. **One hue.** Green marks an action and marks a pass. Nothing else carries colour.
2. **Dark means evidence.** A dark panel says the content is a real run artifact.
3. **Show, don't explain.** A visual with a one-line caption beats a paragraph.

> **Blazor developers:** For Blazor-specific component examples using BlazorBlueprint + Tailwind CSS, see [`BLAZOR.md`](BLAZOR.md).

## Table of Contents

- [Setup](#setup)
- [Buttons](#buttons)
- [Badges](#badges)
- [Verdicts](#verdicts)
- [Sections](#sections)
- [Evidence](#evidence)
- [Cards](#cards)
- [Forms](#forms)
- [Navigation](#navigation)
- [Hero Sections](#hero-sections)
- [CTA Sections](#cta-sections)
- [Footer](#footer)
- [Trust Indicators](#trust-indicators)
- [Alerts](#alerts)
- [Tables](#tables)
- [Modals](#modals)

---

## Setup

### 1. Include the CSS

```html
<link rel="stylesheet" href="assets/colors.css">
```

Or import in your CSS:

```css
@import url('https://fonts.googleapis.com/css2?family=Inter:wght@400;500;600;700&display=swap');

:root {
  --primary: #15803d;
  --primary-hover: #116a33;
  --primary-foreground: #ffffff;
  --foreground: #151514;
  --muted: #6f706f;
  --muted-bg: #f1f1f0;
  --border: #e6e6e4;
  --background: #fafafa;
  --success: #15803d;
  --success-bg: #edf4ed;
  --destructive: #dc2626;
  --destructive-bg: #fdeaea;
  --radius: 6px;
  --radius-lg: 10px;
  --shadow: 0 1px 3px rgba(0,0,0,0.1);
}

body {
  font-family: 'Inter', -apple-system, BlinkMacSystemFont, sans-serif;
  color: var(--foreground);
  background: var(--background);
}
```

---

## Buttons

### Primary Button

```html
<button class="btn btn-primary">Book a Demo</button>
```

Every variant carries a 1px border, including the solid ones, so solid
and outline buttons sit on the same optical baseline and do not jump
by a pixel when they sit side by side.

```css
.btn {
  display: inline-flex;
  align-items: center;
  justify-content: center;
  gap: 8px;
  padding: 11px 20px;
  font-family: inherit;
  font-size: 14px;
  font-weight: 500;
  border-radius: 6px;
  cursor: pointer;
  transition: background 0.15s ease, border-color 0.15s ease, transform 0.15s ease;
  text-decoration: none;
  white-space: nowrap;
}

.btn-primary {
  background: #15803d;
  border: 1px solid #15803d;
  color: #ffffff;
}

.btn-primary:hover {
  background: #116a33;
  border-color: #116a33;
  transform: translateY(-1px);
}
```

### Primary Button with Arrow

```html
<button class="btn btn-primary">
  Get Started
  <svg width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
    <path d="M5 12h14M12 5l7 7-7 7"/>
  </svg>
</button>
```

### Secondary Button

```html
<button class="btn btn-secondary">Learn More</button>
```

```css
.btn-secondary {
  background: #151514;
  border: 1px solid #151514;
  color: #ffffff;
}

.btn-secondary:hover {
  background: #000000;
  border-color: #000000;
  transform: translateY(-1px);
}
```

### Ghost Button

The site's standard secondary action: a hairline box that gains a
background and a darker edge on hover.

```html
<button class="btn btn-ghost">Cancel</button>
```

```css
.btn-ghost {
  background: transparent;
  border: 1px solid #e6e6e4;
  color: #151514;
}

.btn-ghost:hover {
  background: #f1f1f0;
  border-color: #6f706f;
  transform: translateY(-1px);
}
```

### Text Link

Ink until hover. Green link text inside a paragraph would break the
one-hue rule, so the colour arrives only on interaction.

```html
<a class="link" href="#">Read the case study</a>
```

```css
.link {
  align-items: center;
  color: #151514;
  display: inline-flex;
  font-size: 14px;
  font-weight: 500;
  gap: 6px;
  text-decoration: none;
}

.link:hover {
  color: #116a33;
  text-decoration: underline;
  text-underline-offset: 4px;
}
```

### Destructive Button

```html
<button class="btn btn-destructive">Delete</button>
```

```css
.btn-destructive {
  background: #dc2626;
  border: 1px solid #dc2626;
  color: #ffffff;
}

.btn-destructive:hover {
  background: #b91c1c;
  border-color: #b91c1c;
  transform: translateY(-1px);
}
```

### Button Sizes

```html
<button class="btn btn-primary btn-sm">Small</button>
<button class="btn btn-primary">Default</button>
<button class="btn btn-primary btn-lg">Large</button>
```

```css
.btn-sm {
  padding: 8px 15px;
  font-size: 13px;
}

.btn-lg {
  padding: 13px 24px;
  font-size: 15px;
}
```

The steps are deliberately small. Buttons are not the loudest thing on
a page; the headline is.

---

## Badges

### Trust Badge (Primary)

```html
<span class="badge badge-primary">
  <svg width="12" height="12" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="3">
    <path d="M20 6L9 17l-5-5"/>
  </svg>
  ISO 27001
</span>
```

Badges are **square**, mono, and quiet. A pill reads as a marketing
sticker; a square reads as a stamp on a document, which is the register
the site is in.

```css
.badge {
  display: inline-flex;
  align-items: center;
  gap: 6px;
  padding: 3px 8px;
  font-family: 'JetBrains Mono', ui-monospace, monospace;
  font-size: 11px;
  font-weight: 500;
  letter-spacing: 0.06em;
  /* no border-radius */
}

.badge-primary {
  background: #edf4ed;
  color: #15803d;
}
```

### Secondary Badge

```html
<span class="badge badge-secondary">Enterprise</span>
```

```css
.badge-secondary {
  background: #f1f1f0;
  color: #6f706f;
}
```

### Success Badge

```html
<span class="badge badge-success">
  <svg width="12" height="12" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="3">
    <path d="M20 6L9 17l-5-5"/>
  </svg>
  Active
</span>
```

```css
.badge-success {
  background: #edf4ed;
  color: #15803d;
}
```

### Outline Badge

```html
<span class="badge badge-outline">v2.4.1</span>
```

```css
.badge-outline {
  background: transparent;
  color: #6f706f;
  border: 1px solid #e6e6e4;
}
```

---

## Verdicts

The site reports outcomes constantly — a run passed, a step failed, a
check needs a human. The verdict marker is how.

```html
<span class="verdict">PASSED</span>
<span class="verdict verdict-fail">FAILED</span>
<span class="verdict verdict-warn">WARN</span>
```

```css
.verdict {
  align-items: center;
  background: #edf4ed;
  color: #15803d;
  display: inline-flex;
  font-family: 'JetBrains Mono', ui-monospace, monospace;
  font-size: 11px;
  font-weight: 500;
  gap: 6px;
  letter-spacing: 0.06em;
  padding: 3px 8px;
  /* square: no border-radius */
}

.verdict-fail { background: #fdeaea; color: #dc2626; }
.verdict-warn { background: #fdf1e1; color: #b45309; }
```

**The word is part of the component.** Because the accent green and the
pass green are the same hue, colour alone can never carry the verdict —
a green dot with no word is ambiguous to anyone with a colour vision
deficiency, and meaningless in a printed report. Always write `PASSED`,
`FAILED`, `WARN`.

---

## Sections

### Eyebrow

The section kicker: mono, uppercase, wide-tracked, with a small green
tick. On a text-only section that tick is the only colour on screen.

```html
<p class="eyebrow">How it works</p>
```

```css
.eyebrow {
  align-items: center;
  color: #6f706f;
  display: flex;
  font-family: 'JetBrains Mono', ui-monospace, monospace;
  font-size: 11.5px;
  font-weight: 500;
  gap: 10px;
  letter-spacing: 0.14em;
  margin: 0 0 20px;
  text-transform: uppercase;
}

.eyebrow::before {
  background: #15803d;
  border-radius: 1px;
  content: "";
  flex: none;
  height: 2px;
  width: 14px;
}
```

Suppress the tick where it would fight a photograph or a tinted panel.

### Section rhythm

Sections are separated by a 1px rule or by a background step — never by
whitespace alone, and never by a shadow.

```css
.section       { padding: 76px 0; }
.section-tight { padding: 52px 0; }
.rule          { border-top: 1px solid #e6e6e4; }
.band          { background: #f1f1f0; }
.container     { margin: 0 auto; max-width: 1320px; padding: 0 28px; width: 100%; }
```

### Hairline grid

Cards in a row share their rules. A 1px gap over a `--border` background
lets the page show through, so adjacent cells never double up their
edges and the block reads as one ruled table.

```html
<div class="grid three">
  <div><h3>Validate</h3><p>Prove the system works end to end.</p></div>
  <div><h3>Document</h3><p>The manual writes itself.</p></div>
  <div><h3>Operate</h3><p>Keep it earning in the field.</p></div>
</div>
```

```css
.grid {
  background: #e6e6e4;
  border: 1px solid #e6e6e4;
  display: grid;
  gap: 1px;
}

.grid > * { background: #fafafa; padding: 24px 22px; }
.grid.two   { grid-template-columns: repeat(2, minmax(0, 1fr)); }
.grid.three { grid-template-columns: repeat(3, minmax(0, 1fr)); }
.grid.four  { grid-template-columns: repeat(4, minmax(0, 1fr)); }
```

Prefer this over a row of separate rounded cards.

---

## Evidence

Dark means the content is a real run artifact — a log, a report, a
terminal. Dark is not a theme and not a mood. **If the content is not
evidence, it is not dark.**

```html
<div class="scope">
  <div class="scope-bar"><span>summary_report.md</span><span>214 tests · 4m 12s</span></div>
  <div class="scope-body"><pre>
step 041  login              <span class="ok">PASSED</span>  5.8s
step 137  refunds            <span class="bad">FAILED</span>  9.7s
step 138  refunds (retry)    <span class="warn">WARN</span>    2.1s
</pre></div>
</div>
```

```css
.scope {
  background: #131312;
  border: 1px solid #2a2a28;
  color: #d7d7d4;
  font-family: 'JetBrains Mono', ui-monospace, monospace;
  font-size: 12.5px;
  line-height: 1.75;
  overflow: hidden;
}

.scope-bar {
  align-items: center;
  background: #1a1a19;
  border-bottom: 1px solid #2a2a28;
  color: #85857f;
  display: flex;
  font-size: 11px;
  gap: 10px;
  justify-content: space-between;
  letter-spacing: 0.08em;
  padding: 9px 14px;
  text-transform: uppercase;
}

.scope-body { overflow-x: auto; padding: 16px 14px; }
.scope .dim  { color: #85857f; }
.scope .ok   { color: #4ade80; }
.scope .warn { color: #fbbf24; }
.scope .bad  { color: #f87171; }
```

### Ruled field

Lab graph paper. The ruled surface is the measurement rule of a plotted
run, so it sits *under* evidence — never as a page texture.

```css
.ruled {
  background-color: #f7f8fa;
  background-image:
    linear-gradient(rgba(21, 30, 45, 0.055) 1px, transparent 1px),
    linear-gradient(90deg, rgba(21, 30, 45, 0.055) 1px, transparent 1px);
  background-size: 22px 22px;
}
```

---

## Cards

### Basic Card

```html
<div class="card">
  <h3 class="card-title">Vision-Based Detection</h3>
  <p class="card-description">No brittle selectors or XPaths. The agent sees the UI like a human.</p>
</div>
```

Square by default, and no shadow: structure comes from the hairline.
Reach for a radius only on windows and plates that depict a real
application surface.

```css
.card {
  background: #fafafa;
  border: 1px solid #e6e6e4;
  padding: 24px 22px;
}

.card-title {
  font-size: 18px;
  font-weight: 600;
  margin-bottom: 8px;
}

.card-description {
  color: #6f706f;
  font-size: 14px;
  line-height: 1.5;
}
```

### Feature Card with Icon

```html
<div class="card card-feature">
  <div class="card-icon">
    <svg width="24" height="24" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
      <path d="M12 22s8-4 8-10V5l-8-3-8 3v7c0 6 8 10 8 10z"/>
    </svg>
  </div>
  <h3 class="card-title">Enterprise Security</h3>
  <p class="card-description">ISO 27001 certified with on-premise deployment options.</p>
</div>
```

```css
.card-feature {
  text-align: center;
}

.card-icon {
  width: 48px;
  height: 48px;
  background: #edf4ed;
  border-radius: 10px;
  display: flex;
  align-items: center;
  justify-content: center;
  margin: 0 auto 16px;
  color: #15803d;
}
```

### Hover Card

```html
<div class="card card-hover">
  <h3 class="card-title">Software Testing</h3>
  <p class="card-description">Automate UI testing across any application.</p>
  <span class="card-link">Learn more →</span>
</div>
```

```css
.card-hover {
  cursor: pointer;
  transition: all 0.2s;
}

.card-hover:hover {
  border-color: #15803d;
  box-shadow: 0 4px 12px rgba(21, 128, 61, 0.1);
}

.card-link {
  color: #15803d;
  font-size: 14px;
  font-weight: 500;
  margin-top: 16px;
  display: block;
}
```

### Pricing Card

```html
<div class="card card-pricing">
  <div class="pricing-header">
    <h3 class="pricing-name">Enterprise</h3>
    <p class="pricing-description">For large teams with advanced needs</p>
  </div>
  <div class="pricing-price">
    <span class="price-amount">Custom</span>
  </div>
  <ul class="pricing-features">
    <li>
      <svg width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="#15803d" stroke-width="2">
        <path d="M20 6L9 17l-5-5"/>
      </svg>
      Unlimited agents
    </li>
    <li>
      <svg width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="#15803d" stroke-width="2">
        <path d="M20 6L9 17l-5-5"/>
      </svg>
      On-premise deployment
    </li>
    <li>
      <svg width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="#15803d" stroke-width="2">
        <path d="M20 6L9 17l-5-5"/>
      </svg>
      Custom model integration
    </li>
    <li>
      <svg width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="#15803d" stroke-width="2">
        <path d="M20 6L9 17l-5-5"/>
      </svg>
      Dedicated support
    </li>
  </ul>
  <button class="btn btn-primary" style="width: 100%;">Contact Sales</button>
</div>
```

```css
.card-pricing {
  padding: 32px;
}

.pricing-header {
  margin-bottom: 24px;
}

.pricing-name {
  font-size: 20px;
  font-weight: 600;
  margin-bottom: 4px;
}

.pricing-description {
  color: #6f706f;
  font-size: 14px;
}

.pricing-price {
  margin-bottom: 24px;
  padding-bottom: 24px;
  border-bottom: 1px solid #e6e6e4;
}

.price-amount {
  font-size: 36px;
  font-weight: 600;
}

.pricing-features {
  list-style: none;
  padding: 0;
  margin: 0 0 24px 0;
}

.pricing-features li {
  display: flex;
  align-items: center;
  gap: 12px;
  padding: 8px 0;
  font-size: 14px;
}
```

---

## Forms

### Input Field

```html
<div class="form-group">
  <label class="form-label">Email</label>
  <input type="email" class="form-input" placeholder="you@company.com">
</div>
```

```css
.form-group {
  margin-bottom: 16px;
}

.form-label {
  display: block;
  font-size: 14px;
  font-weight: 500;
  margin-bottom: 6px;
}

.form-input {
  width: 100%;
  padding: 12px 16px;
  font-size: 16px;
  font-family: inherit;
  border: 1px solid #e6e6e4;
  border-radius: 6px;
  background: #fafafa;
  transition: border-color 0.2s, box-shadow 0.2s;
}

.form-input:focus {
  outline: none;
  border-color: #15803d;
  box-shadow: 0 0 0 3px rgba(21, 128, 61, 0.1);
}

.form-input::placeholder {
  color: #9c9d9b;
}
```

### Input with Helper Text

```html
<div class="form-group">
  <label class="form-label">API Key</label>
  <input type="text" class="form-input" placeholder="sk-...">
  <p class="form-helper">Your API key can be found in the dashboard.</p>
</div>
```

```css
.form-helper {
  font-size: 12px;
  color: #6f706f;
  margin-top: 6px;
}
```

### Input with Error

```html
<div class="form-group">
  <label class="form-label">Email</label>
  <input type="email" class="form-input form-input-error" value="invalid-email">
  <p class="form-error">Please enter a valid email address.</p>
</div>
```

```css
.form-input-error {
  border-color: #dc2626;
}

.form-input-error:focus {
  border-color: #dc2626;
  box-shadow: 0 0 0 3px rgba(220, 38, 38, 0.1);
}

.form-error {
  font-size: 12px;
  color: #dc2626;
  margin-top: 6px;
}
```

### Select

```html
<div class="form-group">
  <label class="form-label">Industry</label>
  <select class="form-select">
    <option value="">Select an industry</option>
    <option value="banking">Banking & Finance</option>
    <option value="healthcare">Healthcare</option>
    <option value="manufacturing">Manufacturing</option>
    <option value="retail">Retail</option>
  </select>
</div>
```

```css
.form-select {
  width: 100%;
  padding: 12px 16px;
  font-size: 16px;
  font-family: inherit;
  border: 1px solid #e6e6e4;
  border-radius: 6px;
  background: #fafafa;
  cursor: pointer;
  appearance: none;
  background-image: url("data:image/svg+xml,%3Csvg xmlns='http://www.w3.org/2000/svg' width='24' height='24' viewBox='0 0 24 24' fill='none' stroke='%2371717a' stroke-width='2'%3E%3Cpath d='M6 9l6 6 6-6'/%3E%3C/svg%3E");
  background-repeat: no-repeat;
  background-position: right 12px center;
  background-size: 16px;
}

.form-select:focus {
  outline: none;
  border-color: #15803d;
  box-shadow: 0 0 0 3px rgba(21, 128, 61, 0.1);
}
```

### Checkbox

```html
<label class="form-checkbox">
  <input type="checkbox">
  <span class="checkbox-mark"></span>
  <span class="checkbox-label">I agree to the terms and conditions</span>
</label>
```

```css
.form-checkbox {
  display: flex;
  align-items: center;
  gap: 12px;
  cursor: pointer;
  font-size: 14px;
}

.form-checkbox input {
  display: none;
}

.checkbox-mark {
  width: 20px;
  height: 20px;
  border: 2px solid #e6e6e4;
  border-radius: 4px;
  display: flex;
  align-items: center;
  justify-content: center;
  transition: all 0.2s;
}

.form-checkbox input:checked + .checkbox-mark {
  background: #15803d;
  border-color: #15803d;
}

.form-checkbox input:checked + .checkbox-mark::after {
  content: '';
  width: 6px;
  height: 10px;
  border: solid white;
  border-width: 0 2px 2px 0;
  transform: rotate(45deg);
}
```

### Contact Form

```html
<form class="contact-form">
  <div class="form-row">
    <div class="form-group">
      <label class="form-label">First Name</label>
      <input type="text" class="form-input" placeholder="John">
    </div>
    <div class="form-group">
      <label class="form-label">Last Name</label>
      <input type="text" class="form-input" placeholder="Doe">
    </div>
  </div>
  <div class="form-group">
    <label class="form-label">Work Email</label>
    <input type="email" class="form-input" placeholder="john@company.com">
  </div>
  <div class="form-group">
    <label class="form-label">Company</label>
    <input type="text" class="form-input" placeholder="Acme Inc.">
  </div>
  <div class="form-group">
    <label class="form-label">Message</label>
    <textarea class="form-input form-textarea" rows="4" placeholder="Tell us about your use case..."></textarea>
  </div>
  <button type="submit" class="btn btn-primary" style="width: 100%;">
    Submit Request
  </button>
</form>
```

```css
.contact-form {
  max-width: 480px;
}

.form-row {
  display: grid;
  grid-template-columns: 1fr 1fr;
  gap: 16px;
}

.form-textarea {
  resize: vertical;
  min-height: 100px;
}
```

---

## Navigation

### Header Navigation

```html
<header class="header">
  <div class="header-content">
    <a href="/" class="header-logo">
      <svg viewBox="0 0 140 140" width="32" height="32" fill="none">
        <path fill-rule="evenodd" clip-rule="evenodd" d="M140.862 70.482C140.862 109.231 109.45 140.643 70.702 140.643C31.953 140.643 0.541 109.231 0.541 70.482C0.541 31.733 31.953 0.321 70.702 0.321C109.45 0.321 140.862 31.733 140.862 70.482ZM80.975 26.991C77.985 24.001 73.93 22.321 69.701 22.321C65.473 22.321 61.418 24.001 58.428 26.991C55.438 29.981 53.758 34.037 53.758 38.265V54.209H37.814C33.586 54.209 29.53 55.889 26.54 58.879C23.55 61.869 21.871 65.924 21.871 70.153C21.871 74.381 23.55 78.436 26.54 81.426C29.53 84.416 33.586 86.096 37.814 86.096C42.043 86.096 46.098 84.416 49.088 81.426C52.078 78.436 53.758 74.381 53.758 70.153V54.209H85.645V86.096H69.701C66.548 86.096 63.465 87.032 60.843 88.783C58.222 90.535 56.178 93.025 54.972 95.939C53.765 98.852 53.449 102.057 54.065 105.15C54.68 108.243 56.198 111.083 58.428 113.313C60.657 115.543 63.498 117.061 66.591 117.676C69.684 118.292 72.889 117.976 75.802 116.769C78.716 115.563 81.206 113.519 82.958 110.897C84.709 108.276 85.645 105.193 85.645 102.04V86.096C103.256 86.096 117.533 71.82 117.533 54.209H85.645V38.265C85.645 34.036 83.965 29.981 80.975 26.991Z" fill="#14181d"/>
      </svg>
      <span>AskUI</span>
    </a>
    <nav class="header-nav">
      <a href="#" class="nav-link">Solutions</a>
      <a href="#" class="nav-link">Customers</a>
      <a href="#" class="nav-link">Docs</a>
      <a href="#" class="nav-link">Blog</a>
    </nav>
    <a href="#" class="btn btn-primary btn-sm">Book a Demo</a>
  </div>
</header>
```

```css
.header {
  position: sticky;
  top: 0;
  background: rgba(255, 255, 255, 0.95);
  backdrop-filter: blur(8px);
  border-bottom: 1px solid #e6e6e4;
  z-index: 100;
}

.header-content {
  max-width: 1200px;
  margin: 0 auto;
  padding: 16px 24px;
  display: flex;
  align-items: center;
  justify-content: space-between;
}

.header-logo {
  display: flex;
  align-items: center;
  gap: 10px;
  text-decoration: none;
  font-weight: 600;
  font-size: 18px;
  color: #151514;
}

.header-nav {
  display: flex;
  gap: 32px;
}

.nav-link {
  color: #6f706f;
  text-decoration: none;
  font-size: 14px;
  font-weight: 500;
  transition: color 0.2s;
}

.nav-link:hover {
  color: #151514;
}
```

---

## Hero Sections

### Standard Hero

```html
<section class="hero">
  <div class="hero-content">
    <span class="hero-badge">
      <span class="badge-dot"></span>
      Enterprise-Ready
    </span>
    <h1 class="hero-title">Run AI Agents on Any Device.</h1>
    <p class="hero-description">
      The infrastructure layer for AI-driven automation across desktop, mobile, and embedded systems.
    </p>
    <div class="hero-actions">
      <a href="#" class="btn btn-primary btn-lg">
        Book a Demo
        <svg width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
          <path d="M5 12h14M12 5l7 7-7 7"/>
        </svg>
      </a>
      <a href="#" class="btn btn-outline btn-lg">Learn More</a>
    </div>
  </div>
</section>
```

```css
.hero {
  padding: 120px 24px;
  text-align: center;
  background: linear-gradient(to bottom, #edf4ed 0%, #ffffff 100%);
}

.hero-content {
  max-width: 720px;
  margin: 0 auto;
}

.hero-badge {
  display: inline-flex;
  align-items: center;
  gap: 8px;
  padding: 8px 16px;
  background: #fafafa;
  border: 1px solid #e6e6e4;
  border-radius: 9999px;
  font-size: 14px;
  font-weight: 500;
  margin-bottom: 24px;
}

.badge-dot {
  width: 8px;
  height: 8px;
  background: #15803d;
  border-radius: 50%;
}

.hero-title {
  font-size: 56px;
  font-weight: 600;
  line-height: 1.1;
  letter-spacing: -0.02em;
  margin-bottom: 24px;
}

.hero-description {
  font-size: 20px;
  color: #6f706f;
  line-height: 1.6;
  margin-bottom: 40px;
}

.hero-actions {
  display: flex;
  gap: 16px;
  justify-content: center;
}
```

---

## CTA Sections

### Light CTA with Grid Pattern

```html
<section class="cta-light">
  <div class="cta-content">
    <h2 class="cta-title">
      Scale Your Automation <span class="text-primary">Without Limits</span>
    </h2>
    <p class="cta-description">
      Join engineering teams at Deutsche Bahn, Intel, and more who trust AskUI.
    </p>
    <a href="#" class="btn btn-primary btn-lg">
      Book a Demo
      <svg width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
        <path d="M5 12h14M12 5l7 7-7 7"/>
      </svg>
    </a>
    <div class="cta-badges">
      <div class="cta-badge">
        <svg width="18" height="18" viewBox="0 0 24 24" fill="none" stroke="#15803d" stroke-width="2">
          <path d="M20 6L9 17l-5-5"/>
        </svg>
        BYOM Support
      </div>
      <div class="cta-badge">
        <svg width="18" height="18" viewBox="0 0 24 24" fill="none" stroke="#15803d" stroke-width="2">
          <path d="M20 6L9 17l-5-5"/>
        </svg>
        ISO27001 Certified
      </div>
      <div class="cta-badge">
        <svg width="18" height="18" viewBox="0 0 24 24" fill="none" stroke="#15803d" stroke-width="2">
          <path d="M20 6L9 17l-5-5"/>
        </svg>
        Any Device
      </div>
    </div>
  </div>
</section>
```

```css
.cta-light {
  padding: 80px 24px;
  text-align: center;
  background: #f1f1f0;
  border-radius: 10px;
  position: relative;
  overflow: hidden;
}

.cta-light::before {
  content: '';
  position: absolute;
  inset: 0;
  background-image: 
    linear-gradient(rgba(230, 230, 228, 0.5) 1px, transparent 1px),
    linear-gradient(90deg, rgba(230, 230, 228, 0.5) 1px, transparent 1px);
  background-size: 40px 40px;
}

.cta-content {
  position: relative;
  max-width: 640px;
  margin: 0 auto;
}

.cta-title {
  font-size: 42px;
  font-weight: 600;
  margin-bottom: 16px;
}

.text-primary {
  color: #15803d;
}

.cta-description {
  color: #6f706f;
  font-size: 18px;
  margin-bottom: 32px;
}

.cta-badges {
  display: flex;
  justify-content: center;
  gap: 32px;
  margin-top: 32px;
}

.cta-badge {
  display: flex;
  align-items: center;
  gap: 8px;
  font-size: 14px;
  color: #6f706f;
}
```

### Dark CTA Card

```html
<section class="cta-dark">
  <h2>Scale Your Automation Without Limits</h2>
  <p>Join engineering teams at Deutsche Bahn, Intel, and more who trust AskUI.</p>
  <a href="#" class="btn btn-primary btn-lg">Book a Demo</a>
</section>
```

```css
.cta-dark {
  padding: 80px 48px;
  text-align: center;
  background: linear-gradient(135deg, #1a1a19 0%, #131312 100%);
  border-radius: 10px;
  color: white;
}

.cta-dark h2 {
  font-size: 36px;
  font-weight: 600;
  margin-bottom: 16px;
}

.cta-dark p {
  color: rgba(255, 255, 255, 0.7);
  font-size: 18px;
  margin-bottom: 32px;
}
```

---

## Footer

### Standard Footer

```html
<footer class="footer">
  <div class="footer-content">
    <div class="footer-top">
      <div class="footer-brand">
        <div class="footer-logo">
          <svg viewBox="0 0 140 140" width="32" height="32" fill="none">
            <path fill-rule="evenodd" clip-rule="evenodd" d="M140.862 70.482C140.862 109.231 109.45 140.643 70.702 140.643C31.953 140.643 0.541 109.231 0.541 70.482C0.541 31.733 31.953 0.321 70.702 0.321C109.45 0.321 140.862 31.733 140.862 70.482ZM80.975 26.991C77.985 24.001 73.93 22.321 69.701 22.321C65.473 22.321 61.418 24.001 58.428 26.991C55.438 29.981 53.758 34.037 53.758 38.265V54.209H37.814C33.586 54.209 29.53 55.889 26.54 58.879C23.55 61.869 21.871 65.924 21.871 70.153C21.871 74.381 23.55 78.436 26.54 81.426C29.53 84.416 33.586 86.096 37.814 86.096C42.043 86.096 46.098 84.416 49.088 81.426C52.078 78.436 53.758 74.381 53.758 70.153V54.209H85.645V86.096H69.701C66.548 86.096 63.465 87.032 60.843 88.783C58.222 90.535 56.178 93.025 54.972 95.939C53.765 98.852 53.449 102.057 54.065 105.15C54.68 108.243 56.198 111.083 58.428 113.313C60.657 115.543 63.498 117.061 66.591 117.676C69.684 118.292 72.889 117.976 75.802 116.769C78.716 115.563 81.206 113.519 82.958 110.897C84.709 108.276 85.645 105.193 85.645 102.04V86.096C103.256 86.096 117.533 71.82 117.533 54.209H85.645V38.265C85.645 34.036 83.965 29.981 80.975 26.991Z" fill="#14181d"/>
          </svg>
        </div>
        <p>Enterprise-ready computer use agent infrastructure.</p>
        <div class="footer-social">
          <a href="#" class="social-icon" title="GitHub">
            <svg viewBox="0 0 24 24" fill="currentColor" width="16" height="16"><path d="M12 0C5.37 0 0 5.37 0 12c0 5.31 3.435 9.795 8.205 11.385.6.105.825-.255.825-.57 0-.285-.015-1.23-.015-2.235-3.015.555-3.795-.735-4.035-1.41-.135-.345-.72-1.41-1.23-1.695-.42-.225-1.02-.78-.015-.795.945-.015 1.62.87 1.845 1.23 1.08 1.815 2.805 1.305 3.495.99.105-.78.42-1.305.765-1.605-2.67-.3-5.46-1.335-5.46-5.925 0-1.305.465-2.385 1.23-3.225-.12-.3-.54-1.53.12-3.18 0 0 1.005-.315 3.3 1.23.96-.27 1.98-.405 3-.405s2.04.135 3 .405c2.295-1.56 3.3-1.23 3.3-1.23.66 1.65.24 2.88.12 3.18.765.84 1.23 1.905 1.23 3.225 0 4.605-2.805 5.625-5.475 5.925.435.375.81 1.095.81 2.22 0 1.605-.015 2.895-.015 3.3 0 .315.225.69.825.57A12.02 12.02 0 0024 12c0-6.63-5.37-12-12-12z"/></svg>
          </a>
          <a href="#" class="social-icon" title="LinkedIn">
            <svg viewBox="0 0 24 24" fill="currentColor" width="16" height="16"><path d="M20.447 20.452h-3.554v-5.569c0-1.328-.027-3.037-1.852-3.037-1.853 0-2.136 1.445-2.136 2.939v5.667H9.351V9h3.414v1.561h.046c.477-.9 1.637-1.85 3.37-1.85 3.601 0 4.267 2.37 4.267 5.455v6.286zM5.337 7.433c-1.144 0-2.063-.926-2.063-2.065 0-1.138.92-2.063 2.063-2.063 1.14 0 2.064.925 2.064 2.063 0 1.139-.925 2.065-2.064 2.065zm1.782 13.019H3.555V9h3.564v11.452zM22.225 0H1.771C.792 0 0 .774 0 1.729v20.542C0 23.227.792 24 1.771 24h20.451C23.2 24 24 23.227 24 22.271V1.729C24 .774 23.2 0 22.222 0h.003z"/></svg>
          </a>
          <a href="#" class="social-icon" title="X">
            <svg viewBox="0 0 24 24" fill="currentColor" width="16" height="16"><path d="M18.244 2.25h3.308l-7.227 8.26 8.502 11.24H16.17l-5.214-6.817L4.99 21.75H1.68l7.73-8.835L1.254 2.25H8.08l4.713 6.231zm-1.161 17.52h1.833L7.084 4.126H5.117z"/></svg>
          </a>
        </div>
      </div>
      <div class="footer-links">
        <div class="footer-column">
          <h4>Platform</h4>
          <ul>
            <li><a href="#">Caesr</a></li>
            <li><a href="#">Agent OS</a></li>
            <li><a href="#">CLI & SDK</a></li>
          </ul>
        </div>
        <div class="footer-column">
          <h4>Use Cases</h4>
          <ul>
            <li><a href="#">Software Testing</a></li>
            <li><a href="#">Automation Teams</a></li>
            <li><a href="#">Agent Startups</a></li>
          </ul>
        </div>
        <div class="footer-column">
          <h4>Company</h4>
          <ul>
            <li><a href="#">Blog</a></li>
            <li><a href="#">Customers</a></li>
            <li><a href="#">Docs</a></li>
          </ul>
        </div>
      </div>
    </div>
    <div class="footer-bottom">
      <p>© 2025 AskUI GmbH</p>
      <div class="footer-legal">
        <a href="#">Imprint</a>
        <a href="#">Privacy</a>
        <a href="#">Terms</a>
        <span class="footer-badge">ISO27001</span>
      </div>
    </div>
  </div>
</footer>
```

```css
.footer {
  background: #fafafa;
  border-top: 1px solid #e6e6e4;
  padding: 64px 24px 32px;
}

.footer-content {
  max-width: 1200px;
  margin: 0 auto;
}

.footer-top {
  display: flex;
  justify-content: space-between;
  margin-bottom: 48px;
}

.footer-brand p {
  color: #6f706f;
  font-size: 14px;
  margin-top: 16px;
  max-width: 280px;
}

.footer-social {
  display: flex;
  gap: 12px;
  margin-top: 20px;
}

.social-icon {
  width: 36px;
  height: 36px;
  border: 1px solid #e6e6e4;
  border-radius: 50%;
  display: flex;
  align-items: center;
  justify-content: center;
  color: #6f706f;
  transition: all 0.2s;
}

.social-icon:hover {
  border-color: #151514;
  color: #151514;
}

.footer-links {
  display: flex;
  gap: 64px;
}

.footer-column h4 {
  font-size: 12px;
  font-weight: 600;
  text-transform: uppercase;
  letter-spacing: 0.5px;
  margin-bottom: 16px;
}

.footer-column ul {
  list-style: none;
  padding: 0;
  margin: 0;
}

.footer-column li {
  margin-bottom: 12px;
}

.footer-column a {
  color: #6f706f;
  text-decoration: none;
  font-size: 14px;
  transition: color 0.2s;
}

.footer-column a:hover {
  color: #151514;
}

.footer-bottom {
  border-top: 1px solid #e6e6e4;
  padding-top: 32px;
  display: flex;
  justify-content: space-between;
  align-items: center;
}

.footer-bottom p {
  font-size: 14px;
  color: #6f706f;
}

.footer-legal {
  display: flex;
  align-items: center;
  gap: 24px;
}

.footer-legal a {
  color: #6f706f;
  text-decoration: none;
  font-size: 14px;
}

.footer-legal a:hover {
  color: #151514;
}

.footer-badge {
  background: #f1f1f0;
  color: #6f706f;
  padding: 6px 12px;
  border-radius: 4px;
  font-size: 12px;
  font-weight: 600;
  border: 1px solid #e6e6e4;
}
```

---

## Trust Indicators

### Trust Badge Row

```html
<div class="trust-section">
  <div class="trust-badge">
    <svg width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="#15803d" stroke-width="2">
      <path d="M20 6L9 17l-5-5"/>
    </svg>
    ISO 27001 Certified
  </div>
  <div class="trust-badge">
    <svg width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="#15803d" stroke-width="2">
      <path d="M20 6L9 17l-5-5"/>
    </svg>
    GDPR Compliant
  </div>
  <div class="trust-badge">
    <svg width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="#15803d" stroke-width="2">
      <path d="M20 6L9 17l-5-5"/>
    </svg>
    On-Premise Available
  </div>
  <div class="trust-badge">
    <svg width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="#15803d" stroke-width="2">
      <path d="M20 6L9 17l-5-5"/>
    </svg>
    BYOM Support
  </div>
</div>
```

```css
.trust-section {
  display: flex;
  justify-content: center;
  flex-wrap: wrap;
  gap: 32px;
  padding: 32px;
  background: #f1f1f0;
  border-radius: 10px;
}

.trust-badge {
  display: flex;
  align-items: center;
  gap: 10px;
  font-size: 14px;
  font-weight: 500;
  color: #151514;
}
```

---

## Alerts

### Success Alert

```html
<div class="alert alert-success">
  <svg width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
    <path d="M20 6L9 17l-5-5"/>
  </svg>
  <div>
    <strong>Success!</strong>
    <p>Your changes have been saved successfully.</p>
  </div>
</div>
```

```css
.alert {
  display: flex;
  gap: 12px;
  padding: 16px;
  border-radius: 6px;
}

.alert strong {
  display: block;
  margin-bottom: 4px;
}

.alert p {
  font-size: 14px;
  margin: 0;
}

.alert-success {
  background: #edf4ed;
  border: 1px solid #bbf7d0;
  color: #166534;
}
```

### Error Alert

```html
<div class="alert alert-error">
  <svg width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
    <circle cx="12" cy="12" r="10"/>
    <line x1="15" y1="9" x2="9" y2="15"/>
    <line x1="9" y1="9" x2="15" y2="15"/>
  </svg>
  <div>
    <strong>Error</strong>
    <p>There was a problem processing your request.</p>
  </div>
</div>
```

```css
.alert-error {
  background: #fdeaea;
  border: 1px solid #fecaca;
  color: #991b1b;
}
```

### Info Alert

```html
<div class="alert alert-info">
  <svg width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
    <circle cx="12" cy="12" r="10"/>
    <line x1="12" y1="16" x2="12" y2="12"/>
    <line x1="12" y1="8" x2="12.01" y2="8"/>
  </svg>
  <div>
    <strong>Note</strong>
    <p>This feature requires an Enterprise plan.</p>
  </div>
</div>
```

```css
.alert-info {
  background: #f0f9ff;
  border: 1px solid #bae6fd;
  color: #0c4a6e;
}
```

---

## Tables

### Basic Table

```html
<table class="table">
  <thead>
    <tr>
      <th>Feature</th>
      <th>Starter</th>
      <th>Pro</th>
      <th>Enterprise</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td>Agents</td>
      <td>1</td>
      <td>5</td>
      <td>Unlimited</td>
    </tr>
    <tr>
      <td>On-Premise</td>
      <td>—</td>
      <td>—</td>
      <td>
        <svg width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="#15803d" stroke-width="2">
          <path d="M20 6L9 17l-5-5"/>
        </svg>
      </td>
    </tr>
    <tr>
      <td>Custom Models</td>
      <td>—</td>
      <td>—</td>
      <td>
        <svg width="16" height="16" viewBox="0 0 24 24" fill="none" stroke="#15803d" stroke-width="2">
          <path d="M20 6L9 17l-5-5"/>
        </svg>
      </td>
    </tr>
  </tbody>
</table>
```

```css
.table {
  width: 100%;
  border-collapse: collapse;
  font-size: 14px;
}

.table th {
  text-align: left;
  padding: 12px 16px;
  background: #f1f1f0;
  font-weight: 600;
  border-bottom: 1px solid #e6e6e4;
}

.table td {
  padding: 12px 16px;
  border-bottom: 1px solid #e6e6e4;
}

.table tbody tr:hover {
  background: #fafafa;
}
```

---

## Modals

### Modal Dialog

```html
<div class="modal-overlay">
  <div class="modal">
    <div class="modal-header">
      <h3>Book a Demo</h3>
      <button class="modal-close">
        <svg width="20" height="20" viewBox="0 0 24 24" fill="none" stroke="currentColor" stroke-width="2">
          <line x1="18" y1="6" x2="6" y2="18"/>
          <line x1="6" y1="6" x2="18" y2="18"/>
        </svg>
      </button>
    </div>
    <div class="modal-body">
      <p>Schedule a personalized demo with our team to see AskUI in action.</p>
      <div class="form-group">
        <label class="form-label">Email</label>
        <input type="email" class="form-input" placeholder="you@company.com">
      </div>
    </div>
    <div class="modal-footer">
      <button class="btn btn-outline">Cancel</button>
      <button class="btn btn-primary">Schedule Demo</button>
    </div>
  </div>
</div>
```

```css
.modal-overlay {
  position: fixed;
  inset: 0;
  background: rgba(0, 0, 0, 0.5);
  display: flex;
  align-items: center;
  justify-content: center;
  z-index: 1000;
}

.modal {
  background: #fafafa;
  border-radius: 10px;
  width: 100%;
  max-width: 480px;
  box-shadow: 0 25px 50px rgba(0, 0, 0, 0.25);
}

.modal-header {
  display: flex;
  align-items: center;
  justify-content: space-between;
  padding: 20px 24px;
  border-bottom: 1px solid #e6e6e4;
}

.modal-header h3 {
  font-size: 18px;
  font-weight: 600;
  margin: 0;
}

.modal-close {
  background: none;
  border: none;
  cursor: pointer;
  color: #6f706f;
  padding: 4px;
}

.modal-close:hover {
  color: #151514;
}

.modal-body {
  padding: 24px;
}

.modal-body p {
  color: #6f706f;
  margin-bottom: 24px;
}

.modal-footer {
  display: flex;
  justify-content: flex-end;
  gap: 12px;
  padding: 16px 24px;
  border-top: 1px solid #e6e6e4;
}
```

---

## Quick Reference

| Component | Class | Usage |
|-----------|-------|-------|
| Primary Button | `.btn .btn-primary` | CTAs, main actions |
| Secondary Button | `.btn .btn-secondary` | Secondary actions |
| Outline Button | `.btn .btn-outline` | Tertiary actions |
| Trust Badge | `.badge .badge-primary` | ISO, certifications |
| Card | `.card` | Content containers |
| Form Input | `.form-input` | Text inputs |
| Alert Success | `.alert .alert-success` | Success messages |
| Alert Error | `.alert .alert-error` | Error messages |

---

© 2025 AskUI GmbH

