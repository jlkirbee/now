# CLAUDE.md

## Project Overview

Personal "now" page for John Lee — a static HTML site inspired by [Derek Sivers' /now page](https://sive.rs/now). Tracks current focus areas, projects, and future priorities. Includes an automated genie status system (`genie-status.json`) for operational monitoring.

## File Structure

```
index.html           # Redirect → now.html
now.html             # Main "now" page: principle, lenses, current projects
futurenows.html      # Queue of future priorities (next up / pipeline / someday)
genie-status.json    # Automated status tracking (tasks, system metrics, timestamps)
```

There are no subdirectories, build tools, dependencies, or frameworks. This is a pure static HTML/CSS site.

## Tech Stack

- **HTML5** with inline `<style>` blocks (no external stylesheets or CSS files)
- **No JavaScript** in the static pages
- **No build system** — files are served as-is
- **No package manager or dependencies**

## Code Conventions

### HTML/CSS Style
- DOCTYPE HTML5, UTF-8 charset, responsive viewport meta tag
- All CSS is inline within each HTML file's `<style>` block
- Typography: `Georgia, 'Times New Roman', serif`
- Layout: `max-width: 600px`, centered with `margin: 50px auto`
- Color palette: `#222` (body text), `#666` (secondary), `#999` (muted/dates), `#fff` (background), `#fafafa` (accent backgrounds)
- Lists use `list-style: none` with `border-bottom: 1px solid #f0f0f0` separators
- Section headings (`h2`): uppercase, letter-spacing 2px, `#666` color, underlined with `border-bottom`

### Content Structure
- Each page is self-contained with its own styles (duplicated across files by design)
- Navigation uses simple anchor links between pages ("← Back to Now", "→ Future Nows")
- No shared templates or includes

### genie-status.json Schema
```json
{
  "currentWork": "string — what the genie is doing now",
  "subAgents": [],
  "queue": ["string — pending tasks"],
  "recentCompletions": [{ "task": "string", "time": "string" }],
  "lastUpdated": "ISO 8601 timestamp",
  "system": {
    "battery": { "percent": "number|null", "charging": "boolean" },
    "cpu": { "percent": "number" },
    "memory": { "percent": "number", "totalGb": "number" },
    "disk": { "availGb": "string", "totalGb": "string", "usedPercent": "number" },
    "network": { "status": "string", "latencyMs": "number" }
  },
  "activeSubAgents": "number"
}
```

## Development Workflow

- **No build step** — edit HTML files directly and preview in a browser
- **No tests or linting** configured
- **No CI/CD pipeline**
- The `genie-status.json` file is updated automatically by an external system on ~15-minute intervals; avoid manually editing it unless intentional

## Git Conventions

- Automated commits use the message format: `genie: status update`
- Human commits should use clear, descriptive messages
- Main branch: `main`

## Guidelines for AI Assistants

- Preserve the minimalist, framework-free design — do not introduce build tools, CSS frameworks, or JavaScript libraries
- Keep inline styles consistent across pages (duplicate style blocks are intentional, not a bug)
- Maintain the existing typography and color palette unless explicitly asked to change it
- Do not modify `genie-status.json` unless specifically requested — it is managed by an automated system
- Content tone is philosophical, concise, and personal — match that voice when editing copy
- When adding new pages, follow the existing pattern: self-contained HTML with inline styles, breadcrumb navigation back to `now.html`
