# README — Vibe Coding Brief for Claude Code

## Project Name

**TikTok LIVE Campaign Template Finder**

## Task

Create a fully interactive single-page web prototype named:

```text
index.html
```

The prototype should be built with:

```text
HTML + CSS + Vanilla JavaScript
```

Do not use React, Vue, Tailwind, Bootstrap, external CDNs, or any framework.  
Everything should be contained inside one `index.html` file.

The final page should work by directly opening `index.html` in a browser.

---

## Important Reference Images

The folder contains a subfolder:

```text
image-reference/
```

Inside this folder, there are 9 image files:

```text
img-template-1.png
img-template-2.png
img-template-3.png
img-template-4.png
img-template-5.png
img-template-6.png
img-template-7.png
redesign-ui-page.png
campaign-template-cards.png
```

### How to use them

#### 1. `redesign-ui-page.png`

Use this as the **primary visual reference** for the full page layout.

The generated `index.html` should visually match this image as closely as possible:

- Left dark sidebar
- White main canvas
- Top title and search area
- Left filter panel
- Middle template card list
- Right template overview panel
- Rounded cards
- Blue active state
- Clean B2B dashboard style
- Spacious layout

This image defines the overall layout, spacing, visual hierarchy, and UI style.

#### 2. `campaign-template-cards.png`

Use this as the **primary visual reference** for the template card components.

The generated template cards should visually match the cards in this image:

- Image on the left
- Title and description on the right
- Duration and Difficulty small info boxes
- Match percentage near the bottom
- Blue progress bar
- Use Template button
- Selected card uses blue outline
- Non-selected cards use light grey border

#### 3. `img-template-1.png` to `img-template-7.png`

Use these as the actual template preview images inside each card and the right detail panel.

Do not recreate or redraw these template preview images.  
Use them directly from the folder.

Example image path:

```html
<img src="image-reference/img-template-1.png">
```

---

## Product Context

This is a TikTok LIVE campaign configuration tool.

Campaign operators need to choose one template from a small library of campaign templates.  
The purpose of the page is to help them quickly find the most suitable template based on:

- Campaign Goal
- Audience Type
- Event Duration
- Setup Difficulty
- Search keyword

The page is not just a static gallery. It must support real interaction.

---

## Required Page Layout

The page should follow this structure:

```text
┌─────────────────────────────────────────────────────────────────────┐
│ Left Sidebar │ Main Content                                         │
│              │                                                     │
│              │ Header / Search                                     │
│              │                                                     │
│              │ Filter Panel │ Template Cards │ Template Overview   │
│              │              │                │                     │
└─────────────────────────────────────────────────────────────────────┘
```

Recommended approximate widths:

```css
Sidebar: 260px
Filter Panel: 300px
Template Card Column: 560px
Template Overview Panel: 320px
```

The design should be optimized for a desktop screen.

---

## Visual Style

### Font

Use a system sans-serif font stack:

```css
font-family: Inter, -apple-system, BlinkMacSystemFont, "Segoe UI", sans-serif;
```

### Colors

Use these colors as a guide:

```css
--primary-blue: #0b63ff;
--primary-blue-dark: #0052e6;
--dark-sidebar: #020818;
--text-main: #111827;
--text-secondary: #6b7280;
--border: #d9dde7;
--border-light: #eef0f4;
--panel-bg: #ffffff;
--page-bg: #f7f8fb;
--success: #19a957;
```

### General UI Rules

- Use rounded corners.
- Use thin borders.
- Use subtle shadows.
- Avoid heavy gradients in the main content area.
- Keep the visual style close to the provided reference images.
- The interface should feel like a polished SaaS / B2B dashboard.

---

## Sidebar Requirements

The left sidebar should visually match `redesign-ui-page.png`.

### Content

Top logo area:

```text
TikTok LIVE
Campaign Center
```

Navigation items:

```text
Dashboard
Campaigns
Data Center
Setting
```

Active navigation item:

```text
Campaigns
```

Bottom user block:

```text
Aisha Al-Khaled
MENA Operator
```

The avatar can be a circular gradient placeholder or initials.

### Sidebar Style

```css
background: #020818;
color: white;
```

Inactive nav items:

```css
color: rgba(255, 255, 255, 0.58);
```

Active nav item:

```css
background: #0b63ff;
color: white;
border-radius: 12px;
```

---

## Header Requirements

Top main content should include:

Breadcrumb:

```text
Campaigns / Templates
```

Page title:

```text
Campaign Template Finder
```

Subtitle:

```text
Select your campaign goal and gameplay needs.
We'll recommend the most suitable LIVE campaign templates for fast setup.
```

Search input on the right:

```text
Search template name or keyword
```

The search input must work interactively.

---

## Filter Panel Requirements

Create a white rounded card titled:

```text
Filter Templates
```

Add a Reset text button on the right side of the title row.

### Filter Groups

Use checkboxes for all filters.

```text
Campaign Goal
[ ] Boost Revenue            2
[ ] Increase Engagement      2
[ ] Grow New Anchor          1
[ ] Improve Retention        1
[ ] Seasonal Event           1

Audience Type
[ ] New Anchors              1
[ ] Experienced Anchors      3
[ ] Mass Audience            2
[ ] Low-Active Users         1

Event Duration
[ ] 1-3 Days                 1
[ ] 4-7 Days                 3
[ ] 7-14 Days                2
[ ] 2 Weeks +                1

Setup Difficulty
[ ] Easy                     3
[ ] Medium                   3
[ ] Hard                     1
```

Bottom button:

```text
Apply Filters
```

Footer text:

```text
Showing 7 templates
```

When filtered, update this text dynamically:

```text
Showing 3 templates
```

or

```text
Showing 0 templates
```

### Filter Logic

Filters should not apply until the user clicks **Apply Filters**.

Logic:

- Inside the same group, use OR logic.
- Across different groups, use AND logic.

Example:

```text
Goal = Boost Revenue OR Increase Engagement
Audience = Experienced Anchors
Duration = 4-7 Days
```

Means:

```text
(Boost Revenue OR Increase Engagement)
AND Experienced Anchors
AND 4-7 Days
```

### Reset Behavior

When the user clicks **Reset**:

- Clear all checkboxes.
- Clear search input.
- Show all 7 templates.
- Select the highest match template by default.

---

## Template Card Column Requirements

Create a section title:

```text
Recommended Templates
```

Add a small pill that dynamically shows:

```text
7 results
```

After filtering, update to:

```text
3 results
```

### Card Visual Design

Use `campaign-template-cards.png` as the visual reference.

Each card should include:

```text
[Template preview image]

Template Name

Description

Duration
4-7 Days

Difficulty
Easy

92% Match

[blue progress bar]

[Best Match pill] // only for the highest visible match template

[Use Template button]
```

### Card Image Style

```css
width: 110px;
height: 180px;
object-fit: cover;
border-radius: 10px;
```

### Card State

Default state:

```css
border: 1px solid #d9dde7;
```

Selected state:

```css
border: 2px solid #0b63ff;
```

The selected card should be the highest match visible template by default.

### Card Interaction

- Clicking a card selects it.
- Selected card updates the right Template Overview panel.
- Clicking the **Use Template** button shows a toast message.
- The card should not navigate away.

Toast text:

```text
[Template Name] selected. Continue to campaign setup.
```

---

## Template Overview Panel Requirements

Use `redesign-ui-page.png` as the reference for the right panel placement and overall look.

This panel must use a simplified content structure.

Panel title:

```text
Template Overview
```

Close icon:

```text
×
```

The close icon can be decorative. It does not need to actually close the panel.

### Detail Panel Content

For the selected template, show:

```text
[Template image]

[92% Match pill]

Revenue Boost Mission Template

Boost Revenue
Experienced Anchors

Best For
Best for short-term campaigns that aim to increase gifting revenue through anchor motivation.

Duration        4-7 Days
Difficulty      Easy
Region          Global, MENA, SEA

Key Strengths
✓ Fast setup
✓ Clear revenue goal
✓ Strong anchor motivation

[Use This Template]

Preview Full Template
```

### Important

Keep this panel simple and short.

Do not include:

- Included Components
- Gameplay Components
- Long descriptions
- Limitations
- Too many icons
- Long paragraphs

The panel should support quick decision-making, not deep reading.

---

## Template Data

Use this exact data in JavaScript.

```js
const templates = [
  {
    id: 1,
    image: "image-reference/img-template-1.png",
    name: "Revenue Boost Mission Template",
    goal: "Boost Revenue",
    audience: "Experienced Anchors",
    duration: "4-7 Days",
    difficulty: "Easy",
    regions: ["Global", "MENA", "SEA"],
    matchScore: 92,
    bestFor: "Best for short-term campaigns that aim to increase gifting revenue through anchor motivation.",
    description:
      "A short-term campaign template designed to motivate experienced anchors to complete revenue-focused missions and compete for ranking rewards.",
    strengths: [
      "Fast setup",
      "Clear revenue goal",
      "Strong anchor motivation"
    ],
    keywords: [
      "revenue",
      "boost",
      "gifting",
      "mission",
      "anchor motivation",
      "ranking",
      "short-term campaign"
    ]
  },
  {
    id: 2,
    image: "image-reference/img-template-2.png",
    name: "Engagement Surge Template",
    goal: "Increase Engagement",
    audience: "Mass Audience",
    duration: "4-7 Days",
    difficulty: "Medium",
    regions: ["Global", "LATAM", "SEA"],
    matchScore: 86,
    bestFor: "Best for campaigns that need higher audience participation and more active live interaction.",
    description:
      "A short-term campaign template designed to increase audience participation through interactive tasks, live ranking moments, and simple reward-driven actions.",
    strengths: [
      "Broad audience participation",
      "Simple interaction flow",
      "Good for community activity"
    ],
    keywords: [
      "engagement",
      "audience",
      "interaction",
      "participation",
      "community",
      "activity"
    ]
  },
  {
    id: 3,
    image: "image-reference/img-template-3.png",
    name: "Creator Ranking Template",
    goal: "Boost Revenue",
    audience: "Experienced Anchors",
    duration: "1-3 Days",
    difficulty: "Easy",
    regions: ["Global", "MENA", "LATAM"],
    matchScore: 84,
    bestFor: "Best for quick ranking events that highlight top creators and encourage short-term performance growth.",
    description:
      "A fast-paced ranking campaign template designed to highlight top-performing anchors and encourage competitive participation within a short event period.",
    strengths: [
      "Fast to launch",
      "Clear ranking goal",
      "Strong exposure incentive"
    ],
    keywords: [
      "creator ranking",
      "flash campaign",
      "revenue",
      "exposure",
      "short-term",
      "top creators"
    ]
  },
  {
    id: 4,
    image: "image-reference/img-template-4.png",
    name: "Seasonal Festival Template",
    goal: "Seasonal Event",
    audience: "Mass Audience",
    duration: "7-14 Days",
    difficulty: "Medium",
    regions: ["Global", "SEA", "MENA"],
    matchScore: 81,
    bestFor: "Best for holiday events, seasonal celebrations, and large-scale themed campaign moments.",
    description:
      "A themed campaign template designed for holiday events, seasonal celebrations, and large-scale audience participation with a clear festive atmosphere.",
    strengths: [
      "Strong visual theme",
      "Easy to promote",
      "Suitable for mass events"
    ],
    keywords: [
      "seasonal",
      "festival",
      "holiday",
      "celebration",
      "themed campaign",
      "mass audience"
    ]
  },
  {
    id: 5,
    image: "image-reference/img-template-5.png",
    name: "New Anchor Growth Template",
    goal: "Grow New Anchor",
    audience: "New Anchors",
    duration: "7-14 Days",
    difficulty: "Easy",
    regions: ["MENA", "USCA", "EU"],
    matchScore: 79,
    bestFor: "Best for activating newly onboarded anchors and helping them gain early exposure.",
    description:
      "A beginner-friendly campaign template designed to help new anchors complete starter goals, gain early exposure, and build confidence through guided participation.",
    strengths: [
      "Clear onboarding purpose",
      "Low setup complexity",
      "Good for early-stage growth"
    ],
    keywords: [
      "new anchor",
      "growth",
      "activation",
      "beginner",
      "onboarding",
      "exposure"
    ]
  },
  {
    id: 6,
    image: "image-reference/img-template-6.png",
    name: "Retention Loop Template",
    goal: "Improve Retention",
    audience: "Low-Active Users",
    duration: "2 Weeks +",
    difficulty: "Medium",
    regions: ["Global", "EU", "USCA"],
    matchScore: 77,
    bestFor: "Best for bringing low-active users back through repeated participation and progressive goals.",
    description:
      "A longer campaign template designed to bring low-active users back through repeated participation, progressive goals, and continuous activity reminders.",
    strengths: [
      "Good for longer campaigns",
      "Encourages repeat visits",
      "Useful for reactivation"
    ],
    keywords: [
      "retention",
      "repeat participation",
      "low-active users",
      "long-term",
      "return visits",
      "reactivation"
    ]
  },
  {
    id: 7,
    image: "image-reference/img-template-7.png",
    name: "Team Battle Challenge Template",
    goal: "Increase Engagement",
    audience: "Experienced Anchors",
    duration: "4-7 Days",
    difficulty: "Hard",
    regions: ["Global", "SEA", "LATAM"],
    matchScore: 74,
    bestFor: "Best for competitive campaigns that use team-based participation to drive stronger engagement.",
    description:
      "A competitive campaign template designed to drive stronger engagement by grouping experienced anchors into teams and encouraging challenge-based participation.",
    strengths: [
      "High excitement",
      "Strong competition",
      "Good for team events"
    ],
    keywords: [
      "team battle",
      "competition",
      "challenge",
      "engagement",
      "ranking",
      "team"
    ]
  }
];
```

---

## Search Requirements

The search bar should filter live while typing.

Search should match:

- Template name
- Campaign goal
- Audience type
- Event duration
- Setup difficulty
- Region
- Description
- Best For
- Keywords

Example:

```text
revenue
```

Should show:

```text
Revenue Boost Mission Template
Creator Ranking Template
```

Example:

```text
seasonal
```

Should show:

```text
Seasonal Festival Template
```

Example:

```text
hard
```

Should show:

```text
Team Battle Challenge Template
```

---

## Core Interactions Required

### 1. Filter Templates

User can check filters and click **Apply Filters**.

The system should update:

- Visible cards
- Result count
- Showing count
- Selected template

If no templates match, show:

```text
No templates found.
Try adjusting your filters or search keyword.
```

### 2. Search Templates

Search should update results live while typing.

### 3. Select Template

Clicking a card should:

- Select the card
- Add blue border to the selected card
- Update the right Template Overview panel

### 4. Use Template

Clicking **Use Template** or **Use This Template** should show a toast:

```text
[Template Name] selected. Continue to campaign setup.
```

### 5. Reset

Clicking **Reset** should:

- Clear all filters
- Clear search
- Show all 7 templates
- Select the highest match template

### 6. Preview Full Template

Clicking **Preview Full Template** should open a modal overlay.

Modal content:

- Large selected template image
- Template name
- Close button

Clicking outside or the close button closes the modal.

---

## Empty State

If no results match the filters/search, the card area should show:

```text
No templates found.
Try adjusting your filters or search keyword.
```

The right detail panel can show:

```text
No template selected.
Adjust filters to view template details.
```

---

## Implementation Requirements

Create a single file:

```text
index.html
```

This file should include:

```text
HTML
CSS inside <style>
JavaScript inside <script>
```

No separate CSS or JS files.

No external libraries.

The code should be clean, readable, and easy to modify.

---

## Final Checklist

Before finishing, make sure:

- The page visually follows `redesign-ui-page.png`.
- The template cards visually follow `campaign-template-cards.png`.
- The seven image previews use `img-template-1.png` to `img-template-7.png`.
- The page shows **7 results** by default.
- The first selected template is **Revenue Boost Mission Template**.
- Filtering works.
- Search works.
- Selecting a card updates the right panel.
- Use Template shows a toast.
- Reset works.
- Preview Full Template modal works.
- No outdated sections appear:
  - No Key Components
  - No Gameplay Components
  - No Included Components
  - No Limitations
  - No 24 results
