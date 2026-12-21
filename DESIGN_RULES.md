# Design Rules — Mobile & Notion-Embed Visualizers

Every interactive HTML visualizer added to this repository must follow these rules so it looks like a crisp **ByteByteGo-style engineering architecture diagram**, renders cleanly inside **Notion `/embed` blocks**, and works comfortably on **students' smartphones (down to 360px wide)**.

---

## 1. Visual Theme Standard (Light Blueprint Architecture)

Standardize on the crisp, high-legibility light architecture aesthetic used in `index.html` and `tech-skills/stage_1_javascript_node_js_architecture_visualizer.html`:

| Token | Value | Usage |
| --- | --- | --- |
| Canvas Background | `#F8FAFC` | Page background |
| Card Surface | `#FFFFFF` with `1.5px solid #CBD5E1` | Section cards & containers |
| Flat Shadow | `0 1px 2px rgba(15, 23, 42, 0.04)` | Subtle elevation (no neon glow) |
| Dot-Grid Diagram BG | `radial-gradient(#CBD5E1 1px, transparent 1px)` (`18px 18px`) | Schematic diagram frames |
| Primary Heading Ink | `#0F172A` (`slate-900`) | Titles & headings |
| Body Text Ink | `#334155` (`slate-700`) | Explanatory copy |
| Muted Meta Ink | `#64748B` (`slate-500`) | Paths, tags & captions |
| Fonts | `Inter` (UI) + `JetBrains Mono` (code/paths/commands) | Loaded via Google Fonts |

### Semantic Layer Colors

Always assign colors by **architectural meaning** and include a small **Layer Legend**:

| Layer / Track | Fill | Border | Text |
| --- | --- | --- | --- |
| Client / Browser / **OS** | `#EFF6FF` | `#3B82F6` | `#1D4ED8` |
| Core Engine / **Tech Skills** | `#FFFBEB` | `#D97706` | `#92400E` |
| Server / **K8s** | `#ECFDF5` | `#059669` | `#047857` |
| DB / Storage / **FSD** | `#F5F3FF` | `#7C3AED` | `#6D28D9` |
| Blocked / Error / Sandbox | `#FEF2F2` | `#DC2626` | `#B91C1C` |

---

## 2. No Fixed Desktop Widths on Main Containers

- **Never** put fixed wide minimum widths like `min-w-[780px]` on containers visible on mobile.
- Use fluid containers with sensible max widths:
  ```html
  <div class="w-full max-w-7xl mx-auto px-4 sm:px-6 lg:px-8">
  ```
- Apply `min-w-0` to flex and grid children that contain long text, code snippets, or URLs, and use `break-words` / `break-all` where needed.

## 3. Mobile-First Vertical Layouts (`< 768px`)

- Default to a **vertical, top-to-bottom stacked layout** (`flex-col` or `grid-cols-1`) for phones.
- Expand to multi-column side-by-side layouts only at `sm:` (`640px`), `md:` (`768px`), or `lg:` (`1024px`).
- Never squeeze 3 pipeline columns into a `360px` phone screen (`grid-cols-1 sm:grid-cols-3`, not bare `grid-cols-3`).

## 4. Readable Typography & Comfortable Tap Targets

- **Body text must be `>= 14px`** (`text-sm` or `text-base`). Keep `text-xs` strictly for compact mono badges/captions.
- Use `text-base sm:text-sm` on `<input>` and `<select>` elements so mobile Safari does not auto-zoom on focus.
- **Interactive tap targets must be `>= 40px` tall** (`min-h-[40px]` or `min-h-[44px]`) with at least `8px` (`gap-2`) spacing.

## 5. Responsive Diagrams (Avoid Giant Cramped SVGs on Mobile)

- Large desktop flowcharts shrunk into `360px` phones become unreadable.
- For complex horizontal diagrams, render:
  - A **vertical stacked HTML/CSS flow diagram** on phones (`block md:hidden`), synced to the same interactive state.
  - The full fluid SVG diagram on tablets/desktops (`hidden md:block`, `class="w-full h-auto"`, **no `min-w-[780px]`**).

## 6. Prevent Horizontal Overflow & Notion Double Scrollbars

- Include `<meta name="viewport" content="width=device-width, initial-scale=1.0" />`.
- Set `overflow-x: hidden; max-width: 100%;` on both `html` and `body`.
- Avoid nested full-height scroll containers (`h-screen overflow-y-auto`) that cause double scrollbars inside Notion `/embed` iframes.

## 7. Clean File & Folder Naming

- Use lowercase, hyphen- or underscore-separated folder and file names **with no spaces** so Notion embed URLs stay clean (e.g., `tech-skills/stage_1_javascript_node_js_architecture_visualizer.html`).

---

## Pre-Publish Checklist

- [ ] Tested at **360px width** with zero horizontal scroll.
- [ ] Body copy is `>= 14px` and tap targets are `>= 40px`.
- [ ] Diagrams stack cleanly on `< 768px` without `min-w-[780px]`.
- [ ] Uses `#F8FAFC` light architecture theme + semantic layer legend (with `← All Visualizers` back link).
- [ ] No spaces in folder or filename.
- [ ] Registered in `visuals.json`.
