# JSON Design Lab

A Claude Code skill that generates UI from natural language prompts using [json-render](https://github.com/vercel-labs/json-render), then explores 5 distinct visual styles through an interactive design lab.

## What is this?

JSON Design Lab combines two powerful concepts:

1. **json-render** - AI generates structured JSON that maps to UI components via a constrained catalog
2. **Visual Variants** - Same JSON structure rendered with 5 different component registries exploring different visual styles

The key insight: **JSON tree stays constant, component registry varies**. This separates structural decisions from visual exploration.

## Installation

Copy the contents into your Claude Code plugins directory:

```bash
# Clone the repo
git clone https://github.com/chris-donut/json-design-lab.git

# Copy to your plugins directory
cp -r json-design-lab ~/.claude/plugins/json-design-lab
```

Or add as a plugin reference in your `.claude/settings.json`.

## Usage

```bash
/json-design:start [prompt]
```

**Examples:**
```bash
/json-design:start Create a revenue dashboard with KPIs and charts
/json-design:start Build a user settings page with profile and preferences
/json-design:start  # Will prompt for description
```

## Workflow

1. **Preflight Detection** - Detects existing json-render catalogs, framework (Next.js/Vite/Remix/Astro), and styling systems
2. **Catalog Setup** - Uses existing catalog or creates domain-specific starter (Dashboard, Forms, Ecommerce, Content)
3. **JSON Generation** - AI generates UITree JSON from natural language, constrained to catalog
4. **Visual Interview** - Streamlined questions about style preferences (no structural questions)
5. **Variant Generation** - Creates 5 component registries with different visual treatments
6. **Design Lab** - Opens `/__design_lab` route for side-by-side comparison
7. **Feedback** - Collect preferences, synthesize if needed
8. **Finalization** - Output winning registry + `DESIGN_PLAN.md`

## The 5 Variants

| Variant | Style | Characteristics |
|---------|-------|-----------------|
| **A: Minimal** | Clean, spacious | Generous whitespace, subtle borders, no shadows |
| **B: Dense** | Compact, efficient | Tight spacing, smaller text, more data visible |
| **C: Elevated** | Premium, layered | Shadows for depth, subtle gradients, refined |
| **D: Flat** | Bold, modern | No shadows, sharp edges, high contrast |
| **E: Expressive** | Brand-aligned | Adapts to user's stated brand preferences |

## Included Catalog Templates

- **Dashboard** - Metrics, charts, tables, KPIs (14 components)
- **Forms** - Inputs, validation, multi-step wizards (15 components)
- **Ecommerce** - Products, cart, checkout, ratings (14 components)
- **Content** - Articles, lists, media, documentation (15 components)

## Dark Mode Support

When dark mode is requested, all variants include:
- Tailwind `dark:` variant classes
- Color mapping (light → dark equivalents)
- Dark mode toggle component for testing
- CSS variables alternative for non-Tailwind projects

## File Structure

```
json-design-lab/
├── commands/
│   └── json-design.md          # Entry point command
└── skills/
    └── json-design-lab/
        ├── SKILL.md            # Main workflow (8 phases)
        ├── CATALOG_TEMPLATES.md # 4 domain starter catalogs
        └── VARIANT_STRATEGIES.md # Visual variation guide + dark mode
```

## Requirements

Your project needs:
- `@json-render/core`
- `@json-render/react`
- `zod`

The skill will prompt you to install these if missing.

## Cleanup Guarantee

All temporary files (`.claude-design/`, `__design_lab` routes) are deleted when the session ends, whether you confirm a design or abort.

## License

MIT
