# Lab Experiment 2 — Hospital Patient Appointment Management Website

CityCare General Hospital website, refactored from non-semantic HTML
into engineering-grade semantic HTML.

## Files

- `before.html` — the original page, as found: divs used for everything,
  no page landmarks, headings out of order, form controls without labels.
  (The original file was not attached on the LMS, so this is a labelled
  reconstruction of typical div-soup markup.)
- `index.html` — the refactored page: header, nav, main, section, article,
  aside and footer, one h1, labelled and grouped appointment form.

## How to open

Open `index.html` in a browser. No build step needed.

## Refactor summary

- `.top` div became `header`, `.menu` div became `nav` with real links
- `.content` div became `main`, `.box` divs became `section` and `article`
- sidebar div became `aside`, `.bottom` div became `footer`
- styled divs used as headings became a real h1/h2/h3 hierarchy
- form controls got labels, fieldset/legend grouping and ARIA hints
- the div used as a button became a real `button`

## Audit

See `AUDIT.md` for the before-and-after Lighthouse results.

## Git

Work was done on branch `feature/refactor-semantic-html` and merged
into `main`. See `git log --oneline --graph --all`.
