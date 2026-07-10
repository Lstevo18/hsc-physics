# HSC Physics — Revision Hub

A static, multi-page revision website for HSC Physics (NESA Stage 6, Modules 5–8). No build step, no dependencies — plain HTML, CSS and JavaScript, ready to host on GitHub Pages.

## Pages

| File | Purpose |
|------|---------|
| `index.html` | Home — exam structure, Band 6 expectations, command-terms glossary |
| `modules.html` | Overview of Modules 5–8 (inquiry questions + equations) with links to notes |
| `module-5.html` | Study notes + worked examples — Advanced Mechanics |
| `module-6.html` | Study notes + worked examples — Electromagnetism |
| `module-7.html` | Study notes + worked examples — The Nature of Light |
| `module-8.html` | Study notes + worked examples — From the Universe to the Atom |
| `reference.html` | Formula & data sheet — NESA constants and formulas by topic |
| `planner.html` | Dot-point revision planner with progress tracking |
| `flashcards.html` | Interactive flashcards (filter / flip / shuffle) |
| `styles.css` | Shared stylesheet for every page |
| `.nojekyll` | Tells GitHub Pages to serve the files as-is |

## Preview locally

Just open `index.html` in a browser. All links are relative, so it works straight from the file system.

## Publish on GitHub Pages

1. Create a new repository on GitHub (e.g. `hsc-physics`).
2. Put all these files in the **root** of the repository. Then, from this folder:

   ```bash
   git init
   git add .
   git commit -m "HSC Physics revision hub"
   git branch -M main
   git remote add origin https://github.com/YOUR-USERNAME/hsc-physics.git
   git push -u origin main
   ```

3. On GitHub: **Settings → Pages**. Under *Build and deployment*, set **Source: Deploy from a branch**, choose **branch `main`** and **folder `/ (root)`**, then **Save**.
4. Wait a minute, then visit `https://YOUR-USERNAME.github.io/hsc-physics/`.

## Notes

- The revision planner saves progress with the browser's `localStorage`, so it persists per-device/per-browser. Clearing site data or using a private window resets it.
- Content is aligned to the NESA Physics Stage 6 syllabus. Always confirm current exam format and syllabus requirements against the official documents at <https://educationstandards.nsw.edu.au>.
- Everything is editable plain text — update the `CARDS`, `PLAN` and `TERMS` arrays or the module notes directly.
