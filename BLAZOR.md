# AskUI Corporate Identity for Blazor

Guide for implementing the AskUI design system in Blazor applications using **BlazorBlueprint** components and **Tailwind CSS**.

## Table of Contents

- [Setup](#setup)
- [Theme (CSS Variables)](#theme-css-variables)
- [Tailwind CSS Integration](#tailwind-css-integration)
- [Component Library (BlazorBlueprint)](#component-library-blazorblueprint)
- [Icons (Lucide)](#icons-lucide)
- [Layout Pattern](#layout-pattern)
- [Component Examples](#component-examples)
- [Dark Mode](#dark-mode)
- [Reference Project](#reference-project)

---

## Setup

### 1. Install NuGet Packages

```bash
dotnet add package BlazorBlueprint.Components
dotnet add package BlazorBlueprint.Icons
```

`BlazorBlueprint.Components` includes `BlazorBlueprint.Primitives` automatically.

### 2. Add Using Directives

In your `_Imports.razor`:

```razor
@using BlazorBlueprint.Components
@using BlazorBlueprint.Components.Button
@using BlazorBlueprint.Components.Card
@using BlazorBlueprint.Components.Input
@using BlazorBlueprint.Components.Select
@using BlazorBlueprint.Components.Dialog
@using BlazorBlueprint.Components.Tabs
@using BlazorBlueprint.Components.Alert
@using BlazorBlueprint.Components.Badge
@using BlazorBlueprint.Components.Label
@using BlazorBlueprint.Components.Textarea
@using BlazorBlueprint.Components.Sidebar
@using BlazorBlueprint.Components.Separator
@using BlazorBlueprint.Components.Popover
@using BlazorBlueprint.Components.DropdownMenu
@using BlazorBlueprint.Components.Avatar
@using BlazorBlueprint.Icons.Lucide.Components
```

### 3. Add CSS References

In your `App.razor` or `index.html` `<head>`:

```html
<!-- 1. AskUI Theme (CSS variables) — load BEFORE BlazorBlueprint -->
<link href="css/theme.css" rel="stylesheet" />

<!-- 2. BlazorBlueprint styles -->
<link href="_content/BlazorBlueprint.Components/blazorblueprint.css" rel="stylesheet" />

<!-- 3. Tailwind CSS (generated) -->
<link href="css/tailwind.css" rel="stylesheet" />

<!-- 4. App-specific overrides (optional) -->
<link href="css/app.css" rel="stylesheet" />
```

**Order matters.** Theme variables must be defined before BlazorBlueprint reads them.

### 4. Add PortalHost

For overlay components (Dialog, Sheet, Popover, Tooltip, Select) to render correctly, add `<PortalHost />` at the end of your root layout:

```razor
@inherits LayoutComponentBase

<div class="min-h-screen bg-background text-foreground">
    @Body
</div>

<PortalHost />
```

---

## Theme (CSS Variables)

Copy the theme file from `assets/theme-blazor.css` into your project's `wwwroot/css/theme.css`.

The theme uses **OKLCH color space** for perceptually uniform colors. This is the same theme used in the reference Blazor project.

Note that `--background` is `#fafafa`, not pure white, and `--ring` is
ink rather than green — green is reserved for actions and pass verdicts.
See [`CORPORATE_IDENTITY.md`](CORPORATE_IDENTITY.md) for the reasoning.

```css
/* assets/theme-blazor.css, reproduced in full. This file is the
   authority; if you edit anything, edit it there. */

/**
 * AskUI Corporate Identity - Blazor Theme (OKLCH)
 *
 * Drop-in theme file for Blazor projects using BlazorBlueprint + Tailwind CSS.
 * Uses OKLCH color space for perceptually uniform colors.
 *
 * Converted from the hex palette in assets/colors.css, which is itself
 * read out of askui.com. If this file and the site disagree, the site
 * is right. See CORPORATE_IDENTITY.md.
 *
 * Usage:
 *   Copy to your project's wwwroot/css/theme.css
 *   Load BEFORE blazorblueprint.css in your App.razor / index.html
 *
 * See BLAZOR.md for full integration guide.
 */

:root {
  /* Core — background is #fafafa, not pure white */
  --background: oklch(0.985 0 89.9);          /* #fafafa */
  --foreground: oklch(0.195 0.002 106.6);     /* #151514 */

  /* Cards & Popovers — same plane as the page; hairlines do the work */
  --card: oklch(0.985 0 89.9);                /* #fafafa */
  --card-foreground: oklch(0.195 0.002 106.6);
  --popover: oklch(0.985 0 89.9);
  --popover-foreground: oklch(0.195 0.002 106.6);

  /* Primary — AskUI Green (#15803d). Also the pass verdict: see the
     "one hue" rule in CORPORATE_IDENTITY.md */
  --primary: oklch(0.527 0.137 150.1);        /* #15803d */
  --primary-hover: oklch(0.461 0.118 150.5);  /* #116a33 */
  --primary-foreground: oklch(1 0 89.9);

  /* Secondary / Muted / Accent — the raised step #f1f1f0 */
  --secondary: oklch(0.958 0.001 106.4);      /* #f1f1f0 */
  --secondary-foreground: oklch(0.195 0.002 106.6);
  --muted: oklch(0.958 0.001 106.4);          /* #f1f1f0 */
  --muted-foreground: oklch(0.544 0.002 145.5); /* #6f706f */
  --body-foreground: oklch(0.366 0.002 145.5);  /* #3e3f3e */
  --accent: oklch(0.958 0.001 106.4);
  --accent-foreground: oklch(0.195 0.002 106.6);

  /* Destructive */
  --destructive: oklch(0.577 0.215 27.3);     /* #dc2626 */
  --destructive-foreground: oklch(1 0 89.9);

  /* Borders & Inputs — the focus ring is INK, not green */
  --border: oklch(0.924 0.003 106.5);         /* #e6e6e4 */
  --border-subtle: oklch(0.952 0.001 106.4);  /* #efefee */
  --input: oklch(0.924 0.003 106.5);
  --ring: oklch(0.195 0.002 106.6);           /* #151514 */

  /* Radius — 6px */
  --radius: 0.375rem;

  /* Evidence scope — dark panels for real run artifacts only */
  --scope: oklch(0.186 0.002 106.6);          /* #131312 */
  --scope-2: oklch(0.217 0.002 106.6);        /* #1a1a19 */
  --scope-line: oklch(0.284 0.004 106.6);     /* #2a2a28 */
  --scope-foreground: oklch(0.878 0.004 106.5); /* #d7d7d4 */
  --scope-muted: oklch(0.615 0.009 106.7);    /* #85857f */

  /* Charts — the neutral ramp plus the one green, so a chart reads as
     part of the page rather than as a separate visual language */
  --chart-1: oklch(0.527 0.137 150.1);        /* green */
  --chart-2: oklch(0.366 0.002 145.5);        /* body */
  --chart-3: oklch(0.544 0.002 145.5);        /* muted */
  --chart-4: oklch(0.695 0.003 128.5);        /* faint */
  --chart-5: oklch(0.461 0.118 150.5);        /* green, deep */

  /* Sidebar */
  --sidebar-width: 16rem;
  --sidebar-width-icon: 3rem;
  --sidebar: oklch(0.958 0.001 106.4);        /* #f1f1f0 */
  --sidebar-foreground: oklch(0.195 0.002 106.6);
  --sidebar-primary: oklch(0.527 0.137 150.1);
  --sidebar-primary-foreground: oklch(1 0 89.9);
  --sidebar-accent: oklch(0.924 0.003 106.5);
  --sidebar-accent-foreground: oklch(0.195 0.002 106.6);
  --sidebar-border: oklch(0.924 0.003 106.5);
  --sidebar-ring: oklch(0.195 0.002 106.6);

  /* Alerts */
  --alert-success: oklch(0.527 0.137 150.1);          /* #15803d */
  --alert-success-foreground: oklch(0.527 0.137 150.1);
  --alert-success-bg: oklch(0.960 0.012 145.5);       /* #edf4ed */
  --alert-danger: oklch(0.577 0.215 27.3);            /* #dc2626 */
  --alert-danger-foreground: oklch(0.577 0.215 27.3);
  --alert-danger-bg: oklch(0.952 0.021 17.5);         /* #fdeaea */
  --alert-warning: oklch(0.555 0.146 49.0);           /* #b45309 */
  --alert-warning-foreground: oklch(0.555 0.146 49.0);
  --alert-warning-bg: oklch(0.963 0.025 75.3);        /* #fdf1e1 */
  --alert-info: oklch(0.467 0.098 251.9);             /* #2c5c8f */
  --alert-info-foreground: oklch(0.467 0.098 251.9);
  --alert-info-bg: oklch(0.962 0.009 247.9);          /* #eef3f8 */
}

/* ============================================
 * DARK MODE
 *
 * Derived from the evidence scope, so a dark UI and a dark artifact
 * panel are the same register. askui.com itself has no dark mode.
 * Activate by adding class="dark" to <html>
 * ============================================ */

.dark {
  --background: oklch(0.186 0.002 106.6);     /* #131312 */
  --foreground: oklch(0.878 0.004 106.5);     /* #d7d7d4 */

  --card: oklch(0.217 0.002 106.6);           /* #1a1a19 */
  --card-foreground: oklch(0.878 0.004 106.5);
  --popover: oklch(0.217 0.002 106.6);
  --popover-foreground: oklch(0.878 0.004 106.5);

  --primary: oklch(0.800 0.182 151.7);        /* #4ade80 */
  --primary-hover: oklch(0.871 0.136 154.4);  /* #86efac */
  --primary-foreground: oklch(0.186 0.002 106.6);

  --secondary: oklch(0.217 0.002 106.6);
  --secondary-foreground: oklch(0.878 0.004 106.5);
  --muted: oklch(0.217 0.002 106.6);
  --muted-foreground: oklch(0.615 0.009 106.7); /* #85857f */
  --body-foreground: oklch(0.769 0.006 106.5);  /* #b4b4b0 */
  --accent: oklch(0.217 0.002 106.6);
  --accent-foreground: oklch(0.878 0.004 106.5);

  --destructive: oklch(0.711 0.166 22.2);     /* #f87171 */
  --destructive-foreground: oklch(0.186 0.002 106.6);

  --border: oklch(0.284 0.004 106.6);         /* #2a2a28 */
  --border-subtle: oklch(0.242 0.003 17.4);   /* #211f1f */
  --input: oklch(0.284 0.004 106.6);
  --ring: oklch(0.878 0.004 106.5);

  --scope: oklch(0.186 0.002 106.6);
  --scope-2: oklch(0.217 0.002 106.6);
  --scope-line: oklch(0.284 0.004 106.6);
  --scope-foreground: oklch(0.878 0.004 106.5);
  --scope-muted: oklch(0.615 0.009 106.7);

  --chart-1: oklch(0.800 0.182 151.7);
  --chart-2: oklch(0.769 0.006 106.5);
  --chart-3: oklch(0.615 0.009 106.7);
  --chart-4: oklch(0.523 0.008 106.7);
  --chart-5: oklch(0.871 0.136 154.4);

  --sidebar: oklch(0.217 0.002 106.6);
  --sidebar-foreground: oklch(0.878 0.004 106.5);
  --sidebar-primary: oklch(0.800 0.182 151.7);
  --sidebar-primary-foreground: oklch(0.186 0.002 106.6);
  --sidebar-accent: oklch(0.284 0.004 106.6);
  --sidebar-accent-foreground: oklch(0.878 0.004 106.5);
  --sidebar-border: oklch(0.284 0.004 106.6);
  --sidebar-ring: oklch(0.878 0.004 106.5);

  --alert-success: oklch(0.800 0.182 151.7);          /* #4ade80 */
  --alert-success-foreground: oklch(0.800 0.182 151.7);
  --alert-success-bg: oklch(0.248 0.026 155.8);       /* #17251c */
  --alert-danger: oklch(0.711 0.166 22.2);            /* #f87171 */
  --alert-danger-foreground: oklch(0.711 0.166 22.2);
  --alert-danger-bg: oklch(0.240 0.027 19.3);         /* #2b1a1a */
  --alert-warning: oklch(0.837 0.164 84.4);           /* #fbbf24 */
  --alert-warning-foreground: oklch(0.837 0.164 84.4);
  --alert-warning-bg: oklch(0.254 0.028 78.0);        /* #2a2113 */
  --alert-info: oklch(0.828 0.101 230.3);             /* #7dd3fc */
  --alert-info-foreground: oklch(0.828 0.101 230.3);
  --alert-info-bg: oklch(0.251 0.024 234.1);          /* #16242c */
}
```

---

## Tailwind CSS Integration

### tailwind.config.js

```javascript
/** @type {import('tailwindcss').Config} */
module.exports = {
  darkMode: ["class"],
  content: [
    './Pages/**/*.{razor,html,cs}',
    './Shared/**/*.{razor,html,cs}',
    './Components/**/*.{razor,html,cs}',
  ],
  theme: {
    extend: {
      fontFamily: {
        sans: "'Inter', ui-sans-serif, system-ui, sans-serif",
      },
      colors: {
        border: "var(--border)",
        input: "var(--input)",
        ring: "var(--ring)",
        background: "var(--background)",
        foreground: "var(--foreground)",
        primary: {
          DEFAULT: "var(--primary)",
          foreground: "var(--primary-foreground)",
        },
        secondary: {
          DEFAULT: "var(--secondary)",
          foreground: "var(--secondary-foreground)",
        },
        destructive: {
          DEFAULT: "var(--destructive)",
          foreground: "var(--destructive-foreground)",
        },
        muted: {
          DEFAULT: "var(--muted)",
          foreground: "var(--muted-foreground)",
        },
        accent: {
          DEFAULT: "var(--accent)",
          foreground: "var(--accent-foreground)",
        },
        popover: {
          DEFAULT: "var(--popover)",
          foreground: "var(--popover-foreground)",
        },
        card: {
          DEFAULT: "var(--card)",
          foreground: "var(--card-foreground)",
        },
      },
      borderRadius: {
        lg: "var(--radius)",
        md: "calc(var(--radius) - 2px)",
        sm: "calc(var(--radius) - 4px)",
      },
    },
  },
  plugins: [],
}
```

### Usage with Tailwind Classes

```razor
<!-- Use semantic color names from the theme -->
<div class="bg-background text-foreground">
    <h1 class="text-3xl font-bold">Heading</h1>
    <p class="text-muted-foreground">Description text</p>
    <div class="border border-border rounded-lg p-4">
        Card-like container using Tailwind utilities
    </div>
</div>
```

---

## Component Library (BlazorBlueprint)

BlazorBlueprint provides 87+ pre-styled components that automatically use the CSS variables from the theme. Key component categories:

| Category | Components |
|----------|-----------|
| **Form** | Button, Input, Textarea, Select, Checkbox, Switch, Radio Group, Date Picker, File Upload |
| **Layout** | Card, Tabs, Accordion, Separator, Sidebar, Breadcrumb, Pagination |
| **Overlay** | Dialog, Sheet, Popover, Tooltip, Dropdown Menu, Context Menu, Toast |
| **Display** | Alert, Badge, Avatar, Data Table, Skeleton, Progress, Spinner |
| **Charts** | Bar, Line, Area, Pie, Radar, Radial |

All components accept a `Class` parameter for additional Tailwind classes.

---

## Icons (Lucide)

BlazorBlueprint includes Lucide icons as Blazor components via the `BlazorBlueprint.Icons` package.

### Usage

```razor
@using BlazorBlueprint.Icons.Lucide.Components

<!-- Basic icon -->
<LucideIcon Name="check" />

<!-- With size -->
<LucideIcon Name="search" Size="16" />

<!-- With CSS class for color -->
<LucideIcon Name="shield-check" Class="h-5 w-5 text-primary" />

<!-- Inside a Button -->
<Button>
    <LucideIcon Name="download" Size="16" />
    Download
</Button>
```

### Common Icons

| Icon | Name | Usage |
|------|------|-------|
| Menu | `menu` | Navigation toggle |
| Close | `x` | Close/dismiss |
| Arrow | `arrow-right` | Links, CTAs |
| Check | `check` | Success, checkboxes |
| Settings | `settings` | Settings |
| Search | `search` | Search |
| User | `user` | Account |
| Shield | `shield-check` | Security/trust |
| Layout | `layout-grid` | App icon |

---

## Layout Pattern

The reference project uses a **sidebar layout** with BlazorBlueprint's Sidebar component.

### MainLayout.razor

```razor
@inherits LayoutComponentBase

<SidebarProvider Variant="SidebarVariant.Inset" HeightClass="h-screen">
    <Sidebar>
        <SidebarHeader>
            <!-- Logo / Workspace selector -->
            <div class="flex items-center gap-2 px-2">
                <div class="flex h-7 w-7 items-center justify-center rounded-md bg-primary text-primary-foreground">
                    <LucideIcon Name="layout-grid" Class="h-4 w-4" />
                </div>
                <span class="text-sm font-semibold">App Name</span>
            </div>
        </SidebarHeader>

        <SidebarContent>
            <SidebarGroup>
                <SidebarGroupLabel>Navigation</SidebarGroupLabel>
                <SidebarGroupContent>
                    <SidebarMenu>
                        <SidebarMenuItem>
                            <SidebarMenuButton Href="/" IsActive="true">
                                <LucideIcon Name="home" Class="h-4 w-4" />
                                <span>Home</span>
                            </SidebarMenuButton>
                        </SidebarMenuItem>
                        <SidebarMenuItem>
                            <SidebarMenuButton Href="/settings">
                                <LucideIcon Name="settings" Class="h-4 w-4" />
                                <span>Settings</span>
                            </SidebarMenuButton>
                        </SidebarMenuItem>
                    </SidebarMenu>
                </SidebarGroupContent>
            </SidebarGroup>
        </SidebarContent>

        <SidebarFooter>
            <!-- User profile -->
        </SidebarFooter>
    </Sidebar>

    <SidebarInset>
        <header class="flex h-[52px] items-center gap-2 border-b px-4">
            <SidebarTrigger />
            <Separator Orientation="Orientation.Vertical" Class="h-4" />
            <span class="text-sm font-medium">Page Title</span>
        </header>

        <main class="flex-1 p-4">
            @Body
        </main>
    </SidebarInset>
</SidebarProvider>

<PortalHost />
```

---

## Component Examples

### Buttons

```razor
<!-- Primary (AskUI Green) -->
<Button>Book a Demo</Button>

<!-- With arrow icon -->
<Button IconPosition="IconPosition.End">
    <ChildContent>Get Started</ChildContent>
    <Icon><LucideIcon Name="arrow-right" Size="16" /></Icon>
</Button>

<!-- Secondary -->
<Button Variant="ButtonVariant.Secondary">Learn More</Button>

<!-- Outline -->
<Button Variant="ButtonVariant.Outline">Cancel</Button>

<!-- Ghost -->
<Button Variant="ButtonVariant.Ghost">View More</Button>

<!-- Destructive -->
<Button Variant="ButtonVariant.Destructive">Delete</Button>

<!-- Sizes -->
<Button Size="ButtonSize.Small">Small</Button>
<Button Size="ButtonSize.Default">Default</Button>
<Button Size="ButtonSize.Large">Large</Button>

<!-- Icon-only -->
<Button Size="ButtonSize.Icon" AriaLabel="Settings">
    <LucideIcon Name="settings" Size="20" />
</Button>

<!-- Loading state -->
<Button Disabled="@isLoading">
    @if (isLoading)
    {
        <LucideIcon Name="loader-2" Size="16" Class="animate-spin" />
        <span>Saving...</span>
    }
    else
    {
        <span>Save</span>
    }
</Button>
```

### Cards

```razor
<!-- Basic card -->
<Card>
    <CardHeader>
        <CardTitle>Vision-Based Detection</CardTitle>
        <CardDescription>No brittle selectors or XPaths. The agent sees the UI like a human.</CardDescription>
    </CardHeader>
    <CardContent>
        <p class="text-sm">Content goes here.</p>
    </CardContent>
</Card>

<!-- Feature card with icon -->
<Card>
    <CardHeader Class="flex flex-row items-center gap-4">
        <div class="flex h-10 w-10 items-center justify-center rounded-lg bg-primary/10 text-primary">
            <LucideIcon Name="shield" Size="20" />
        </div>
        <div>
            <CardTitle>Enterprise Security</CardTitle>
            <CardDescription>ISO 27001 certified with on-premise deployment options.</CardDescription>
        </div>
    </CardHeader>
</Card>

<!-- Stat card -->
<Card>
    <CardHeader Class="flex flex-row items-center justify-between space-y-0 pb-2">
        <CardTitle Class="text-sm font-medium">Total Revenue</CardTitle>
        <LucideIcon Name="dollar-sign" Size="16" Class="text-muted-foreground" />
    </CardHeader>
    <CardContent>
        <div class="text-2xl font-bold">$45,231.89</div>
        <p class="text-xs text-muted-foreground">+20.1% from last month</p>
    </CardContent>
</Card>

<!-- Card with actions -->
<Card>
    <CardHeader>
        <CardTitle>Create Account</CardTitle>
        <CardDescription>Enter your details to sign up</CardDescription>
    </CardHeader>
    <CardContent Class="space-y-4">
        <Field>
            <FieldLabel>Email</FieldLabel>
            <FieldContent><Input Type="InputType.Email" @bind-Value="email" /></FieldContent>
        </Field>
        <Field>
            <FieldLabel>Password</FieldLabel>
            <FieldContent><Input Type="InputType.Password" @bind-Value="password" /></FieldContent>
        </Field>
    </CardContent>
    <CardFooter Class="flex justify-between">
        <Button Variant="ButtonVariant.Outline">Cancel</Button>
        <Button>Sign Up</Button>
    </CardFooter>
</Card>
```

### Badges

```razor
<!-- Primary -->
<Badge>ISO 27001</Badge>

<!-- Secondary -->
<Badge Variant="BadgeVariant.Secondary">Enterprise</Badge>

<!-- Outline -->
<Badge Variant="BadgeVariant.Outline">v2.4.1</Badge>

<!-- Destructive -->
<Badge Variant="BadgeVariant.Destructive">Critical</Badge>
```

### Alerts

```razor
<!-- Success -->
<Alert Variant="AlertVariant.Success">
    <Icon><LucideIcon Name="check-circle" Class="h-4 w-4" /></Icon>
    <ChildContent>
        <AlertTitle>Success!</AlertTitle>
        <AlertDescription>Your changes have been saved.</AlertDescription>
    </ChildContent>
</Alert>

<!-- Info -->
<Alert Variant="AlertVariant.Info">
    <Icon><LucideIcon Name="info" Class="h-4 w-4" /></Icon>
    <ChildContent>
        <AlertTitle>Note</AlertTitle>
        <AlertDescription>This feature requires an Enterprise plan.</AlertDescription>
    </ChildContent>
</Alert>

<!-- Warning -->
<Alert Variant="AlertVariant.Warning">
    <Icon><LucideIcon Name="alert-triangle" Class="h-4 w-4" /></Icon>
    <ChildContent>
        <AlertTitle>Warning</AlertTitle>
        <AlertDescription>Your session will expire in 5 minutes.</AlertDescription>
    </ChildContent>
</Alert>

<!-- Danger -->
<Alert Variant="AlertVariant.Danger" AccentBorder>
    <Icon><LucideIcon Name="circle-x" Class="h-4 w-4" /></Icon>
    <ChildContent>
        <AlertTitle>Error</AlertTitle>
        <AlertDescription>Failed to save changes. Please try again.</AlertDescription>
    </ChildContent>
</Alert>
```

### Forms

```razor
<Card>
    <CardHeader>
        <CardTitle>Contact Us</CardTitle>
        <CardDescription>Fill out the form and we'll get back to you.</CardDescription>
    </CardHeader>
    <CardContent>
        <EditForm Model="@model" OnValidSubmit="HandleSubmit" class="space-y-4">
            <DataAnnotationsValidator />

            <div class="grid grid-cols-2 gap-4">
                <Field>
                    <FieldLabel>First Name</FieldLabel>
                    <FieldContent><Input @bind-Value="model.FirstName" /></FieldContent>
                </Field>
                <Field>
                    <FieldLabel>Last Name</FieldLabel>
                    <FieldContent><Input @bind-Value="model.LastName" /></FieldContent>
                </Field>
            </div>

            <Field>
                <FieldLabel>Work Email</FieldLabel>
                <FieldContent><Input Type="InputType.Email" @bind-Value="model.Email" /></FieldContent>
            </Field>

            <Field>
                <FieldLabel>Message</FieldLabel>
                <FieldContent><Textarea @bind-Value="model.Message" /></FieldContent>
            </Field>

            <Button Type="ButtonType.Submit" Class="w-full">Submit Request</Button>
        </EditForm>
    </CardContent>
</Card>
```

### Dialogs

```razor
<Dialog>
    <DialogTrigger AsChild>
        <Button>Book a Demo</Button>
    </DialogTrigger>
    <DialogContent>
        <DialogHeader>
            <DialogTitle>Book a Demo</DialogTitle>
            <DialogDescription>
                Schedule a personalized demo with our team.
            </DialogDescription>
        </DialogHeader>
        <div class="space-y-4 py-4">
            <Field>
                <FieldLabel>Email</FieldLabel>
                <FieldContent><Input Type="InputType.Email" @bind-Value="email" /></FieldContent>
            </Field>
        </div>
        <DialogFooter>
            <DialogClose AsChild>
                <Button Variant="ButtonVariant.Outline">Cancel</Button>
            </DialogClose>
            <Button>Schedule Demo</Button>
        </DialogFooter>
    </DialogContent>
</Dialog>
```

### Trust Indicators

```razor
<div class="flex flex-wrap justify-center gap-6 rounded-lg bg-muted p-6">
    <div class="flex items-center gap-2 text-sm font-medium">
        <LucideIcon Name="check" Size="18" Class="text-primary" />
        ISO 27001 Certified
    </div>
    <div class="flex items-center gap-2 text-sm font-medium">
        <LucideIcon Name="check" Size="18" Class="text-primary" />
        GDPR Compliant
    </div>
    <div class="flex items-center gap-2 text-sm font-medium">
        <LucideIcon Name="check" Size="18" Class="text-primary" />
        On-Premise Available
    </div>
    <div class="flex items-center gap-2 text-sm font-medium">
        <LucideIcon Name="check" Size="18" Class="text-primary" />
        BYOM Support
    </div>
</div>
```

### Data Table

```razor
<DataTable TData="Feature" Data="@features" Striped Hoverable>
    <Columns>
        <DataTableColumn TData="Feature" Header="Feature" Property="f => f.Name" />
        <DataTableColumn TData="Feature" Header="Starter" Property="f => f.Starter" />
        <DataTableColumn TData="Feature" Header="Pro" Property="f => f.Pro" />
        <DataTableColumn TData="Feature" Header="Enterprise" Property="f => f.Enterprise" />
    </Columns>
</DataTable>
```

### Dropdown Menu

```razor
<DropdownMenu>
    <DropdownMenuTrigger AsChild>
        <Button Variant="ButtonVariant.Outline">
            Actions
            <LucideIcon Name="chevron-down" Size="16" />
        </Button>
    </DropdownMenuTrigger>
    <DropdownMenuContent>
        <DropdownMenuLabel>Actions</DropdownMenuLabel>
        <DropdownMenuSeparator />
        <DropdownMenuItem>
            <LucideIcon Name="edit" Size="16" />
            Edit
        </DropdownMenuItem>
        <DropdownMenuItem>
            <LucideIcon Name="copy" Size="16" />
            Duplicate
        </DropdownMenuItem>
        <DropdownMenuSeparator />
        <DropdownMenuItem Class="text-destructive">
            <LucideIcon Name="trash" Size="16" />
            Delete
        </DropdownMenuItem>
    </DropdownMenuContent>
</DropdownMenu>
```

---

## Dark Mode

Dark mode is supported via the `.dark` CSS class on the `<html>` or `<body>` element.

### Toggle Dark Mode

```razor
@inject IJSRuntime JS

<Button Size="ButtonSize.Icon" Variant="ButtonVariant.Ghost" OnClick="ToggleDarkMode">
    <LucideIcon Name="@(isDark ? "sun" : "moon")" Size="20" />
</Button>

@code {
    private bool isDark = false;

    private async Task ToggleDarkMode()
    {
        isDark = !isDark;
        await JS.InvokeVoidAsync("eval",
            isDark
                ? "document.documentElement.classList.add('dark')"
                : "document.documentElement.classList.remove('dark')");
    }
}
```

All BlazorBlueprint components and Tailwind utilities automatically adapt to dark mode when the CSS variables change.

---

## Reference Project

The Integrated Task Platform (`integrated-task-plattform`) serves as the reference implementation of this design system in Blazor. It demonstrates:

- Full sidebar layout with `SidebarProvider`
- Auth0 integration
- Task module architecture (pluggable task pages)
- BlazorBlueprint component usage throughout
- Tailwind CSS + OKLCH theme variables
- Dark mode support

---

## Quick Mapping: HTML Components to Blazor

| HTML (COMPONENTS.md) | Blazor (BlazorBlueprint) |
|-----------------------|--------------------------|
| `<button class="btn btn-primary">` | `<Button>` |
| `<button class="btn btn-secondary">` | `<Button Variant="ButtonVariant.Secondary">` |
| `<button class="btn btn-outline">` | `<Button Variant="ButtonVariant.Outline">` |
| `<button class="btn btn-ghost">` | `<Button Variant="ButtonVariant.Ghost">` |
| `<button class="btn btn-destructive">` | `<Button Variant="ButtonVariant.Destructive">` |
| `<span class="badge badge-primary">` | `<Badge>` |
| `<span class="badge badge-secondary">` | `<Badge Variant="BadgeVariant.Secondary">` |
| `<div class="card">` | `<Card>` with `<CardHeader>`, `<CardContent>`, `<CardFooter>` |
| `<input class="form-input">` | `<Input @bind-Value="...">` |
| `<select class="form-select">` | `<Select>` |
| `<textarea class="form-input">` | `<Textarea @bind-Value="...">` |
| `<div class="alert alert-success">` | `<Alert Variant="AlertVariant.Success">` |
| `<div class="alert alert-error">` | `<Alert Variant="AlertVariant.Danger">` |
| `<div class="alert alert-info">` | `<Alert Variant="AlertVariant.Info">` |
| `<div class="modal-overlay">` | `<Dialog>` |
| `<table class="table">` | `<DataTable>` |
| Inline SVG icons | `<LucideIcon Name="..." />` |

---

*Based on the Integrated Task Platform reference implementation. Last updated: February 2026*
