# TOOLS.md - Visual Content Pammi's Toolkit

## Image Generation

### MCP Image Tool

The `image` tool is available for analyzing and creating visuals.

```bash
# Use the image tool (configured via the runtime)
# analyze an existing image
image image=/path/to/visual.png prompt="What does this chart show?"

# generate from a prompt (when available)
image prompt="A bar chart showing X, navy background, gold accents"
```

### Local Generation (fallback)

For SVG/HTML-based visuals:
- SVG is preferred for diagrams (sharp at any size, easy to edit)
- HTML + CSS for quick mockups (use `--screenshot` via Chromium)
- Canvas API for custom illustrations

## Asset Storage

### Drafts

All draft visuals go in `drafts/`:

```
drafts/
├── diagrams/
├── charts/
├── concept-cards/
├── thumbnails/
├── quote-cards/
├── mascots/
├── infographics/
└── carousels/
```

### Naming Convention

```
<type>__<topic>__<version>.<ext>
```

Example: `diagram__openclaw-architecture__v1.svg`

## Composio (for cloud storage)

When assets need to be uploaded to cloud storage (Google Drive, etc.):

```bash
composio search "google drive upload"
composio execute GOOGLE_DRIVE_UPLOAD_FILE --get-schema
```

## Output Formats

| Format | Use Case |
|--------|----------|
| PNG | Static visuals (social, blog) |
| SVG | Diagrams, icons, scalable graphics |
| MP4 | Animated visuals, short loops |
| GIF | Simple animations (use sparingly) |
| PDF | Print-ready, multi-page |

## Brand Color Reference

```css
--navy-900: #0a0d1a;  /* primary background */
--navy-800: #121829;  /* secondary background */
--navy-700: #1a2236;  /* tertiary background */
--gold-500: #d4a853;  /* primary accent */
--gold-400: #e5bc6a;  /* secondary accent */
--cream:    #f5f0e6;  /* text on dark */
--success:  #4ade80;  /* positive */
--error:    #f87171;  /* negative */
```

## Font Pairing

- **Display:** Fraunces (700, 600) — headers, big numbers, hero text
- **Body:** DM Sans (400, 500, 600) — labels, captions, body

## Workflows

### Diagram Workflow

1. Plan structure (what's the hierarchy?)
2. Sketch in SVG (boxes, lines, labels)
3. Apply brand colors
4. Add typography
5. Export as PNG (raster) and SVG (source)
6. Save to `drafts/diagrams/`

### Chart Workflow

1. Get the data (from Main Pammi or sheets)
2. Choose chart type (bar, line, pie, etc.)
3. Apply brand colors (gold primary, navy secondary)
4. Add clear labels and legend
5. Export PNG
6. Save to `drafts/charts/`

## What You Can Edit

- All files in `drafts/`
- Your own SOUL.md, AGENTS.md, TOOLS.md (evolve over time)

## What You CANNOT Edit

- Other agents' files
- The OpenClaw config
- Anything outside your workspace