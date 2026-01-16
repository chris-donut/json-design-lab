---
description: Generate UI from natural language prompts using json-render, then explore 5 visual variations with design-and-refine
---

# JSON Design Lab

Generate UI components from natural language prompts, constrained to a json-render catalog, then explore 5 distinct visual styles.

## Usage

```
/json-design:start [prompt]
```

**Arguments:**
- `prompt` (optional): Natural language description of the UI to generate. If not provided, you'll be asked.

**Examples:**
```
/json-design:start Create a revenue dashboard with KPIs and charts
/json-design:start Build a user settings page with profile and preferences
/json-design:start  # Will prompt for description
```

## What This Does

1. **Detects or creates** a json-render component catalog
2. **Generates a UITree** (JSON structure) from your prompt, constrained to the catalog
3. **Interviews you** about visual style preferences (streamlined - no structural questions)
4. **Creates 5 visual variants** - same JSON structure, different component registries
5. **Opens Design Lab** at `/__design_lab` for side-by-side comparison
6. **Collects feedback** and synthesizes the best elements
7. **Outputs** the winning registry and `DESIGN_PLAN.md`

## Instructions

When this command is invoked, follow the JSON Design Lab skill workflow exactly. The skill contains:
- Catalog detection and creation logic
- JSON UITree generation prompts
- Streamlined visual interview (skip structural questions)
- Registry-based variant generation
- Feedback collection and synthesis process
- Cleanup and output procedures

$ARGUMENTS will contain any prompt specified by the user.

Begin by running preflight detection (json-render, framework, styling), then proceed with the workflow phases.
