# INSTRUCTION — Update Scroll Behavior and Filter Typography

Please modify the existing `index.html` file according to the requirements below.

## Main Goal

Change the page layout so that the overall dashboard stays fixed within one browser viewport.

Only the middle **Recommended Templates** card list should be scrollable.

The left **Filter Templates** panel and the right **Template Overview** panel should remain fixed and fully visible on the page without requiring page-level scrolling.

---

## Current Problem

At the moment, the whole page scrolls vertically. When scrolling down:

- The left **Filter Templates** panel moves out of view.
- The right **Template Overview** panel also scrolls with the page.
- This makes the page feel less like a dashboard and more like a long document.

I want this page to behave more like a B2B dashboard:

- Sidebar stays fixed.
- Header stays visible at the top of the main content.
- Filter panel stays visible.
- Template overview stays visible.
- Only the template card list scrolls.

---

## Required Layout Behavior

Please update the layout to follow this behavior:

```text
Viewport
├── Fixed left sidebar
└── Main dashboard area
    ├── Header / Search area
    └── Content area
        ├── Filter Templates panel: fixed height, not scrollable
        ├── Recommended Templates list: scrollable
        └── Template Overview panel: fixed height, not scrollable
```

### Important

Only this section should scroll:

```text
Recommended Templates
template cards list
```

The browser page itself should ideally not scroll vertically.

Use CSS like:

```css
html, body {
  height: 100%;
  overflow: hidden;
}
```

Then create an internal scroll container for the template cards:

```css
.template-list-scroll {
  overflow-y: auto;
  max-height: calc(100vh - [header height and margins]);
}
```

You can choose the exact class names based on the current code.

---

## Recommended CSS Strategy

Please adjust the current layout with a structure similar to this:

```css
.app {
  height: 100vh;
  display: flex;
  overflow: hidden;
}

.sidebar {
  height: 100vh;
  flex-shrink: 0;
}

.main {
  height: 100vh;
  flex: 1;
  overflow: hidden;
  display: flex;
  flex-direction: column;
}

.header {
  flex-shrink: 0;
}

.dashboard-content {
  flex: 1;
  min-height: 0;
  display: grid;
  grid-template-columns: 300px minmax(520px, 560px) 320px;
  gap: 24px;
  overflow: hidden;
}

.filter-panel {
  height: 100%;
  overflow: hidden;
}

.template-column {
  height: 100%;
  min-height: 0;
  display: flex;
  flex-direction: column;
}

.template-list {
  flex: 1;
  min-height: 0;
  overflow-y: auto;
  padding-right: 4px;
}

.detail-panel {
  height: 100%;
  overflow: hidden;
}
```

The exact values can be adjusted to fit the existing design.

---

## Make Filter Templates Fit in One View

The **Filter Templates** panel should be fully visible in the viewport.

Please reduce the spacing and typography slightly if needed.

Suggested adjustments:

```css
.filter-panel {
  padding: 20px 22px;
}

.filter-group {
  margin-top: 22px;
}

.filter-option {
  margin: 10px 0;
  font-size: 14px;
}

.filter-title {
  font-size: 14px;
  margin-bottom: 12px;
}

.apply-button {
  margin-top: 22px;
}
```

The goal is to keep all sections visible:

- Campaign Goal
- Audience Type
- Event Duration
- Setup Difficulty
- Apply Filters button
- Showing 7 templates text

Do not make the filter panel scroll internally unless absolutely necessary.

---

## Make Template Overview Fit in One View

The **Template Overview** panel should also be fully visible in the viewport.

Please reduce image size, spacing, and text size if needed.

Suggested image size:

```css
.detail-preview-image {
  width: 120px;
  height: 170px;
  object-fit: cover;
}
```

Keep the simplified content only:

```text
Template Overview

[Preview image]

[Match pill]

Template name

Goal
Audience

Best For
Short description

Duration
Difficulty
Region

Key Strengths

Use This Template
Preview Full Template
```

Do not add long descriptions, limitations, gameplay components, or included components.

---

## Recommended Templates Scroll Area

The middle card list should be the only scrollable section.

The heading should remain fixed at the top of the middle column:

```text
Recommended Templates    7 results
```

Only the card area below the heading should scroll.

Suggested structure:

```html
<section class="template-column">
  <div class="template-column-header">
    <h2>Recommended Templates</h2>
    <span>7 results</span>
  </div>

  <div class="template-list">
    <!-- cards scroll here -->
  </div>
</section>
```

Suggested CSS:

```css
.template-column {
  display: flex;
  flex-direction: column;
  min-height: 0;
}

.template-column-header {
  flex-shrink: 0;
}

.template-list {
  flex: 1;
  min-height: 0;
  overflow-y: auto;
}
```

---

## Filter Section Title Typography Change

Please update the filter group titles from all caps to title case.

Change:

```text
CAMPAIGN GOAL
AUDIENCE TYPE
EVENT DURATION
SETUP DIFFICULTY
```

To:

```text
Campaign Goal
Audience Type
Event Duration
Setup Difficulty
```

Important:

- Do not use `text-transform: uppercase`.
- Remove or override any CSS that forces uppercase text.
- The group titles should appear in first-letter uppercase / title case.
- Keep the same hierarchy and bold weight, but make it visually less aggressive.

Suggested CSS:

```css
.filter-group-title {
  text-transform: none;
  font-size: 15px;
  font-weight: 700;
  letter-spacing: 0;
}
```

---

## Visual Consistency

Please preserve the current visual design as much as possible:

- Keep the dark TikTok LIVE sidebar.
- Keep the imported `tiktok-live-logo.png`.
- Keep the imported `avatar.png`.
- Keep the blue selected state for the active template card.
- Keep the current card design.
- Keep the current filter design.
- Keep the current right panel visual style.

Only modify layout behavior, spacing, and the filter section title typography.

---

## Interaction Requirements to Preserve

Do not break the current interactions:

- Search still works.
- Filters still work after clicking Apply Filters.
- Reset still clears filters and search.
- Clicking a template card still updates Template Overview.
- Use Template still shows the toast.
- Preview Full Template modal still works.
- The visible result count still updates.

---

## Final Expected Result

After the update:

1. The page itself should no longer scroll vertically.
2. The sidebar should stay fixed.
3. The header should stay visible.
4. The **Filter Templates** panel should stay visible and complete.
5. The **Template Overview** panel should stay visible and complete.
6. Only the middle **Recommended Templates** cards list should scroll.
7. Filter group titles should display as:
   - Campaign Goal
   - Audience Type
   - Event Duration
   - Setup Difficulty

Please update `index.html` directly.
