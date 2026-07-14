# Design System: [Project Name]

This document defines the visual language and user experience standards for [Project Name]. It includes brand principles, color, typography, spacing, layout, components, states, motion, accessibility, and responsive behavior.

## Design Goals

The design should be:

- Clear
- Fast to scan
- Accessible
- Consistent
- Responsive
- Calm under error states
- Focused on user tasks
- Appropriate for the product category

## Product Personality

Describe the intended feeling.

| Attribute | Direction |
| --- | --- |
| Serious vs playful | [Direction] |
| Dense vs spacious | [Direction] |
| Minimal vs expressive | [Direction] |
| Technical vs friendly | [Direction] |
| Premium vs utility | [Direction] |

Example:

`The product should feel modern, focused, and trustworthy. It should be visually polished but not distracting. It should help users work faster rather than admire the interface.`

## Design Principles

- Make the primary action obvious.
- Keep repeated workflows efficient.
- Use consistent spacing and hierarchy.
- Avoid decorative UI that competes with content.
- Support keyboard and assistive technology.
- Show system status clearly.
- Prefer real user value over visual novelty.
- Make errors understandable and recoverable.

## Brand

| Field | Value |
| --- | --- |
| Product Name | [Project Name] |
| Tagline | [Short tagline] |
| Logo | [Logo direction or asset path] |
| Tone | [Professional, friendly, technical, playful] |
| Brand Keywords | [Keywords] |

## Color System

Define colors as tokens, not one-off values.

### Core Tokens

| Token | Light | Dark | Usage |
| --- | --- | --- | --- |
| `--color-background` | `#FFFFFF` | `#0B0F14` | App background |
| `--color-surface` | `#F7F8FA` | `#111820` | Panels and cards |
| `--color-surface-raised` | `#FFFFFF` | `#17212B` | Elevated UI |
| `--color-border` | `#DCE1E8` | `#2A3642` | Borders and dividers |
| `--color-text` | `#101828` | `#F4F7FB` | Primary text |
| `--color-text-muted` | `#667085` | `#A7B0BE` | Secondary text |
| `--color-primary` | `#2563EB` | `#60A5FA` | Primary actions |
| `--color-primary-hover` | `#1D4ED8` | `#93C5FD` | Primary hover |
| `--color-success` | `#15803D` | `#4ADE80` | Success states |
| `--color-warning` | `#B45309` | `#FBBF24` | Warning states |
| `--color-danger` | `#B42318` | `#F87171` | Error/destructive states |
| `--color-info` | `#0369A1` | `#38BDF8` | Informational states |

### Color Rules

- Use semantic tokens in components.
- Do not hardcode random colors.
- Ensure text contrast meets accessibility goals.
- Do not communicate state with color alone.
- Use danger colors only for destructive or critical states.
- Use muted text only for secondary information.

## Typography

### Font Families

| Token | Font | Usage |
| --- | --- | --- |
| `--font-sans` | [Inter, system-ui, sans-serif] | Main UI |
| `--font-mono` | [JetBrains Mono, ui-monospace, monospace] | Code, tokens, logs |

### Type Scale

| Token | Size | Line Height | Weight | Usage |
| --- | --- | --- | --- | --- |
| `text-xs` | 12px | 16px | 400-600 | Captions, metadata |
| `text-sm` | 14px | 20px | 400-600 | Secondary UI |
| `text-md` | 16px | 24px | 400-600 | Body text |
| `text-lg` | 18px | 28px | 500-700 | Section headings |
| `text-xl` | 20px | 30px | 600-700 | Page subheadings |
| `text-2xl` | 24px | 32px | 600-700 | Page headings |
| `text-3xl` | 30px | 38px | 700 | Hero or major page title |

### Typography Rules

- Do not scale font size directly with viewport width.
- Keep letter spacing normal unless a brand treatment requires it.
- Use headings in logical order.
- Use shorter line lengths for reading-heavy pages.
- Use monospace only for code-like content.
- Avoid all caps for long labels.

## Spacing System

Use a consistent spacing scale.

| Token | Value | Usage |
| --- | --- | --- |
| `space-1` | 4px | Tight gaps |
| `space-2` | 8px | Small component gaps |
| `space-3` | 12px | Form/control spacing |
| `space-4` | 16px | Default component spacing |
| `space-5` | 20px | Medium groups |
| `space-6` | 24px | Section spacing |
| `space-8` | 32px | Large section spacing |
| `space-10` | 40px | Page spacing |
| `space-12` | 48px | Major page spacing |

Rules:

- Use spacing tokens.
- Align related controls.
- Keep dense tools compact but readable.
- Use whitespace to separate groups, not random borders everywhere.

## Layout System

### Page Layout

Common web app layout:

```text
App Shell
├── Header
├── Sidebar
├── Main Content
└── Optional Right Panel
```

Common mobile layout:

```text
Screen
├── Top Bar
├── Content
└── Bottom Navigation or Primary Action
```

Common extension layout:

```text
New Tab / Popup / Options
├── Main Surface
├── Widgets or Shortcuts
└── Settings Access
```

### Responsive Breakpoints

| Token | Width | Usage |
| --- | --- | --- |
| `sm` | 640px | Large phones |
| `md` | 768px | Tablets |
| `lg` | 1024px | Small laptops |
| `xl` | 1280px | Desktop |
| `2xl` | 1536px | Wide desktop |

Responsive rules:

- Design mobile and desktop states explicitly.
- Avoid horizontal scrolling except for intentional data tables.
- Collapse sidebars on smaller screens.
- Preserve primary action visibility.
- Test the longest labels and real data.

## Border Radius

| Token | Value | Usage |
| --- | --- | --- |
| `radius-sm` | 4px | Inputs, small controls |
| `radius-md` | 6px | Buttons, menus |
| `radius-lg` | 8px | Cards, panels |
| `radius-xl` | 12px | Modals or large surfaces |

Rules:

- Keep radius consistent.
- Avoid excessive rounding unless it is part of the product identity.
- Use radius to support hierarchy, not decoration alone.

## Elevation And Shadows

| Token | Usage |
| --- | --- |
| `shadow-sm` | Subtle raised controls |
| `shadow-md` | Menus and popovers |
| `shadow-lg` | Modals and overlays |

Rules:

- Use shadows sparingly.
- Use borders for structure in dense interfaces.
- Ensure dark mode shadows remain visible or use border alternatives.

## Iconography

Rules:

- Use a consistent icon set.
- Use icons to support recognition, not replace unclear actions.
- Provide accessible labels for icon-only buttons.
- Keep icon sizes consistent.
- Avoid mixing filled and outline styles randomly.

Recommended sizes:

- Small inline icon: 14px
- Button icon: 16px
- Navigation icon: 18px to 20px
- Empty state icon: 32px to 48px

## Buttons

### Button Variants

| Variant | Usage |
| --- | --- |
| Primary | Main action on a page or dialog |
| Secondary | Important but non-primary action |
| Ghost | Low-emphasis action |
| Destructive | Delete or dangerous action |
| Icon | Toolbars, compact controls |
| Link | Navigation-like action |

### Button States

- Default
- Hover
- Focus
- Active
- Disabled
- Loading

Button rules:

- One primary action per focused area.
- Destructive actions require clear labeling.
- Loading buttons should prevent duplicate submission.
- Disabled buttons should not hide why action is unavailable when context matters.

## Forms

Form field anatomy:

```text
Label
Input
Helper text or error text
```

Rules:

- Labels are required.
- Placeholder text is not a label.
- Show validation errors near the field.
- Keep required fields clear.
- Preserve input after recoverable errors.
- Use fieldsets for grouped choices.
- Use clear submit and cancel actions.

## Cards And Panels

Use cards for discrete repeated items or genuinely framed content.

Card anatomy:

```text
Header
Content
Metadata
Actions
```

Rules:

- Do not put cards inside cards unless there is a strong reason.
- Keep card actions consistent.
- Avoid decorative cards that do not hold meaningful content.
- Use stable dimensions for repeated dashboard widgets.

## Navigation

Navigation types:

- Sidebar
- Header navigation
- Tabs
- Breadcrumbs
- Command palette
- Bottom navigation for mobile

Rules:

- Current location must be visible.
- Navigation labels should be short and clear.
- Keep primary navigation stable.
- Do not hide essential navigation behind unclear icons.

## Tables And Data Views

Use tables for comparison and structured records.

Rules:

- Columns should have clear names.
- Support sorting and filtering when lists are large.
- Use pagination or virtualization for large data.
- Provide empty states.
- Avoid truncating important data without a way to inspect it.

## Loading, Empty, Error, Success States

Every important view needs these states.

### Loading

- Show skeletons or progress indicators.
- Avoid layout shift.
- Do not block unrelated parts of the UI.

### Empty

- Explain what is missing.
- Provide a next action.
- Avoid blaming the user.

### Error

- Explain what failed.
- Provide recovery action.
- Use safe language.
- Log details separately.

### Success

- Confirm completion.
- Keep success messages short.
- Avoid interrupting flow unless important.

## Motion And Animation

Use motion to clarify state changes, not distract.

Rules:

- Keep animations short.
- Respect reduced motion preferences.
- Avoid motion that blocks work.
- Use consistent easing.
- Do not animate essential information in a way that prevents access.

Recommended durations:

- Micro interaction: 100-150 ms
- Menu/popover: 150-200 ms
- Page transition: 200-300 ms

## Accessibility Design Rules

- Minimum text contrast should meet WCAG 2.2 AA where practical.
- Do not rely on color alone.
- Focus states must be visible.
- Touch targets should be at least 44px where mobile applies.
- Error messages should be clear and connected to fields.
- Use semantic structure.
- Modal dialogs must trap focus intentionally and return focus on close.
- Users should be able to reduce motion.

## Content Style

Tone:

- Clear
- Helpful
- Direct
- Human
- Specific

Avoid:

- Blaming users
- Technical jargon in consumer-facing messages
- Long paragraphs in UI
- Vague labels like "Submit" when a specific verb is better

Examples:

Bad:

`Invalid operation.`

Good:

`We could not save this change. Check your connection and try again.`

## Design Token Template

```css
:root {
  --color-background: #ffffff;
  --color-surface: #f7f8fa;
  --color-text: #101828;
  --color-text-muted: #667085;
  --color-primary: #2563eb;
  --color-border: #dce1e8;

  --font-sans: Inter, system-ui, sans-serif;
  --font-mono: "JetBrains Mono", ui-monospace, monospace;

  --radius-sm: 4px;
  --radius-md: 6px;
  --radius-lg: 8px;

  --space-1: 4px;
  --space-2: 8px;
  --space-3: 12px;
  --space-4: 16px;
  --space-6: 24px;
  --space-8: 32px;
}
```

## Design Review Checklist

- [ ] Primary user flow is visually clear.
- [ ] Components use design tokens.
- [ ] Typography hierarchy is consistent.
- [ ] Spacing is consistent.
- [ ] Loading states exist.
- [ ] Empty states exist.
- [ ] Error states are understandable.
- [ ] Responsive behavior is tested.
- [ ] Keyboard navigation is possible.
- [ ] Focus states are visible.
- [ ] Color contrast is acceptable.
- [ ] UI works with realistic content.
- [ ] No text overlaps or overflows in supported viewports.

