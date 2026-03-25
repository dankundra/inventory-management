---
name: saas-redesign
description: Redesign a Vue 3 application's UI into a modern SaaS-style interface with a vertical navigation sidebar, consistent spacing, and a polished professional look. Use when the user asks to redesign the UI, convert top nav to sidebar, modernize the interface, or make it look like a SaaS product.
argument-hint: [optional: accent color hex, e.g. #2563eb]
---

# SaaS UI Redesign Skill

You are redesigning this Vue 3 application into a modern, polished SaaS-style interface. The primary structural change is replacing the horizontal top navigation bar with a collapsible vertical sidebar on the left. All work on `.vue` files MUST be delegated to the `vue-expert` subagent.

## Design Goals

- **Layout**: Fixed vertical sidebar (left) + scrollable content area (right)
- **Sidebar width**: 240px expanded, 64px collapsed (icon-only mode)
- **Accent color**: $ARGUMENTS (default `#2563eb` if not provided)
- **Look**: Clean, tight spacing, professional — similar to Linear, Vercel, or Notion

---

## Step 1 — Audit the Current App

Read these files before writing any code:
- `client/src/App.vue` — current layout, nav links, global styles
- `client/src/components/FilterBar.vue` — filter bar markup and styles
- `client/src/components/ProfileMenu.vue` — profile/avatar markup
- `client/src/components/LanguageSwitcher.vue` — language switcher markup
- `client/src/main.js` — router routes (to get nav labels and paths)

---

## Step 2 — Plan the New Layout

The new shell layout (in `App.vue`) must use this structure:

```
┌─────────────────────────────────────────────────────┐
│  sidebar (fixed, 240px)  │  main area (flex: 1)      │
│                          │  ┌─────────────────────┐  │
│  [logo / brand]          │  │  top bar (optional) │  │
│                          │  │  filter bar         │  │
│  [nav links w/ icons]    │  │  <router-view>      │  │
│                          │  └─────────────────────┘  │
│  [bottom: profile +      │                           │
│   language + collapse]   │                           │
└─────────────────────────────────────────────────────┘
```

**Key layout rules:**
- `body` and `.app`: `display: flex; flex-direction: row; height: 100vh; overflow: hidden`
- Sidebar: `position: fixed; left: 0; top: 0; height: 100vh; width: 240px; overflow-y: auto`
- Content area: `margin-left: 240px; flex: 1; height: 100vh; overflow-y: auto; display: flex; flex-direction: column`
- FilterBar: moves to the top of the content area (sticky within the scroll container, not the viewport)
- `<router-view>` renders below the FilterBar inside a padded `<main>`

---

## Step 3 — Sidebar Design Spec

### Colors (dark sidebar variant)
```css
--sidebar-bg:       #0f172a;   /* slate-900 */
--sidebar-border:   #1e293b;   /* slate-800 */
--sidebar-text:     #94a3b8;   /* slate-400 */
--sidebar-text-hover: #f1f5f9; /* slate-100 */
--sidebar-active-bg: #1e293b;  /* slate-800 */
--sidebar-active-text: #f8fafc;
--sidebar-active-accent: var(--accent);  /* left border */
```

### Sidebar sections (top to bottom)
1. **Brand block** (top, 64px tall): logo icon + app name + subtitle
2. **Nav links** (flex: 1, scrollable): icon + label for each route
3. **Divider**
4. **Bottom utility area**: LanguageSwitcher, ProfileMenu, collapse toggle

### Nav link anatomy
```html
<router-link to="/..." class="nav-link" :class="{ active: isActive }">
  <span class="nav-icon"><!-- SVG icon --></span>
  <span class="nav-label">Label</span>
</router-link>
```

```css
.nav-link {
  display: flex;
  align-items: center;
  gap: 10px;
  padding: 9px 16px;
  border-radius: 7px;
  margin: 2px 8px;
  font-size: 0.875rem;
  font-weight: 500;
  color: var(--sidebar-text);
  text-decoration: none;
  transition: background 0.15s, color 0.15s;
}
.nav-link:hover {
  background: var(--sidebar-active-bg);
  color: var(--sidebar-text-hover);
}
.nav-link.active {
  background: var(--sidebar-active-bg);
  color: var(--sidebar-active-text);
  border-left: 3px solid var(--accent);
  padding-left: 13px;  /* compensate for border */
}
```

### SVG Icons to use (inline, 18×18, stroke-based)
Use simple, recognizable icons from Heroicons (outline style). Map each route:

| Route | Icon suggestion |
|-------|----------------|
| `/` Dashboard | grid / squares-2×2 |
| `/inventory` | cube / archive-box |
| `/orders` | clipboard-document-list |
| `/spending` | banknotes / currency-dollar |
| `/demand` | chart-bar / arrow-trending-up |
| `/reports` | document-chart-bar |

Inline the SVG directly — no icon library import needed. Use `stroke="currentColor" stroke-width="1.5" fill="none"`.

### Collapse toggle
- Button at the bottom of sidebar: `←` when expanded, `→` when collapsed
- On collapse, hide `.nav-label` and `.brand-text`, set sidebar width to 64px
- Use a ref: `const collapsed = ref(false)`
- Add a CSS class `.sidebar-collapsed` to the sidebar element and style accordingly

---

## Step 4 — FilterBar Placement

- Move FilterBar from the global sticky-top position into the content area
- It should be sticky at the top of the `.content-area` scroll container:
  ```css
  .filter-bar-wrapper {
    position: sticky;
    top: 0;
    z-index: 50;
    background: #f8fafc;
    border-bottom: 1px solid #e2e8f0;
    padding: 10px 24px;
  }
  ```
- Update `FilterBar.vue` styles if it had `position: sticky; top: 0` anchored to the viewport — it now anchors to the scroll container

---

## Step 5 — Content Area & Main Styles

Update global styles in `App.vue`:

```css
/* Layout shell */
.app {
  display: flex;
  flex-direction: row;
  height: 100vh;
  overflow: hidden;
  background: #f8fafc;
}

.sidebar { /* see Step 3 */ }

.content-area {
  margin-left: 240px;  /* matches sidebar width */
  flex: 1;
  height: 100vh;
  overflow-y: auto;
  display: flex;
  flex-direction: column;
  transition: margin-left 0.2s ease;
}

.content-area.sidebar-collapsed {
  margin-left: 64px;
}

.main-content {
  flex: 1;
  padding: 24px 28px;
  max-width: 1400px;
  width: 100%;
}
```

**Preserve all existing global utility classes** (`.card`, `.badge`, `.stat-card`, `.table`, etc.) — only change the layout shell.

---

## Step 6 — ProfileMenu & LanguageSwitcher in Sidebar

Move both components into the sidebar bottom section. They should render vertically stacked:

```html
<div class="sidebar-bottom">
  <LanguageSwitcher />
  <ProfileMenu @show-profile-details="..." @show-tasks="..." />
  <button class="collapse-btn" @click="collapsed = !collapsed">
    <!-- arrow icon -->
  </button>
</div>
```

ProfileMenu and LanguageSwitcher may need minor style tweaks to fit the dark sidebar — pass a `dark` prop or use CSS overrides via the sidebar context if needed. Do not refactor their internal logic.

---

## Step 7 — Implementation Order

Delegate ALL `.vue` file changes to `vue-expert`. Work in this order:

1. **`App.vue`** — restructure template into sidebar + content-area layout; update global CSS
2. **`FilterBar.vue`** — remove its own sticky positioning (now handled by parent wrapper)
3. **`ProfileMenu.vue`** — tweak styles to render cleanly on dark sidebar background
4. **`LanguageSwitcher.vue`** — same as above
5. **Spot-check** one view file (e.g. `Dashboard.vue`) — ensure page header padding and card spacing looks correct in the new wider content area

---

## Step 8 — Quality Checks

After changes are applied:

1. All 6 routes still navigate correctly
2. Active route is highlighted in sidebar
3. FilterBar is visible and functional on all pages
4. Modals still appear correctly (z-index above sidebar: use `z-index: 200+`)
5. Collapsed sidebar works and content area shifts accordingly
6. No layout overflow or broken scrolling
7. ProfileMenu and LanguageSwitcher are accessible in the sidebar

---

## Design Tokens Reference

```css
:root {
  --accent:        #2563eb;   /* override with $ARGUMENTS if provided */
  --accent-light:  #eff6ff;
  --sidebar-width: 240px;
  --sidebar-collapsed-width: 64px;
  --content-bg:    #f8fafc;
  --card-bg:       #ffffff;
  --border:        #e2e8f0;
  --text-primary:  #0f172a;
  --text-secondary:#64748b;
  --text-muted:    #94a3b8;
  --radius-sm:     6px;
  --radius-md:     10px;
  --radius-lg:     14px;
  --shadow-sm:     0 1px 3px rgba(0,0,0,0.06);
  --shadow-md:     0 4px 12px rgba(0,0,0,0.08);
}
```

Apply these tokens to both the new sidebar styles and any updated global styles in `App.vue`.
