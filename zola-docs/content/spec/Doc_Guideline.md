---
title: "Doc_Guideline"
template: "base.html"
---

# Doc_Guideline

Rules for how docs in this template are structured and maintained. Keep structure, naming, and conventions here and adapt per project.

## 1. Structure

```
zola-docs/
├── content/
│   ├── _index.md              # home (no body; home.html renders static/README.md)
│   └── spec/
│       ├── _index.md          # front matter only (no body)
│       └── Doc_Guideline.md   # guideline page
├── static/
│   ├── README.md              # shown on Home
│   └── style.css              # styles
└── templates/
    ├── base.html              # shared layout
    └── home.html              # renders static/README.md on Home
```

### Add a section

1. Create `content/<section>/_index.md` (front matter only).
2. Set a `title` on the new `_index.md`.
3. Set `template: "base.html"` on the new `_index.md`.

### Add a page

1. Create a markdown file under `content/<section>/`.
2. Filename and `title` rules:
   - English
   - Use underscores instead of spaces
   - Example: `Doc_Guideline.md` / `title: "Doc_Guideline"`
   - Match H1 to filename/title
   - Use `template: "base.html"` (except Home).

## 2. Links and references

- Prefer `get_url` for internal links; only reference files that exist.
