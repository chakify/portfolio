# Project Instructions

## Figma

- For Figma-related work, use only the `[My Files]` workspace unless the user explicitly says otherwise.
- Workspace key: `team::1425458559320441388`.

## Portfolio Build Preferences

- Start with plain HTML/CSS first.
- Keep the first version simple, static, and GitHub Pages-friendly.
- Use the Visual/Experimental direction as the primary portfolio style.
- Preserve a clean path to a later React/Vite version.
- Keep reusable portfolio material separate from implementation details where practical:
  - `assets/` for images, videos, PDFs, and other media.
  - `content/` for project copy, case study notes, and structured data.
- Avoid unnecessary dependencies in the HTML/CSS version.
- Prefer readable, maintainable files over clever abstractions.

## Suggested Initial Structure

```text
portfolio/
  index.html
  styles.css
  script.js
  assets/
  content/
```

## Suggested Later React Structure

```text
portfolio/
  archive/
    html-version/
  src/
  public/
  package.json
  vite.config.js
  index.html
  assets/
  content/
```
