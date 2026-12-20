# Visual Notes

Zero-build-step static site hosting interactive HTML visualizers for **Computer Science teaching** (Operating Systems, Full Stack Development, DBMS) and **personal learning** (Kubernetes, DevOps, System Design).

Every page is designed to be embedded directly inside **Notion `/embed` blocks** and opened smoothly on **students' smartphones**.

---

## Live GitHub Pages URL

- **Hub Directory:** `https://itsmeinayath.github.io/visual-notes/`
- **Visualizer URL Pattern:** `https://itsmeinayath.github.io/visual-notes/<subject-folder>/<filename>.html`

Examples:
- `https://itsmeinayath.github.io/visual-notes/os/class_0_how_computers_operating_systems_work_25cs411.html`
- `https://itsmeinayath.github.io/visual-notes/k8s/kubernetes_ingress_interactive_visualizer.html`

> Tip: Use the **Copy Embed Link** button on any card in the hub page to copy the full `https://` URL directly into Notion's `/embed` block.

---

## Folder Structure

```text
visual-notes/
├── index.html          # Dark-mode, mobile-first hub with filters, search & copy buttons
├── visuals.json        # Registry fetched by index.html to render cards automatically
├── .nojekyll           # Disables Jekyll so GitHub Pages serves all files as-is
├── .gitignore          # Ignores OS, editor, and temporary files
├── DESIGN_RULES.md     # Strict mobile & Notion-embed design standards
├── README.md           # This file
├── os/                 # Operating System & Administration (25CS411)
├── k8s/                # Kubernetes & DevOps
└── fsd/                # Full Stack Development (and DBMS)
```

---

## How to Add a New Visualizer

No build step or npm install required — just drop in a self-contained HTML file and register it:

1. **Follow [`DESIGN_RULES.md`](./DESIGN_RULES.md)** so the page works cleanly at `360px` width and inside Notion iframes.
2. **Save your `.html` file** in the right subject folder (`os/`, `k8s/`, or `fsd/`). Use lowercase, hyphen- or underscore-separated filenames with no spaces.
3. **Add an entry to [`visuals.json`](./visuals.json)**:
   ```json
   {
     "title": "Your Visualizer Title",
     "subject": "OS",
     "topic": "25CS411 • Process Scheduling",
     "path": "os/process_scheduling_visualizer.html",
     "description": "One- or two-sentence summary of what students can explore interactively."
   }
   ```
   Supported `subject` values for filter tabs: `"OS"`, `"K8s"`, `"FSD"`.
4. **Commit and push to `main`**:
   ```bash
   git add .
   git commit -m "Add process scheduling visualizer"
   git push origin main
   ```
5. GitHub Pages automatically deploys the new visualizer in ~30–60 seconds.

---

## Local Preview

Because `index.html` loads `visuals.json` via `fetch()`, serve the folder over HTTP instead of opening `index.html` via `file://`:

```bash
python -m http.server 8000
```

Then open `http://localhost:8000` (the **Copy Embed Link** button still copies the live `https://itsmeinayath.github.io/visual-notes/...` URL).

---

## GitHub Pages Setup

1. Open the repository on GitHub: `https://github.com/Itsmeinayath/visual-notes`
2. Go to **Settings** → **Pages**.
3. Under **Build and deployment**:
   - **Source:** `Deploy from a branch`
   - **Branch:** `main` and folder `/ (root)`
4. Click **Save**.
5. After 1–2 minutes, the live site will be available at:
   **`https://itsmeinayath.github.io/visual-notes/`**
