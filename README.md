# Visual Notes

Zero-build-step static site hosting interactive **ByteByteGo-style HTML architecture visualizers** for Computer Science teaching (Operating Systems, Full Stack Development, DBMS) and personal learning (Kubernetes, DevOps, JavaScript/Node.js, System Design).

Every page is built to embed cleanly inside **Notion `/embed` blocks** and work smoothly on **students' smartphones**.

---

## Live GitHub Pages URL

- **Hub Index:** `https://itsmeinayath.github.io/visual-notes/`
- **Visualizer URL Pattern:** `https://itsmeinayath.github.io/visual-notes/<subject-folder>/<filename>.html`

Live modules:
- `https://itsmeinayath.github.io/visual-notes/os/class_0_how_computers_operating_systems_work_25cs411.html`
- `https://itsmeinayath.github.io/visual-notes/k8s/kubernetes_ingress_interactive_visualizer.html`
- `https://itsmeinayath.github.io/visual-notes/tech-skills/stage_1_javascript_node_js_architecture_visualizer.html`

> Tip: Click **Copy Embed Link** on any entry in the hub to copy the full live `https://` URL ready for Notion's `/embed` block.

---

## Folder Structure

```text
visual-notes/
├── index.html          # Light-mode ByteByteGo-style directory with filters & search
├── visuals.json        # JSON registry fetched by index.html automatically
├── .nojekyll           # Disables Jekyll so GitHub Pages serves files as-is
├── .gitignore          # Ignores OS, editor, and temporary files
├── DESIGN_RULES.md     # Architecture theme, mobile & Notion-embed standards
├── README.md           # This file
├── os/                 # Operating System & Administration (25CS411)
├── k8s/                # Kubernetes & DevOps
├── tech-skills/        # Technical Skills Learning (JS, Node.js, etc.)
└── fsd/                # Full Stack Development (and DBMS)
```

---

## How to Add a New Visualizer

No build step or npm install required — just drop in a self-contained HTML file and register it:

1. **Follow [`DESIGN_RULES.md`](./DESIGN_RULES.md)** (light `#F8FAFC` architecture theme, semantic layer legend, mobile vertical layout `< 768px`, `>= 14px` body copy, `>= 40px` tap targets).
2. **Save your `.html` file** in the matching folder (`os/`, `k8s/`, `tech-skills/`, or `fsd/`) with no spaces in the folder or filename.
3. **Add an entry to [`visuals.json`](./visuals.json)**:
   ```json
   {
     "title": "Your Visualizer Title",
     "subject": "Tech Skills",
     "topic": "J2 • Event Loop & Async",
     "path": "tech-skills/stage_2_event_loop_visualizer.html",
     "description": "One- or two-sentence summary of what students can trace interactively."
   }
   ```
   Supported `subject` values for filter tabs: `"OS"`, `"K8s"`, `"Tech Skills"`, `"FSD"`.
4. **Commit and push to `main`**:
   ```bash
   git add .
   git commit -m "Add stage 2 event loop visualizer"
   git push origin main
   ```
5. GitHub Pages automatically deploys within ~30–60 seconds.

---

## Local Preview

Because `index.html` fetches `visuals.json`, serve over HTTP instead of opening via `file://`:

```bash
python -m http.server 8000
```

Then open `http://localhost:8000`.
