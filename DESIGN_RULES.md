# Design Rules — Mobile & Notion-Embed Visualizers

Every interactive HTML visualizer added to this repository must follow these rules so it renders crisply inside **Notion `/embed` blocks** and on **students' smartphones (down to 360px wide)**.

---

## 1. No Fixed Desktop Widths on Main Containers

- **Never** put fixed wide minimum widths like `min-w-[780px]` or `width: 900px` on main layouts, cards, or diagram wrappers.
- Use fluid containers with sensible max widths:
  ```html
  <div class="w-full max-w-6xl mx-auto px-4 sm:px-6">
  ```
- Apply `min-w-0` to flex and grid children that contain long text, code snippets, or URLs, and use `break-words` / `break-all` where needed.

## 2. Mobile-First Vertical Layouts (`< 768px`)

- Default to a **vertical, top-to-bottom stacked layout** (`flex-col` or `grid-cols-1`) for phones.
- Expand to side-by-side multi-column layouts only at `sm:` (`640px`) or `md:` (`768px`) and above:
  ```html
  <div class="grid grid-cols-1 md:grid-cols-2 lg:grid-cols-3 gap-4">
  ```
- Put controls (buttons, step selectors, sliders) in wrapping flex rows or stacked blocks so nothing clips off the right edge of a phone screen.

## 3. Readable Typography & Comfortable Tap Targets

- **Body text must be `>= 14px`** (`text-sm` or `text-base` in Tailwind). Avoid `text-[10px]` / `text-[11px]` for explanatory copy students need to read on a phone.
- Use `text-base sm:text-sm` on `<input>` and `<select>` elements so mobile Safari does not auto-zoom on focus.
- **Interactive tap targets must be `>= 40px` tall** (`min-h-[40px]` or `min-h-[44px]`, with comfortable horizontal padding like `px-4 py-2.5`).
- Space adjacent buttons at least `8px` (`gap-2`) apart to prevent accidental taps.

## 4. Responsive Diagrams (Avoid Giant Cramped SVGs on Mobile)

- Large desktop flowcharts shrunk into a `360px` phone screen become unreadable.
- Prefer **responsive HTML/CSS node cards** connected by vertical arrows on mobile (`↓`) and horizontal arrows on desktop (`→`).
- When an SVG is truly needed:
  - Always use a fluid `viewBox="0 0 W H"` with `class="w-full h-auto"`, **never** fixed `min-w-[...]` that forces horizontal scrolling.
  - Keep labels concise and legible when scaled down, **or** provide a stacked HTML card layout for `< 768px` (`block md:hidden`) alongside the full SVG diagram for desktop (`hidden md:block`).

## 5. Prevent Horizontal Overflow & Notion Double Scrollbars

- Include the proper viewport tag in `<head>`:
  ```html
  <meta name="viewport" content="width=device-width, initial-scale=1.0" />
  ```
- Set `overflow-x: hidden` on both `html` and `body`:
  ```css
  html,
  body {
    overflow-x: hidden;
    max-width: 100%;
  }
  ```
- **Avoid nested scrollable containers** (`h-screen overflow-y-auto`, fixed-height panes with internal scrollbars) because Notion embeds already wrap the page inside an iframe container, causing frustrating double scrollbars on both mobile and desktop.
- Let the page flow naturally to its content height with `min-h-screen` (only when appropriate) and concise vertical spacing.

---

## Visual Theme Consistency (Recommended)

Match the hub repository's dark theme so every Notion embed feels cohesive:

| Token | Value |
| --- | --- |
| Background | `#0b0f19` |
| Surface / Card | `bg-slate-900/80 border border-slate-800` |
| Primary Text | `#e2e8f0` (`text-slate-200`) |
| Muted Text | `text-slate-400` |
| Fonts | `Inter` (UI) + `JetBrains Mono` (code/paths/commands) |
| Subject Accents | **OS**: Sky (`sky-400`) · **K8s**: Emerald (`emerald-400`) · **FSD**: Purple (`purple-400`) |

---

## Pre-Publish Checklist

Before pushing a new `.html` visualizer to `main`:

- [ ] Tested at **360px width** (e.g., browser DevTools responsive mode) with zero horizontal scroll.
- [ ] All body copy is `>= 14px` and readable without pinch-zooming.
- [ ] All buttons, tabs, toggles, and links have `>= 40px` tap target height.
- [ ] Diagrams stack cleanly or scale legibly on mobile without `min-w-[780px]`.
- [ ] No double scrollbars when embedded inside a `400px–600px` tall Notion `/embed` block.
- [ ] Single self-contained `.html` file (zero build step) registered in `visuals.json`.
