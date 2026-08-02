# AskUI Icon Library

AskUI uses **[Lucide Icons](https://lucide.dev)** as the official icon library.

## Why Lucide?

- ✅ 1,400+ icons
- ✅ Consistent 24x24 design
- ✅ MIT licensed
- ✅ Lightweight SVG icons
- ✅ React, Vue, and vanilla JS support
- ✅ Tree-shakeable

## Installation

### NPM
```bash
npm install lucide-react
# or
npm install lucide-vue-next
# or
npm install lucide
```

### CDN
```html
<script src="https://unpkg.com/lucide@latest"></script>
```

## Usage

### React
```jsx
import { Search, Menu, X, ChevronDown, Check } from 'lucide-react';

function App() {
  return (
    <button>
      <Search size={20} />
      Search
    </button>
  );
}
```

### Vue
```vue
<template>
  <Search :size="20" />
</template>

<script setup>
import { Search } from 'lucide-vue-next';
</script>
```

### Vanilla JS / CDN
```html
<i data-lucide="search"></i>
<i data-lucide="menu"></i>
<i data-lucide="x"></i>

<script>
  lucide.createIcons();
</script>
```

### Blazor (BlazorBlueprint)

```bash
dotnet add package BlazorBlueprint.Icons
```

```razor
@using BlazorBlueprint.Icons.Lucide.Components

<!-- Basic icon -->
<LucideIcon Name="search" />

<!-- With explicit size -->
<LucideIcon Name="check" Size="16" />

<!-- With Tailwind CSS classes -->
<LucideIcon Name="shield-check" Class="h-5 w-5 text-primary" />

<!-- Inside a BlazorBlueprint Button -->
<Button>
    <LucideIcon Name="download" Size="16" />
    Download
</Button>

<!-- Icon-only button -->
<Button Size="ButtonSize.Icon" AriaLabel="Settings">
    <LucideIcon Name="settings" Size="20" />
</Button>
```

See [`BLAZOR.md`](BLAZOR.md) for the complete Blazor integration guide.

### Direct SVG
```html
<svg xmlns="http://www.w3.org/2000/svg" width="24" height="24" viewBox="0 0 24 24"
     fill="none" stroke="currentColor" stroke-width="2"
     stroke-linecap="round" stroke-linejoin="round">
  <circle cx="11" cy="11" r="8"/>
  <path d="m21 21-4.3-4.3"/>
</svg>
```

## Styling

### CSS Classes
```css
.icon {
  width: 24px;
  height: 24px;
  stroke: currentColor;
}

.icon-sm { width: 16px; height: 16px; }
.icon-md { width: 24px; height: 24px; }
.icon-lg { width: 32px; height: 32px; }
```

### With AskUI Colors
```css
.icon-primary { color: #15803d; }
.icon-muted { color: #6B7280; }
.icon-dark { color: #111827; }
```

## Commonly Used Icons

| Icon | Name | Usage |
|------|------|-------|
| ☰ | `menu` | Navigation |
| ✕ | `x` | Close/dismiss |
| → | `arrow-right` | Links, CTAs |
| ✓ | `check` | Success, checkboxes |
| ⚙ | `settings` | Settings |
| 🔍 | `search` | Search |
| 👤 | `user` | Account |
| 📧 | `mail` | Email |
| 🔔 | `bell` | Notifications |
| ⬇ | `chevron-down` | Dropdowns |

## Resources

- 📖 [Lucide Documentation](https://lucide.dev/guide/)
- 🔍 [Icon Search](https://lucide.dev/icons/)
- 📦 [GitHub Repository](https://github.com/lucide-icons/lucide)
