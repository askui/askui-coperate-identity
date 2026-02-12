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

```css
:root {
  /* Core */
  --background: oklch(0.99 0 0);
  --foreground: oklch(0.15 0 0);

  /* Primary — AskUI Green (#16a34a) */
  --primary: oklch(0.62 0.19 150);
  --primary-foreground: oklch(1 0 0);

  /* Secondary */
  --secondary: oklch(0.97 0 0);
  --secondary-foreground: oklch(0.15 0 0);

  /* Muted */
  --muted: oklch(0.97 0 0);
  --muted-foreground: oklch(0.55 0 0);

  /* Cards & Popovers */
  --card: oklch(1 0 0);
  --card-foreground: oklch(0.15 0 0);
  --popover: oklch(1 0 0);
  --popover-foreground: oklch(0.15 0 0);

  /* Accent */
  --accent: oklch(0.97 0 0);
  --accent-foreground: oklch(0.15 0 0);

  /* Destructive */
  --destructive: oklch(0.577 0.245 27.325);
  --destructive-foreground: oklch(1 0 0);

  /* Borders & Inputs */
  --border: oklch(0.92 0 0);
  --input: oklch(0.92 0 0);
  --ring: oklch(0.62 0.19 150);

  /* Radius */
  --radius: 0.5rem;

  /* Alerts */
  --alert-success: oklch(0.55 0.20 142);
  --alert-success-foreground: oklch(0.30 0.09 142);
  --alert-success-bg: oklch(0.993 0.003 142);
  --alert-info: oklch(0.50 0.20 255);
  --alert-info-foreground: oklch(0.30 0.10 255);
  --alert-info-bg: oklch(0.993 0.003 255);
  --alert-warning: oklch(0.68 0.18 55);
  --alert-warning-foreground: oklch(0.35 0.10 55);
  --alert-warning-bg: oklch(0.995 0.003 55);
  --alert-danger: oklch(0.55 0.22 27);
  --alert-danger-foreground: oklch(0.30 0.12 27);
  --alert-danger-bg: oklch(0.993 0.003 27);

  /* Sidebar */
  --sidebar-width: 16rem;
  --sidebar-width-icon: 3rem;
  --sidebar: oklch(0.985 0 0);
  --sidebar-foreground: oklch(0.15 0 0);
  --sidebar-primary: oklch(0.62 0.19 150);
  --sidebar-primary-foreground: oklch(1 0 0);
  --sidebar-accent: oklch(0.97 0 0);
  --sidebar-accent-foreground: oklch(0.15 0 0);
  --sidebar-border: oklch(0.92 0 0);
  --sidebar-ring: oklch(0.62 0.19 150);

  /* Charts */
  --chart-1: oklch(0.81 0.1 252);
  --chart-2: oklch(0.62 0.19 260);
  --chart-3: oklch(0.55 0.22 263);
  --chart-4: oklch(0.49 0.22 264);
  --chart-5: oklch(0.42 0.18 266);
}

/* Dark mode */
.dark {
  --background: oklch(0.145 0 0);
  --foreground: oklch(0.985 0 0);

  --card: oklch(0.145 0 0);
  --card-foreground: oklch(0.985 0 0);

  --popover: oklch(0.145 0 0);
  --popover-foreground: oklch(0.985 0 0);

  --primary: oklch(0.65 0.20 150);
  --primary-foreground: oklch(0.1 0 0);

  --secondary: oklch(0.269 0 0);
  --secondary-foreground: oklch(0.985 0 0);

  --muted: oklch(0.269 0 0);
  --muted-foreground: oklch(0.708 0 0);

  --accent: oklch(0.269 0 0);
  --accent-foreground: oklch(0.985 0 0);

  --destructive: oklch(0.396 0.141 25.723);
  --destructive-foreground: oklch(0.985 0 0);

  --border: oklch(0.269 0 0);
  --input: oklch(0.269 0 0);
  --ring: oklch(0.65 0.20 150);

  --sidebar: oklch(0.205 0 0);
  --sidebar-foreground: oklch(0.985 0 0);
  --sidebar-primary: oklch(0.65 0.20 150);
  --sidebar-primary-foreground: oklch(0.1 0 0);
  --sidebar-accent: oklch(0.269 0 0);
  --sidebar-accent-foreground: oklch(0.985 0 0);
  --sidebar-border: oklch(0.269 0 0);
  --sidebar-ring: oklch(0.65 0.20 150);

  --alert-success: oklch(0.60 0.18 142);
  --alert-success-foreground: oklch(0.90 0.06 142);
  --alert-success-bg: oklch(0.18 0.008 142);
  --alert-info: oklch(0.55 0.18 255);
  --alert-info-foreground: oklch(0.90 0.05 255);
  --alert-info-bg: oklch(0.18 0.008 255);
  --alert-warning: oklch(0.65 0.16 55);
  --alert-warning-foreground: oklch(0.92 0.06 55);
  --alert-warning-bg: oklch(0.19 0.008 55);
  --alert-danger: oklch(0.55 0.20 27);
  --alert-danger-foreground: oklch(0.90 0.06 27);
  --alert-danger-bg: oklch(0.18 0.008 27);

  --chart-1: oklch(0.488 0.243 264.376);
  --chart-2: oklch(0.696 0.17 162.48);
  --chart-3: oklch(0.769 0.188 70.08);
  --chart-4: oklch(0.627 0.265 303.9);
  --chart-5: oklch(0.645 0.246 16.439);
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
