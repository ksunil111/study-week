# Repository Guidelines

## Project Structure & Module Organization

This is a single-page static site with no build step.

- `index.html`: all markup, inline CSS and inline JavaScript for the planner.
- `README.md`: short usage notes.
- `.gitignore`: ignores OS files (`.DS_Store`, `Thumbs.db`).

There are no `src/`, `tests/` or `assets/` folders. Keep the project self-contained in `index.html` unless a file grows hard to read. If you split it, use `css/style.css` and `js/app.js`.

## Build, Test, and Development Commands

No dependencies or package manager are used.

- Open locally: double-click `index.html`, or run `start index.html` (Windows).
- Serve locally (optional): `python -m http.server 8000`, then visit `http://localhost:8000`.

## Coding Style & Naming Conventions

- Plain HTML, CSS and vanilla JavaScript. Do not add frameworks or CDN scripts.
- Use 2-space indentation in any new or reformatted code.
- Give each checklist `<input type="checkbox">` a unique, stable `id`, for example `mon-physics` or `nw-tue-env`. Progress is saved in `localStorage` under `study-week-planner-v1:<id>`, so renaming an `id` drops its saved checkmark.
- Bump the storage key (for example `study-week-planner-v2`) when the schedule changes for a new week.

## Testing Guidelines

There is no automated test suite. Before committing, check manually:

1. The page loads with no errors in the browser console.
2. Checking a box updates the "X of Y sessions done" count and progress bar.
3. Checkmarks persist after a reload.
4. "Reset" clears progress and "Print" opens the print dialog.
5. Subject time totals still match the plan (Physics longest, then Precalculus, then World).

## Commit & Pull Request Guidelines

The repository has no commits yet, so no convention exists. Use short, imperative messages, for example `Add next week's exam schedule` or `Fix Wednesday robotics times`.

Pull requests should describe the schedule or UI change and include a screenshot of the updated page.

## Security & Privacy

The page contains a personal weekly routine. Keep the GitHub repository private. Do not add analytics or trackers; the only external request is the Google Fonts stylesheet.

## PWA

`manifest.webmanifest`, `sw.js` and `icon-*.png` make the page installable when served over HTTPS. Bump the cache name in `sw.js` (`study-week-vN`) whenever `index.html` changes so installed copies update.
